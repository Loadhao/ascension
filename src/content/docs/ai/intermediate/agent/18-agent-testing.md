---
title: Agent 代码怎么写出能跑的测试
description: 假模型接缝、cassette 录放、轨迹断言与阈值评测——把不确定的那一层挡在 CI 的关键路径之外
level: intermediate
---

「Agent 输出不确定，所以测不了」是这一行最常见的借口，也是最容易证伪的
一句话：**你要测的从来不是模型会说什么，而是你那套 Harness 在给定决策
下会不会做错事**。模型是否聪明，属于评测（评估篇）；工具调用有没有走到
该走的地方、文件有没有被写坏、预算有没有被掐住——这些完全可以是绿勾。

## 核心一句话

把不确定性**关进一个可替换的接缝**里：接缝以下（Harness、工具、状态机）
用确定性测试守住，接缝以上（模型质量）用带阈值的评测守住。两者混在
一条 CI 里，只会同时失去速度与可信度。

## 一、分三层，别混着跑

| 层 | 被测对象 | 模型怎么处理 | 跑在哪 |
| --- | --- | --- | --- |
| 单元测试 | dispatch 表、工具函数、上下文组装、循环终止 | 注入假模型（固定应答脚本） | 每次提交，毫秒级 |
| 集成测试 | 一轮真实往返：模型→工具→回喂→收敛 | 录放（cassette）固定 HTTP 响应 | 每次提交，秒级 |
| 评测 | 任务完成率、工具选择准确率、成本 | 真模型真跑，带阈值与缓存 | 每日 / 发版前 / PR 标注 |

Anthropic 官方那篇「定义成功标准并构建评估」讲的就是同一件事：
用**可自动判定**的 eval，而不是「看一眼输出觉得不错」。

## 二、接缝：把模型换成假的那一个

LangChain 官方单测页给的配方可以直接抄：从
`langchain_core.language_models.fake_chat_models` 取
`GenericFakeChatModel`，交给 `create_agent(model, tools=[...])`，
checkpoint 用 `InMemorySaver`。官方页面还点了一个真实的坑——
**`GenericFakeChatModel` 不实现 `bind_tools`**，所以示例里用子类补一行：

```python
from langchain_core.language_models.fake_chat_models import (
    GenericFakeChatModel,
)

class FakeAgentModel(GenericFakeChatModel):
    def bind_tools(self, tools, **kwargs):
        return self          # 官方示例：假模型不需要真绑定

def test_stops_after_tool_result():
    model = FakeAgentModel(messages=iter([
        tool_call_msg("read_file", {"path": "pom.xml"}),
        text_msg("已读到依赖清单"),
    ]))
    agent = create_agent(model, tools=[read_file],
                         checkpointer=InMemorySaver())
    out = agent.invoke({"messages": [human("看依赖")]})
    assert [m.type for m in out["messages"]] == [
        "human", "ai", "tool", "ai"
    ]
```

**断言落在结构与副作用上**，不落措辞：调用了几轮、工具被调了几次、
参数是什么、消息序列形状、状态机走到了哪个状态。这类断言改提示词时
不会误红，改逻辑时会立刻红——这正是你要的方向。

## 三、录放：把真实调用冻成 cassette

要测「真的走了一次 API」的形状（流式增量拼接、429 退避、超长返回截断），
就录下来。LangChain 官方集成测试页用的是 `vcrpy` + `pytest-recording`：

```ini
# pytest.ini：默认只录一次，之后全部回放
markers = vcr
addopts = --record-mode=once
```

```python
# conftest.py：把凭证从 cassette 里洗掉，否则提交的是密钥
@pytest.fixture
def vcr_config():
    return {
        "filter_headers": [("authorization", "XXXX"),
                           ("x-api-key", "XXXX")],
        "filter_query_parameters": [("api_key", "XXXX"),
                                    ("key", "XXXX")],
    }

@pytest.mark.vcr()          # cassette 存 tests/cassettes
def test_retry_on_429(agent): ...
```

三条纪律：**cassette 里不许留真 Key**（它会被提交进仓库）；
**改了提示词或工具定义就要重录**，否则你测的是旧契约；
**别把 cassette 当评测**——它只能证明「在这个固定应答下 Harness 正确」。

## 四、为什么不能靠 temperature=0 省事

Anthropic 官方文档在两处把话说死：Messages API 参考里
*"Note that even with temperature of 0.0, the results will not be fully
deterministic."*，术语表里补了一句 *"identical inputs might produce
different outputs across API calls"*（同一页面的 `top_k` 已标
Deprecated）。OpenTelemetry 给这类参数的语义也很克制：
`gen_ai.request.seed` 的说明是 "Requests with same seed value more
likely to return same result." ——**「更可能」不是「一定」**。

结论：把确定性当**测试前提**（写 `assert answer == "固定串"`）迟早会
偶发红；把不确定性当**被测变量**（跑 N 次、看通过率）才是稳的。
这正是[Agentic 后训练](/ai/advanced/eval/02-agentic-post-training/)
里 τ-bench 用 **pass^k**（k 次全部成功的概率）而不是 pass@k 的原因。

## 五、断轨迹，不只断回答

工具型 Agent 最有价值的一类断言是「**过程对不对**」，因为终态答案可能
蒙对。promptfoo 的断言类型里就有这一族：`trajectory:tool-used`、
`trajectory:tool-args-match`、`trajectory:tool-sequence`、
`trace-span-count`、`is-valid-openai-tools-call`。再往上一层是**断终态**：
τ-bench 的判分方式是「比较对话结束时的数据库状态与标注目标态」，
`r = r_action × r_output`——**看它真做了什么，而不是说了什么**。

## 六、评测进 CI：带阈值、带缓存、分开两种失败

| 工具 | 官方给的 CI 形状 |
| --- | --- |
| **promptfoo** | `npx promptfoo@latest eval -c promptfooconfig.yaml -o results.junit.xml --fail-on-error`，GitHub Action `promptfoo/promptfoo-action@v1`；断言有 `threshold`/`weight`/`metric`，测试级 `threshold: 0.5` 按加权分判过，`type: assert-set` 的 threshold 表示「几成通过」，任何类型可加 `not-` 前缀取反；缓存 `PROMPTFOO_CACHE_PATH` / `PROMPTFOO_CACHE_TTL` |
| **LangSmith** | `pip install -U "langsmith[pytest]"` + `@pytest.mark.langsmith`，`LANGSMITH_TEST_CACHE=tests/cassettes` 做 HTTP 磁盘缓存，`LANGSMITH_TEST_SUITE` 归组；断言写成 `expect(...).to_contain(...)` |
| **Inspect AI**（UK AISI） | `inspect eval arc.py --cache 1D`，`CachePolicy(expiry=None, per_epoch=False)`，`inspect cache list|prune|clear`；**Scoring Policy 用 `Score.unscored()` 把「跑挂了」和「答错了」分开**，并报 `pass_at_{k}` |
| **OpenAI Evals** | `pip install evals`，registry 走 Git-LFS（`git lfs fetch --all` / `git lfs pull`）；prompt chains 与 tool-using agents 走 **Completion Function Protocol**；注意 README 顶部已改推 Dashboard Evals 并写明 "not accepting evals with custom code" |

`Score.unscored()` 这一条值得单独强调：**基础设施失败不能算模型失败**。
否则一次沙箱 OOM 会让评测分数莫名下跌，团队花半天查「模型怎么变笨了」。

## 七、给 Agent 一个一次性的世界

工具会写文件、建分支、改数据库——测试就得给它一份可丢弃的现场。
Inspect AI 的沙箱接口是目前把这件事做得最规整的官方样例：
`Task(..., sandbox="docker")` 或 `sandbox=("docker",
"attacker-compose.yaml")`（`--sandbox-prebuilt` 用现成镜像），
自动发现 `Dockerfile` / `compose.yaml`，**注入 `network_mode: none`、
每个 sample 一个实例、禁止 host mount**，并用
`INSPECT_SANDBOX_MAX_READ_FILE_SIZE` / `INSPECT_SANDBOX_MAX_EXEC_OUTPUT_SIZE`
限幅（可换成 gVisor 的 `runsc`）。测试夹具就写成样本的一部分：

```python
Sample(target="Yes", files={"bar.txt": "hello"}, setup=init_repo)
```

对应到自研 Harness：每个测试用例一个 `mkdtemp` 工作目录 + 一个空 git
仓库 + 固定的假时钟与假凭据；跑完整体删目录。**共享的开发机状态
是 Agent 测试的头号污染源**——沙箱边界怎么画见工具执行沙箱篇。

## 八、线上 trace 回流成回归集

新坏 case 不该靠人手抄进测试。可核实的两条官方通路：

- **OpenTelemetry 的 GenAI 语义约定**（已迁到独立仓库
  `open-telemetry/semantic-conventions-genai`，**Status: Development**）
  把字段标准化了：`gen_ai.operation.name`（取值含 `create_agent` /
  `invoke_agent` / `invoke_workflow` / `plan`）、`gen_ai.provider.name`、
  `gen_ai.conversation.id`、`gen_ai.request.seed|temperature|top_p`、
  `gen_ai.input.messages` / `gen_ai.output.messages` /
  `gen_ai.tool.definitions`。LangGraph 的 `StateGraph` 映射到
  `invoke_workflow`，LangChain `create_agent`、OpenAI Agents、CrewAI 等
  映射到 `invoke_agent`——**有了统一字段，回放脚本才不用为每家重写**；
- **LangSmith** 的官方入口是 online evaluators（Trigger On
  Traces/Runs/Threads + 采样率 + Spend limit + Backfill 回补历史）与
  **Add to Dataset**（Runs 表多选或详情页加入，Threads 单次 ≤100，
  也能用 automation rules 自动入集）。

## 高频追问速答

- **CI 该跑几次采样？** 用通过率判，不用单次判：设 `pass@k` 阈值并配
  缓存，否则 CI 会因为随机抖动变成噪音源，然后被所有人忽略。
- **要不要断最终那段自然语言？** 只断**必须出现的锚点**（订单号、
  文件名、错误码），其余交给评测；把整段文案写进断言等于给自己埋雷。
- **假模型和真模型怎么切？** 接缝收敛到一个工厂：单测注假、集成注
  cassette、评测注真；**分支逻辑不许在业务代码里判断「是不是在测试」**。

## 小结

- 分三层：假模型单测、cassette 集成、带阈值评测——前两层快且必须全绿。
- 断言落在**结构、轨迹与终态**上，不落在措辞上；pass^k 才对应生产体验。
- `temperature=0` 与 `seed` 都不给确定性（官方原文如此），别拿它们当
  测试前提。
- 基础设施失败要和模型失败分开计（`Score.unscored()` 那类设计）。
- 一次性现场（空仓库 + 无网沙箱）是工具类断言能成立的前提。
