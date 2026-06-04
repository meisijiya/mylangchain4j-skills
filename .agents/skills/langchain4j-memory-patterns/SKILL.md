---
name: langchain4j-memory-patterns
description: Use when configuring langchain4j 1.15.1 ChatMemory with @MemoryId, choosing between MessageWindowChatMemory vs TokenWindowChatMemory, setting up ChatMemoryProvider for multi-user isolation, persisting conversation history with Redis (langchain4j-community-redis) or custom ChatMemoryStore, configuring TTL to prevent memory leaks, or handling concurrent same-memoryId requests safely.
---

# LangChain4j 对话记忆与多用户隔离

> ⚠️ **本子 skill 必读警告**（langchain4j 1.15.1 官方文档原文）：
>
> "AI Service should not be called concurrently for the same @MemoryId,
>  as it can lead to corrupted ChatMemory. Currently, AI Service does
>  not implement any mechanism to prevent concurrent calls for the same @MemoryId."
>
> **含义**：同用户多设备 / 多 Tab 同时发消息，**必须**由开发者自行处理。

> 🎯 **核心目标**：让初级开发者能正确实现"按用户隔离 + 持久化 + 线程安全"的对话记忆
> 🏷️ **版本基线**：langchain4j **1.15.1** + Spring Boot **3.5+**
> 📦 **关键依赖**：`langchain4j` + `langchain4j-community-redis`（持久化时）

---

## 一、为什么 Memory 模式很重要？

### 1.1 对比：无记忆 vs 有记忆

**❌ 无记忆**（每次调用是独立请求）：
```
用户: 我叫张三
AI:   你好张三！
用户: 我叫什么？
AI:   抱歉，我不知道你的名字。  ← 上下文丢失
```

**✅ 有记忆**（按 sessionId 维护历史）：
```
用户: 我叫张三
AI:   你好张三！
用户: 我叫什么？
AI:   你叫张三。  ← 记忆生效
```

### 1.2 关键概念

| 概念 | 作用 |
|------|------|
| `ChatMemory` | 存储某个会话的消息历史 |
| `@MemoryId` | 标识一个会话（通常 = sessionId / userId） |
| `ChatMemoryProvider` | 按 memoryId 提供 ChatMemory 实例（多用户隔离关键） |
| `ChatMemoryStore` | 持久化层（默认 InMemory，重启丢失） |

---

## 二、渐进式三段式

### 第一段：极简骨架（5 行可运行）

📂 详见 `references/skeleton.md`

**2 步启用**：
1. AI Service 接口加 `@MemoryId` 参数
2. 配置 `ChatMemoryProvider` Bean

### 第二段：高阶进阶

📂 详见 `references/advanced.md`

涵盖：
- MessageWindowChatMemory（按消息数）vs TokenWindowChatMemory（按 token）
- ChatMemoryProvider 多用户隔离
- RedisChatMemoryStore 持久化
- 自定义 ChatMemoryStore（对接 PostgreSQL / MySQL）
- TTL 清理（防内存泄漏）
- 自定义消息元数据

### 第三段：常见错误与修复

📂 详见 `references/pitfalls.md`

10 大常见错误，详见 references。

---

## 三、两种 ChatMemory 实现对比

| 维度 | MessageWindowChatMemory | TokenWindowChatMemory |
|------|-------------------------|------------------------|
| **淘汰策略** | 按消息条数 | 按 token 数 |
| **依赖** | 无 | 需要 `Tokenizer`（如 `OpenAiTokenEstimator`） |
| **适用** | 简单场景、PoC | 生产环境、成本控制 |
| **配置示例** | `.withMaxMessages(20)` | `.withMaxTokens(4000, tokenizer, 0.2)` |

**选型决策**：
- PoC / demo → MessageWindowChatMemory
- 生产 + 成本敏感 → TokenWindowChatMemory
- 多模型 → TokenWindowChatMemory + 通用 Tokenizer

---

## 四、ChatMemoryProvider 多用户隔离

### 4.1 核心机制

```java
@Bean
ChatMemoryProvider provider() {
    // 每个 memoryId → 独立 ChatMemory 实例
    return memoryId -> MessageWindowChatMemory.withMaxMessages(20);
}
```

**框架行为**：
- 第一次调用 `chat("user-1", "...")` → 创建 `ChatMemory_1`
- 第二次调用 `chat("user-1", "...")` → 复用 `ChatMemory_1`
- 调用 `chat("user-2", "...")` → 创建 `ChatMemory_2`（与 user-1 完全隔离）

### 4.2 关键反模式

```java
// ❌ 错！所有用户共享同一个 ChatMemory
@Service
public class BadService {
    private ChatMemory memory = MessageWindowChatMemory.withMaxMessages(20);
    // 所有 memoryId 都用这个 → 数据竞争
}
```

---

## 五、Redis 持久化（生产推荐）

### 5.1 引入依赖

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

### 5.2 完整配置

```java
@Bean
public RedisChatMemoryStore redisStore() {
    return RedisChatMemoryStore.builder()
        .host("localhost").port(6379)
        .ttl(3600L)              // 1 小时无访问清理
        .prefix("chat:memory:")  // Redis key 前缀
        .build();
}

@Bean
public ChatMemoryProvider provider(RedisChatMemoryStore store) {
    return memoryId -> MessageWindowChatMemory.builder()
        .id(memoryId)
        .maxMessages(20)
        .chatMemoryStore(store)  // ← 持久化
        .build();
}
```

### 5.3 优势

- ✅ 重启不丢失对话
- ✅ 多实例共享（集群部署）
- ✅ 自动 TTL 清理
- ✅ Redis 高可用

---

## 六、与并发安全的强引用

**REQUIRED SUB-SKILL**: `langchain4j-concurrency-safety`

本子 skill 解决"按 memoryId 隔离 + 持久化"。**线程安全**必须结合子 skill 8：

| 场景 | 本 skill 职责 | 子 skill 8 职责 |
|------|--------------|-----------------|
| 单用户单设备 | ✅ 够用 | - |
| 单用户多设备（弱一致） | ✅ Redis Store | - |
| 单用户多设备（强一致） | - | ✅ Per-Session 锁 |
| 长期记忆（用户偏好） | - | ✅ 乐观锁 |

**不处理并发 = 生产事故**。

---

## 七、与其他子 skill 的关系

```
ai-services（地基）── AI Service 接口 + @MemoryId 参数
    ↓
本 skill (memory-patterns) ── ChatMemory + Provider + Store
    ↓
concurrency-safety ── 线程安全（强引用）
```

---

## 八、必读引用

- 📂 [极简骨架](./references/skeleton.md)
- 📂 [高阶进阶](./references/advanced.md)
- 📂 [常见错误](./references/pitfalls.md)
- 📂 [主 skill 反模式黑名单 - 并发层级](../langchain4j-springboot-master/references/anti-patterns.md#类别-4并发与安全层级反模式绝对禁止)
- 📂 [子 skill 8：并发安全](../langchain4j-concurrency-safety/SKILL.md)
- 📂 [springboot3-skill 协同指南](../langchain4j-springboot-master/references/springboot3-compatibility.md)

---

## 九 🤝 springboot3-skill 协同：@MemoryId 用 userId（不是随机 UUID）

> 当 springboot3-skill 加载时（推荐用 `springboot3-security-jwt` 子 skill），`@MemoryId` 必须用 **从 JWT 提取的 userId**，**不**用随机 UUID / sessionId。详见 `../langchain4j-springboot-master/references/springboot3-compatibility.md` 的 JC-3。

### 9.1 为什么必须用 userId？

| 用法 | 优劣 | 推荐度 |
|------|------|--------|
| **userId from JWT** | ✅ 稳定：用户登录后不变<br>✅ 多设备一致：手机+电脑共享 memory<br>✅ 鉴权一致：跟 springboot3-security-jwt 对齐 | ⭐⭐⭐⭐⭐ |
| ❌ 随机 UUID | ❌ 每次会话变，记忆丢失<br>❌ 多设备独立，互不知情 | ❌ |
| ❌ HTTP session ID | ❌ 依赖 Session，违反 JWT 无状态原则<br>❌ Session 过期记忆全丢 | ❌ |
| ❌ 表自增 ID | ❌ 信息泄露风险<br>❌ 不稳定（用户改 userId 后丢失） | ❌ |

### 9.2 核心规则

```text
✅ @MemoryId = userId（从 springboot3-security-jwt 的 JwtAuthenticationFilter 提取）
❌ @MemoryId ≠ 随机 UUID
❌ @MemoryId ≠ HTTP session ID
```

### 9.3 完整实现（3 段代码）

**Step 1：拦截器提取 userId → 放进 RequestContext**

```java
@Component
@RequiredArgsConstructor
public class UserContextInterceptor implements HandlerInterceptor {
    private final JwtUtil jwtUtil;  // 来自 springboot3-security-jwt

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) {
        String token = request.getHeader("Authorization");
        if (token != null && token.startsWith("Bearer ")) {
            String userId = jwtUtil.extractUsername(token.substring(7));
            UserContext.setUserId(userId);
        }
        return true;
    }
}

@Configuration
@RequiredArgsConstructor
public class WebConfig implements WebMvcConfigurer {
    private final UserContextInterceptor userContextInterceptor;

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(userContextInterceptor)
                .addPathPatterns("/api/**");
    }
}
```

**Step 2：@AiService 用 userId 作 @MemoryId**

```java
@AiService
public interface CustomerAssistant {
    @SystemMessage("你是 CRM 智能助手")
    String chat(@MemoryId String userId, @UserMessage String message);
}
```

**Step 3：Controller 直接传 userId**

```java
@RestController
@RequiredArgsConstructor
public class ChatController {
    private final CustomerAssistant assistant;

    @PostMapping("/api/chat")
    public String chat(@RequestParam String msg) {
        return assistant.chat(UserContext.getUserId(), msg);  // ← userId not UUID
    }
}
```

### 9.4 与 springboot3-security-jwt 协同

| 步骤 | springboot3-security-jwt 提供 | 本 skill 使用 |
|------|---------------------------|-------------|
| Token 解析 | `JwtUtil.extractUsername(token)` | ✅ 直接调用 |
| UserContext 工具类 | `CurrentUser.get()` | ✅ 直接调用 |
| 拦截器注册 | `SecurityConfig` 已配 JWT 过滤 | ✅ 复用，无需重写 |
| 401/403 处理 | 来自 springboot3-security-jwt | ✅ 不重复实现 |

**违反 = JC-3 + springboot3-security-jwt 协同失败**。

---

**接下来阅读顺序**：
1. 跑通 `skeleton.md` 的 5 行最小例子
2. 接入 Redis 持久化（参考 `advanced.md` 主题 4）
3. 多设备并发时务必读 `langchain4j-concurrency-safety` 子 skill
4. 跟 springboot3-security-jwt 协同时必读 `springboot3-compatibility.md` 的 §4.3
