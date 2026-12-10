---
title: Agent 可观测性：给非确定性系统装仪表盘
description: 三支柱映射到 Agent、关键监控点（token/步数/工具成功率）、OTel GenAI 语义约定字段、尾采样与正文脱敏、trace 穿透多模型调用、坏 case 回流评测
level: intermediate
core: true
---

Agent 的输出是**非确定性**的：同样的输入每次跑的路径都可能不同——
传统"看状态码和日志"的监控不够用，要看**行为、成本与质量**。护栏篇
的审计、评估篇的指标，落到运行时就是本篇的可观测性体系。

## 三支柱映射到 Agent

| 支柱 | Agent 形态 | 回答的问题 |
| --- | --- | --- |
| 日志 | 每步全量留痕：提示、响应、工具调用+参数+结果 | 它到底做了什么？（护栏审计的底座） |
| 指标 | token/步数/工具成功率/任务完成率/成本 | 它跑得健康吗？贵不贵？ |
| 追踪 | 一次任务的完整调用链（多 LLM 调用、多工具、子 Agent 嵌套） | 慢/错在哪一步？ |

- **trace 穿透**：一次 Agent 任务 = 一次 trace，其中每次 LLM 调用、
  每次工具调用、每个子 Agent 都是 span（可观测性三支柱篇的 trace
  概念直接复用）——跨多模型多工具的链路只有 trace 能拼出来；
- span 属性要带：模型名、token 数、工具名、耗时、错误——成本归因
  （按用户/按功能）靠这些属性聚合。

## 落到字段：OpenTelemetry 的 GenAI 语义约定

上一段的"span 属性要带模型名、token 数、工具名"不只是习惯——它已有
**成文的语义约定**（GenAI 部分现在单独放在 `semantic-conventions-genai`
仓库，状态仍是 Development，字段名以官方表为准）。照着它对表，自建与
采购平台的字段就能对齐：

| 对象 | 约定 |
| --- | --- |
| span 名 | `{gen_ai.operation.name} {gen_ai.agent.name}`；工具 span 用 `{gen_ai.operation.name} {gen_ai.tool.name}` |
| 操作名 | `create_agent`／`invoke_agent`／`invoke_workflow`／`plan`／`execute_tool`，非 Agent 非工作流的入口写作 `invoke_{framework_entrypoint}` |
| span kind | 调远端 Agent 服务是 `CLIENT`，进程内的 Agent 调用／规划／工具执行是 `INTERNAL` |
| provider | `gen_ai.provider.name` 必填，取值如 `anthropic` `openai` `aws.bedrock` `gcp.vertex_ai`——它是"这套遥测按哪家的字段口味记"的判别式 |

一次"退款助手跑一轮"的 Agent span，属性集大致是这样（值为示意）：

```jsonc
{
  "name": "invoke_agent refund-copilot",
  "kind": "INTERNAL",
  "attributes": {
    "gen_ai.operation.name": "invoke_agent",
    "gen_ai.agent.name": "refund-copilot",
    "gen_ai.provider.name": "anthropic",
    "gen_ai.conversation.id": "conv_01HZK8...",
    "gen_ai.usage.input_tokens": 18240,
    "gen_ai.usage.cache_read.input_tokens": 17152
  }
}
```

四个容易漏但有用的字段：

- **`invoke_agent` 还是 `invoke_workflow`**：判据是**谁在决定下一步**——
  LLM 用工具调用驱动控制流记 `invoke_agent`，应用代码自己编排的记
  `invoke_workflow`。这个字段本身就是架构元数据，能直接回答
  "这轮的自主度有多大"；
- **`gen_ai.agent.name` 必须低基数**：官方明确不建议写框架默认值或类型名
  （如 `StateGraph`），拿不到有意义的名字时宁可不写——否则按 Agent 聚合
  的指标全糊在一起；
- **`gen_ai.conversation.id` 有现成才写**：不要新造 UUID、拿 trace id 或
  请求内容哈希顶替——按会话聚合的完成率与成本归因全靠它；
- **子 Agent 要能接上**：移交类工具调用记 `gen_ai.transfer.mode`
  （`return_to_caller` 等它回来／`pass_control` 直接交棒）与
  `gen_ai.transfer.target.name`，最外层调用另用
  `gen_ai.agent.invocation.root: true` 标出（嵌套时不写 false，留空）。

工具侧另有一条判定值得单独看：`gen_ai.tool.name` 必填，而
**"成功"要按结果对象判**——Anthropic 的 `tool_result.is_error`、
MCP 的 `isError`、Bedrock 的 `status: error`、LangChain 的
`ToolMessage.status == "error"` 都要写成 `error.type`（拿不到错误码就用
`_OTHER`）。HTTP 200 的失败在指标里标红，工具成功率才是真的成功率。
指标侧配套 `gen_ai.execute_tool.duration`（Histogram，单位 `s`，建议桶
`[0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10, 30, 60]`），
与 span 同时上报时数值应等于该 span 的时长。

## 关键监控点：Agent 的"生命体征"

| 信号 | 危险含义 |
| --- | --- |
| **单任务 token 突增** | 循环失控（反复调同一工具）——护栏篇硬上限的告警面 |
| 工具调用失败率上升 | 工具本身坏了 / 模型选错工具 |
| 任务完成率下滑 | 模型/提示/检索某环退化——先定位再改 |
| 步数分布变化 | 提示词被改坏（绕路了）或任务分布变了 |
| 成本按维度归因 | 某用户/某功能烧钱——网关计量数据的下游 |
| `gen_ai.usage.cache_read.input_tokens` 占比骤降 | 提示缓存断点被改坏（前缀动了），成本会成倍上去 |
| `gen_ai.response.finish_reasons` 里 `length` 变多 | 输出被 max_tokens 截断——答案不完整但不报错 |
| 同一 Agent 出现多个 `gen_ai.request.model` | 路由/降级在动，效果对比要按模型分桶看 |

## 采样：要留对的那批，不是全留

Agent 的 trace 比 Web 请求贵得多（一个任务十几个 span、每个都带大属性），
所以**默认不可能全量留正文**。语义约定在这里给了一个很实用的暗示：
`gen_ai.agent.name`、`gen_ai.operation.name`、`gen_ai.provider.name`、
`gen_ai.request.model` 这几个字段被单列为"**影响采样决策、应在 span
创建时就提供**"——意思是：

- **头采样**只能看创建时已知的东西（哪个 Agent、哪类操作、哪个模型）；
- 你最想留的恰恰是创建时还不知道的：**报错的、超预算的、步数异常的那
  几轮**。所以实践上普遍是"SDK 侧本地缓冲 + 尾采样（tail-based）"：
  整条 trace 先在 Collector 里攒着，看完结局（有无 `error.type`、
  token/步数是否越阈、工具是否重试）再决定丢还是留；
- 于是必须留一条**兜底通道**：尾采样节点挂了，至少错误与预算越限要能
  单独落盘，否则最该看的那批正好丢掉。

## span 不是审计账本

这一点最容易混，混了就会出事。语义约定把正文类字段一律定为 **Opt-In**，
并逐个标注"可能含敏感信息/用户 PII"：`gen_ai.input.messages`、
`gen_ai.output.messages`、`gen_ai.system_instructions`、
`gen_ai.tool.definitions`、`gen_ai.tool.call.arguments`、
`gen_ai.tool.call.result`。默认**不开**，要开就按环境分级。

- 想把正文留下，官方给的形状是**引用而非内容**：`gen_ai.*.messages_ref`
  / `gen_ai.tool.definitions_ref` 指向外部存储的绝对 URI，span 里只挂指针；
  但 URI 本身也会泄露存储方、桶名、租户 id，**别把带凭证的签名 URL 塞进去**；
- 工具表不要合并：跨子 Agent、handoff、各步骤的工具清单**不许拼成一个
  列表**记在 Agent span 上，某次模型调用实际带了哪些工具，记在那次的
  推理 span 上；
- 与审计的分工：[可恢复执行](/ai/advanced/agent/23-durable-execution/)
  的事件账本要求**全量、可重放、按序**，遥测允许**抽样、脱敏、可丢**；
  拿 trace 当审计源，等于把合规证据建在最不可靠的那条通道上。
  谁该被叫来审批、批了没有，看的是
  [人在环路审批流](/ai/advanced/agent/24-human-in-the-loop/)的账，
  不是 span。

## 与评估的闭环：坏 case 回流

```mermaid
flowchart LR
    O["线上观测<br/>（trace+日志）"] --> BAD["发现坏 case<br/>（答非所问/工具乱调）"]
    BAD --> E["清洗入评测集<br/>（应用评估篇）"]
    E --> F["修复：改提示/RAG/模型"]
    F --> V["评测回归通过 → 上线"]
    V --> O
    class E hl
    classDef hl stroke-width:1.5px
```

线上发现 → 评测集沉淀 → 修复 → 回归 → 上线——**可观测与评估是同一
质量闭环的两端**：观测发现问题，评估验证修复。

## 高频追问速答

- **怎么发现"Agent 在胡说"？** 胡说不一定报错——靠三招：评测集定期
  回归（离线）、抽样人工复核（比例化）、用户负反馈监控（线上）。
- **全量留痕成本高吗？** 提示+响应全存很贵——分级：全量存元数据与
  token 数，正文抽样或短期保留；关键业务（支付类）全量。
- **用什么工具？** LangSmith/Langfuse 类 LLM 可观测平台，或自建
  （OpenTelemetry 语义约定已支持 LLM span）——自建与采购按团队定。
- **多 Agent 的链路怎么拼成一条？** 靠 `gen_ai.conversation.id` 串会话、
  `gen_ai.transfer.mode` 与 `gen_ai.transfer.target.name` 记交棒、
  `gen_ai.agent.invocation.root` 标最外层；跨进程还得照常传播 trace context，
  否则每个子 Agent 各是一条孤立 trace。
- **指标和 trace 先做哪个？** 先指标。指标能在没人报案时主动响，trace 只在
  你已经知道要看哪一条时才救命——只有 trace 没有指标，等于有档案没仪表盘。

## 小结

- Agent 可观测 = 三支柱的行为化映射：全量留痕（日志）、行为指标
  （token/步数/成功率）、trace 穿透多模型调用链。
- 生命体征四信号：token 突增、工具失败率、完成率、步数分布——
  每个都对应一类故障。
- 可观测与评估是质量闭环的两端：观测发现坏 case，评估验证修复。
- 字段有官方约定可对表：span 名 `{operation} {agent}`，操作名分
  `invoke_agent`／`invoke_workflow`／`plan`／`execute_tool`，工具名必填，
  `error.type` 按结果对象判——200 的失败也要标红。
- 采样只能凭 span 创建时就已知的字段决策，所以报错、超预算那批要靠
  尾采样兜住；正文属性是 Opt-In，要留就留引用 `*_ref`。
- trace 不是审计账本：账本要全量可重放，遥测允许抽样与脱敏，
  别把合规证据建在采样通道上。
