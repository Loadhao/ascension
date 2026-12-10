---
title: 检索型 Agent 全案：从单次召回到能引用的研究报告
description: 深度研究类 Agent 的四段骨架、并行分头检索、引用是装配出来的、GraphRAG 何时不该上
level: intermediate
---

「帮我查一下 X 的来龙去脉，要有出处」——这类任务的共同点是：**你事先不知道
要查几轮**。单次 RAG 召回（第 06 篇）假设「一次检索就能取到该看的材料」，而
检索型 Agent 承认检索本身是个决策过程。Anthropic 在 2025-06-13 公开了自家
Research 功能的工程复盘（《How we built our multi-agent research system》），
OpenAI 在 2025-02 发布 Deep Research 时把它称做「a new agentic capability
that conducts multi-step research on the internet」。本篇以这两份一手材料为
骨架，讲清这套东西是怎么缝起来的、代价是什么。

## 先选路线：三档而不是两档

| 档位 | 形态 | 适用 | 代价 |
| --- | --- | --- | --- |
| 单次召回 | query → top-k → 生成 | 材料位置基本已知（站内文档、FAQ） | 查不全时无自愈能力 |
| 固定流水线 | 查询改写 → N 路检索 → 汇总 | 步骤可预见、领域稳定 | 分支写死，中途发现新线索接不住 |
| 自主检索 | 模型自己决定查什么、查几轮、要不要分头查 | 开放式、路径依赖的问题 | token 与延迟翻一个量级 |

Anthropic 给的判据很直白：研究类问题是「open-ended problems where it's very
difficult to predict the required steps in advance」，所以「A linear,
one-shot pipeline cannot handle these tasks」；反过来它也明确写了哪些任务
**不该**走多 Agent——「most coding tasks involve fewer truly parallelizable
tasks than research」。**上一档的成本要用任务价值付账**，不是「更先进」。

## 四段骨架

```mermaid
flowchart TD
    Q[用户问题] --> L[领队：拆解与定策略<br/>把计划写进外部记忆]
    L --> S1[子 Agent A<br/>广度检索]
    L --> S2[子 Agent B<br/>广度检索]
    S1 --> M[领队汇总：判缺口]
    S2 --> M
    M -- 不够 --> L
    M -- 够了 --> C[引用装配<br/>逐条定位到原文片段]
    C --> A[带出处的报告]
```

四段各有各的坑，逐段说：

- **规划段**：领队第一次想清楚打法之后要**把计划落到上下文之外**。Anthropic
  的理由是硬的——「if the context window exceeds 200,000 tokens it will be
  truncated and it is important to retain the plan」。计划丢了，后面的补研就
  变成没有主线的新问题。
- **分头检索段**：子 Agent 不是「换个 prompt 再跑一遍」，而是**各带一个独立
  上下文窗口**。原文把搜索的本质说成压缩（「The essence of search is
  compression」），并行子 Agent 的意义就是把压缩工作分摊到多个窗口里，各自
  只把最重要的 token 交回领队。
- **补研循环**：领队读完结果再决定要不要再开一批子 Agent。这一段是 Agent 相
  对流水线真正多出来的东西。
- **引用装配段**：单独一个环节，Anthropic 用一个专门的 `CitationAgent`
  「processes the documents and research report to identify specific
  locations for citations」。**引用不是模型顺手写出来的脚注，而是装配
  出来的独立产物**——把报告与原文重新对齐一次，才知道每句话该挂哪。

## 四条被验证过的经验

1. **先广后窄**。原句是「Start wide, then narrow down」，配套的失效模式很具
   体：Agent 默认会写「overly long, specific queries that return few
   results」。OpenAI 那边同样的口径是模型会「refine its searches as it reads
   results」。落地写法：短查询开局 → 看生态 → 逐步收窄。
2. **委托要把任务说死**。每个子 Agent 至少要拿到目标、输出格式、该用哪些工
   具、边界。Anthropic 早期只给一句「research the semiconductor shortage」，
   结果是「one subagent explored the 2021 automotive chip crisis while 2
   others duplicated work」——**没有分工描述的并行等于三份重复劳动**。
3. **并行要开两层**：领队一次起 3~5 个子 Agent，子 Agent 内部再并行 3 个以上
   工具调用。这两层带来的可量化收益是「cut research time by up to 90% for
   complex queries」。
4. **努力程度写进提示**。模型自己判断不了该花多少力气，所以把分档规则写进
   prompt：简单事实 1 个 Agent、3~10 次调用；直接对比 2~4 个子 Agent、各
   10~15 次；复杂研究 10 个以上子 Agent 并明确分工。

## 代价：钱花在 token 上，效果也长在 token 上

这是本篇最该记住的一组数：Anthropic 分析 BrowseComp 时发现三个因素解释了
95% 的成绩方差，其中**「token usage by itself explains 80% of the
variance」**，另两个是工具调用次数与模型选择。而多 Agent 的 token 消耗是
「agents typically use about 4× more tokens than chat interactions, and
multi-agent systems use about 15× more tokens than chats」。

结论不是「多 Agent 更强」，而是：**多 Agent 是一种把更多 token 花出去的架构**，
它解决的是「单窗口装不下」和「可以并行」这两个约束。任务本身不需要广度时，15
倍账单买不到东西。收益侧 Anthropic 给的数是：Opus 4 领队 + Sonnet 4 子 Agent
的组合，在内部研究评测上「outperformed single-agent Claude Opus 4 by
90.2%」。

## 引用怎么才算「接上了」

OpenAI 的 Web search 工具在返回里把两件事分开：`web_search_call`
（动作有 `search` / `open_page` / `find_in_page`）记录**查过什么**，`message`
里挂 `url_citation` 注解（含 URL、标题与**起止下标**）记录**引用了什么**，
且官方明确「the number of sources is often greater than the number of
citations」——查过 ≠ 引过。产品侧的要求也是硬性的：内联引用必须渲染成明显的
可点击链接。

要做「逐句核对有没有依据」，工程上是独立的一道检测。Azure AI Content Safety
的 Groundedness detection 分两档：Non-Reasoning 模式在线跑、只判是否未接地；
Reasoning 模式给出被判未接地的片段与解释（另有 correction 能力标注为
preview，且官方页写明该能力 2027-04-30 退役、当前仅支持英文）。**把它当成
可选的一层闸门，而不是「引用准确性」的替代品**。

## GraphRAG：只在两类问题上值得

图谱化检索（Microsoft GraphRAG）容易被当成「RAG 的升级版」，但它的官方文档自
己划了边界：基线 RAG 只在两类问题上失效——「struggles to connect the dots」
与需要「holistically understand summarized semantic concepts over large
data」；查询模式里专门留了一个 **Basic Search**，注释就是「你的问题用基线
RAG 就能答的时候」。

它的流程确实重：切文本单元 → 抽取实体、关系与 claim → 用 Leiden 做层次社区
聚类 → 自底向上生成社区摘要 → 查询时分 Global / Local / DRIFT / Basic 四种
模式。两条现实约束直接抄官方原话，别美化：「GraphRAG indexing can be an
expensive operation… start small」，以及「the provided code serves as a
demonstration and is not an officially supported Microsoft offering」；该项目
目前「largely in maintenance mode」。**先确认你的问题是「连点成线」或「全局摘要」，
再考虑建图**，否则你只是在给一份 top-k 检索加一层贵得多的索引。

## 评测：从 20 条查询开始，别等大图腾

- **立刻用小样本测**。Anthropic 的起点是「a set of about 20 queries
  representing real usage patterns」，并直接反驳「要几百条用例才有用」的说法。
  早期改动影响巨大（一句提示词可能把成功率从 30% 抬到 80%），小样本就够分辨。
- **LLM-as-judge 用单次调用**。五条 rubric：事实准确性、**引用准确性**、完整
  性、来源质量、工具效率；实验过多个判分器，结果是**一次调用输出 0.0~1.0 分
  加一个 pass/fail** 最稳定、最贴近人工。
- **人工评测补自动测不到的东西**：正是人发现了早期 Agent 偏爱
  SEO 内容农场而非权威来源，靠加来源质量启发式解决。
- **会改状态的多轮 Agent 用终态评测**（end-state evaluation），复杂流程拆成
  若干 checkpoint 判「该发生的状态变化发生了没」，而不是逐步比对路径。
- 公开基准侧可指认的三个：**BrowseComp**（1,266 题，设计原则是「hard to
  solve but easy to verify」，作者同时承认与真实用户分布的相关性不明）、
  **DeepResearch Bench**（100 个专家构造的 PhD 级任务，除报告质量外单列
  effective citation count 与 overall citation accuracy 两个检索指标）、
  **Deep Research Bench**（89 个多步任务，配套冻结网页快照环境以便复现）。
  别把它们当「日常可用性」的读数。

## 高频追问速答

- **为什么不直接用现成的 Deep Research？** 现成产品把规划、检索、引用都封在
  里层，你改不了来源偏好、分档规则和工具面。自建的价值在于**接入你自己的
  数据源与引用口径**；只要这两点不需要定制，买比造划算。
- **模型会换，架构会过期吗？** 会换。OpenAI 首批 deep-research 专用 API 模型
  （`o3-deep-research` / `o4-mini-deep-research`，2025-06-26）在本文写作时
  （2026-12）已被列入官方 deprecations 名单，现行推荐入口回到 Responses
  API + `web_search` 工具 + 推理档位。**所以把上面四段骨架写在自己的编排层
  里，别写进模型型号**。
- **子 Agent 同步还是异步？** Anthropic 明确承认自己当前是同步执行，并把这列
  为瓶颈（领队无法中途转向、整体会等最慢的一个）。异步换来的是并发度，代价
  是状态一致性与错误传播更难收。

## 小结

- 三档路线：单次召回 / 固定流水线 / 自主检索，**按「步骤能不能预见」分档**，
  按任务价值付 token 账（多 Agent 是聊天的约 15 倍）。
- 四段骨架：规划（计划出上下文）→ 分头检索（各带一个窗口）→ 补研循环 →
  引用装配（独立环节）。
- 四条经验：先广后窄、委托说死目标与边界、两层并行、努力程度按复杂度分档。
- GraphRAG 只治「连点成线」与「全局摘要」两类病，索引很贵且项目处维护模式；
  评测从 20 条真实查询起步，用单次 LLM-as-judge 加终态评测。
