---
title: Agent 的延迟与成本账：把「跑 8 分钟」拆开算
description: 轮次×重放上下文的账形、瓶颈定位、缓存与压缩的冲突、用量字段的边界与闸门默认值差异
level: advanced
---

前面几篇讲的是「怎么让 Agent 把事做完」：循环、工具、规划、服务化。这一篇讲
另一件必须回答的事：**这一次任务花了多少时间、多少钱，钱花在哪一步，值不值**。
面试里「你的 Agent 一次跑多少钱」答不出细节，基本等于没上过生产。

## 核心一句话

> 一次调用的账 = 输入 + 输出；一个 Agent 的账 = **轮次数 × 每轮被重放的整个
> 上下文**。

因为这条乘法，优化的优先级是固定的：**先让轮次变少，再让每轮输入变小，
最后才谈换模型**。顺序反了，就会花力气把输出压短，而钱其实在输入侧。

## 一、账的形状：为什么成本不是线性涨

模型没有状态。每一次调用都要把「指令 + 工具定义 + 历史消息 + 工具结果 +
附件」整份重发一遍。OpenAI 的 Agents API 可观测页把这一点写得很直白——
"Each model call can consume: Input tokens: agent instructions, tool
definitions, conversation history, user input, files or images, and tool
results."，并且明确**一个 turn 可以包含多次 model call**：一次读 4,000
输入 token、工具返回后再读 4,200，这一 turn 就报 8,200，
"Both calls count even if they share a cached prefix."。Anthropic 侧同口径：
"previous messages may be re-fed as input to each run, which affects the
input token count in subsequent turns."

于是算术摆在那里：第 k 轮的输入 ≈ 初始前缀 + 前 k−1 轮的全部产出，N 轮
总输入 ≈ 前缀 × N + 产出 × N(N−1)/2——**输入项带一个平方**。
「压缩上下文」省下的从来不是那几百个 token 的回答，而是被反复重放的输入。

### 可指认的倍数，只有两个半

| 口径 | 数字 | 性质 |
| --- | --- | --- |
| Anthropic 多 Agent 工程页 | Agent ≈ 聊天的 **4 倍** token；多 Agent ≈ **15 倍** | 内部研究类评测的经验值 |
| 同页归因 | token 用量单独解释 **80%** 的性能方差，另两个因子是工具调用数与模型选择 | 同一页的工程结论 |
| arXiv 2506.04301 | 工具增强型 Agent 平均比 CoT 多 **9.2 倍** LLM 调用；LATS 平均 **71.0 次**/请求 | 自建推理口径，非同行评审 |

引用第一条必须带上同一句给的前提：**"For economic viability, multi-agent
systems require tasks where the value of the task is high enough to pay for
the increased performance."** 它是「值不值」的判断，不是计费规则。OpenAI 与
Google 没有给出可比倍数——**报「Agent 就是贵 15 倍」是外推，不是事实**。

第三条那个「9.2 倍」要连条件一起说：论文的测量环境是 Llama-3.1-8B + vLLM +
A100 自建集群，和按 token 计费的 API 不是一套账，**不能混用**。但它给了一句
极有用的拆分：同一份测量里，总延迟中 **LLM 推理占 69.4%、工具执行占 30.2%**，
前缀缓存平均把 prefill 延迟降 58.6%。意思是——**动手优化前先确认瓶颈在哪一侧**。

## 二、瓶颈定位：等模型、等工具，还是排队

```mermaid
flowchart LR
    T[一次任务] --> A[等模型生成<br/>轮次数 × 每轮输出]
    T --> B[等工具执行<br/>串行的 shell/检索/API]
    T --> C[等排队与重试<br/>限流退避、冷启动]
    A --> D{占比最大?}
    B --> D
    C --> D
    D -- 模型侧 --> E[砍轮次/砍输入<br/>并行化/换小模型]
    D -- 工具侧 --> F[并行执行<br/>换更快的工具形状]
    D -- 排队侧 --> G[并发与配额<br/>令牌桶/优先级]
```

OpenAI 的延迟优化页给了七条原则，顺序本身就是优先级：*Process tokens
faster / Generate fewer tokens / Use fewer input tokens / Make fewer
requests / Parallelize / Make your users wait less / Don't default to an
LLM*。其中两句直接决定做法：

- **"Each sequential model or tool call adds another wait."** ——串行是延迟的
  主要来源。Anthropic 的多 Agent 页给的是同一个结论的正面版本：把 lead agent
  改成并行起 3–5 个子代理、子代理内并行用 3+ 个工具之后，复杂查询的
  "cut research time by up to 90%"，同页还有一句 "Synchronous execution
  creates bottlenecks."
- **"Compare the median (p50) and the 95th percentile (p95)… Record input,
  cached input, and output tokens alongside the timings."** ——**耗时和 token
  必须一起记**。只记延迟，你会把「模型慢」和「轮次多」混成一件事；只记
  token，你不知道用户到底等了多久。

「Make your users wait less」和「Don't default to an LLM」这两条站内已经落过：
前者是[流式与中断](/ai/intermediate/agent/17-streaming-interrupt/)（首字节可见
比总时长更影响体感），后者是[该不该做成 Agent](/ai/basic/agent/00-when-not-to-agent/)
（能用固定 workflow 就别开自主循环，轮次少就是省钱）。

## 三、缓存：省钱的正解，和它的三处反噬

提示缓存是唯一被两家官方同时当成主力手段的降本机制。费率与算式都给到了一手
来源，值得背下来：

| 厂商 | 写费 | 读费 | 关键约束 |
| --- | --- | --- | --- |
| OpenAI | 默认 30 分钟寿命档 **1.25×**；12 小时最小寿命档 **2.5×** | 多数型号 **0.1×**，部分 **0.05×** | 最小可缓存前缀 **1,024** visible input tokens |
| Anthropic | 5 分钟档 **1.25×**；1 小时档 **2×** | **0.1×**，部分型号 0.05×/0.025× | 前缀顺序 `tools` → `system` → `messages`；lookback 20 blocks；最多 4 个断点 |

OpenAI 文档自己给的算式（读按 0.1×）：一次写 + 一次完整复用 = **1.35×**，
而同样内容不缓存走两次 = **2×**；十次请求「一次写 + 九次全读」= **2.15×**
对比不缓存 **10×**。Anthropic 定价页的回本点同构：1.25× 档读一次就回本，
2× 档要读两次。

:::caution[三处反噬，都是官方明文]
1. **压缩会重置缓存。** OpenAI："Summarization, compaction, or context
   truncation can change the prefix and reset cache reuse." Anthropic 的
   context editing 说得更狠："Tool result clearing: Invalidates cached
   prompt prefixes when content is cleared"，并给了对策——"clear enough
   tokens to make the cache invalidation worthwhile"，其
   `clear_tool_uses_20250919` 默认触发线是 **100,000 input tokens**、保留
   **3 个 tool use**。结论：**「每轮裁一点点」是最坏策略**，要清就一次清够。
   这条与站内[上下文工程](/ai/intermediate/agent/03-context-engineering/)
   的压缩建议构成真实张力，取舍点就在这句话上。
2. **命中率高 ≠ 省钱。** 同一页原话："A high cached-input percentage does
   not measure savings on the total task cost." 缓存只打折输入，轮次带来的
   总量增长它管不了。
3. **改工具定义作废整个缓存，且不同计价窗口互不通用。** Anthropic 明确
   "Modifying tool definitions (names, descriptions, parameters) invalidates
   the entire cache"——动态增删工具是有成本的。OpenAI 的 background 模式
   折扣窗口（2h 低于标准 **30%**、8h 低 **40%**）与标准请求之间
   "can't reuse prompt cache entries… even when the prompt is identical"，
   而且 2h/8h 请求与 Batch 共享限流池。

还有一条最容易忽略：**TTL 是从请求开始时刻量的**。Anthropic 举例——如果一次
响应流式跑了 4 分钟，那么 5 分钟档的缓存只在响应结束后约 1 分钟内还有效。
一次很长的工具轮，会自己把缓存跑过期。
:::

## 四、账本字段：能归因，但不能当账单

| 厂商 | 暴露的字段 | 语义 |
| --- | --- | --- |
| Anthropic | `input_tokens` / `cache_creation_input_tokens` / `cache_read_input_tokens` | 前者是「最后一个缓存断点之后」的新增 token，总输入 = 三者之和；流式 `message_delta` 里的 usage 是**累计值** |
| OpenAI | `usage.input_tokens_details.cached_tokens`、`cache_write_tokens`（"when available"）、`output_tokens_details.reasoning_tokens` | cached 已含在 `input_tokens` 内，reasoning 已含在 `output_tokens` 内 |

三条**官方自己划的边界**，比字段本身更重要：

- OpenAI Agents API："Session and turn resources expose best-effort
  `usage`. It can be `null` when unknown… **These counts are not a final
  bill.**" 同页还说明这些字段**不单独暴露 cache-write 计数**，因此无法据此
  算准模型费用。两家都**没有 duration / latency 字段**——**耗时必须自己打点**。
- Claude Agent SDK 的成本页："The `total_cost_usd` and `costUSD` fields are
  **client-side estimates, not authoritative billing data**… Don't bill end
  users or trigger financial decisions from these fields."
- 一轮失败的模型调用照样可能产生用量与费用（"a failed model turn can still
  contribute"）。

落地的最小账本，是每轮结束时往事件日志里追加一条（与服务化篇的事件式存储
共用同一张表，读法见[Agent 可观测性](/ai/intermediate/agent/14-agent-observability/)）：

```python
# 每轮一条：轮次、工具、耗时、四类 token，全都自己记
def record_turn(log, turn, started, usage):
    log.append({
        "turn": turn.index,
        "tools": [c.name for c in turn.calls],
        "ms": int((time.monotonic() - started) * 1000),   # 官方不给耗时
        "new_in": usage.input_tokens,          # 断点之后的增量
        "cache_w": usage.cache_creation_input_tokens,     # 1.25x 或 2x
        "cache_r": usage.cache_read_input_tokens,         # 0.1x
        "out": usage.output_tokens,
    })
```

有了这张表，「为什么这一单 8 分钟」才有答案：是第 3 轮那个没并行的检索，
还是第 6 轮开始每轮都在重写缓存。**没有这张表，任何优化都是猜。**

## 五、闸门：默认值之间的差异比想象大

同一个「迭代上限」，两个主流框架的默认值差三个数量级：

| 框架 | 默认 | 超限行为 | 关掉的方式 |
| --- | --- | --- | --- |
| OpenAI Agents SDK | `max_turns` 取 `DEFAULT_MAX_TURNS`，源码实值 **10**（文档页只给符号名） | 抛 `MaxTurnsExceeded` | `max_turns=None` |
| LangGraph | 1.1.4 起 **10,007** 个 super-step；1.0.6–1.1.3 为 **10,000** | 抛 `GraphRecursionError` | 主动闸门：读 `RemainingSteps` 这个托管值 |

**别把框架默认当行业惯例。** 社区流传的「默认 25」这次在一手文档里核不到出处，
因此不写进结论；要引用迭代上限，就去读你锁定的那个版本的源码常量。

预算侧同样有「平台说了但没保证」的地方。OpenAI Agents API 的 `spend_control`
对象要求 `limit` 是**以 USD 美分**为单位的正整数，超限发
`agent.session.budget_reached` 事件、错误码 `session_budget_exceeded`——
但官方两处退让写得很清楚："Budget control makes a **best-effort** attempt…
**Actual spend can exceed the limit. If the API cannot check spend, work can
continue.**" Anthropic 的表述同样是建议级："it's also common to include
stopping conditions (such as a maximum number of iterations) to maintain
control."

:::note[所以硬闸门还是得自己做]
平台侧预算是**护栏，不是保险**。真正的上限要落在自己的循环里：每轮结束时用
本地累加值判定（迭代数 / token / 金额 / 墙钟四个），判红就停并把「被截断」
写进交付说明——这正是[Agent 服务化](/ai/advanced/agent/13-agent-serving/)
第五节「预算账本按任务实时累加」的算法层理由。

顺带一条被忽略的成本：**护栏自己也花钱**。OpenAI 的 guardrails 默认并行跑，
官方明说 "if the guardrail's tripwire is triggered, the agent may have
already consumed tokens and executed tools before being cancelled"；只有改成
阻塞模式才是 "preventing token consumption"。**省钱与低延迟在这一点上直接冲突**，
只能按业务挑一边。
:::

## 六、算完之后：这一单值不值

Anthropic 的 building-effective-agents 给了两句该贴在方案评审页上的话：
"Agentic systems often trade latency and cost for better task performance"
和 "The autonomous nature of agents means higher costs, and the potential
for compounding errors." 成本账的终点不是「降下来」，而是**和任务价值对表**：
一次自动化的资料整理值 15 倍 token，一次改错别字不值。

官方给到建议级的降本组合（都是原页要点，不是本篇发明）：按任务分档选模型
（"Choose Haiku for simple tasks, Sonnet for most production workloads, and
Opus for the most complex reasoning"）、实现提示缓存、批量走 batch、持续
监控用量；把简单高频的问题路由给小模型；护栏用便宜模型跑，官方理由是
"saving time and money"。

:::danger[本篇刻意不给的数字，别处也别抄进来]
- 任何「一次任务 = X 元 / X 分钟」的结论：型号名与单价随版本漂移，
  且官方**没有** duration 字段，算不出来。
- Deep Research 类产品的官方典型耗时：本次核查未找到一手来源。
- Gemini 的缓存折扣、存储价与 TTL：多个官方域名不可达，只剩搜索摘要，
  一律不采信。
- 各型号「一份工具定义多少 token」：属定价页随版本变动项，要引用就现场重算。
- 把 4×/15× 写成「API 计费口径」，或把 arXiv 的 69.4% 与 API 账单混在一张表里。
:::

## 高频追问速答

- **「Agent 比聊天贵多少？」** 只有一个可指认的官方口径：Anthropic 工程页的
  约 4 倍 / 多 Agent 约 15 倍，且自带「任务价值要够高」的前提。OpenAI、
  Google 没有可比数字，别外推。
- **「先优化延迟还是先优化成本？」** 先看构成占比（等模型 / 等工具 / 等排队），
  再决定动哪一侧。官方自建口径里推理约七成、工具约三成，但那是**自建**数字。
- **「为什么加了压缩反而更贵？」** 压缩改了前缀 → 缓存作废 → 按写费率重付。
  两家官方都明文这点；要清就一次清够，别每轮微调。
- **「能拿 SDK 返回的 cost 字段给用户结算吗？」** 不能，Anthropic 明文那是
  client-side estimate 并禁止据此做财务决策；OpenAI 的 usage 也标着
  "not a final bill"。要结算就对自己的账单系统。
- **「换个小模型能省多少？」** 单价差当场可算，但省下的钱要用回归结果换结论——
  模型是变更面里退路最薄的一条（不带日期的别名会随退役一起撤走），
  放量单位与回滚口径见[变更上线与回滚](/ai/advanced/agent/22-agent-rollout/)。
- **「重放一次是不是又付一遍钱？」** 重放只重跑编排代码，已完成的活动与工具
  直接取历史记录里的结果，不再调用模型；真正多付的是「已发出但结果未知」
  那一段的补发，见[可恢复执行](/ai/advanced/agent/23-durable-execution/)。

## 小结

- 账是乘法：**轮次 × 被重放的全量上下文**，输入侧带平方项，所以砍轮次优先。
- 倍数只有两个半可指认（4×/15× 是 Anthropic 经验值、9.2× 是自建论文口径），
  **没有通用的「Agent 成本 = X 倍」**。
- 先定位瓶颈再优化：串行调用是延迟主因，并行是官方给的最大一刀；耗时与
  token 必须一起打点。
- 缓存是主力省钱手段，但有三处反噬：压缩重置前缀、命中率≠省钱、
  计价窗口与工具定义变更都会作废缓存；TTL 从请求开始算，长轮次会自己过期。
- 用量与 cost 字段官方一致定性为 **best-effort / 客户端估算**，耗时字段压根没有
  ——账本自己建，硬闸门自己装在循环里，平台预算只当护栏。
