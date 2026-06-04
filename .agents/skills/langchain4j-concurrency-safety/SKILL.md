---
name: langchain4j-concurrency-safety
description: Use when designing high-concurrency langchain4j applications with Java 21 virtual threads, multi-device user scenarios, ChatMemory thread safety, @MemoryId concurrent warnings, Per-Session locks, Redis persistence for memory, SSE stream backpressure, Token rate limiting (429), LLM timeout degradation, circuit breaker patterns, or any production deployment supporting > 100 QPS. Triggered by mentions of virtual thread, Pin, synchronized, ReentrantLock, ChatMemoryProvider, Per-Session, resilience4j, langchain4j-community-redis, doOnCancel, retry, exponential backoff, or concurrency issues in AI agent services.
---

# LangChain4j 高并发与线程安全

> ⚠️ **本子 skill 必读警告**（langchain4j 1.15.1 官方文档原文）：
>
> "AI Service should not be called concurrently for the same @MemoryId,
>  as it can lead to corrupted ChatMemory. Currently, AI Service does
>  not implement any mechanism to prevent concurrent calls for the same @MemoryId."
>
> **这意味着**：同一用户（多设备 / 多 Tab）的并发请求**必须**由开发者自行处理。

> 🎯 **核心目标**：让初级开发者也能写出**生产级高并发**的 langchain4j Agent 服务
> 🏷️ **版本基线**：Java **21+**（虚拟线程 GA）+ Spring Boot **3.5+**
> 📦 **关键依赖**：`langchain4j-community-redis` + `resilience4j-spring-boot3`

---

## 一、为什么这个子 skill 最重要？

### 1.1 三大并发陷阱

| 陷阱 | 触发条件 | 后果 |
|------|---------|------|
| **ChatMemory 数据竞争** | 同一 `@MemoryId` 并发调用 | 消息丢失、顺序错乱 |
| **虚拟线程 Pin** | `synchronized` 块内调阻塞 API | 失去虚拟线程并发优势 |
| **SSE 资源泄漏** | 客户端断开不取消 LLM | 浪费 Token、连接池耗尽 |

### 1.2 与其他子 skill 的关系

本子 skill 是**横切关注点**，与所有其他子 skill 并列：

```
所有子 skill 都涉及"在线服务" → 都可能高并发
  ↓
  → ai-services 的 @MemoryId 用法：必须了解 Per-Session 锁
  → streaming-sse 的 Flux 用法：必须了解 doOnCancel
  → memory-patterns 的 ChatMemoryStore：必须了解 Redis 选型
  → tools-and-mcp 的 @Tool 方法：必须了解 ReentrantLock
  → agents-advanced 的多 Agent：必须了解 Subagent 并发
```

---

## 二、渐进式三段式

### 第一段：极简骨架（虚拟线程 + Redis 持久化）

📂 详见 `references/skeleton.md`

**3 步启用**：
1. `application.yml` 启用 `spring.threads.virtual.enabled=true`
2. 引入 `langchain4j-community-redis` 依赖
3. 用 `RedisChatMemoryStore` 替代 `InMemoryChatMemoryStore`

### 第二段：高阶进阶（四大主题）

📂 详见 `references/advanced.md`

| 主题 | 内容 |
|------|------|
| **A. 虚拟线程配置** | Spring Boot 3.5+ 配置、Pin 风险点、ReentrantLock 替代 synchronized |
| **B. ChatMemory 线程安全** | Per-Session 锁、ConcurrentHashMap、Redis 持久化、乐观锁 |
| **C. 流式输出与背压** | SSE 中断处理、429 退避、Resilience4j 熔断、TTFT/TPS 监控 |
| **D. 典型并发场景修复** | 多设备同时问 / AI 思考被打断 / 长期记忆并发覆盖 / 流式中断 |

### 第三段：常见错误与修复

📂 详见 `references/pitfalls.md`

| 错误 | 触发条件 | 修复 |
|------|---------|------|
| 共享 InMemoryChatMemory + 多线程 | 多设备同时登录 | ChatMemoryProvider + Redis |
| synchronized 块内调 ChatModel | 虚拟线程 pin | 改用 ReentrantLock |
| 默认 InMemoryChatMemoryStore | 重启丢失 | 改用 RedisChatMemoryStore |
| SSE 无 doOnCancel | 客户端断开 | 取消 LLM 调用 |
| LLM 无超时 | 慢响应 | `timeout(30s)` + 降级 |
| 长期记忆无版本 | 并发覆盖 | 乐观锁 + 重试 |

---

## 三、四大并发主题速览

### 主题 A：虚拟线程配置

**核心原则**：Java 21+ 用 `Executors.newVirtualThreadPerTaskExecutor()`，避免 `synchronized` 改用 `ReentrantLock`。

```yaml
# application.yml
spring:
  threads:
    virtual:
      enabled: true
```

**Pin 风险**（langchain4j 1.15.1 内部）：
- `AbstractBedrockEmbeddingModel.getClient()` - DCL 模式
- `WebSocketMcpTransport.getWebSocket()` - synchronized 方法

**Workaround**：应用启动时预热客户端，避免首次请求 pin。

---

### 主题 B：ChatMemory 线程安全

**核心问题**：同 `@MemoryId` 并发调用 = 数据竞争。

**解决方案**：

| 场景 | 方案 | 实现 |
|------|------|------|
| 同一用户单设备 | ChatMemoryProvider | 默认内存实现即可 |
| 同一用户多设备（弱一致） | RedisChatMemoryStore | 引入 `langchain4j-community-redis` |
| 同一用户多设备（强一致） | Per-Session 锁 | 详见 advanced.md 主题 B |
| 长期记忆（用户偏好） | 乐观锁 + 版本号 | `updateWithOptimisticLock()` |

---

### 主题 C：流式输出与背压

**核心问题**：客户端断开后 LLM 仍在调用 = 浪费 Token。

**解决方案**：

```java
return streamingModel.stream(message)
    .doOnCancel(() -> {
        log.warn("客户端断开，取消 LLM 调用");
        // 实际取消逻辑
    })
    .timeout(Duration.ofSeconds(30))  // 超时
    .onErrorResume(e -> {
        // 降级响应
        return Flux.just("服务繁忙，请稍后重试");
    });
```

**429 限流处理**：
```java
RetryConfig retryConfig = RetryConfig.custom()
    .maxAttempts(3)
    .intervalFunction(IntervalFunction.ofExponentialBackoff(1000, 2))  // 1s, 2s, 4s
    .retryExceptions(OpenAIException.class)
    .build();
```

---

### 主题 D：四大典型场景修复

| 场景 | 症状 | 修复方案 |
|------|------|---------|
| 1. 多设备同时问 | "我在手机问了，电脑的回答是错的" | Per-Session 锁 + Redis |
| 2. AI 思考被打断 | "消息发送顺序错乱" | 优先级队列 + 锁 |
| 3. 长期记忆并发覆盖 | "我设的偏好丢了" | 乐观锁 + 版本号 |
| 4. 流式中断 | "客户端断开但服务器还在调 LLM" | doOnCancel 取消 |

详见 `references/advanced.md` 主题 D。

---

## 四、并发能力数据

| 场景 | 传统线程池（200 线程） | 虚拟线程（1000 并发） |
|------|----------------------|---------------------|
| 并发能力 | 受限于线程池大小 | 1000+ 并发 |
| 内存占用 | 200 × ~1MB = ~200MB | 1000 × ~1KB = ~1MB |
| 上下文切换 | OS 内核态，微秒级 | JVM 用户态，纳秒级 |
| 吞吐量 | ~200 QPS | ~1000+ QPS |
| P99 延迟 | ~10s（排队） | ~2.5s（无排队） |

**结论**：虚拟线程是 Java 21+ 处理 LLM I/O 密集型并发的最佳方案。

---

## 五、监控与可观测性

### 5.1 关键指标

| 指标 | 含义 | 告警阈值 |
|------|------|---------|
| TTFT (Time To First Token) | 首 token 延迟 | P95 > 2s |
| TPS (Tokens Per Second) | token 生成速率 | < 20 tokens/s |
| LLM 调用成功率 | 成功/总调用 | < 99% |
| Token 消耗量 | 每请求 token 数 | 异常增长 |
| 队列深度 | 等待处理的请求数 | > 100 |
| 内存使用 | JVM 堆 + 非堆 | > 80% |

### 5.2 监控栈

```
OpenTelemetry SDK → OTLP Collector → Prometheus + Grafana
                                       ↓
                                   Jaeger / Tempo（trace）
```

**LangChain4j 集成**：
- `langchain4j-micrometer-metrics` — 指标采集
- `langchain4j-observation` — OpenTelemetry Tracing

---

## 六、与其他子 skill 的关系

| 子 skill | 并发安全关注点 |
|---------|--------------|
| ai-services | `@MemoryId` 不能并发 |
| streaming-sse | SSE 中断处理、超时 |
| memory-patterns | ChatMemoryStore 选型、Provider 隔离 |
| tools-and-mcp | Tool 方法内避免 synchronized |
| agents-advanced | Subagent 并发限制 |
| springboot-setup | 虚拟线程配置、BOM 统一 |

**本子 skill 8 是"横向支撑"**：所有其他子 skill 都引用本子 skill 的并发安全规则。

---

## 七、必读引用

- 📂 [极简骨架](./references/skeleton.md)：虚拟线程 + Redis 最小配置
- 📂 [高阶进阶](./references/advanced.md)：四大主题详解
- 📂 [常见错误](./references/pitfalls.md)：并发反模式修复
- 📂 [主 skill 反模式黑名单 - 并发层级](../langchain4j-springboot-master/references/anti-patterns.md#类别-4并发与安全层级反模式-绝对禁止-)
- 📂 [主 skill 决策树 - 决策点 10/13](../langchain4j-springboot-master/references/decision-tree.md)
- 📂 [springboot3-skill 协同指南](../langchain4j-springboot-master/references/springboot3-compatibility.md)

---

## 八 🤝 springboot3-skill 协同：虚拟线程配置

> 当 springboot3-skill 加载时，**永远不要自己配线程池**——直接依赖 springboot3-skill 的 `spring.threads.virtual.enabled=true`。详见 `../langchain4j-springboot-master/references/springboot3-compatibility.md` 的 JC-7 / JC-8。

### 8.1 核心规则

```text
✅ 永远依赖 springboot3-skill 提供的 spring.threads.virtual.enabled=true
❌ 不自己配 Executors.newFixedThreadPool
❌ 不在 @Tool / @AiService 调 ChatModel 时写 synchronized
```

### 8.2 application.yml（springboot3-skill 标准）

```yaml
spring:
  threads:
    virtual:
      enabled: true
```

### 8.3 4 大并发场景的协同修复

| 场景 | 本 skill 反模式 | springboot3-skill 协同修复 |
|------|---------------|--------------------------|
| @MemoryId 并发 | 共享 ChatMemory | 依赖 springboot3-skill 提供的 userId 隔离 |
| 同步调用 ChatModel | synchronized 块 | 用 ReentrantLock（不 Pin 载体线程） |
| SSE 长连接 | 平台线程池 | springboot3-skill 必开虚拟线程 |
| Redis 持久化 | 连接池手动管理 | 用 Lettuce（spring-boot-starter-data-redis 默认） |

### 8.4 ⚠️ 必须隔离到平台线程池的场景

> 这是 springboot3-skill 协同补充（来自 `compatibility.md` §7）。

| 场景 | 原因 | 实现 |
|------|------|------|
| 文档解析（PDF/HTML/Word） | CPU 密集，钉住虚拟线程 | 隔离 `Executors.newFixedThreadPool(4)` |
| 嵌入模型批量向量化（> 1000 段） | 阻塞 API + 长耗时 | `@Async("documentParsingExecutor")` |
| 长期记忆检索（PGVector 全表扫描） | DB 阻塞 | 异步分页 |

**完整示例**：

```java
@Bean("documentParsingExecutor")
public Executor documentParsingExecutor() {
    return Executors.newFixedThreadPool(4);  // 平台线程池
}

@Service
@RequiredArgsConstructor
public class DocumentIngestionService {
    @Qualifier("documentParsingExecutor")
    private final Executor parsingExecutor;

    public void ingest(List<Document> docs) {
        // 解析在平台线程（不钉住虚拟线程）
        parsingExecutor.execute(() -> parseAndEmbed(docs));
    }
}
```

### 8.5 虚拟线程安全清单（与 springboot3-skill 协同）

| 场景 | 安全性 | 说明 |
|------|--------|------|
| 普通 Chat 调用 | ✅ | HTTP I/O 密集，自动 yield |
| 流式输出（`Flux<String>`） | ✅ | Reactor 链路非阻塞 |
| Embedding 调用 | ✅ | HTTP 为主 |
| Token 计数 | ✅ | 纯计算 |
| 提示词加载（ClassPathResource） | ✅ | 文件 I/O，虚拟线程友好 |
| ⚠️ 文档解析 | ❌ → 隔离 | CPU 密集 |
| ⚠️ 嵌入模型批处理 | ❌ → 隔离 | 阻塞 API + 长耗时 |

---

**接下来阅读顺序**：
1. 快速浏览 `skeleton.md` 跑通虚拟线程
2. 深入 `advanced.md` 主题 B（CChatMemory 线程安全）
3. 按需阅读主题 A/C/D
4. 出问题对照 `pitfalls.md` 修复
5. 跟 springboot3-skill 协同时必读 `springboot3-compatibility.md` 的 §7
