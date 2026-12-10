---
title: 人在环路审批流
description: 问出去之后会发生什么——审批当状态、截止与升级、审批疲劳、结论落账与撤销
level: advanced
core: true
---

## 核心一句话

> Both applications illustrate how agents add the most value for tasks that
> require both conversation and action, have clear success criteria, enable
> feedback loops, and integrate meaningful human oversight.
> （这两类应用说明：Agent 最有价值的场景，是同时需要对话与行动、有清晰成功标准、
> 能形成反馈闭环、并且**嵌入了有意义的人工监督**的任务。）
>
> —— Anthropic《Building effective agents》附录 1，2024-12-19 发布、
> 2026-10-09 更新，访问于 2026-12-10

「让人看一眼」这件事，写起来是一行回调，跑起来是一条状态机。
[权限系统](/ai/basic/agent/03-permission/)讲清了**该不该问**
（硬拒绝 → 规则匹配 → 用户审批三道闸门），
[流式与中断](/ai/intermediate/agent/17-streaming-interrupt/)给了**怎么问**
（`canUseTool` 回调、`permissionMode`、拒绝时可带 `interrupt=True`）。
这一篇管的是剩下的那一大段：**问题问出去之后，人会迟到、会不在、会点错、
会一路乱点，而进程可能会死**。

## 问题：回调假设了人就在旁边

进程内实现的审批长这样：

```python
def run_tool(tc):
    if needs_approval(tc):
        ok = ask_user_popup(f"Allow {tc.name}?")   # 阻塞等一个活人
        if not ok:
            return denied("user rejected")
    return execute(tc)
```

四个假设在生产上不成立：

1. **人随时在线**：真实审批间隔是几分钟到几天，函数阻塞在这儿，进程一重启，
   这个「等人」就永远悬着；
2. **一次只等一个人**：任务有五十步，就弹五十次窗，人会开始不看内容点同意；
3. **问句本身可信**：`f"Allow {tc.name}?"` 里塞的是模型生成的文本，而模型可能
   正被外部内容注入（护栏篇那条红线在这里同样成立）；
4. **答复只影响这一步**：批过一次的结论没有落账，重放时会再问一遍，
   或者更糟——没问就跑了。

Anthropic 那句话里的 meaningful human oversight，重点是 **meaningful**：
监督要发生在看得到关键信息的地方，而不是每步一个「继续吗」。

## 解决方案：把审批做成状态机，而不是回调

```mermaid
stateDiagram-v2
    [*] --> PENDING: 请求发出（带依据快照）
    PENDING --> APPROVED: 人点了同意
    PENDING --> REJECTED: 人点了拒绝
    PENDING --> ESCALATED: 初超时 → 通知上级
    ESCALATED --> APPROVED
    ESCALATED --> AUTO_REJECTED: 延长窗口再超时
    APPROVED --> [*]: 执行（副作用在中断点之后）
    REJECTED --> [*]
    AUTO_REJECTED --> [*]
```

Temporal 的官方设计模式页已经把这套形状写成代码，四条值得照抄：

- **等待带截止**：`workflow.wait_condition(lambda: approved, timeout=...)`，
  超时就把状态判成 `REJECTED`（示例里状态取 `PENDING`/`APPROVED`/`REJECTED`，
  另一示例加了 `TIMEOUT`），而不是无限等；
- **信号只能改状态、不能返回值**：官方注释写得很清楚——
  *"A Signal handler mutates the Workflow state but cannot return a value."*
  要「点完就拿到结果」得用 Update，只想读当前状态用 Query；
- **升级是一等公民**：`EscalatingApprovalWorkflow` 的形状是「初窗口超时 → 跑一个
  通知活动 → 再等 24 小时 → 仍无答复就 `Escalation timeout - auto-rejected`」；
- **截止可以被续**：Updatable Timer 模式收 `extendDeadline` 信号，但只在
  「既没批也没拒」时才更新唤醒时间。

这四条正是 Agent 审批流缺的那一半：**问完之后的时间轴**。

## 工作原理

### 一、等待要能穿越重启：审批挂在哪一层

进程内挂起和持久挂起的差别，就一句：**等人这件事必须写成数据**。

| 实现层 | 等待怎么表达 | 进程重启后 |
| --- | --- | --- |
| 阻塞回调 | 一个还挂在调用栈上的函数 | 请求丢失，任务悬死 |
| 内存 Future | 一个待 resolve 的对象 | 同上，且没人知道它存在 |
| 持久状态机 | `state = PENDING` + 截止 + 依据快照 | 重新加载后继续等，超时照样升级 |

配合[可恢复执行](/ai/advanced/agent/23-durable-execution/)那条纪律——
**恢复会重跑代码，不会重跑事实**——审批请求发出、答复到达这两件事都要各落一条
事件，恢复时先查账本再决定要不要再问。13 篇 §四最后一条讲的就是这个：
「危险动作走人工确认，一旦人点了头，确认结果也要落进事件日志，重放时直接读结论
而不是再问一次人」。

框架侧的具体形状：LangGraph 的 `interrupt()` 必须配 checkpointer 与
`thread_id`，payload 要能 JSON 序列化；静态断点用 `interrupt_before` /
`interrupt_after` 在 `compile()` 时声明，恢复时把输入传 `None` 即可。

### 二、批的是哪一步：计划、动作，还是模式

三档粒度，代价完全不同：

| 粒度 | 审批对象 | 问几次 | 风险 |
| --- | --- | --- | --- |
| 批计划 | 一份有序清单（`plan` 模式就是这个） | 一篮子一次 | 计划与执行偏离时批过的已不算数 |
| 批动作 | 每次工具调用 | 每步一次 | 疲劳 → 盲点同意 |
| 批模式 | 「这类文件随便改」「这类只读工具不用问」 | 一次性升档 | 一次授权被当成永久授权 |

判据落在**可逆性与影响面**，不是步骤数：改本地草稿可以批计划，删生产数据必须
批动作，读文件根本不该问。站内
[任务规划 TodoWrite](/ai/intermediate/agent/01-todo-planning.mdx)的清单在这里
多了一个用途——它就是「批计划」那档的载体：没有结构化计划，人只能逐工具看，
退化成批动作。

**批计划之后还要有对账**：执行偏离计划（多改了一个文件、越过一个目录）时，
原批准不再覆盖，必须重新问一次。偏离检测本身是个机械活——比对计划里的路径集
与实际写入集。

### 三、审批疲劳：把「问」当成预算来管

五十次弹窗之后，第51次一定被盲点。可执行的三条：

1. **同一轮只问一次**：把这一轮所有待批动作聚成一张卡片，一次同意/一次拒绝；
   教学版和多数 CLI 都是一条一弹，这是最容易被用户骂的地方；
2. **给「这一类以后别再问」**：只作用于明确范围（同一工具 + 同一参数模式 +
   同一会话），并且要显示出来「已放权了什么」——放权记录不可见等于暗改安全策略；
3. **不可逆动作不参与批量**：外部可见（发消息、提 PR、下单、删远端资源）的动作
   永远逐次，哪怕前面十条都批过。Claude Code 把这一点做成了显式档位——
   `permissionMode` 的取值 `default` / `dontAsk` / `acceptEdits` / `plan` /
   `auto` / `bypassPermissions`（17 篇已列）——**从 `acceptEdits` 往上就是
   放权换速度**，而 `bypassPermissions` 属于「出事不负责」档，只能出现在沙箱里。

### 四、给审批人看什么：这是界面工程，不是日志转储

审批卡片要回答四个问题，缺一个人就只能凭感觉点：

| 该出现的信息 | 为什么必须有 | 反面样子 |
| --- | --- | --- |
| 动作本身（工具名 + 关键参数） | 决定批不批的最小事实 | 只有「Agent 想继续，同意吗」 |
| 影响面（哪些文件/哪张表/哪个外部对象） | 判断波及范围 | 「将修改一些配置」 |
| 可逆性与撤销路径 | 决定要不要额外小心 | 不提撤销，批完才发现删的是原表 |
| 依据来源（哪份输入/哪条检索结论） | 让人能查是不是被注入带偏 | 把模型自述当依据贴上去 |

最后一行容易被忽略但最要紧：**外部内容可能正躺在审批文案里**。工具沙箱篇那条
「外部内容是数据不是指令」在这里的延伸是——**外部内容也不是给审批人看的结论**。
卡片要把「模型声称要做什么」与「系统实测将要发生什么」分两栏，后者由执行器生成
（干跑/预览 diff），不接受模型自述。

### 五、结论落账与撤销

批准不是终点。四件事必须落库：

```text
approval_id   谁批的（身份，不是会话）
decided_at    什么时候批的
subject_hash  批的是哪一份依据（计划/参数/影响面的指纹）
scope+ttl     放权范围与到期时间（无期限 = 事故伏笔）
```

`subject_hash` 承担「批过的是不是现在这个」的判定：依据变了（计划被改、目标表
换了）就必须重新问，否则审批成了空转。撤销要有独立动作——批了之后发现判断错了,
出路是补偿而非回滚（13 篇 §四的两步法、
[变更上线与回滚](/ai/advanced/agent/22-agent-rollout/)的回滚前三问都在这一层）。

## 走查：一条「先清库再导入」的完整链路

场景：Agent 接到「把老库的会员数据迁到新表」，第 4 步是 `DROP TABLE`。

| 时刻 | 发生什么 | 做错的表现 |
| --- | --- | --- |
| T0 | 计划卡片列出七步，`DROP` 标为不可逆、要单独批 | 只给一句「需要你的许可」 |
| T1 | 前六步跑完，审批请求落账：`PENDING` + 截止 4 小时 + 影响面（行数/表名/备份位置） | 弹窗发在已断开的会话里，任务悬死 |
| T2 | 审批人去开会；Agent 进程被重启 | 恢复时从头跑一遍，前六步副作用重复 |
| T3 | 恢复读账本：`PENDING`，于是继续等，不重发重复请求 | 又问一次，人看到两条一模一样的卡片 |
| T4 | 4 小时超时 → 升级给 owner，再等 24 小时 | 超时直接放行，或超时后无声失败 |
| T5 | owner 批准，结论落账（含 `subject_hash`） | 只把「批了」记在内存 |
| T6 | 执行前发现目标表被改过 → `subject_hash` 不匹配 → 重新问 | 按原批准执行，删了另一张表 |
| T7 | 重放/回归跑同一条任务：读账本直接跳过询问 | 又弹一次，测试环境里没人点，流水线卡死 |

## 最小可用的审批层

站内教学版没实现这一层（`s03` 的权限只做进程内 `input()` 询问），给一份能照着
加的骨架：

```text
.approvals/<id>.json      # 一条审批一个文件
.request  request_approval(action, impact, evidence, deadline) -> id
.poll     poll_approval(id) -> PENDING | APPROVED | REJECTED | ESCALATED

# 记录字段
status, requested_at, decided_at, approver
subject_hash              # 依据指纹，变了要重问
scope, ttl                # 放权范围与到期
evidence_ref              # 大依据存外部，只留引用
```

四条硬约束：**写入带锁**（同站内 06 篇的消息文件锁）；**`evidence_ref` 用引用
不用内容**（与知识共享篇「引用优于内容」同一条）；**默认超时是拒绝而不是放行**；
**放权必须可见可撤销**（列出「当前已免问」的清单，且带 `ttl`）。

## 自查清单

- 审批请求发出后进程重启，这个等待还在吗？会不会重复问或永远悬着？
- 一次任务平均弹几次窗？有没有批量档？不可逆动作有没有被排除在批量之外？
- 卡片上的「将要发生什么」是模型自述，还是执行器实测的干跑结果？
- 批准结论落在哪里？重放同一条任务时会不会二次询问？
- 放权记录对读者可见吗？有到期时间吗？谁能撤销？
- 超时的默认取向是拒绝、升级，还是悄悄放行？

## 要点备忘

- 审批是状态机不是回调：`PENDING / APPROVED / REJECTED / ESCALATED` + 截止 +
  依据快照，才能穿越进程重启
- 信号只能改状态、不能返回值（Temporal 原话）；要同步拿决策用 Update，只读状态
  用 Query——Agent 侧对应「异步审批 / 立即决策 / 查看待批」三种接口
- 批计划、批动作、批模式三档，按可逆性与影响面选，不按步骤数选；批过计划之后
  要对账偏离
- 审批疲劳是安全缺陷：同轮聚合一次问、放权范围显式、不可逆动作永不批量
- 依据要分栏：模型声称 vs 执行器实测；外部内容不进审批文案的结论位
- `subject_hash` 决定「批过的是不是现在这个」，放权必须带 `scope` 与 `ttl`

## 延伸阅读

- Anthropic《Building effective agents》Agents 一节与附录 1（人工监督与
  stopping condition）：<https://www.anthropic.com/research/building-effective-agents>
- Temporal 设计模式《Approval》《Updatable Timer》（等待带截止、升级、可续期
  三份可运行示例）：<https://docs.temporal.io/evaluate/design-patterns>
- LangGraph《Interrupts》（`interrupt()` / `Command(resume=...)` /
  恢复时节点从头重跑）：<https://docs.langchain.com/oss/python/langgraph/interrupts>
- 站内上游：[权限系统](/ai/basic/agent/03-permission/)（该不该问）、
  [Agent 护栏](/ai/basic/agent/05-guardrails/)（注入与越权面）、
  [流式与中断](/ai/intermediate/agent/17-streaming-interrupt/)（`canUseTool` 与
  打断语义）、[可恢复执行](/ai/advanced/agent/23-durable-execution/)（等待怎么
  落进重放模型）
- 下一步：批了之后怎么安全落地与回滚，见
  [变更上线与回滚](/ai/advanced/agent/22-agent-rollout/)
