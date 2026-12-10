---
title: 该不该做成 Agent：动手前的分档判断
description: 单次调用、固定 workflow、自主 Agent 三档形态，五个现成 workflow 模式，以及上 Agent 的三条判据
level: basic
---

本层第一篇不讲怎么写循环，先讲**什么时候不该写这个循环**。因为最常见的第一
个错误不是把 Agent 写崩，而是**把不该做成 Agent 的活儿做成了 Agent**。两家
官方工程材料在这件事上的口径高度一致，值得原文记住。

## 先把定义钉住：差别在控制流归谁

Anthropic《Building effective agents》（2024-12-19）：

- 「**Workflows** are systems where LLMs and tools are orchestrated through
  predefined code paths.」
- 「**Agents**, on the other hand, are systems where LLMs dynamically direct
  their own processes and tool usage, maintaining control over how they
  accomplish tasks.」

OpenAI《A practical guide to building agents》（2025-04）从反面划线：
「Applications that integrate LLMs but don't use them to control workflow
execution—think simple chatbots, single-turn LLMs, or sentiment
classifiers—are not agents.」

一句概括：**两者的成分一样（都在调模型、调工具），区别只在「下一步做什么」是
代码写死的还是模型当场决定的**。所以「我们用了大模型」不等于「这是个 Agent」，
「这是固定流程」也不等于「这里没模型」。

> 归属注意：Anthropic 把 workflow 与 agent 都算进 agentic systems 这个大类，
> OpenAI 则把模型不控制流程执行的应用直接划到 agent 之外。分类边界不同，
> 面试里引用时要说清是哪家的口径。

## 三档形态，按「步骤能不能预见」分

| 档位 | 谁决定下一步 | 适合 | 失效方式 |
| --- | --- | --- | --- |
| 单次调用（+检索、+示例） | 没有下一步 | 输入输出形状固定 | 需要多步就接不住 |
| 固定 workflow | 代码 | 步骤可枚举、分支可穷举 | 遇到计划外的线索只能失败 |
| 自主 Agent | 模型 | 路径依赖、事先列不全步骤 | 成本、延迟、错误复利 |

Anthropic 的建议是**从最简开始，必要时才加复杂度**，而且明确把「干脆不做
agentic 系统」算作一种正常结论：「When building applications with LLMs, we
recommend finding the simplest solution possible, and only increasing
complexity when needed. This might mean not building agentic systems at
all.」同文还给了落地次序：「Start with simple prompts, optimize them with
comprehensive evaluation, and add multi-step agentic systems only when
simpler solutions fall short.」

## 五个现成的 workflow 模式

上 Agent 之前，这五种形态多半已经够用。名字就是原文的小节标题：

1. **Prompt chaining**：「decomposes a task into a sequence of steps, where
   each LLM call processes the output of the previous one」——把任务切成串行
   台阶，中间还能插程序检查（gate）。
2. **Routing**：「classifies an input and directs it to a specialized
   followup task」——先分类再分流，常见问题各走各的专用提示词。
3. **Parallelization**：两个变体，「**Sectioning**」把任务切成独立子块并行跑，
   「**Voting**」同一件事多跑几次取共识——用于覆盖度与置信度。
4. **Orchestrator-workers**：「a central LLM dynamically breaks down tasks,
   delegates them to worker LLMs, and synthesizes their results」——中心模型
   现场拆任务派下去。这已经是 Agent 的前一步：**子任务由模型定，但整体只有一
   轮分解与一次汇总**，没有开放循环。
5. **Evaluator-optimizer**：「one LLM call generates a response while another
   provides evaluation and feedback in a loop」——一个写一个评，适合「质量靠
   评审拉上来」的产出。

判断线索：如果你的流程能画成**固定的有向图**（哪怕某个节点由模型现场决定
分支），它就是 workflow；如果图本身要在运行中被写出来、而且步数不可预先 bound
住，才轮到 Agent。

## 三条判据：什么时候确实该上 Agent

OpenAI 那本指南在第 6 页给了收口式的判据，先验证再动手：「Before committing
to building an agent, validate that your use case can meet these criteria
clearly. Otherwise, a deterministic solution may suffice.」三条是：

- **复杂决策**（complex decision-making）：要综合的变量多到写不出规则；
- **规则难维护**（difficult-to-maintain rules）：规则本身增长快、改不动；
- **重度依赖非结构化数据**（heavy reliance on unstructured data）：输入天生不
  是表格与枚举。

同页第 5 页那句更适合当反面教材使用：「Unlike conventional automation, agents
are uniquely suited to workflows where traditional deterministic and
rule-based approaches fall short.」——**先证明确定性方案接不住，再谈自主性**。

## 代价怎么说才不越界

两家都只给了定性权衡，没给数字。可引用的原句是：「Agentic systems often
trade latency and cost for better task performance」，以及「The autonomous
nature of agents means higher costs, and the potential for compounding
errors.」

**截至本文写作（2026-12），这两份官方材料里没有任何「Agent 比 workflow 贵
多少 / 慢多少」的量化结论**，所以凡看到具体倍数的说法，都要先问出处。正确
的做法是自己测：同批任务各跑 N 次，记三个数——成功率、端到端延迟分位、单任务
token 成本，再比档位。这也是本站题库里「评测」与「可观测性」两篇要解决的问题。

## 决策顺序

```mermaid
flowchart TD
    A[拿到一个需求] --> B{一次调用<br/>+检索能答吗}
    B -- 能 --> C[停在单次调用]
    B -- 不能 --> D{步骤能枚举吗}
    D -- 能 --> E[固定 workflow<br/>选五个模式之一]
    D -- 不能 --> F{错误复利能兜住吗<br/>有预算/闸门/回滚}
    F -- 能 --> G[自主 Agent<br/>循环 + 护栏]
    F -- 不能 --> H[退回 workflow<br/>把不可预见的部分交人]
```

最后一条边是本篇的重点：**兜不住复利错误时，退回固定流程并把开放性交给
人**，而不是硬加更多自主性。

## 高频追问速答

- **「被模型升级淘汰」怎么防？** 这篇材料本身给了示范：页面后来加了一句
  「Much of the tooling landscape described in this post has changed since
  December 2024」。所以形态选择要当成每次评测后的**复判**，而不是立项时的
  终身决定；引用外部结论时注明它的版本时点。
- **「我们这是 Agent 还是工作流」争论不休怎么办？** 用那句可操作判据：下一步
  由代码决定还是由模型决定。争论多半停在「我们调了几次模型」这种无关维度上。
- **「固定流程不够灵活，是不是直接上 Agent 更省事？」** 中间那一档通常才省
  事：orchestrator-workers 让模型现场拆任务但只有一轮分解，既有灵活性又不会
  开放循环。省不掉的是「步数有上界」这件事。

## 小结

- 分档判据只有一个：**下一步做什么由代码决定还是由模型决定**；成分相同、
  控制流归属不同。
- 从最简开始是官方建议，「不做 agentic 系统」是合法结论；五个 workflow 模式
  覆盖大多数场景，orchestrator-workers 是 Agent 前的最后一档。
- 上 Agent 的三条判据（复杂决策 / 规则难维护 / 依赖非结构化数据）要逐条验证；
  代价只有定性口径，没有官方倍数——自己测。
