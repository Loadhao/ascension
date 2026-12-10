---
title: 委托身份与授权
description: Agent 替谁调第三方——令牌不透传、受众要绑定、范围逐步收、事后能分清人和机器
level: advanced
core: false
---

## 核心一句话

> The MCP server **MUST NOT** pass through the token it received from the MCP
> client.
> （MCP server 不许把它从 MCP client 那里收到的令牌直接透传出去。）
> —— MCP 规范 `Access Token Privilege Restriction` 一节，2025-06-18 与
> 2025-11-25 两版逐字相同

Agent 一旦要调外部系统，"是谁在调用"就变成一个必须回答的工程问题。[权限
闸门](/ai/basic/agent/03-permission/) 管的是**本机工具要不要放行**；本篇管的是
**出了本机之后，请求身上带着谁的身份、这份身份能被收窄到哪一步、事后能不能
查回是谁干的**。这三问没有一条是靠"提示词里写清楚"解决的，全在协议字段和
策略条件里。

## 一、先分清三种「替谁调用」

Anthropic 对自家三类凭据的定义是站内最干净的一组口径（原文逐字）：

| 凭据 | 官方原话 | 它实际替谁 |
|---|---|---|
| Personal key | "It acts as you, with your roles." | 你本人，权限=你的角色 |
| Service account key | "It acts as a service account." | 一个有名字、无人的身份 |
| Workspace key（legacy） | "It acts as no one." | 谁也不替 |

第三行是关键：一个不与身份绑定的 key，出了事**没有任何主体可归因**。同页还
给了运维口径——"If a shared or unattended workload has to use a key, give it
a service account key"，因为个人 key "stops working when you leave the
organization"：无人值守的活儿挂在个人身份上，人一走就断。

RFC 9700（OAuth 2.0 安全 BCP）给"把调用方身份和资源属主身份搞混"这件事一个
正式名字——**Client Impersonating Resource Owner**（§4.15）。它的原话恰好说明
为什么这不只是理论问题：

> If both options are possible, a resource server may mistake a client's
> identity for the identity of a resource owner.
> （若两种取令牌方式都可能，资源服务器会把客户端身份误当成资源属主身份。）

**Agent 同时是这两种**：它自己是一个 client（有 client_id），又经常握着某个
user 的授权。所以判一个 Agent 部署是否安全，第一个可查的证据不是"它有没有
权限"，而是**下游能不能把它当成一个独立主体读出来**。

## 二、硬规矩：代理自己再换一个令牌，别把用户给的令牌交出去

[工具供应链信任](/ai/advanced/agent/14-tool-supply-chain/) 在审核清单里已经点过
"Token Passthrough 被写明 explicitly forbidden"，那一层讲的是**要不要信这个
server**；本篇往下走一步，讲**这条禁令在报文、策略和日志里长什么样**。

MCP 规范把"多层代理"的授权面写成了一组 MUST，逐条对应到实现：

```mermaid
flowchart LR
    U[用户<br/>浏览器里同意一次] --> C[MCP 客户端<br/>Agent 宿主进程]
    C -->|令牌 A，受众是这个 MCP server| S[MCP server<br/>OAuth 资源服务器]
    S -->|令牌 B，上游另发一张| A[上游 API<br/>另一个授权服务器]
    S -.->|401 无效或过期| C
    S -.->|403 范围不足| C
```

规范的 `Token Handling` 一节三句连在一起读：

- "MCP clients **MUST NOT** send tokens to the MCP server other than ones
  issued by the MCP server's authorization server."
- "Authorization servers **MUST** only accept tokens that are valid for use
  with their own resources."
- "MCP servers **MUST NOT** accept or transit any other tokens."

也就是说：中间那层 MCP server 如果还要调上游 API，它拿到的是**另一张由上游
授权服务器签发的令牌**（"The access token used at the upstream API is a
separate token, issued by the upstream authorization server."）。把用户给它的
令牌直接塞进上游请求，等于让上游接受一张不是签给它的凭据——**权限会顺着调用
链往上叠**，这正是规范禁止的透传。

## 三、受众绑定：光有「一张令牌」不够，要绑到给谁用

绑定靠两个动作，都是规范明文：

1. **签发时就写清受众**：`MCP clients **MUST** implement Resource Indicators
   for OAuth 2.0 as defined in [RFC 8707]`，且 `resource` 参数"MUST be
   included in both authorization requests and token requests"、"MUST use the
   canonical URI of the MCP server"。规范还补了一句不给余地的话：客户端
   "MUST send this parameter regardless of whether authorization servers
   support it."
2. **每请求都校验**："MCP servers **MUST** validate that access tokens were
   issued specifically for them as the intended audience"，无效或过期就是
   401。另外 "authorization **MUST** be included in every HTTP request from
   client to server, even if they are part of the same logical session"，且
   "Access tokens **MUST NOT** be included in the URI query string"。

请求形状大致长这样（字段取自规范，值是示意）：

```
POST /token HTTP/1.1
Host: auth.mcp-server.example
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=SplxlOB2sH7&client_id=8912ad1c
&resource=https%3A%2F%2Fmcp.example.com
```

:::note[为什么 audience 是 Agent 场景的第一道闸]
RFC 9700 §2.3 给的理由是可执行的：令牌应当"audience-restricted to a specific
resource server"，并且"every resource server is obliged to verify, for every
request, whether the access token sent with that request was meant to be used
for that particular resource server"——否则一张令牌在链上任何一环都能被拿去
当万能钥匙。Microsoft Entra 的 on-behalf-of 文档把同一条写成具体报错语义：
"Applications can't redeem a token for a different app"，给的例子是客户端把
一张 meant for Microsoft Graph 的令牌递给中间层，中间层必须拒绝而不是替它换。
:::

## 四、权限怎么收：起手要最小集，缺了再 step-up

2025-11-25 版规范新增了两节，正好是"Agent 权限收窄"的可执行版本：

- **Scope Selection Strategy**：初始握手时按优先级取 scope——先看 401 响应里
  `WWW-Authenticate` 头带的 `scope`，没有才退到 `scopes_supported`；而且规范
  明说 `scopes_supported` 代表的是"the minimal set of scopes necessary for
  basic functionality"，其余范围"requested incrementally through the step-up
  authorization flow steps"。
- **Runtime Insufficient Scope Errors**：运行时真缺范围时，服务端 **SHOULD**
  回 `HTTP 403 Forbidden` + `WWW-Authenticate` 里的 `error="insufficient_scope"`
  和 `scope="required_scope1 required_scope2"`。
- **Step-Up Authorization Flow** 罕见地把"替谁"写进了档位差别，是这一篇最该
  记住的一句：

> Clients acting on behalf of a user **SHOULD** attempt the step-up
> authorization flow. Clients acting on their own behalf (`client_credentials`
> clients) **MAY** attempt the step-up authorization flow or abort the request
> immediately.

替用户时可以回头要同意；机器自己跑的活儿没人可问，只能放弃。按这个形状写
处理分支（示意代码，不是任何厂商的实现）：

```python
def on_error(resp, kind):                 # kind: "user" | "machine"
    if resp.status == 401:
        return refresh_or_reauth()        # 令牌无效/过期：重取
    if resp.status == 403 and "insufficient_scope" in resp.www_auth:
        need = parse_scope(resp.www_auth)
        if kind == "user":
            return step_up_consent(need)  # SHOULD：回去要一次同意
        return abort("没有可同意的人")  # MAY：直接放弃
    return handle_other(resp)
```

:::caution[起手就要全量 scope 的代价不在权限上，在同意率上]
一次性要 12 个 scope 的授权页，用户拒的概率远高于先要 1 个读、用时再补 1 个
写。规范把"最小集 + 增量 step-up"写成 SHOULD 而不是 MAY，正是因为增量路径
在协议层是支持的——把它省掉是产品偷懒，不是技术限制。
:::

## 五、跨厂商对照：三家在不同层做同一件事

| 机制 | 官方明文要点 | 收窄发生在哪一层 |
|---|---|---|
| Entra OBO | "It only uses delegated *scopes* and not application *roles*."；"the OBO flow only works for user principals"，应用自取须走 client credentials | 委托链**只一跳**，中间层不能再 OBO |
| AWS STS | session policy 与角色策略取交集："You cannot use session policies to grant more permissions than those allowed by the identity-based policy" | 策略求交集 + 时长封顶 |
| Anthropic WIF | SDK 用 RFC 7523 `jwt-bearer` 换 `sk-ant-oat01-...` 短时令牌，"acts on behalf of the rule's target service account" | 令牌自然到期 |

三条各自还有一个容易忽略的细节，价值都很高：

- **Entra 把"角色不下发"写成了原因**：""Roles" remain attached to the
  principal (the user) and never to the application operating on the user's
  behalf. This occurs to prevent the user gaining permission to resources they
  shouldn't have access to."——委托只带用户同意过的 scope，不带应用在目录里的
  角色。顺带一条实操坑：`offline_access` 可与 `.default` 同用来拿到刷新令牌，
  但"should not be combined with any additional delegated scopes"（混用报
  `AADSTS70011`）。
- **AWS 用时长封顶代替权限裁剪**：角色链（用已持有的角色再去假设下一个）把
  会话压到"maximum of one hour"，即使 `DurationSeconds` 给到 43200 秒（12
  小时）也"the operation fails"。多层代理的暴露窗口是被协议砍掉的，不是靠
  配置自觉。同一套 STS 还提供了归因字段：`RoleSessionName` 可以
  "view this field in AWS CloudTrail logs to help identify who performed an
  action"。
- **Anthropic 把令牌寿命绑回上游身份**：minted token 的寿命取
  min(规则的 `token_lifetime_seconds`，默认 3,600 秒，2 × IdP JWT 的剩余寿命)，
  且"never less than 60 seconds"，理由写得很直白——"prevents an Anthropic
  token from outliving the upstream identity it was derived from by more than
  a small margin"。默认 `jti` 单次使用："Each exchange must present a JWT that
  has not been exchanged before."

:::danger[环境变量的静默覆盖]
Anthropic 的联合身份文档有一条 Warning，是这类"配置叠层"最常见的失效形状：
"`ANTHROPIC_API_KEY` sits above the federation tiers, so a leftover key in the
environment silently overrides federation." 你以为走的是"每个工作负载一个有名
身份"，实际全机共用一把静态 key——归因面直接归零。上线这类配置时，验收项应该
包含**把环境变量清空后跑一次**，而不是只看配置页填没填。
:::

## 六、事后归因：字段清单和它的能力边界

能落到策略与日志里的键（都取自官方文档，逐字核对）：

| 键 / 字段 | 出处 | 能回答什么 |
|---|---|---|
| `aud` | RFC 9068 的 JWT access token profile | 这张令牌本来是给谁的 |
| `aws:SourceIdentity` | AWS IAM | 是谁发起了这个角色会话，可用条件键约束后续访问 |
| `aws:CalledVia` | AWS IAM | "an ordered list of each service in the chain" —— 经过了哪几跳 |
| `aws:ViaAWSMCPService` | AWS IAM（**Preview**） | 这次请求是不是由 AWS MCP 服务代发的 |
| `aws:OriginIdentity/Subject` + `/Issuer` + `/SubjectType` | AWS IAM（**Preview**） | 起始调用链的身份标识与它是 `workload` 还是 `user` |
| `safety_identifier` | OpenAI Responses API | 终端用户级归因（≤128 字符，官方"recommend hashing their username or email address"） |
| `api_key.type` = `user` / `service_account` | OpenAI Audit Logs | 动手的是人还是机器 |

AWS 给 MCP 场景配了一对专门的键，且官方示例就是一段 deny 策略的骨架（动作与
键名逐字取自文档）：

```json
{
  "Effect": "Deny",
  "Action": ["s3:DeleteBucket", "dynamodb:DeleteTable"],
  "Resource": "*",
  "Condition": { "Bool": { "aws:ViaAWSMCPService": "true" } }
}
```

含义很实用：**允许 Agent 读，禁止经 MCP 服务路径做破坏性写**。同页还有一条更
早的机制可以叠用——`aws:OriginIdentity/Subject` 要"Always use it together with
`aws:OriginIdentity/Issuer`"，并且只有当"the role session carries an agent or
workload identity or a propagated user identity"时才会出现在请求上下文里。这两个
键官方都标着 "Preview release ... subject to change"，**不能当生产可用写进
方案**，但方向明确：把"Agent 代人"做成一等条件键正在标准化。

归因证据链最强的一份是 Anthropic 的 Compliance Activity Feed：
"Activities are queryable within 1 minute of occurring"、"retained for 6
years"、"Recording begins when the Compliance API is first enabled ... Earlier
activity is not backfilled." actor 是 8 类的判别联合（`user_actor` /
`api_actor` / `admin_api_key_actor` / `unauthenticated_user_actor` /
`anthropic_actor` / `system_actor` / `scim_directory_sync_actor` 等），各自带
`email_address`、`api_key_id`、`ip_address`、`user_agent` 一类字段。

但同一页给出了这一层的能力边界，值得原样抄进设计文档：

> A `user_actor` activity does not always mean the user took the action.
> Processes that Anthropic runs on a user's behalf can appear as `user_actor`
> for that user rather than as `system_actor`.

**归因粒度不等于行为主体**。审计日志能告诉你"以谁的名义"，不能告诉你"是不是
他干的"——这正是把 Agent 做成有名工作负载（service account / workload
identity）而不是借用个人凭据的理由。

归因这层与**可观测性**那层不是一回事，别互相顶替：span 上的
`gen_ai.agent.name`、`gen_ai.conversation.id` 是给聚合与告警看的，允许抽样、
允许脱敏、允许丢（见 [Agent 可观测性](/ai/intermediate/agent/14-agent-observability/)）；
身份归因要的是全量、按序、不可改写的那份账。落到执行侧就是
[可恢复执行](/ai/advanced/agent/23-durable-execution/)的事件流——谁在什么时候
换了令牌、这次运行是以哪个主体推进的，得能从磁盘上重放出来。还有一处必须分开
记：**等人批准的那段时间里主体可能已经换过一轮**，所以批准记录要绑到具体的
run 与 scope，而不是绑到"当时那个会话"（见
[人在环路审批流](/ai/advanced/agent/24-human-in-the-loop/)）。

## 七、客户端侧：令牌存在哪、撤销为什么不算撤完

以 Claude Code 为例（官方原文三条）：

- 存储位置："The client secret is stored securely in your system keychain
  (macOS) or a credentials file, not in your config"；
- 刷新分支：有刷新令牌时"it refreshes the token, reconnects, and retries the
  request once"；没有时"it connects once without the token"，服务端应答则工具
  照用、被拒的那个令牌会被删掉；
- **删除不等于撤销**："Claude Code doesn't revoke the tokens at the
  authorization server that issued them. To revoke the tokens where the
  authorization server supports revocation, run `claude mcp logout <name>` in
  your shell before `claude mcp remove <name>`."

这三条连起来是一个普遍规律：**本机删配置只是让"我"不再用它，令牌在签发方那边
还活着**。同一类不对称也出现在 Anthropic 的登出入口上——把成员登出会终止登录
会话并撤销"the OAuth tokens issued to them for this organization"，但"Signing
out does not end API keys"，且"A token can take up to an hour to stop
working"。做离职/失陷处置手册时，这两句决定了要不要单独走一遍 key 归档。

## 八、一个版本坑：DCR 已经从 SHOULD 降到 MAY

同一个问题（"客户端事先不知道有哪些 server 和授权服务器"）在两版 MCP 规范里
答案不同，是"引用必须带版本号"的最好例子：

| 条款 | 2025-06-18 | 2025-11-25 |
|---|---|---|
| 动态客户端注册 RFC 7591 | **SHOULD** support | **MAY** support，且明写 "included for backwards compatibility" |
| 无预建关系时的首选路径 | DCR | Client ID Metadata Documents（用 HTTPS URL 当 client id，指向一份 JSON 元数据） |
| PKCE | 必须实现；若发现端点无 `code_challenge_methods_supported`，客户端 **MUST** refuse to proceed | 同 |

规范原话解释了为什么需要它："This addresses the common MCP scenario where
servers and clients have no pre-existing relationship."

## 九、设计清单：四个问题按顺序答

| # | 问题 | 不合格的回答 | 合格的样子 |
|---|---|---|---|
| 1 | 这次调用替谁？ | "用我们的服务账号" 但代码里塞了个人 token | 有名字的工作负载身份，或明确带用户授权的委托 |
| 2 | 令牌的受众是谁？ | 一把 key 通吃上下游 | 请求带 `resource`，下游校验 `aud`，代理另换一张 |
| 3 | 权限在哪一层收窄？ | 起手申请全部 scope | 最小集 + 403 `insufficient_scope` 触发 step-up |
| 4 | 事后能不能分开人和机器？ | 日志里只有"我们系统的调用" | `RoleSessionName` / `safety_identifier` / actor 类型可查 |

第 4 条最容易被砍掉，因为它的收益要等到出事故才看得见。

## 高频追问速答

- **Agent 能不能直接用用户的 access token 去调上游？** 不能，至少 MCP 规范
  明文禁止透传；代理要拿自己的凭据去上游授权服务器另换一张，且这张的受众是
  上游。
- **委托能不能链式传递多跳？** Entra 的 OBO 明说只对 user principal 生效且
  中间层无交互同意，配合"Applications can't redeem a token for a different
  app"，实践中就是**一跳**；AWS 用角色链 1 小时封顶表达同一个保守取向。
- **short-lived token 算不算安全控制？** 它是**兜底**而不是替代——RFC 9700
  对发送方约束（sender-constraining，mTLS / DPoP）用的是 SHOULD，对公共客户端
  的刷新令牌旋转用的是 MUST："Refresh tokens for public clients **MUST** be
  sender-constrained or use refresh token rotation"。
- **这套和工具供应链是什么关系？** 供应链问的是"这个第三方工具能不能信"，本
  篇问的是"信它的时候给了它哪张牌"。装了 server 又给它透传高权限令牌，等于
  把信任问题降级成凭据泄漏问题。

## 小结

- 三种身份必须分开：**替人**（delegated scope）、**替工作负载**（有名无人
  的身份）、**谁也不替**（legacy workspace key，"acts as no one"）。
- 两条 MUST 撑起边界：**不透传令牌**、**每请求校验受众**；`resource` 参数与
  `aud` 声明就是这两条在报文里的形状。
- 权限靠"最小集 + step-up"收，时长靠"到期 + 角色链封顶"收；RFC 9700 给"客
  户端冒充资源属主"命了名，说明这是标准在防的事。
- 归因字段能回答"以谁的名义"，答不了"是不是他干的"——所以 Agent 要有自己的
  身份，而不是借人的身份。

## 本篇不写的东西（取证登记）

:::note[核不实就不进正文]
以下六项经 2026-12-10 定向核查未能取得可逐字引用的官方原文，正文一律不写，
留此免得下轮重复取证：① RFC 8693 token exchange 里 `act` 声明与
`subject_token`/`actor_token` 的逐字定义（未取得原文，故本篇只用各家实际落地
的字段名）；② Google Workspace 的域级域宽授权（DWD）与 service account 的
`subject` 参数——本机对 `developers.google.com`、`cloud.google.com` 三条取文
通道全部失败，一个字未采信；③ OpenAI 关于"Agent 替用户携带身份调第三方"的
规范性条款——在 Responses API、RBAC、safety best practices 三处检索过
`on behalf of`、`delegation`、`impersonation`、`scoped token`，只找到归因用的
`safety_identifier` 与已标 Deprecated 的 `user` 字段，**不得外推成"OpenAI 支持
委托身份"**；④ MCP 的 security best practices 细则页（rug pull、token
passthrough 的展开讨论）本机不可达，本篇只引授权规范自身的 MUST NOT；⑤ 任何
厂商针对"Agent 会话"给出的推荐令牌 TTL——最接近的两个数分别是 AWS 角色链的 1
小时与 Anthropic 联合令牌的默认 3,600 秒，都不是"Agent 会话应该多久"；⑥
`aws:OriginIdentity/*` 与 `aws:ViaAWSMCPService` 的 GA 时间表（官方只标
Preview）。
:::

## 延伸阅读

- [MCP Authorization · 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization)（Token Handling / Resource Parameter / Step-Up 三节是骨架）
- [OAuth 2.0 Security Best Current Practice（RFC 9700）](https://www.rfc-editor.org/rfc/rfc9700.html)（§2.3 audience restriction、§4.15 Client Impersonating Resource Owner）
- [Microsoft Entra：On-behalf-of flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-on-behalf-of-flow)
- [AWS STS：AssumeRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_request.html#api_assumerole) 与 [Confused deputy](https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html)
- [Anthropic：Workload Identity Federation](https://platform.claude.com/docs/en/manage-claude/workload-identity-federation.md) / [API keys](https://platform.claude.com/docs/en/manage-claude/api-keys.md) / [Compliance Activity Feed](https://platform.claude.com/docs/en/manage-claude/compliance-activity-feed.md)
