# 02 MCP 协议与 Java SDK

> 一句话定位：把「我的系统能提供哪些能力」标准化成一台可被任何 AI 客户端调用的服务；理解 2026-07-28 这一版无状态规范，才能真正读懂现在的 SDK 行为。

![图 3-2 MCP 的三层角色与三种原语](../assets/figures/fig-3-2.webp)

## 为什么需要它

没有 MCP 时，每个 AI 应用想接你的订单系统，都要单独写一套工具适配：Spring AI 一套、LangChain4j 一套、别的语言再一套。N 个应用 × M 个系统，就是 N×M 份适配代码。

MCP（Model Context Protocol）把这件事变成 N+M：你的系统实现一次 MCP 服务端，任何支持 MCP 的客户端（Spring AI、LangChain4j、AgentScope、桌面 AI 工具）都能发现并调用它的工具。它基于 JSON-RPC 2.0，与具体模型、语言无关。2025 年 12 月协议被捐赠给 Linux 基金会下的 Agentic AI Foundation，成为厂商中立的开放标准。

## 协议版本：必须知道的分水岭

MCP 规范目前的最新修订是 **2026-07-28**，它是一次方向性变化——**协议从有状态变成无状态**。如果读旧博客或旧 SDK 文档，会发现很多对不上的地方，下面这张表是最容易踩坑的差异：

| 主题 | 2025-11-25 及更早 | 2026-07-28（当前） |
| --- | --- | --- |
| 初始化握手 | 先 `initialize`，再 `notifications/initialized` | **移除**。每个请求在 `_meta` 里携带协议版本与客户端能力 |
| 会话 | Streamable HTTP 用 `Mcp-Session-Id` | **移除会话头**；跨调用状态由服务端签发显式句柄，作为普通工具参数传递 |
| 能力发现 | 初始化结果里协商 | 新增必须实现的 `server/discover` RPC，返回支持的协议版本、能力与身份 |
| 服务端到客户端通知 | HTTP GET 流 + `resources/subscribe` | `subscriptions/listen`：一条长的 POST 响应流 |
| 采样 / Roots / 日志 | 服务端反向发请求 | **已弃用**；改为多轮往返（MRTR），日志走 stderr 或 OpenTelemetry |
| 中途追问用户 | 服务端发 `elicitation/create` | 服务端返回 `resultType: "input_required"` 的结果，客户端补上 `inputResponses` 重试原请求 |
| 长任务 | 核心协议里的实验性 tasks | 移入官方扩展 `io.modelcontextprotocol/tasks`，用 `tasks/get` 轮询 |
| 传输 | stdio、Streamable HTTP、HTTP+SSE | stdio、Streamable HTTP；**HTTP+SSE 已弃用** |
| 可缓存 | 无统一约定 | 列表与读取结果带 `ttlMs`、`cacheScope`，客户端可按提示缓存 |

> 实际环境里新旧版本的客户端与服务端会并存一段时间。写代码前先确认你用的 MCP Java SDK / Spring AI 实现了哪个修订，以及连接握手时协商到的协议版本；跨版本对接时以 `server/discover` 或错误信息为准，不要拿旧版字段（如 `Mcp-Session-Id`）去要求新服务端。

## 核心概念

| 角色 | 职责 |
| --- | --- |
| Host | 承载模型和会话的应用（你的 Java 服务、IDE 助手等） |
| Client | Host 内的连接器，管理到 Server 的连接与请求 |
| Server | 暴露工具、资源、提示的外部服务（你的订单中心适配器） |

服务端向客户端提供三种核心原语：

| 原语 | 用途 | 例子 |
| --- | --- | --- |
| Tools | 模型可调用的动作，有输入 Schema 与可选输出 Schema | `queryOrder`、`createRefund` |
| Resources | 可读取的只读数据（按 URI） | `order://202612010001` |
| Prompts | 可复用的提示模板 | 工单摘要模板 |

此外还有官方扩展机制：`ClientCapabilities.extensions` / `ServerCapabilities.extensions` 声明双方支持的扩展，目前最常用的是长任务 `io.modelcontextprotocol/tasks`。

理解「原语」的关键是：**工具描述、Schema、返回内容、资源内容，对模型来说都是不可信输入**。服务端返回的文本里如果藏了指令，就是提示注入的入口。

## 一次调用的样子（2026-07-28 修订）

协议已经是无状态的，所以没有「先握手再调用」的固定前奏：

```
客户端 → POST /mcp  tools/list
         Header: MCP-Protocol-Version: 2026-07-28, Mcp-Method: tools/list
         _meta: { protocolVersion, clientCapabilities, clientInfo }

服务端 → 工具列表 + ttlMs/cacheScope

客户端 → POST /mcp  tools/call
         Header: Mcp-Method: tools/call, Mcp-Name: queryOrder
         params: { name: "queryOrder", arguments: { "orderNo": "202612010001" } }

服务端 → { resultType: "complete", content: [...], structuredContent: {...} }
```

要点：

- **每个请求都要带 `MCP-Protocol-Version`**，版本不匹配返回 `UnsupportedProtocolVersion` 错误；Streamable HTTP 还要求 `Mcp-Method`、`Mcp-Name` 等标准请求头。
- 响应是单次 JSON 对象，或针对该请求的 SSE 流（用于进度通知与流式结果）。
- 普通结果 `resultType` 为 `"complete"`。如果服务端中途需要客户端补充信息（例如让用户确认某个参数），会返回 `resultType: "input_required"` 加一组 `inputRequests`，客户端补齐 `inputResponses` 后重发原请求——这就是 MRTR。
- 流断了不自动重放，客户端必须换新的请求 ID 重新发起。

## 三种原语的设计原则

### Tools

- `name` 稳定、唯一、语义明确；`description` 写清「做什么、何时用、参数格式」。
- `inputSchema` 用 JSON Schema 约束参数；复杂结果用 `outputSchema` 声明 `structuredContent` 的结构。
- 工具注解（annotations）标注副作用：`readOnlyHint`、`destructiveHint`、`idempotentHint`、`openWorldHint`。客户端可以据此决定是否并行、是否需要用户确认。
- 列表顺序应保持确定性，便于客户端缓存与模型提示缓存命中。

### Resources

用 URI 标识只读内容，支持 URI 模板（如 `order://{orderNo}`）。适合「让用户或客户端自己选读什么」的场景；模型主动调用的动作仍然用 Tools。

### Prompts

服务端注册的提示模板，客户端可以列出并取用。适合把「团队沉淀的标准提问方式」作为服务的一部分分发。

## 传输方式

| 传输 | 场景 | 备注 |
| --- | --- | --- |
| stdio | 本地进程，客户端拉起服务端 | 新行分隔的 JSON-RPC；**日志只能写 stderr** |
| Streamable HTTP | 远程 HTTP 服务 | 单端点、每个消息一次 POST；当前唯一在用的远程传输 |
| HTTP+SSE | 旧版 | 已弃用（2025-03-26 起被取代），新项目不要选；客户端为兼容老服务端仍可能保留支持 |

Streamable HTTP 的安全要求：服务端校验 `Origin` 防 DNS 重绑定，本地运行时绑定 loopback，所有连接都应鉴权。鉴权基于 OAuth 2.1（MCP 服务端作为资源服务器），企业内部也可用网关统一的令牌方案，细节见 `06-MCP 生产实践` 一篇。

## Java SDK 架构

MCP Java SDK 分三层：

- **Client / Server 层**：`McpClient`、`McpServer`、`McpSession`。
- **Session 层**：请求路由、超时、能力处理。
- **Transport 层**：JSON-RPC 序列化，`Stdio`、`Streamable HTTP` 等实现。

SDK 同时提供同步与异步两套 API（`McpSyncClient` / `McpAsyncClient`），要求 Java 17+（本教程用 JDK 21）。协议修订的演进由 SDK 版本跟进，具体支持到哪一版要看所依赖的 SDK 发布说明。

> Spring AI 2.0 的注意点：SDK 1.0 之后不再内置 Spring 传输实现，`mcp-spring-webmvc`、`mcp-spring-webflux` 的依赖坐标从 `io.modelcontextprotocol.sdk` 改为 `org.springframework.ai`，相关类也从 `io.modelcontextprotocol.*.transport` 迁到 `org.springframework.ai.mcp...`。直接用 starter 的项目不受影响。

## 与工具调用的关系

MCP 的 tool 和 Spring AI 的 `@Tool` 最终是同一套东西：客户端把 MCP 工具转成 `ToolCallback`，交给 `ToolCallingAdvisor` 执行。对模型来说，本地 `@Tool` 和远程 MCP 工具没有区别，可以混在同一个 `.tools(...)` 里。

区别在于**信任边界**：本地工具是你自己的代码，远程 MCP 服务可能是别人维护的，它的工具列表、描述、返回值都可能变。客户端需要能做过滤、超时和审计。

## 什么适合做成 MCP 服务端

- 多个 AI 应用要复用的内部系统能力（订单、库存、工单、CMS）。
- 已经在用别的语言或独立团队维护的服务。
- 需要给第三方或本地桌面工具开放的能力。

不适合的情况：只有这一个应用自己用、且需要强耦合业务上下文的工具——直接写成 `@Tool` 更省事。

## 常见坑点

- **按旧版规范写代码**：初始化握手、会话头、采样、Roots 都已经移除或弃用；升级 SDK 先看协议修订变化。
- **把密钥塞进工具参数**：参数模型能看到也能改。凭据放服务端配置，身份从请求头或会话上下文传。
- **stdio 服务端往 stdout 打日志**：会污染 JSON-RPC 流。日志一律走 stderr 或文件。
- **工具列表每次都全量暴露**：工具多时要做过滤和分组，只暴露当前场景需要的。
- **把 MCP 当成鉴权方案**：MCP 只解决「怎么调」，谁可以调仍要由你的网关和权限系统决定。

## 四种返回形态看一遍

协议读起来抽象，拿 `tools/call` 的四种结果对照最直观：

```jsonc
// ① 正常文本
{"jsonrpc":"2.0","id":3,"result":{"content":[{"type":"text","text":"{\"status\":\"SHIPPED\"}"}]}}

// ② 结构化数据（同时给人类可读文本和机器可读 JSON）
{"jsonrpc":"2.0","id":3,"result":{
  "content":[{"type":"text","text":"订单 202612010001 已发货"}],
  "structuredContent":{"orderNo":"202612010001","status":"SHIPPED"},
  "isError":false}}

// ③ 工具执行失败：仍然是 result，但 isError 为 true
{"jsonrpc":"2.0","id":3,"result":{"content":[{"type":"text","text":"订单不存在"}],"isError":true}}

// ④ 需要调用方补输入（MRTR，input_required）
{"jsonrpc":"2.0","id":3,"result":{"inputRequired":{"prompt":"请提供收货人手机号后四位"},"requestState":"rs_01"}}
```

区别要记清：协议层错误（方法不存在、参数不符合 schema）放 `error`；业务失败放 `result.isError`；需要交互时不要伪造失败，用 `input_required` 带上 `requestState`，调用方补齐后用同一 `requestState` 重试。

## 用 curl 摸清服务端的四个动作

```bash
# 1. 发现能力（2026-07-28 起没有 initialize 握手）
curl -s -X POST http://localhost:8080/mcp \
  -H 'Content-Type: application/json' \
  -H 'MCP-Protocol-Version: 2026-07-28' \
  -d '{"jsonrpc":"2.0","id":1,"method":"server/discover","params":{}}'

# 2. 列出工具与输入 schema
curl -s -X POST http://localhost:8080/mcp \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'

# 3. 调用工具
curl -s -X POST http://localhost:8080/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"queryOrder","arguments":{"orderNo":"202612010001"}}}'
```

调试新服务端时就用这三条命令：看 `tools/list` 的 description 是否完整、看不可能输入返回的是 `isError` 还是 500、确认响应里不再出现 `Mcp-Session-Id` 头。

## 请求头、_meta 与分页：读源码时最常遇到的四个细节

### 1. Streamable HTTP 的标准请求头

| 请求头 | 作用 | 缺失 / 错误的后果 |
| --- | --- | --- |
| `MCP-Protocol-Version` | 声明本次请求使用的协议修订（如 `2026-07-28`） | 返回 `UnsupportedProtocolVersion`；服务端拒绝猜测版本 |
| `Mcp-Method` | 标注 JSON-RPC 方法名 | 中间网关可据此做细粒度限流与审计；严格实现可能直接拒绝 |
| `Mcp-Name` | 当方法涉及具体工具 / 资源名时标注名字 | 同方法不同工具可以配置不同权限与配额 |
| `Accept` | 必须同时接受 `application/json` 与 `text/event-stream` | 服务端返回 SSE 时客户端解析失败 |
| `Origin` | 浏览器场景下服务端用于防 DNS 重绑定 | 未校验 Origin 的本地服务端可能被网页利用 |
| `Authorization` | 访问令牌（OAuth 2.1 或企业内部令牌） | 401 / 403，见 06 篇 |

注意 `MCP-Protocol-Version` 是**每个请求都要带**的，不是只在第一个请求带。无状态设计的直接后果：任何一台副本、任何一个请求都必须能独立判断「这个客户端说的是哪一版协议」。

### 2. `_meta` 里的协议版本与能力

无状态之后，过去放在 `initialize` 里的信息被放进了每个请求的 `params._meta`：

```jsonc
{
  "jsonrpc": "2.0", "id": 7, "method": "tools/call",
  "params": {
    "name": "queryOrder",
    "arguments": { "orderNo": "202612010001" },
    "_meta": {
      "protocolVersion": "2026-07-28",
      "clientInfo": { "name": "support-agent", "version": "1.4.0" },
      "clientCapabilities": { "roots": {}, "sampling": {}, "experimental": {} }
    }
  }
}
```

服务端据此判断：客户端是否支持进度通知、是否声明了某种扩展、调用的协议版本是否在支持列表里。**不要把能力协商结果缓存在服务端内存里**——下一个请求可能落到另一台副本上。

### 3. 列表分页用 cursor

`tools/list`、`resources/list`、`prompts/list` 都可能分页：

```jsonc
// 请求
{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{"cursor":"eyJvZmZzZXQiOjUwfQ=="}}
// 响应
{"jsonrpc":"2.0","id":2,"result":{"tools":[...],"nextCursor":"eyJvZmZzZXQiOjEwMH0=","ttlMs":300000,"cacheScope":"private"}}
```

客户端要循环取完所有页再合并；`nextCursor` 为空表示结束。`ttlMs` 是服务端给客户端缓存建议的存活时间，`cacheScope` 说明缓存能否跨用户共享（`private` 不可共享）。缓存能显著减少工具列表请求，但缓存键必须包含身份与协议版本。

### 4. 错误分三层，不要混用

| 层次 | 位置 | 例子 | 谁负责 |
| --- | --- | --- | --- |
| JSON-RPC 协议错误 | 顶层 `error` 字段 | 请求 JSON 无法解析、方法不存在、参数不符合 Schema | 客户端修请求或提示 SDK 版本不匹配 |
| 工具业务错误 | `result.isError: true` | 订单不存在、无权限查看、库存不足 | 模型看到错误文本，可追问或修正 |
| 传输 / HTTP 错误 | HTTP 状态码 | 401 未鉴权、429 限流、503 服务不可用 | 客户端重试、刷新令牌或降级 |

常见的 JSON-RPC 错误码：`-32700` 解析错误、`-32600` 非法请求、`-32601` 方法不存在、`-32602` 参数非法、`-32603` 内部错误；`-32000` 到 `-32099` 预留给服务端自定义错误（SDK 常量表里有具体定义，例如资源不存在）。**服务端不要把所有失败都塞进 `result.isError`**：参数不符合 Schema 属于协议错误，让客户端知道请求本身有问题；业务失败才是 `isError`。

## 一次带进度与取消的工具调用

长耗时工具（例如导出报表）要让客户端看到进度，又能在用户关闭页面时被取消。2026-07-28 下的流程大致是：

```jsonc
// 1. 客户端在请求里带一个进度令牌
{"jsonrpc":"2.0","id":9,"method":"tools/call",
 "params":{"name":"exportReport","arguments":{"month":"2026-11"},
           "_meta":{"progressToken":"p-77"}}}

// 2. 服务端在同一条 SSE 响应流里先推送进度通知（没有 id，是 notification）
{"jsonrpc":"2.0","method":"notifications/progress",
 "params":{"progressToken":"p-77","progress":3,"total":10,"message":"已导出第 3 页"}}
// ... progress 4/10 ... 5/10 ...

// 3. 若用户取消，客户端发通知
{"jsonrpc":"2.0","method":"notifications/cancelled",
 "params":{"requestId":9,"reason":"user closed the page"}}

// 4. 最终结果（或取消导致的错误）
{"jsonrpc":"2.0","id":9,"result":{"resultType":"complete","content":[{"type":"text","text":"已生成：/exports/2026-11.xlsx"}]}}
```

要点：

- `progressToken` 由客户端生成，服务端只回显，不解析。
- 取消是**通知（notification）**，没有响应；服务端收到后应尽快停止工作并清理资源，但连接已断时也不能假设取消一定送达——长任务要有超时与幂等。
- 单条响应流只属于这一个请求。流断了不会自动重放，客户端换新的请求 id 重新发起，业务幂等由工具自己保证。

## 多轮往返 MRTR：把「追问用户」做成一次普通请求

旧协议里服务端通过 `elicitation/create` 反向请求客户端，需要维护会话与反向通道。新修订改为「服务端返回一个 `input_required` 结果，客户端补齐后重发原请求」：

```jsonc
// 第一次：服务端需要收货人手机号后四位才能继续
{"jsonrpc":"2.0","id":11,"result":{
  "resultType":"input_required",
  "inputRequests":[{"name":"phoneSuffix","prompt":"请提供收货人手机号后四位","type":"string"}],
  "requestState":"rs_01"}}

// 第二次：客户端带上用户的回答与上一次的 requestState
{"jsonrpc":"2.0","id":12,"method":"tools/call","params":{
  "name":"verifyDelivery","arguments":{},
  "inputResponses":{"phoneSuffix":"1234"},
  "requestState":"rs_01"}}

// 服务端返回最终结果
{"jsonrpc":"2.0","id":12,"result":{"resultType":"complete","content":[{"type":"text","text":"验证通过"}]}}
```

这带来一个重要的工程约束：**`requestState` 是无状态的服务端签发的（通常是不透明加密串或带签名的 token），不能依赖内存里的会话**。如果第二个请求落到另一台副本，服务端要能凭 `requestState` 还原上下文；它应该有有效期，并在验证失败时返回可读错误，而不是 500。

## 无状态对部署和代码的具体影响

| 旧有状态思维 | 无状态后的做法 |
| --- | --- |
| 登录 / 初始化后服务端记住客户端能力 | 每个请求解析 `_meta`，不缓存「这个连接的能力」 |
| 负载均衡需要粘性会话（sticky session） | 任意副本都能处理任意请求，普通轮询即可 |
| 对话 / 购物车状态放在服务端 Session | 服务端签发显式句柄（handle），作为普通参数在后续调用传回 |
| 用 HTTP GET 长连接接收通知 | 订阅用 `subscriptions/listen` 的长 POST 响应流，断了自己重建 |
| 长任务靠协议内 tasks | 用官方 `io.modelcontextprotocol/tasks` 扩展，客户端轮询 `tasks/get` |

这也解释了为什么新规范更适合 Java 服务的常规部署方式：K8s 多副本、滚动发布、无状态扩缩容，都不需要额外的会话同步。

## 一个最小客户端如何判断服务端能力

在写业务代码前，先做一次能力探测并打印出来，后面排障时非常有用：

```java
// 伪代码：SDK 的方法名以你所用的 1.0.x 版本为准
var serverInfo = client.serverInfo();              // 协议版本、名称、版本
var caps = client.getServerCapabilities();         // tools/resources/prompts/extensions
log.info("server={} protocol={} caps={}", serverInfo, protocolVersion, caps);
if (caps.tools() != null) {
    var page = client.listTools();
    log.info("tools count={} nextCursor={}", page.tools().size(), page.nextCursor());
}
```

在生产里，把这段探测做成启动时的健康检查：连不上就 fail fast；工具数为 0 要告警（多半是服务端配置错了）；`ttlMs` 过期前重新拉取列表，避免缓存过旧。

## 练习

1. 用 `curl` 对着一台本地 MCP 服务端依次发 `server/discover`、`tools/list`、`tools/call`，把三次响应里的 `resultType`、`isError`、HTTP 状态码分别记录下来。
2. 让同一请求的 `MCP-Protocol-Version` 传一个不存在的版本，观察服务端返回的错误结构。
3. 给一个工具加上 `progressToken` 进度推送与取消处理，验证客户端断开后服务端日志里出现取消或清理记录。
4. 设计一个 `requestState` 的编码方式（例如带 HMAC 的 Base64 JSON），并写测试验证篡改后的 `requestState` 会被拒绝。

## 小结

MCP = JSON-RPC + 三种原语 + 两种在用传输；当前规范 2026-07-28 是无状态的，请求自带版本与能力，跨调用状态用显式句柄。写业务时记住两个视角：作为**服务端**要暴露稳定、描述清晰、最小权限的工具；作为**客户端**要过滤、隔离并审计外部工具。下一篇先看怎么用 Spring AI 的注解把两边写出来，再往下的进阶篇看原生 SDK、鉴权与治理。