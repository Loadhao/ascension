---
title: 跨 Agent 的知识与记忆共享
description: 隔离之后共享什么——两条通道、四类载体、黑板的老坑，以及引用优于内容的token账
level: advanced
core: false
---

## 核心一句话

> Subagents call tools to store their work in external systems, then pass
> lightweight references back to the coordinator.
> （子代理调用工具把自己的产出存进外部系统，再把轻量引用回传给协调者。）
>
> —— Anthropic《How we built our multi-agent research system》附录，
> 2025-06-13 发布，访问于 2026-12-10

## 问题：隔离讲清了，共享没讲

站内前三篇把「怎么把 Agent 隔开」说明白了：[Agent 团队](/ai/advanced/agent/05-agent-teams/)
的要点写着「团队 = 收件箱的集合：协调不需要共享内存，异步消息就够了」，
[A2A 互操作](/ai/advanced/agent/15-agent-interop-a2a/)开篇三条纪律是「不共享内存、
不共享上下文、不假设对方是什么框架」，[Worktree 隔离](/ai/advanced/agent/08-worktree-isolation/)
解决的是文件层面的互不踩踏。

但读者照着搭完，第一个卡住的问题一定是反向的：**隔开之后，知识怎么流通？**
三个真实痛点：

1. **重复劳动**——两个队友各自把同一份 PRD、同一个模块重新读一遍，
   同样的 token 花两次；
2. **经验蒸发**——A 踩到的坑只活在它自己的上下文窗口里，进程一退出，
   下一个人还会踩；
3. **窗口装不下**——Anthropic 的 LeadResearcher 之所以一上来就把研究计划
   写进 Memory，理由很硬：*"if the context window exceeds 200,000 tokens
   it will be truncated and it is important to retain the plan"*。

「协调不需要共享内存」说的是**不需要共享进程内状态**，不是不需要共享知识。
这一篇把后者拆清楚。

## 第一步：把「共享」拆成两条通道

最容易混的一件事：指令类知识和经验类知识走的是**不同管道**，可见范围完全不同。
Claude Code 官方文档的对照表把差别写死了——CLAUDE.md 由你写、装的是规则、
作用域 project/user/org、每个会话都加载；auto memory 由模型自己写、装的是
纠正与偏好、作用域是仓库级、只在开了 auto memory 的会话加载，而且只取
`MEMORY.md` 的前 200 行或 25KB。

决定「子 Agent 看不看得到」的是这一句（原文）：

> The main conversation's auto memory isn't loaded into subagents; the
> exception is a fork, which inherits the parent conversation and system
> prompt. A subagent's own auto memory, enabled with the subagent memory
> field, is a separate directory.

翻成工程口径：**指令默认向下广播，经验默认不向下广播**。

| 你想留下的东西 | 该写的通道 | 后果 |
| --- | --- | --- |
| 所有会话都要遵守的规矩（构建命令、目录约定） | CLAUDE.md / AGENTS.md | 子 Agent 继承，每轮都付 token |
| 某一次踩到的坑、某个接口的实况 | 共享记忆层 | 按需召回，当轮子 Agent 看不到 |
| 只对某类文件成立的约束 | path-scoped rules | 打开匹配文件才加载 |

判据很简单：**这条知识是「必须遵守」还是「最好知道」**。前者进指令通道，
后者进经验通道；把经验写进 CLAUDE.md 会让每个会话为一段偶尔有用的话付钱。

## 第二步：四类载体，各管一段时间尺度

```mermaid
flowchart TD
    A[Agent 产出的信息] --> B{要用多久}
    B -- 本轮 --> M1[消息 / 收件箱<br/>全量进对方上下文]
    B -- 本次任务 --> M2[外部介质 + 引用<br/>写文件回传路径]
    B -- 跨会话 --> M3[语义记忆库<br/>作用域 + 检索]
    B -- 跨组织 --> M4[协议化产物<br/>Task / Artifact]
    M1 --> P[每个读者按全量付费]
    M2 --> Q[只有去读的人才付费]
    M3 --> R[写一次，召回按查询]
    M4 --> S[要维护定义与版本]
```

| 载体 | 共享的单位 | 时效 | 谁付 token | 站内对应 |
| --- | --- | --- | --- | --- |
| 消息 / 收件箱 | 过程、请求、广播 | 会话内 | 每条都被读的人付 | 05/06 篇 MessageBus |
| 外部介质 + 引用 | 成果物本身 | 长期 | 只有主动去读的人付 | 08 篇 worktree 目录 |
| 语义记忆库 | 可检索的事实与偏好 | 跨会话 | 写一次，召回按查询 | 记忆系统篇的延伸 |
| 协议化产物 | 终态与交付 | 跨进程/跨组织 | 按引用取 | 15 篇 A2A |

四类载体有一个共同点：**共享的从来不是上下文窗口，而是「一个大家都能读的
外部介质」**。Anthropic 那句 *implement artifact systems where specialized
agents can create outputs that persist independently* 说的就是这件事——
子 Agent 的产出绕过协调者直接落盘，避免"传话游戏"里的信息损耗。

## 共享对话历史 ≠ 共享语义记忆

同样叫「共享」，两个层次差别很大，混了就会付出无谓的代价。

**共享历史**：AutoGen 的团队聊天是最典型的形态，官方描述是 *"all agents
share the same context and take turns responding in a round-robin fashion"*，
每个 agent 说话时把回应广播给其他所有 agent。所有人看到的确实是同一份上下文，
但这份上下文是**消息流水**：没有按需召回，没有跨会话沉淀，代价是每一轮都把
全量历史塞进 prompt。

**共享语义记忆**：LangGraph 把这两层切得最干净——checkpointer 是 thread 内的
短期状态，Store 是 *"long-term, cross-thread memory, including user preferences,
facts, and shared knowledge"*，靠 namespace + key 组织，支持语义检索与内容过滤。
写进去的数据不会自动出现在谁的上下文里，要用检索换。CrewAI 取的是中间形态：
crew 级共享记忆、单个 Agent 可以有自己的记忆、层级作用域用类似
`/project/alpha` 的路径划分可见范围（口径见其 memory 文档）。

把三种形态排在一条隔离谱系上，就是选型表：

```text
全量共享历史  ←——————→  作用域化语义记忆  ←————→  只传引用
```

| 谱系位置 | 全量共享历史 | 作用域化语义记忆 | 只传引用 |
| --- | --- | --- | --- |
| 代表实现 | AutoGen 团队聊天 | CrewAI / LangGraph Store | Anthropic 产物 / A2A |
| 代价 | 每轮为全量付 token | 写一次，召回按查询付 | 引用最省，但读者要主动去拉 |
| 适合 | 成员少、讨论同一个对象 | 事实要跨会话复用 | 产出体量大、用到概率低 |

选哪一头取决于**信息被用到的概率**：几乎每轮都要用 → 留在上下文；
偶尔要用 → 进记忆库靠召回；只有产出方和最终读者知道要不要用 → 给引用。

## 黑板架构：这条路 1986 年就踩过

「多个知识源不直接对话，而是往一块公共数据板上读写」不是 LLM 时代的新发明。
Bushnell 与 Haren 为 *Artificial Intelligence in Engineering* 1(2) 1986 的多专家
系统专号写的导言给了定义（检索快照所见原句）：

> The knowledge sources communicate through a shared global data base called
> the blackboard, rather than by talking directly to each other.

**这条引文的不确定度要写清**：该期刊有付费墙，句子取自搜索引擎的正文快照而非
全文页；同方向更早的两篇（Nii 的黑板系统综述、Hayes-Roth 的 blackboard 架构论文，
分别是 1986 与 1985 年）经书目数据库确认存在，此处只列方向、不引原句。

对照今天：站内 05/06 篇的「消息即文件 + request_id 关联」是**事件流式黑板**，
LangGraph Store 是**带检索的黑板**。而黑板的老毛病一条没变，每条都有对应防线：

1. **写冲突**——两个专家改同一条事实 → 作用域 + 单写者归属；站内 05 篇的
   文件锁、Claude Code worktree 的目录隔离都在解决这一层；
2. **无主知识膨胀**——谁都能写就没人负责 → TTL、定期整理、索引与正文分离
   （Claude Code 把 `MEMORY.md` 定成索引、细节拆进主题文件、只把索引加载进
   上下文，正是这条防线）；
3. **注入面**——公共板上的一条文本会被所有读者当成事实 → 共享介质是提示注入的
   **第二落点**。[工具执行沙箱](/ai/advanced/agent/12-tool-sandbox/)那条红线在
   这里同样成立：外部内容是数据不是指令，进共享层之前要脱敏和标注来源。

## 判据：这轮到底该不该共享

1. **任务可否并行**。Anthropic 给的是反向清单（原文）：*"some domains that
   require all agents to share the same context or involve many dependencies
   between agents are not a good fit for multi-agent systems today"*，并且点名
   多数编码任务真正可并行的部分比研究少。需要共享同一份上下文才能推进的活，
   拆成多个 Agent 只会把协调成本抬上去。
2. **算 token 账**。官方数据：*"agents typically use about 4× more tokens than
   chat interactions, and multi-agent systems use about 15× more tokens than
   chats"*。打通上下文会让这 15× 变成乘法而不是加法——共享得越彻底，
   多 Agent 相对单 Agent 的成本优势越小。
3. **共享的单位用引用，不用内容**。传路径、传 artifact id、传记忆 key，
   让读者自己决定要不要拉全文。这条不只是省 token：执行侧的历史本身有体积上限，
   大内容当参数传进去可能直接把执行体判死，见[可恢复执行](/ai/advanced/agent/23-durable-execution/)
   那张约束表与 Claim Check 一行。
4. **写权限要收窄**。谁 owning 哪块共享区、能写哪些前缀，先定下来再开写。
5. **别指望跨机器**。auto memory 是机器本地的，同一仓库的所有 worktree 共用
   一份、但不跨机器不同步——团队协作要共享知识，就得把它放进版本库或远端库，
   而不是本机记忆目录。

## 走查：一条坑的四条共享路径

场景：三个队友并行改三个服务，A 发现某接口的分页参数早被废弃、传了不报错。

| 路径 | 谁能看到 | 活多久 | token 代价 | 误用风险 |
| --- | --- | --- | --- | --- |
| 只在群里发一条消息 | 当轮在场的人 | 会话结束即散 | 每轮全量 | 后来者完全不知道 |
| 写成 artifact / 文件 | 拿到引用并去读的人 | 与代码同寿命 | 读的人才付 | 引用没传就等于没写 |
| 写共享记忆（Store / 记忆库） | 命中检索的所有会话 | 直到过期或被清理 | 召回时按条付 | 无人整理 → 膨胀 |
| 写进 CLAUDE.md | 每个会话、含子 Agent | 直到有人删 | 每轮都付 | 把偶发事实变全局成本 |

一次真实处置往往是组合：把结论写进 artifact（`docs/gotchas/paging.md`），
在共享记忆里留一条带出路的索引，**只有**当它是「所有会话都必须遵守」的约束时
才升到 CLAUDE.md。

## 最小可用的共享层

教学版仓库没实现这一层（站内代码只到 MessageBus 的文件收件箱），给一份能直接
照着加的设计，成本是两把文件工具：

```text
.team/knowledge/<scope>/<slug>.md   # 一条知识一个文件
.team/knowledge/INDEX.md            # 只把索引注入上下文

# 文件头字段
scope: repo | project:<id> | agent:<name>
owner: <谁对它负责>
source: <哪次任务或哪条消息推出来的>
updated: 2026-12-10T06:00:00Z
# 正文：结论先行的一句话 + 证据路径

# 两把工具
write_knowledge(path, frontmatter, body)
read_knowledge(query, scope)
```

`write_knowledge` 只在调用者的作用域内允许写、且带锁；`read_knowledge`
先返回索引，读者判断需要时才拉正文。四条硬约束：写入用锁（同站内 06 篇的
消息文件锁）、正文带 `source`（可回溯）、默认只注入索引不注入正文
（Claude Code 那套 `MEMORY.md` 读法）、`updated` 用 ISO 时间
（让模型能对陈旧性说话）。

## 自查清单

拿自己现在的 Harness 逐条问，答不上来就是缺口：

- 子 Agent 启动时到底加载了什么？指令和经验是不是走了同一条管道？
- 上次某个 Agent 学到的东西，这次有没有任何机制能被别的 Agent 用上？
- 共享层里有多少条目带来源与负责人？过期谁清？
- 外部内容进共享层之前有没有脱敏——否则一次注入会污染后续所有读者？
- 这条共享是省了 token 还是把成本搬到了每一轮？

## 要点备忘

- 「协调不需要共享内存」≠「不需要共享知识」：前者省的是状态一致性，
  后者省的是重复劳动与重复 token
- 指令通道（CLAUDE.md 类）默认向下广播，经验通道（auto memory / Store）默认
  不广播——想让子 Agent 守规矩就写前者，想留经验就写后者，别混
- 四类载体按时间尺度分工：消息（本轮）、artifact + 引用（本次任务）、
  语义记忆（跨会话）、协议产物（跨组织）
- 共享对话历史和共享语义记忆是两件事：前者每轮付全量，后者写一次、召回付费
- 黑板的老代价——写冲突、无主膨胀、注入面——在 LLM 团队里一条不少，
  对应防线是归属单写者、索引与正文分离、入共享层前脱敏

## 延伸阅读

- 官方一手：<https://www.anthropic.com/research/multi-agent-research-system>
  （附录的文件产物、token 4×/15×、不适用域三处，访问于 2026-12-10）
- Claude Code 记忆与子代理：<https://code.claude.com/docs/en/memory>、
  <https://code.claude.com/docs/en/sub-agents>
- LangGraph 持久化与 Store：<https://docs.langchain.com/oss/python/langgraph/persistence>
- A2A 协议的 Task / Artifact 语义：<https://a2a-protocol.org/latest/specification/>
- 黑板架构史：Bushnell & Haren, *Artificial Intelligence in Engineering*
  1(2), 1986, pp. 67-69, DOI 10.1016/0954-1810(86)90049-X
- 站内上游：[Agent 团队](/ai/advanced/agent/05-agent-teams/)、
  [团队协议](/ai/advanced/agent/06-team-protocols/)、
  [Worktree 隔离](/ai/advanced/agent/08-worktree-isolation/)、
  [A2A 互操作](/ai/advanced/agent/15-agent-interop-a2a/)
- 下一步：共享层的评测与失效模式，见
  [多 Agent 评测与失败模式](/ai/advanced/agent/20-multi-agent-eval/)
