# 最小可运行骨架

## 5 行核心代码

```java
@AiService
public interface Assistant {
    String chat(@MemoryId String sessionId, @UserMessage String msg);
}

@Bean
ChatMemoryProvider provider() {
    return memoryId -> MessageWindowChatMemory.withMaxMessages(20);
}
```

## 依赖配置

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-spring-boot-starter</artifactId>
    <version>1.15.1</version>
</dependency>
```

## 工作原理

1. `@MemoryId String sessionId` - 每个用户/会话的唯一标识
2. `ChatMemoryProvider` - 根据 memoryId 返回独立的 ChatMemory 实例
3. `MessageWindowChatMemory.withMaxMessages(20)` - 保留最近 20 条消息
4. 框架自动管理消息的添加和清理
