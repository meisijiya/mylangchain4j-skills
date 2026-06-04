---
name: langchain4j-rag
description: Use when implementing RAG (Retrieval Augmented Generation) with langchain4j 1.15.1, including EmbeddingStore, EmbeddingModel, ContentRetriever, document loading, document splitting, hybrid retrieval, Easy RAG, Advanced RAG, QueryTransformer, QueryRouter, or knowledge base integration.
---

# LangChain4j RAG Skill

## Overview

LangChain4j 1.15.1 提供完整的 RAG（检索增强生成）解决方案，从简单的 Easy RAG 到复杂的 Advanced RAG 流水线。核心组件包括 EmbeddingStore（向量存储）、EmbeddingModel（嵌入模型）、ContentRetriever（内容检索器）和 RetrievalAugmentor（检索增强器）。

## When to Use

- 实现文档问答系统
- 构建知识库检索
- 需要向量相似度搜索
- 实现混合检索（向量+关键词）
- 处理多领域文档路由
- 优化检索质量（查询重写、结果聚合）

## Quick Reference

| 组件 | 用途 | 常用实现 |
|------|------|----------|
| EmbeddingStore | 存储向量 | InMemoryEmbeddingStore, Chroma, Milvus, pgvector |
| EmbeddingModel | 生成向量 | AllMiniLmL6CpuEmbeddingModel, OpenAI, BGE |
| ContentRetriever | 检索内容 | EmbeddingStoreContentRetriever |
| DocumentLoader | 加载文档 | FileSystemDocumentLoader, ClassPathDocumentLoader |
| DocumentSplitter | 分块文档 | DocumentSplitters.recursive() |
| QueryTransformer | 查询重写 | CompressingQueryTransformer, ExpandingQueryTransformer |
| QueryRouter | 多源路由 | 默认路由到指定 retriever |

## Core Pattern: Easy RAG 5 步最小可运行

```java
// 1. 加载文档
List<Document> docs = FileSystemDocumentLoader.loadDocuments("/path/to/docs");

// 2. 创建 EmbeddingStore
EmbeddingStore<TextSegment> store = new InMemoryEmbeddingStore<>();

// 3. 创建 EmbeddingModel
EmbeddingModel embModel = new AllMiniLmL6CpuEmbeddingModel();

// 4. 索引
EmbeddingStoreIngestor.ingest(docs, store);

// 5. 配置 AI Service
ContentRetriever retriever = EmbeddingStoreContentRetriever.builder()
    .embeddingStore(store)
    .embeddingModel(embModel)
    .maxResults(3)
    .build();

Assistant assistant = AiServices.builder(Assistant.class)
    .chatLanguageModel(model)
    .contentRetriever(retriever)
    .build();
```

## Implementation

### Easy RAG 快速开始
详见 [references/skeleton.md](references/skeleton.md)

### Advanced RAG 组件
- QueryTransformer：查询重写与压缩
- QueryRouter：多 retriever 路由
- ContentAggregator：多结果聚合
- ContentEnricher：结果增强
- RetrievalAugmentor：完整流水线配置

### 文档分块策略
- DocumentSplitter 默认按段落
- 按 Token 数分块（recursive）
- 语义完整性优先
- chunkOverlap 处理

### EmbeddingModel 选型
- OpenAI text-embedding-3-small/large
- 国内模型（BGE、智源、M3E）
- 本地模型（AllMiniLmL6 ONNX）
- 模型维度对检索质量影响

### EmbeddingStore 选型
- InMemoryEmbeddingStore（demo）
- Chroma / Milvus / Pinecone / Weaviate
- PostgreSQL pgvector
- Redis（轻量级）
- 国内方案：Milvus、阿里云向量检索

### 混合检索
- 向量 + BM25 关键词
- 加权融合
- RRF（Reciprocal Rank Fusion）

### 用 @Tool 包装 RAG
- 何时用 ContentRetriever vs @Tool
- 灵活组合

## Common Mistakes

1. SystemMessage 拼"请搜索"
2. 不分块整文档检索
3. 向量化未批处理
4. 检索 top_k 过大（噪音多）
5. EmbeddingModel 与查询语句不匹配
6. EmbeddingStore 维度不匹配
7. 文档未去重
8. 索引构建时阻塞
9. 没用 QueryRouter 处理多领域
10. 不更新索引（文档变更后）

## 与其他子 skill 关系

- **ai-services**：通过 ContentRetriever 注入 RAG 能力，实现文档问答
- **langchain4j-models**：EmbeddingModel 与 ChatLanguageModel 配合使用
- **langchain4j-tools**：@Tool 包装 RAG 检索能力，实现按需调用

## Real-World Impact

- **Easy RAG**：5 行代码实现文档问答
- **Advanced RAG**：通过查询重写、多源路由提升检索质量
- **混合检索**：结合向量语义与关键词精确匹配
- **生产级方案**：持久化存储、索引更新、多租户支持