---
title: Agentic 后训练：用自家轨迹把模型练强
description: 从成功轨迹 SFT 到可验证奖励 RL、GRPO 为何省掉 value model、τ-bench 的 pass^k 与 reward hacking 防线
level: advanced
---

前面所有篇章都默认**模型是别人训好的**。这一篇往下钻一层：当你手上已经
有一个跑通的 Agent Harness 和几千条真实任务轨迹，能不能把模型本身练强？
能，但顺序、算法、奖励、环境四件事各有各的坑——**绝大多数团队的第一号
错误不是「练不好」，而是「根本不该练」**。

## 核心一句话

Agentic 后训练 = **把 Harness 变成环境、把成功轨迹变成数据、把可验证的
结果变成奖励**。三者缺一，练出来的只是更像样的措辞，而不是更能干的手。

## 一、先判该不该练

| 症状 | 该动的地方 | 不该动模型 |
| --- | --- | --- |
| 模型不知道你的私有知识 | RAG / 工具（落地选型篇） | ✅ 练也记不进去 |
| 工具选错、参数传错 | 工具描述与粒度（工具集设计篇） | ✅ 改描述便宜十倍 |
| 流程走一半就漏步骤 | Harness：规划、检查点（服务化篇） | ✅ 结构问题 |
| **格式与协议遵循不稳**（该调工具时不调、乱加解释） | SFT 轨迹 | ❌ 这条是真能练的 |
| **同一任务三次跑出三种结果** | RL + 可验证奖励 | ❌ 一致性可练 |

判断纪律：提示工程、工具、Harness 三条便宜路线没榨干之前，不要开后训练
——它是这一列里最贵、回滚最慢的一项（站内[落地选型](/ai/intermediate/llm/03-adapter-selection/)
那条决策树在这一层依然成立）。

## 二、数据：轨迹长什么样

DeepSeek-R1 报告的路线是可参照的样板：**数千条 cold-start SFT → RL →
拒绝采样后再做 800K 条 SFT → 第二轮 RL**；而 R1-Zero 走的是另一头，
原文 *"we bypass the conventional supervised fine-tuning (SFT) phase
before RL training"*，奖励只用规则（正确性 + 格式）。落到 Agent 上，
一条可训练样本不是「问一句答一句」，而是**一整段带工具往返的轨迹**：

```text
{"role":"user","content":"把这周的失败构建按服务归类"}
{"role":"assistant","tool_calls":[{"name":"ci.list",
  "args":{"window":"7d","status":"failed"}}]}
{"role":"tool","content":"[... 312 条构建 ...]"}
{"role":"assistant","tool_calls":[{"name":"shell.run",
  "args":{"cmd":"jq -r .service | sort | uniq -c | sort -rn"}}]}
{"role":"tool","content":"  84 gateway\n  61 billing\n..."}
{"role":"assistant","content":"gateway 84、billing 61 ..."}
```

三个只有 Agent 数据才有的纪律：

- **只收成功且干净的轨迹**：跑偏、重试、被人工纠正的段落要剪掉或标注，
  否则模型学到的是绕路；
- **工具返回是数据不是指令**：训练时若原样喂入，等于把外部内容里的
  注入文本一起蒸进权重（护栏篇的红线在训练侧同样成立）；
- **拒绝采样是主力**：同一个任务采 N 条、只留判得过的那几条，
  比人工标注快得多——R1 的 800K SFT 数据正是这么来的。

## 三、算法：GRPO 为什么成了默认选择

GRPO 出自 DeepSeekMath（arXiv:2402.03300）。与 PPO 的差别在原文里写得很
清楚：**"GRPO foregoes the value model, instead estimating the baseline
from group scores"**——PPO 是 actor-critic，优势靠学出来的 value function
加 GAE；GRPO 对同一个问题采 G 个输出，用组内均值当基线算相对优势
（R1 式 (13)）：

```text
A_i = (r_i - mean(r_1..r_G)) / std(r_1..r_G)
```

另一处常被忽略的改动：**"instead of adding KL penalty in the reward,
GRPO regularizes by directly adding the KL divergence to the loss"**。
R1 附录 A.3 给了理由——把 KL 放进 reward 会隐式惩罚不断累计的长度，
抑制回答变长，而推理模型恰恰需要变长。

为什么这套对 Agent 特别合适：**省掉一个和策略同规模的 value model**，
显存与算力直接减半量级，DeepSeekMath 原文的说法是 GRPO
"a more practical alternative, especially when training large-scale
models with constrained resources"。注意别把它当万能：Kimi K2 的 RL
就不是 GRPO，而是沿用 K1.5 的策略优化目标（组内均值作基线）配 Muon
优化器，另加 token-budget 惩罚。

## 四、奖励：可验证压倒一切

R1 §2.2 的原话是有分量的一条工程结论：
*"we abstain from applying neural reward models—whether outcome-based or
process-based—to reasoning tasks… neural reward models are susceptible
to reward hacking during large-scale reinforcement learning"*。
它还在附录 G.2 判过程奖励模型（PRM）不划算：步骤难定义、难判对错，
"inevitably leads to reward hacking"；Limitations 里单列 **Reward
Hacking** 一节，并给出退路——**拿不到可靠奖励信号时，就退回人工标注
做监督数据，RL 只跑几百步**。

Agent 任务的幸运之处是**结果常常天然可验证**：测试绿了没、PR 建了没、
订单状态对不对、文件 diff 是否符合预期。Kimi K2 报告给的是当下厂商口径
的完整形状：

- 用 `Gym-like` 的**可扩展框架**承载可验证奖励；
- 主观任务改用 **self-critique rubric reward**，并写
  "prescriptive rubrics that aim to eliminate reward hacking"；
- 另设一层 **hack-check**，专门防「声称已遵守指令」这种作弊。

```mermaid
flowchart LR
    T[任务集<br/>真实工单/仓库] --> E[环境 rollout]
    E --> M{结果可验证?}
    M -- 是 --> V[规则奖励<br/>测试/diff/状态断言]
    M -- 否 --> R[rubric 评分<br/>加防作弊检查]
    V --> P[策略更新 GRPO 类]
    R --> P
    P --> E
```

## 五、环境才是真门槛

K2 报告里最能说明「为什么小团队做不动」的是这组事实：软件工程训练环境
建在 **Kubernetes 沙箱**上、**supports over 10,000 concurrent sandbox
instances**；agentic rollout 用 **partial rollout**（长尾轨迹先暂停、
下一轮接着跑）；重环境部署成独立服务，靠大量并发 rollout 摊薄等待；
接新环境时 *"design a unified interface inspired by the OpenAI Gym
framework"*。

翻成人话：**后训练的成本中心不是显卡，是「能把任务跑一万遍并且可复现、
可回滚、可判定」的环境**。这正好是前面两篇的落点——工具执行沙箱篇讲的
隔离与限额、Agent 服务化篇讲的队列/租约/检查点，在训练场景下换个名字
叫「rollout 集群」。你的 Harness 越像可复现的环境，可练的空间越大。

## 六、练完拿什么判：pass^k 不是 pass@k

τ-bench（Sierra 与 Princeton，arXiv:2406.12045）是工具型 Agent 常用基准，
它的三个设计决定值得抄进自家评测：

1. 任务建模成 **POMDP**，用户由模型模拟（论文用 `gpt-4-0613`）；
2. 判分不看说了什么，而看**终态**——"compares the database state at the
   end of a conversation with the annotated goal state"，
   `r = r_action × r_output ∈ {0,1}`；
3. 一致性指标定义为 **pass^k**：*"the chance that **all** k i.i.d. task
   trials are successful"*（对照 pass@k 是「k 次里至少成一次」）。

论文给的数字很扎眼：`gpt-4o` 函数调用模式 pass^1 在 retail 域 61.2、
airline 域 35.2，而 **retail 的 pass^8 掉到 25% 以下**；把 domain policy
（业务规则提示）拿掉，airline 从 35.2 跌到 10.8。

结论要读准：**单次能过 ≠ 生产可用**。pass@k 会掩盖抖动，pass^k 才对应
「用户连点八次都得对」。任何声称「我们的 Agent 上线了」的团队，
都该先量自己任务集上的 pass^8。

## 高频追问速答

- **LoRA 够不够？** 站内 LoRA 篇的原理适用：SFT 阶段用 LoRA 练轨迹成本
  可控；RL 阶段的主要瓶颈在环境与 rollout，不在适配器秩。
- **能不能直接用 LLM 当奖励？** 能，但要按 K2 的做法加**规定式 rubric
  与防作弊层**；R1 在大尺度 RL 里直接回避了神经奖励模型。
- **没有万卡集群怎么办？** 官方可归因的一条取舍是 R1 的退路：可靠奖励
  拿不到就用人工标注做监督、RL 只跑几百步；先把评测（pass^k）建起来
  比先动权重更划算。

## 小结

- 先判该不该练：私有知识、工具描述、Harness 结构三类问题不该动权重。
- 数据是**带工具往返的成功轨迹**，靠拒绝采样扩量；注入文本别蒸进权重。
- GRPO 的关键是**组内基线省掉 value model**、KL 进 loss 而非 reward。
- 奖励优先可验证；不可验证就上 rubric + 防作弊层，警惕 reward hacking。
- 环境（可复现的 rollout 集群）是真正的门槛，pass^k 是真正的验收线。
