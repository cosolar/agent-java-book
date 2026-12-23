# 05 MCP 深入：原生 Java SDK 与协议细节

> 一句话定位：注解和启动器解决 80% 的场景，剩下 20%——动态工具、精细错误、资源与提示模板、进度通知、非 Spring 环境——要直接对着 MCP Java SDK 写。

![图 3-5 原生 SDK 要理解的三张卡片](../assets/figures/fig-3-5.webp)

## 为什么需要它

用 Spring AI 的 `@McpTool` 写服务端、`spring-ai-starter-mcp-client` 写客户端很省事，但会遇到几类绕不开的情况：

- 工具列表来自数据库或插件配置，**运行时动态变化**，没法写成固定方法；
- 需要对每个工具声明 `readOnlyHint` / `destructiveHint` 等注解，让客户端知道能不能并行、要不要确认；
- 要暴露 Resources（按 URI 读取的文档）和 Prompts（提示模板），注解方式覆盖不全；
- 工具执行时要主动推送进度、处理取消、返回结构化输出；
- 服务端是纯 Java 进程（stdio 子进程、非 Spring 框架），只想依赖 SDK。

这些都需要理解 SDK 的原始对象模型。

## 依赖

```xml
<dependency>
  <groupId>io.modelcontextprotocol.sdk</groupId>
  <artifactId>mcp</artifactId>
  <version>1.0.x</version> <!-- 以实际发布版本为准 -->
</dependency>
```

或者用 Spring AI 的 BOM 管理版本，但只用 SDK 本身的类（不引入 Spring 启动器）。传输实现如果涉及 Spring WebMVC/WebFlux，从 Spring AI 2.0 起这些类已迁到 `org.springframework.ai.mcp.server.webmvc.transport` 等包，需要引 `org.springframework.ai:mcp-spring-webmvc` / `mcp-spring-webflux`。

> 下面的代码按 SDK 1.x 的 builder 风格给出结构示意；具体类名、构造参数在不同小版本间有调整，动手前以你所用版本的 javadoc 为准。

## 服务端：不用注解的写法

### 1. 选传输

```java
// 远程服务：Spring WebMVC 的 Streamable HTTP 传输提供者
// 具体构造参数（端点路径、对象映射器等）随版本略有差异
McpTransportProvider transportProvider = ...; // 如 WebMvcStreamableServerTransportProvider

// 本地子进程：stdio
McpTransportProvider stdio = new StdioServerTransportProvider(new ObjectMapper());
```

stdio 的关键约束再强调一次：**stdout 只能输出 JSON-RPC 消息**。日志写 stderr，`System.out.println` 一律禁止。

### 2. 定义工具、资源、提示

```java
// 工具：名称 + 描述 + JSON Schema + 注解
McpSchema.Tool queryOrder = McpSchema.Tool.builder()
    .name("queryOrder")
    .description("按订单号查询订单状态与金额")
    .inputSchema("""
        {"type":"object","properties":{"orderNo":{"type":"string","description":"12 位订单号"}},
         "required":["orderNo"]}
        """)
    .outputSchema("""
        {"type":"object","properties":{"status":{"type":"string"},"amount":{"type":"number"}}}
        """)
    .annotations(new McpSchema.ToolAnnotations(
        /* title */ "查询订单", /* readOnlyHint */ true, /* destructiveHint */ false,
        /* idempotentHint */ true, /* openWorldHint */ false))
    .build();

// 工具的处理函数：入参是客户端请求，返回结果或错误
McpServerFeatures.SyncToolSpecification queryOrderSpec =
    new McpServerFeatures.SyncToolSpecification(queryOrder, (exchange, request) -> {
        String orderNo = (String) request.arguments().get("orderNo");
        try {
            OrderBrief brief = orderService.findBrief(orderNo);
            // 文本内容给模型看，structuredContent 给程序用
            return new McpSchema.CallToolResult(
                List.of(new McpSchema.TextContent(brief.toText())),
                false,                       // isError
                brief.toMap(),               // structuredContent
                null, null);
        } catch (OrderNotFound e) {
            return new McpSchema.CallToolResult(
                List.of(new McpSchema.TextContent("订单不存在或参数 orderNo 格式不正确")),
                true, null, null, null);     // isError = true
        }
    });
```

工具注解四个 hint 的含义：

| Hint | 含义 | 客户端可以怎么用 |
| --- | --- | --- |
| `readOnlyHint` | 不修改任何状态 | 允许并行、可跳过人工确认 |
| `destructiveHint` | 可能不可逆地修改数据 | 必须人工确认或直接禁止 |
| `idempotentHint` | 重复调用效果相同 | 超时后可安全重试 |
| `openWorldHint` | 与外部系统交互（如访问互联网） | 限制出站、审计 |

**给写工具标保守值**：不确定是否幂等就标 `false`，别为了并行把写操作标成只读。

### 3. 暴露资源与提示模板

```java
// 资源：URI 模板 + 读取处理器
McpServerFeatures.SyncResourceSpecification orderResource =
    new McpServerFeatures.SyncResourceSpecification(
        new McpSchema.ResourceTemplate(
            "order://{orderNo}", "order", "订单详情快照", "application/json", null),
        (exchange, request) -> new McpSchema.ReadResourceResult(
            List.of(new McpSchema.TextResourceContents(
                request.uri(), "application/json", orderService.detailJson(orderNoOf(request.uri()))))));

// 提示模板：名称 + 参数 + 生成函数
McpServerFeatures.SyncPromptSpecification summaryPrompt =
    new McpServerFeatures.SyncPromptSpecification(
        new McpSchema.Prompt("ticket_summary", "工单摘要模板",
            List.of(new McpSchema.PromptArgument("ticketId", "工单号", true))),
        (exchange, request) -> new McpSchema.GetPromptResult(
            "工单摘要", List.of(new McpSchema.PromptMessage(
                McpSchema.Role.USER, new McpSchema.TextContent("请总结工单 " + ticketId + " 的进展与风险")))));
```

### 4. 组装与启动

```java
McpSyncServer server = McpServer.sync(transportProvider)
    .serverInfo("order-mcp-server", "1.0.0")
    .capabilities(McpServerCapabilities.builder()
        .tools(true)          // 支持 tools/list
        .resources(true, false) // 支持 resources/list，不支持订阅变化
        .prompts(true)
        .build())
    .tools(queryOrderSpec, checkRefundSpec)
    .resources(orderResource)
    .prompts(summaryPrompt)
    .build();

// 关闭时释放资源
server.closeGracefully();
```

要支持「工具列表变化时通知客户端」，在能力里声明 `listChanged`，改完工具后调用服务端的通知方法；在 2026-07-28 修订中客户端通过 `subscriptions/listen` 订阅这类变化。

## 动态工具与按租户裁剪

工具来自配置时，不要每次 `tools(...)` 重新建服务端，而是在注册时根据身份过滤。如果是按请求鉴权的远程服务，做法是：

- 工具**列表**保持全局一致（列表不随连接变化，这也是新规范的设计）；
- 工具**执行**时从请求上下文取调用者身份，校验是否有权执行该工具；
- 无权限时返回 `isError = true` 和清晰原因，而不是把工具藏起来——隐藏不确定性更高，客户端也难缓存。

如果你确实需要按租户提供不同工具集，就为每个租户部署独立实例或在网关上路由到不同服务端。

## 客户端：直接用 SDK

客户端最低配置三步：

```java
// 1. 传输：远程用 Streamable HTTP，本地用 stdio
McpTransport transport = HttpClientStreamableHttpTransport.builder("http://order-mcp.internal:8080")
    .endpoint("/mcp")
    .build();

// 2. 同步客户端
McpSyncClient client = McpClient.sync(transport)
    .requestTimeout(Duration.ofSeconds(20))
    .capabilities(McpClientCapabilities.builder().roots(false).build()) // 按需声明
    .build();

// 3. 列工具、调工具
List<McpSchema.Tool> tools = client.listTools().tools();
McpSchema.CallToolResult result = client.callTool(
    new McpSchema.CallToolRequest("queryOrder", Map.of("orderNo", "202612010001")));

String text = result.content().stream()
    .filter(c -> c instanceof McpSchema.TextContent)
    .map(c -> ((McpSchema.TextContent) c).text())
    .collect(Collectors.joining("\n"));
if (result.isError()) {
    log.warn("MCP 工具返回错误: {}", text);
}

client.closeGracefully();
```

要点：

- 客户端负责把 `CallToolResult.isError() == true` 当作业务错误处理，不要把错误文本当正常结果塞给模型继续推理。
- 每个 `McpSyncClient` 对应一台服务端；多服务端就建多个，并在调用侧做超时与熔断。
- 客户端要把工具转成模型可用的函数定义时，自己拼 `inputSchema` 并过滤不需要的工具；Spring AI 的 `SyncMcpToolCallbackProvider`、LangChain4j 的 `McpToolProvider`、AgentScope 的 `Toolkit.registerMcpClient` 做的就是这件事。

## 进度、取消与长任务

- **进度通知**：长耗时工具执行过程中可以向请求的响应流发送进度消息（带进度令牌），客户端据此展示进度条；这与模型无关，是协议层的。
- **取消**：客户端可以发送取消通知停止一个进行中的请求；服务端应在工具实现里响应中断，不要继续消耗外部资源。
- **长任务**：需要跨越请求生命周期的任务（分钟级、可轮询）使用官方扩展 `io.modelcontextprotocol/tasks`：服务端返回任务句柄，客户端 `tasks/get` 轮询，`tasks/update` 提交补充输入。

## 结构化结果怎么给

推荐同时给两种形态：

- `content` 里的文本：给模型读，写成人能看懂、信息足够但不过长的文字；
- `structuredContent`：给程序读，严格符合 `outputSchema`，用于校验、入库、断言。

这样模型拿到的是可读摘要，调用方拿到的是可编程数据，而不是让模型从大段 JSON 里自己找字段。

## 常见坑点

- **Schema 和实际参数不一致**：`inputSchema` 写 `string`，处理函数强转 `Integer` 直接崩。处理函数入口先按 Schema 校验。
- **错误返回 `isError = false`**：把异常包装成正常结果，模型会以为成功了。失败就是 `isError = true`，文本写清原因和参数格式。
- **把拒绝理由写成内部堆栈**：返回给客户端的内容可能被模型和最终用户看到，不要泄露表名、内网地址、堆栈。
- **同步处理器里做阻塞重活**：MCP 服务端线程被占满，所有工具的请求都排队。长耗时用异步 API 或线程池。
- **只按注解写服务端就以为覆盖了全部**：需要资源、提示模板、动态工具、自定义注解时回到 SDK；反过来简单 CRUD 工具没必要手写 SDK。

## 动态工具：从数据库到运行时注册

SDK 的价值在于工具不一定是编译期写死的方法。假设工单系统把每个业务动作配置在表里（名字、描述、JSON Schema、HTTP 端点、是否只读），启动或配置变更时注册为 MCP 工具：

```java
public record ToolDef(String name, String description, String inputSchema,
                      String outputSchema, String endpoint, boolean readOnly) {}

@Service
public class DynamicToolRegistrar {

    private final ToolDefRepo repo;
    private final HttpExecutor http;

    public List<McpSchema.Tool> registerAll(McpSyncServer server) {
        List<McpSchema.Tool> tools = new ArrayList<>();
        for (ToolDef d : repo.findEnabled()) {
            McpSchema.Tool tool = McpSchema.Tool.builder()
                .name(d.name())
                .description(d.description())
                .inputSchema(d.inputSchema())
                .outputSchema(d.outputSchema())
                .annotations(new McpSchema.ToolAnnotations(
                    null, d.readOnly(), !d.readOnly(), false, false))
                .build();
            // 工具处理器统一走 HTTP 转发，按配置隔离超时与重试
            server.addTool(new McpServerFeatures.SyncToolSpecification(tool, (exchange, args) -> {
                if (args == null || !args.containsKey("required")) { /* 参数校验 */ }
                String result = http.post(d.endpoint(), args);
                return new McpSchema.CallToolResult(List.of(new McpSchema.TextContent(result)), false);
            }));
            tools.add(tool);
        }
        return tools;
    }
}
```

这里要注意四件事：

1. **配置驱动的工具同样有 Schema 质量要求**：描述和 Schema 写错了，模型照样选错工具。配置的录入界面要有校验（JSON Schema 合法性、描述长度、示例值）。
2. **执行器是通用的，越权风险集中**：`endpoint` 来自配置，必须有白名单（只能指向内部受控服务），禁止让配置填写任意 URL（SSRF）。
3. **动态变更与工具列表通知**：工具配置变更后需要对已连接客户端推送列表变更通知；客户端侧若缓存了 `ttlMs`，是否刷新由客户端策略决定，重要变更要接受「新请求会看到新工具」的最终一致性。
4. **工具描述与配置变更要审计**：谁在什么时候改了工具描述（工具投毒的主要入口），记录版本与 diff。

## 错误、取消与超时：SDK 层的语义

| 场景 | SDK 层动作 | 给客户端的形态 |
| --- | --- | --- |
| 参数不合法（不符合 inputSchema） | 请求校验阶段拒绝 | JSON-RPC `error`（`-32602` 等），不是 `isError` |
| 业务失败（订单不存在、无权） | 工具返回失败内容 | `result.isError: true` + 可读文本 |
| 工具内部异常 | 捕获后转业务错误或抛给框架 | 视实现；不要返回堆栈 |
| 客户端取消 | 收到 `notifications/cancelled` | 停止工作、释放资源，不写结果 |
| 服务端超时 | 超时中断工具执行 | 返回错误或按协议结束流 |
| 客户端断开 SSE | 传输层关闭 | 取消信号应传递到长任务 |

在长任务里要主动检查取消状态（例如每隔几秒检查线程中断或取消标志），否则用户已经关页面，服务端还在跑导出任务；导出任务的重实现要幂等，重试不会生成两份文件。

## 把 SDK 服务端放进 Spring Boot，但不使用 MCP Starter

有些项目希望自己控制 Web 层（例如所有接口走统一鉴权过滤器、统一网关前缀），可以只用 SDK 的 transport provider，自己挂到 Spring 的 Servlet/WebFlux 路由上：

```java
@Configuration
public class McpWiring {
    @Bean
    McpSyncServer mcpServer(ToolRegistry registry) {
        McpSyncServer server = McpServer.sync(transportProvider())
            .serverInfo("order-mcp", "1.0.0")
            .capabilities(McpSchema.ServerCapabilities.builder()
                .tools(true)            // 支持 tools/listChanged 通知
                .resources(true, true)
                .prompts(true)
                .build())
            .build();
        registry.registerAll(server);
        return server;
    }
}
```

好处是能显式控制：工具注册时机、能力声明、请求拦截（鉴权、限流、审计）；代价是要自己维护传输层与生命周期（`@PreDestroy` 里 `server.closeGracefully()`），升级 SDK 时改动面比用 starter 大。选择依据：**只做 MCP 服务、不需要 Spring 特性时用纯 SDK；已经是 Spring 服务时优先用 starter，确有精细控制需求再手工装配。**

## 契约测试：升级 SDK 的护城河

无论用 starter 还是 SDK，都要有一组不依赖模型的协议测试：

```java
@Test
void discoverListsCapabilities() {
    var info = client.serverInfo();                    // 或 server/discover 等价调用
    assertThat(info).isNotNull();
}

@Test
void toolsListMatchesExpectedSchema() {
    var tools = client.listTools().tools();
    assertThat(tools).extracting(McpSchema.Tool::name)
        .contains("queryOrder", "checkRefund");
    var query = tools.stream().filter(t -> t.name().equals("queryOrder")).findFirst().orElseThrow();
    assertThat(query.inputSchema()).contains("orderNo", "required");
}

@Test
void invalidArgumentIsProtocolErrorNot500() {
    assertThatThrownBy(() -> client.callTool(
        new McpSchema.CallToolRequest("queryOrder", Map.of("orderNo", 123))))
        .isInstanceOf(McpError.class);   // 具体异常类型按 SDK 版本
}

@Test
void businessFailureIsToolError() {
    var r = client.callTool(new McpSchema.CallToolRequest("queryOrder", Map.of("orderNo", "000000000000")));
    assertThat(r.isError()).isTrue();
}
```

把期望的工具清单、Schema 关键字段、错误分类写进断言；任何一次依赖升级跑一遍，就能知道协议行为有没有变。

## 小结

原生 SDK 的对象模型就是四张卡片：传输、服务端（能力 + 工具/资源/提示规格）、客户端、结果（内容 + 结构化数据 + 错误标记）。注解启动器适合快速暴露固定工具，SDK 适合动态工具与精细控制。下一篇讲把 MCP 放进生产要考虑的鉴权、多服务治理与排错。