---
title: 可恢复执行
description: 长跑 Agent 崩了怎么接上——重放执行模型、超步检查点、历史膨胀，以及恢复时最贵的三个坑
level: advanced
core: true
---

## 核心一句话

> The result is identical to an execution that never crashed.
> （结果和一次都没崩过的执行完全一致。）
>
> —— Temporal 官方文档《Event History》对 History Replay 的收尾结论，
> 访问于 2026-12-10

[Agent 服务化](/ai/advanced/agent/13-agent-serving/)给过一条做法：把恢复点做在
**轮次边界**上，每完成一轮打一个检查点，恢复时从最后一个检查点加载而不是从进程
内存。这一篇讲那句话**背后的执行模型**——为什么恢复容易做错、做对了长什么样、
以及 Agent 场景独有的三个坑。判断标准很硬：一个跑四十分钟的 Agent 任务，在
第三十七分钟把机器拔掉，重启之后它应该接着往下走，而不是把前三十六分钟里
已经发出去的邮件、已经扣掉的款、已经问过的审批再做一遍。

## 问题：状态在内存里，事实没地方放

教学版的循环是这个形状（站内 s01 起一路到 [综合 Harness](/ai/advanced/agent/09-comprehensive-agent/) 都是）：

```python
messages = [user_prompt]
for _ in range(MAX_TURNS):
    resp = llm(messages, tools=TOOLS)
    messages.append(resp)
    if resp.stop_reason != "tool_use":
        break
    for tc in resp.tool_calls:
        messages.append(run_tool(tc))   # 副作用发生在这里
```

它有三处「一崩就没」的地方：

1. **`messages` 只在进程内存里**——重启后连「跑到第几步」都不知道；
2. **循环的进度是隐式的**——没有「这一步做完了」的显式记录，恢复时只能猜；
3. **副作用和决策混在同一段代码里**——重放这段代码就会重放副作用。

常见的两种补救都不对：

- **「从头重跑一遍」**：模型输出是非确定的，重跑不仅多花钱，还会把已经发生的
  副作用再做一遍（13 篇 §三那句「『重跑一遍』在 Agent 上是错的」说的就是这个）；
- **「每一步都 try/except 记日志」**：日志有了，但没人按日志恢复——日志只是给人
  看的，不是给执行器用的。

Durable execution（可恢复执行）补的是第三条：**把「已发生的事实」变成执行器的
输入**，让恢复这件事由框架驱动，而不是由人读日志驱动。

## 解决方案：三条纪律

```mermaid
flowchart LR
    A[① 事实外置<br/>append-only 事件历史] --> D[恢复 = 重放到最后边界<br/>再继续]
    B[② 决策可重放<br/>同输入同调用序列] --> D
    C[③ 副作用外推<br/>LLM/IO/随机全放进活动] --> D
```

| 纪律 | 含义 | 违反后的症状 |
| --- | --- | --- |
| 事实外置 | 每次工具调用、每个模型响应都落成一条不可变记录，带序号 | 恢复时不知道哪些已完成 |
| 决策可重放 | 编排代码给定同样输入必须发出同样的调用序列 | 恢复走到岔路上，前后不一致 |
| 副作用外推 | 非确定操作（模型调用、网络、时钟、随机）放进可重试的单元 | 重放 = 重复扣款 |

Temporal 对第二条写得很直白（原文）：

> Workflow code must be deterministic to support replay. To handle
> non-deterministic operations like API calls, LLM/AI invocations, database
> queries, and other external interactions, put them in Activities.

注意它把 **LLM/AI 调用直接列进了「非确定性操作」**——这不是修辞，是硬约束：
把 `llm(...)` 写在编排代码里，就等于把一次掷骰子写进了本该可重放的决策路径。

## 工作原理

### 一、重放（replay）怎么就提供了持久性

Temporal 文档把恢复拆成四步，逐条对得上 Agent 循环：

| 步骤 | Temporal 的说法 | Agent 侧对应 |
| --- | --- | --- |
| 1 原始执行 | Worker 发出的 Commands 落成 Event History 里的事件 | 每轮模型响应与工具结果落 `events.jsonl` |
| 2 Worker 崩 | Workflow Task Timeout（默认 10 秒）到期，服务端记 `WorkflowTaskTimedOut` 并重排任务 | 租约过期，别的实例接管这个会话（13 篇的单写者租约） |
| 3 历史重放 | 新 Worker 取事件历史，用原始输入重跑代码；重放期产生的 Commands **与历史比对而不是真的发出**，所以 Activity 不会重跑，直接取 `ActivityTaskCompleted` 里存的结果 | 恢复时不重发已完成的模型调用与工具调用，只把记录里的结果灌回状态 |
| 4 继续执行 | 越过崩溃点后历史里没有可比对的事件，Commands 才真正发出，直到结束 | 从「下一步还没做」处继续 |

关键在第 3 行那句 **「比对而不发出」**：重放不是「假装跑一遍」，而是**把已经
发生过的事实回放成状态**。这也是为什么它可以做到「和没崩过一样」——只要副作用
全部待在 Activity（Agent 里就是工具执行单元）里。

### 二、超步边界：检查点该打在哪

13 篇说「轮次边界」，但边界要给到多细？LangGraph 给的答案是**超步（super-step）**
（官方原文口径）：每个超步边界存一次检查点，一个超步就是图的一次「tick」，
该步被调度的节点全部执行完（可能并行）；顺序图 `START -> A -> B -> END` 在
输入、A、B 处各有一个超步，各产一个检查点——**只能从超步边界恢复**，
time travel 同理。

落到 Agent 循环，超步 = 「一次模型响应 + 这一响应派生的全部工具结果」。
这个粒度比「整轮」更实用，因为它允许你在**同一轮的多个工具之间**存盘：

```python
# 每个工具结果落一条事件；全部回填后才算一个超步边界
for tc in resp.tool_calls:
    ev.log("tool_started", tc.id)
    out = run_tool(tc)                 # 副作用只在活动里
    ev.log("tool_done", tc.id, out)
    persist(messages=messages, cursor=(turn, tc_index))  # 边界存盘
```

踩坑点：**边界不是越细越好**。每存一次盘都在写记录，Agent 一轮几十个工具调用
时，把边界打在每个 token 上是自杀；打在整个任务结束等于没打。超步是既能让恢复
「少重跑」又不会把 I/O 打爆的折中。

### 三、恢复时最贵的一刀：中断点之前的副作用会重跑

这是 Agent 场景独有、且官方文档明确点出的陷阱。LangGraph 的
`interrupt()`（把执行暂停等人回答）恢复时的语义是：

> The value passed to `Command(resume=...)` becomes the return value of the
> `interrupt()` call, and **the node restarts from its beginning**.

也就是说：恢复不是从 `interrupt()` 那一行继续，而是**整个节点从头再跑一遍**，
只有 `interrupt()` 的返回值被换成人的答复。于是这个写法是 bug：

```python
def dangerous_node(state):
    send_email(state["draft"])          # 恢复时会再发一次
    ok = interrupt("Confirm the send?") # 人点了「确认」
    return {"sent": ok}
```

正确做法是把副作用挪到中断点**之后**，让恢复重跑的那段路径只包含纯计算：

```python
def safe_node(state):
    ok = interrupt("Confirm the send?") # 先问，纯计算在前
    if not ok:
        return {"sent": False}
    send_email(state["draft"])          # 只有批过才执行，重跑也到此为止
    return {"sent": True}
```

站内 [流式与中断](/ai/intermediate/agent/17-streaming-interrupt/)那条
「批准结论要落事件日志（重放时不再问第二次）」讲的是同一件事的另一面：
**重放会重跑代码，不会重跑事实**。事实（已批、已发、已扣）必须落在记录里，
代码跑到那里时读记录。

恢复的机制侧细节（`thread_id`、`Command(resume=...)`、超时与升级）见
[人在环路审批流](/ai/advanced/agent/24-human-in-the-loop/)。

### 四、历史会膨胀：durable 不是免费的

重放模型有代价，而且上限是写在文档里的硬数：

| 约束（Temporal 文档数值） | 数值 | Agent 侧含义 |
| --- | --- | --- |
| 单次执行的 Event History 上限 | 51,200 个事件 或 50 MB | 长会话不可能只靠一个执行体 |
| 单个 payload 上限 | 超过 2 MB 可能导致执行被终止 | 大产物**绝不能**当参数/返回值传 |
| 官方建议的实际工作区间 | 单次执行不超过「几千个事件」 | 事件多了重放本身会超时 |
| 缓解手段 | Continue-As-New：原子地结束当前执行、以同一 Workflow Id 开新的；过渡期信号不丢（服务端缓冲给新执行）；先确保 handler 跑完（`workflow.all_handlers_finished`），SDK 提供建议函数（Python 是 `is_continue_as_new_suggested()`） | 就是「压缩上下文后换一段新账本」，见上下文工程篇 |
| 大数据的推荐做法 | Claim Check 模式：数据存在系统外部，只传标识符，用时再取 | 与[知识共享](/ai/advanced/agent/21-shared-knowledge/)那条「引用优于内容」是同一条纪律 |

这张表值得每个做 Agent 平台的人读两遍：**重放把「状态」变成了「日志」，而日志
是有体积的**。Agent 的日志体积增长比一般工作流更快，因为一条消息动辄几万 token
的上下文，全塞进历史必然撞 50 MB 与 2 MB 两道墙。正确姿势是把大内容放在外面
（文件、对象存储、记忆库），历史里只留引用与摘要——省的不只是存储，还有重放时间。

### 五、心跳与重试：判断「干掉的 Worker」和「慢的调用」

长工具（大构建、批量导出）跑着不动时，系统怎么知道它死了？Temporal 的答案是
**心跳**：在 Activity 选项里设 `heartbeat_timeout`（TypeScript 示例是
`startToCloseTimeout: '1h', heartbeatTimeout: '30s'`），服务端在超时内没收到心跳
就把该活动判为超时，再按重试策略重新排一次。

重试的默认值更要看清（官方列出的默认策略）：

```text
Initial Interval     = 1 second
Backoff Coefficient  = 2.0
Maximum Interval     = 100 × Initial Interval
Maximum Attempts     = ∞
Non-Retryable Errors = []
```

两条对 Agent 直接成立：

- **默认无限重试**。LLM 调用撞上 400（参数不合法、内容被拒）不是 transient
  故障，无限重试只会把配额烧光；`Non-Retryable Errors` 默认是空列表，等于
  「什么都不排除」，必须显式把确定性失败标成不可重试（对应站内错误恢复篇那张
  「可重试 / 不可重试 / 需要人」的三分类）。
- **心跳 ≠ 进度**。心跳只证明进程活着；恢复时仍需知道「跑到哪」，那就是事件
  序号 + 超步边界。

### 六、恢复语义分三档，别一律按最贵的那档做

| 档位 | 适用 | 成本 | 判据 |
| --- | --- | --- | --- |
| 整段重跑 | 纯只读的探索（检索、读文件、算指标） | 多花一次模型钱 | 无副作用、可容忍结论变化 |
| 从最后超步续 | 有写操作的多步任务 | 需要记录与游标 | 大部分生产任务 |
| 只补「已发出、结果未知」那一段 | 转账/下单这类不可重复动作 | 需要幂等键 | 13 篇 §四：Harness 生成 `call_id` 透传下游 |

一个常见误解要正过：**durable execution 不是 exactly-once**。它保证的是
「编排代码看起来像没崩过」，而副作用的恰好一次靠的是**幂等**（活动至少执行一次、
结果至多记一次）。把「重放」当成「回滚」用，是做平台时最贵的一课。

## 走查：四十分钟的任务在第三十七分钟断电

| 断电瞬间 | 只靠内存实现会怎样 | 按三条纪律应怎样 |
| --- | --- | --- |
| 模型调用返回后、工具执行前 | 整轮丢失，重跑 → 工具重复执行 | 读记录发现「响应已存、工具未跑」，只跑工具 |
| 第三个工具执行中（共五个） | 前两个重跑，第三个未知 | 前两个跳过；第三个用 `call_id` 查下游是否已生效 |
| 等人审批挂起中 | 回调对象丢失，任务永远悬着 | 审批是状态不是回调，恢复后继续等（人在环路篇） |
| 跑完但产物只在内存 | 全部丢失 | 产物落外部介质，历史里只留引用 |
| 历史已 4 万事件 | 撞 51,200 上限，执行被终止 | 提前 Continue-As-New，同一 ID 接新账本 |

## 最小可用的恢复层

站内教学版没实现这一层（s01 起的循环状态全在内存），给一份能照着加的骨架，
成本是一个 JSON 加一把锁：

```text
.runs/<run_id>/state.json    # cursor、预算、待确认项
.runs/<run_id>/events.jsonl  # append-only 事实：turn/step/tool/done

# 三个函数
resume(run_id) -> state      # 读最后超步边界，重建 messages
commit(step, payload)        # 事实落盘后才允许推进游标
needs_action(step) -> bool   # 用事件记录判「这段是否已经跑过」
```

四条硬约束：**先落盘再推进游标**（崩溃窗口里宁可重做也不漏做，重做靠幂等兜）；
**`run_id` 由调用方给**，别让模型生成（幂等键篇的老规矩）；**大内容不进记录**，
只进引用；**恢复入口只有一个**——`resume(run_id)`，不要在业务代码里散落
「如果崩了就怎样」的分支。

## 自查清单

拿自己现在的 Harness 逐条问，答不上来就是缺口：

- 进程被杀之后重启，任务是**接着跑**、**从头跑**还是**没了**？
- 「已完成的工具调用」这件事存在哪里？别人（另一个实例）能读到吗？
- 编排代码里有没有直接读时钟、取随机、发网络请求？（重放时会变）
- 中断/审批恢复时，节点会不会把中断点之前的副作用再执行一遍？
- 单次执行的状态体积有没有上限策略（换段、压缩、引用外置）？
- 重试策略有没有区分「瞬时故障」和「确定性失败」？无限重试有没有被关掉？

## 要点备忘

- 可恢复执行 = 事实外置 + 决策可重放 + 副作用外推；LLM 调用属于非确定操作，
  必须待在活动/工具单元里，不能写在编排代码里
- 重放的本质是「比对而不发出」：已完成的调用直接取记录里的结果，所以能做到
  「和没崩过一样」
- 检查点打在超步边界（一次模型响应 + 其全部工具结果），不是整任务结束，
  也不是每个 token
- 恢复会重跑代码，不会重跑事实：副作用一律放在中断点之后，事实一律读记录
- durable ≠ exactly-once：活动至少一次 + 幂等键才是副作用的恰好一次
- 历史有体积（51,200 事件 / 50 MB / 单 payload 2 MB），大内容走 Claim Check，
  长会话走 Continue-As-New

## 延伸阅读

- Temporal《Event History / How History Replay Provides Durable Execution》：
  <https://docs.temporal.io/encyclopedia/event-history>
- Temporal《Workflow Definition — Deterministic constraints》与
  《Retry Policies — Default values》：<https://docs.temporal.io/encyclopedia/retry-policies>
- LangGraph《Checkpointers — Super-steps》《Interrupts》：
  <https://docs.langchain.com/oss/python/langgraph/checkpointers>
- Anthropic 对生产 Agent 的同一口径（sandbox + guardrails + stopping condition）：
  <https://www.anthropic.com/research/building-effective-agents>（2024-12-19 发布，
  2026-10-09 更新，访问于 2026-12-10）
- 站内上游：[Agent 服务化](/ai/advanced/agent/13-agent-serving/)（轮次检查点与
  幂等键）、[后台任务](/ai/advanced/agent/03-background-tasks/)（生命周期与停滞
  看门狗）、[流式与中断](/ai/intermediate/agent/17-streaming-interrupt/)（断流是
  语义续写，不是断点续传——别和本篇混）
- 下一步：等待人类决策这条最长、最容易悬死的分支，见
  [人在环路审批流](/ai/advanced/agent/24-human-in-the-loop/)
