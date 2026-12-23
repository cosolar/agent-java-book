# 03 用 Spring AI 写 MCP 服务端与客户端

> 一句话定位：服务端用 `@McpTool` 暴露能力，客户端用启动器连上它，`@Tool` 与 MCP 工具混着用。

![图 3-3 MCP 服务端注解写，客户端配置连](../assets/figures/fig-3-3.webp)

## 为什么需要它

上一篇讲了协议，这一篇落成代码。Spring AI 2.x 把 MCP 两边都做成了启动器：写服务端只需要在方法上加 `@McpTool`，写客户端只需要在 `application.yml` 里登记连接。这也是「让已有 Spring 服务一夜之间变成 MCP 服务端」成本最低的路径。

## 服务端：暴露一个订单查询服务

### 依赖与配置

```xml
<dependency>
  <groupId>org.springframework.ai</groupId>
  <artifactId>spring-ai-starter-mcp-server-webmvc</artifactId>
</dependency>
```

```yaml
spring:
  ai:
    mcp:
      server:
        name: order-mcp-server
        version: 1.0.0
        protocol: STREAMABLE   # 远程推荐；本地进程调试可改用 STDIO 启动器
```

`spring-ai-starter-mcp-server-webmvc` 支持三种协议模式：`SSE`（遗留）、`STREAMABLE`（流式 HTTP，可在响应流里推送进度与结果）、`STATELESS`（无状态流式 HTTP）。2026-07-28 修订的协议本身已无状态，新项目优先选 `STATELESS`，多副本部署最省心；需要在同一条响应流里持续推送进度时选 `STREAMABLE`。

### 写工具

```java
@Component
public class OrderMcpTools {

    private final OrderService orderService;

    public OrderMcpTools(OrderService orderService) {
        this.orderService = orderService;
    }

    @McpTool(description = "按订单号查询订单状态与金额。订单号格式为 12 位数字")
    public OrderBrief queryOrder(
            @McpToolParam(description = "12 位订单号，例如 202612010001") String orderNo) {
        return orderService.findBrief(orderNo);
    }

    @McpTool(description = "判断订单是否满足退款条件，只做判断，不执行退款")
    public RefundEligibility checkRefund(
            @McpToolParam(description = "12 位订单号") String orderNo) {
        return orderService.checkRefund(orderNo);
    }

    @McpResource(uri = "order://{orderNo}", description = "订单详情快照")
    public String orderResource(String orderNo) {
        return orderService.detailJson(orderNo);
    }
}
```

要点：

- 自动配置会扫描 `@McpTool` 注解的 Bean，生成 JSON Schema 并注册，不需要额外的手动注册代码。
- `@McpToolParam` 的 `description` 同样会进入 Schema，是模型理解参数的主要依据。
- `@McpResource` 用 URI 模板暴露只读数据，适合「客户端主动选择要读哪份内容」的场景；`@McpPrompt` 用于注册提示模板。
- 服务端没有任何「当前用户」概念，除非你从请求头里解析。**身份与权限要在网关层解决**，MCP 工具内部按服务身份做最小权限校验。

### 本地 stdio 方式

如果只是想让本机 AI 工具以子进程方式拉起服务端，把依赖换成 `spring-ai-starter-mcp-server` 并设置 `spring.ai.mcp.server.stdio=true`。注意：stdio 模式下 **stdout 专用于协议通信**，`System.out.println` 和默认的控制台日志都会破坏协议，日志必须重定向到 stderr 或文件。

## 客户端：在 Spring Boot 应用里连上它

```xml
<dependency>
  <groupId>org.springframework.ai</groupId>
  <artifactId>spring-ai-starter-mcp-client</artifactId>
</dependency>
```

```yaml
spring:
  ai:
    mcp:
      client:
        enabled: true
        name: support-agent
        version: 1.0.0
        type: SYNC
        request-timeout: 30s
        streamable-http:
          connections:
            order:
              url: http://order-mcp.internal:8080
              endpoint: /mcp
        # 本地调试时可选 stdio：客户端会把命令当子进程拉起
        stdio:
          connections:
            everything:
              command: npx
              args:
                - "-y"
                - "@modelcontextprotocol/server-everything"
```

启动后，自动配置会连上所有登记的 MCP 服务，发现工具，并暴露一个 `SyncMcpToolCallbackProvider` Bean（`ASYNC` 类型对应 `AsyncMcpToolCallbackProvider`）。

### 显式挂到 ChatClient

Spring AI 刻意**不会**把 MCP 工具自动注册进每个 `ChatClient`：启动时枚举工具会触发对每台 MCP 服务的网络往返，而且不是每个请求都需要全部工具。所以需要显式挂载：

```java
@Bean
ChatClient chatClient(ChatClient.Builder builder,
                      SyncMcpToolCallbackProvider mcpTools,
                      OrderTools localTools) {
    return builder
        .defaultSystem("你是售后助手。查询订单与退款条件时使用工具。")
        .defaultTools(localTools, mcpTools)   // 本地工具与 MCP 工具可以混着传
        .build();
}
```

也可以在单次请求上挂：`.tools(mcpTools)`。工具回调本身在客户端发现，实际执行发生在远程 MCP 服务端。

### 过滤与冲突

- **跨 MCP 服务的重名**：`DefaultMcpToolNamePrefixGenerator` 会给重复的工具名加服务前缀；但**本地 `@Tool` 与远程 MCP 工具的冲突不会自动处理**，需要自己改名，或用 `McpToolFilter` 丢掉远程那个。
- **限制暴露面**：对不完全信任的 MCP 服务，用 `McpToolFilter` Bean 按服务名、工具名或描述筛选允许进入的工具。
- **关闭回调自动配置**：`spring.ai.mcp.client.toolcallback.enabled=false` 可以只建立连接、不生成 `ToolCallback`。

```java
@Bean
McpToolFilter allowListFilter() {
    Set<String> allowed = Set.of("queryOrder", "checkRefund");
    return (serverName, tool) -> allowed.contains(tool.name());
}
```

## 联调顺序

1. 先启服务端，浏览器或 `curl` 探活（Streamable HTTP 端点默认在 `/mcp`）。
2. 再启客户端，确认日志里发现工具的数量与名称正确。
3. 在客户端写一个只调用 `queryOrder` 的提示，观察是否真的发生工具调用、返回结构是否符合预期。
4. 最后再加多个 MCP 服务，逐个检查工具列表和重名处理。

## 常见坑点

- **客户端启动即连全部服务**：有服务不可用会拖慢启动甚至失败。生产上给 MCP 连接设超时、失败降级，关键服务与非关键服务分开配置。
- **工具描述里写「请务必调用」**：MCP 工具描述是给模型看的，不是控制开关；该强制就写在业务提示里。
- **把跨请求状态藏在服务端内存还挂多副本**：新规范已移除协议会话，跨调用状态应通过服务端签发的显式句柄作为工具参数传递，或改用 `STATELESS` 模式；否则表现为工具时好时坏。
- **忘记客户端与服务端版本**：`name` / `version` 写清楚，出问题时日志和审计能定位到具体服务。
- **把管理接口也暴露成 MCP 工具**：只暴露业务需要的只读和受控写操作，管理类接口永远不要挂上去。

## 让服务端知道「谁在调用」

上面说「身份与权限要在网关层解决」，但业务隔离还需要服务端知道调用方是谁。做法是从传输上下文拿令牌，解析出租户与用户：

```java
@McpTool(description = "查询本人工单详情")
public Ticket getTicket(@McpToolParam(description = "工单号") String ticketId,
                        McpSyncServerExchange exchange) {
    String auth = exchange.transportContext().get("Authorization"); // 从 HTTP 头透传
    Caller caller = authService.verify(auth);                       // 校验令牌，解析 tenantId / userId
    return ticketService.find(caller.tenantId(), ticketId)
        .filter(t -> t.ownerId().equals(caller.userId()) || caller.isAgent())
        .orElseThrow(() -> new McpError("工单不存在或无权限查看"));
}
```

两个纪律：令牌只从请求头来，绝不做成工具参数；「没有权限」和「不存在」对外用同一条错误信息，避免枚举数据。

## 写一个最小的集成测试

启动器再好用，升级 SDK 时也必须有测试兜底。用一个真端口起服务，再用官方 SDK 连上去断言：

```java
@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
class McpServerIT {

    @LocalServerPort int port;

    @Test
    void listsAndCallsTools() {
        var transport = HttpClientStreamableHttpTransport
            .builder("http://localhost:" + port).endpoint("/mcp").build();
        try (McpClient client = McpClient.sync(transport).build()) {
            // 2026-07-28 协议无 initialize 握手，SDK 1.0+ 直接请求即可
            assertThat(client.listTools().tools())
                .extracting(Tool::name)
                .contains("queryOrder", "checkRefund");

            var result = client.callTool(new CallToolRequest("queryOrder",
                Map.of("orderNo", "202612010001")));
            assertThat(result.isError()).isFalse();
            assertThat(result.content()).isNotEmpty();

            // 错误路径同样要有断言：非法订单号应返回可读错误而不是 500
            var bad = client.callTool(new CallToolRequest("queryOrder",
                Map.of("orderNo", "abc")));
            assertThat(bad.isError()).isTrue();
        }
    }
}
```

## 自动配置里值得关注的开关

| 配置项 | 作用 |
| --- | --- |
| `spring.ai.mcp.client.toolcallback.enabled` | 是否把发现的工具自动注册为 `ToolCallback`，false 时手动按需注册 |
| `spring.ai.mcp.client.request-timeout` | 单次 MCP 请求（含工具执行）超时 |
| `spring.ai.mcp.client.type` | `SYNC` 或 `ASYNC`，与业务线程模型匹配 |
| `spring.ai.mcp.server.protocol` | 服务端协议：`STREAMABLE` / `STATELESS` |
| `spring.ai.mcp.server.annotation-scanner.enabled` | 是否扫描 `@McpTool` 注解 |
| `spring.ai.mcp.server.tool-change-notification` | 工具列表变化时推送通知 |

## 把工程骨架补全：pom、启动类与 curl 验证

前面只给了依赖坐标和核心代码，真正跑起来还需要一个完整的工程骨架。最小服务端只需要三个文件：

```xml
<!-- pom.xml 关键部分 -->
<properties>
    <java.version>21</java.version>
    <spring-ai.version>2.1.1</spring-ai.version>
</properties>
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.ai</groupId>
            <artifactId>spring-ai-bom</artifactId>
            <version>${spring-ai.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
<dependencies>
    <dependency>
        <groupId>org.springframework.ai</groupId>
        <artifactId>spring-ai-starter-mcp-server-webmvc</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-validation</artifactId>
    </dependency>
</dependencies>
```

```java
@SpringBootApplication
public class OrderMcpApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderMcpApplication.class, args);
    }
}
```

```yaml
server:
  port: 8090
logging:
  level:
    io.modelcontextprotocol: INFO
    org.springframework.ai.mcp: INFO
```

启动后用 curl 验证三条链路（2026-07-28 协议没有 `initialize`，直接 `server/discover`）：

```bash
curl -s -X POST http://localhost:8090/mcp \
  -H 'Content-Type: application/json' -H 'MCP-Protocol-Version: 2026-07-28' \
  -d '{"jsonrpc":"2.0","id":1,"method":"server/discover","params":{}}'

curl -s -X POST http://localhost:8090/mcp \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'

curl -s -X POST http://localhost:8090/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"queryOrder","arguments":{"orderNo":"202612010001"}}}'
```

预期看到：`tools/list` 里 `queryOrder` 的描述就是 `@McpTool` 上的文字、`inputSchema.required` 含 `orderNo`；`tools/call` 返回 `resultType: "complete"` 与 `content` / `structuredContent`；`orderNo: "abc"` 返回 `isError: true` 而不是 HTTP 500。

### WebMvc 还是 WebFlux？

| 选择 | 依赖 | 适用 |
| --- | --- | --- |
| WebMvc（Servlet） | `spring-ai-starter-mcp-server-webmvc` | 大多数业务服务，团队熟悉 MVC、阻塞 JDBC 栈 |
| WebFlux（响应式） | `spring-ai-starter-mcp-server-webflux` | 网关型服务、需要 SSE 长连接高并发、全链路响应式 |

两者暴露的协议与注解写法完全一致，差别只在传输层实现与线程模型。选了 WebMvc 的项目不要混入 WebFlux starter，否则自动配置会冲突或触发不必要的响应式上下文。

### 注解细节：返回什么、怎么报错

- **返回值**：`@McpTool` 方法返回 record / POJO 时，SDK 会把 JSON 放进 `structuredContent`，同时生成一段文本放进 `content`。返回 `String` 时直接作为文本内容。
- **参数**：没有 `@McpToolParam(required = false)` 的参数默认为必填；可选参数要显式声明并在描述里写默认值。参数名必须保留（编译时加 `-parameters`），否则 Schema 里的属性名会变成 `arg0`。
- **异常**：业务校验失败抛 `McpError`（或 SDK 提供的错误类型）让客户端拿到 `isError: true`；框架内部错误让 500 暴露出来，不要伪装成业务错误。
- **资源与提示**：`@McpResource(uri = "order://{orderNo}")` 返回字符串或 `ReadResourceResult`；`@McpPrompt(name = "ticket-summary")` 返回提示模板文本。资源适合「客户端选一份来读」，提示适合「团队沉淀的标准提问方式」。

## 测试不用真实模型：只测协议与工具

MCP 服务端的测试对象是协议契约与工具行为，不是模型。上面的集成测试用真端口 + 官方 SDK 即可；再造一个「假客户端」测试工具循环：

```java
// 直接构造 ToolCallback，从客户端侧验证工具定义与调用参数
var provider = SyncMcpToolCallbackProvider.builder().mcpClients(client).build();
ToolCallback cb = Arrays.stream(provider.getToolCallbacks())
    .filter(c -> c.getToolDefinition().name().equals("queryOrder")).findFirst().orElseThrow();
assertThat(cb.getToolDefinition().inputSchema()).contains("orderNo");
String out = cb.call("{\"orderNo\":\"202612010001\"}");
```

这样升级 MCP SDK 时，任一接口变更都会在测试里暴露，而不是等上线后模型突然说「没有可用工具」。

## 小结

服务端：加依赖、设 `protocol`、写 `@McpTool`；客户端：加依赖、登记连接、注入 `SyncMcpToolCallbackProvider` 挂到 `ChatClient`。`McpToolFilter` 和名字冲突是多人协作时最常踩的两处。下一篇看同一台服务在 LangChain4j 和 AgentScope Java 里怎么接。