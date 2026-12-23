# 04 Spring Boot 集成与部署

> 一句话定位：把 ChatClient、工具、MCP 客户端、向量库和流式接口装配进一个可监控、可超时、可灰度、可回滚的 Spring Boot 服务。

![图 7-4 一个可上线的 Agent 服务分层](../assets/figures/fig-7-4.webp)

## 为什么需要它

示例代码里 `new` 一个 `ChatClient` 就能跑，生产系统里它要面对：配置分环境、密钥不落盘、上游超时、下游限流、长连接、JVM 内存、滚动发布、多副本共享状态。这一篇给出推荐的工程结构和上线检查清单。

## 推荐的分层结构

```
controller        HTTP / SSE 入口，鉴权、参数校验、生成 conversationId
    ↓
agent / service   编排：记忆、检索、工具调用、业务规则、评测埋点
    ↓
tools             @Tool / @McpTool 实现，权限校验与审计在这里
    ↓
clients           模型 ChatClient、MCP 客户端、向量库、业务 RPC
```

原则：**Controller 不写提示词，Tools 不写业务编排，Agent 层不直接碰 HTTP。** 这样未来把 Spring AI 换成别的框架，改动集中在一层。

## 配置与密钥

```yaml
spring:
  application:
    name: support-agent
  ai:
    openai:
      api-key: ${AI_API_KEY}
      base-url: ${AI_BASE_URL}
      chat:
        options:
          model: ${AI_MODEL:gpt-4o-mini}
          temperature: 0.2
    mcp:
      client:
        enabled: true
        name: support-agent
        request-timeout: 20s
        streamable-http:
          connections:
            order:
              url: ${ORDER_MCP_URL}
              endpoint: /mcp
  datasource:
    url: ${DB_URL}
    username: ${DB_USER}
    password: ${DB_PASSWORD}
```

- 密钥只从环境变量或配置中心注入，`.env`、`application-local.yml` 加入 `.gitignore`。
- 不同环境用 profile 区分模型与地址，禁止测试环境指向生产模型 key。
- 超时、重试次数、topK、阈值都做成配置项，方便灰度调参而不用重新发版。

## Bean 装配示例

```java
@Configuration
public class AgentConfig {

    @Bean
    ChatClient chatClient(ChatClient.Builder builder,
                          OrderTools orderTools,
                          SyncMcpToolCallbackProvider mcpTools,
                          ChatMemory chatMemory) {
        return builder
            .defaultSystem(SystemPrompts.SUPPORT)
            .defaultTools(orderTools, mcpTools)
            .defaultAdvisors(MessageChatMemoryAdvisor.builder(chatMemory).build())
            .build();
    }

    @Bean
    ChatClient triageClient(ChatClient.Builder builder) {
        return builder
            .defaultSystem("你是工单分诊器，只输出 JSON。")
            .defaultOptions(OpenAiChatOptions.builder()
                .model(System.getenv("AI_SMALL_MODEL"))
                .temperature(0)
                .build())
            .build();
    }
}
```

两个 `ChatClient` 一个主一个便宜：分类、改写走便宜的，复杂推理走主模型。工具与记忆只挂需要的地方，别每个都全挂。

## 超时、重试与熔断

模型和 MCP 都是外部依赖，必须当外部依赖对待：

| 项 | 建议 |
| --- | --- |
| 连接超时 | 5s 内 |
| 读取超时 | 普通调用 30–60s，流式单独设总时长 |
| 重试 | 仅对 429、5xx、超时重试；指数退避 + 抖动；最多 2 次 |
| 非幂等写操作 | 不自动重试，用幂等键去重 |
| 熔断降级 | 模型连续失败时返回预设兜底话术并转人工 |
| 线程隔离 | 模型调用与流式响应使用独立线程池，避免拖垮整个应用 |

```java
RetryRegistry.of(RetryConfig.custom()
    .maxAttempts(3)
    .waitDuration(Duration.ofMillis(800))
    .retryExceptions(ResourceAccessException.class, HttpServerErrorException.class)
    .ignoreExceptions(IllegalArgumentException.class)
    .build());
```

配合 Resilience4j 或 Spring Retry 都可；重要的是**只重试可重试的异常**，参数错误、内容校验失败重试没有意义。

## 多副本部署要处理的状态

| 状态 | 本地单机方案 | 集群方案 |
| --- | --- | --- |
| 会话记忆 | 内存 `ChatMemory` | JDBC / Redis 仓库 |
| 用户状态（AgentScope） | 本地 `AgentStateStore` | `RedisAgentStateStore` 或自定义 |
| Workspace / 记忆文件 | 本地目录 | 共享存储卷，或改用无状态模式 |
| 向量库 | 本地 PostgreSQL | 托管 PostgreSQL / 专用实例 |
| 限流与额度 | 本地计数器 | Redis 计数器 |
| 缓存 | 本地缓存 | Redis，key 带租户与版本 |

只有全部实例共享的状态才能水平扩展；任何依赖本地文件的功能在滚动发布时都会丢。

## 部署与容器

```dockerfile
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY target/support-agent.jar app.jar
ENV JAVA_OPTS="-XX:MaxRAMPercentage=70 -XX:+UseG1GC"
EXPOSE 8080
ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar app.jar"]
```

要点：

- 容器内存要留出堆外空间；`MaxRAMPercentage` 别设到 90%。
- 流式接口经过网关/Ingress 时：关闭响应缓冲、把空闲超时调到大于心跳间隔、开启 HTTP/2 或来支持 SSE。Nginx 需要 `proxy_buffering off;` 和合适的 `proxy_read_timeout`。
- 就绪探针检查：应用启动完成 + MCP 连接就绪（或明确允许降级启动）+ 数据库可达。
- 优雅停机：给流式请求留出完成时间（`server.shutdown=graceful`），并在收到停机信号时停止接收新会话。
- 预热：上线后先用评测集里的小样本打一遍，避免首个真实用户承担冷启动。

## 灰度与回滚

- 模型名、提示版本、检索阈值都配置化，灰度按租户或用户比例切换。
- 每次发布记录「提示版本 + 模型版本 + 评测报告」，出问题能定位到是哪次变更。
- 提示词和工具描述和代码一样走代码评审；线上紧急改提示要有审计。

## 上线检查清单

- [ ] 密钥来自环境变量 / 配置中心，仓库无明文
- [ ] 模型、MCP、数据库都设了连接与读取超时
- [ ] 只重试可重试异常，写工具幂等
- [ ] 记忆与 Agent 状态使用共享存储
- [ ] 向量检索强制租户过滤
- [ ] 写操作有人工确认或权限校验
- [ ] 流式接口心跳、取消、网关缓冲已处理
- [ ] 指标、追踪、日志已接入且已脱敏
- [ ] 评测门禁通过，安全类样本全过
- [ ] 预算告警与降级话术已配置
- [ ] 回滚方案：上一版镜像、上一版提示、上一版配置

## 常见坑点

- **把模型客户端做成原型 Bean 每次都新建**：连接与线程浪费，复用单例。
- **Tomcat 默认线程被流式请求占满**：高并发流式接口用 WebFlux，或至少把流式路径隔离到独立线程池 / 虚拟线程。
- **启动时强依赖全部 MCP 服务**：一台 MCP 挂了整个应用起不来。非关键 MCP 允许失败并在后续重连，应用层做降级。
- **忽略 GC 与堆外内存**：大上下文请求会放大内存占用，压测要覆盖长对话 + 大检索结果。
- **生产开 DEBUG 日志看提示**：既泄露数据又拖慢性能，临时排障用完即关。

## 优雅关闭与就绪探针

流式与 Agent 任务比普通接口耗时更长，关闭时要给在途请求留时间，同时阻止新流量：

```java
@Component
public class AgentLifecycle implements ApplicationListener<ContextClosedEvent> {

    private final AtomicBoolean shuttingDown = new AtomicBoolean(false);

    @Override
    public void onApplicationEvent(ContextClosedEvent event) {
        shuttingDown.set(true);   // 探针随即返回 503，K8s 停止转发
    }

    public boolean accepting() { return !shuttingDown.get(); }
}

@RestController
class HealthController {
    @GetMapping("/health/ready")
    Map<String, Object> ready(AgentLifecycle lc, ModelHealth model) {
        boolean ok = lc.accepting() && model.isUp();
        return Map.of("status", ok ? "UP" : "DOWN", "model", model.isUp());
    }
}
```

配套配置 `server.shutdown=graceful` 与 `spring.lifecycle.timeout-per-shutdown-phase=30s`，给在途 SSE 最多 30 秒收尾。

## 一个够用的 Dockerfile

```dockerfile
FROM eclipse-temurin:21-jre AS runtime
WORKDIR /app
COPY target/agent-service.jar app.jar
ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75 -XX:+UseG1GC"
EXPOSE 8080
USER 10001
ENTRYPOINT ["java","-jar","/app/app.jar"]
```

堆内存用 `MaxRAMPercentage` 而不是写死 `-Xmx`，容器调规格时不用改镜像；跑非 root 用户。

## Kubernetes 关键片段

```yaml
containers:
  - name: agent-service
    image: registry.internal/agent-service:1.4.0
    resources: { requests: { cpu: "500m", memory: "1Gi" }, limits: { memory: "2Gi" } }
    readinessProbe:
      httpGet: { path: /health/ready, port: 8080 }
      periodSeconds: 10
    livenessProbe:
      httpGet: { path: /health/live, port: 8080 }
      initialDelaySeconds: 30
    env:
      - name: SPRING_AI_OPENAI_API_KEY
        valueFrom: { secretKeyRef: { name: agent-secrets, key: api-key } }
    terminationGracePeriodSeconds: 45
```

`terminationGracePeriodSeconds` 要大于 `graceful` 超时，否则在途 SSE 会被直接杀掉。

## 灰度与回滚

模型调用无状态，灰度最简单：按用户 ID 或流量比例把一部分请求路由到新版本 Pod（网关上按 header / 权重切分）。关键是指标对比：新版本的错误率、首字延迟、工具调用成功率、单会话成本必须在可接受范围内再放量；发现异常把权重切回即可。提示词与模型版本也随镜像一起打标签（例如 `prompt-v12`、`model-qwen3-max`），否则出问题说不清是哪次变更引起的。

## 一个真实请求的完整代码路径

把分层落到代码，以「POST /api/support/ask」为例：

```java
// 1. Controller：只做 HTTP 契约
@RestController
@RequestMapping("/api/support")
@Validated
public class SupportController {
    private final SupportService service;
    public SupportController(SupportService service) { this.service = service; }

    @PostMapping("/ask")
    public AnswerResponse ask(@Valid @RequestBody AskRequest req,
                              @RequestHeader(value = "X-Request-Id", required = false) String requestId,
                              @AuthenticationPrincipal LoginUser user) {
        String convId = service.resolveConversation(user.id(), req.conversationId());
        String answer = service.ask(user, convId, req.question(), requestId);
        return new AnswerResponse(convId, answer);
    }
}

public record AskRequest(@NotBlank @Size(max = 2000) String question,
                         @Size(max = 64) String conversationId) {}
```

```java
// 2. Service：编排记忆、检索、工具、审计
@Service
public class SupportService {
    private final ChatClient chatClient;
    private final ConversationRepo conversations;
    public String ask(LoginUser user, String convId, String question, String requestId) {
        conversations.assertOwned(user.id(), convId);          // 会话归属校验
        if (requestId != null && !conversations.markRequestOnce(convId, requestId)) {
            return conversations.lastAnswer(convId);           // 幂等：重复提交返回上次结果
        }
        try (var ignored = MDC.putCloseable("traceId", Trace.current())) {
            MDC.put("convId", convId);
            String answer = chatClient.prompt()
                .user(question)
                .toolContext(Map.of("userId", user.id(), "tenantId", user.tenantId()))
                .advisors(a -> a.param(ChatMemory.CONVERSATION_ID, convId))
                .call()
                .content();
            conversations.saveAnswer(convId, requestId, answer);
            return answer;
        }
    }
}
```

```java
// 3. 统一异常：把上游错误翻译成 HTTP 语义，不泄漏堆栈
@RestControllerAdvice
class ApiExceptionHandler {
    @ExceptionHandler(IllegalArgumentException.class)
    ProblemDetail badRequest(IllegalArgumentException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, e.getMessage());
    }
    @ExceptionHandler(TimeoutException.class)
    ProblemDetail timeout(TimeoutException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.GATEWAY_TIMEOUT, "模型服务超时，请稍后重试");
    }
    @ExceptionHandler(Exception.class)
    ProblemDetail serverError(Exception e) {
        log.error("unhandled error", e);
        return ProblemDetail.forStatusAndDetail(HttpStatus.INTERNAL_SERVER_ERROR, "服务异常，请稍后重试");
    }
}
```

这条路径里有四个值得抄的细节：

- **会话归属校验**在 Service 层做，而不是信前端传来的 `conversationId`。
- **请求幂等**：前端重试同一个 `X-Request-Id` 不会重复调模型、重复扣费、重复创建工单。
- **MDC 贯穿**：`traceId` + `convId` 让日志、指标、审计能串起来；`putCloseable` 保证清理，避免线程池复用导致串号。
- **异常翻译**：模型超时是 504（可重试），参数问题是 400，未知错误 500 且只给通用提示。

## 超时、限流与熔断的具体实现

先配置 HTTP 客户端超时。Spring AI 的 OpenAI starter 使用 Spring 的 `RestClient` / `WebClient`，通过定制 Builder 设置超时即可（按你的 Boot 版本选择可用的定制入口）：

```java
@Bean
RestClientCustomizer aiHttpTimeout() {
    return builder -> {
        var settings = ClientHttpRequestFactorySettings.defaults()
            .withConnectTimeout(Duration.ofSeconds(3))
            .withReadTimeout(Duration.ofSeconds(45));
        builder.requestFactory(ClientHttpRequestFactories.get(settings));
    };
}
```

流式请求的读超时含义不同：连接建立后每个 chunk 都可能在读超时内到达，但整体可能运行很久。因此流式接口要额外用 `.timeout(Duration.ofSeconds(90))` 控制整条流的总时长，并在网关侧设置对应的空闲超时。

熔断与舱壁用 Resilience4j：

```java
@Bean
CircuitBreaker modelCircuitBreaker() {
    return CircuitBreaker.of("chatModel", CircuitBreakerConfig.custom()
        .slidingWindowSize(20)
        .failureRateThreshold(50)          // 20 次里一半失败就打开
        .waitDurationInOpenState(Duration.ofSeconds(30))
        .permittedNumberOfCallsInHalfOpenState(3)
        .build());
}

public String askWithBreaker(String question) {
    return modelCircuitBreaker.tryAcquirePermission()
        ? modelCircuitBreaker.executeSupplier(() -> chatClient.prompt().user(question).call().content())
        : "当前咨询人数较多，请稍后再试，或回复「转人工」。";
}
```

舱壁隔离：模型调用、MCP 调用、检索各自用独立的线程池（虚拟线程也建议按用途分组并设并发上限），避免一个慢下游把 Tomcat 线程全部占满。给线程池指标（活跃线程、队列长度、拒绝数）配告警。

关于重试：**只重试可重试错误**（429、5xx、连接超时），并加指数退避与抖动；400/401/403、内容拦截、工具业务错误不重试。写操作工具的重试必须配合幂等键，否则一次超时可能产生两笔退款。

## 多环境的配置组织

| 配置 | 放哪 | 注意 |
| --- | --- | --- |
| 模型名、温度、超时、开关 | 配置中心 / `application-<profile>.yml` | 支持灰度调参，不必发版 |
| API Key、数据库密码 | K8s Secret / Vault / 环境变量 | 不进 Git，不进镜像，不进日志 |
| 系统提示、工具白名单 | 代码仓库（评审）或配置中心（带版本） | 变更要走评测，不能随意热改 |
| 业务参数（topK、阈值、预算） | 配置中心 | 每项有默认值与合法范围，启动时校验 |

配置项多了以后建议用 `@ConfigurationProperties` + `@Validated` 把一组参数绑定成一个对象，启动时校验范围（例如 `topK` 1–50、`timeout` 1–120 秒），不要让错误配置等到运行时才暴露。

## 小结

上线 = 清晰分层 + 配置化 + 把模型与 MCP 当外部依赖治理 + 共享状态 + 网关适配 + 可回滚。下一篇用一个完整项目把这些串起来。