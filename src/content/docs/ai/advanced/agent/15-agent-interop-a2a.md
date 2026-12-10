---
title: A2A 协议：Agent 之间怎么互相发现与委托
description: Agent Card 声明能力、Task 状态机承载长任务、同步/流式/推送三条回包通道——与 MCP 一横一竖的分工
level: advanced
---

MCP 解决的是「一个 Agent 怎么接上工具和数据」。另一半问题它不管：
**一个 Agent 怎么把活儿交给另一个 Agent**——对方是谁、会做什么、
任务跑十分钟怎么拿结果、中途要用户补信息怎么办。
Agent2Agent（A2A）协议就是为这一段设计的：规范自称
`Agent2Agent (A2A) Protocol`，当前 v1.0，Apache 2.0，托管在 GitHub 的
`a2aproject` 组织下，并被由 Linux Foundation 主导的 Agentic AI Foundation
（AAIF）接收为 Growth Stage 项目——同批被接的还有 MCP、goose 与 AGENTS.md。

## 核心一句话

A2A 把「另一个 Agent」当成**可发现、可委托、可跟踪的黑盒**来建模：
卡片声明能力，Task 承载生命周期，Artifact 交付产物——
**不共享内存、不共享上下文、不假设对方是什么框架**。

## 一、和 MCP 到底谁管谁

官方页面把分工写得很直白：*"MCP connects an agent to tools, APIs, and
data. A2A connects it to other agents. Use both."*，并用「垂直 / 水平」
区分——MCP 让单个 Agent 变强（vertical），A2A 让 Agent 之间连起来
（horizontal）。

| 维度 | MCP | A2A |
| --- | --- | --- |
| 连接对象 | 工具、资源、提示词（提供方是服务） | 另一个 Agent（提供方是会思考的对等体） |
| 交互形状 | 一次调用一次结果，调用方掌握流程 | 委托一个目标，对方自己规划步骤 |
| 状态 | 无状态的请求/响应 | Task 有生命周期，可跨越数分钟到数天 |
| 谁决定下一步 | 调用的 Agent | 被委托的 Agent |
| 典型失败 | 参数错、超时 | 目标没达成、对方要你补信息 |

判断口径：**能一次调用办完的走 MCP，需要对方「想一想再分几步做」的走 A2A**。

## 二、Agent Card：先被发现，再被信任

服务端在 `https://{域名}/.well-known/agent-card.json` 暴露一张卡片
（Google 主导期常见写法是 `agent.json`，v1.0 规范取值以
`agent-card.json` 为准），必填字段是 `name`、`description`、
`supportedInterfaces`（有序数组，首项优先）、`version`、`capabilities`、
`defaultInputModes`、`defaultOutputModes`、`skills`；可选
`provider`、`securitySchemes`、`securityRequirements`、`signatures`
（JWS 签名）、`iconUrl` 等。

```json
{
  "name": "合同审阅 Agent",
  "version": "1.4.0",
  "capabilities": { "streaming": true, "pushNotifications": true },
  "skills": [
    { "id": "clause-risk", "name": "条款风险定位",
      "inputModes": ["text/plain"] }
  ],
  "supportedInterfaces": [
    { "protocolBinding": "jsonrpc", "url": "https://a.example/rpc" }
  ]
}
```

这张卡是**信任决策的输入**，不是广告页：`capabilities` 决定你能不能
用流式与推送，`skills` 决定该不该把任务派给它，`signatures` 用来校验
卡片没被篡改。工程上和「工具描述要当代码审」是同一件事（见工具供应链
风险篇）。

## 三、Task：九态状态机是这套协议的心脏

v1.0 的 `TaskState` 是 **9 个带前缀的枚举**：
`TASK_STATE_UNSPECIFIED`（协议默认值，代表未设置）、`SUBMITTED`、
`WORKING`、`COMPLETED`、`FAILED`、`CANCELED`、`REJECTED`、
`INPUT_REQUIRED`、`AUTH_REQUIRED`；其中 `COMPLETED / FAILED / CANCELED /
REJECTED` 是终止态。裸小写取值（如 `submitted`、`input-required`）
属 v0.3.x，读到就说明对端还没升到 1.0。

```mermaid
stateDiagram-v2
    [*] --> SUBMITTED: SendMessage 受理
    SUBMITTED --> WORKING: 对端开始规划执行
    WORKING --> INPUT_REQUIRED: 缺信息或要人确认
    INPUT_REQUIRED --> WORKING: 同 taskId 补一轮
    WORKING --> AUTH_REQUIRED: 需要用户完成授权
    AUTH_REQUIRED --> WORKING: 授权回补后继续
    WORKING --> COMPLETED: 产出 Artifact
    WORKING --> FAILED: 执行失败
    SUBMITTED --> REJECTED: 不接单
    WORKING --> CANCELED: CancelTask
    COMPLETED --> [*]
```

`INPUT_REQUIRED` 与 `AUTH_REQUIRED` 是这套状态机最有价值的两个状态：
它们承认**Agent 的任务不是纯函数**——中途会需要人类补一句、或者去
OAuth 一下。这正好接上站内[Agent 服务化](/ai/advanced/agent/13-agent-serving/)
里「人工审批要落事件日志、重放时读结论」那条纪律：跨系统时，这个
「等待人」的状态必须由协议表达，而不是靠调用方死等 HTTP 响应。

## 四、Message / Part / Artifact：内容怎么装

- **`Message`**：一轮通信，必填 `messageId`、`role`、`parts`，
  另有 `taskId`、`contextId`、`referenceTaskIds`、`metadata`；
  `contextId` 用来把多个 Task 串进同一段对话上下文。
- **`Part`**：内容块。规范原文要求 **MUST contain exactly one of
  `text`、`raw`、`url`、`data`**，外加 `mediaType` / `filename` /
  `metadata`。也就是说一个 Part 要么是文本、要么是内联字节、
  要么是一个外链、要么是一个结构化对象——**不做混合**。
- **`Artifact`**：定义就是 *"represent task outputs"*——**任务的产物**，
  和过程消息分开。这个区分很关键：聊天历史会被压缩、会被截断，
  产物要被持久化并交付给上游。别把结果塞在最后一条 Message 里。

v1.0 相对 0.3.x 的一处破坏性变更：`Part` 与流式事件取消了内联的
`kind` 判别字段。

## 五、三条回包通道与三套传输绑定

指导原则原文是 *"Reuse existing, well-understood standards (HTTP,
JSON-RPC 2.0, Server-Sent Events)"*。v1.0 并列提供 **JSON-RPC、gRPC、
HTTP+JSON/REST** 三套规范绑定（另允许自定义绑定），11 个核心操作里
最常打交道的是 `SendMessage`、`SendStreamingMessage`、`GetTask`、
`ListTasks`、`CancelTask`、`SubscribeToTask`、`GetExtendedAgentCard`。

拿结果有三条通道，按任务时长选：

| 通道 | 适用 | 代价 |
| --- | --- | --- |
| 同步 `SendMessage` | 秒级小任务 | 长任务把连接挂住，超时即失明 |
| 流式 `SendStreamingMessage`（SSE） | 要给用户看进度 | 断线要能 `GetTask` 兜底 |
| 推送通知（webhook） | 分钟级以上/离线任务 | 要暴露回调端点并验签 |

流式事件只有两类：`TaskStatusUpdateEvent`（状态变了）与
`TaskArtifactUpdateEvent`（产物追加了）。**没有「逐 token」事件**——
A2A 传的是任务状态与产物，不是对方模型的原始输出流，这符合「对端是
黑盒」的定位；逐 token 的体验属于你自己的前端那一层。

## 六、什么时候不该上 A2A

这一节是编者判断，不是规范内容：

- **同一个进程里的分工**用子代理（独立上下文、只回结论）就够，
  加一层 HTTP + 状态机只会增加故障面（见子代理篇）；
- **同一个团队自研的多 Agent** 优先用自家任务系统与消息总线——
  协议是为**跨组织、跨语言、不可信对端**准备的（团队协议篇讲的
  `request_id` 配对逻辑，A2A 用 `taskId` + 状态机实现了一遍）；
- 但一旦要**接入外部 Agent**（供应商的、集团兄弟系统的），
  没有共同的状态机与卡片格式，你的重试、超时、审计就得为每家重写。

## 高频追问速答

- **官方 SDK 有哪些？** 规范站点列 Python（`pip install a2a-sdk`）、
  Go、Java、JS（`@a2a-js/sdk`）、.NET、Rust 六个，另有 samples 与 CLI。
- **A2A 会不会取代 MCP？** 官方口径是互补且「Use both」，规范附录 B
  专门写 Relationship to MCP；站点还提供把 A2A Agent 表达成 MCP
  Resource 的做法。
- **对端返回 `INPUT_REQUIRED` 算什么？** 不是失败，是**待人工**——
  应该把它当成一次审批挂起，带着 `taskId` 续聊，而不是重发任务。

## 小结

- A2A 管「Agent↔Agent」，MCP 管「Agent↔工具」；官方定位一横一竖。
- 三件套撑起互操作：**Agent Card**（发现与信任）、**Task 九态**
  （生命周期，含两个「等人」态）、**Artifact**（产物与过程分离）。
- 回包按任务时长选：同步 / SSE 流式 / webhook 推送；流式只有状态与
  产物两类事件，没有逐 token。
- 同进程别上协议；跨组织、跨语言、不可信对端才是它的主场。
