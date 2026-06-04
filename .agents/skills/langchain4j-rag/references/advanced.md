# Advanced RAG 组件详解

## 主题 1：Easy RAG 深入

### 文档加载方式

```java
// FileSystemDocumentLoader - 从文件系统加载
List<Document> docs = FileSystemDocumentLoader.loadDocuments("/path/to/docs");

// ClassPathDocumentLoader - 从 classpath 加载
List<Document> docs = ClassPathDocumentLoader.loadDocuments("docs");

// 递归加载 + 文件过滤
List<Document> docs = FileSystemDocumentLoader.loadDocumentsRecursively(
    "/path/to/docs",
    path -> path.toString().endsWith(".pdf") || path.toString().endsWith(".txt")
);
```

### 内存级 vs 持久化

| 类型 | 实现 | 适用场景 | 优缺点 |
|------|------|----------|--------|
| 内存级 | InMemoryEmbeddingStore | 开发/测试 | 重启丢失，速度快 |
| 持久化 | Chroma/Milvus/pgvector | 生产环境 | 持久存储，需要运维 |

### SPI 自动加载 EmbeddingModel

```java
// 如果 classpath 中有 OpenAI 依赖，会自动加载
// 无需手动指定
EmbeddingModel model = EmbeddingModelLoader.load("text-embedding-3-small");

// 手动指定
EmbeddingModel model = new AllMiniLmL6CpuEmbeddingModel();
```

## 主题 2：Advanced RAG 组件

### QueryTransformer（查询重写）

```java
// 压缩查询（去除无关信息）
QueryTransformer transformer = new CompressingQueryTransformer(chatModel);

// 扩展查询（生成多个相关查询）
QueryTransformer transformer = new ExpandingQueryTransformer(chatModel, 3);

// 使用
Query query = Query.from("什么是 RAG？");
Collection<Query> transformed = transformer.transform(query);
```

### QueryRouter（多 retriever 路由）

```java
// 默认路由：所有查询都路由到指定 retriever
QueryRouter router = QueryRouter.builder()
    .defaultRetriever(retriever1)
    .build();

// 条件路由：根据查询内容选择 retriever
QueryRouter router = QueryRouter.builder()
    .registerRetriever(query -> query.text().contains("技术"), techRetriever)
    .registerRetriever(query -> query.text().contains("业务"), businessRetriever)
    .defaultRetriever(defaultRetriever)
    .build();
```

### ContentAggregator（多结果聚合）

```java
// 默认聚合：去重 + 按相似度排序
ContentAggregator aggregator = new DefaultContentAggregator();

// 自定义聚合逻辑
ContentAggregator aggregator = new ContentAggregator() {
    @Override
    public List<Content> aggregate(Query query, Collection<Content> contents) {
        // 自定义去重、排序、过滤逻辑
        return contents.stream()
            .distinct()
            .sorted(Comparator.comparing(Content::score).reversed())
            .limit(5)
            .collect(Collectors.toList());
    }
};
```

### ContentEnricher（结果增强）

```java
// 为检索结果添加上下文
ContentEnricher enricher = new ContentEnricher() {
    @Override
    public Content enrich(Content content) {
        // 添加元数据、摘要、相关文档等
        return Content.from(
            content.textSegment(),
            content.metadata().put("source", "knowledge-base")
        );
    }
};
```

### RetrievalAugmentor 完整流水线

```java
RetrievalAugmentor augmentor = DefaultRetrievalAugmentor.builder()
    .queryTransformer(queryTransformer)
    .queryRouter(queryRouter)
    .contentRetriever(contentRetriever)
    .contentAggregator(contentAggregator)
    .contentInjector(contentInjector)
    .build();

// 注入到 AI Service
Assistant assistant = AiServices.builder(Assistant.class)
    .chatLanguageModel(model)
    .retrievalAugmentor(augmentor)
    .build();
```

## 主题 3：文档分块策略

### DocumentSplitter 默认按段落

```java
// 默认分块：按段落分割
DocumentSplitter splitter = new DocumentSplitters.defaultSplitter();

// 自定义分块
DocumentSplitter splitter = DocumentSplitters.recursive(
    1000,   // 最大 token 数
    200,    // 重叠 token 数
    new OpenAiTokenCountEstimator("gpt-4o-mini")
);
```

### 按 Token 数分块

```java
// 使用 Token 计数器
DocumentSplitter splitter = DocumentSplitters.recursive(
    500,    // 每块 500 token
    100,    // 重叠 100 token
    new OpenAiTokenCountEstimator("gpt-4o-mini")
);

// 使用字符数（近似）
DocumentSplitter splitter = DocumentSplitters.recursive(
    2000,   // 每块 2000 字符
    400     // 重叠 400 字符
);
```

### 语义完整性优先

```java
// 按语义边界分割（段落、句子）
DocumentSplitter splitter = DocumentSplitters.byParagraph()
    .withMaxParagraphLength(1000)
    .withOverlap(200);

// 按句子分割
DocumentSplitter splitter = DocumentSplitters.bySentence()
    .withMaxSentenceLength(200)
    .withOverlap(2);
```

### chunkOverlap 处理

```java
// 重叠确保上下文连续性
DocumentSplitter splitter = DocumentSplitters.recursive(
    1000,   // 块大小
    200,    // 重叠 200 token
    tokenEstimator
);

// 重叠策略：
// - 小重叠（10-20%）：减少冗余，适合长文档
// - 大重叠（20-30%）：保留上下文，适合技术文档
```

## 主题 4：EmbeddingModel 选型

### OpenAI 模型

```java
// text-embedding-3-small（推荐，性价比高）
EmbeddingModel model = new OpenAiEmbeddingModel(
    OpenAiEmbeddingModel.builder()
        .apiKey("sk-...")
        .modelName("text-embedding-3-small")
        .dimensions(1536)
        .build()
);

// text-embedding-3-large（最高质量）
EmbeddingModel model = new OpenAiEmbeddingModel(
    OpenAiEmbeddingModel.builder()
        .apiKey("sk-...")
        .modelName("text-embedding-3-large")
        .dimensions(3072)
        .build()
);
```

### 国内模型

```java
// BGE（智源）
EmbeddingModel model = new HuggingFaceEmbeddingModel(
    HuggingFaceEmbeddingModel.builder()
        .modelId("BAAI/bge-large-zh-v1.5")
        .build()
);

// M3E（Moka AI）
EmbeddingModel model = new HuggingFaceEmbeddingModel(
    HuggingFaceEmbeddingModel.builder()
        .modelId("moka-ai/m3e-base")
        .build()
);
```

### 本地模型

```java
// AllMiniLmL6 ONNX（推荐，无需 GPU）
EmbeddingModel model = new AllMiniLmL6CpuEmbeddingModel();

// 优势：
// - 无网络依赖
// - 无 API Key
// - 速度快（CPU 推理）
// - 维度 384，适合大多数场景
```

### 模型维度对检索质量影响

| 模型 | 维度 | 适用场景 | 质量 |
|------|------|----------|------|
| AllMiniLmL6 | 384 | 开发/中文短文本 | 中等 |
| text-embedding-3-small | 1536 | 通用场景 | 高 |
| text-embedding-3-large | 3072 | 高精度需求 | 最高 |
| BGE-large | 1024 | 中文专业场景 | 高 |

## 主题 5：EmbeddingStore 选型

### InMemoryEmbeddingStore（demo）

```java
EmbeddingStore<TextSegment> store = new InMemoryEmbeddingStore<>();
// 优势：零配置，快速启动
// 劣势：重启丢失，不适合生产
```

### Chroma / Milvus / Pinecone / Weaviate

```java
// Chroma（轻量级）
EmbeddingStore<TextSegment> store = new ChromaEmbeddingStore(
    "http://localhost:8000", "my-collection"
);

// Milvus（分布式，适合大规模）
EmbeddingStore<TextSegment> store = new MilvusEmbeddingStore(
    "http://localhost:19530", "my-collection"
);

// Pinecone（云服务）
EmbeddingStore<TextSegment> store = new PineconeEmbeddingStore(
    "api-key", "environment", "index-name"
);
```

### PostgreSQL pgvector

```java
EmbeddingStore<TextSegment> store = new PgVectorEmbeddingStore(
    "jdbc:postgresql://localhost:5432/mydb",
    "user",
    "password"
);
// 优势：已有 PostgreSQL 基础设施，SQL 查询能力
```

### Redis（轻量级）

```java
EmbeddingStore<TextSegment> store = new RedisEmbeddingStore(
    "redis://localhost:6379", "my-index"
);
// 优势：高性能，适合实时应用
```

### 国内方案

```java
// 阿里云向量检索
EmbeddingStore<TextSegment> store = new DashScopeEmbeddingStore(
    "api-key", "my-index"
);

// 腾讯云向量检索
EmbeddingStore<TextSegment> store = new TencentVectorDBEmbeddingStore(
    "api-key", "my-index"
);
```

## 主题 6：混合检索

### 向量 + BM25 关键词

```java
// 向量检索
ContentRetriever vectorRetriever = EmbeddingStoreContentRetriever.builder()
    .embeddingStore(vectorStore)
    .embeddingModel(model)
    .build();

// BM25 关键词检索
ContentRetriever bm25Retriever = new BM25ContentRetriever(
    invertedIndex,  // 倒排索引
    10              // top_k
);

// 组合检索
ContentRetriever hybridRetriever = new CompositeContentRetriever(
    vectorRetriever,
    bm25Retriever
);
```

### 加权融合

```java
// 按权重融合结果
ContentRetriever hybridRetriever = new WeightedCompositeContentRetriever(
    Map.of(
        vectorRetriever, 0.7,  // 向量权重 70%
        bm25Retriever, 0.3     // 关键词权重 30%
    )
);
```

### RRF（Reciprocal Rank Fusion）

```java
// RRF 融合算法
ContentRetriever hybridRetriever = new RRFCompositeContentRetriever(
    vectorRetriever,
    bm25Retriever,
    60  // RRF 常数 k
);

// RRF 公式：score = Σ 1/(k + rank_i)
// k=60 是常用值，平衡各检索器贡献
```

## 主题 7：用 @Tool 包装 RAG

### 何时用 ContentRetriever vs @Tool

```java
// ContentRetriever：自动注入到所有查询
Assistant assistant = AiServices.builder(Assistant.class)
    .chatLanguageModel(model)
    .contentRetriever(retriever)
    .build();

// @Tool：按需调用，更灵活
interface Assistant {
    @Tool("搜索知识库")
    String searchKnowledge(@P("查询内容") String query);
}

// 组合使用
Assistant assistant = AiServices.builder(Assistant.class)
    .chatLanguageModel(model)
    .contentRetriever(retriever)  // 默认检索
    .tools(new KnowledgeBaseTool())  // 额外工具
    .build();
```

### 灵活组合

```java
// 工具类封装 RAG
public class KnowledgeBaseTool {
    private final ContentRetriever retriever;
    
    public KnowledgeBaseTool(ContentRetriever retriever) {
        this.retriever = retriever;
    }
    
    @Tool("搜索技术文档")
    public String searchTechDocs(@P("技术问题") String query) {
        List<Content> contents = retriever.retrieve(
            Query.from(query)
        );
        return contents.stream()
            .map(Content::text)
            .collect(Collectors.joining("\n"));
    }
    
    @Tool("搜索业务文档")
    public String searchBusinessDocs(@P("业务问题") String query) {
        // 可以使用不同的 retriever 或过滤条件
        List<Content> contents = retriever.retrieve(
            Query.from(query, Metadata.from("category", "business"))
        );
        return contents.stream()
            .map(Content::text)
            .collect(Collectors.joining("\n"));
    }
}
```

## 与其他子 skill 关系

- **ai-services**：通过 ContentRetriever 注入 RAG 能力
- **langchain4j-models**：EmbeddingModel 与 ChatLanguageModel 配合
- **langchain4j-tools**：@Tool 包装 RAG 检索能力