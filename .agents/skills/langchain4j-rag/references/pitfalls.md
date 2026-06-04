# LangChain4j RAG 10 大常见错误

## 1. SystemMessage 拼"请搜索"

**错误示例：**
```java
// ❌ 错误：在 SystemMessage 中硬编码搜索指令
SystemMessage systemMessage = new SystemMessage(
    "你是一个助手。请根据以下内容回答问题：\n" + retrievedContent
);

// ❌ 错误：让模型自己决定是否搜索
SystemMessage systemMessage = new SystemMessage(
    "如果需要，请搜索知识库回答问题。"
);
```

**正确做法：**
```java
// ✅ 正确：让 ContentRetriever 自动处理检索
Assistant assistant = AiServices.builder(Assistant.class)
    .chatLanguageModel(model)
    .contentRetriever(retriever)  // 自动检索并注入
    .build();

// SystemMessage 只定义角色和行为
SystemMessage systemMessage = new SystemMessage(
    "你是一个专业的技术助手，基于提供的文档回答问题。"
);
```

**为什么错：** 模型无法真正"搜索"，它只能处理注入的内容。让 ContentRetriever 自动处理检索更可靠。

## 2. 不分块整文档检索

**错误示例：**
```java
// ❌ 错误：整文档作为单个 TextSegment
List<Document> docs = FileSystemDocumentLoader.loadDocuments("/path/to/docs");
for (Document doc : docs) {
    TextSegment segment = TextSegment.from(doc.text());
    embeddingStore.add(segment, embeddingModel.embed(segment).content());
}
```

**正确做法：**
```java
// ✅ 正确：使用 DocumentSplitter 分块
EmbeddingStoreIngestor ingestor = EmbeddingStoreIngestor.builder()
    .documentSplitter(DocumentSplitters.recursive(
        1000,   // 每块 1000 token
        200,    // 重叠 200 token
        new OpenAiTokenCountEstimator("gpt-4o-mini")
    ))
    .embeddingModel(embeddingModel)
    .embeddingStore(embeddingStore)
    .build();

IngestionResult result = ingestor.ingest(docs);
```

**为什么错：** 
- 整文档向量化会丢失语义细节
- 检索时返回无关内容
- Token 限制导致信息截断

## 3. 向量化未批处理

**错误示例：**
```java
// ❌ 错误：逐个向量化，速度慢
for (TextSegment segment : segments) {
    Embedding embedding = embeddingModel.embed(segment).content();
    embeddingStore.add(segment, embedding);
}
```

**正确做法：**
```java
// ✅ 正确：批量向量化
List<TextSegment> segments = ...;
List<Embedding> embeddings = embeddingModel.embedAll(segments).content();
embeddingStore.addAll(segments, embeddings);

// 或使用 EmbeddingStoreIngestor（内部已优化）
EmbeddingStoreIngestor.ingest(docs, embeddingStore);
```

**为什么错：**
- 逐个处理增加网络延迟（API 模型）
- 无法利用 GPU 并行计算
- 速度慢 10-100 倍

## 4. 检索 top_k 过大（噪音多）

**错误示例：**
```java
// ❌ 错误：返回太多结果
ContentRetriever retriever = EmbeddingStoreContentRetriever.builder()
    .embeddingStore(store)
    .embeddingModel(model)
    .maxResults(20)  // 太多噪音
    .build();
```

**正确做法：**
```java
// ✅ 正确：合理设置 top_k
ContentRetriever retriever = EmbeddingStoreContentRetriever.builder()
    .embeddingStore(store)
    .embeddingModel(model)
    .maxResults(5)      // 通常 3-5 个足够
    .minScore(0.7)      // 设置最小相似度阈值
    .build();
```

**为什么错：**
- 低相关度结果干扰模型判断
- 增加 token 消耗
- 降低回答质量

## 5. EmbeddingModel 与查询语句不匹配

**错误示例：**
```java
// ❌ 错误：中文查询用英文模型
EmbeddingModel model = new OpenAiEmbeddingModel(
    OpenAiEmbeddingModel.builder()
        .apiKey("sk-...")
        .modelName("text-embedding-3-small")  // 英文优化
        .build()
);

// 查询中文文档
Query query = Query.from("什么是 RAG？");
```

**正确做法：**
```java
// ✅ 正确：匹配语言
// 中文文档用中文模型
EmbeddingModel model = new HuggingFaceEmbeddingModel(
    HuggingFaceEmbeddingModel.builder()
        .modelId("BAAI/bge-large-zh-v1.5")  // 中文优化
        .build()
);

// 或使用多语言模型
EmbeddingModel model = new OpenAiEmbeddingModel(
    OpenAiEmbeddingModel.builder()
        .apiKey("sk-...")
        .modelName("text-embedding-3-small")  // 多语言支持
        .build()
);
```

**为什么错：**
- 不同模型对不同语言的向量化效果差异大
- 英文模型处理中文可能产生低质量向量
- 检索效果差

## 6. EmbeddingStore 维度不匹配

**错误示例：**
```java
// ❌ 错误：模型维度与存储不匹配
EmbeddingModel model = new OpenAiEmbeddingModel(
    OpenAiEmbeddingModel.builder()
        .apiKey("sk-...")
        .modelName("text-embedding-3-small")
        .dimensions(1536)  // 1536 维
        .build()
);

// 但 pgvector 表定义为 768 维
String sql = "CREATE TABLE embeddings (vector FLOAT[768])";
```

**正确做法：**
```java
// ✅ 正确：确保维度一致
EmbeddingModel model = new OpenAiEmbeddingModel(
    OpenAiEmbeddingModel.builder()
        .apiKey("sk-...")
        .modelName("text-embedding-3-small")
        .dimensions(1536)
        .build()
);

// pgvector 表定义匹配
String sql = "CREATE TABLE embeddings (vector FLOAT[1536])";

// 或使用支持自动维度的存储
EmbeddingStore<TextSegment> store = new ChromaEmbeddingStore(...);  // 自动处理
```

**为什么错：**
- 维度不匹配导致存储失败
- 检索时产生错误
- 数据损坏

## 7. 文档未去重

**错误示例：**
```java
// ❌ 错误：重复加载相同文档
List<Document> docs1 = FileSystemDocumentLoader.loadDocuments("/path/to/docs");
List<Document> docs2 = FileSystemDocumentLoader.loadDocuments("/path/to/docs");  // 重复
EmbeddingStoreIngestor.ingest(docs1, store);
EmbeddingStoreIngestor.ingest(docs2, store);  // 重复索引
```

**正确做法：**
```java
// ✅ 正确：去重后索引
List<Document> docs = FileSystemDocumentLoader.loadDocuments("/path/to/docs");

// 按文件名去重
List<Document> uniqueDocs = docs.stream()
    .collect(Collectors.toMap(
        doc -> doc.metadata().get("file_name"),
        doc -> doc,
        (existing, replacement) -> existing
    ))
    .values()
    .stream()
    .collect(Collectors.toList());

EmbeddingStoreIngestor.ingest(uniqueDocs, store);
```

**为什么错：**
- 重复内容占用存储空间
- 检索时返回重复结果
- 降低检索效率

## 8. 索引构建时阻塞

**错误示例：**
```java
// ❌ 错误：同步阻塞主线程
public void initialize() {
    List<Document> docs = FileSystemDocumentLoader.loadDocuments("/path/to/docs");
    EmbeddingStoreIngestor.ingest(docs, store);  // 阻塞，可能耗时数分钟
    // 应用启动延迟
}
```

**正确做法：**
```java
// ✅ 正确：异步构建索引
public void initialize() {
    CompletableFuture.runAsync(() -> {
        List<Document> docs = FileSystemDocumentLoader.loadDocuments("/path/to/docs");
        EmbeddingStoreIngestor.ingest(docs, store);
    });
    
    // 应用立即启动，索引在后台构建
}

// 或使用启动时检查
public void initialize() {
    if (store.isEmpty()) {
        // 首次启动，构建索引
        buildIndexAsync();
    } else {
        // 已有索引，直接使用
    }
}
```

**为什么错：**
- 应用启动延迟
- 用户体验差
- 可能超时失败

## 9. 没用 QueryRouter 处理多领域

**错误示例：**
```java
// ❌ 错误：所有查询都用同一个 retriever
ContentRetriever techRetriever = ...;  // 技术文档
ContentRetriever businessRetriever = ...;  // 业务文档

// 只用一个，忽略另一个
Assistant assistant = AiServices.builder(Assistant.class)
    .chatLanguageModel(model)
    .contentRetriever(techRetriever)  // 业务问题无法回答
    .build();
```

**正确做法：**
```java
// ✅ 正确：使用 QueryRouter 路由
QueryRouter router = QueryRouter.builder()
    .registerRetriever(
        query -> query.text().contains("技术") || query.text().contains("代码"),
        techRetriever
    )
    .registerRetriever(
        query -> query.text().contains("业务") || query.text().contains("销售"),
        businessRetriever
    )
    .defaultRetriever(techRetriever)  // 默认路由
    .build();

Assistant assistant = AiServices.builder(Assistant.class)
    .chatLanguageModel(model)
    .queryRouter(router)
    .build();
```

**为什么错：**
- 无法处理多领域查询
- 检索结果不相关
- 系统扩展性差

## 10. 不更新索引（文档变更后）

**错误示例：**
```java
// ❌ 错误：文档更新后不重新索引
// 初始索引
EmbeddingStoreIngestor.ingest(docs, store);

// 文档更新了
List<Document> updatedDocs = FileSystemDocumentLoader.loadDocuments("/path/to/docs");
// 但没有重新索引，检索结果还是旧的
```

**正确做法：**
```java
// ✅ 正确：实现索引更新策略
public class IndexManager {
    private final EmbeddingStore<TextSegment> store;
    private final EmbeddingStoreIngestor ingestor;
    
    // 策略 1：全量重建
    public void rebuildIndex() {
        store.removeAll();  // 清空旧索引
        List<Document> docs = FileSystemDocumentLoader.loadDocuments("/path/to/docs");
        ingestor.ingest(docs, store);
    }
    
    // 策略 2：增量更新
    public void updateIndex(String filePath) {
        // 检查文件是否已索引
        MetadataFilter filter = MetadataFilter.from("file_path", filePath);
        List<Metadata> existing = store.findMetadata(filter);
        
        if (existing.isEmpty()) {
            // 新文件，添加索引
            Document doc = FileSystemDocumentLoader.loadDocument(filePath);
            ingestor.ingest(List.of(doc), store);
        } else {
            // 文件已存在，更新索引
            store.remove(filter);  // 移除旧索引
            Document doc = FileSystemDocumentLoader.loadDocument(filePath);
            ingestor.ingest(List.of(doc), store);
        }
    }
    
    // 策略 3：定时同步
    @Scheduled(fixedRate = 3600000)  // 每小时
    public void syncIndex() {
        // 比较文件修改时间与索引时间
        // 更新变更的文件
    }
}
```

**为什么错：**
- 检索结果过时
- 用户获取错误信息
- 系统不可靠

## 总结：反模式清单

| 错误 | 症状 | 解决方案 |
|------|------|----------|
| SystemMessage 拼"请搜索" | 模型无法真正搜索 | 使用 ContentRetriever |
| 不分块整文档检索 | 检索结果不相关 | 使用 DocumentSplitter |
| 向量化未批处理 | 速度慢 | 使用 embedAll() 或 Ingestor |
| 检索 top_k 过大 | 噪音多，回答质量差 | 设置合理 maxResults 和 minScore |
| EmbeddingModel 不匹配 | 检索效果差 | 匹配文档语言 |
| EmbeddingStore 维度不匹配 | 存储失败 | 确保维度一致 |
| 文档未去重 | 重复结果 | 去重后索引 |
| 索引构建阻塞 | 启动延迟 | 异步构建 |
| 没用 QueryRouter | 多领域处理差 | 实现路由逻辑 |
| 不更新索引 | 结果过时 | 实现更新策略 |

## 与主 skill 反模式黑名单交叉引用

本 pitfalls 与主 skill 的反模式黑名单互补：
- **主 skill**：关注代码质量、架构设计
- **本 pitfalls**：专注 RAG 特定问题

共同原则：
1. **不要硬编码**：检索逻辑应配置化
2. **不要阻塞**：异步处理耗时操作
3. **不要忽略边界**：维度、语言、格式匹配
4. **不要假设不变**：文档会变更，索引需更新