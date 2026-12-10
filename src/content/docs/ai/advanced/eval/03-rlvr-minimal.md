---
title: 可验证奖励的最小可跑实现
description: RLVR 闭环怎么搭：verifier 的三种写法、判分器自身的三条工程约束、防奖励黑客的奖励组合，以及单机到底能不能跑通一步
level: advanced
core: false
---

## 核心一句话

**RLVR（Reinforcement Learning with Verifiable Rewards，可验证奖励强化学习）= 把
RLHF 里那个「学出来的奖励模型」换成一个确定性的判分函数**，模型只有在被判为
「可验证地正确」时才拿到奖励。它的门槛不在算法，而在三件具体的东西：

1. 一批**带标准答案或可判约束**的题（数学、代码、格式约束类指令）；
2. 一个**自己不会被打崩**的 verifier（判分要限时、要隔离、要防死循环）；
3. 一个**按组采样**的训练循环（同一题采多条，用组内相对好坏当基线）。

三件齐了，单机就能跑通一步；缺第 2 件，前两件越准，训练越容易在半夜挂掉。

本篇写给「已经会调 Agent、想把模型本身练强」的读者：**只讲能落地的最小闭环**，
不讲论文复现，也不给任何「练一遍涨多少分」的结论。

与 [Agentic 后训练](/ai/advanced/eval/02-agentic-post-training/) 的分工是：那篇回答
「该不该练、练什么数据、拿什么判」，本篇回答「判分器怎么写、会不会把自己跑挂、
一张卡能跑到哪一步」。两篇合起来才是这条链路的完整口径。

## 先把两个来源分清：算法 ≠ 规则奖励

这是站内和面试里最常串位的一点。两篇 DeepSeek 论文各贡献了一半：

| 来源 | 贡献的是 | 判分靠什么 |
| --- | --- | --- |
| DeepSeekMath（2024-02，GRPO 的出处） | **算法**：去掉 value model，用同题多输出的组内平均分当基线 | **奖励模型**：训练里用的是学出来的 ORM/PRM，不是规则判分 |
| DeepSeek-R1（2025-01，R1-Zero） | **奖励**：数学/代码/逻辑域用**规则奖励** | accuracy reward + format reward，纯确定性 |

原文口径可查。DeepSeekMath 在 4.1 节写的是
「GRPO ... obviates the need for additional value function approximation as in PPO,
and instead uses the average reward of multiple sampled outputs, produced in response
to the same question, as the baseline」，而它的训练段（4.2）明确说
「We construct the training set of reward models ... We train our initial reward model
based on the DeepSeekMath-Base 7B」——**用 GRPO 不等于用可验证奖励**。

DeepSeek-R1 那边才是规则奖励：「For DeepSeek-R1-Zero, we employ rule-based rewards to
deliver precise feedback for data in mathematical, coding, and logical reasoning domains.
Our rule-based reward system mainly consists of two types of rewards: accuracy rewards
and format rewards.」格式奖励的具体要求也写死了：推理过程放进
`<think>` / `</think>` 标签里，最终答案放进 `\boxed{}`，评测时
「Parse the final answer within \boxed{} and use a rule-based grader to determine
if it equals the ground truth. Round numerical values as needed, and use 'SymPy' to
parse expressions.」

> 记法：**GRPO 解决「一条奖励怎么反传到每个 token、要不要再养一个 value model」；
> RLVR 解决「这条奖励由谁给出」。** 两者可以组合，也可以各用一半。

## 一条最小闭环长什么样

```mermaid
flowchart LR
    P["题 + 可判约束<br/>（prompt 池）"] --> S["同一题采样 G 条输出<br/>（组内可比）"]
    S --> V["verifier 逐条判分<br/>对=1 错=0"]
    V --> A["组内归一化<br/>减均值除标准差"]
    A --> U["更新策略<br/>裁剪 + 贴近参考模型"]
    U --> P
    V -. 判分超时/异常 .-> X["该条丢弃<br/>不给奖励也不给惩罚"]
    class V hl
    class X bad
    classDef hl stroke-width:1.5px
```

三个动作的分工：判分（V）产生**稀疏的终局信号**；归一化（A）把它变成
**组内相对优势**；更新（U）只在「比同组平均更好」的方向上推模型。

Tülu 3 把这条链路的作用域一句话说清了：「RLVR leverages the existing RLHF
objective but replaces the reward model with a verification function」，
以及「the policy only receives a reward when its generated responses are
verifiably correct」。注意最后那句里的**只**：判不出来就是 0，不存在「感觉对」的
中间分。

## verifier 的三种常见写法

判分函数按「怎么拿到答案」和「怎么算相等」两个维度分档。三个真实实现足够覆盖：

**① 数字抽取（GSM8K 类）**——verl 的 `reward_score/gsm8k.py` 里是
`extract_solution(solution_str, method="strict")`：strict 用正则找
`#### (-?[0-9\.,]+)`，**取最后一次命中**，去掉逗号与 `$` 再比；flexible 退化成
「把所有数字串都抓出来，再从后往前找第一个不是 `.` 的」。入口签名还暴露了一个
常被忽略的开关：`compute_score(..., method="strict", format_score=0.0,
score=1.0)`——**格式对但答案抽不到时给多少分，是一个要显式拍板的参数**，
默认 0.0。文件顶部另有一条很实在的优化：

```python
_SOLUTION_CLIP_CHARS = 300

def extract_solution(solution_str, method="strict"):
    # 超长串上正则很慢：只匹配最后 300 个字符（数学答案通常在结尾）
    if len(solution_str) > _SOLUTION_CLIP_CHARS:
        solution_str = solution_str[-_SOLUTION_CLIP_CHARS:]
```

**② 表达式等价（MATH 类）**——不能比字符串。Tülu 3 的 MATH 那一路用的是
「extract the answer and determine correctness following the 'flex' MATH
evaluation logic」，而 `0.5` 与 `\frac{1}{2}` 要判等，就得走 SymPy 解析。
TRL 的 `accuracy_reward` 直接调 `math_verify` 的 `parse()` + `verify()`
（装依赖是 `pip install trl[math_verify]`），open-r1 的奖励实现同构，
只是把抽取配置写得更满：

```python
# 两边都是 first_match；差别在 normalization_config
LatexExtractionConfig(
    normalization_config=NormalizationConfig(   # open-r1 侧写全了开关
        nits=False, malformed_operators=False, basic_latex=True,
        equations=True, boxed="all", units=True,
    ),
    boxed_match_priority=0,          # Ensures that boxed is tried first
    try_extract_without_anchor=False,
)
```

`boxed_match_priority=0` 的作用是**优先只认 `\boxed{}` 里的内容**，避免从中间
步骤里捞到一个数当答案；TRL 侧的 `NormalizationConfig` 只留了 `units=True`——
**同一个判分库，归一化开关开多开少，直接影响你的准确率曲线，跨实验对比时
这些配置必须一致**。

**③ 沙箱跑单测（代码类）**——DeepSeek-R1 的描述是「for code competition prompts,
a compiler can be utilized to evaluate the model's responses against a suite of
predefined test cases」。open-r1 的实现里能看到具体代价：每条测试用例起一次
`subprocess.run(["python3", "-c", code], input=..., text=True,
capture_output=True, timeout=exec_timeout)`，`exec_timeout = 5`，
返回码非 0 直接算不过。

三种写法的判分粒度递增、成本也递增。**能从 ① 解决的别上 ②，能从 ② 解决的别上 ③**：
代码判分要占沙箱、要管超时、要防模型输出把执行环境打挂。

## 判分器自己会崩：三条工程约束

这是「能跑 demo」和「能跑一夜」的分水岭，三条都有可指认的出处。

**① 符号等价可能永远算不完。** TRL 的 `accuracy_rewards.py` 里有一段解释，
为什么判分要放到独立进程：`math-verify` 的超时用的是 `signal.alarm()`，
它「neither works outside the main thread nor interrupts sympy arithmetic
running in C: an answer like `5^{5^{5^{5^5}}}` makes `parse` or `verify`
run forever (huggingface/Math-Verify#65)」。所以它的 `_Grader` 起了一个
**独立判分进程**，通过 stdin/stdout 传 JSON 行，并且三层设限：

```python
GRADE_TIMEOUT = 30          # 单条答案判分超过 30s：杀掉进程、该条判 0 分
gold_parsed = parse(solution, parsing_timeout=10)
answer_parsed = parse(content, extraction_config=[...],
                      extraction_mode="first_match", parsing_timeout=10)
reward = float(verify(gold_parsed, answer_parsed, timeout_seconds=5))
```

注释把设计讲全了：「In the grading process they run on the main thread, so the
timeouts work for the slow cases they can stop, and a process stuck past
`GRADE_TIMEOUT` is killed and restarted」——**连参考实现也只能做到「杀掉再重启」**。

**② 答案抽取会「捞错地方」。** 长思维链里可能出现十个数字，strict 取最后一个
`####`、flexible 取最后一个可转 float 的串，两者口径不同；`\boxed{}` 优先级
不设 0 就会从中间步骤里捞。抽错一次，这条样本的 0 分就是在**惩罚格式**而不是
惩罚推理。

**③ 判不出来要区分「跳过」和「判 0」——这是两种不同的代价。**
TRL 与 open-r1 同口径：gold 解析不出来时 `return None`
（注释写「If the gold solution is not parseable, we assign `None` to skip this
example」）。**但超时那条判的是 0 分**（日志原文：「Grading an answer took
more than %s s, so it scores 0 and the grading process was restarted」）。
也就是说：题目本身有歧义 → 跳过（不污染梯度）；判分器被卡住 → 记 0
（宁可错杀一条）。自己写 verifier 时这两个分支要**显式选边并留日志**，
把「判分器故障」折算成 0 分去压模型概率，是这类训练里最隐蔽的自伤。

## 最小可跑：三档，从一张卡到一版集群

**第一档：官方十行起步（单卡可跑通一步）。** TRL 文档给的完整脚本是：

```python
# train_grpo.py
from datasets import load_dataset
from trl import GRPOTrainer
from trl.rewards import accuracy_reward

dataset = load_dataset("trl-lib/DeepMath-103K", split="train")

trainer = GRPOTrainer(
    model="Qwen/Qwen2.5-0.5B-Instruct",
    reward_funcs=accuracy_reward,
    train_dataset=dataset,
)
trainer.train()
```

同页给的对照量级是：这份配方跑 0.5B 模型、`torchrun --nproc_per_node 8`
「Distributed across 8 GPUs, the training takes approximately 1 day」——
**「跑得通一步」和「练得出东西」是两个成本**，别把前者当后者。

**第二档：单卡调试脚本已经有人写好。** allenai/open-instruct 的
`scripts/train/debug/grpo_fast.sh` 是明确给 debug 用的最小配置，关键几项
（访问于 2026-12-10 的 main 分支）：

```bash
uv run --active open_instruct/grpo_fast.py \
    --dataset_mixer_list ai2-adapt-dev/rlvr_gsm8k_zs 64 \
    --model_name_or_path Qwen/Qwen3.5-0.8B \
    --num_unique_prompts_rollout 8 \
    --num_samples_per_prompt_rollout 4 \
    --apply_verifiable_reward true \
    --max_prompt_token_length 512 --response_length 512 \
    --total_episodes 128 --num_learners_per_node 1 \
    --vllm_tensor_parallel_size 1 --single_gpu_mode
```

读这个脚本比读论文有用：它告诉你「最小可跑」实际是
**8 条 prompt × 每条 4 个采样 = 一个 32 条的组批次**，
`--single_gpu_mode` 是把 learner 和 rollout 挤在同一张卡上的开关，
`--apply_verifiable_reward true` 就是本篇那条判分链路。

**第三档：真配方要盯的超参。** open-r1 的
`recipes/DeepSeek-R1-Distill-Qwen-1.5B/grpo/config_demo.yaml` 给的组合是
`reward_funcs: [accuracy, format, tag_count]`、`reward_weights: [1.0, 1.0, 1.0]`、
`num_generations: 16`、`max_completion_length: 2048`、`learning_rate: 1.0e-06`、
`temperature: 0.7`、数据集 `open-r1/OpenR1-Math-220k`。
**注意 `num_generations: 16`**——组内至少要有可比的多条，否则归一化除的是
自己的标准差，优势直接失真。

同一份配置里还藏了一条容易忽略的强耦合，写在 `chat_template` 上方的注释：
「We edit the DeepSeek chat template to ensure (a) the reasoning block within
`<think>` and `</think>` is included in the completion and (b) the `<think>` tag
is not part of the prefill so that the format reward works」——
**格式奖励会反过来要求你改模板**：如果起始标签被算进 prefill，模型永远不会
在「被打分的那段文本」里输出它，格式奖励就恒为 0。

## 防奖励黑客：奖励组合不是只写一个对错

只给「对=1 错=0」会立刻被三种行为吃掉：绕圈重复、把长度撑爆、格式对了但内容空。
三个仓库给出的对策可以照抄结构：

| 攻击形态 | 站内的现成对策 | 出处 |
| --- | --- | --- |
| 复读凑长度 | n-gram 重复惩罚 `get_repetition_penalty_reward(ngram_size, max_penalty, language="en")`，`max_penalty > 0` 直接 `raise ValueError`；中文要显式 `language="zh"` 且依赖 jieba 分词 | open-r1 奖励实现（docstring 指向论文 2502.03373 附录 C.2） |
| 越写越长换命中率 | 长度余弦缩放：`get_cosine_scaled_reward(min_value_wrong=-1.0, max_value_wrong=-0.5, min_value_correct=0.5, max_value_correct=1.0, max_len=1000)`——**短而对**拿高分，**长而错**罚得轻 | open-r1 `rewards.py` |
| 直接截断在长上限 | 软性超长惩罚：`get_soft_overlong_punishment(max_completion_len, soft_punish_cache)`，在窗口内线性给负分、超限直接 -1 | DAPO 论文式 (13)，open-r1 已实现 |
| 答到一半就停 | EOS 惩罚：没生成结束符给 -10 | Tülu 3 第 6.2 节实现细节第 4 条 |
| 只学会套壳不给答案 | 拆成 accuracy / format / tag_count 三项加权，**格式只是三分之一** | open-r1 配方 `reward_weights` |

一句判断口径：**任何只奖励「答案对」的实现，最终都会退化成奖励「最像答案对的
那种输出」**。惩罚项要跟着采样统计走——先跑 100 条 rollout，看长度分布和重复率，
再决定加哪一条，而不是把五个惩罚全叠上。

## 过优化是真的：三条读数口径

Tülu 3 在 6.2 节把踩过的坑写成了结论，三条都可直接搬进自己的实验：

- **过优化会发生**：「As we lower the KL penalty, the trained model incurs more KL
  from the initial model. We observed that more KL divergence typically results in
  lower average scores」——判分域内的奖励涨了，**全域均分往往同时掉**；
  IFEval 那一路的过优化还单独放进了附录。
- **不要在可验证奖励上再叠奖励模型的分数**：「using only the verifiable rewards
  outperforms using scores from the reward model. Training with verifiable rewards
  with the scores from RM seems to introduce more noise」——判分函数已经给了
  确定性信号，再引一个噪声源是负收益。
- **PPO 那一侧的 value model 仍要养好**：RLVR 换掉的是 **reward model**，
  不是 value model。「Initializing RLVR's Value Function from a General RM Works
  Best」——用通用 RM 初始化 value 比用 DPO checkpoint 初始化更好。
  这一条正是 GRPO 存在的意义：它把 value model 整个省掉，
  代价是必须**同题采一组**。

- **判分域要专门造一个「同结构、异约束」的对照集**。Tülu 3 为指令跟随专门造了
  IFEval-OOD，结论直接写成小标题「Models generally overfit to IFEval」，正文是
  「there is a significant difference between performance on IFEval and
  IFEval-OOD of all the models, even though we created the latter to be
  structured very similar to the original dataset, just with a disjoint set of
  constraints」，并给出解释：「those models that do well on IFEval are likely
  overfitting to the specific set of constraints included in the dataset」——
  连数据集结构都一样、只换约束集合，分数就明显掉下来。
  **这是「verifier 覆盖的约束集合 ≠ 你想要的技能」最干净的一份证据**，
  对 Agent 同样成立：只验 5 种终态字段，练出来的就是那 5 种字段。

配套的两条纪律也值得抄：奖励曲线之外的东西要定期检——「we examine model
checkpoints every 40-100 steps and choose the best checkpoint on our development
evaluation set」；起点更强通常更好——「starting from a stronger model usually
results in better test set performance」。

## 回到 Agent：为什么这条链路比数学难落

本站的主线是 Agent 开发。RLVR 想练的是 Agent，卡点全在**判分**：

```mermaid
flowchart TB
    M["数学题<br/>终局可判"] --> V1["一个函数判对错<br/>verifier 可离线跑"]
    A1["Agent 任务<br/>多轮 + 有副作用"] --> V2["要判终态<br/>还要判过程合法性"]
    V2 --> R1["环境可得性：真接口/沙箱/幂等"]
    V2 --> R2["判分粒度：终态比对优于逐轮打分"]
    V2 --> R3["成本：一次 rollout 要跑完整工具链"]
    class V2 hl
    classDef hl stroke-width:1.5px
```

三条对应的现实约束：

1. **判分点从「一个答案」变成「一个世界状态」**——多 Agent 评测篇已经给了口径：
   比对终态，而不是逐轮打分。这条在 RL 里同样成立，因为中间步骤的正确与否
   往往依赖当时的工具返回。
2. **一次 rollout 贵得多**：数学判分是纯 CPU 正则，Agent 判分要真调工具、
   要能重置环境、要保证同一批次不同采样之间不互相污染（写操作尤其）。
3. **奖励要防的不是复读，是「绕过环境拿分」**：比如学会重复读同一个文件凑步数、
   或者在终态判分前把状态改成「看起来对」。判分器必须只认**它自己能核验的东西**，
   并且对不可核验的样本给 `None` 跳过，而不是给 0。

顺带把上一环接上：`pass@1` 上去不代表能力上去（见 pass^k 那篇），
**RLVR 训练曲线里的 verifiable reward 就是最容易被当成「变强了」的那根线**。

## RLVR 到底练出了什么：先别急着下结论

这是当前最有价值的一组分歧，值得完整读一遍：

- **怀疑方**（Yue et al., 2504.13837）：跨多个模型族、多种 RL 算法、数学/代码/
  视觉推理基准，用**大 k 的 pass@k** 做探针，结论是「the current training setup
  does not elicit fundamentally new reasoning patterns. While RLVR-trained models
  outperform their base models at small k (e.g., k = 1), the base models achieve a
  higher pass@k score when k is large」，并把现有 RLVR 的能力归到
  「originating from and bounded by the base model」；同文还指出把
  6 种流行 RLVR 算法摆在一起比较，它们「perform similarly and remain far from
  optimal in leveraging the potential of the base model」，而蒸馏反而能引入新的
  推理模式。
- **反驳方**（《RLVR Implicitly Incentivizes Correct Reasoning in Base LLMs》，arXiv
  2506.14245，同等贡献作者 Xumeng Wen / Zihan Liu / Shun Zheng）：引入 **CoT-Pass@K**——
  不光看最终答案，还判中间推理是否成立——在 AIME 2024/2025 上测出 RLVR 后模型
  相对 base 的一致差距（正文口径是「a consistent and significant performance gap
  between the models across all values of k (up to 1024)」，基座 Qwen2.5-32B vs
  DAPO-Qwen-32B），据此主张推理边界确实被外推了。该文同时承认 pass@k 单独用
  会**不可靠**：判中间步骤要靠一个轻量裁判模型（它用的是
  DeepSeek-R1-0528-Qwen3-8B 做 LLM-as-a-CoT-Judge，any-/all-/majority-correct
  三种策略），而 base 模型可能「CoT 错却恰好撞对答案」。
- **两边共同的教训**：判分域外的表现会掉。反驳方自己的数据里，Minerva 那一路
  「the post-RLVR model shows no improvement, likely due to a train-test domain
  mismatch. Minerva contains numerous physics problems and free-form answers,
  while the DAPO training data was restricted to math problems with integer
  answers」——**训练数据只允许整数答案，自由格式的物理题自然不涨**。
  但「域外」要分清是哪一种域外：DeepSeekMath 报的所谓 out-of-domain 是 CMATH
  （84.6% → 88.8%），**仍然是数学**，所以会涨；而 MATH 从 46.8% 涨到 51.7%、
  GSM8K 从 82.9% 到 88.2%，都是同域判分。换成答案格式不同的自由题就不涨——
  **判分器覆盖的「格式」比「科目」更能界定你的收益边界**，这条对 Agent 尤其重要：
  你的 verifier 认死一种终态 JSON，练出来的就只是把终态写成那副样子的能力。

给工程侧的口径就三句：**换指标前别比结论**（pass@1 / pass@k / CoT-Pass@k
是三件事）；**判分域就是能力域**（域外不涨是默认预期，不是异常）；
**大 k 才能看出是「练出新的」还是「更容易撞上」**。

## 落地清单：按顺序答这七个问题

1. 这批题**能不能被一个确定性函数判**？不能，就先别谈 RLVR（改做 SFT/蒸馏，
   或先把任务重切成可判形态）。
2. verifier 有没有**超时**？判分跑在哪个进程？被一个畸形答案卡住时会怎样？
3. 抽不到答案的样本给的是 `None` 还是 0？（给 0 就是在惩罚格式。）
4. `num_generations`（或 `num_samples_per_prompt_rollout`）够不够一组？
   组太小优势估计噪声极大。
5. 除 accuracy 外还挂了几项？每项**能不能解释清楚自己在压哪种退化**？
6. 域内奖励和**域外均分**是不是都进了曲线？只看一条等于没看。
7. 想练的是模型本身还是 Agent 系统？后者要先有可重置环境，
   这件事的难度通常高于换判分器。

## 高频追问速答

- **RLVR 和 RLAIF / 奖励模型最大的区别？** 信号来源：一个是确定性函数，
  一个是学出来的模型。前者的收益是**没有可被攻击的奖励模型**（不会学会讨好裁判），
  代价是**只能覆盖有唯一判据的域**；后者覆盖广，但需要额外的标注与过优化治理。
- **为什么不直接 SFT？** SFT 学的是「照着示范写」，RLVR 学的是「自己搜到被判对的
  写法」。前者受限于示范分布，后者能在同一批题上探索出示范里没有的路径——
  但也只能在判分器覆盖到的范围内探索。
- **verifier 要写成模型可微的一部分吗？** 不要。判分是外部函数：正则、SymPy、
  子进程跑测试，都在梯度之外。RL 只需要每条样本一个标量。
- **单机能练出什么？** 跑通闭环可以（0.8B～1.5B + 几百条题 + 一张卡足够出曲线），
  练出稳定能力提升不行——参照量级：官方配方里 0.5B 模型跑完整一轮是
  8 卡约 1 天，8B 的 RL 跑是 8 卡 65 小时。**先把它当实验台，别当生产线。**

## 小结

- RLVR 的替换动作只有一个：**reward model → verification function**，
  奖励变成「可验证地正确才给分」的二值信号。
- 算法与奖励来自两篇不同的论文：GRPO 省的是 **value model**（同题多采样算基线），
  规则奖励是 R1/Tülu 3 那一侧的东西；Tülu 3 用 PPO，所以仍然要养 value model。
- 最小闭环的难点不在训练，在**判分器的鲁棒性**：超时、隔离进程、
  只认 boxed、抽不到就跳过、别在超长文本上跑正则。
- 防黑客靠**组合奖励**（accuracy + format + 重复/长度惩罚 + EOS 惩罚）
  与**双曲线读数**（域内奖励 + 域外均分），过优化是已观测到的常态而非意外。
- 对 Agent 线，判分口径要先于训练配方：**比对终态**、环境可重置、
  不可判样本跳过；而 pass@1 的上涨不等于能力上涨。

## 本篇不写的东西（取证登记）

按「核不到一手就不写」的口径，以下内容**主动不写**，避免下轮又去补：

- 不给任何「跑 RLVR 涨 N 分」的收益承诺：三份配方（TRL 文档、open-r1 recipe、
  open-instruct debug 脚本）都没有给出可直接迁移的增益结论；
- 不复述 DeepSeek-R1 各基准分——那是**模型成绩**，不是本篇要的「实现」，
  且不同基座之间不可比；
- 不写 DAPO / GRPO+ 等算法改进的细节（clipping-higher、token-level loss 等）：
  本轮只逐字读了它们的引用位置，未读完对应章节，只保留 open-r1 里已落代码的
  `get_soft_overlong_punishment` 一条；
- 不写 verl 的 reward manager 架构与多机编排：本轮只读到
  `reward_score/` 下的判分函数本体（gsm8k、math_dapo）。另记一条**取径风险**：
  正文按函数名引用，因为仓库内该模块的目录层级正在迁移——本轮抓取时
  `verl/utils/reward_score/gsm8k.py` 返回 404，而函数体在
  `reward_loop/reward_score/` 一路下取到；网络随后超时，未能二次确认最终路径，
  故不写死完整路径；
- 不写「跑一遍能涨多少」的收益承诺：正文里出现的 46.8→51.7、82.9→88.2、
  84.6→88.8 是 DeepSeekMath **自己论文里报的自己基座**的数字，
  只用来支撑「判分格式界定收益边界」这一条口径，不构成任何可迁移的预期；
- 不写「RLVR 能不能用于工具调用训练」的任何现状判断：两篇分歧论文的视觉/代码
  实验都不是 Agent 环境，站内也还没有可指认的 Agent-RLVR 一手实现材料；
- 不写 KL 系数的推荐值：只核到「取值各家不同、且都没充分调」——Tülu 3 写的是
  「based on pilot experiments and did not tune it further」，open-instruct 的
  单卡调试脚本是 `--beta 0.01`，而 open-r1 那份 demo 配方里根本没有 `beta` 键
  （走默认值）。既然没横向比过，本篇就不给数字。

## 延伸阅读

- [DeepSeekMath（GRPO 原始论文，arXiv 2402.03300）](https://arxiv.org/abs/2402.03300)
- [DeepSeek-R1（arXiv 2501.12948）](https://arxiv.org/abs/2501.12948)
- [Tülu 3: Pushing Frontiers in Open Language Model Post-Training（arXiv 2411.15124）](https://arxiv.org/abs/2411.15124)
- [Does Reinforcement Learning Really Incentivize Reasoning Capacity in LLMs Beyond the Base Model?（arXiv 2504.13837）](https://arxiv.org/abs/2504.13837)
- [RLVR Implicitly Incentivizes Correct Reasoning in Base LLMs（arXiv 2506.14245，pass@k 之争的反方）](https://arxiv.org/abs/2506.14245)
- [TRL GRPO Trainer 文档](https://huggingface.co/docs/trl/main/en/grpo_trainer)
- [huggingface/open-r1（GRPO 配方与奖励实现）](https://github.com/huggingface/open-r1)
- [allenai/open-instruct（`scripts/train/debug/grpo_fast.sh`）](https://github.com/allenai/open-instruct)
- [verl 仓库的 `reward_score` 判分函数目录](https://github.com/volcengine/verl)
