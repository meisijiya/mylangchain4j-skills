# 高阶进阶指南

## 主题 1：两种 ChatMemory 实现

### MessageWindowChatMemory（按消息数）

```java
// 保留最近 20 条消息
ChatMemory memory = MessageWindowChatMemory.withMaxMessages(20);

// 保留最近 50 条消息
ChatMemory memory = MessageWindowChatMemory.withMaxMessages(50);
```

**特点：**
- 简单直观
- 不考虑 token 消耗
- 适合对话长度均匀的场景

### TokenWindowChatMemory（按 token 数）

```java
// 使用 OpenAI tokenizer，最多 4000 tokens
ChatMemory memory = TokenWindowChatMemory.builder()
    .maxTokens(4000)
    .tokenEstimator(new OpenAiTokenEstimator())
    .build();
```

**特点：**
- 精确控制 token 消耗
- 适合成本敏感场景
- 需要配置 Tokenizer

### 选型决策

| 场景 | 推荐 |
|------|------|
| 对话长度均匀 | MessageWindowChatMemory |
| 成本控制严格 | TokenWindowChatMemory |
| 快速原型 | MessageWindowChatMemory |
| 生产环境 | TokenWindowChatMemory |

## 主题 2：ChatMemoryProvider 多用户隔离

### Lambda 形式

```java
@Bean
ChatMemoryProvider chatMemoryProvider() {
    return memoryId -> MessageWindowChatMemory.withMaxMessages(20);
}
```

### @Bean 形式

```java
@Bean
public ChatMemoryProvider chatMemoryProvider() {
    return new ChatMemoryProvider() {
        @Override
        public ChatMemory get(Object memoryId) {
            return MessageWindowChatMemory.withMaxMessages(20);
        }
    };
}
```

### 按 memoryId 隔离实例

```java
@Bean
ChatMemoryProvider chatMemoryProvider() {
    return memoryId -> {
        // 每个 memoryId 返回独立实例
        return MessageWindowChatMemory.builder()
            .id(memoryId)
            .maxMessages(20)
            .build();
    };
}
```

### 自定义 Provider

```java
@Component
public class CustomChatMemoryProvider implements ChatMemoryProvider {
    
    private final Map<Object, ChatMemory> memories = new ConcurrentHashMap<>();
    
    @Override
    public ChatMemory get(Object memoryId) {
        return memories.computeIfAbsent(memoryId, 
            id -> MessageWindowChatMemory.withMaxMessages(20));
    }
}
```

## 主题 3：ChatMemoryStore 持久化

### InMemoryChatMemoryStore（默认）

```java
// 默认实现，重启丢失
ChatMemoryStore store = new InMemoryChatMemoryStore();
```

**警告：** 仅用于开发环境，生产环境必须使用持久化存储。

### RedisChatMemoryStore（推荐生产）

```java
@Bean
ChatMemoryStore chatMemoryStore(RedisClient redisClient) {
    return RedisChatMemoryStore.builder()
        .redisClient(redisClient)
        .ttl(Duration.ofHours(24))
        .build();
}
```

### 自定义实现（PostgreSQL）

```java
@Component
public class PostgresChatMemoryStore implements ChatMemoryStore {
    
    private final JdbcTemplate jdbcTemplate;
    
    @Override
    public void updateMessages(Object memoryId, List<ChatMessage> messages) {
        String sql = "INSERT INTO chat_messages (memory_id, messages) VALUES (?, ?) ON CONFLICT (memory_id) DO UPDATE SET messages = ?";
        jdbcTemplate.update(sql, memoryId, serialize(messages), serialize(messages));
    }
    
    @Override
    public List<ChatMessage> getMessages(Object memoryId) {
        String sql = "SELECT messages FROM chat_messages WHERE memory_id = ?";
        return jdbcTemplate.queryForObject(sql, this::deserialize, memoryId);
    }
}
```

### 序列化（ChatMessageSerializer）

```java
// JSON 序列化
String json = ChatMessageSerializer.messagesToJson(messages);
List<ChatMessage> messages = ChatMessageSerializer.messagesFromJson(json);

// Tab 分隔序列化
String tab = ChatMessageSerializer.messagesToTabSeparated(messages);
List<ChatMessage> messages = ChatMessageSerializer.messagesFromTabSeparated(tab);
```

## 主题 4：Redis ChatMemory 完整配置

### 依赖引入

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-community-redis</artifactId>
    <version>1.15.1</version>
</dependency>
```

### RedisChatMemoryStore 配置

```java
@Configuration
public class RedisChatMemoryConfig {
    
    @Bean
    public RedisClient redisClient() {
        return RedisClient.builder()
            .host("localhost")
            .port(6379)
            .build();
    }
    
    @Bean
    public ChatMemoryStore chatMemoryStore(RedisClient redisClient) {
        return RedisChatMemoryStore.builder()
            .redisClient(redisClient)
            .ttl(Duration.ofHours(24))  // 24 小时后自动清理
            .keyPrefix("chat:memory:")  // Key 前缀
            .build();
    }
}
```

### TTL 清理

```java
// 设置 TTL
RedisChatMemoryStore store = RedisChatMemoryStore.builder()
    .redisClient(redisClient)
    .ttl(Duration.ofHours(24))  // 24 小时
    .ttl(Duration.ofDays(7))    // 或 7 天
    .build();
```

### Key 命名规范

```
chat:memory:{memoryId}
```

示例：
```
chat:memory:user-123
chat:memory:session-abc
chat:memory:device-xyz
```

### 与 Spring Data Redis 集成

```java
@Configuration
@EnableRedisRepositories
public class RedisConfig {
    
    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory factory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(factory);
        template.setKeySerializer(new StringRedisSerializer());
        template.setValueSerializer(new GenericJackson2JsonRedisSerializer());
        return template;
    }
}
```

## 主题 5：TokenWindowChatMemory

### Tokenizer 选择

```java
// OpenAI Tokenizer（推荐）
Tokenizer tokenizer = new OpenAiTokenEstimator();

// 其他 Tokenizer
Tokenizer tokenizer = new HuggingFaceTokenizer();
```

### maxTokens 配置

```java
ChatMemory memory = TokenWindowChatMemory.builder()
    .maxTokens(4000)  // GPT-3.5: 4096 tokens
    .maxTokens(8000)  // GPT-4: 8192 tokens
    .maxTokens(16000) // GPT-4 Turbo: 128k tokens
    .tokenEstimator(tokenizer)
    .build();
```

### 适用场景

| 场景 | maxTokens 建议 |
|------|----------------|
| 简单问答 | 2000-4000 |
| 复杂对话 | 4000-8000 |
| 长文档处理 | 8000-16000 |
| 成本控制 | 1000-2000 |

## 主题 6：自定义 ChatMessage 类型

### 内置消息类型

```java
// 用户消息
UserMessage userMessage = UserMessage.from("你好");

// AI 消息
AiMessage aiMessage = AiMessage.from("你好！有什么可以帮助你的？");

// 系统消息
SystemMessage systemMessage = SystemMessage.from("你是一个助手");

// 工具执行消息
ToolExecutionMessage toolMessage = ToolExecutionMessage.from("工具执行结果");
```

### 自定义消息元数据

```java
UserMessage message = UserMessage.builder()
    .text("你好")
    .metadata(MessageMetadata.builder()
        .timestamp(Instant.now())
        .source("web")
        .build())
    .build();
```

### 消息过滤

```java
// 过滤系统消息
List<ChatMessage> filtered = messages.stream()
    .filter(msg -> !(msg instanceof SystemMessage))
    .collect(Collectors.toList());

// 过滤旧消息
List<ChatMessage> recent = messages.stream()
    .filter(msg -> msg.metadata().timestamp().isAfter(Instant.now().minus(Duration.ofHours(1))))
    .collect(Collectors.toList());
```

## 主题 7：与并发安全（子 skill 8）的强引用

### 同 @MemoryId 不能并发

```java
// ❌ 错误：并发请求同一 memoryId
executor.submit(() -> assistant.chat("user-123", "消息1"));
executor.submit(() -> assistant.chat("user-123", "消息2"));  // 数据竞争！

// ✅ 正确：串行化同一 memoryId 的请求
synchronized (getLock("user-123")) {
    assistant.chat("user-123", "消息1");
}
```

### Per-Session 锁

```java
@Component
public class ChatMemoryLockManager {
    
    private final Map<String, ReentrantLock> locks = new ConcurrentHashMap<>();
    
    public ReentrantLock getLock(String memoryId) {
        return locks.computeIfAbsent(memoryId, k -> new ReentrantLock());
    }
}

// 使用
Lock lock = lockManager.getLock("user-123");
lock.lock();
try {
    assistant.chat("user-123", "消息");
} finally {
    lock.unlock();
}
```

### 长期记忆乐观锁

```java
// 使用版本号实现乐观锁
@Component
public class OptimisticChatMemoryStore implements ChatMemoryStore {
    
    @Override
    public void updateMessages(Object memoryId, List<ChatMessage> messages) {
        long version = getVersion(memoryId);
        int updated = jdbcTemplate.update(
            "UPDATE chat_messages SET messages = ?, version = version + 1 " +
            "WHERE memory_id = ? AND version = ?",
            serialize(messages), memoryId, version
        );
        if (updated == 0) {
            throw new OptimisticLockException("Version conflict");
        }
    }
}
```

**REQUIRED SUB-SKILL:** 完整并发安全方案请参考 langchain4j-concurrency-safety。
