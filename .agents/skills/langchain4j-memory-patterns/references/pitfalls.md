# 常见错误详解

## 1. 共享 InMemoryChatMemory + 多线程

### 错误代码

```java
// ❌ 全局共享一个 ChatMemory 实例
ChatMemory sharedMemory = MessageWindowChatMemory.withMaxMessages(20);

// 多线程并发访问
executor.submit(() -> sharedMemory.add(userMessage1));
executor.submit(() -> sharedMemory.add(userMessage2));  // 数据竞争！
```

### 问题

- 消息顺序错乱
- 消息丢失
- ConcurrentModificationException

### 正确方案

```java
// ✅ 每个 memoryId 独立实例
ChatMemoryProvider provider = memoryId -> 
    MessageWindowChatMemory.withMaxMessages(20);

// 或使用 Per-Session 锁
Lock lock = lockManager.getLock(memoryId);
lock.lock();
try {
    chatMemory.add(message);
} finally {
    lock.unlock();
}
```

**REQUIRED SUB-SKILL:** 参考 langchain4j-concurrency-safety 获取完整锁方案。

## 2. 默认 InMemoryChatMemoryStore 用于生产

### 错误代码

```java
// ❌ 使用默认实现
ChatMemoryStore store = new InMemoryChatMemoryStore();
```

### 问题

- 应用重启后对话历史丢失
- 无法水平扩展
- 内存无限增长

### 正确方案

```java
// ✅ 生产环境使用 Redis
ChatMemoryStore store = RedisChatMemoryStore.builder()
    .redisClient(redisClient)
    .ttl(Duration.ofHours(24))
    .build();
```

## 3. 跨设备对话历史不一致

### 错误代码

```java
// ❌ 不同设备使用不同 memoryId
String mobileId = "mobile-" + UUID.randomUUID();
String webId = "web-" + UUID.randomUUID();
```

### 问题

- 用户在手机和电脑上看到不同对话历史
- 无法延续上下文

### 正确方案

```java
// ✅ 使用统一的用户 ID
String userId = userAuthentication.getCurrentUserId();
ChatMemory memory = chatMemoryProvider.get(userId);
```

## 4. 内存泄漏（无 TTL）

### 错误代码

```java
// ❌ 没有设置 TTL
RedisChatMemoryStore store = RedisChatMemoryStore.builder()
    .redisClient(redisClient)
    .build();  // 数据永不清理
```

### 问题

- Redis 内存无限增长
- 最终 OOM

### 正确方案

```java
// ✅ 设置合理的 TTL
RedisChatMemoryStore store = RedisChatMemoryStore.builder()
    .redisClient(redisClient)
    .ttl(Duration.ofHours(24))  // 24 小时后自动清理
    .build();
```

## 5. @MemoryId 没配 ChatMemoryProvider

### 错误代码

```java
// ❌ 只有 @MemoryId，没有 Provider
@AiService
public interface Assistant {
    String chat(@MemoryId String sessionId, @UserMessage String msg);
}

// 忘记配置 ChatMemoryProvider
```

### 问题

- 所有用户共享同一个 ChatMemory
- 对话历史混乱

### 正确方案

```java
// ✅ 配置 ChatMemoryProvider
@Bean
ChatMemoryProvider chatMemoryProvider() {
    return memoryId -> MessageWindowChatMemory.withMaxMessages(20);
}
```

## 6. RedisChatMemoryStore 未配 TTL

### 错误代码

```java
// ❌ 使用默认 TTL（可能为 0 或无限）
RedisChatMemoryStore store = RedisChatMemoryStore.builder()
    .redisClient(redisClient)
    .build();
```

### 问题

- 数据无限积累
- Redis 内存爆炸

### 正确方案

```java
// ✅ 明确设置 TTL
RedisChatMemoryStore store = RedisChatMemoryStore.builder()
    .redisClient(redisClient)
    .ttl(Duration.ofHours(24))
    .build();
```

## 7. TokenWindowChatMemory 没配 Tokenizer

### 错误代码

```java
// ❌ 没有配置 Tokenizer
ChatMemory memory = TokenWindowChatMemory.builder()
    .maxTokens(4000)
    .build();  // NullPointerException
```

### 问题

- 运行时抛出 NullPointerException
- 无法计算 token 数量

### 正确方案

```java
// ✅ 配置 Tokenizer
ChatMemory memory = TokenWindowChatMemory.builder()
    .maxTokens(4000)
    .tokenEstimator(new OpenAiTokenEstimator())
    .build();
```

## 8. ChatMemory 持久化后消息顺序错乱

### 错误代码

```java
// ❌ 自定义 Store 没有保持顺序
@Override
public void updateMessages(Object memoryId, List<ChatMessage> messages) {
    // 没有排序，顺序可能错乱
    jdbcTemplate.update("UPDATE messages SET data = ? WHERE id = ?", 
        serialize(messages), memoryId);
}
```

### 问题

- AI 回复与用户问题不对应
- 上下文混乱

### 正确方案

```java
// ✅ 保持消息顺序
@Override
public void updateMessages(Object memoryId, List<ChatMessage> messages) {
    // 按时间戳排序
    messages.sort(Comparator.comparing(m -> m.metadata().timestamp()));
    jdbcTemplate.update("UPDATE messages SET data = ? WHERE id = ?", 
        serialize(messages), memoryId);
}
```

## 9. 自定义 Store 未考虑并发

### 错误代码

```java
// ❌ 没有并发控制
@Override
public void updateMessages(Object memoryId, List<ChatMessage> messages) {
    // 多个线程同时更新，数据覆盖
    jdbcTemplate.update("UPDATE messages SET data = ? WHERE id = ?", 
        serialize(messages), memoryId);
}
```

### 问题

- 数据丢失
- 消息覆盖

### 正确方案

```java
// ✅ 使用乐观锁或悲观锁
@Override
public void updateMessages(Object memoryId, List<ChatMessage> messages) {
    long version = getVersion(memoryId);
    int updated = jdbcTemplate.update(
        "UPDATE messages SET data = ?, version = version + 1 " +
        "WHERE id = ? AND version = ?",
        serialize(messages), memoryId, version
    );
    if (updated == 0) {
        throw new OptimisticLockException("Version conflict");
    }
}
```

## 10. maxMessages 过大导致 token 超限

### 错误代码

```java
// ❌ maxMessages 过大
ChatMemory memory = MessageWindowChatMemory.withMaxMessages(1000);
```

### 问题

- 消息过多导致 token 超限
- API 报错：maximum context length exceeded
- 成本飙升

### 正确方案

```java
// ✅ 根据模型限制合理设置
// GPT-3.5: 4096 tokens → maxMessages: 20-30
// GPT-4: 8192 tokens → maxMessages: 40-60
// GPT-4 Turbo: 128k tokens → maxMessages: 200-500

ChatMemory memory = MessageWindowChatMemory.withMaxMessages(30);

// 或使用 TokenWindowChatMemory 精确控制
ChatMemory memory = TokenWindowChatMemory.builder()
    .maxTokens(4000)
    .tokenEstimator(new OpenAiTokenEstimator())
    .build();
```

## 总结：生产环境检查清单

- [ ] 使用 ChatMemoryProvider 实现多用户隔离
- [ ] 使用 RedisChatMemoryStore 替代 InMemoryChatMemoryStore
- [ ] 配置合理的 TTL（建议 24 小时）
- [ ] 使用 TokenWindowChatMemory 控制成本
- [ ] 配置 Tokenizer（OpenAiTokenEstimator）
- [ ] 同 @MemoryId 加锁（参考 concurrency-safety 子 skill）
- [ ] 自定义 Store 实现乐观锁
- [ ] 监控 Redis 内存使用
- [ ] 定期清理过期数据
- [ ] 测试多用户并发场景
