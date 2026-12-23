# 04 LangChain4j 与 AgentScope 接入 MCP

> 一句话定位：同一台 MCP 服务，三套框架各用各的客户端接进来，行为一致、代码风格不同。

![图 3-4 同一台 MCP 服务，三种接法](../assets/figures/fig-3-4.webp)

## 为什么需要它

MCP 的价值在于「一次实现，多处使用」。如果只在 Spring AI 里接通，那和写本地工具区别不大。这一篇把上一篇的订单 MCP 服务，在 LangChain4j 和 AgentScope Java 里各接一遍，顺便对照三家的差异，方便你在混合项目里选型。

## LangChain4j：`McpClient` + `McpToolProvider`

### 依赖

```xml
<dependency>
  <groupId>dev.langchain4j</groupId>
  <artifactId>langchain4j-mcp</artifactId>
</dependency>
```

### 连接与使用

```java
McpTransport transport = StreamableHttpMcpTransport.builder()
    .url("http://order-mcp.internal:8080/mcp")
    .logRequests(true)
    .logResponses(true)
    .build();

McpClient mcpClient = DefaultMcpClient.builder()
    .key("order-mcp")
    .transport(transport)
    .build();

McpToolProvider toolProvider = McpToolProvider.builder()
    .mcpClients(mcpClient)
    .build();
```

本地 stdio 方式换成 `StdioMcpTransport`：

```java
McpTransport transport = StdioMcpTransport.builder()
    .command(List.of("npx", "-y", "@modelcontextprotocol/server-everything"))
    .logEvents(true)
    .build();
```

### 挂到 AI Service

```java
interface SupportAssistant {
    @SystemMessage("你是售后助手。查询订单和退款条件时调用工具，不要猜订单信息。")
    String chat(String userMessage);
}

SupportAssistant assistant = AiServices.builder(SupportAssistant.class)
    .chatModel(chatModel)
    .toolProvider(toolProvider)
    .build();

String answer = assistant.chat("帮我查一下订单 202612010001 到哪了");
```

`McpToolProvider` 会把所有已连接服务端的工具合并成工具集交给 AI Service；需要过滤时用 `McpToolProvider.builder().filter(...)` 按工具名筛选。

## AgentScope Java：`Toolkit.registerMcpClient`

### 依赖

```xml
<dependency>
  <groupId>io.agentscope</groupId>
  <artifactId>agentscope-core</artifactId>
  <version>2.0.4</version>
</dependency>
<dependency>
  <groupId>io.agentscope</groupId>
  <artifactId>agentscope-extensions-model-dashscope</artifactId>
  <version>2.0.4</version>
</dependency>
```

MCP 集成依赖官方 MCP SDK，确保 classpath 里有对应实现模块（参考官方文档示例工程的 `pom.xml`）。

### 注册到 Toolkit

```java
import io.agentscope.core.tool.Toolkit;
import io.agentscope.core.tool.mcp.McpClientBuilder;
import io.agentscope.core.tool.mcp.McpClientWrapper;

McpClientWrapper orderMcp = McpClientBuilder.streamableHttp()
    .name("order")
    .url("http://order-mcp.internal:8080/mcp")
    .header("Authorization", "Bearer " + internalToken)
    .build();

McpClientWrapper fsMcp = McpClientBuilder.stdio()
    .name("filesystem")
    .command("mcp-server-filesystem")
    .args("--root", "/srv/workspace")
    .build();

Toolkit toolkit = new Toolkit();
toolkit.registerMcpClient(orderMcp).block();
toolkit.registerMcpClient(fsMcp).block();
```

之后把 `toolkit` 传给 Agent 即可，MCP 工具与本地 `@Tool` 工具在同一张 Toolkit 里，Agent 自己判断调哪个：

```java
ReActAgent agent = ReActAgent.builder()
    .name("support-agent")
    .sysPrompt("你是售后助手，查询订单使用 order 服务提供的工具。")
    .model(model)
    .toolkit(toolkit)
    .build();
```

`McpClientBuilder` 还支持 `sse()` 传输方式；`registerMcpClient` 返回 `Mono`，需要等它完成（`.block()`）再使用 Toolkit。

## 三家对比

| 维度 | Spring AI | LangChain4j | AgentScope Java |
| --- | --- | --- | --- |
| 依赖 | `spring-ai-starter-mcp-client` | `langchain4j-mcp` | `agentscope-core` + 官方 MCP SDK |
| 配置方式 | `application.yml` 启动器自动装配 | 代码构造 transport 与 client | 代码构造 `McpClientWrapper` |
| 发现结果 | `SyncMcpToolCallbackProvider` | `McpToolProvider` | 注册进 `Toolkit` |
| 传输 | stdio / Streamable HTTP / SSE | stdio / Streamable HTTP / SSE | stdio / Streamable HTTP / SSE |
| 过滤 | `McpToolFilter` Bean | `McpToolProvider` 过滤 | 通过 Toolkit 控制注册范围 |
| 适合谁 | Spring 项目、多服务配置化接入 | 轻量声明式 Agent | 多轮 Agent 与工具并发 |

## 复用同一个服务的验证方法

- 先确认三套客户端都能列出同样的工具数量。
- 用同一个只读工具（如 `queryOrder`）分别跑一次，比较返回内容。
- 注意 **tool 名字**：有的客户端会加服务前缀避免冲突，写提示或做过滤时要按客户端实际看到的工具名为准。
- 注意 **超时**：AgentScope / LangChain4j 的默认超时可能与 Spring AI 不同，慢工具要显式调大。

## 常见坑点

- **客户端只创建不关闭**：`McpClient` / `McpClientWrapper` 持有连接和进程，应用关闭时要 `close()`，否则 stdio 子进程会残留。
- **stdio 子进程在容器里找不到命令**：容器镜像里没有 Node / Python 环境时会启动失败，优先用远程 HTTP 服务。
- **把 `logRequests(true)` 长期开在生产**：请求体里可能带业务数据，只在排障时开。
- **AgentScope 注册了却没等完成**：`registerMcpClient(...).block()` 之前就建 Agent，会看到空工具列表。
- **一个 Toolkit 挂太多跨域工具**：订单、文件、数据库混在一起，模型选错工具概率上升。按 Agent 角色拆分 Toolkit。

## 同名工具和权限：三家怎么写

多台 MCP 都暴露了 `search` 时，模型没法判断该调哪一台。三家都提供过滤或重命名：

| 框架 | 过滤 | 重命名 / 前缀 | 权限来源 |
| --- | --- | --- | --- |
| Spring AI | `McpToolFilter` | 包装工具回调改名 | 启动器请求头 / 网关 |
| LangChain4j | `McpToolProvider.builder().filter((client, tool) -> ...)` | 自定义 `ToolSpecification` 包装 | `McpTransport` 请求头 |
| AgentScope | `Toolkit` 注册时按名筛选 | 注册包装器改名 | `McpClientBuilder.header(...)` |

LangChain4j 的按客户端过滤示例：

```java
McpToolProvider toolProvider = McpToolProvider.builder()
    .mcpClients(orderMcp, ticketMcp)
    .filter((client, tool) -> {
        if ("order-mcp".equals(client.key())) {
            return Set.of("queryOrder", "checkRefund").contains(tool.name()); // 只放行只读工具
        }
        return !"sendSms".equals(tool.name());
    })
    .build();
```

## 连接的生命周期别忽略

MCP 客户端持有 HTTP 连接或子进程，属于需要管理的资源：

```java
// LangChain4j：应用关闭时释放，避免 stdio 子进程泄漏
@PreDestroy
void close() {
    orderMcp.close();
}

// 健康检查：启动后做一次 listTools，缓存工具数作为就绪指标
@Scheduled(fixedDelay = 60_000)
void probe() {
    int n = orderMcp.listTools().threshold().size();
    mcpToolCount.labels("order-mcp").set(n);
}
```

对 stdio 子进程尤其要注意：它随父进程启动、不会自己退出；测试里忘记 `close()` 会留下一堆僵尸进程，本地调试时经常把端口和内存占满。

## 混合项目怎么分工

同一个公司里常常三种框架都在用，比较务实的做法是：

- **MCP 服务端**独立部署，不绑定任何 Agent 框架，由业务团队维护。
- **Spring 业务服务**用 Spring AI 做客户端，离业务数据最近，鉴权最顺。
- **批处理、编排与评测脚本**用 LangChain4j 或 AgentScope，接口声明短、跑多智能体方便。
- **工具清单、权限矩阵、审计格式**由平台统一约定，三家实现各自的适配层，不让业务到处写过滤逻辑。

## 协议升级期：三套客户端怎么兼容无状态规范

MCP 服务端从旧的有状态修订升级到 2026-07-28 后，客户端可能出现「能连上但列不出工具」「工具调用报版本不支持」等问题。升级前按下面顺序核对：

1. **看依赖版本**：Spring AI 2.1.x 自带适配新规范的 MCP Java SDK 1.0+；LangChain4j 的 MCP 模块与 AgentScope 依赖各自引入的官方 SDK 版本，检查依赖树里 `io.modelcontextprotocol.sdk:mcp` 被解析成哪个版本（`mvn dependency:tree -Dincludes=io.modelcontextprotocol.sdk`）。
2. **看服务端响应**：先用 `curl` 发 `server/discover`，确认服务端声明的协议版本与能力；不支持新版的客户端只能连旧版服务端，或者升级客户端。
3. **看认证方式**：新规范里 OAuth 2.1 与资源指示器（resource indicator）是重点，如果客户端还不支持动态发现授权服务器，生产可先走内部网关注入令牌的方式，由网关统一处理。
4. **看会话假设**：任何在客户端代码里读取 `Mcp-Session-Id`、依赖粘性会话的逻辑都要删掉；跨调用状态用业务句柄参数或工具调用参数传递。

一个对三套框架都适用的**服务端契约快照**：把 `server/discover`、`tools/list` 的结果（工具名、描述、schema 的哈希）存成基准文件，每周定时对比；服务端升级导致契约变化时第一时间发现，而不是等模型在线上说「这个工具我调不了」。

## 跨框架行为一致性怎么保证

同一个服务在三套框架里的行为差异，主要来自「工具名映射、参数 JSON 序列化、错误回传方式、超时默认值」四处。做一张对照验证表，在服务端发布前各跑一遍：

| 检查项 | 验证方法 | 期望 |
| --- | --- | --- |
| 工具清单 | 打印各客户端 `listTools` 结果 | 数量与名称一致（或明确记录前缀差异） |
| 参数序列化 | 调用 `queryOrder` 传 `{"orderNo":"202612010001"}` | 三端服务端日志看到的参数一致 |
| 业务错误 | 传不存在的订单号 | 三端都把可读错误回给模型，不抛 500 |
| 超时 | 用一个 sleep 5s 的工具、客户端超时设 2s | 三端都在 2s 左右失败，且错误类型可区分 |
| 中文编码 | 描述与参数带中文 | 无乱码 |
| 取消 | 流式调用中途断开 | 服务端收到取消（若客户端支持） |

服务端与客户端分属不同团队时，把这张表作为联调验收单，比口头「应该没问题」可靠。

## 小结

MCP 客户端在三家框架里都是「连接 → 发现 → 挂到工具/Agent 上」三步。写业务时选你最熟的那个框架做客户端，MCP 服务端保持独立部署和独立鉴权。下一篇开始处理 Agent 的另一个大问题：知识检索。