# 高并发极简骨架

> 🎯 **目标**：5 分钟内启用 Java 21 虚拟线程 + Redis ChatMemory 持久化

---

## 步骤 1：application.yml 启用虚拟线程

```yaml
spring:
  threads:
    virtual:
      enabled: true   # ← 关键：Java 21+ 启用虚拟线程

server:
  tomcat:
    threads:
      max: 200       # 载体线程数（CPU 核心数 * 2）
```

**效果**：
- 所有 HTTP 请求处理跑在虚拟线程上
- 单机并发能力从 200 → 1000+
- 内存占用降低 80%

---

## 步骤 2：pom.xml 加 Redis 依赖

```xml
<dependency>
  <groupId>dev.langchain4j.community</groupId>
  <artifactId>langchain4j-community-redis</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

---

## 步骤 3：application.yml 配 Redis

```yaml
spring:
  data:
    redis:
      host: localhost
      port: 6379
      timeout: 5s
      lettuce:
        pool:
          max-active: 16
          max-idle: 8
```

---

## 步骤 4：RedisChatMemoryStore Bean

```java
package com.example.demo;

import dev.langchain4j.community.store.memory.chat.redis.RedisChatMemoryStore;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class MemoryConfig {
    
    @Bean
    public RedisChatMemoryStore redisChatMemoryStore() {
        return RedisChatMemoryStore.builder()
            .host("localhost")
            .port(6379)
            .ttl(3600L)              // 1 小时过期
            .prefix("chat:memory:")
            .build();
    }
}
```

**关键参数**：
- `ttl(3600L)`：消息历史 1 小时未访问自动清理（防止内存泄漏）
- `prefix`：Redis key 前缀，便于多环境隔离

---

## 步骤 5：ChatMemoryProvider（用 Redis Store）

```java
package com.example.demo;

import dev.langchain4j.memory.chat.MessageWindowChatMemory;
import dev.langchain4j.community.store.memory.chat.redis.RedisChatMemoryStore;
import dev.langchain4j.store.memory.chat.ChatMemory;
import dev.langchain4j.store.memory.chat.ChatMemoryProvider;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class MemoryConfig {
    
    @Bean
    public ChatMemoryProvider chatMemoryProvider(RedisChatMemoryStore store) {
        return memoryId -> MessageWindowChatMemory.builder()
            .id(memoryId)
            .maxMessages(20)
            .chatMemoryStore(store)
            .build();
    }
}
```

**关键点**：每个 `memoryId` 独立 ChatMemory，多用户自动隔离。

---

## 步骤 6：AI Service 接口

```java
package com.example.demo;

import dev.langchain4j.service.spring.AiService;
import dev.langchain4j.service.SystemMessage;
import dev.langchain4j.service.MemoryId;
import dev.langchain4j.service.UserMessage;

@AiService
public interface Assistant {
    @SystemMessage("你是助手")
    String chat(@MemoryId String sessionId, @UserMessage String message);
}
```

**关键**：必须注入 `ChatMemoryProvider` Bean（步骤 5），否则 `@MemoryId` 失效。

---

## 步骤 7：Controller

```java
package com.example.demo;

import org.springframework.web.bind.annotation.*;
import org.springframework.beans.factory.annotation.Autowired;

@RestController
@RequestMapping("/api")
public class ChatController {
    @Autowired private Assistant assistant;
    
    @PostMapping("/chat")
    public String chat(@RequestParam String sessionId, @RequestParam String message) {
        return assistant.chat(sessionId, message);
    }
}
```

---

## 测试

```bash
# 1. 启动 Redis
docker run -d -p 6379:6379 redis

# 2. 启动应用
export OPENAI_API_KEY=sk-...
mvn spring-boot:run

# 3. 模拟多设备并发
curl -X POST "http://localhost:8080/api/chat?sessionId=user-1&message=你好" &
curl -X POST "http://localhost:8080/api/chat?sessionId=user-1&message=在吗" &
curl -X POST "http://localhost:8080/api/chat?sessionId=user-2&message=hi" &

# 4. 检查 Redis
redis-cli KEYS "chat:memory:*"
# 应该看到 chat:memory:user-1, chat:memory:user-2
```

---

## 关键要点

| 步骤 | 内容 | 关键 |
|------|------|------|
| 1 | `spring.threads.virtual.enabled=true` | 一行启用虚拟线程 |
| 2 | `langchain4j-community-redis` 依赖 | Redis 持久化 |
| 4 | `RedisChatMemoryStore` Bean | 替代 InMemoryChatMemoryStore |
| 5 | `ChatMemoryProvider` 注入 Store | 多用户隔离 + 持久化 |
| 6 | `@MemoryId` 参数 | 框架自动按 sessionId 隔离 |

---

## 完成后的能力

- ✅ 单机 1000+ 并发
- ✅ 多用户隔离（按 sessionId）
- ✅ 重启不丢失对话历史
- ✅ 1 小时无访问自动清理（防泄漏）

---

## 下一步

- 多设备同 `@MemoryId` 并发安全 → 看 `advanced.md` 主题 B
- SSE 流式中断处理 → 看 `advanced.md` 主题 C
- 429 限流与熔断 → 看 `advanced.md` 主题 C
- 典型场景修复方案 → 看 `advanced.md` 主题 D
