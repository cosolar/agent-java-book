# 06 MCP 生产实践：鉴权、多服务治理与排错

> 一句话定位：一台 MCP 服务连上是第一步，能安全地被多个客户端复用、能被观测、出问题能定位，才算上线。

![图 3-6 把 MCP 放进生产要过的五道关](../assets/figures/fig-3-6.webp)

## 为什么需要它

开发时连一台本地 MCP 服务、跑通 `queryOrder` 就够了。到了生产，MCP 会暴露出分布式系统的全部老问题：谁可以调、凭据怎么传、多台服务怎么管、一台慢了会不会拖垮整个 Agent、工具列表变了怎么知道、工具返回被篡改怎么发现。

## 鉴权：分清三种身份

| 身份 | 是什么 | 在哪里校验 |
| --- | --- | --- |
| 终端用户 | 正在使用 AI 应用的人 | 在你的 Java 应用入口校验（登录态） |
| 调用方应用（MCP Client） | 你的服务或别的 AI 应用 | 在 MCP 服务端 / 网关校验（令牌） |
| MCP 服务本身 | 订单适配器等 | 配置在服务端的凭据与角色 |

**终端用户身份不要直接透传给 MCP 服务端**。模型生成工具参数时可能被诱导修改用户标识，服务端也无法验证。正确链路是：用户身份在你的应用层解析成业务校验，MCP 服务端只认「调用方应用」的令牌，并在必要时接收由你签名的、不透明的作用域或授权决策。

### 远程 MCP 的 OAuth 2.1

规范把 MCP 服务端定位为 OAuth 2.1 资源服务器：

- 服务端通过受保护的资源元数据（RFC 9728）告诉客户端自己的授权服务器地址；
- 客户端按授权码流程拿到访问令牌，令牌的**受众必须绑定到这一台 MCP 服务端**——A 服务的令牌不能拿去调 B 服务；
- 客户端注册推荐使用 Client ID Metadata Documents（CIMD），动态客户端注册（RFC 7591）已被标记为弃用，仅为兼容保留；
- 服务端必须校验 `iss` 参数（RFC 9207），客户端也必须校验授权响应里的 `iss` 与记录一致。

对桌面型客户端（用户本机的 AI 工具）这是标准做法；企业内部服务间调用通常简化：

- 网关签发短时效的服务令牌（JWT 或 mTLS），只授予调用方所需的工具范围；
- 令牌里带调用方应用 ID、租户、允许的工具列表，MCP 服务端在每次 `tools/call` 时校验；
- 工具列表全局一致，是否可调用在执行时按令牌判断，无权限返回 `isError = true` 的明确原因。

### 内部 MCP 服务的安全底线

- 只走内网或服务网格；需要公网暴露时前面必须有网关做鉴权与限流。
- 每个环境独立凭据；开发环境的令牌不能调生产工具。
- 绝不把用户输入的 URL、收件人、SQL 直接当工具参数去执行（出站白名单、参数化查询）。
- 工具清单纳入资产台账：谁维护、暴露了哪些工具、权限范围、最近变更时间。

## 多服务治理

一个 Agent 连三到五台 MCP 服务后，问题从「能不能用」变成「怎么不乱」：

### 工具命名与冲突

- 远程 MCP 之间重名由客户端前缀生成器处理；**本地 `@Tool` 与远程 MCP 工具重名不会自动改**，自己改名或用 `McpToolFilter` 过滤。
- 建议给工具建立全局命名约定：`<领域>_<动作>`，例如 `order_query`、`ticket_add_note`，并在代码评审里检查。

### 只暴露需要的

```java
@Bean
McpToolFilter allowListFilter() {
    Set<String> allowed = Set.of("queryOrder", "checkRefund");
    return (serverName, tool) -> allowed.contains(tool.name());
}
```

不可信或实验性的 MCP 服务一律先过白名单；工具的 `description` 和 `inputSchema` 要复核，防止「工具投毒」——描述里夹带指令诱导模型调用危险操作。

### 超时、隔离与降级

| 配置 | 建议 | 原因 |
| --- | --- | --- |
| 连接超时 | 3–5s | 启动时一台服务挂住不能拖死全部 |
| 单次请求超时 | 10–30s，按工具区分 | 长查询 vs 简单查询不要共用一刀切 |
| 非关键 MCP 服务 | 启动允许失败，后续重连 | 关键服务不可用时降级到无此工具的提示 |
| 熔断 | 单工具连续失败 N 次熔断一段时间 | 防止每一轮工具调用都卡在坏下游上 |
| 并发上限 | 按服务端限制 | 单个 MCP 服务被打满会拖慢整个 Agent |

### 缓存与订阅

2026-07-28 修订的结果带 `ttlMs`（新鲜度提示）和 `cacheScope`（`public` / `private`，决定共享中间层能否缓存）。客户端应当：

- 在 `ttlMs` 内复用工具列表等结果，减少 `tools/list` 轮询；
- 对 `private` 结果不放进共享缓存，避免跨用户泄露；
- 需要感知工具列表变化时用 `subscriptions/listen` 订阅 `toolsListChanged` 等事件，而不是死循环轮询。

## 可观测性

MCP 规范在 `_meta` 里约定了 OpenTelemetry 上下文传播的键（`traceparent`、`tracestate`、`baggage`）。实践上：

- 在客户端调用侧为每次 `tools/call` 打一条 span，记录服务名、工具名、耗时、结果大小、`isError`；
- 跨进程的 trace 通过 `_meta` 传递，MCP 服务端创建子 span，看到端到端耗时；
- 日志记录工具名、参数摘要（脱敏）、成功与否、错误码，不记录完整敏感返回值；
- 指标按服务名和工具名聚合：调用量、错误率、p95 延迟、结果超时次数。

## 测试与排错

### 上线前

1. **用 MCP Inspector 或官方调试工具**分别以 stdio 和 Streamable HTTP 连一次服务端，确认 `tools/list`、`resources/list`、`prompts/list` 与预期一致。
2. **只读工具的契约测试**：对每台服务端的核心只读工具准备固定输入，断言返回结构和关键字段。
3. **错误路径测试**：不存在的订单号、无权限令牌、错误参数、超长参数，确认都能得到 `isError = true` 且信息清晰。
4. **版本协商测试**：客户端与服务端各自支持的协议版本不一致时看到明确错误，而不是挂起。

### 常见故障对照

| 现象 | 多半原因 | 处理 |
| --- | --- | --- |
| 客户端启动卡住 | 某台 MCP 服务不可达、超时过长 | 连接超时设短；非关键服务允许失败并降级 |
| `tools/list` 为空 | 注解没扫描到、过滤过严、服务端能力没声明 `tools` | 看服务端注册日志；检查能力声明；检查过滤器 |
| 工具调用返回协议错误 | 请求头缺 `Mcp-Method` / `Mcp-Name`、协议版本不匹配 | 升级 SDK；抓包核对请求头与 `_meta` |
| 多副本下偶发失败 | 服务端仍依赖会话状态、负载均衡无粘性 | 改无状态设计：跨调用状态用显式句柄传参 |
| 工具结果被模型忽略 | 返回内容太长被截断、`isError` 标成 false、文本没有关键信息 | 返回精简可读文本 + `structuredContent`；错误正确标记 |
| 同一工具反复调用 | 结果为空或异常信息不明确，模型不知道失败 | 明确错误原因；客户端设轮次上限 |
| 工具描述可疑 | 第三方 MCP 服务被篡改或工具投毒 | 白名单 + 描述变更检测（记录工具列表哈希，变化告警） |

## 安全清单

- [ ] MCP 服务只内网可达，或公网前有鉴权网关
- [ ] 令牌受众绑定到具体服务端，不跨服务复用
- [ ] 终端用户身份不经模型透传，权限在应用层和工具层双重校验
- [ ] 只暴露最小工具集，写工具带 `destructiveHint` 或走人工确认
- [ ] 工具清单与描述纳入版本管理，变更告警
- [ ] 参数校验、出站白名单、错误信息不含内部细节
- [ ] 调用与结果有审计日志，支持按用户、工具、时间检索
- [ ] 工具列表与返回内容在进入模型前被当作不可信数据处理

## 一份多 MCP 服务的参考配置

```yaml
spring:
  ai:
    mcp:
      client:
        enabled: true
        name: support-agent
        version: 1.0.0
        type: SYNC
        request-timeout: 20s
        toolcallback:
          enabled: true
        streamable-http:
          connections:
            order:
              url: ${ORDER_MCP_URL}
              endpoint: /mcp
            ticket:
              url: ${TICKET_MCP_URL}
              endpoint: /mcp
        stdio:
          connections:
            filesystem:
              command: mcp-server-filesystem
              args: ["--root", "/srv/agent-workspace"]
              env:
                LOG_LEVEL: warn
```

配套的治理 Bean：

```java
@Configuration
public class McpGovernanceConfig {

    /** 只放行白名单工具 */
    @Bean
    McpToolFilter mcpAllowList() {
        Set<String> allowed = Set.of("queryOrder", "checkRefund", "getTicket", "addTicketNote");
        return (serverName, tool) -> allowed.contains(tool.name());
    }

    /** 本地工具加领域前缀，避免与远程工具同名 */
    @Bean
    OrderToolAliases orderToolAliases() {
        return new OrderToolAliases();   // 方法名本身即工具名，改为 order_query 等
    }
}
```

配合 06 篇的清单：启动日志打印每个 MCP 服务连接成功与否和发现的工具数——这一行日志在排障时最值钱。

## 按调用方做工具级授权

如果一台 MCP 服务同时给多个调用方用，令牌里带允许的工具范围，服务端在执行时校验：

```java
@McpTool(description = "给工单追加内部备注")
public String addTicketNote(@McpToolParam(description = "工单号") String ticketId,
                            @McpToolParam(description = "备注内容") String note,
                            McpSyncServerExchange exchange) {
    Caller caller = callerFrom(exchange);   // 从请求头令牌解析，不信任参数
    if (!caller.hasScope("ticket:write")) {
        throw new McpError("无权限执行 addTicketNote，需要 ticket:write 范围");
    }
    ticketService.addNote(caller.tenantId(), ticketId, note);
    return "ok";
}
```

注意两个细节：一是身份从连接 / 请求上下文取，绝不从工具参数取；二是授权失败要返回明确错误，不要假装成功。

## Spring Security 资源服务器：把 OAuth 2.1 落到代码

企业内网 MCP 服务端用 JWT 作为访问令牌时，直接在 Spring Boot 里配置资源服务器，不依赖 MCP 传输层自己做鉴权：

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
</dependency>
```

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://auth.internal.example/realms/agent
          audiences:
            - order-mcp
```

```java
@Configuration
@EnableWebSecurity
public class McpSecurityConfig {

    @Bean
    SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .csrf(AbstractHttpConfigurer::disable)          // 纯 API，无 Cookie 会话；若用 Cookie 则不能关
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(a -> a
                .requestMatchers("/actuator/health").permitAll()
                .requestMatchers("/mcp").hasAuthority("SCOPE_mcp.tools")
                .anyRequest().denyAll())
            .oauth2ResourceServer(o -> o.jwt(jwt -> jwt
                .jwtAuthenticationConverter(scopeConverter())));
        return http.build();
    }

    private JwtAuthenticationConverter scopeConverter() {
        JwtAuthenticationConverter c = new JwtAuthenticationConverter();
        c.setJwtGrantedAuthoritiesConverter(jwt -> {
            List<String> scopes = jwt.getClaimAsStringList("scope");
            if (scopes == null) scopes = List.of();
            return scopes.stream().map(s -> new SimpleGrantedAuthority("SCOPE_" + s)).toList();
        });
        return c;
    }
}
```

校验清单与常见疏漏：

- **受众（aud）必须校验**：资源服务器应验证令牌的 `aud` 包含本服务标识，否则 A 服务的令牌能调 B 服务。Spring Security 的 `audiences` 属性或在 `JwtDecoder` 里加自定义 `OAuth2TokenValidator` 实现。
- **issuer 必须校验**：`issuer-uri` 配置会校验 `iss`，多租户授权服务器要处理多 issuer。
- **scope 细分到工具族**：`mcp.tools.read` 与 `mcp.tools.write` 分开，或在工具执行时按令牌里的 scopes 再判断一次（见上方的工具级授权）。
- **401 与 403 区分**：没有令牌或令牌过期返回 401 并带 `WWW-Authenticate` 提示授权服务器；令牌有效但 scope 不足返回 403。
- **不要用 Cookie 会话做 MCP 鉴权**：无状态协议下每个请求独立鉴权；关闭 CSRF 的前提是没有浏览器自动携带的 Cookie 凭据，如果浏览器直连服务端必须另行设计 CSRF 防护并校验 `Origin`。
- **审计主体从令牌取**：调用方应用 ID、租户来自校验过的 JWT claim，不从请求体或工具参数取。

如果前面有统一网关（Kong / APISIX / Spring Cloud Gateway），常见分工是：网关做 TLS、令牌校验、限流、按 `Mcp-Method` / `Mcp-Name` 做细粒度路由与审计；MCP 服务端只做工具级权限与业务归属校验。两层都校验不浪费——网关挡未授权流量，服务端防止内部绕过。

## 工具列表漂移与投毒监控

MCP 工具描述、Schema 是模型行为的输入，被篡改就等于给模型下了新指令。把契约纳管：

```java
@Component
public class McpContractMonitor {
    private final Map<String, String> baseline = new ConcurrentHashMap<>();  // server -> 工具清单哈希

    @Scheduled(fixedDelay = 10 * 60_000)
    public void check() {
        for (String server : clients.keySet()) {
            String current = hashOf(clients.get(server).listTools());
            String old = baseline.put(server, current);
            if (old != null && !old.equals(current)) {
                log.warn("MCP tool list changed server={} oldHash={} newHash={}", server, old, current);
                meter.counter("mcp.toollist.changed", "server", server).increment();
                // 变更需人工确认；未确认前可先用 McpToolFilter 只放行旧白名单
            }
        }
    }

    String hashOf(ToolListResult r) {
        String canonical = r.tools().stream()
            .sorted(Comparator.comparing(Tool::name))
            .map(t -> t.name() + "|" + t.description() + "|" + t.inputSchema())
            .collect(Collectors.joining("\n"));
        return DigestUtils.sha256Hex(canonical);
    }
}
```

基线哈希来自代码仓库里的审批文件（谁在什么变更单下改的），而不是第一次启动时自动记下来——否则第一次启动就把被投毒的工具当成合法基线。监控到变化时：告警、阻断自动放量、人工复核后更新基线。

## 超时与舱壁：别让一台慢 MCP 拖垮整个 Agent

- 每台 MCP 服务单独设置请求超时（`request-timeout` 或客户端级超时）；同一台服务内的慢工具由工具级超时再兜一层。
- 客户端连接池按服务隔离；一台服务慢不会占满所有连接。
- 熔断按服务维度：连续失败打开 30 秒，期间快速失败，主流程降级（例如不查物流只答政策），而不是等待每个请求都超时。
- 启动健康检查：非关键 MCP 失败只告警不阻断启动；关键 MCP 失败 fail-fast。配置上给每个连接标 `essential: true/false`。
- 重试只针对幂等的只读工具；写工具不自动重试，靠幂等键保证。

## 排错时的五个高频问题

| 现象 | 先查什么 | 常见根因 |
| --- | --- | --- |
| 401 / 403 | 令牌 `aud`、`exp`、scope；服务端 `issuer-uri` | 受众不对、令牌过期、网关没透传 Authorization |
| 工具列表不全 | 客户端发现的日志、`tools/list` 的 `nextCursor` 是否翻完 | 分页没取完；过滤条件太严；服务端按租户裁剪 |
| 工具超时 | 服务端耗时指标与 trace | 慢查询、下游超时、未设客户端超时导致线程堆积 |
| 工具返回正常但模型不用结果 | 工具输出长度、内容类型 | 返回了非文本不可读格式；结果太大被截断；模型没拿到下一轮 |
| 多副本偶发失败 | 是否依赖本地会话/内存 | 仍按旧协议假设有状态；用共享存储或去掉状态 |

## 小结

MCP 生产化围绕三件事：**身份**（三种身份分开、令牌绑定受众、权限在执行时校验）、**治理**（白名单、超时熔断、缓存订阅、命名规范）、**可观测**（trace 传播、按工具聚合指标、契约与错误路径测试）。把这些和前面 Spring AI 的启动器配置结合起来，注解写工具 + 治理配置管连接，是当前最省事的组合。