# 02 pgvector 向量检索实战

> 一句话定位：用 PostgreSQL 一个扩展存向量，Spring AI 和 LangChain4j 都能直接接，运维成本最低。

![图 4-2 pgvector 检索的三层结构](../assets/figures/fig-4-2.webp)

## 学完这一篇，你应该能做到

- 说清楚 pgvector 的适用边界：什么数据量、什么过滤模式适合用它，什么时候该换专用向量库。
- 用两种方式落地：Spring AI 托管的 `vector_store` 表（快速上线）与自建表 + 手写 SQL（强控制、可做混合检索）。
- 理解 `PgVectorStore` 的表结构、维度、距离类型、索引类型与 `SearchRequest` 过滤表达式之间的关系，不再出现「代码查的是 A 表、建的是 B 表」。
- 正确设置 HNSW 的 `m`、`ef_construction`、`ef_search` 与过滤查询策略，知道过滤后结果为空的原因。
- 设计增量更新、版本切换、换 Embedding 模型后的重建方案，以及一个可重复的检索评测。
- 用 Testcontainers 给向量检索写集成测试。

## 为什么需要它：已有 PostgreSQL，就别先引入新组件

很多团队还没有向量库，但已经有 PostgreSQL。pgvector 把向量列、近邻索引和过滤查询放进同一个数据库：事务、备份、权限、监控全部复用现有 PostgreSQL 体系，团队不需要学一套新的运维。

它的边界也要心里有数：

| 维度 | 经验值 |
| --- | --- |
| 数据规模 | 百万级向量以内很舒服；千万级要看内存与分片 |
| 内存占用 | 1024 维 float32 向量约 4KB/条，100 万条约 4GB；HNSW 索引还会额外占用 |
| 过滤 | 适合「租户 + 少量标签」等选择性中等的过滤；强过滤（只命中 1% 数据）要注意迭代扫描 |
| 写入 | 单机写入、批量导入友好；高并发实时写入不是它的强项 |
| 事务 | 与业务表同库同事务，这是相对专用向量库的最大优势 |

## 安装：一条 Docker 命令起一个带 pgvector 的库

```bash
docker run -d --name pgvector -p 5432:5432 \
  -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=knowledge \
  pgvector/pgvector:pg17
```

```sql
CREATE EXTENSION IF NOT EXISTS vector;
SELECT extversion FROM pg_extension WHERE extname = 'vector';
```

注意：**扩展版本决定你能用什么能力**（例如 0.8 起的迭代扫描、部分索引优化）。在 `pom` 与文档里记录生产和测试环境的 pgvector 版本，升级前看发布说明。

## 方案 A：Spring AI 托管的 `PgVectorStore`

### 1. 它建的表长什么样

Spring AI 的 `PgVectorStore` 使用一张固定结构的表（默认表名 `vector_store`）：

```sql
CREATE TABLE IF NOT EXISTS vector_store (
    id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content   TEXT,
    metadata  JSONB,
    embedding VECTOR(1024)
);
```

对应到 `Document`：`content` 是块文本；你在 `Document` 里放的 `docId`、`tenantId`、`docVersion`、`title` 等元数据全部进入 `metadata` 这个 JSONB。**`parent_document_id`（部分版本有）之类的列不需要你关心。**

这带来一个直接结论：**用 `PgVectorStore` 时，过滤表达式里的字段是元数据 JSONB 的 key（如 `tenantId == 't1'`），而不是表里的独立列。** 你不需要也不应该自己去建 `doc_chunk` 表来配 `PgVectorStore`。

### 2. 依赖与配置

```xml
<dependency>
  <groupId>org.springframework.ai</groupId>
  <artifactId>spring-ai-starter-vector-store-pgvector</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.ai</groupId>
  <artifactId>spring-ai-starter-model-openai</artifactId>
</dependency>
<dependency>
  <groupId>org.flywaydb</groupId>
  <artifactId>flyway-core</artifactId>
</dependency>
```

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/knowledge
    username: app
    password: ${DB_PASSWORD}
  ai:
    vectorstore:
      pgvector:
        index-type: HNSW
        distance-type: COSINE_DISTANCE
        dimensions: 1024
        initialize-schema: false     # 生产用 Flyway 管表结构
        schema-name: public
        table-name: vector_store
```

```java
@Bean
VectorStore vectorStore(JdbcTemplate jdbcTemplate, EmbeddingModel embeddingModel) {
    return PgVectorStore.builder(jdbcTemplate, embeddingModel)
        .dimensions(1024)
        .distanceType(PgVectorStore.PgDistanceType.COSINE_DISTANCE)
        .indexType(PgVectorStore.PgIndexType.HNSW)
        .initializeSchema(false)
        .schemaName("public")
        .vectorTableName("vector_store")
        .build();
}
```

如果加 starter 后 `PgVectorStore` 已由自动配置装配好，直接用注入的 `VectorStore` 即可；需要改参数时再声明自定义 Bean。

### 3. 用 Flyway 建表与索引

```sql
-- V1__create_vector_store.sql（列与 Spring AI 约定一致）
CREATE EXTENSION IF NOT EXISTS vector;
CREATE TABLE vector_store (
    id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content   TEXT,
    metadata  JSONB,
    embedding VECTOR(1024) NOT NULL
);
-- 常用过滤字段表达式索引（可选，选择性高时有用）
CREATE INDEX idx_vector_store_tenant ON vector_store ((metadata->>'tenantId'));
CREATE INDEX idx_vector_store_doc    ON vector_store ((metadata->>'docId'));
-- 近邻索引；批量导入后可再建以加快导入
CREATE INDEX idx_vector_store_embedding ON vector_store
    USING hnsw (embedding vector_cosine_ops) WITH (m = 16, ef_construction = 64);
```

### 4. 写入

```java
List<Document> docs = List.of(
    new Document("退货需在签收后 7 天内申请，且商品未拆封。", Map.of(
        "tenantId", "t1", "docId", "refund-policy", "docVersion", 3,
        "title", "退款政策", "heading", "退款政策 > 七天无理由 > 适用范围")),
    new Document("生鲜类商品不支持无理由退货。", Map.of(
        "tenantId", "t1", "docId", "refund-policy", "docVersion", 3,
        "title", "退款政策", "heading", "退款政策 > 七天无理由 > 特殊类目"))
);
vectorStore.add(docs);
```

`vectorStore.add` 会同步调用 `EmbeddingModel` 把文本转成向量再批量写入。大批量导入时自己分批（例如 100 条一批），避免一次请求过大。

### 5. 检索：`SearchRequest` 的每个字段都要有理由

```java
List<Document> hits = vectorStore.similaritySearch(
    SearchRequest.builder()
        .query("生鲜能退货吗")
        .topK(10)
        .similarityThreshold(0.55)
        .filterExpression("tenantId == 't1' && docVersion == 3")
        .build());
```

| 字段 | 说明 | 常见错误 |
| --- | --- | --- |
| `query` | 检索文本，框架内部调用同一个 `EmbeddingModel` 转成向量 | 写入与查询用了不同模型 |
| `topK` | 返回条数 | 直接取 3 条不重排；建议 10–20 再截断 |
| `similarityThreshold` | 低于阈值丢弃；**不同模型分值分布不同** | 照抄别人的 0.7，结果全空或全要 |
| `filterExpression` | 元数据过滤，语法类似 `key == 'v'`、`&&`、`\|\|`、`in` | 把用户输入拼进表达式造成注入；字段名写错静默返回空 |

关于 `similarityThreshold`：它既不是「越高越好」也不是「固定值」。用你的评测集画一下「正确块分数」与「无关块分数」的分布，取两者之间；如果调高后大量「明明有资料」的问题变成空结果，先检查是不是阈值过高。

### 6. 和 `QuestionAnswerAdvisor` 配合

```java
ChatClient ragClient = ChatClient.builder(chatModel)
    .defaultSystem("只能依据资料回答。资料里没有就回答「根据现有资料无法确认」，每条结论标注 [1][2]。")
    .defaultAdvisors(QuestionAnswerAdvisor.builder(vectorStore)
        .searchRequest(SearchRequest.builder()
            .topK(5)
            .similarityThreshold(0.6)
            .filterExpression("tenantId == 't1'")
            .build())
        .build())
    .build();
```

生产上租户 ID 来自登录态，不能写死在 Bean 里。做法是每次请求用 `.advisors(a -> ...)` 或自己 `RetrievalService` 拼上下文；`QuestionAnswerAdvisor` 适合快速验证，复杂场景自己控制更稳（见 RAG 流水线篇）。

## 方案 B：自建表 + 手写 SQL（强控制、混合检索）

当你需要「表字段独立建索引、按租户分区、与业务表同事务、做向量 + 关键词混合检索」时，不走 `PgVectorStore` 的默认表，自己建表更清晰：

```sql
CREATE TABLE doc_chunk (
    id            BIGSERIAL PRIMARY KEY,
    tenant_id     VARCHAR(32)  NOT NULL,
    doc_id        VARCHAR(64)  NOT NULL,
    doc_version   INT          NOT NULL,
    chunk_no      INT          NOT NULL,
    heading       TEXT,
    content       TEXT         NOT NULL,
    content_tsv   TSVECTOR GENERATED ALWAYS AS (to_tsvector('simple', content)) STORED,
    embedding     VECTOR(1024) NOT NULL,
    created_at    TIMESTAMPTZ  NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, doc_id, doc_version, chunk_no)
);

CREATE INDEX idx_doc_chunk_embedding ON doc_chunk
    USING hnsw (embedding vector_cosine_ops) WITH (m = 16, ef_construction = 64);
CREATE INDEX idx_doc_chunk_tenant_doc ON doc_chunk (tenant_id, doc_id);
CREATE INDEX idx_doc_chunk_tsv ON doc_chunk USING gin (content_tsv);
```

注意 `simple` 分词器对中文是按空白与标点切，效果有限；中文生产环境安装 `zhparser` 或 `pg_jieba`，或用 pg_trgm 做近似关键词匹配。业务过滤列独立建索引后，租户过滤可以走普通 B-Tree。

```sql
-- 事务内更新一个文档的版本
BEGIN;
DELETE FROM doc_chunk WHERE tenant_id = $1 AND doc_id = $2;
INSERT INTO doc_chunk (tenant_id, doc_id, doc_version, chunk_no, heading, content, embedding)
VALUES ($1, $2, $3, $4, $5, $6, $7::vector) ...;
COMMIT;
```

用自建表时，写入与检索代码都由你控制（`JdbcTemplate` / `NamedParameterJdbcTemplate`），不再注入 `PgVectorStore`。代价是 `QuestionAnswerAdvisor` 不能直接用——要么自己实现 `DocumentRetriever` 适配，要么像 RAG 流水线那样自己拼上下文。

### 混合检索：向量 + 关键词 RRF

```sql
WITH vec AS (
    SELECT id, row_number() OVER (ORDER BY embedding <=> $1::vector) AS rnk
    FROM doc_chunk
    WHERE tenant_id = $2
    ORDER BY embedding <=> $1::vector
    LIMIT 20
), kw AS (
    SELECT id, row_number() OVER (ORDER BY ts_rank(content_tsv, plainto_tsquery('simple', $3)) DESC) AS rnk
    FROM doc_chunk
    WHERE tenant_id = $2 AND content_tsv @@ plainto_tsquery('simple', $3)
    LIMIT 20
)
SELECT c.id, c.content, c.heading,
       COALESCE(1.0 / (60 + vec.rnk), 0) + COALESCE(1.0 / (60 + kw.rnk), 0) AS score
FROM doc_chunk c
LEFT JOIN vec ON vec.id = c.id
LEFT JOIN kw  ON kw.id  = c.id
WHERE c.id IN (SELECT id FROM vec UNION SELECT id FROM kw)
ORDER BY score DESC
LIMIT 5;
```

RRF 用名次而不是原始分，避免向量分与全文分尺度不同。参数 60 是常用经验值，可在评测集上微调。

## HNSW 参数与「过滤后没结果」

HNSW 有三个关键参数：

| 参数 | 位置 | 作用 | 建议 |
| --- | --- | --- | --- |
| `m` | 建索引时 | 每个节点的最大连接数 | 16 起步；维度高、数据大适当增大 |
| `ef_construction` | 建索引时 | 建索引时的候选集大小 | 64–200；越大索引越慢越准 |
| `ef_search` | 查询会话 | 查询时候选集大小 | 40–100；越大越慢召回越高 |

```sql
SET hnsw.ef_search = 80;
```

**过滤后结果为空的典型原因**：HNSW 先按近邻找候选，再套过滤条件。如果过滤条件非常严格（例如某租户只有 100 条，而全局有 100 万条），近邻候选里可能一条都不满足，结果就是空。解决办法：

1. 按租户分区 / 分表，或把租户作为联合索引 / 部分索引的一部分；
2. 使用 pgvector 0.8+ 的迭代扫描（`SET hnsw.iterative_scan = relaxed_order;` 或在建索引/会话级设置），让引擎持续扩展候选直到满足过滤；
3. 对强过滤场景，先用普通索引取出该租户的全部小块，再在子集上做精确排序（数据量小时更快更准）。

同时记住：**过滤条件必须进查询，不能「先取 Top20 再用 Java 过滤」**——那样 Top20 很可能全是别的租户。

## LangChain4j 接入

```xml
<dependency>
  <groupId>dev.langchain4j</groupId>
  <artifactId>langchain4j-pgvector</artifactId>
</dependency>
```

```java
EmbeddingStore<TextSegment> store = PgVectorEmbeddingStore.builder()
    .host("localhost").port(5432).database("knowledge")
    .user("app").password(System.getenv("DB_PASSWORD"))
    .table("langchain4j_embedding")   // 自带表结构，与 Spring AI 的 vector_store 不同
    .dimension(1024)
    .createTable(true)
    .build();

TextSegment seg = TextSegment.from("退货需在签收后 7 天内申请……", Metadata.from(Map.of("docId", "refund-policy")));
Embedding emb = embeddingModel.embed(seg).content();
store.add(emb, seg);

List<EmbeddingMatch<TextSegment>> matches =
    store.findRelevant(embeddingModel.embed("生鲜能退货吗").content(), 10, 0.55);
```

包装成 `ContentRetriever`：

```java
ContentRetriever retriever = EmbeddingStoreContentRetriever.builder()
    .embeddingStore(store)
    .embeddingModel(embeddingModel)
    .maxResults(5)
    .minScore(0.6)
    .build();
```

注意三家工具的表结构互不兼容：Spring AI 的 `vector_store`、LangChain4j 的 `langchain4j_embedding`、你自建的 `doc_chunk` 是三套表。一个项目里如果混用，要么统一用一张表自己写 SQL，要么分开表、分开写入，别指望它们互相读。

## 一致性、版本与重建

- **写入顺序**：Embedding 计算是外部调用，耗时长且可能失败。不要在数据库事务里等 Embedding；先算好向量，再开启短事务「删旧版本 + 插新版本」。失败重试整篇文档。
- **幂等**：用 `(tenant_id, doc_id, doc_version, chunk_no)` 唯一约束 + `ON CONFLICT DO NOTHING`，防止重试产生重复块。
- **版本**：查询固定带 `docVersion`（或只在库里保留最新版本），避免新旧版本混在一起答出过期政策。
- **换 Embedding 模型**：维度可能变化，语义空间完全不同，老向量作废。做法是建新表 / 新列（例如 `doc_chunk_v2`）→ 全量重灌 → 评测通过 → 切换读流量 → 删旧表；不要在一张表里混两个模型的向量。
- **迁移用 Flyway/Liquibase**：`initializeSchema(true)` 只适合本地或演示；生产让迁移脚本管理 DDL，代码里的 `initializeSchema=false`。
- **备份恢复**：向量表与业务表一起备份；HNSW 索引可以直接重建，备份时可以先备份数据再重建索引以减小体积。

## 性能与调优清单

- 批量导入：先不建 HNSW，导入完成后建索引（`maintenance_work_mem` 调大）；索引建好后 `ANALYZE`。
- 批量写入每批 100–500 条，使用 `batchUpdate` 或 `COPY`。
- 查询：`EXPLAIN (ANALYZE, BUFFERS)` 看是否走了 HNSW 索引、过滤是否用了索引；注意 `ORDER BY embedding <=> $1 LIMIT k` 的写法才会走索引。
- 连接池：向量检索和大批量写入会占用连接，和业务库共享池时设好最大连接与超时；数据量大时把向量表放独立库或只读副本之外的实例。
- 监控：记录检索 P95、空结果率、每个查询的 `rows`，以及 HNSW 索引大小与命中率。

## 用 Testcontainers 给检索写集成测试

```java
@SpringBootTest
@Testcontainers
class PgVectorStoreIT {

    @Container
    static PostgreSQLContainer<?> pg = new PostgreSQLContainer<>("pgvector/pgvector:pg17")
        .withDatabaseName("knowledge").withUsername("app").withPassword("test");

    @DynamicPropertySource
    static void props(DynamicPropertyRegistry r) {
        r.add("spring.datasource.url", pg::getJdbcUrl);
        r.add("spring.datasource.username", pg::getUsername);
        r.add("spring.datasource.password", pg::getPassword);
    }

    @Autowired VectorStore vectorStore;

    @Test
    void filtersByTenant() {
        vectorStore.add(List.of(
            new Document("生鲜不支持无理由退货", Map.of("tenantId", "t1", "docId", "p"))));
        var hits = vectorStore.similaritySearch(SearchRequest.builder()
            .query("生鲜能退吗").topK(5).similarityThreshold(0.0)
            .filterExpression("tenantId == 't2'").build());
        assertThat(hits).isEmpty();
    }
}
```

测试里连接真实 pgvector，验证 DDL、维度、过滤表达式与 Spring AI 元数据映射是否一致；Embedding 可以用一个确定性的假模型，避免测试依赖外部 API。

## 常见坑点与排查

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 写进去了但查不到 | `initializeSchema` 自动建的表名 / 维度与手写 SQL 不一致 | 统一用迁移脚本或自动配置之一，核对表名与向量维度 |
| 过滤条件不生效 / 全空 | 表达式字段名与元数据 key 不一致；用了独立列但数据在 JSONB | 打印一条 `SELECT metadata FROM vector_store LIMIT 1` 核对 |
| 带租户过滤结果很少或为空 | HNSW 过滤后候选不足 | 迭代扫描、分区或按租户取子集后精确排序 |
| 换模型后结果乱 | 维度不同或空间不同 | 新表全量重灌，不混用 |
| 写入很慢 | 边写边维护 HNSW、一次写入过大 | 分批、导入后再建索引、调大 `maintenance_work_mem` |
| 检索延迟高 | `topK` 过大、`ef_search` 过大、没走索引 | `EXPLAIN ANALYZE`，限制 topK，按需调 `ef_search` |
| 更新后答案还是旧版本 | 旧块没删、查询没带版本 | 事务内替换版本 + 查询固定版本 |
| 中文关键词搜不到 | `simple` 分词器不切中文 | 安装 zhparser / pg_jieba 或加 pg_trgm |

## 练习

1. 用 Docker 起一个 `pgvector/pgvector:pg17`，分别按方案 A 与方案 B 建表和索引，插入 1000 条随机向量，对比带过滤的查询计划。
2. 在 Spring AI 方案下写一个集成测试：同一 `tenantId` 能查到、另一个 `tenantId` 查不到；把 `metadata` 的 key 写错再跑，观察现象并记录。
3. 用 20 条中文问题对比纯向量检索与向量 + 全文 RRF 的 Hit@5，记录哪类问题关键词检索更有优势。
4. 模拟换 Embedding 模型（维度从 1024 改成 768），写出完整的重建与切换步骤，并用测试验证切换期间读流量不中断。

## 小结

pgvector 的落地关键是分清两条路：**要快，用 Spring AI 托管的 `vector_store` 表，元数据全放 JSONB，过滤表达式写元数据 key；要强控制，用自建表 + 手写 SQL，把租户、版本、混合检索做成数据库能力。** 无论哪条路，都要记住：维度与模型一致、过滤进查询、HNSW 参数与数据量匹配、版本切换与重建有预案。下一篇解决「多轮对话记什么、怎么让上下文不爆」。