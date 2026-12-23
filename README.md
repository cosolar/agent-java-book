<p align="center">
  <img src="docs/assets/cover.webp" alt="Agent Java 实战指南" width="100%">
</p>

<h1 align="center">☕ Java 开发者的 AI Agent 实战</h1>

<p align="center">
  <strong>从第一个 <code>ChatClient</code> 调用，到能上线、能评测、能控权的 AI Agent 系统。</strong><br>
  Spring AI · LangChain4j · AgentScope Java · MCP · RAG · Agent Skills
</p>

<p align="center">
  <a href="https://docs.minims.cn/share/agent-java-book"><img src="https://img.shields.io/badge/🇨🇳%20国内访问-docs.minims.cn-0EA5E9?style=for-the-badge" alt="国内访问"></a>
  <a href="https://github.com/cosolar/agent-java-book"><img src="https://img.shields.io/badge/GitHub-agent--java--book-181717?style=for-the-badge&logo=github" alt="GitHub"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/JDK-21%2B-ED8B00?logo=openjdk&logoColor=white" alt="JDK 21+">
  <img src="https://img.shields.io/badge/Spring%20Boot-4.0.x-6DB33F?logo=springboot&logoColor=white" alt="Spring Boot 4.0.x">
  <img src="https://img.shields.io/badge/Spring%20AI-2.1.1-6DB33F" alt="Spring AI 2.1.1">
  <img src="https://img.shields.io/badge/LangChain4j-1.24.x-4B5563" alt="LangChain4j 1.24.x">
  <img src="https://img.shields.io/badge/AgentScope%20Java-2.0.4-2563EB" alt="AgentScope Java 2.0.4">
  <img src="https://img.shields.io/badge/MCP-2026--07--28-111827" alt="MCP 2026-07-28">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/📖%20正文-28%20篇%20%2F%20约%2030.9%20万字符-0EA5E9" alt="正文">
  <img src="https://img.shields.io/badge/🎨%20信息图-28%20张-7C3AED" alt="信息图">
  <img src="https://img.shields.io/badge/🧩%20板块-9%20个-F59E0B" alt="板块">
</p>

---

## 📖 这是什么

这是一本面向 **Java 后端开发者** 的 AI Agent 系统工程教程。

它不教你训练模型，而是把「模型调用」当成一个真实的外部依赖来设计：**有超时、有重试、有结构化校验、有工具权限、有评测、有账本、有部署方案**。

正文共 **9 个板块、28 篇独立文章**，每篇配一张原创中文信息图，合计约 **30.9 万字符**。示例以 Maven + Spring Boot 4 为载体，默认 **JDK 21+**。

> 🌐 **国内访问**：https://docs.minims.cn/share/agent-java-book  
> 🐙 **GitHub**：https://github.com/cosolar/agent-java-book

## ✨ 为什么值得读

- 🧱 **不是 Python 教程的翻译**：从 `pom.xml`、Spring Bean 装配、`RestClient`、`WebFlux` 到 `@Transactional`，全部按 Java 工程的写法来。
- 🛠️ **不只会调 API**：重点讲上线才会遇到的问题——工具循环怎么停、上下文怎么裁、检索不到怎么拒答、流式断了怎么查、多租户怎么隔离、成本怎么算。
- 🧩 **三套框架对照着讲**：Spring AI 做生产主干，LangChain4j 写声明式 Agent，AgentScope Java 处理复杂多轮与子 Agent 编排；同一台 MCP 服务在三套框架里复用。
- 🛰️ **跟到协议与生态前沿**：MCP 按 **2026-07-28 无状态规范** 编写（`server/discover`、MRTR `input_required`、`ttlMs` / `cacheScope`，不再有 `initialize` 握手）；Agent Skills、插件打包、Java 插件运行时都有完整落地代码。
- 📋 **能直接抄进项目**：不是伪代码。关键能力都有完整配置、Java 代码、SQL / DDL、`curl` 验证、测试写法、常见坑点和排错表。
- 🎨 **有图有判断**：28 张信息图统一采用纯白底、手写体、细边框卡片，每张图只讲一件事并带一条结论。

## 🧩 三套框架怎么分工

| 框架 | 强在哪 | 在书里的角色 |
| --- | --- | --- |
| ☕ **Spring AI 2.x** | Spring 原生集成、`ChatClient`、Advisor 链、工具调用循环、MCP 启动器、RAG、可观测性 | **主力**：生产主干道 |
| 🔗 **LangChain4j 1.x** | 接口即 Agent（`AiServices`）、声明式工具与记忆、MCP 客户端、Agentic 模块 | **补充**：写业务 Agent 最快的方式 |
| 🤖 **AgentScope Java 2.x** | `ReActAgent`、`HarnessAgent`、Workspace / 记忆压缩、子 Agent 编排、权限系统 | **专长**：复杂多轮、多智能体、工程化底座 |
| 🔌 **MCP** | 标准化模型与外部工具 / 资源 / 提示的协议 | **复用**：写一次服务端，三套客户端都能接 |

## 🧭 版本基线

| 组件 | 基线 | 说明 |
| --- | --- | --- |
| JDK | 21+（LTS，推荐 21 或 25） | 框架最低要求为 JDK 17，本书统一以 21+ 为基线 |
| Spring Boot | 4.0.x | Spring AI 2.x 的配套基线 |
| Spring AI | 2.1.1 | 模型接入、工具调用、MCP、RAG、可观测性 |
| LangChain4j | 1.24.x | 声明式 AI Service、MCP 客户端、Agentic 编排 |
| AgentScope Java | 2.0.4 | 多轮 Agent、Harness、子 Agent、Skills、权限控制 |
| MCP | 规范 2026-07-28；Java SDK 1.0.x+ | 无状态规范；Spring AI 2.0 起要求 SDK 1.0+ |

> 💡 版本会继续演进。正文只在涉及版本差异处标注，动手前请以各框架官方发布说明核对 API。

## 📚 目录

> 完整索引（含每篇内容摘要）见 [知识库索引.md](docs/知识库索引.md)。

### 🚀 00 · 开始阅读

| 篇目 | 你会得到什么 |
| --- | --- |
| [01 导读与学习路线](docs/00-开始阅读/01-导读与学习路线.md) | 读者定位、学完能做到什么、四周学习计划、本地实验环境、术语速查 |
| [02 框架选型与版本基线](docs/00-开始阅读/02-框架选型与版本基线.md) | 三框架分工与混用边界、BOM 骨架、依赖核对命令、升级陷阱 |

### 💬 01 · 模型调用与提示

| 篇目 | 你会得到什么 |
| --- | --- |
| [01 模型接入与 ChatClient](docs/01-模型调用与提示/01-模型接入与ChatClient.md) | 一次 `call` 的完整生命周期、`CallAdvisor` / `StreamAdvisor` 手写、多模型路由、重试超时与错误分类 |
| [02 提示模板与结构化输出](docs/01-模型调用与提示/02-提示模板与结构化输出.md) | 提示模板、`validateSchema()` 与 `StructuredOutputValidationAdvisor`、业务校验与降级、10 类坑 |
| [03 流式输出与 SSE 接口](docs/01-模型调用与提示/03-流式输出与SSE接口.md) | SSE 三层链路、`SseEmitter` 心跳 / 取消 / 清理、WebFlux 版、代理缓冲与断流排查 |

### 🛠️ 02 · 工具调用与 MCP

| 篇目 | 你会得到什么 |
| --- | --- |
| [01 工具调用与循环控制](docs/02-工具调用与MCP/01-工具调用与循环控制.md) | `@Tool`、Spring AI 2.0.1 `ToolCallLimits`、手写工具循环、异常分类、待确认写操作、`ObservingToolCallback` |
| [02 MCP 协议与 Java SDK](docs/02-工具调用与MCP/02-MCP协议与Java-SDK.md) | 2026-07-28 无状态规范、Streamable HTTP 请求头、分页与缓存、进度 / 取消、MRTR、错误三层区分 |
| [03 用 Spring AI 写 MCP 服务端与客户端](docs/02-工具调用与MCP/03-用Spring-AI写MCP服务端与客户端.md) | `@McpTool` 服务端、stdio / Streamable HTTP、WebMvc vs WebFlux、客户端与工具过滤、契约测试 |
| [04 LangChain4j 与 AgentScope 接入 MCP](docs/02-工具调用与MCP/04-LangChain4j与AgentScope接入MCP.md) | 同一台 MCP 服务在三套框架里的接入方式与行为一致性验证 |
| [05 MCP 深入：原生 Java SDK 与协议细节](docs/02-工具调用与MCP/05-MCP深入：原生Java-SDK与协议细节.md) | 动态工具注册、Resources / Prompts、结构化结果、进度与取消、不用 starter 手工装配 |
| [06 MCP 生产实践：鉴权、多服务治理与排错](docs/02-工具调用与MCP/06-MCP生产实践：鉴权、多服务治理与排错.md) | Spring Security OAuth2 资源服务器、工具清单哈希漂移监控、超时与舱壁、五个高频排错 |

### 🧠 03 · RAG 与会话记忆

| 篇目 | 你会得到什么 |
| --- | --- |
| [01 RAG 工程流水线](docs/03-RAG与会话记忆/01-RAG工程流水线.md) | 逐环失败归因、切分与元数据、幂等 ingest、过滤检索、引用校验、拒答阈值、Hit@K / MRR 评测 |
| [02 pgvector 向量检索实战](docs/03-RAG与会话记忆/02-pgvector向量检索实战.md) | 两种落地路线（托管表 / 自建 `doc_chunk`）、HNSW 参数、RRF 混合检索 SQL、版本重建、Testcontainers 测试 |
| [03 会话记忆与上下文工程](docs/03-RAG与会话记忆/03-会话记忆与上下文工程.md) | 窗口与持久化记忆、`ContextBudget` 预算执行器、结构化摘要、会话隔离、记忆注入防护 |

### 🔗 04 · LangChain4j 实战

| 篇目 | 你会得到什么 |
| --- | --- |
| [01 AiServices 与注解式 Agent](docs/04-LangChain4j实战/01-AiServices与注解式Agent.md) | JDK 代理执行流程、完整 `OrderTools` + 接口 + 装配 + Controller、返回类型、四层测试 |
| [02 LangChain4j 的 RAG 与 Agentic 编排](docs/04-LangChain4j实战/02-LangChain4j的RAG与Agentic编排.md) | 带降级的 `HybridContentRetriever`、多租户过滤、检索组件取舍、纯 Java 编排骨架 |

### 🤖 05 · AgentScope Java

| 篇目 | 你会得到什么 |
| --- | --- |
| [01 ReActAgent 与 HarnessAgent](docs/05-AgentScope-Java/01-ReActAgent与HarnessAgent.md) | ReAct 循环逐步解释、Spring Boot 装配、工具设计、Harness 能力对照、`ASK` 人工确认端到端 |
| [02 Subagent 编排与多智能体](docs/05-AgentScope-Java/02-Subagent编排与多智能体.md) | 能力边界裁剪、上下文隔离、递归与预算三道闸、同步 / 异步委派 |

### 🏭 06 · 生产化

| 篇目 | 你会得到什么 |
| --- | --- |
| [01 评测与回归测试](docs/06-生产化/01-评测与回归测试.md) | 参数化黄金集、录制回放、混淆矩阵与分层指标、LLM 评审偏差、CI 门禁 |
| [02 可观测性与成本控制](docs/06-生产化/02-可观测性与成本控制.md) | 业务标签规范、指标与直方图分桶、成本账本与幂等记账、预算闸、缓存四类 |
| [03 安全与权限](docs/06-生产化/03-安全与权限.md) | 同步 / 流式双链护栏、OWASP LLM Top 10 对照、SSRF 与工具滥用、多租户隔离、应急流程 |
| [04 Spring Boot 集成与部署](docs/06-生产化/04-SpringBoot集成与部署.md) | Controller → Service → 异常处理全链路、超时与熔断、配置组织、容量规划 |

### 🧰 07 · 实战与速查

| 篇目 | 你会得到什么 |
| --- | --- |
| [01 实战：智能工单助手](docs/07-实战与速查/01-实战-智能工单助手.md) | 8 步搭建顺序、表结构与待确认状态机、`ChatClient` 完整装配、端到端时序、七层测试矩阵 |
| [02 故障排查与速查](docs/07-实战与速查/02-故障排查与速查.md) | 启动 / 模型 / 结构化 / 工具 / MCP 排错表、五个抓现场手段、日志开关与命令速查 |

### 🌱 08 · 生态与扩展

| 篇目 | 你会得到什么 |
| --- | --- |
| [01 Agent Skills：SKILL.md 规范与编写方法](docs/08-生态与扩展/01-Agent-Skills：SKILL.md规范与编写方法.md) | 渐进式披露、frontmatter 规则、带脚本的完整示例、触发测试与安全攻击面 |
| [02 在 Java Agent 中落地 Skills](docs/08-生态与扩展/02-在Java-Agent中落地Skills.md) | 自实现 `SkillRegistry`、`loadSkill` / `readSkillFile`、防目录穿越、脚本白名单执行、监控 |
| [03 插件体系：把 Skills、工具与 MCP 打包分发](docs/08-生态与扩展/03-插件体系：把Skills、工具与MCP打包分发.md) | 插件清单、Java SPI 与 `PluginClassLoader` 隔离、安装回滚、权限声明、插件测试 |
| [04 选型清单：MCP Server、Skills 与插件怎么挑](docs/08-生态与扩展/04-选型清单：MCP-Server、Skills与插件.md) | 能力分类清单、验收四问、三套起步配置、度量与淘汰、自建还是用现成 |

## 🗺️ 学习路线

**⏱️ 时间紧，先跑通最小可上线路径：**

`01-01` → `01-02` → `02-01` → `02-03` → `03-01` → `06-01` → `06-03` → `06-04` → `07-01`

**📅 四周自学计划（每天 1–1.5 小时）：**

| 周 | 读什么 | 动手产出 |
| --- | --- | --- |
| 第 1 周 | 00、01 板块全部 | 一个能流式返回、能输出校验后 JSON 的 Spring Boot 服务 |
| 第 2 周 | 02 板块 01–04 | 一个带两个只读工具的 `@Tool` 服务 + 一个 `order-mcp-server` + 客户端接入 |
| 第 3 周 | 03 板块全部、04 板块 | 一个能引用来源、能拒答的 RAG 接口；一个 `AiServices` 声明式 Agent |
| 第 4 周 | 05、06、07、08 板块 | 跑通智能工单助手；加评测集、指标、护栏；了解 Skills 与插件打包 |

## 🧑‍💻 怎么读

1. **第一遍**：读「为什么需要它」「核心原理」和代码，把示例改一个参数跑通。
2. **第二遍**：只看「常见坑点」和「小结」，对照自己的项目做检查。
3. **⚠️ 不要跳过的三篇**：[流式输出与 SSE](docs/01-模型调用与提示/03-流式输出与SSE接口.md)、[用 Spring AI 写 MCP 服务端与客户端](docs/02-工具调用与MCP/03-用Spring-AI写MCP服务端与客户端.md)、[评测与回归测试](docs/06-生产化/01-评测与回归测试.md)。这三篇决定你的 Agent 是「演示」还是「产品」。

每篇的结构固定：**一句话定位 → 为什么需要它 → 核心原理 → 代码与实战 → 常见坑点 → 小结**；正文不设「参考资料」章节，需要延伸时直接看代码注释与各框架官方文档。

## 🗂️ 仓库结构

```text
.
├── README.md
└── docs/
    ├── 知识库索引.md
    ├── 00-开始阅读/
    ├── 01-模型调用与提示/
    ├── 02-工具调用与MCP/
    ├── 03-RAG与会话记忆/
    ├── 04-LangChain4j实战/
    ├── 05-AgentScope-Java/
    ├── 06-生产化/
    ├── 07-实战与速查/
    ├── 08-生态与扩展/
    └── assets/
        ├── cover.webp        # 封面
        └── figures/          # 28 张信息图（fig-板块-序号.webp）
```

## 👥 适合谁

- 🧑‍💻 有 Spring Boot 经验、想把大模型接进现有业务系统的 Java 后端工程师；
- 🏗️ 正在做技术选型、需要评估 Spring AI / LangChain4j / AgentScope Java 的架构师或 Tech Lead；
- 🧯 已经能跑通 demo，但被超时、幻觉、工具乱调、上下文爆炸、成本失控、权限审计卡住的团队。

不需要懂模型训练、向量数学或 Python；需要会写 REST 接口、看懂 Maven 依赖树，并愿意把一次模型调用当成分布式系统的外部依赖来对待。

## 🤝 参与贡献

- 🐛 发现代码跑不通、API 与最新版本不一致、表述不清：欢迎开 **Issue**，附上章节、版本和你实际看到的报错。
- ✍️ 想补充内容或修正笔误：欢迎提交 **Pull Request**，请保持每篇「一句话定位 → 为什么需要它 → 核心原理 → 代码与实战 → 常见坑点 → 小结」的结构，并在 `## 小结` 之前增补内容。
- ⭐ 如果这本书帮你少踩了一个坑，点个 **Star** 是最好的支持。

---

<p align="center">
  <strong>☕ 把模型调用做成能上线的工程能力。</strong><br>
  <a href="https://docs.minims.cn/share/agent-java-book">🇨🇳 国内访问</a> ·
  <a href="docs/知识库索引.md">📚 知识库索引</a> ·
  <a href="docs/00-开始阅读/01-导读与学习路线.md">🚀 从导读开始</a>
</p>