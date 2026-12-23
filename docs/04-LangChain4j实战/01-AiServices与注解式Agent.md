# 01 AiServices 与注解式 Agent

> 一句话定位：写一个 Java 接口，加几个注解，它就是一个带工具、带记忆、带检索的 Agent。

![图 5-1 AiServices 的三块拼图](../assets/figures/fig-5-1.webp)

## 为什么需要它

Spring AI 的 `ChatClient` 是命令式风格：你一步步写提示、挂工具、取结果。LangChain4j 走另一条路——**声明式**：把「一个 Agent 会做什么」直接写成 Java 接口，参数、系统提示、工具、记忆都通过注解声明，框架生成代理实现。

对业务代码来说，这更接近「定义服务」而不是「拼参数」。代价是灵活度略低，适合边界清晰的场景。

## 依赖与模型

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>dev.langchain4j</groupId>
      <artifactId>langchain4j-bom</artifactId>
      <version>1.24.0</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>

<dependencies>
  <dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j</artifactId>
  </dependency>
  <dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-open-ai</artifactId>
  </dependency>
</dependencies>
```

```java
ChatModel model = OpenAiChatModel.builder()
    .apiKey(System.getenv("AI_API_KEY"))
    .baseUrl(System.getenv("AI_BASE_URL"))
    .modelName(System.getenv("AI_MODEL"))
    .temperature(0.2)
    .build();
```

`baseUrl` 同样可以指向任何 OpenAI 兼容端点。要用别的厂商，换成对应的 `langchain4j-xxx` 模块即可。

## 第一个 AiService

```java
public interface SupportAssistant {

    @SystemMessage("""
        你是电商售后助手。
        只依据工具返回的订单信息和检索到的资料回答；查不到就直说，并建议转人工。
        回答不超过 150 字，先结论后步骤。
        """)
    String chat(@UserMessage String message);
}
```

```java
SupportAssistant assistant = AiServices.builder(SupportAssistant.class)
    .chatModel(model)
    .build();

String answer = assistant.chat("订单 202612010001 发货了吗");
```

没有手写 `prompt()` 和 `content()`，接口就是全部代码。

## 注解速查

| 注解 | 作用 |
| --- | --- |
| `@SystemMessage` | 系统提示，可以写在接口上，也可以写在方法上 |
| `@UserMessage` | 方法参数映射为用户消息 |
| `@V("name")` | 在提示模板里引用方法参数 |
| `@Tool` | 标记工具方法 |
| `@P("name")` | 标记工具参数名与描述 |
| `@MemoryId` | 会话隔离键 |
| `@Moderate` / `@MemoryId` 等 | 审核、记忆相关能力按需使用 |

复杂输入用模板 + `@V`：

```java
@SystemMessage("你是售后助手，回答要简洁并带步骤。")
String chat(@V("orderNo") String orderNo,
            @V("question") String question);
```

如果提示放不进注解（比如需要从配置读取），用 `@SystemMessage` 的 `delimiter` 或改为在代码里用 `UserMessage.from(...)` 构造消息，或把接口方法签名写成接受 `String` 的 `chat(@UserMessage String message)` 由调用方拼好。

## 带工具

```java
public class OrderTools {

    @Tool("按订单号查询订单状态与金额，订单号为 12 位数字")
    public OrderBrief queryOrder(@P("12 位订单号") String orderNo) {
        return orderService.findBrief(orderNo);
    }
}

SupportAssistant assistant = AiServices.builder(SupportAssistant.class)
    .chatModel(model)
    .tools(new OrderTools())
    .build();
```

多工具、工具名冲突时用 `.toolProvider(...)` 统一提供；MCP 工具的接入方式见前面 MCP 篇。

## 带记忆

```java
ChatMemory memory = MessageWindowChatMemory.withMaxMessages(20);

interface Assistant {
    String chat(@MemoryId String conversationId, @UserMessage String message);
}

Assistant assistant = AiServices.builder(Assistant.class)
    .chatModel(model)
    .chatMemory(memory)
    .build();
```

需要持久化时提供 `ChatMemoryProvider`：

```java
.chatMemoryProvider(memoryId -> MessageWindowChatMemory.builder()
    .id(memoryId)
    .maxMessages(20)
    .chatMemoryStore(myStore)   // 落库 / Redis
    .build())
```

`@MemoryId` 的取值同样必须由服务端按登录用户生成。

## 带检索

```java
Assistant assistant = AiServices.builder(Assistant.class)
    .chatModel(model)
    .contentRetriever(retriever)
    .build();
```

`contentRetriever` 可以是 `EmbeddingStoreContentRetriever`、`WebSearchContentRetriever`，或者用 `RetrievalAugmentor` 组合查询改写、多路召回和重排（下一篇展开）。

## 流式输出

方法返回 `TokenStream` 即可：

```java
interface StreamingAssistant {
    @SystemMessage("你是售后助手。")
    TokenStream chat(@UserMessage String message);
}
```

```java
TokenStream stream = assistant.chat("给我讲一下退货流程");
stream
    .onNext(token -> emitter.send(SseEmitter.event().name("delta").data(token)))
    .onComplete(response -> emitter.complete())
    .onError(emitter::completeWithError)
    .start();
```

需要和 Reactor 对接时引入 `langchain4j-reactor`，可以直接拿到 `Flux<String>`。

## 结构化返回与错误兜底

接口方法可以直接返回 POJO，框架会约束模型输出 JSON 并反序列化：

```java
interface TriageAssistant {
    TicketTriage triage(String message);
}
```

需要同时拿到文本和结构化结果时，用 `Result<T>` 包装。解析失败会抛异常，建议在调用方捕获后重试或降级，不要让它直接冒到接口层。

## 和 Spring AI 怎么配合

- 应用主干已经用 Spring AI：**不需要再引入一套 `ChatModel`**。LangChain4j 有自己的模型接口，无法直接复用 Spring AI 的 `ChatModel`；如果只是想要声明式体验，可以在同一进程里把 LangChain4j 作为独立模块使用，或用 Spring AI 的 `ChatClient` 写薄薄一层 Service 达到类似效果。
- 新项目以 LangChain4j 为主：直接用 `AiServices` 写 Agent，RAG 与 MCP 都在它内部完成，不需要 Spring AI。
- 不要在同一个接口里既注入 Spring AI 的 `ChatClient` 又注入 LangChain4j 的 `ChatModel` 去做同一件事——心智负担大于收益。

## 常见坑点

- **接口方法返回 `void` 或 `Object`**：框架无法推断返回类型，要么返回 `String`，要么返回明确的 POJO。
- **`@SystemMessage` 里写了会变的时间或用户信息**：注解是编译期的常量，动态内容必须通过参数或代码拼接传进去。
- **工具方法抛异常不处理**：异常会被包装后回给模型，消息不清楚会导致模型反复重试同一个失败调用。在工具内捕获并返回可读错误。
- **多个 AiService 共用一个 `ChatMemory` 实例**：不同助手的历史会混在一起，每个业务域独占一份或至少独占 `memoryId` 命名空间。
- **忘记设超时重试**：`AiServices` 默认行为较朴素，生产要在配置模型时设置 timeout，在调用层做重试和熔断。

## 流式、校验与重试

### 流式返回

返回类型改成 `TokenStream`，前端就能拿到增量：

```java
interface SupportAssistant {
    @SystemMessage("你是售后助手，回答简洁。")
    TokenStream chat(@UserMessage String message);
}

TokenStream stream = assistant.chat("介绍一下退款政策");
stream.onPartialResponse(token -> send("delta", token))
      .onCompleteResponse(resp -> send("done", Map.of("text", resp.aiMessage().text())))
      .onError(err -> send("error", Map.of("message", "服务异常")))
      .start();
```

`TokenStream` 必须调用 `start()` 才开始消费，忘掉这一行会表现为「没有任何输出也不报错」。

### 输出校验与自动重试

把 `@Output` 和校验规则放在一起，模型输出不符合约束时会带着错误信息重试：

```java
interface TicketExtractor {
    @UserMessage("从消息中抽取工单字段：{{it}}")
    @Output(name = "ticket", description = "工单抽取结果",
            type = TicketDraft.class,
            validation = @Validation(maxRetries = 2,
                rules = @Rule(name = "orderNo", condition = "orderNo matches '\\d{12}'")))
    TicketDraft extract(String message);
}
```

校验表达式写不出来时，退回用 Bean Validation 在代码里校验后手动重试一轮，逻辑一样但更可控。

### 多个 AI Service 共享底层模型

模型对象创建昂贵，项目里用一个 `OpenAiChatModel` 单例，按接口各自 `AiServices.builder(...)` 组合提示、工具、记忆即可；不要每个接口各 new 一个模型客户端。

## 注解速查表

| 注解 | 位置 | 作用 |
| --- | --- | --- |
| `@SystemMessage` | 方法 / 接口 | 系统提示，支持模板变量 |
| `@UserMessage` | 方法 | 用户消息模板，`{{it}}` 指代入参 |
| `@V` | 参数 | 命名模板变量 |
| `@MemoryId` | 参数 | 指定会话 ID，配合 `chatMemory` |
| `@Tool` | 方法 | 声明工具；`@ToolMemoryId`、`@P` 补充会话与参数描述 |
| `@Output` | 方法 | 约束返回类型与校验重试 |
| `@Moderate` | 方法 | 输出审核，命中时抛异常 |

## 常见坑点

- 接口返回类型与 `@Output` 都写了但没给 `type`：解析不到具体类型，按文档显式声明。
- 方法参数多于一个却没加 `@V`：模板里只能拿到第一个参数。
- AI Service 里直接写 `System.out` 调试：并发下日志串行，用框架日志或自己在调用外层包一层。

## 原理：AiServices 到底生成了什么

`AiServices.builder(SupportAssistant.class).chatModel(model).build()` 返回的是一个 **JDK 动态代理**。调用接口方法时，代理大致做这些事：

1. 读取方法上的注解：`@SystemMessage`、`@UserMessage`、`@V`、`@MemoryId`、`@Tool`、`@Output`，以及接口级默认配置（模型、温度、工具、记忆）。
2. 把方法参数按模板变量渲染成 `UserMessage`；如果是流式返回类型则改为发起流式调用。
3. 如果配置了 `ChatMemoryProvider`，用 `@MemoryId` 的值（或全局默认 ID）取出历史消息，拼在系统消息之后。
4. 如果配置了 `ContentRetriever`，先用用户消息检索资料，把结果注入提示（底层是 `DefaultRetrievalAugmentor`）。
5. 调用 `ChatModel`。如果响应里有工具调用请求，自动执行 `@Tool` 方法并把结果回填，循环直到模型给出最终回答。
6. 按方法返回类型转换：`String` 取文本、POJO 走 JSON 转换、`TokenStream` 返回流、`Result<T>` 包一层成功/结束原因。

理解这一层之后，很多问题就好解释了：为什么接口方法里的默认实现不生效（代理拦截的是抽象方法）、为什么 `@SystemMessage` 支持 `{{变量}}` 但要给参数加 `@V`、为什么同一个 AiService 在多线程下共享模型对象但每个会话的记忆是独立的。

## 一个完整可运行的售后助手

### 1. 工具类

```java
@Component
public class OrderTools {

    private final OrderService orderService;
    public OrderTools(OrderService orderService) { this.orderService = orderService; }

    @Tool("按 12 位订单号查询订单状态与金额")
    public OrderBrief queryOrder(@P("12 位订单号，例如 202612010001") String orderNo) {
        return orderService.findBrief(orderNo);
    }

    @Tool("查询当前用户的最近订单")
    public List<OrderBrief> myOrders(@P("最多返回几条，默认 5") Integer limit,
                                     @ToolMemoryId Long userId) {   // 从会话上下文拿，不让模型填
        return orderService.listByUser(userId, limit == null ? 5 : Math.min(limit, 20));
    }
}
```

`@Tool` 的说明写法与 Spring AI 一致：说清「做什么、何时用、参数格式」。`@ToolMemoryId` 是 LangChain4j 特有的能力——把当前会话的 memoryId 直接注入工具参数，用来做用户隔离；在 Spring AI 里对应的是 `ToolContext`。

### 2. 接口

```java
public interface SupportAssistant {

    @SystemMessage("""
        你是电商售后助手。
        1. 只依据工具返回的订单信息与检索资料回答；查不到就直说并建议转人工。
        2. 不要承诺退款金额或时效。
        3. 回答先结论后步骤，不超过 150 字。
        今天日期：{{today}}
        """)
    String chat(@MemoryId Long userId,
                @V("today") String today,
                @UserMessage String message);
}
```

### 3. 装配 Bean

```java
@Configuration
public class AssistantConfig {

    @Bean
    ChatModel chatModel() {
        return OpenAiChatModel.builder()
            .apiKey(System.getenv("AI_API_KEY"))
            .baseUrl(System.getenv("AI_BASE_URL"))
            .modelName(System.getenv("AI_MODEL"))
            .temperature(0.2)
            .build();
    }

    @Bean
    SupportAssistant supportAssistant(ChatModel model, OrderTools tools, ContentRetriever retriever) {
        return AiServices.builder(SupportAssistant.class)
            .chatModel(model)
            .tools(tools)
            .chatMemoryProvider(memoryId -> MessageWindowChatMemory.withMaxMessages(20))
            .contentRetriever(retriever)
            .build();
    }
}
```

注意 `chatMemoryProvider` 是 `Function<Object, ChatMemory>`：同一个 `userId` 每次调用都会得到**新的**内存对象，除非你在函数里按 ID 缓存。生产里要用共享存储的仓库（`JdbcChatMemoryRepository` 等）保证重启与多副本可恢复；上面的写法只适合演示或配合持久化仓库。

### 4. Controller

```java
@RestController
@RequestMapping("/api/assistant")
public class AssistantController {
    private final SupportAssistant assistant;
    public AssistantController(SupportAssistant assistant) { this.assistant = assistant; }

    @PostMapping("/chat")
    public Map<String, String> chat(@RequestBody ChatReq req, @AuthenticationPrincipal LoginUser user) {
        String answer = assistant.chat(user.id(), LocalDate.now().toString(), req.message());
        return Map.of("answer", answer);
    }
}
```

`userId` 来自登录态，不来自请求体；`today` 由代码注入——这就是「模型需要的动态信息由代码给，不靠模型猜」。验证：

```bash
curl -s -X POST http://localhost:8080/api/assistant/chat \
  -H 'Content-Type: application/json' -H "Authorization: Bearer $TOKEN" \
  -d '{"message":"订单 202612010001 到哪了"}'
```

## 返回类型与多参数

| 返回类型 | 行为 | 用途 |
| --- | --- | --- |
| `String` | 最终文本 | 普通问答 |
| `TokenStream` | 流式文本增量，需调用 `start()` | 前端流式 |
| 自定义 record / POJO | 模型输出按 JSON 解析为对象；`@Output` 可配校验与重试 | 结构化抽取 |
| `Result<T>` | 包含内容与 `finishReason`、`tokenUsage`；流式时可用 `onPartialResponse` 等回调 | 需要用量或结束原因 |
| `List<T>` / 泛型 | 通过 `@Output(type = ...)` 或返回 `Result<List<T>>` | 批量抽取 |

多参数时，模板变量必须用 `@V` 绑定：

```java
@SystemMessage("你是 {{role}}。请用 {{tone}} 的语气回答。")
String chat(@V("role") String role, @V("tone") String tone, @UserMessage String message);
```

只有一个参数且没有 `@UserMessage` 时，`{{it}}` 指代它；多个参数却不用 `@V` 会导致模板里取不到值。

## 和 Spring Boot 的集成方式

除了手写 `@Bean`，LangChain4j 提供 Spring Boot starter（`langchain4j-spring-boot-starter` 系列，配合具体模型 starter），可以用 `@AiService` 注解在接口上让框架扫描并自动装配模型、工具、记忆与检索。两种方式的取舍：

- **手写 `@Bean`**：依赖少、行为透明，适合已有 Spring Boot 4 项目（LangChain4j 的 Boot starter 版本对 Boot 4 的支持要以你所用版本为准）。
- **`@AiService` 扫描**：接口多时省样板代码，但接口与配置的对应关系不如显式 Bean 直观，排查时看自动配置报告。

无论哪种，AiService 的 Bean 都是线程安全的（模型对象无状态、记忆按对象 ID 分离），可以做单例。

## 工具调用与错误兜底

LangChain4j 的 AiServices 同样会自动执行工具循环，不需要你写循环代码。几个边界要知道：

- **模型编造不存在的工具名**：框架默认把「工具不存在」作为错误信息回填给模型让它重试，而不是抛异常中断；你也可以通过 `hallucinatedToolNameStrategy` 自定义提示。
- **工具抛异常**：框架把异常信息作为工具结果回传，模型据此继续；所以工具的异常信息要写成人能看懂的业务话术（与 Spring AI 篇一致）。
- **工具循环上限**：不要假设框架会无限循环；生产要在提示与业务层都设好上限与幂等，写操作走待确认流程。
- **记忆 ID 与安全**：`@MemoryId` 的值必须由服务端生成并校验归属；不要让模型或前端直接传 `memoryId` 来读取别人的会话。

## 怎么测试

三层测试策略与 Spring AI 篇一致：

1. **工具方法单测**：`OrderTools` 直接 `new`，测参数校验、归属校验、幂等。
2. **接口契约测试**：MockMvc 打 Controller，验证鉴权、入参校验、错误码；AiService 用 `@MockitoBean` 替身。
3. **模型侧集成测试**：用 WireMock 模拟 OpenAI 兼容端点，验证 `AiServices` 真的把 SystemMessage、工具定义、历史消息发出去。把 `baseUrl` 指向 `http://localhost:${wiremock.port}`，stub `/v1/chat/completions` 返回带 `tool_calls` 的第一轮响应与最终文本的第二轮响应，断言工具被调用过。
4. **评测**：黄金集跑分类/抽取的准确率与拒答率，见 06 板块。

## 常见坑点与排查

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `{{today}}` 原样出现在回答里 | 没加 `@V("today")` 或参数名不一致 | 模板变量与 `@V` 一一对应 |
| 工具没被调用 | `@Tool` 描述没写何时用，或忘记 `.tools(...)` | 补描述；确认装配 |
| 每次请求记忆都丢 | `chatMemoryProvider` 每次 new 一个内存记忆 | 用持久化仓库或按 ID 缓存 |
| 用户 A 看到 B 的历史 | 用了前端传入的 memoryId | memoryId 由服务端签发并校验 |
| 启动时找不到模型 Bean | 只引了 `langchain4j` 没引 `langchain4j-open-ai` | 引对应模型模块 |
| 流式没有任何输出 | 没调用 `TokenStream.start()` | 调用 `start()` 开始消费 |

## 练习

1. 把 `SupportAssistant` 补全为带工具 + 记忆 + 检索的完整示例，并跑通一条「查订单 + 查退款政策」的多轮对话。
2. 用 `Result<String>` 返回，打印每轮的 token 用量与结束原因。
3. 写一个 WireMock 集成测试，验证工具调用时请求体里包含 `tools` 字段且第二轮请求包含工具结果消息。
4. 把 `chatMemoryProvider` 换成持久化仓库，重启应用后验证历史仍在。

## 小结

`AiServices` 把 Agent 变回接口：系统提示、用户消息、工具、记忆、检索、流式输出都在注解与 builder 里声明。适合业务边界清晰、希望少写样板代码的场景；复杂循环与多 Agent 编排交给后面的 AgentScope。下一篇看 LangChain4j 的 RAG 组件和 Agentic 编排能力。