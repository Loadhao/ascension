---
title: 多 Agent 评测与失败模式
description: 一次跑对不算数——pass^k、终态判分，以及 14 种能被点名的协作失败
level: advanced
core: false
---

## 核心一句话

> The decision to use a multi-agent architecture should be driven by your evals.
> （要不要上多 Agent，该由你的评测说了算，而不是由架构图说了算。）
>
> —— OpenAI《Evaluation best practices》，访问于 2026-12-10

同一份官方文档紧接一句反向提醒：**Starting with a multi-agent architecture adds
unnecessary complexity that can slow down your time to production**（一上来就多
Agent 是白加的复杂度）。所以本篇不是教你怎么把多 Agent 搭得更花，而是教你**怎么
判它到底值不值**：单 Agent 时代的指标为什么不够、失败怎么命名、协作分为什么能
骗人。

## 问题：一次跑对不算数

单 Agent 的评测很容易自洽：给十道题，答对七道，70%。但多 Agent 系统一旦上线，
你看到的是另一种画面——同一个任务昨天走通、今天绕圈；两个 Agent 互相点头，最后
什么都没交付。

Anthropic 在《How we built our multi-agent research system》（2025-06-13 发布，
页面 dateModified 为 2026-10-09）里把根因说得很直白：

> Traditional evaluations often assume that the AI follows the same steps each
> time: given input X, the system should follow path Y to produce output Z. But
> multi-agent systems don't work this way... Instead, we need flexible
> evaluation methods that judge whether agents achieved the right outcomes while
> also following a reasonable process.

OpenAI 的说法是同一件事的工程版：**Generative AI is variable. Models sometimes
produce different output from the same input, which makes traditional software
testing methods insufficient for AI architectures.**

三份可复现的一手材料给出了换指标的必要性：

| 来源 | 关键读数 | 出处与版本 |
|---|---|---|
| τ-bench | 最强的 gpt-4o 函数调用 Agent 平均成功率 >60%，但 pass^8 掉到 <25% | arXiv:2406.12045v1（2024-06-17）§5.1 |
| MAST | 7 个 SOTA 开源多 Agent 系统的失败率区间是 41%–86.7% | arXiv:2503.13657v3（2025-10-26）摘要 |
| MultiAgentBench | Minecraft 场景里协调分 75.00、任务分 0.21 并存 | arXiv:2503.01935v1（ACL 2025）§5 |

三条合起来是本篇的立论：**平均成功率会掩盖不可靠，协调分会掩盖完不成任务。**

## 一、换指标：pass@k 与 pass^k 只差一个符号

τ-bench 是 pass^k 的原始出处，定义逐字如下：

> the community has defined the pass@k (pass at k) metric as the chance that at
> least one out of k i.i.d. task trials is successful ... For real-world agent
> tasks requiring reliability and consistency like customer service, we propose
> a new metric – pass^k (pass hat k), defined as the chance that all k i.i.d.
> task trials are successful, averaged across tasks.

| | pass@k | pass^k |
|---|---|---|
| 问的是 | k 次里**至少一次**成功 | k 次**全**成功 |
| 考的能力 | 发现能力（推理时多试几次总能撞上） | 可靠性与一致性 |
| 适用场景 | 代码生成有单元测试兜底 | 客服、履约这类要重复交付的任务 |

同一节还给出默认口径：**pass^1 = pass@1 = E[r] = E[c/n]**——第 1 次跑的平均成功率，
两者是同一个数。分叉从 k=2 才开始。

**一个必须避开的坑**：站内外的中文转述常把 pass^k 写成「成功率的 k 次方」。原文
没这种写法。论文给的是无偏估计量，分子分母都是**组合数**：

```python
from math import comb


def pass_hat(successes, trials, k):
    """pass^k 的无偏估计：C(c, k) / C(n, k)，再对任务取均值。"""
    return 0.0 if trials < k else comb(successes, k) / comb(trials, k)


# 十次里中八次：真按「任取八次全中」算，只有 2.2%
print(round(pass_hat(8, 10, 8) * 100, 1))   # 2.2
```

拿 `(c/n)**k` 去算会得到 16.8%，差了近八倍——这就是「照抄转述」和「回去看公式」
的差距。arXiv 的 HTML 渲染还会把组合数写成 `(c k)/(n k)` 这种丢符号的样子，
**别看渲染串就自己发明解释**。

τ-bench 补一句为什么这样考：同一任务的用户 prompt 与数据库迁移是固定的，随机性
只来自模型采样，所以 pass^k 测的是**语义等价、措辞不同的对话变体下还能不能稳定
守规矩**。这也是它对多 Agent 特别对症的原因：不确定性来自每一跳。

## 二、换判法：比对终态，而不是逐轮打分

指标换了，判分方式也得换。τ-bench 的做法是：

> We employ an efficient and faithful evaluation process that compares the
> database state at the end of a conversation with the annotated goal state.

正文解释了为什么这样才留得住对话的自由度：**the user may pose the same request
in different ways that result in the same end state of the database**——路径可以
不同，末态必须一致。Anthropic 独立给出同一条结论：**We found success focusing on
end-state evaluation rather than turn-by-turn analysis.**

判分口径本身也可以分层。τ²-bench 列了五种可选标准：DB check、status assertions、
natural language assertions、communication info check、action matching，并说明
telecom 域只用 assertion 函数判成没成。**「怎么算通过」是一项要显式写下来的设计，
不是默认值。**

## 三、失败要有名字：MAST 的三类十四种

《Why Do Multi-Agent LLM Systems Fail?》（MAST，arXiv:2503.13657）的方法论值得
先看清：作者从五个框架（HyperAgent、AppWorld、AG2、ChatDev、MetaGPT）采 150 条
轨迹，由六位专家标注，迭代做一致性校验，最终 **κ = 0.88** 才定稿；数据集
MAST-Data 另有 1600+ 条标注轨迹。产出的分类法是：

> This process identifies 14 unique modes, clustered into 3 categories:
> (i) system design issues, (ii) inter-agent misalignment, and
> (iii) task verification.

三类各自的原文定义：

| 类目 | 逐字定义 | 中文口径 |
|---|---|---|
| FC1 System Design Issues | Failures originate from system design decisions, and poor or ambiguous prompt specifications. | 规范、角色、终止条件在**设计层**就写坏了 |
| FC2 Inter-Agent Misalignment | Failures arise from a breakdown in critical information flow from inter-agent interaction and coordination during execution. | 关键信息在 Agent 之间**没流过去** |
| FC3 Task Verification | Failures involve inadequate verification processes that fail to detect or correct errors, or premature termination of tasks. | 没有校验，或校验本身是错的 |

```mermaid
flowchart TD
    A[一条失败轨迹] --> B{先看哪一层?}
    B -- 规范与角色写坏 --> FC1[FC1 系统设计<br/>FM-1.x]
    B -- 信息没流过去 --> FC2[FC2 智能体间错位<br/>FM-2.x]
    B -- 没验 / 验错 --> FC3[FC3 任务验证<br/>FM-3.x]
    FC1 --> D1["FM-1.3 步骤重复 15.7%<br/>FM-1.5 不知何时终止 12.4%<br/>FM-1.1 不遵守任务规范 11.8%"]
    FC2 --> D2["FM-2.6 推理与动作不一致 13.2%<br/>FM-2.3 任务跑偏 7.4%<br/>FM-2.2 不追问澄清 6.8%"]
    FC3 --> D3["FM-3.3 校验错误 9.1%<br/>FM-3.2 未校验或不完整 8.2%<br/>FM-3.1 提前收工 6.2%"]
```

十四种的名称与流行度（图注口径：**The percentages shown represent the prevalence
of each failure mode and category as observed in our analysis of 1642 MAS execution
traces**，注意分母是 1642，与摘要的 1600+ 不是一回事）：

| FM | 名称（逐字） | 占比 |
|---|---|---|
| FM-1.1 | Disobey task specification | 11.8% |
| FM-1.2 | Disobey role specification | 1.5% |
| FM-1.3 | Step repetition | **15.7%** |
| FM-1.4 | Loss of conversation history | 2.80% |
| FM-1.5 | Unaware of termination conditions | 12.4% |
| FM-2.1 | Conversation reset | 2.20% |
| FM-2.2 | Fail to ask for clarification | 6.80% |
| FM-2.3 | Task derailment | 7.40% |
| FM-2.4 | Information withholding | 0.85% |
| FM-2.5 | Ignored other agent's input | 1.90% |
| FM-2.6 | Reasoning-action mismatch | **13.2%** |
| FM-3.1 | Premature termination | 6.20% |
| FM-3.2 | No or incomplete verification | 8.20% |
| FM-3.3 | Incorrect verification | 9.10% |

读数里最扎眼的是前三名都是**结构性的**：步骤重复、推理与动作不一致、不知道何时
终止——没有一条是「模型不够聪明」。分类法的价值能兑现成干预读数：原文说
**improving agent role specifications alone yields a +9.4% success rate increase
for ChatDev with the same user prompt and LLM (GPT-4o)**，另一条是 **adding a
high-level task objective verification step to ChatDev yields a +15.6% improvement
in task success on ProgramDev**——只改角色规范、只加一层目标校验，都不动模型。

**两条必须一起写的免责口径**：

- 这 14 种是**作者在其样本里归纳出的 14 种**，不是「多 Agent 失败共 14 种」。
  作者自己声明分类法不宣称穷尽。
- Figure 4/5 的原文定位是 **intended to illustrate system-specific failure
  profiles rather than to serve as a performance comparison across MAS**——
  拿它跨系统排名次就是用错。

人工标注贵到什么程度：**over 20 hours of annotation per expert for these 150
traces**，再加 **about 10 hours in total solely for resolving disagreements**；
根因是轨迹体量 **each averaging over 15,000 lines of text**。所以作者才做 LLM
标注器：给执行轨迹 + MAST 定义 + 少样本示例，**accuracy 94%、Cohen's κ 0.77**，
每轨迹约 $1.8。但零样本与少样本差距很大（o1 zero-shot：acc 0.89、F1 0.64、κ 0.58），
**别只引好看的那一行**。

## 四、交接：两个独立来源指认同一个失败面

OpenAI 的官方多 Agent 评测维度表里，单列了一项别的架构没有的：

> **Agent handoff accuracy**: Evaluations that test whether each agent can
> appropriately recognize the decision boundary for triaging to another agent

并给了三个可直接抄成用例的示例问题：分诊 Agent 是否正确转交订单 Agent；用户改口
聊新品时订单 Agent 是否把控制权交回；订单 Agent 是否用正确的订单号调查询工具。
注意它考的是**边界识别**，不是「有没有把话传下去」。

MAST 从失败侧指认同一层（FC2 整类，尤其 FM-2.6 的 13.2% 与 FM-2.4 信息扣留），
两边是独立来源、同一现象。这是本篇最有说服力的交叉印证：**一个说「这块要考」，
一个说「这块最常坏」。**

最坏的组合是「看着很会配合」。MultiAgentBench 把两个维度分开报——**Task Score
(TS)** 与 **Coordination Score (CS)**，后者由 Communication Score 与 Planning Score
平均而来——于是抓到这样一行：

> a high CS of 75.00 but an extremely low TS of 0.21

作者的结论句：**This discrepancy implies that, although coordination contributes to
performance, it does not compensate for inherent deficiencies in task execution
capabilities.** 只报协调分或沟通分，会把一个几乎完不成任务的系统判成优秀。

## 五、双控：让用户也能动手，成本能拆成两笔账

τ²-bench（arXiv:2506.07982v1，2025-06-09）加的新维度是**执行权不再独占**：

> Existing benchmarks ... simulate single-control environments, where only the AI
> agent can use tools to interact with the world, while the user remains a passive
> information provider.

> we introduce τ²-bench with a dual-control environment, where (LLM-simulated)
> users can take actions and call tools in addition to communicating with the
> agent.

形式化成 Dec-POMDP，并加一条极关键的约束：**Only one player acts per turn.**
——谁的回合谁动手，Agent 要会「让用户自己去按那个按钮」。实测代价：

> Our findings reveal a substantial performance decrease (around 20% pass^1)
> when agents must shift from autonomous operation to guiding a user.

按模型拆开是 gpt-4.1 掉 18%、o4-mini 掉 25%；telecom 新任务上 pass^1 分别是
34% / 42% / 49%（claude-3.7-sonnet 49%）。

最有教学价值的是它的消融切法——三种模式两两相减，把「多 Agent 到底输在哪一层」
变成可量的两笔账：

| 模式 | 设置 | 相减得到 |
|---|---|---|
| Default | 与模拟用户交互，自己规划并调用工具 | 基线 |
| No-User | 不与用户交互，只靠初始 prompt 与自己的工具调用 | Default 与它的差 = **沟通/协调成本** |
| Oracle Plan | 直接给 ground-truth 的工具序列 | Default 与它的差 = **规划成本** |

**但别把 τ² 写成「多智能体基准」**，作者自己划了线：

> our focus is not on solving a pure multi-agent problem but rather on the
> agent's capability to effectively guide and collaborate with a user who also
> possesses agency.

同一篇还给出一条更通用的告诫——基准自身的分数里混着模拟器的噪声。用户模拟器人评
结果：airline 域 100 段对话里 **47% 有错，其中 13% 是关键性错误**（会改变任务
可行性或终态）。三类不确定性来源原文：**implementation errors, task specification
errors, and user simulator errors.**

## 六、评测自己的账：钱、噪声、方差归因

跑一轮评测本身是有账单的：

| 对象 | 官方口径 |
|---|---|
| τ-bench | 每任务 Agent/用户模拟各 $0.38 / $0.23，一轮约 **$200**；prompt 输入占价格 95.9% |
| τ²-bench | 每任务 $0.086 / $0.059，三域一轮约 **$40**；每任务跑 4 次，温度固定 0 |
| MAST | LLM 标注约 **$1.8/轨迹**，人工侧 20+ 小时/专家 |
| 多 Agent 的推理账 | agents 约 **4×** 于聊天，multi-agent 约 **15×** 于聊天（Anthropic） |

方差归因这条最容易被忽略，却最能解释「为什么分数乱飘」：

> We found that token usage by itself explains 80% of the variance, with the
> number of tool calls and the model choice as the two other explanatory factors.

三个因素解释了 95% 的方差，其中**光 token 用量就占 80%**。也就是说在同一套评测里，
分数差异可能主要反映「这次多烧了多少 token」，而不是「模型更聪明了」。MultiAgentBench
从另一侧给出同向结论：**the intrinsic model capabilities are the primary drivers
of success across diverse tasks**（它的实验里认知式规划只把里程碑达成率提了 3%）。

基准与生产之间还有明确缝隙，作者都自认了：τ-bench 的数据模式、API 与规则都是
**simplified compared to real-world domains**；τ² 的局限之一是 **it does not
explicitly model the expert-novice gap inherent to most customer support tasks**。
OpenAI 则把两条写成反模式：**Biased design**（评测集不真实复现生产流量形态）与
**Vibe-based evals**（用「看起来能用」当评测策略，或等上线后再补）。

## 七、该不该上多 Agent：先算账再决定

Anthropic 报告的那组提升是能引的，但**限定语不能删**：

> We found that a multi-agent system with Claude Opus 4 as the lead agent and
> Claude Sonnet 4 subagents outperformed single-agent Claude Opus 4 by 90.2% on
> our internal research eval.

`on our internal research eval` 意味着没有公开基准名、没有公开题目集、不可复现。
同篇还给出机制解释——**Multi-agent systems work mainly because they help spend
enough tokens to solve the problem**，以及代价：**in practice, these architectures
burn through tokens fast.**

于是判据可以收成一句：多 Agent 的收益本质上来自**花更多 token 换更好的结果**
（Anthropic《Building effective agents》原句：**Agentic systems often trade
latency and cost for better task performance**）。所以要不要上，取决于你的评测
能不能把这笔交换量化出来。MAST 的观察是对冲：**their performance gains on
popular benchmarks are often minimal**——「常常」是它的措辞，不是「从不」。

## 八、落地清单：按顺序答这七个问题

| 顺序 | 要答的问题 | 可用口径 |
|---|---|---|
| 1 | 成功判据是什么，怎么算通过 | OpenAI 五步流程首步 **Define eval objective**；τ² 的五种判分标准里挑明确几种 |
| 2 | 数据从哪来 | 官方列的六类：synthetic、domain-specific、purchased、human-curated、production、historical；Anthropic 的起步法是 **about 20 queries representing real usage patterns** |
| 3 | 指标是终态还是过程 | 状态会被改写的任务优先**末态比对**；过程合理性与结果正确性分别打分 |
| 4 | 报不报可靠性 | 至少给 pass^2 / pass^4 的趋势线，只报 pass^1 就是在掩盖不一致 |
| 5 | 交接怎么考 | 给每个分诊点写「该转 / 不该转 / 该交回」三类用例，即 Agent handoff accuracy |
| 6 | 谁来判 | 单一裁判一次调用给 0.0–1.0 + 通过/不通过（Anthropic 实测最稳）；用成对比较或 pass/fail 更可靠、注意位置偏置与冗长偏置（OpenAI） |
| 7 | 失败怎么归因 | 按 MAST 三大类分桶，桶里再点具体 FM 编号；改完用同一批用例复跑，看桶占比变化 |

第 2 步那条要写清前提，否则会被读成「Anthropic 说 20 条就够」：原文的理由是效应量
大——**A prompt tweak might boost success rates from 30% to 80%. With effect sizes
this large, you can spot changes with just a few test cases.** 它反对的是「等凑够
几百条再开始」，不是给评测集定规模下限。

## 高频追问速答

- **「pass^k 是不是成功率的 k 次方？」** 不是。原文是无偏估计 C(c,k)/C(n,k) 对任务
  取均值，k 次全中的概率；幂只是常见的近似转述，两者数值差很多。
- **「多 Agent 为什么要单独加一个交接指标？」** 因为分诊与交回是新增的不确定性入口
  （OpenAI 原句：this triaging and handoff among multiple agents introduces a new
  opportunity for nondeterminism），工具选对不等于转交时机对。
- **「协调分高是不是说明架构好？」** 未必。MultiAgentBench 有一行 CS 75.00 而
  TS 0.21，作者据此写协调补不了执行能力的洞。
- **「MAST 的 14 种是穷尽清单吗？」** 不是，是作者样本归纳；且图的定位是展示各系统
  失败画像，不做跨系统排名。
- **「分数一天一个样，先怀疑什么？」** 先查 token 用量与工具调用次数——Anthropic 的
  归因里这两项加模型选择解释 95% 方差，光 token 就 80%。

## 小结

多 Agent 的评测不是把单 Agent 的准确率多跑几遍，而是**三处都要换**：指标换成能
看趋势的 pass^k，判分换成末态与断言组合，归因换成有名字的失败分类法。剩下的都是
账——评测一轮 $40 到 $200、轨迹一万五行、方差八成来自 token。真正可靠的结论只有一个
形状：**在同批用例上，改动让某个失败桶的占比下降、并且 pass^k 的曲线没有变陡。**

## 本篇不写的东西（取证登记）

- **不给任何「当前榜首 / SOTA 分数」**：τ-bench、τ²、MAST、MultiAgentBench 都**未找到
  官方 leaderboard 页**，手上的都是论文发表时的一次性实验表（版本与日期见各节标注）。
- **不写「多少比例的多 Agent 项目会失败」这类单一总数**：唯一能指的区间是 MAST 的
  41%–86.7%，且限定在它测的 7 个开源系统上。
- **MultiAgentBench 只取 v1（2025-03）**：v2 已于 2026-11-18 发布且全文体积变化明显，
  本篇数字未经 v2 复核；它的论文标题以 arXiv 为准，「Diverse Shared Environments」
  是仓库/文档层面说法，不当作论文标题引用。
- **不引用 `openai.github.io/openai-agents-python/eval/`**：该域本机不可达，一次也没
  读到正文。OpenAI 的口径只取自 `developers.openai.com` 两页（活文档、无发布日期，
  引用统一写「访问于 2026-12-10」）。
- **MAST 附录 A 十四条定义的完整原文、Anthropic 的 last-mile 段、τ² 的 persona 三档
  与原子子任务结构**：本轮未逐字抄全，本篇不写；需要时回原页重取，不凭摘要补。
- **τ-bench 两处内部不一致**：Table 2 与 Table 3 的 airline gpt-4o 基线分别是 35.2 与
  33.2（本篇不引这组数）；τ 与 τ² 的 retail 工具数分别为 7 write/8 non-write 与
  7 write/6 read，**不做加总**。
- τ-bench 里一处失败占比字符串在 arXiv HTML 中被渲染损坏（`5̃5%`），不采信、不猜测。

## 延伸阅读

- 论文：[τ-bench 2406.12045v1](https://arxiv.org/abs/2406.12045) ·
  [τ²-bench 2506.07982v1](https://arxiv.org/abs/2506.07982) ·
  [MAST 2503.13657](https://arxiv.org/abs/2503.13657) ·
  [MultiAgentBench 2503.01935（ACL 2025）](https://aclanthology.org/2025.acl-long.421/)
- 官方代码与数据：[sierra-research/tau-bench](https://github.com/sierra-research/tau-bench) ·
  [multi-agent-systems-failure-taxonomy/MAST](https://github.com/multi-agent-systems-failure-taxonomy/MAST)（`pip install agentdash`）
- 厂商指南：[Anthropic 多智能体研究系统复盘](https://www.anthropic.com/engineering/built-multi-agent-research-system) ·
  [OpenAI 评测最佳实践](https://developers.openai.com/api/docs/guides/evaluation-best-practices)
- 站内衔接：[多智能体编排](/ai/advanced/agent/01-multi-agent/)、
  [Agent 效果评测](/ai/intermediate/agent/10-agent-evaluation/)、
  [Agent 可观测性](/ai/intermediate/agent/14-agent-observability/)、
  [延迟与成本账](/ai/advanced/agent/18-agent-latency-budget/)
