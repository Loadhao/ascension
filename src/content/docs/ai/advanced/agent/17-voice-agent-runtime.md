---
title: 语音 Agent 的运行时契约：事件流、服务端 VAD 与打断
description: 端到端语音 API 怎么连、turn_detection 有哪些字段、打断时谁停播谁截断、挂起的工具调用怎么收，以及哪些延迟数字不能当文档结论
level: advanced
---

[语音交互那篇](/ai/intermediate/llm/09-voice/) 算的是**三段流水线的延迟账**——
ASR、LLM、TTS 各压多少。本篇是它的交付层续篇：当你把语音接成一个**能调工具、
会被打断、要挂几十分钟的 Agent**，需要知道的运行时契约——**连接形态、事件名、
VAD 字段、打断时谁做什么，以及被打断那一轮的工具调用怎么收**。

## 一、连接形态：有状态的长连接，不是一次请求

| 事实 | 口径（官方原句） |
| --- | --- |
| 浏览器用 WebRTC、服务端用 WebSocket | OpenAI：「The session connects over WebRTC in the browser or WebSocket on the server.」 |
| 电话侧还有第三种 | 同一篇把 SIP 与两者并列：「In WebRTC and SIP connections the server manages a buffer of output audio…」 |
| 连接本身即会话状态 | Gemini Live API 的规格表：「Protocol \| Stateful WebSocket connection (WSS)」 |
| 会话有硬上限 | OpenAI：「The maximum duration of a Realtime session is **60 minutes**.」 |

最后一条是工程约束而不是 trivia：**60 分钟到点必须重开连接**，所以会话状态
（已说了什么、进行中哪一步、待执行的工具调用）不能只活在那条 socket 上——
这正是[服务化那篇](/ai/advanced/agent/13-agent-serving/)的事件日志与检查点在
语音场景的用法：断线、翻页、跨实例迁移都靠它重建。

音频格式也各家写死在文档里，别按"传个文件上去"的直觉设计：Gemini 的规格表是
输入「Audio (raw 16-bit PCM audio, 16kHz, little-endian), images (JPEG <= 1FPS),
text」、输出「Audio (raw 16-bit PCM audio, 24kHz, little-endian)」，并注明输入
原生 16kHz、需要时服务端会重采样；最佳实践是「Send audio in chunks of 20ms to
40ms.」。**"视频输入"其实是每秒不超过 1 帧的 JPEG，不是视频流**——按字面理解
会做出错误的设计假设。

## 二、事件名是协议，不是可替换的实现细节

语音 API 的一次会话是**一串带语义的事件**。OpenAI 侧真实事件名（拼写按 API
reference 现算确认）：

```text
session.created / session.updated
input_audio_buffer.speech_started / .speech_stopped
response.created / response.output_item.added
response.function_call_arguments.delta / .done
conversation.item.created / .input_audio_transcription.completed
response.output_audio.delta
response.output_audio_transcript.delta
response.done            # 被打断时 response.status = cancelled
```

两个必须照抄进心智模型的点：**函数参数也是流式碎片**
（`response.function_call_arguments.delta`），以及**被打断不是错误而是终态**
（`response.done` 带 `cancelled`）。文本侧那套「按 index 分槽 + 解析要 guard」
的纪律在这里一字不改地适用，见
[流式与中断](/ai/intermediate/agent/17-streaming-interrupt/)。

还有一条会咬人的**字段改名**：GA 用的是 `output_modalities`，取值只有
`"text"` 与 `"audio"`、默认 `["audio"]`，且「It is not possible to request both
`text` and `audio` at the same time.」——本次核实在 API reference 里 `modalities`
的 69 处命中全是新名。**照旧文档写 `modalities: ["text","audio"]` 会当场失败**。
Gemini 侧对应字段是 `response_modalities`，同样二选一（`"AUDIO"` / `"TEXT"`）。

## 三、服务端 VAD：判"说完没"的旋钮在谁手里

OpenAI 的开关路径是 `session.audio.input.turn_detection`（经 `session.update`
下发），两种类型 `server_vad` 与 `semantic_vad`，共有参数 `threshold`（0 到 1）、
`prefix_padding_ms`、`silence_duration_ms`、`create_response`、
`interrupt_response`；`semantic_vad` 独有一个 `eagerness`（`auto`/`low`/`high`）。
读这几个字段名就能读出产品取向：`create_response` 决定"沉默了要不要自动答"，
`interrupt_response` 决定"客户插话要不要掐断当前回答"——**这两件事都不是
默认你必须接受的行为，而是你可以关的策略**。

Gemini 给的是同一层旋钮的另一套命名：
`realtime_input_config.automatic_activity_detection` 下的 `disabled`、
`start_of_speech_sensitivity`、`end_of_speech_sensitivity`、`prefix_padding_ms`、
`silence_duration_ms`；并且**允许完全手动**：`activity_start` / `activity_end` /
`audio_stream_end`。

工程结论：**先试自动 VAD，但一定留手动通道**。电话窄带、背景嘈杂、说话人
习惯长停顿的场景，静音阈值会把"想插一句"判成"说完了"；手动通道是你唯一的
退路，也是把判据换成自家模型（比如自己判语义完整）的接口。

## 四、打断到底谁做什么：最容易写错的一节

常见的错误口径是"服务端会自动处理打断"。真实分工按传输方式不同：

- **WebRTC / SIP**：服务端管输出缓冲，官方就是这句
  「Realtime API handles interruptions when VAD is enabled, in that it detects
  user speech, cancels the ongoing response, and starts a new one.」；
- **WebSocket**：客户端必须自己动手——官方指令是「On
  `input_audio_buffer.speech_started`, immediately stop playback of the model's
  audio and discard any queued audio for that item.」，然后发
  `conversation.item.truncate`（带 `item_id` / `content_index` /
  `audio_end_ms`）告诉服务端**实际播到哪儿**。不这么做，你听到的仍是整段；
- **转写不会自动对齐**：官方注明截断「doesn't provide a truncated transcript.」
  也就是说音频截了、`output_audio_transcript` 仍是全文。

Gemini 侧的机制更值得注意：「When VAD detects an interruption, the ongoing
generation is canceled and discarded. Only the information already sent to the
client is retained in the session history.」——**只有已经发给客户端的部分进
历史**。这条决定了"模型以为自己说了什么"，也决定了下一轮它的话为什么接得上
或接不上。打断信号是 `server_content.interrupted`。

至于"未播出的文本要不要丢"，那是**编排框架的约定，不是通用标准**：Pipecat
的官方文档写「The TTS service stops synthesizing, clears its text aggregation
and word timestamps, and drops pending output. The output transport drains its
audio queue, discarding audio that was generated but not yet played.」，RTVI 的
`bot-interrupted` 写「A client should drop the bot's text that hadn't been
spoken yet.」；Twilio ConversationRelay 则把它做成显式开关 `interruptible`，
取值 `none` / `dtmf` / `speech` / `any`。**换框架就得重读这套语义。**

## 五、被打断那一轮，挂起的工具调用怎么办

这是语音 Agent 独有、文本 Agent 没有的问题：**用户打断的是"说"，不是"做"**。
三件事必须自己定清楚，否则会出现"用户喊停了，订单还是下出去了"：

1. **参数未流完的调用一律不执行**——`function_call_arguments.delta` 还在来，
   `response.done` 就 `cancelled` 了，此时按[流式篇](/ai/intermediate/agent/17-streaming-interrupt/)
   那条同一口径处理：半截 JSON 不作废重来就是错，必须显式作废；
2. **服务端会替你丢一部分**：Gemini 明确「The Gemini server then discards any
   pending function calls…」——**依赖这条要在文档里写明是厂商行为**，OpenAI
   侧没有对应明文，别外推；
3. **已经"播出"的动作要落账**：把 `speech_started` 的时刻、`truncate` 的
   `audio_end_ms`、以及被打断那一轮里已提交的 tool call 一起写进事件日志。
   没有这三样，你事后无法回答"它到底有没有说过那句话"，也无法重放。

```mermaid
sequenceDiagram
    participant U as 用户
    participant C as 客户端
    participant S as 语音服务
    S-->>C: response.output_audio.delta（正在播）
    U->>S: 插话
    S-->>C: input_audio_buffer.speech_started
    C->>C: 立即停播并丢弃排队音频
    C->>S: conversation.item.truncate(audio_end_ms)
    S-->>C: response.done（status=cancelled）
    C->>C: 半截 function_call 作废 + 落事件日志
    S-->>C: response.created（新一轮）
```

## 六、端到端能不能调工具，以及什么时候仍该用三段

「端到端语音模型不能调工具」是流传很广的错觉。OpenAI 的原文是「The Realtime
models also support **function calling**」，语音 Agent 指南另有工具与 MCP 一节。
真实的取舍形状是：

- **模型档位影响工具效果**：官方对 mini 档的说法是「The tradeoff here tends to
  be intelligence related to instruction following and function calling, which
  won't be as effective in the mini model.」——**降成本会降工具遵循度**；
- **要插手文本就别端到端**：官方给的 chained 正当理由正是「Use this path when
  you want to inspect or transform text between speech recognition, your agent,
  and speech generation.」——需要热词、审查、脱敏、改写时，这三段接缝就是必须
  存在的；
- **信息损失是论文的表述**：Moshi 论文写文本作为中间模态时非语言信息会丢，
  且这类系统「rely on a segmentation into speaker turns, which does not take
  into account overlapping speech, interruptions and interjections」——**轮次切分
  本身就吃不掉重叠说话与插话**。

## 七、延迟：能引的账和不能引的账

:::caution[别把厂商营销数字当文档结论]
本次核查在 OpenAI 的 Realtime 与语音 Agent 文档里**没有**找到"级联延迟多少
毫秒"的区间口径，Cost optimization 页只给计费换算：「audio tokens in user
messages are 1 token per 100 ms of audio, while audio tokens in assistant
messages are 1 token per 50ms」。两篇官方博客亦无可指认的 ms 值。
所以「语音 Agent 必须 300ms 内响应」这类说法，只能标为经验值或第三方基准，
**不要写成官方结论**——包括本篇前面那篇流水线笔记里的 300~500ms。
:::

可指认的量化说法目前来自论文而不是厂商文档。Moshi（arXiv 2410.00037）对级联
架构的判断是「Such frameworks cannot emulate the experience of real
conversations. First, their complexity induces a latency of several seconds
between interactions.」，自报「a theoretical latency of 160ms, 200ms in
practice」，并把它对齐到「the 230 ms average in natural conversations measured
over 10 languages (Stivers et al., 2009)」。

要落自己的监控，**先按阶段拆，不要只报一个总延迟**。LiveKit 的会话追踪把阶段
定义成 E2E、STT delay、EOT、LLM TTFT、TTS TTFB、Realtime TTFT——这套阶段名是
可复用的观测词表（它只给字段，不给阈值；阈值得你自己的业务定）。语音这条链
最容易省的不是模型，而是**别串行等全量**：边收音频边判轮次、边出文本边合成。

## 八、"三家支持语音"这句话现在还不成立

Anthropic 侧本次核查的结论是**没有**：把 docs.claude.com 的 sitemap 全量 5,638
条 URL 按 audio / voice / speech 三个关键词筛，命中 **0 条**；模型总览写「All
current models support text and image input, text output, multilingual
capabilities, vision, and tool use.」，streaming 文档只有文本 SSE；
`/en/docs/guides/voice-mode` 返回 404。

**这是阴性证据，只能写成"截至本次核查未发现"**，不能写成"永远不做"。做选型时
这条的实际含义是：接 Claude 的语音产品，ASR 与 TTS 必然在你自己这一侧，
延迟账与打断语义也全归你实现——上面那套 WebSocket 客户端职责，你会一个不落
地自己写一遍。

:::note[取证口径]
本篇的 OpenAI 条目逐字核自 developers.openai.com 的指南与 API reference；
Gemini 条目核自 ai.google.dev 官方页的文档镜像（本次直连该域名超时），建议
落地前再点开原页复算一次字段名；Pipecat 核自其官方文档仓库、Twilio 核产品
文档、Moshi 核 arXiv 原文。**截至 2026-12 的核查结果，会过期。**
:::

## 高频追问速答

- **语音 Agent 和文本 Agent 的运行时差在哪？** 三处：连接是有状态长连接且有
  60 分钟硬上限；输出是音频缓冲，打断要**客户端停播 + 显式 truncate**；打断
  只打断"说"，工具调用要不要作废得自己定并落账。
- **服务端 VAD 打开就完事了？** 不是。`create_response` 与 `interrupt_response`
  是策略开关，嘈杂线路要靠手动通道（Gemini 的 `activity_start` /
  `activity_end` / `audio_stream_end`）兜底。
- **端到端是不是就不需要 ASR/TTS 的调优了？** 热词、音色、可控性那几件事换成
  了别的形态：想干预中间文本，官方自己就建议走 chained。

## 小结

- 语音运行时是**事件流 + 有状态长连接**：事件名与 `output_modalities` 这类
  字段拼写是协议的一部分，照旧文档写会当场失败。
- 打断的分工按传输方式不同：WebRTC/SIP 服务端管缓冲，**WebSocket 要你停播并
  `conversation.item.truncate`**，且转写不会跟着截断。
- 被打断那一轮：**参数没流完的调用一律作废**，已提交的写进事件日志；Gemini
  会丢 pending function calls 是厂商行为，别外推给别家。
- 延迟的毫秒数目前没有厂商文档口径，可引的是论文的 several seconds 对
  160/200ms，以及 LiveKit 那套阶段词表——**先拆阶段再谈优化**。
