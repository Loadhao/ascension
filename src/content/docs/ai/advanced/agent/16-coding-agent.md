---
title: 编码 Agent 全案：上下文、落补丁与反馈闭环
description: 会改代码的 Agent 由哪三个部件组成、为什么用精确串替换而不是整文件重写、SWE-bench 的分数该怎么读
level: advanced
---

「让 AI 改代码」是所有 Agent 形态里被做得最多、也最容易被讲歪的一类。本篇不
讲某个产品的用法，讲**这类系统的三个部件**：怎么拿到上下文、怎么把改动落到
文件上、怎么靠反馈自己收敛。材料取自 SWE-bench / SWE-agent / Agentless 三篇
论文与 Claude Code、Cursor、Aider 的官方工程文档。

## 三个部件

```mermaid
flowchart LR
    I[issue 描述] --> C[部件一：拿上下文<br/>搜、读、按需索引]
    C --> P[部件二：落补丁<br/>窄接口的编辑工具]
    P --> T[部件三：反馈闭环<br/>跑测试/编译器/CI]
    T -- 红 --> C
    T -- 绿 --> D[交人评审]
```

三个部件的成熟度差别很大：部件二和三已经有相当确定的工程做法，部件一各家
路线分歧最大。**新手最容易把全部注意力放在「用哪个模型」，而真实瓶颈几乎都在
这三处**——SWE-bench 论文的原话是「models are simply ineffective at
localizing problematic code」，定位不到该改哪儿，再强的模型也写不出补丁。

## 部件一：上下文怎么拿到，三家官方口径完全不同

| 系统 | 官方说明的机制 | 原句 |
| --- | --- | --- |
| Claude Code | 靠命令行检索，不是语义索引 | 「Grep is built on ripgrep and uses ripgrep's regex syntax, not POSIX grep.」「Grep respects .gitignore, so gitignored files are skipped.」 |
| Claude Code | Glob/Grep 甚至不在默认工具集里 | 「Claude Code leaves Glob and Grep out of the default tool set, and Claude searches with find and grep through the Bash tool instead.」 |
| Claude Code | 语言服务是可选插件 | LSP「gives Claude code intelligence from a running language server」 |
| Cursor | 先建结构视图再切块向量化 | 「Cursor builds its first view of a codebase using a Merkle tree…」「When a file changes, Cursor splits it into syntactic chunks. These chunks are converted into the embeddings that enable semantic search.」 |
| Cursor | 语义检索的收益 | 「Semantic search is one of the biggest drivers of agent performance. In our recent evaluation, it improved response accuracy by 12.5% on average.」 |

两条结论值得记住。**第一，「编码 Agent = 向量检索」是错觉**：Anthropic 的官方
工具文档里没有 embedding / 语义索引这回事，它靠的是尊重 .gitignore 的
ripgrep、以及「Claude starts every task by reading your code」这种朴素读文件；
Cursor 才把语义索引当作主要投入。**第二，别把没查到的当作有**：OpenAI Codex
的仓库上下文机制在本次核实时取不到官方原文，所以这里只能写「未见公开说明」——
这正是这类笔记最常见的编造点。

工程上可迁移的判断是：**检索的粒度要跟着改动粒度走**。改一个函数需要的是
符号定义 + 调用点（grep/语言服务足够）；做跨模块重构才需要全局语义视图
（向量化与结构索引才有回报）。

## 部件二：落补丁——为什么不是「重写整个文件」

SWE-agent 论文给出的概念叫 **ACI（agent-computer interface）**，出发点是：
「we posit that LM agents represent a new category of end users with their own
needs and abilities, and would benefit from specially-built interfaces to the
software they use.」它的结论也很具体：「SWE-agent's custom agent-computer
interface (ACI) significantly enhances an agent's ability to create and edit
code files, navigate entire repositories, and execute tests and other
programs.」也就是说：**同一个模型，换一套为它设计的接口，结果就不是同一个
量级**。

编辑工具的设计，各家收敛到了同一组约束。Claude Code 的 Edit 工具写得很硬：

- 「The Edit tool performs exact string replacement.」
- 「**Match**: old_string must appear in the file exactly as written. A
  single character of whitespace or indentation difference is enough to
  miss.」
- 「**Uniqueness**: old_string must appear exactly once.」
- 「**Read-before-edit**: Claude reads the file in the current conversation
  before editing it.」

Aider 的基准文档解释了为什么不让模型直接写行号：「GPT is terrible at working
with source code line numbers.」，并且给出跨格式的实测结论「**Plain text edit
formats worked best.**」——纯文本定位（search/replace 类）优于带行号的格式；
同一篇还量化了容错的价值：「Experiments where flexible patching is disabled
show a 9X increase in editing errors.」至于整文件重写，Aider 的成本侧结论是
「using whole significantly increases costs and latency compared to diff」，
SWE-bench 论文更早给过效果侧证据：「we find that models generally perform
worse at this task than when generating patch files; for instance, Claude 2
scores at 2.2% compared to 4.8%」。

把这几条并起来看，落补丁的设计原则是：**定位用可验证的短串、修改用最小
diff、先读后写、并在解析层留一点容错**（缩进/空白的宽松匹配）。这不是「模型
不够聪明」，而是格式与预算的工程折中。

## 部件三：给循环一个能判红绿的信号

Claude Code 的最佳实践文档把这条讲得最直白：「Claude stops when the work
looks done. If it has nothing to run that tells it whether the work actually
is done, "looks done" is all it has to go on.」，解法是「If you give it
something that comes back pass or fail, Claude can close that loop itself.」。
它给的两种机制是：Stop hook「instead of finishing, it gets the compiler
errors back and keeps going until tsc passes」，以及把 CI 本身做成循环——
「/loop 15m check CI on this branch, and if it's red pull the failing job's
log, fix it and push.」

Aider 的做法更朴素也更可迁移：测试失败时把错误输出**再喂一次**——「If some
tests fail, aider sends GPT a second message with the test error output. It
only sends the first 50 lines of test errors」，并在其基准图里专门标出「第一轮
写作、没有测试反馈」的中间成绩作为对照。

需要如实标注的是：**这一条的收益来自官方工程文档与工具自带对照，我没有找到
论文级的受控实验**来量化「反馈闭环带来多少提升」。写技术方案时把这句说清，比
编一个百分比更有价值。

## 什么时候根本不需要 Agent 循环

Agentless 论文（2024-07）开头就是那记反问：「Do we really have to employ
complex autonomous software agents?」它的答案是一个固定三段流水线——「Agentless
employs a simplistic three-phase process of localization, repair, and patch
validation, without letting the LLM decide future actions or operate with
complex tools.」，在 SWE-bench Lite 上的自报结果是「the simplistic Agentless
is able to achieve both the highest performance (32.00%, 96 correct fixes)
and low cost ($0.70) compared with all existing open-source software
agents」。

注意那句限定语：**「最高」只在「与当时所有开源软件 agent 相比」这个集合里成立**。
它证伪的是「必须上开放循环」，不是「编码 Agent 没用」。这正好回扣本层第一篇的
分档判据：**步骤能枚举就固定流水线，不能枚举才给模型自主权**，而代码修复这个
任务里「定位—改—验」三步是可枚举的，真正难的是每一步内部的判断。

## 分数该怎么读

SWE-bench 的定义要完整引用才有意义：「an evaluation framework consisting of
2,294 software engineering problems drawn from real GitHub issues and
corresponding pull requests across 12 popular Python repositories」；判分口径
是「we apply the generated patch, using unix's patch program, to the codebase
and then execute the unit and system tests associated with the task
instance. If the patch applies successfully and all of these tests pass we
consider the proposed solution to have successfully resolved the issue.」，并
且只保留「at least one test where its status changes from a fail to pass」。
初代最好成绩是「The best-performing model, Claude 2, is able to solve a mere
1.96% of the issues.」

三个必须知道的读数陷阱：

1. **子集之间不能横比**。原集 2,294、Lite 300、Verified 500、Multimodal
   517（v2 收窄到 480）是不同题集，OpenAI 官方页里同一模型就出现过
   「20% on SWE-bench and 43% on SWE-bench Lite」这种差距。SWE-bench
   Verified 本身是人工筛选产物：「we launched a human annotation campaign
   with professional software developers to screen each sample… to arrive at
   the 500 samples」，判分要求 FAIL_TO_PASS 与 PASS_TO_PASS **两套测试都要过**。
2. **通过测试不等于方案好**。论文自陈局限：「relying solely on this method is
   insufficient to guarantee reliable performance of model generations, as we
   find automated code generations from LMs can frequently be less
   comprehensive, efficient, or readable compared to human-written
   solutions.」
3. **Python 单语言、issue 驱动**，和日常「在陌生大仓库里加一个特性」不是一回事。

## 高频追问速答

- **为什么不直接让模型输出整份文件？** 三重代价：效果更差（论文里 2.2% 对
  4.8%）、成本与延迟更高（Aider 的 whole 对比 diff）、以及大文件受上下文硬
  上限约束。真要重写，也应该按函数级切块而不是整份。
- **编辑失败是重试还是换工具？** 先回到定位：唯一匹配失败通常是空白/缩进差异
  或该串出现多次，正确做法是扩大上下文窗（带前后行）而不是立刻换整文件重写。
- **这类系统该怎么评？** 别只看通过率。至少同时看：补丁可应用率、首轮通过率、
  平均修复轮数、每任务成本。轮数与成本这两项最能暴露「反馈闭环有没有在空转」。

## 小结

- 三个部件：拿上下文（各家路线分歧最大，别默认是向量检索）、落补丁（精确串
  替换 + 唯一匹配 + 先读后写 + 最小 diff）、给一个能判红绿的反馈信号。
- ACI 的教训是**接口要为模型重设计**：行号不可靠、输出要短、要能定位。
- 固定三步流水线在可枚举任务上能打平甚至超过开放循环（Agentless），代价低
  得多；上不上循环仍由「步骤能否预见」决定。
- SWE-bench 的分数要连着题集、判分口径与论文自陈局限一起引用，跨子集比较无
  意义。
