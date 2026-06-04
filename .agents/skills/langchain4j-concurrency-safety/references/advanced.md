# 高并发高阶进阶（四大主题）

---

## 主题 A：虚拟线程配置

### A.1 Spring Boot 3.5+ 启用虚拟线程

```yaml
spring:
  threads:
    virtual:
      enabled: true
```

**生效范围**：
- Tomcat/Jetty Servlet 容器（HTTP 请求处理）
- Spring MVC `@Controller` / `@RestController` 方法
- `SimpleAsyncTaskExecutor`（`@Async` 默认）
- `RestClient` HTTP 客户端

### A.2 StreamingChatModel 显式注入虚拟线程执行器

```java
@Configuration
public class VirtualThreadConfig {
    @Bean
    public ExecutorService streamingExecutor() {
        return Executors.newVirtualThreadPerTaskExecutor();
    }
}

@Bean
public StreamingChatModel streamingModel(ExecutorService streamingExecutor) {
    return OpenAiStreamingChatModel.builder()
        .apiKey(System.getenv("OPENAI_API_KEY"))
        .modelName("gpt-4o")
        .executor(streamingExecutor)  // ← 流式回调用虚拟线程
        .build();
}
```

### A.3 Pin 风险（必须避免）

**Pin 机制**：当虚拟线程持有 `synchronized` 锁时，JVM 会将虚拟线程"钉"在载体线程上，阻止卸载。

**langchain4j 1.15.1 内部 Pin 风险点**：

| 文件 | 用法 | 风险等级 |
|------|------|---------|
| `AbstractBedrockEmbeddingModel.java` | `synchronized (this)` DCL | 🔴 高 |
| `WebSocketMcpTransport.java` | `private synchronized WebSocket getWebSocket()` | 🟡 中 |
| `McpOperationHandler.java` | `public synchronized void cancelAllPendingOperations()` | 🟡 中 |

**典型 Pin 代码**（`AbstractBedrockEmbeddingModel:86-92`）：
```java
public BedrockRuntimeClient getClient() {
    if (client == null) {
        synchronized (this) {  // 🔴 DCL 模式，会 pin 载体线程
            if (client == null) {
                client = initClient();  // 网络 I/O
            }
        }
    }
    return client;
}
```

**Workaround（应用启动时预热）**：
```java
@SpringBootApplication
public class App implements CommandLineRunner {
    @Autowired AbstractBedrockEmbeddingModel bedrockModel;
    
    @Override
    public void run(String... args) {
        bedrockModel.getClient();  // 触发懒初始化，避开运行时 pin
    }
}
```

### A.4 业务代码：synchronized → ReentrantLock

**❌ Pin 风险代码**：
```java
@Service
public class BadService {
    public synchronized String chat(String message) {
        return chatModel.chat(message);  // pin 载体线程
    }
}
```

**✅ ReentrantLock 替代**：
```java
@Service
public class GoodService {
    private final ReentrantLock lock = new ReentrantLock();
    
    public String chat(String message) {
        lock.lock();
        try {
            return chatModel.chat(message);
        } finally {
            lock.unlock();
        }
    }
}
```

**更优：无锁设计**（推荐）：
```java
@Service
public class BestService {
    public String chat(String message) {
        return chatModel.chat(message);  // 让虚拟线程自然处理
    }
}
```

### A.5 Pin 检测

启动参数：
```bash
java -Djdk.tracePinnedThreads=short -jar app.jar
```

输出示例：
```
Thread[<carrier>,5,main] was pinned for 32 ms
at dev.langchain4j.model.bedrock.AbstractBedrockEmbeddingModel.getClient(AbstractBedrockEmbeddingModel.java:86)
```

**应对**：
- 看到 Pin → 用 ReentrantLock 或预热
- JDK 25+ Pin 问题自动修复

---

## 主题 B：ChatMemory 线程安全

### B.1 官方警告

> "AI Service should not be called concurrently for the same @MemoryId,
>  as it can lead to corrupted ChatMemory."

### B.2 数据竞争场景

```
T1: Device A 读 messages()  → [msg1, msg2]
T2: Device B 读 messages()  → [msg1, msg2]   (相同版本)
T3: Device A 写 updateMessages() → [msg1, msg2, msg3]
T4: Device B 写 updateMessages() → [msg1, msg2, msg4]  (覆盖 msg3！)
```

**结果**：Device A 的消息丢失。

### B.3 方案 1：Per-Session 锁（强一致）

```java
public class PerSessionLockManager {
    private final ConcurrentHashMap<String, ReentrantLock> locks = new ConcurrentHashMap<>();
    
    public <T> T executeWithSessionLock(String memoryId, Supplier<T> operation) {
        ReentrantLock lock = locks.computeIfAbsent(memoryId, k -> new ReentrantLock());
        lock.lock();
        try {
            return operation.get();
        } finally {
            lock.unlock();
        }
    }
    
    public <T> T executeWithSessionLock(String memoryId, Supplier<T> operation, 
                                          long timeoutMs) throws TimeoutException {
        ReentrantLock lock = locks.computeIfAbsent(memoryId, k -> new ReentrantLock());
        try {
            if (!lock.tryLock(timeoutMs, TimeUnit.MILLISECONDS)) {
                throw new TimeoutException("Lock timeout for memoryId: " + memoryId);
            }
            try {
                return operation.get();
            } finally {
                lock.unlock();
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new RuntimeException(e);
        }
    }
}
```

**集成 AI Service**：
```java
@AiService
public interface Assistant {
    String chat(@MemoryId String sessionId, @UserMessage String msg);
}

@Configuration
public class AiServiceConfig {
    @Bean
    public Assistant assistant(ChatModel model, PerSessionLockManager lockManager) {
        return new AssistantWithLock(model, lockManager);  // 自定义代理
    }
}
```

### B.4 方案 2：Redis 持久化（弱一致）

```java
@Configuration
public class MemoryConfig {
    @Bean
    public RedisChatMemoryStore redisStore() {
        return RedisChatMemoryStore.builder()
            .host("localhost")
            .port(6379)
            .ttl(3600L)
            .prefix("chat:")
            .build();
    }
    
    @Bean
    public ChatMemoryProvider provider(RedisChatMemoryStore store) {
        return memoryId -> MessageWindowChatMemory.builder()
            .id(memoryId)
            .maxMessages(20)
            .chatMemoryStore(store)
            .build();
    }
}
```

**适用场景**：
- 弱一致可接受（多设备偶尔丢一两条消息）
- 不希望加锁影响吞吐
- 生产环境首选

### B.5 方案 3：长期记忆（用户偏好/画像）

**问题**：用户偏好并发更新会被覆盖。

**方案**：乐观锁 + 版本号

```java
public class OptimisticLockMemoryStore {
    private final ConcurrentHashMap<String, VersionedMemory> store = new ConcurrentHashMap<>();
    
    public UpdateResult updateWithOptimisticLock(String key, String newData, 
                                                   int expectedVersion) {
        return store.compute(key, (k, existing) -> {
            if (existing == null) {
                if (expectedVersion == 0) {
                    return new VersionedMemory(newData, 1);
                }
                throw new VersionConflictException("Expected 0, got null");
            }
            if (existing.version != expectedVersion) {
                throw new VersionConflictException(
                    "Expected " + expectedVersion + ", got " + existing.version);
            }
            return new VersionedMemory(newData, existing.version + 1);
        });
    }
    
    public void updateWithRetry(String key, String newData, int maxRetries) {
        for (int i = 0; i < maxRetries; i++) {
            try {
                VersionedMemory current = getWithVersion(key);
                updateWithOptimisticLock(key, newData, current.version);
                return;
            } catch (VersionConflictException e) {
                if (i == maxRetries - 1) throw e;
                try {
                    Thread.sleep(10 * (i + 1));
                } catch (InterruptedException ie) {
                    Thread.currentThread().interrupt();
                    throw new RuntimeException(ie);
                }
            }
        }
    }
    
    public VersionedMemory getWithVersion(String key) {
        VersionedMemory vm = store.get(key);
        if (vm == null) return new VersionedMemory("", 0);
        return vm;
    }
}

record VersionedMemory(String data, int version) {}
```

### B.6 ChatMemory 选型决策

| 场景 | 方案 | 选型 |
|------|------|------|
| 单用户单设备 demo | InMemory | ❌ 不推荐生产 |
| 单用户多设备（弱一致） | Redis Store | ✅ 推荐 |
| 单用户多设备（强一致） | Per-Session 锁 | ✅ 复杂场景 |
| 长期记忆（用户偏好） | 乐观锁 | ✅ 必选 |
| 分布式集群 | Redis Store | ✅ 跨实例共享 |

---

## 主题 C：流式输出与背压

### C.1 SSE 连接断开处理（必须）

**❌ 不处理**：
```java
@GetMapping(value = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<String> stream(@RequestParam String message) {
    return streamingModel.stream(message);  // 客户端断开仍继续
}
```

**✅ 完整处理**：
```java
@GetMapping(value = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<String> stream(@RequestParam String message) {
    return streamingModel.stream(message)
        .doOnCancel(() -> {
            log.warn("客户端断开，取消 LLM 调用");
            // 实际实现：streamingModel.cancel(streamId);
        })
        .doOnTerminate(() -> {
            // 资源清理
        })
        .doOnError(e -> log.error("Stream error", e));
}
```

### C.2 429 限流（指数退避 + Retry-After）

```java
RetryConfig retryConfig = RetryConfig.custom()
    .maxAttempts(3)
    .waitDuration(Duration.ofMillis(500))
    .retryExceptions(OpenAIException.class)
    .intervalFunction(IntervalFunction.ofExponentialBackoff(1000, 2))  // 1s, 2s, 4s
    .build();

Retry retry = Retry.of("openai", retryConfig);

// 包装 LLM 调用
Supplier<String> decoratedSupplier = Decorators
    .ofSupplier(() -> chatModel.chat(message))
    .withRetry(retry)
    .decorate();
```

**更完整（含 Retry-After 解析）**：
```java
public class RateLimitHandler {
    public String callWithBackoff(Supplier<String> operation) {
        int maxAttempts = 3;
        for (int attempt = 0; attempt < maxAttempts; attempt++) {
            try {
                return operation.get();
            } catch (OpenAIException e) {
                if (e.statusCode() != 429 || attempt == maxAttempts - 1) {
                    throw e;
                }
                long delay = parseRetryAfter(e);  // 解析响应头
                log.warn("429 限流，等待 {}ms 后重试 (尝试 {}/{})", 
                         delay, attempt + 1, maxAttempts);
                try {
                    Thread.sleep(delay);
                } catch (InterruptedException ie) {
                    Thread.currentThread().interrupt();
                    throw new RuntimeException(ie);
                }
            }
        }
        throw new RuntimeException("Max retries exceeded");
    }
    
    private long parseRetryAfter(OpenAIException e) {
        String retryAfter = e.headers().firstValue("Retry-After").orElse("1");
        return Long.parseLong(retryAfter) * 1000;
    }
}
```

### C.3 熔断降级（Resilience4j）

```java
CircuitBreakerConfig cbConfig = CircuitBreakerConfig.custom()
    .failureRateThreshold(50)                    // 失败率 50% 触发熔断
    .waitDurationInOpenState(Duration.ofSeconds(30))  // 熔断 30s
    .slidingWindowSize(10)                        // 10 个请求窗口
    .permittedNumberOfCallsInHalfOpenState(3)     // 半开状态 3 个试探
    .build();

CircuitBreaker breaker = CircuitBreaker.of("llm", cbConfig);

Supplier<String> protectedCall = Decorators
    .ofSupplier(() -> chatModel.chat(message))
    .withCircuitBreaker(breaker)
    .withFallback(List.of(OpenAIException.class, TimeoutException.class),
                   e -> "服务繁忙，请稍后重试")  // 降级响应
    .decorate();
```

### C.4 监控指标（Micrometer + Prometheus）

```java
@Configuration
public class MetricsConfig {
    @Bean
    public MeterBinder llmMetrics(ChatModel model) {
        return registry -> {
            // 请求计数
            Counter.builder("llm.requests.total")
                .tag("model", "gpt-4o")
                .register(registry);
            // 延迟分布
            Timer.builder("llm.request.duration")
                .publishPercentiles(0.5, 0.95, 0.99)
                .register(registry);
        };
    }
}
```

**Grafana 仪表板关键指标**：
- TTFT P50/P95/P99
- TPS（tokens/s）
- 429 错误率
- 队列深度

---

## 主题 D：典型并发场景修复方案

### D.1 场景 1：多设备同时问相同问题

**症状**：用户 A 在手机和电脑同时问"今天天气"——两边都触发 LLM 调用，浪费 Token。

**修复**：去重执行 + 请求合并

```java
public class DeduplicatedChatService {
    private final ConcurrentHashMap<String, CompletableFuture<String>> inflight = new ConcurrentHashMap<>();
    
    public CompletableFuture<String> chat(String sessionId, String message) {
        String key = sessionId + ":" + message.hashCode();
        
        CompletableFuture<String> existing = inflight.get(key);
        if (existing != null && !existing.isDone()) {
            return existing;  // 复用已有请求
        }
        
        CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> {
            try {
                return assistant.chat(sessionId, message);
            } finally {
                inflight.remove(key);
            }
        });
        
        inflight.put(key, future);
        return future;
    }
}
```

### D.2 场景 2：AI 思考时被新请求打断

**症状**：电脑问"推荐餐厅"，AI 思考中手机又发"换个菜系"——消息顺序错乱。

**修复**：Per-Session 锁 + 优先级队列

```java
public class SessionRequestManager {
    private final ConcurrentHashMap<String, ReentrantLock> sessionLocks = new ConcurrentHashMap<>();
    
    public <T> CompletableFuture<T> executeWithLock(
            String sessionId, 
            Supplier<T> operation) {
        
        ReentrantLock lock = sessionLocks.computeIfAbsent(sessionId, k -> new ReentrantLock());
        
        return CompletableFuture.supplyAsync(() -> {
            lock.lock();
            try {
                return operation.get();
            } finally {
                lock.unlock();
            }
        });
    }
}
```

**集成到 AI Service**：
```java
@Service
public class ChatService {
    @Autowired Assistant assistant;
    @Autowired SessionRequestManager requestManager;
    
    public String chat(String sessionId, String message) {
        return requestManager.executeWithLock(sessionId, 
            () -> assistant.chat(sessionId, message)
        ).join();
    }
}
```

### D.3 场景 3：长期记忆并发覆盖

**症状**：用户设"我喜欢川菜"，同时另一请求设"我喜欢粤菜"——一个被覆盖。

**修复**：乐观锁 + 版本号 + 重试

```java
@Service
public class UserPreferenceService {
    @Autowired OptimisticLockMemoryStore store;
    
    public void updatePreference(String userId, String newPref) {
        VersionedMemory current = store.getWithVersion(userId);
        // 用户拿到当前版本，AI Service 调用时回传
        // ...
        store.updateWithRetry(userId, newPref, 3);
    }
}
```

**业务侧传递版本**：
```java
@AiService
public interface PreferenceAssistant {
    @SystemMessage("更新用户偏好，使用乐观锁避免覆盖")
    Response<String> updatePreference(
        @V("userId") String userId,
        @V("newPref") String newPref,
        @V("expectedVersion") int expectedVersion,
        @UserMessage String instruction
    );
}
```

### D.4 场景 4：流式输出中途中断

**症状**：SSE 连接断开，LLM 仍在调用，浪费 Token 和连接。

**修复**：完整的中断处理链

```java
@GetMapping(value = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<String> stream(@RequestParam String message, 
                            @RequestParam String sessionId) {
    AtomicBoolean cancelled = new AtomicBoolean(false);
    
    return streamingAssistant.stream(sessionId, message)
        .takeUntilOther(Flux.<String>create(sink -> {
            // 监听取消信号
            Runtime.getRuntime().addShutdownHook(new Thread(() -> {
                cancelled.set(true);
                sink.complete();
            }));
        }))
        .doOnCancel(() -> {
            log.warn("Stream cancelled, session={}", sessionId);
            // 业务清理：通知 LLM 取消、记录中断日志
        })
        .doOnTerminate(() -> {
            if (cancelled.get()) {
                log.info("Stream terminated due to shutdown");
            }
        })
        .timeout(Duration.ofSeconds(30))
        .onErrorResume(TimeoutException.class, 
            e -> Flux.just("响应超时，请稍后重试"));
}
```

### D.5 场景 5：高并发下 Embedding 瓶颈

**症状**：RAG 检索时向量化是 CPU 密集型，1000 并发下成为瓶颈。

**修复**：批量 Embedding + 异步队列

```java
@Service
public class BatchEmbeddingService {
    private final ExecutorService embeddingExecutor = 
        Executors.newFixedThreadPool(Runtime.getRuntime().availableProcessors());
    private final BlockingQueue<String> queue = new LinkedBlockingQueue<>(1000);
    
    @PostConstruct
    public void start() {
        // 消费者：每 32 条文本批量 embedding
        new Thread(this::consume, "embedding-consumer").start();
    }
    
    private void consume() {
        List<String> batch = new ArrayList<>(32);
        while (true) {
            try {
                String text = queue.poll(100, TimeUnit.MILLISECONDS);
                if (text != null) batch.add(text);
                if (batch.size() >= 32 || (text == null && !batch.isEmpty())) {
                    List<Embedding> embeddings = embeddingModel.embedAll(batch).content();
                    // 处理 embeddings
                    batch.clear();
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                return;
            }
        }
    }
    
    public CompletableFuture<Embedding> embed(String text) {
        return CompletableFuture.supplyAsync(() -> {
            // 入队 + 等待结果
        }, embeddingExecutor);
    }
}
```

---

## 进阶检查清单

完成本阶段后，你的高并发 Agent 服务应该具备：

- [ ] 虚拟线程启用（`spring.threads.virtual.enabled=true`）
- [ ] ChatMemory 用 Redis 持久化（非 InMemory）
- [ ] 多设备同 `@MemoryId` 有锁或 Redis 隔离
- [ ] SSE 流式有 `doOnCancel` 处理
- [ ] LLM 调用有 `timeout(30s)` 
- [ ] 429 有限流重试（指数退避）
- [ ] 高错误率有熔断（Resilience4j）
- [ ] 关键指标接入 Prometheus/Grafana
- [ ] 长期记忆用乐观锁
- [ ] Pin 风险点已识别并规避
