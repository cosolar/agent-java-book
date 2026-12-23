# 02 在 Java Agent 中落地 Skills

> 一句话定位：AgentScope Harness 原生支持 skills 目录、技能市场、按需工具组与沙箱；用 Spring AI 或 LangChain4j 时，几十行代码也能实现同样的「索引 + 按需加载」机制。

![图 9-2 Skill 来源的四个优先级](../assets/figures/fig-9-2.webp)

## 为什么需要它

规范讲清楚了 skill 长什么样，落地要回答的是实现问题：skill 存在哪、Agent 怎么发现它们、怎么按需加载正文、脚本在哪执行、怎么防止读到 skill 目录以外的文件、怎么审核和淘汰。AgentScope Java 2.0 的 Harness 把这些都做了；如果你主栈是 Spring AI，需要自己拼一套最小实现。

## 方式一：AgentScope Harness（原生）

### 目录与两层来源

```
workspace/
└── skills/
    └── code-reviewer/
        ├── SKILL.md
        ├── references/style-guide.md
        └── scripts/run-checks.sh
```

同时支持两个来源，二者同时生效：

- **技能市场**：Git 仓库、Nacos、MySQL、classpath、自定义后端，通过 `skillRepository(...)` 接入；
- **工作区**：`workspace/skills/` 全员共用；`<userId>/skills/` 按用户隔离。

优先级从低到高：项目全局目录（如 `~/.agentscope/skills/`）→ 市场 → 工作区共用 → 用户隔离。下层独有的 skill 会叠加显示，同名覆盖。

### 接入 Git 技能仓库

```xml
<dependency>
  <groupId>io.agentscope</groupId>
  <artifactId>agentscope-extensions-skill-git-repository</artifactId>
  <version>2.0.4</version>
</dependency>
```

```java
HarnessAgent agent = HarnessAgent.builder()
    .name("code-helper")
    .model("dashscope:qwen-plus")
    .workspace(Path.of("./workspace"))
    .toolkit(toolkit)
    .skillRepository(new GitSkillRepository("https://git.internal/org/team-skills.git"))
    .build();
```

`GitSkillRepository` 默认每次读取做轻量远端检查，HEAD 变化才拉取；想自己控制节奏就传 `false` 并手动 `sync()`。Nacos 场景用 `NacosSkillRepository`，支持在线下发与变更订阅，用完记得 `close()`。

### Agent 怎么使用 skill

- 启动时 Agent 看到每个 skill 的 `name` 与 `description`（`<available_skills>` 块）。
- 判断相关后调用内置工具 `load_skill_through_path(skillId, path)`：
  - `path = "SKILL.md"` 返回正文；
  - `path = "references/style-guide.md"` 返回资源文件；
  - 路径不存在时返回可用路径清单，方便模型重试。
- 加载后按正文指示行动，可以用 `execute_shell_command` 跑 `scripts/` 下的脚本（沙箱模式在容器里执行）。

关键点：**skill 不是工具**，Agent 不能直接「调用 skill」，只能先读指令再行动。

### 按需工具组：Skill + ToolGroup

`SkillToolGroup` 把一组工具绑定到某个 skill 上：skill 未加载时这些工具不出现在模型 Schema 里；Agent 加载该 skill 后工具组自动激活。这样既省上下文，又避免模型在不该用某类工具时误调。

```java
// 示意：把 PDF 处理相关的工具绑定到 pdf-extractor 技能
SkillToolGroup group = new SkillToolGroup("pdf-extractor", pdfTools);
// 具体 API 以 AgentScope 2.0.x 文档为准
```

### 沙箱里的脚本

市场来源的 skill 资源原本只在内存中，Harness 会在每轮推理前物化到 `<wsRoot>/.skills-cache/<source>/<name>/`（按文件 SHA-256 增量写入、清理已下架 skill），沙箱启动时把 `skills/`、`.skills-cache/` 投影进容器。Agent 看到的 `<files-root>` 前缀由框架自动生成，这也是为什么 SKILL.md 里必须写相对路径。

### 审核、灰度与自学习闭环

Harness 提供了一套把 skill 当资产运营的机制，全部可选：

| 能力 | 作用 |
| --- | --- |
| `enableSkillManageTool(...)` | 给 Agent 两个工具：`propose_skill` 把新 skill 写成草稿，`skill_manage` 编辑已有 skill；默认走「草稿 → 审核」 |
| `enableSkillPromotionGate(...)` | 草稿转正闸门：直接拒绝 / 本地人工确认 / 推消息等确认 |
| 可见性过滤 | 按环境（prod / test）、灰度比例、白名单决定 Agent 能看到哪些自建 skill |
| `enableSkillCurator(...)` | 后台周期整理：长期没用的标 stale，更久的归档到 `.archive/` |
| 使用计数 | 每次加载自动记录到 `skills/.usage.json`，为淘汰与灰度提供数据 |

生产建议：先只开管理工具，再加审核闸门，最后再开 curator；`autoPromote`（写完直接生效）只在实验环境用。

## 方式二：Spring AI 自己实现最小闭环

没有 Harness 时，用一个 `SkillRegistry` + 一个加载工具即可复刻核心机制：

```java
public record SkillMeta(String name, String description, Path dir) {}

@Component
public class SkillRegistry {

    private final Map<String, SkillMeta> skills = new HashMap<>();

    public SkillRegistry(@Value("${agent.skills-dir:classpath:skills}") Resource skillsRoot) throws IOException {
        // 扫描 skills/*/SKILL.md，解析 frontmatter 的 name 与 description
        for (Resource dir : listSkillDirs(skillsRoot)) {
            SkillMeta meta = parseFrontmatter(dir);
            if (!meta.name().equals(dir.getFilename())) {
                throw new IllegalStateException("skill 目录名与 name 不一致: " + dir);
            }
            skills.put(meta.name(), meta);
        }
    }

    public List<SkillMeta> all() { return List.copyOf(skills.values()); }

    public String load(String name, String relativePath) throws IOException {
        SkillMeta meta = skills.get(name);
        if (meta == null) throw new IllegalArgumentException("未知 skill: " + name);
        Path root = meta.dir().toAbsolutePath().normalize();
        Path target = root.resolve(relativePath).normalize();
        if (!target.startsWith(root)) throw new IllegalArgumentException("非法路径");   // 防目录穿越
        return Files.readString(target);
    }
}
```

把索引注入系统提示，把加载暴露成工具：

```java
@Bean
ChatClient chatClient(ChatClient.Builder builder, SkillRegistry registry) {
    String index = registry.all().stream()
        .map(s -> "- " + s.name() + "：" + s.description())
        .collect(Collectors.joining("\n"));

    return builder
        .defaultSystem("""
            你可以使用以下技能。完成任务前先判断是否匹配某个技能；
            匹配时先调用 load_skill 读取它的 SKILL.md，再严格按其中步骤执行。
            <available_skills>
            %s
            </available_skills>
            """.formatted(index))
        .defaultTools(new SkillTools(registry))
        .build();
}

public class SkillTools {
    private final SkillRegistry registry;

    @Tool(description = "读取指定技能的文件。path 通常先传 SKILL.md，再按正文指示读取 references/ 下的文件")
    public String loadSkill(@ToolParam(description = "技能名称") String name,
                            @ToolParam(description = "技能内的相对路径，例如 SKILL.md 或 references/style-guide.md") String path) {
        try {
            return registry.load(name, path == null ? "SKILL.md" : path);
        } catch (Exception e) {
            return "加载失败：" + e.getMessage() + "，可用技能：" + registry.all().stream().map(SkillMeta::name).toList();
        }
    }
}
```

几个细节：

- **索引只放 name + description**，正文通过工具加载，才真正省 token。
- **路径校验必须在服务端做**（`normalize` 后 `startsWith`），模型可能被诱导传入 `../../application.yml`。
- 工具很多时可以叠加 Spring AI 2.0 的 `ToolSearchToolCallingAdvisor`，让工具与 skill 都按需出现。
- 脚本执行不要暴露通用 `execute_shell` 给模型，改为每个 skill 注册一个受控的专用工具。

## 方式三：LangChain4j

LangChain4j 没有内建 skill 机制，但 `AiServices` 很适合承载它：把 skill 索引写进 `@SystemMessage`（或用 `@V` 注入），把加载方法写成带 `@Tool` 的类传给 `.tools(...)`，检索类 skill 再配合 `contentRetriever`。实现与上面 Spring AI 的版本一一对应。

## 怎么选

| 场景 | 建议 |
| --- | --- |
| 已用 AgentScope Harness、需要市场 / 审核 / 沙箱 / 自学习 | 直接用原生 Skills |
| Spring AI 项目，skill 数量 < 20、来源可信、无脚本 | 自建 `SkillRegistry` + `load_skill`，半天工作量 |
| 需要执行脚本 | 上沙箱；至少限制可执行脚本白名单与工作目录 |
| Skill 需要解锁一批专用工具 | AgentScope 用 `SkillToolGroup`；Spring AI 用工具过滤 / 分组或 `ToolSearchToolCallingAdvisor` |

## 常见坑点

- **把全文塞进系统提示**：失去了渐进式披露的意义，token 成本回到原点。
- **加载工具允许任意路径**：目录穿越读到配置文件或 `.env`。务必服务端校验路径。
- **同名 skill 覆盖顺序搞反**：用户目录覆盖共享目录符合预期，但共享目录里误放的测试 skill 会覆盖市场版本，上线前检查生效清单。
- **自学习不设审核**：Agent 自己写的 skill 直接生效，一次错误总结会被永久固化。至少开 promotion gate。
- **脚本执行权限过大**：skill 的脚本拿到的权限应小于等于当前用户，并对网络与文件系统做限制。

## 自己实现时的五个关键决策

不用 Harness 时，最小闭环是「发现 → 索引 → 加载 → 使用 → 审计」。每一环都有容易做错的地方：

| 决策 | 建议 | 原因 |
| --- | --- | --- |
| Skill 放哪 | 独立 Git 仓库（或 `resources/skills` 打包进镜像） | 可评审、可版本化、可回滚；不要放在用户可写的目录自动加载 |
| 索引怎么进上下文 | 启动时生成一次「name + description」清单，作为系统提示的一段 | 每轮都省 token；清单变化时重启或刷新 |
| 正文怎么加载 | 用工具 `load_skill(name)` 返回正文，而不是全部塞进提示 | 模型按需加载；也便于记录「加载了哪个技能」 |
| 脚本怎么执行 | 白名单脚本 + 进程超时 + 限制目录 + 无网络/最小环境变量 | 脚本是代码执行权限，不设限等于把宿主机交出去 |
| 出问题怎么查 | 每次加载、读附件、跑脚本记审计（谁、哪个技能、什么操作） | Skill 被投毒或误用时能定位 |

## Spring AI 版 SkillRegistry：可参考的实现

### 1. 加载与解析

```java
public record SkillMeta(String name, String description, Path dir) {}
public record Skill(String meta, String body) {}

@Component
public class SkillRegistry {
    private static final Pattern FM = Pattern.compile("^---\\s*\\n(.*?)\\n---\\s*\\n(.*)$", Pattern.DOTALL);
    private final Path root;
    private final Map<String, SkillMeta> index = new ConcurrentHashMap<>();

    public SkillRegistry(@Value("${agent.skills.root}") Path root) {
        this.root = root.toAbsolutePath().normalize();
        reload();
    }

    public synchronized void reload() {
        index.clear();
        try (var dirs = Files.list(root)) {
            dirs.filter(Files::isDirectory).forEach(dir -> {
                Path md = dir.resolve("SKILL.md");
                if (!Files.isRegularFile(md)) return;
                try {
                    String raw = Files.readString(md);
                    Matcher m = FM.matcher(raw);
                    if (!m.find()) { log.warn("missing frontmatter: {}", md); return; }
                    Map<String, Object> fm = new ObjectMapper(new YAMLFactory()).readValue(m.group(1), Map.class);
                    String name = String.valueOf(fm.get("name"));
                    String desc = String.valueOf(fm.get("description"));
                    if (name.isBlank() || desc.isBlank()) { log.warn("invalid skill: {}", md); return; }
                    index.put(name, new SkillMeta(name, desc, dir));
                } catch (Exception e) {
                    log.warn("failed to load skill {}: {}", md, e.toString());
                }
            });
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }
    }

    public String indexPrompt() {
        return index.values().stream()
            .sorted(Comparator.comparing(SkillMeta::name))
            .map(s -> "- " + s.name() + "：" + s.description())
            .collect(Collectors.joining("\n", "<available_skills>\n", "\n</available_skills>"));
    }

    public Skill get(String name) {
        SkillMeta meta = index.get(name);
        if (meta == null) throw new IllegalArgumentException("技能不存在：" + name);
        try {
            String raw = Files.readString(meta.dir().resolve("SKILL.md"));
            Matcher m = FM.matcher(raw);
            if (!m.find()) throw new IllegalStateException("技能格式错误");
            return new Skill(meta, m.group(2));
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }
    }

    public Path resolveInside(String skillName, String relative) {
        SkillMeta meta = index.get(skillName);
        if (meta == null) throw new IllegalArgumentException("技能不存在：" + skillName);
        Path p = meta.dir().resolve(relative).normalize();
        if (!p.startsWith(meta.dir())) throw new IllegalArgumentException("非法路径"); // 防目录穿越
        return p;
    }
}
```

要点：`resolveInside` 的 `normalize()` + `startsWith(dir)` 是防目录穿越的最低要求；不要接受绝对路径与 `..`。加载失败只记录并跳过该技能，不要让一个坏技能拖垮整个 Agent 启动。

### 2. 把 Skill 入口挂给模型

```java
@Component
public class SkillTools {
    private final SkillRegistry registry;
    private final SkillAudit audit;

    @Tool(description = "加载指定技能的完整使用说明。当可用技能列表中有与你任务相关的技能时，先调用本工具，再按说明执行")
    public String loadSkill(@ToolParam(description = "技能名，必须来自 available_skills 列表") String name,
                            ToolContext ctx) {
        Skill s = registry.get(name);
        audit.record(ctx, "load", name, null);
        return s.meta().description() + "\n\n" + s.body();
    }

    @Tool(description = "读取技能目录下的参考文件（references/ 或 examples/ 下的相对路径）")
    public String readSkillFile(@ToolParam(description = "技能名") String skillName,
                                @ToolParam(description = "相对路径，例如 references/style-guide.md") String path,
                                ToolContext ctx) {
        if (!(path.startsWith("references/") || path.startsWith("examples/"))) {
            throw new IllegalArgumentException("只允许读取 references/ 或 examples/ 下的文件");
        }
        Path p = registry.resolveInside(skillName, path);
        if (!Files.isRegularFile(p)) throw new IllegalArgumentException("文件不存在");
        if (Files.size(p) > 128 * 1024) throw new IllegalArgumentException("文件过大，请只读取相关片段");
        audit.record(ctx, "read", skillName, path);
        return Files.readString(p);
    }
}
```

系统提示里追加：

```java
String system = """
    你是售后助手。当任务命中下面某个技能时，先调用 loadSkill 加载它的完整说明，再按说明执行。
    技能列表：
    """ + registry.indexPrompt();
```

注意两点：`loadSkill` 的描述里强调「先加载再执行」，否则模型可能看到正文就跳过加载直接夸夸其谈；加载后正文成为对话内容的一部分，**正文里的指令按技能规则执行，但工具权限与人工确认依然由宿主控制**。

### 3. 脚本执行：宁可麻烦一点

```java
public String runSkillScript(String skillName, String script, List<String> args, ToolContext ctx) {
    Path p = registry.resolveInside(skillName, "scripts/" + script);
    if (!script.matches("[a-zA-Z0-9_.-]+\\.(sh|py|java)")) throw new IllegalArgumentException("不允许的脚本类型");
    if (!Files.isRegularFile(p)) throw new IllegalArgumentException("脚本不存在");
    // 参数一律作为列表传入，禁止 shell 拼接；限制时长与输出大小
    ProcessBuilder pb = new ProcessBuilder(cmdFor(p)).directory(p.getParent().toFile());
    pb.environment().keySet().stream()
        .filter(k -> k.contains("KEY") || k.contains("TOKEN") || k.contains("SECRET"))
        .toList().forEach(k -> pb.environment().remove(k));        // 不泄露密钥环境变量
    pb.redirectErrorStream(true);
    Process proc = pb.start();
    boolean done = proc.waitFor(30, TimeUnit.SECONDS);
    if (!done) { proc.destroyForcibly(); throw new IllegalStateException("脚本超时"); }
    String out = new String(proc.getInputStream().readNBytes(256 * 1024)).trim();
    audit.record(ctx, "script", skillName, script + " exit=" + proc.exitValue());
    return "exit=" + proc.exitValue() + "\n" + out;
}
```

生产最好再加一层容器 / 沙箱隔离（例如脚本在独立容器里运行、无网络、只读挂载技能目录）。**绝不要用 `Runtime.exec("python " + script + " " + userArg)` 这种字符串拼接**，参数由模型生成，等于注入。

### 4. 索引和加载的监控

至少记录：每轮请求带的技能索引大小（token）、被加载的技能名与次数、脚本调用次数与退出码、技能读取失败数。上线后看两件事：有没有技能从未被加载（可能描述没写好），有没有某个技能频繁触发却结果不佳（需要改正文或补工具）。

## 与 Harness 方案的取舍

| 维度 | AgentScope Harness 原生 | Spring AI 自建 |
| --- | --- | --- |
| 开发速度 | 快，配置目录与来源即可 | 需自己写解析、工具、审计，约 200–400 行 |
| 功能完整度 | 技能市场、多来源、沙箱、权限、自动压缩 | 只做需要的部分，容易理解 |
| 与现有栈的契合 | 适合以 AgentScope 为底座的项目 | 适合 Spring Boot + Spring AI 项目 |
| 安全责任 | 框架提供机制，配置仍需你负责 | 全部由你负责 |

## 小结

AgentScope Harness 把 skills 做成了完整系统：目录分层、技能市场、按需加载工具、按需工具组、沙箱投影、审核灰度、使用统计。Spring AI / LangChain4j 用「索引进提示 + `load_skill` 工具 + 路径校验」几十行就能得到核心体验。下一篇把这些打包成可分发的插件。