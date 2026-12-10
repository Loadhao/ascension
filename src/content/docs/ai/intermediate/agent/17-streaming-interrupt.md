---
title: 流式与中断：Agent 的交互运行时
description: 事件流怎么拼工具参数、断流怎么语义续写、取消与人在环怎么把循环暂停住
level: intermediate
---

裸写 Demo 时一次调用是一个**返回值**；做成产品后它是一串**事件**——
文本一段段到、工具参数一点点拼、思考块单独流、可能要停下来等人点头。
这一层做不好，前面的循环、工具、权限再正确，用户体验也是「转圈三十秒
然后要么全有要么报错」。本篇讲这个交互运行时的四件事：
**怎么拼、怎么断、怎么取消、怎么停下来等人**。

## 核心一句话

Agent 的一次回答是**可中断、可续写、必须落盘的事件流**：
拼接按 `index` 分槽，取消靠客户端断连加循环自查，人在环靠
`stop_reason` 分流——**没有哪一层能靠「等 HTTP 返回」实现**。

## 一、事件流：把一次回答当成序列

以 Anthropic Messages API 的流式为例，官方定义的事件顺序是
`message_start` → 每个内容块的 `content_block_start` → 任意多个
`content_block_delta` → `content_block_stop` →（一个或多个）
`message_delta` → `message_stop`，期间可以散布任意数量的 `ping`，
异常时是 `error`（如 `overloaded_error`，等价 HTTP 529）。三条常被忽略
的细节：

- **`index` 是权威的**：原文 "Each content block has an `index` that
  corresponds to its index in the final Message `content` array."
  所有 `content_block_*` 事件都带它——**按 index 分桶，不要按到达顺序猜**；
- **不是所有块都有 delta**：`redacted_thinking`、服务端工具的结果块
  （如 `web_search_tool_result`）、fallback 块都是**整块到达**；
- **`delta` 类型要分支处理**：`text_delta`、`thinking_delta`、
  `input_json_delta`，以及 `content_block_stop` 之前必到的 `signature_delta`；
  `message_delta` 里的 `usage` 是**累计值**，别当增量累加。
  未知事件类型必须优雅忽略——协议在长，前向兼容是客户端的责任。

## 二、工具参数是「字符串碎片」，不是 JSON

最多人踩的一处：`tool_use` 的输入参数以 `input_json_delta` 下发，
载荷字段叫 `partial_json`，**它是字符串片段**。`content_block_start`
里那个 `input: {}` 只是占位——官方原文说得很清楚：
*"The empty object marks the slot in the content array. The delta
strings build the real value."* 而最终的 `tool_use.input` 恒为对象。
于是标准累加契约是：start 置空串 → 每个 delta 追加 → stop 时解析。

```python
slots = {}  # index -> 累加状态
for ev in stream:
    if ev.type == "content_block_start":
        slots[ev.index] = {"text": "", "json": "", "block": ev.content_block}
    elif ev.type == "content_block_delta":
        d, box = ev.delta, slots[ev.index]
        if d.type == "text_delta":
            box["text"] += d.text
        elif d.type == "input_json_delta":
            box["json"] += d.partial_json
    elif ev.type == "content_block_stop":
        s = slots[ev.index]
        if s["block"].type == "tool_use":
            try:
                args = json.loads(s["json"] or "{}")  # 必须 guard
            except json.JSONDecodeError:
                args = None  # 见下面的回包约定
```

**parse 一定要兜住**，这不是防御性编程的洁癖，而是有官方回包约定的：
解析失败时按 tool use 的规矩回一个 `tool_result` 并带
`is_error: true`，内容形如 `{"INVALID_JSON": "..."}`——**把它当一次
可恢复的工具错误交给模型**，而不是让进程抛栈。

还有一条取舍：默认行为是服务端**缓冲并校验每个 key/value** 后再切块下发，
所以你通常能拿到合法 JSON；打开逐工具的 `eager_input_streaming: true`
可以更低延迟，但官方明确它会跳过缓冲与校验，**可能收到残缺甚至非法
的 JSON**，且 `stop_reason: "max_tokens"` 会把参数截断。
低延迟和「参数一定完整」在流式里是一对矛盾，选之前想清楚这条链路
下游是谁。

## 三、OpenAI 侧的两个对照点

同类的坑在 OpenAI 上换了形状，值得放一起记：

- **usage 是最后单独一块**：`stream_options.include_usage` 打开后，
  官方描述是在 `data: [DONE]` 之前多流一个 chunk，它的 `usage` 是整请求
  统计而 `choices` 恒为空数组，其余 chunk 的 `usage` 为 null；
  同时官方警告**流被打断就拿不到这个 usage chunk**——所以成本账本
  不能只依赖它（服务端账本怎么兜，见 Agent 服务化篇）；
- **并行工具调用靠 `index` 分槽**：`delta.tool_calls[]` 的 schema 里
  `index` 是 **required 整数**，而 `id`、`function.name`、
  `function.arguments` 都是可选，`arguments` 同样是增量字符串——
  **不按 index 分槽，两个并行调用会拼成一坨**；
  官方还注明模型不保证生成合法 JSON，需自行校验，
  `finish_reason` 为 `"tool_calls"`。
- **Responses API 是有状态的那一套**：事件是判别联合
  （`response.created` / `output_item.added` / `output_text.delta` /
  `function_call_arguments.delta` / `output_item.done` /
  `response.completed` / `failed` / `incomplete` / `error` 等），
  带 `sequence_number`，文本类事件还带 `response_id` / `item_id` /
  `output_index` / `content_index`；多轮靠 `previous_response_id` 串。
  **看到 `sequence_number` 就该意识到：它可以当你的事件游标。**

最后一条是通用的工程结论：**别把厂商事件原样透传给自己的前端**。
在 Harness 层翻成自己的小协议（`token` / `tool_start` / `tool_args` /
`tool_result` / `done` / `error` / `need_input`），前端只认这套——
换模型、双供应商、离线回放都不会波及界面。

## 四、取消：先接受「没有服务端取消」这个事实

想「按停」一个正在生成的回答，能依赖的机制比想象少：

| 事实 | 口径 |
| --- | --- |
| Anthropic Messages 没有服务端取消端点 | 流式文档里没有 cancel/abort 这回事，只有客户端行为 |
| SDK 侧的 `close()` | 文档字符串：*"Close the response and release the connection."*，读完全文会自动调用；`with client.messages.stream(...)` 退出即关 |
| OpenAI Responses 的 `POST /v1/responses/{id}/cancel` | **仅限** `background: true` 创建的响应；Chat Completions 无取消端点 |
| 断连后服务端是否真的停止生成、是否继续计费 | 两家均无官方说明——**不要写进你的成本假设** |

所以取消要做在**两层**：客户端断流（省带宽、省感知延迟）+
**Harness 自己检查取消标志并停止发起下一次调用**（这才是真省钱的闸）。
这也解释了服务化篇那条纪律：取消是写一个标志位、由循环在安全点收尾，
而不是从外部强杀线程——强杀会让会话停在一个说不清的状态。

## 五、断流恢复：是「语义续写」，不是断点续传

两家都**没有 SSE 级的 resume**（文档里没有 `Last-Event-ID` 相关约定，
OpenAI 规范里的 `resume` 只出现在 fine-tuning / agents 端点）。
Anthropic 在流式文档的 Error recovery 一节给的是**语义层面**的恢复策略，
并且按模型版本分两种写法：Claude 4.5 及更早，把已收到的部分响应作为新
assistant 消息的开头重发；Claude 4.6 及以后，改为发一条 user 消息：
*"Your previous response was interrupted and ended with
[previous_response]. Continue from where you left off."*

要点在最后一句：**`tool_use` 与 `thinking` 块无法部分恢复**，只能从最近
的文本块续。所以断流时不要试图「把半截 JSON 拼完再执行」——
要么这段工具调用作废重来，要么按上面那个 guard 分支走错误回包。

**别把 HTTP 层的重试和语义层的续写混为一谈**：重试是同一请求重发，
续写是「你刚说到这儿，接着说」。前者由 SDK 退避处理，后者要靠你把
已收到的内容落盘（回到服务化篇的事件日志与检查点）。

## 六、人在环：让循环可以被合法地暂停

工具循环的官方契约是五步：`stop_reason: "tool_use"` → 执行工具 →
回 `tool_result` → 把原消息 + assistant 响应 + tool_result 一起重发 →
继续，直到 `stop_reason` 变成 `end_turn` / `max_tokens` /
`stop_sequence` / `refusal` 之一退出。另有一个特殊值 `pause_turn`：
服务端工具跑到触顶时给出，官方解释是 *"A paused turn means the work
isn't complete; re-send the conversation (including the paused response)
to let the model continue where it left off."*

「等人点头」就挂在这条契约上。Anthropic 的工程指南原话是
*"Agents can then pause for human feedback at checkpoints or when
encountering blockers."*，并建议同时加 stopping condition（如最大迭代数）。
落到实现，Claude Agent SDK 已经把这一层做成 API，形状值得抄：

- `canUseTool` 回调：只在权限流程判到「要问人」时被调用；
- `permissionMode`：`default` / `dontAsk` / `acceptEdits` / `plan` /
  `auto` / `bypassPermissions`；`PreToolUse` hook 也可以直接拒；
- 拒绝时可以带 `interrupt=True`（`PermissionResultDeny`）——
  不只否掉这一步，还把当前轮打断；
- 客户端主动打断是 `interrupt()`，文档注明 **只在流式模式生效**
  （"Send interrupt signal (only works in streaming mode)"），
  被打断那一轮的 `terminal_reason` 会是 `aborted_streaming` 或
  `aborted_tools`；**interrupt 不清空缓冲，得先把 `receive_response()`
  排空**，否则下一轮会读到上一轮的残留事件。

```mermaid
sequenceDiagram
    participant U as 用户
    participant H as Harness
    participant M as 模型
    M-->>H: content_block_delta 文本 / partial_json
    H-->>U: 自己的事件协议（带序号）
    H->>H: stop_reason=tool_use，查权限闸门
    H-->>U: need_input（要人确认）
    U->>H: 批准 / 拒绝 / 打断
    H->>M: tool_result 或拒绝说明
    M-->>H: 继续输出或 end_turn
```

三个必须自己实现的行为：**`need_input` 要能挂很久**（用户去开会了）、
**批准结论要落事件日志**（重放时不再问第二次）、
**打断要有收尾态**（`aborted_tools` 说明工具跑了一半，状态要标脏）。

## 高频追问速答

- **流式和提示缓存冲突吗？** 不冲突：缓存省的是重复输入 token，
  流式省的是首字节等待，两笔账分开算（Token 成本篇）。
- **心跳要不要自己发？** 要。模型沉默十几秒（长工具、思考块）时，
  前端与中间代理都会怀疑连接死了——发你自己的事件，别发厂商的 ping。
- **断线后重连该拿什么？** 拿**你的事件序号**去订阅日志，
  而不是拿厂商的流——厂商侧没有 resume。

## 小结

- 一次回答是事件流：按 `index` 分槽、delta 类型分支、
  `usage` 当累计值、未知事件要忽略。
- 工具参数是 `partial_json` 碎片，必须 guard 解析；要低延迟上
  `eager_input_streaming` 就得接受残缺 JSON。
- 没有可靠的服务端取消：客户端断流 + Harness 自查标志位才省钱；
  中断后是否计费无官方口径，别写进假设。
- 断流是**语义续写**（半截 tool_use/thinking 不能续），人在环是
  **可久挂的 `need_input`** + 落盘的批准结论。
