# 03 流式输出与 SSE 接口

> 一句话定位：把模型的「一个字一个字往外蹦」稳定送到浏览器，并处理好取消、心跳和超时。

![图 2-3 流式输出从模型到浏览器](../assets/figures/fig-2-3.webp)

## 学完这一篇，你应该能做到

- 说清楚一次流式调用从模型服务到浏览器的完整链路：SSE 协议、Spring AI 的 `Flux`、Spring MVC 的 `SseEmitter` 或 WebFlux 的 `ServerSentEvent`。
- 写出一个生产可用的流式接口：工具事件、心跳、超时、客户端断开后释放上游。
- 为前后端定义一份稳定的事件协议，知道哪些字段绝不能只靠字符串拼接。
- 正确处理代理缓冲、Nginx、Tomcat 异步超时、负载均衡等「本地好好的，上线就不流了」的问题。
- 测试流式接口，并知道在流式场景下哪些能力（结构化校验、部分 Advisor）不可用。

## 为什么需要它：首字延迟就是体验

同步调用下，用户问一个问题要盯着转圈 8–15 秒，感觉像卡死。流式输出把「首字延迟」从「整段生成完」降到「第一个 token 到达」，通常 1 秒以内；用户能立刻看到回答开始出现，主观等待时间大幅缩短。

对 Agent 还有第二个价值：**让用户看到 Agent 在做什么**。调用工具通常要几百毫秒到几秒，如果不推事件，用户只会看到回答停住不动；推一个 `tool_start`（「正在查询订单…」）和 `tool_end`，体验完全不同。

第三个价值是工程上的：**可以在客户端断开时及时取消上游**，避免用户关掉页面后模型还在生成、还在烧 token。

## 核心原理：三层流

```
模型服务（SSE chunk 流）
   │  HTTP chunked / SSE
   ▼
Spring AI：ChatClient.stream() → Flux<String> 或 Flux<ChatResponse>
   │  响应式流：subscribe / cancel / 背压
   ▼
Spring MVC：SseEmitter（把每个元素写成 text/event-stream）
   或 WebFlux：Flux<ServerSentEvent<T>>
   │
   ▼
浏览器：EventSource（仅 GET）或 fetch + ReadableStream（支持 POST、可带请求头）
```

几个关键点：

- Spring AI 的 `.stream()` 返回 `Flux<String>`（内容增量）；用 `.stream().chatResponse()` 可以拿到每个片段的 `ChatResponse`，里面带工具调用信息、用量（部分厂商在最后一个 chunk 才给用量）。
- `SseEmitter` 是 Spring MVC 的异步返回值：Controller 方法立即返回一个 emitter，实际写入发生在其它线程（通常是 Reactor 的线程或你指定的线程池）。
- `SseEmitter` 有超时（构造参数毫秒数），超时后会触发 `onTimeout`；Spring MVC 还有全局 `spring.mvc.async.request-timeout`，两者取较小值生效。
- 模型服务侧返回的是 `data: {...}` 片段，Spring AI 负责解析并拼成文本增量，**不要自己再解析一遍原始 SSE**。

## 一个最小可用的流式接口

```java
@RestController
@RequestMapping("/api/chat")
public class ChatController {

    private final ChatClient chatClient;

    public ChatController(ChatClient chatClient) { this.chatClient = chatClient; }

    @GetMapping(value = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public SseEmitter stream(@RequestParam String q) {
        SseEmitter emitter = new SseEmitter(60_000L);
        StringBuilder full = new StringBuilder();

        Disposable sub = chatClient.prompt()
            .user(q)
            .stream()
            .content()
            .subscribe(
                delta -> {
                    full.append(delta);
                    send(emitter, "delta", delta);
                },
                err -> {
                    log.warn("stream error", err);
                    send(emitter, "error", Map.of("code", "MODEL_ERROR", "message", "模型服务异常，请重试"));
                    emitter.completeWithError(err);
                },
                () -> {
                    send(emitter, "done", Map.of("message", full.toString()));
                    emitter.complete();
                });

        emitter.onCompletion(sub::dispose);
        emitter.onTimeout(() -> { sub.dispose(); emitter.complete(); });
        emitter.onError(e -> sub.dispose());
        return emitter;
    }

    private void send(SseEmitter emitter, String event, Object data) {
        try {
            emitter.send(SseEmitter.event().name(event).data(data));
        } catch (IOException e) {
            // 客户端断开：抛出让上层取消上游，这里不重复 complete
            throw new UncheckedIOException(e);
        }
    }
}
```

这段代码能跑，但离生产还差四件事：**工具事件、心跳、客户端断开时的资源释放、完整的结束/错误语义**。下面逐个补。

## 事件协议：前后端只认一张表

不要每次临时发明事件名。在项目开始就固定一张表，后面加工具进度、引用来源都往里扩：

| 事件名 | data 示例 | 说明 |
| --- | --- | --- |
| `delta` | 文本片段（纯字符串） | 增量内容，前端追加渲染 |
| `tool_start` | `{"tool":"queryOrder","label":"正在查询订单"}` | Agent 开始调用工具，前端显示进度 |
| `tool_end` | `{"tool":"queryOrder","ok":true,"ms":120}` | 工具结束，不携带结果原文 |
| `done` | `{"messageId":"m_01","usage":{"prompt":812,"completion":96}}` | 正常结束，前端据此停止 loading、展示用量 |
| `error` | `{"code":"MODEL_TIMEOUT","message":"模型服务超时，请重试"}` | 结构化错误，前端给可读提示 |

约定两条规则：

1. **`done` 和 `error` 互斥且必居其一**。前端根据是否收到 `done` 判断是正常结束还是断流；断流（既没有 done 也没有 error）说明连接被中间层掐了，应提示用户重试。
2. **错误信息不把异常堆栈透给前端**。`code` 给前端做分支，`message` 是给用户看的中文提示，详细堆栈只进日志。

## 带心跳、取消与工具事件的版本

```java
@GetMapping(value = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public SseEmitter stream(@RequestParam String q, HttpServletResponse response) {
    response.setHeader("X-Accel-Buffering", "no");          // 关闭 Nginx 对 SSE 的缓冲
    response.setHeader("Cache-Control", "no-cache");
    SseEmitter emitter = new SseEmitter(120_000L);

    AtomicReference<Disposable> upstream = new AtomicReference<>();
    AtomicBoolean finished = new AtomicBoolean(false);

    // 心跳：每 15 秒发一条 SSE 注释帧，保活中间网关与浏览器连接
    ScheduledExecutorService heartbeat = Executors.newSingleThreadScheduledExecutor();
    heartbeat.scheduleAtFixedRate(() -> {
        if (!finished.get()) {
            try { emitter.send(SseEmitter.event().comment("ping")); } catch (Exception ignored) {}
        }
    }, 15, 15, TimeUnit.SECONDS);

    upstream.set(chatClient.prompt()
        .user(q)
        .stream()
        .chatResponse()
        .subscribe(
            resp -> {
                var out = resp.getResult().getOutput();
                if (out.getText() != null && !out.getText().isEmpty()) {
                    send(emitter, "delta", out.getText());
                }
                // 工具调用信息可能出现在 chunk 的 toolCalls 里（按模型差异处理）
                if (!out.getToolCalls().isEmpty()) {
                    out.getToolCalls().forEach(tc ->
                        send(emitter, "tool_start", Map.of("tool", tc.name())));
                }
                Usage u = resp.getMetadata() != null ? resp.getMetadata().getUsage() : null;
                if (u != null) lastUsage.set(u);
            },
            err -> {
                finished.set(true);
                heartbeat.shutdownNow();
                log.warn("stream error", err);
                send(emitter, "error", Map.of("code", "MODEL_ERROR", "message", "模型服务异常，请重试"));
                emitter.completeWithError(err);
            },
            () -> {
                finished.set(true);
                heartbeat.shutdownNow();
                send(emitter, "done", Map.of("usage", toMap(lastUsage.get())));
                emitter.complete();
            }
        ));

    Runnable cleanup = () -> {
        finished.set(true);
        heartbeat.shutdownNow();
        Disposable d = upstream.get();
        if (d != null && !d.isDisposed()) d.dispose();
    };
    emitter.onCompletion(cleanup);
    emitter.onTimeout(() -> { cleanup.run(); emitter.complete(); });
    emitter.onError(e -> cleanup.run());
    return emitter;
}
```

要点解释：

- **心跳与业务订阅分开管理**。心跳用注释帧（`:` 开头），浏览器 `EventSource` 会忽略它，但代理和浏览器连接不会因空闲被断开。
- **三种结束路径都要清理**：正常完成、超时、错误、客户端断开，都必须 `dispose()` 上游。漏了会导致用户关页面后模型继续生成，按 token 计费。
- **`onCompletion` 在客户端断开时也会触发**（Servlet 容器检测到连接关闭后 complete），这是取消上游的主要入口。
- **线程**：`subscribe` 默认在 Reactor 线程上执行回调，`SseEmitter.send` 本身是线程安全的；不要在回调里做阻塞操作（数据库写、发短信），需要的话放独立线程池，避免拖慢 token 推送。
- **累积完整回答**：正常结束或客户端断开前需要落库的话，用一个 `StringBuilder` 累积增量，在 `done` 与 `cleanup` 中处理（注意并发与只落一次）。

## WebFlux 版本：直接返回 `Flux<ServerSentEvent>`

如果项目本来就是 WebFlux，不需要 `SseEmitter`：

```java
@GetMapping(value = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<ServerSentEvent<Object>> stream(@RequestParam String q) {
    Flux<ServerSentEvent<Object>> deltas = chatClient.prompt().user(q).stream().content()
        .map(t -> ServerSentEvent.builder().event("delta").data((Object) t).build());

    Flux<ServerSentEvent<Object>> done = Flux.just(
        ServerSentEvent.builder().event("done").data((Object) Map.of("ok", true)).build());

    return deltas.concatWith(done)
        .onErrorResume(e -> Flux.just(ServerSentEvent.builder().event("error")
            .data((Object) Map.of("code", "MODEL_ERROR", "message", "模型服务异常")).build()))
        .timeout(Duration.ofSeconds(90));
}
```

WebFlux 的好处是浏览器断开时 `Flux` 自动收到 cancel 信号，上游（Spring AI 的 `Flux`）随之取消，不需要自己管 `Disposable`。代价是整条链路都要是响应式的，不要在 `map` 里做阻塞 JDBC 操作（可以用 `publishOn(Schedulers.boundedElastic())` 包一层）。

## 超时、断流与代理：本地好好的，上线就不流了

这是流式接口最常见的线上问题，几乎都是中间层造成的：

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 本地逐字出现，上线后一次性出现 | Nginx / 网关开启了响应缓冲 | 加 `X-Accel-Buffering: no`；Nginx 配 `proxy_buffering off`；检查 gzip 是否压缩 SSE |
| 30 秒 / 60 秒左右断开 | 网关 idle timeout 或 Tomcat 异步超时 | 心跳保活（15s）；调大网关超时与 `spring.mvc.async.request-timeout`；`SseEmitter` 超时略大于业务最长耗时 |
| 浏览器收到乱码或空事件 | 字符集或 `data` 里含换行 | 显式 `text/event-stream;charset=UTF-8`；多行文本用 JSON 序列化后作为 data |
| 断网后 `EventSource` 自动重连导致重复回答 | 用了 GET + EventSource 且服务端没有幂等处理 | 至少给请求带 `requestId`，服务端按 `requestId` 去重；或改用 fetch + POST 自己控制重连 |
| 客户端断开后还在扣费 | 没有 `dispose` 上游 | 在 `onCompletion` / `onError` / `onTimeout` 统一清理 |
| 页面卡住不结束也不报错 | 后端发生异常但流没有发 error 事件也没有关闭 | 在 `onError` 分支发 `error` 事件并 `complete`；前端加超时兜底 |

`EventSource` 只能发 GET，不能带自定义请求头和认证令牌；生产更常用 `fetch` 加 `ReadableStream` 读 `text/event-stream`。前后端协议固定为「`event:` + `data:` + 空行」三段，前端按 `\n\n` 切帧解析即可。

## 工具调用时的流式事件

工具调用在 Spring AI 2.0 里由 `ToolCallingAdvisor` 自动跑循环，流式场景下，**工具执行期间模型可能没有文本增量**，用户看到的是停顿。要让前端有反馈，有两种做法：

1. **从 `ChatResponse` 里读工具调用信息**：每个 chunk 的 `output.toolCalls()` 非空时推 `tool_start`。工具返回后进入下一轮模型调用，继续推 `delta`。缺点是拿不到「工具结束」的明确信号，前端只能等下一个 delta。
2. **自定义 Advisor 或手写循环**：在 `advisor` 里或自己接管循环时，工具执行前后各发一个事件。这需要对流式 `StreamAdvisor` 或手写循环有控制权（见 02 板块）。

无论哪种，**前端展示的工具名要是用户能懂的中文**。推荐维护一张映射表：`queryOrder → 正在查询订单`、`checkRefund → 正在判断退款条件`，由前端根据 `tool` 字段映射，而不是把方法名直接给用户看。

## 在 AgentScope 里把事件转成 SSE

AgentScope Java 的 `streamEvents` 给出了结构化事件（文本增量、工具开始、思考块等），比 Spring AI 的纯文本增量更容易直接转 SSE：

```java
agent.streamEvents(new UserMessage(q), ctx).subscribe(
    e -> {
        switch (e.getType()) {
            case TEXT_BLOCK_DELTA -> send(emitter, "delta", ((TextBlockDeltaEvent) e).getDelta());
            case TOOL_CALL_START -> send(emitter, "tool_start",
                Map.of("tool", ((ToolCallStartEvent) e).getToolCallName()));
            default -> { /* 其它事件按需扩展协议 */ }
        }
    },
    err -> { send(emitter, "error", Map.of("code", "AGENT_ERROR")); emitter.completeWithError(err); },
    () -> { send(emitter, "done", Map.of()); emitter.complete(); }
);
```

事件名和 `data` 格式与 Spring AI 版本保持完全一致，前端就不需要为不同 Agent 写两套解析。

## 流式场景下的能力边界

- **结构化输出校验 (`validateSchema()`) 不支持流式**：校验需要完整响应。需要结构化结果时用同步 `.call()`，或者流式结束后在服务端一次性解析，不能边流边校验。
- **前端解析 JSON 增量**：如果让模型流式输出 JSON，不要用 `JSON.parse` 实时解析半截文本；要么等流结束再解析，要么用支持流式的增量解析器。
- **`content()` 可能为空**：模型只调用工具时该轮没有文本；把「空增量」过滤掉，不要让前端渲染出空事件。

## 怎么测试流式接口

WebFlux 项目：

```java
@Test
void streamsDeltasThenDone() {
    client.get().uri("/api/chat/stream?q=hi")
        .exchange()
        .expectStatus().isOk()
        .expectHeader().contentTypeCompatibleWith(MediaType.TEXT_EVENT_STREAM)
        .returnResult(String.class)
        .getResponseBody()
        .collectList()
        .block();
}
```

Spring MVC 用 `WebTestClient` 绑定随机端口同样可以；或者用 `curl -N` 手工验证：

```bash
curl -N -s "http://localhost:8080/api/chat/stream?q=介绍一下虚拟线程"
```

`-N` 禁用 curl 缓冲，能实时看到 `event: delta` 帧。再验证「客户端断开后上游被取消」：在服务端打日志或指标记录 `dispose` 次数，断开 curl 后观察。

## 常见坑点与排查

- **用 `Flux<String>` 但忘了设 `produces = text/event-stream`**：Spring 可能按 JSON 返回，浏览器拿不到流。
- **在 `subscribe` 回调里写数据库**：阻塞 Reactor 线程，影响其它流的推送。放独立线程池或异步队列。
- **只处理了正常完成**：错误与超时路径没有 `complete`，连接一直挂着。
- **重复 complete**：客户端断开后回调里又调用 `completeWithError` 可能抛 `IllegalStateException`，用 `AtomicBoolean` 保证「结束」只发生一次。
- **心跳线程没关**：容器线程泄漏，重启时告警。用 `shutdownNow()` 并在所有结束路径调用。
- **把整个系统提示或工具结果通过 `tool_end` 发给前端**：既泄露内部信息，也让事件体过大；`tool_end` 只发状态和耗时。
- **用 EventSource 自动重连做「重试」**：会把一个用户问题重复回答多次；重试应由用户点击触发，并用 `requestId` 幂等。

## 小结

流式接口 = `Flux` + 三种基础事件（`delta`/`done`/`error`）+ 工具事件 + 心跳 + 取消 + 独立线程池。先把事件协议固定下来，再把清理路径和代理配置处理干净，最后用 `curl -N` 实测。下一篇进入 Agent 的另一半能力：让模型可以调用你的业务工具。