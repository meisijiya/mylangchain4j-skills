# Easy RAG 5 步最小可运行

## 概述

Easy RAG 是 langchain4j 提供的最简 RAG 实现方式，只需 5 步即可完成文档问答系统。适合快速原型和演示。

## 完整代码示例

```java
import dev.langchain4j.data.document.Document;
import dev.langchain4j.data.document.FileSystemDocumentLoader;
import dev.langchain4j.data.segment.TextSegment;
import dev.langchain4j.model.embedding.EmbeddingModel;
import dev.langchain4j.model.embedding.AllMiniLmL6CpuEmbeddingModel;
import dev.langchain4j.store.embedding.EmbeddingStore;
import dev.langchain4j.store.embedding.inmemory.InMemoryEmbeddingStore;
import dev.langchain4j.rag.content.retriever.EmbeddingStoreContentRetriever;
import dev.langchain4j.service.AiServices;
import dev.langchain4j.model.chat.ChatLanguageModel;

import java.util.List;

// 定义 AI Service 接口
interface Assistant {
    String chat(String userMessage);
}

public class EasyRagExample {
    public static void main(String[] args) {
        // 1. 加载文档
        List<Document> documents = FileSystemDocumentLoader.loadDocuments("/path/to/docs");
        
        // 2. 创建 EmbeddingStore（内存级，重启丢失）
        EmbeddingStore<TextSegment> embeddingStore = new InMemoryEmbeddingStore<>();
        
        // 3. 创建 EmbeddingModel（本地 ONNX 模型，无需 API Key）
        EmbeddingModel embeddingModel = new AllMiniLmL6CpuEmbeddingModel();
        
        // 4. 索引文档到 EmbeddingStore
        EmbeddingStoreIngestor.ingest(documents, embeddingStore);
        
        // 5. 配置 AI Service 并注入 ContentRetriever
        ContentRetriever contentRetriever = EmbeddingStoreContentRetriever.builder()
                .embeddingStore(embeddingStore)
                .embeddingModel(embeddingModel)
                .maxResults(3)  // 最多返回 3 个相关片段
                .minScore(0.5)  // 最小相似度阈值
                .build();
        
        Assistant assistant = AiServices.builder(Assistant.class)
                .chatLanguageModel(chatModel)  // 你的 ChatLanguageModel
                .contentRetriever(contentRetriever)
                .build();
        
        // 使用
        String answer = assistant.chat("什么是 RAG？");
        System.out.println(answer);
    }
}
```

## 关键步骤详解

### 步骤 1：加载文档

```java
// 从文件系统加载
List<Document> docs = FileSystemDocumentLoader.loadDocuments("/path/to/docs");

// 从 classpath 加载
List<Document> docs = ClassPathDocumentLoader.loadDocuments("docs");

// 递归加载子目录
List<Document> docs = FileSystemDocumentLoader.loadDocumentsRecursively(
    "/path/to/docs",
    path -> path.toString().endsWith(".txt")  // 只加载 .txt 文件
);
```

### 步骤 2：选择 EmbeddingStore

```java
// 内存级（开发/测试用）
EmbeddingStore<TextSegment> store = new InMemoryEmbeddingStore<>();

// Chroma（轻量级持久化）
EmbeddingStore<TextSegment> store = new ChromaEmbeddingStore(
    "http://localhost:8000", "my-collection"
);

// PostgreSQL pgvector
EmbeddingStore<TextSegment> store = new PgVectorEmbeddingStore(
    "jdbc:postgresql://localhost:5432/mydb", "user", "password"
);
```

### 步骤 3：选择 EmbeddingModel

```java
// 本地模型（无需 API Key，适合开发）
EmbeddingModel model = new AllMiniLmL6CpuEmbeddingModel();

// OpenAI（需要 API Key）
EmbeddingModel model = new OpenAiEmbeddingModel(
    OpenAiEmbeddingModel.builder()
        .apiKey("sk-...")
        .modelName("text-embedding-3-small")
        .build()
);
```

### 步骤 4：索引文档

```java
// 简单索引（默认分块）
EmbeddingStoreIngestor.ingest(docs, store);

// 自定义分块（推荐）
EmbeddingStoreIngestor ingestor = EmbeddingStoreIngestor.builder()
    .documentSplitter(DocumentSplitters.recursive(
        1000,   // 每块最大 token 数
        200,    // 重叠 token 数
        new OpenAiTokenCountEstimator("gpt-4o-mini")
    ))
    .embeddingModel(model)
    .embeddingStore(store)
    .build();

IngestionResult result = ingestor.ingest(docs);
```

### 步骤 5：配置 ContentRetriever

```java
ContentRetriever retriever = EmbeddingStoreContentRetriever.builder()
    .embeddingStore(store)
    .embeddingModel(model)
    .maxResults(5)      // 返回最多 5 个结果
    .minScore(0.7)      // 最小相似度 0.7
    .build();
```

## 常见问题

### Q1: 文档加载失败
检查文件路径和权限，确保 DocumentParser 能正确解析文件格式。

### Q2: 向量化速度慢
- 使用本地模型（AllMiniLmL6）避免网络延迟
- 批处理文档：`EmbeddingStoreIngestor.ingest(docs, store)` 内部已优化

### Q3: 检索结果不相关
- 调整 `maxResults` 和 `minScore`
- 检查分块策略是否合理
- 确认 EmbeddingModel 与文档语言匹配

## 下一步

- 查看 [advanced.md](advanced.md) 了解 Advanced RAG 组件
- 查看 [pitfalls.md](pitfalls.md) 避免常见错误