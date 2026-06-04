# 高并发常见错误与修复

> 10 大并发反模式 + 修复方案

---

## 错误 1：共享 InMemoryChatMemory + 多线程

### ❌ 反例

```java
@Service
public class ChatService {
    // ❌ 单例 Bean + 共享 ChatMemory
    private final ChatMemory memory = MessageWindowChatMemory.withMaxMessages(10);
    
    public String chat(String userId, String message) {
        // ❌ 多线程并发调用同 memoryId → 官方明确不支持
        return assistant.chat(userId, message);
    }
}
```

### ⚠️ 官方警告

> "AI Service should not be called concurrently for the same @MemoryId,
>  as it can lead to corrupted ChatMemory."

### 后果

- 消息丢失
- 顺序错乱
- 偶发空指针

### ✅ 修复（多设备场景）

```java
@Configuration
public class MemoryConfig {
    @Bean
    public RedisChatMemoryStore redisStore() {
        return RedisChatMemoryStore.builder()
            .host("localhost").port(6379)
            .ttl(3600L).prefix("chat:").build();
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

详见 `advanced.md` 主题 B。

---

## 错误 2：synchronized 块内调 ChatModel

### ❌ 反例

```java
@Service
public class ChatService {
    public synchronized String chat(String message) {
        // ❌ synchronized 块内执行阻塞 I/O
        // 虚拟线程会 pin 载体线程，失去并发优势
        return chatModel.chat(message);
    }
}
```

### 后果

虚拟线程被"钉"在载体线程上，无法自动释放，导致：
- 1000 并发退化为 200 并发
- 内存占用升高
- 失去虚拟线程的"数量级提升"

### ✅ 修复

**方案 1：ReentrantLock 替代**：
```java
@Service
public class ChatService {
    private final ReentrantLock lock = new ReentrantLock();
    
    public String chatWithLock(String message) {
        lock.lock();
        try {
            return chatModel.chat(message);
        } finally {
            lock.unlock();
        }
    }
}
```

**方案 2：去掉锁（推荐）**：
```java
@Service
public class ChatService {
    public String chat(String message) {
        // ✅ 让虚拟线程自然处理
        return chatModel.chat(message);
    }
}
```

---

## 错误 3：默认 InMemoryChatMemoryStore 用于生产

### ❌ 反例

```java
ChatMemory memory = MessageWindowChatMemory.builder()
    .id(sessionId)
    .maxMessages(100)
    .build();
// ❌ 默认 InMemoryChatMemoryStore，重启丢失
```

### 后果

- 应用重启 → 所有对话历史清空
- 水平扩展时不同实例间不共享
- 无 TTL 清理 → 内存泄漏

### ✅ 修复

```xml
<dependency>
  <groupId>dev.langchain4j.community</groupId>
  <artifactId>langchain4j-community-redis</artifactId>
</dependency>
```

```java
@Bean
public RedisChatMemoryStore redisStore() {
    return RedisChatMemoryStore.builder()
        .host("localhost").port(6379)
        .ttl(3600L)  // 1 小时无访问清理
        .build();
}
```

---

## 错误 4：SSE 流式无 doOnCancel 清理

### ❌ 反例

```java
@GetMapping(value = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<String> stream(@RequestParam String message) {
    return streamingModel.stream(message);
    // ❌ 客户端断开，LLM 调用仍在执行
}
```

### 后果

- 浏览器关闭后，LLM 仍在调用 → 浪费 Token
- 连接池泄漏
- 异常率上升

### ✅ 修复

```java
return streamingModel.stream(message)
    .doOnCancel(() -> {
        log.warn("客户端断开，取消 LLM 调用");
        // 实际实现：streamingModel.cancel(streamId);
    })
    .doOnTerminate(() -> {
        // 资源清理
    });
```

---

## 错误 5：LLM 调用无超时

### ❌ 反例

```java
public String chat(String message) {
    return chatModel.chat(message);  // ❌ 无超时，可能挂死
}
```

### 后果

- 一个慢请求占用线程几小时
- 线程池耗尽
- 级联故障

### ✅ 修复

```java
public String chat(String message) {
    try {
        return CompletableFuture.supplyAsync(() -> chatModel.chat(message))
            .get(30, TimeUnit.SECONDS);  // 30s 超时
    } catch (TimeoutException e) {
        log.warn("LLM 调用超时");
        return "服务繁忙，请稍后重试";
    }
}
```

---

## 错误 6：429 无退避重试

### ❌ 反例

```java
public String chat(String message) {
    try {
        return chatModel.chat(message);
    } catch (OpenAIException e) {
        return null;  // ❌ 直接吞掉异常
    }
}
```

### 后果

- 429 错误频发时无重试 → 用户体验差
- 无指数退避 → 反而加剧 429

### ✅ 修复

```java
public String chat(String message) {
    int maxAttempts = 3;
    long baseDelay = 1000;
    
    for (int attempt = 0; attempt < maxAttempts; attempt++) {
        try {
            return chatModel.chat(message);
        } catch (OpenAIException e) {
            if (e.statusCode() != 429 || attempt == maxAttempts - 1) {
                throw e;
            }
            long delay = baseDelay * (1L << attempt) +  // 1s, 2s, 4s
                         ThreadLocalRandom.current().nextLong(0, 1000);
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
```

更优：用 Resilience4j 库。

---

## 错误 7：长期记忆无版本控制

### ❌ 反例

```java
@Service
public class UserPreferenceService {
    public void updatePreference(String userId, String newPref) {
        // ❌ 无版本控制，两个并发更新会丢失一个
        repository.update(userId, newPref);
    }
}
```

### ✅ 修复（乐观锁）

```java
public void updatePreference(String userId, String newPref, int expectedVersion) {
    // CAS 操作
    int rows = repository.updateIfVersionMatches(userId, newPref, expectedVersion);
    if (rows == 0) {
        throw new VersionConflictException(userId);
    }
}
```

详见 `advanced.md` 主题 B.5。

---

## 错误 8：高并发下未启用虚拟线程

### ❌ 反例

```yaml
# application.yml
# ❌ 没启用虚拟线程
spring:
  datasource:
    hikari:
      maximum-pool-size: 10
```

### 后果

- 200 线程池只能处理 200 并发
- 内存占用高（每线程 ~1MB 栈）

### ✅ 修复

```yaml
spring:
  threads:
    virtual:
      enabled: true
  datasource:
    hikari:
      maximum-pool-size: 10  # 虚拟线程下这个值意义不大
```

**效果**：
- 并发能力从 200 → 1000+
- 内存占用降低 80%

---

## 错误 9：ChatMemory 无限增长（无 TTL）

### ❌ 反例

```java
ChatMemory memory = MessageWindowChatMemory.withMaxMessages(100000);
// ❌ maxMessages 太大
```

或

```java
@Bean
public ChatMemoryProvider provider() {
    return memoryId -> MessageWindowChatMemory.withMaxMessages(1000);
}
// ❌ 无清理机制，sessionId 增多后内存爆炸
```

### ✅ 修复

```java
@Bean
public RedisChatMemoryStore redisStore() {
    return RedisChatMemoryStore.builder()
        .host("localhost").port(6379)
        .ttl(3600L)  // ← 1 小时无访问清理
        .build();
}
```

**两层防护**：
- `maxMessages` 限制单次会话消息数
- `ttl` 限制 Redis 存储时长

---

## 错误 10：监控缺失（出问题无法定位）

### ❌ 反例

```java
public String chat(String message) {
    return chatModel.chat(message);  // ❌ 无任何指标
}
```

### ✅ 修复

```java
@Configuration
public class MetricsConfig {
    @Bean
    public MeterBinder llmMetrics() {
        return registry -> {
            Counter.builder("llm.requests.total")
                .tag("model", "gpt-4o")
                .register(registry);
            Timer.builder("llm.request.duration")
                .publishPercentiles(0.5, 0.95, 0.99)
                .register(registry);
        };
    }
}
```

**关键指标**：
- TTFT P95
- 429 错误率
- Token 消耗
- 队列深度

---

## 速查总结

| # | 反模式 | 修复方案 | 子主题 |
|---|--------|---------|--------|
| 1 | 共享 InMemoryChatMemory | ChatMemoryProvider + Redis | 主题 B |
| 2 | synchronized 块内调 ChatModel | 改用 ReentrantLock 或无锁 | 主题 A.4 |
| 3 | InMemoryChatMemoryStore | 改用 RedisChatMemoryStore | 主题 B.4 |
| 4 | SSE 无 doOnCancel | 添加 doOnCancel 回调 | 主题 C.1 |
| 5 | LLM 无超时 | `timeout(30s)` + 降级 | 主题 C.3 |
| 6 | 429 无退避 | 指数退避 + Retry-After | 主题 C.2 |
| 7 | 长期记忆无版本 | 乐观锁 + 重试 | 主题 B.5 |
| 8 | 未启用虚拟线程 | `spring.threads.virtual.enabled=true` | 主题 A.1 |
| 9 | ChatMemory 无 TTL | `ttl(3600L)` | 主题 B.4 |
| 10 | 无监控 | Micrometer + Prometheus | 主题 C.4 |
