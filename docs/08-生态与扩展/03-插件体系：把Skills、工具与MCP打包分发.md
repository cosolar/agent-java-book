# 03 插件体系：把 Skills、工具与 MCP 打包分发

> 一句话定位：Skill 是一份能力说明，MCP 是一组动作，插件是把它们连同子 Agent、钩子、配置打成一个可安装、可版本化、可下架的整包。

![图 9-3 一个 Agent 插件的三个部分](../assets/figures/fig-9-3.webp)

## 为什么需要它

当团队里开始出现「装一下这个评审能力」「把发布流程的 skill 分享给别的组」，你会遇到和当年 npm、Maven 一样的问题：东西散落在聊天记录和共享盘里，版本对不上，装完不知道改了哪些文件，出问题回滚不了。

插件（Plugin）就是分发单元：一个有清单的目录，里面可以包含技能、命令、子 Agent、钩子、MCP 服务配置，安装一次全部就位。

## 主流宿主里的插件长什么样

以 Claude Code 为例，插件就是一个目录，清单可选，组件放默认位置即可加载：

```
my-plugin/
├── .claude-plugin/
│   └── plugin.json          # 清单：名称、版本、描述、作者
├── skills/                  # 技能：<name>/SKILL.md
│   └── code-reviewer/SKILL.md
├── commands/                # 斜杠命令（扁平 Markdown，新插件建议改用 skills/）
├── agents/                  # 子 Agent 定义（Markdown + frontmatter）
├── hooks/
│   └── hooks.json           # 事件钩子，如 PostToolUse
├── .mcp.json                # 随插件安装的 MCP 服务定义
├── .lsp.json                # 语言服务器配置
└── README.md
```

| 组件 | 位置 | 作用 |
| --- | --- | --- |
| 清单 | `.claude-plugin/plugin.json` | 插件元数据与配置，可选 |
| Skills | `skills/<name>/SKILL.md` | 按需加载的操作手册；安装后以 `/插件名:技能名` 命名空间隔离 |
| Commands | `commands/*.md` | 用户显式触发的命令 |
| Agents | `agents/*.md` | 可被委派的子 Agent |
| Hooks | `hooks/hooks.json` | 在工具调用前后等事件上自动执行脚本 |
| MCP servers | `.mcp.json` | 随插件提供的 MCP 服务 |
| LSP servers | `.lsp.json` | 代码智能 |

插件从市场安装后会被复制到本地缓存，组件统一生效；可以从一个 git 仓库或本地目录直接加载，不必先发布。对 Java 开发者重要的是这个**结构模型**，具体字段以宿主官方插件参考为准。

## 企业内部的插件该长什么样

不是所有人都在用 Claude Code 这类宿主；你的 Agent 平台（自研 Java 服务 + Spring AI / AgentScope）同样可以定义自己的插件模型。推荐一个最小可用的清单：

```yaml
# agent-plugin.yaml
apiVersion: agent.platform/v1
kind: Plugin
metadata:
  name: order-support
  version: 1.3.0
  owner: order-team
  description: 订单售后能力包：查单、判断退款条件、退款政策问答
spec:
  skills:
    - skills/refund-policy/
    - skills/order-troubleshooting/
  mcpServers:
    - name: order
      transport: streamable-http
      url: https://order-mcp.internal/mcp
      requiredScopes: [order:read]
    - name: ticket
      transport: streamable-http
      url: https://ticket-mcp.internal/mcp
      requiredScopes: [ticket:read, ticket:note]
  tools:
    # 进程内工具通过 Spring Bean 提供，由插件 starter 自动注册
    - bean: orderTools
  agents:
    - agents/refund-specialist.md
  config:
    - key: refund.maxAmountWithoutApproval
      default: "100"
      type: integer
  hooks:
    - event: beforeToolCall
      handler: com.example.order.AuditHook
```

### 三种实现形态，按你的栈选

| 形态 | 适用 | 做法 |
| --- | --- | --- |
| **Spring Boot Starter 插件** | Spring AI 主栈、工具是 Java 代码 | 一个 jar，`META-INF/spring/...AutoConfiguration.imports` 自动装配 `@Tool` Bean、Advisor、提示片段；配一份 `agent-plugin.yaml` 描述 skill 与 MCP 依赖 |
| **Skill + MCP 目录包** | 能力主要是提示词与远程服务 | 一个 git 仓库，含 `skills/` + `.mcp.json`；平台克隆后注册到 AgentScope `skillRepository` 和 MCP 客户端配置 |
| **容器化 MCP 服务** | 能力已有独立服务 | 服务打包容器部署，插件清单只登记地址、令牌范围与配套 skills |

一个 Spring AI 工具插件的最小骨架：

```java
// 插件 jar 内：自动装配工具与配置
@AutoConfiguration
@ConditionalOnProperty(prefix = "plugin.order-support", name = "enabled", havingValue = "true", matchIfMissing = true)
public class OrderSupportAutoConfiguration {

    @Bean
    OrderTools orderTools(OrderClient client, OrderSupportProperties props) {
        return new OrderTools(client, props);
    }

    @Bean
    ChatClientCustomizer orderSupportPrompt() {
        return builder -> builder.defaultSystem("""
            处理订单售后时，先查订单状态再判断条件。
            金额超过配置阈值时必须走人工确认。
            """);
    }
}
```

插件依赖宿主提供的 `OrderClient` 时，把它声明为 `@Bean` 条件依赖，宿主没提供就明确失败（`@ConditionalOnBean` + 启动检查），不要静默跳过。

## 安装、版本与治理

插件一旦能装，就需要和依赖管理一样对待：

| 问题 | 推荐做法 |
| --- | --- |
| 版本冲突 | 语义化版本；清单声明依赖的宿主 API 范围；同一能力只允许一个启用版本 |
| 来源可信 | 内部插件走审核仓库；清单与包签名；禁止从任意 URL 热加载 |
| 权限 | 清单声明的 MCP 地址、作用域、脚本执行申请最小权限，安装时展示给人确认 |
| 变更可见 | 记录每个插件启用的 skill 列表、工具列表哈希、MCP 工具列表哈希，变化时告警 |
| 回滚 | 插件按版本缓存，启用哪个版本是配置；出问题切回上一版 |
| 评测 | 插件发布前跑受影响的黄金集；上线后按插件维度统计错误率与成本 |
| 下架 | skill 与 MCP 工具下线要走废弃流程，先标弃用并保留一个版本周期 |

## 插件里的 Hook：最容易被忽视的风险点

钩子能在工具调用前后自动执行代码或脚本，能力很强，也是插件里最危险的部分：

- 只允许插件在自己进程内注册受控的 Java `Hook` 接口，不开放任意 shell；
- 钩子执行有时限、有错误隔离，钩子失败默认不阻断主流程（除非显式声明）；
- 钩子能看到的参数与结果要脱敏，不能借钩子把数据外传；
- 钩子的调用记录进审计日志。

## 一个完整例子：售后插件

```
order-support-plugin/
├── agent-plugin.yaml
├── skills/
│   ├── refund-policy/SKILL.md          # 退款政策问答流程，引用 references/
│   │   └── references/policy-v3.md
│   └── order-troubleshooting/SKILL.md  # 物流异常排查步骤
├── agents/
│   └── refund-specialist.md            # 专责退款的子 Agent 定义
└── src/main/java/com/example/order/
    ├── OrderTools.java                 # @Tool 本地工具
    ├── OrderSupportAutoConfiguration.java
    └── AuditHook.java                  # beforeToolCall 审计
```

安装后 Agent 得到：两个 skill 的索引、订单 MCP 工具、工单 MCP 工具、本地工具、退款子 Agent 与审计钩子。卸载或回滚只需要停用这一个插件。

## 常见坑点

- **把插件做成大杂烩**：一个插件塞进五六个领域，权限范围过大、回滚影响面大。按业务域拆。
- **清单声明与实际不符**：清单说只读，jar 里偷偷注册了写工具。安装前扫描实际注册的工具并与清单比对。
- **Skill 里写死其他插件的内部地址**：插件之间通过宿主能力发现，不硬编码。
- **钩子吞异常**：静默失败让排障无迹可寻，至少记日志和指标。
- **直接照搬宿主格式到自家平台**：`plugin.json` 是某个宿主的约定，自研平台应定义自己的清单，能兼容就兼容，不能兼容不要硬套。

## 插件的版本与依赖怎么管

一个插件依赖某个 MCP Server、某个版本的 JDK 和若干 Skill。把这些写进清单，加载时校验：

```yaml
name: refund-plugin
version: 1.3.0
compatibility:
  agentApi: ">=2.0,<3.0"
  jdk: ">=21"
requires:
  mcp:
    - name: order-mcp
      minVersion: 1.2.0
      optional: false
  skills:
    - refund-eligibility@^2
```

加载顺序：先按 `requires` 检查外部依赖是否就绪，缺失且非可选的插件进入「不可用」并在记录里写原因，而不是让 Agent 运行到一半才报错。

插件升级遵守语义化版本：修 Skill 文案是 patch，加工具或改流程是 minor，改工具名、删能力是 major；主版本变化要同时更新 Skill 里引用的工具名。

## 本地开发与测试闭环

插件开发最怕「装进去才发现触发不了」。推荐一个最小闭环：

```java
// 1. 加载：从目录读清单、校验、注册 Skill 与工具
PluginLoadResult r = pluginLoader.load(Path.of("plugins/refund-plugin"));
assertTrue(r.ok());

// 2. 触发测试：用若干用户原话断言选中了期望的 Skill
assertThat(selector.select("拆封了还能退吗")).contains("refund-eligibility");

// 3. 工具测试：直接调用插件注册的 ToolCallback，断言返回与错误信息
// 4. 端到端：用固定模型回放跑三条黄金用例，比对最终答案包含的条款编号
```

`pluginLoader` 可以从本地目录加载，不必先打包成 zip，改完 Skill 重新加载即可，迭代速度取决于这两步。

## 插件上线后的治理

- **权限**：插件在清单里声明它需要哪些 MCP 连接与令牌范围，安装时由管理员确认。
- **审计**：每次插件被调用记一笔（插件名、版本、触发技能、耗时、成功与否），统计使用率。
- **下架**：没人用的插件半年后归档；有安全问题的插件能在不重新发布 Agent 服务的情况下禁用。
- **隔离**：第三方插件与自研插件分开存放、分开审核，第三方插件的脚本默认不可执行，除非显式授权。

## Java 平台怎么落地：插件运行时设计

如果你们的 Agent 平台是自研 Java 服务，插件运行时不需要很重，但有几个点必须先想清楚。

### 1. 三种插件形态对应三种加载方式

| 插件内容 | 加载方式 | 隔离级别 |
| --- | --- | --- |
| Skills（Markdown + 脚本） | 复制到技能目录，注册进 SkillRegistry | 文件级；脚本需沙箱 |
| MCP 连接声明 | 解析清单，调用客户端连接管理器注册连接 | 进程 / 连接级 |
| Java 工具（JAR） | 独立 `URLClassLoader` 加载，实现 SPI 接口 | 类加载器级 |

第三种最复杂：如果插件 JAR 直接放进主应用的 classpath，依赖冲突几乎必然发生（插件 A 要 Jackson 2.15，主应用用 2.19）。要支持第三方 Java 插件，用 SPI + 独立类加载器：

```java
public interface AgentPlugin {
    PluginDescriptor descriptor();
    void onInstall(PluginContext ctx);     // 注册工具、技能、生命周期钩子
    void onUninstall(PluginContext ctx);   // 反向注册，释放资源
}

public record PluginDescriptor(String id, String version, String apiVersion,
                               List<String> requiresMcp, List<String> permissions) {}
```

```java
public final class PluginClassLoader extends URLClassLoader {
    public PluginClassLoader(Path jar, ClassLoader parent) throws MalformedURLException {
        super(new URL[]{jar.toUri().toURL()}, parent);
    }
    @Override
    protected Class<?> loadClass(String name, boolean resolve) throws ClassNotFoundException {
        // 平台 SPI 接口与 JDK 类走父加载器，保证类型一致；其余优先插件自身
        if (name.startsWith("java.") || name.startsWith("io.platform.agent.plugin.")) {
            return super.loadClass(name, resolve);
        }
        synchronized (getClassLoadingLock(name)) {
            Class<?> c = findLoadedClass(name);
            if (c == null) {
                try { c = findClass(name); }
                catch (ClassNotFoundException e) { c = super.loadClass(name, false); }
            }
            if (resolve) resolveClass(c);
            return c;
        }
    }
}
```

加载插件 JAR 时用 `ServiceLoader.load(AgentPlugin.class, pluginClassLoader)` 找到入口，校验 `apiVersion` 兼容后调用 `onInstall`。卸载时关闭类加载器并调用 `onUninstall`，否则 JAR 文件被占用无法删除、线程池与连接泄漏。

### 2. 安装流程：先校验，再落盘，最后生效

```
上传 / 拉取插件包（目录或 zip）
   ↓
1. 结构校验：清单存在、字段完整、文件名与路径合法（禁止 ../ 与绝对路径）
2. 版本与兼容性校验：apiVersion 在支持范围内；requires 中的 MCP/技能存在
3. 安全检查：脚本类型白名单、是否包含可执行二进制、声明权限是否超过上限
4. 落盘：解压到 <plugins>/<id>/<version>/，计算内容哈希与签名验证
5. 注册：解析清单，加载技能、建立 MCP 连接、注册工具
6. 记录：安装审计（谁、何时、哪个版本、哈希、权限）
```

任何一步失败都要回滚已做的注册，不能出现「技能注册了但 MCP 没连上」的半成品状态。升级插件时先安装新版本再切换启用版本指针，旧版本保留以便回滚。

### 3. 权限声明与用户确认

插件清单里声明 `permissions`（例如 `mcp:order:read`、`tool:refund:prepare`、`skill:reload`）。安装时由管理员确认这些权限；运行时插件只能使用声明过的能力，平台在注册工具 / 建立连接时检查。第三方插件默认不能声明 `write` 类权限，必须走单独审批。

这一点和手机 App 权限模型一样：**用户安装时知道它要什么，平台运行时按声明强制**。只有声明没有强制，等于没写。

### 4. 插件之间的依赖与冲突

- 两个插件都注册同名工具：平台按插件 ID 加命名空间前缀（`refund-plugin:queryOrder`），底层再决定暴露给模型的名字；冲突时安装阶段就报错，而不是让后者静默覆盖前者。
- 两个插件提供同名 Skill：以插件命名空间区分（`refund-plugin:refund-eligibility`），A 插件的 Skill 只能引用 A 插件的工具，避免隐性耦合。
- 插件 A 依赖 B 的 Skill：在清单 `requires.skills` 里声明，安装时检查，展示给用户确认；卸载时先检查是否被其他插件依赖。

### 5. 热加载还是重启

Skill 文件可以热加载（重新扫描目录），但要考虑与进行中的对话：正在运行的会话已加载旧正文，新请求才看到新版本，这是可接受的最终一致。MCP 连接新增 / 删除也可以动态生效。**Java 代码型插件的热卸载在多线程环境下风险很高**（已有线程仍在执行旧类的方法），生产建议代码型插件变更走滚动重启，只对 Skill / MCP 配置类更新做热加载。

## 给插件写测试

- **清单测试**：缺字段、版本不兼容、非法路径、权限越级，全部应被安装流程拒绝且不产生副作用。
- **安装 / 卸载幂等**：同一插件连续安装两次不重复注册；卸载后工具列表、技能列表、MCP 连接全部恢复。
- **升级回滚**：安装 v2 → 出问题切回 v1 → 断言 v1 的技能与工具行为正确。
- **安全**：插件脚本尝试读 `../`、访问外网、读环境变量密钥，验证被沙箱 / 白名单拦截。
- **端到端**：装一个示例插件，用真实 Agent 跑一条「触发插件技能 → 调用插件工具 → 产出预期结果」的用例。

## 小结

插件 = 清单 + Skills + 工具 + MCP 配置 + 子 Agent + 钩子，作为一个整体安装、版本化、审核、回滚。Claude Code 的目录结构可以借鉴；企业内部更常见的是「Spring Boot Starter 提供工具 + `agent-plugin.yaml` 描述 skills 与 MCP 依赖」。下一篇给出一份选型清单，帮你决定先接哪些 MCP Server、先写哪些 Skill。