# LangChain4j 反模式黑名单（完整版）

> ⚠️ **使用方式**：本文件是 langchain4j-springboot-master 的"全程生效纪律"。
> AI 在生成任何 langchain4j 代码时，必须主动对照本清单，确保 0 违反。
>
> 违反任何一条 = 架构质量不达标，必须修复后才能交付。

---

## 总原则

**langchain4j 1.15.1 的灵魂是"声明式 + 类型安全 + AI Services 范式"。**
**违反范式的代码即使能跑通，也是"AI 默认输出"而非"高质量输出"。**

**初级开发者的反模式三征兆**：
1. 看到 `ChatModel` / `ChatLanguageModel` 直接调 `.predict()` / `.chat()` → ❌ 错
2. 在 Prompt 里用字符串拼接传递参数 → ❌ 错
3. 在 Controller 里 `@Autowired` 模型对象 → ❌ 错

**正确做法**：始终走"接口 + 注解"路径，让框架帮你完成模板拼装、消息管理、状态维护。

---

## 类别 1：API 层级反模式（绝对禁止）

### 1.1 直接调 `ChatModel.chat(String)` 拿 String

**❌ 反例**：
```java
@RestController
public class ChatController {
    @Autowired
    private ChatModel chatModel;  // 注入底层模型

    @PostMapping("/chat")
    public String chat(@RequestParam String message) {
        return chatModel.chat(message);  // ❌ 直接调底层 API
    }
}
```

**问题**：
- 绕过 AI Services 抽象层
- 无法利用 `@MemoryId` 自动记忆
- 无法声明式定义 Prompt 模板
- 与 Spring Boot 集成度低（无自动配置）

**✅ 修复**：
```java
@AiService
public interface Assistant {
    String chat(@UserMessage String message);
}

@RestController
public class ChatController {
    @Autowired
    private Assistant assistant;  // 注入 AI Service 接口

    @PostMapping("/chat")
    public String chat(@RequestParam String message) {
        return assistant.chat(message);
    }
}
```

**关键差异**：3 行代码差异，AI Services 帮你准备好所有样板。

---

### 1.2 手拼 `UserMessage` + `AiMessage` 消息链

**❌ 反例**：
```java
// 手拼消息历史
List<ChatMessage> messages = new ArrayList<>();
messages.add(SystemMessage.from("你是助手"));
messages.add(UserMessage.from("你好"));
String response1 = chatModel.chat(messages).aiMessage().text();

messages.add(UserMessage.from("再说一次"));
messages.add(AiMessage.from(response1));
messages.add(UserMessage.from("你能做什么？"));
String response2 = chatModel.chat(messages).aiMessage().text();
// ❌ 手动维护消息链
```

**问题**：
- 容易忘记加 `AiMessage` 导致上下文断裂
- 消息数量无上限，Token 消耗失控
- 无自动持久化，重启丢失
- 与 LLM 框架的"消息管理"理念背道而驰

**✅ 修复**：
```java
@AiService
public interface Assistant {
    @SystemMessage("你是助手")
    String chat(@MemoryId String sessionId, @UserMessage String message);
}
// ChatMemoryProvider 自动管理消息历史，无需手动拼接
```

---

### 1.3 `PromptTemplate.from(...).apply(map)` 替换变量

**❌ 反例**：
```java
PromptTemplate template = PromptTemplate.from("""
    你是一个{{role}}助手。请用{{style}}风格回答：
    {{question}}
""");
Map<String, Object> vars = Map.of(
    "role", "客服",
    "style", "礼貌",
    "question", "怎么退货"
);
UserMessage msg = template.apply(vars).toUserMessage();
String response = chatModel.chat(msg).aiMessage().text();
// ❌ 手动 PromptTemplate
```

**问题**：
- 字符串模板易出错（拼写错误无类型检查）
- 变量名散落各处，重构困难
- 与 AI Services 范式不匹配

**✅ 修复**：
```java
@AiService
public interface Assistant {
    @SystemMessage("你是一个{{role}}助手。请用{{style}}风格回答")
    String chat(@V("role") String role, @V("style") String style, 
                @UserMessage String question);
}
// @V 注解自动注入变量，类型安全
```

---

### 1.4 手动 `ChatMemory.add(message)` 维护历史

**❌ 反例**：
```java
ChatMemory memory = MessageWindowChatMemory.withMaxMessages(10);
// ❌ 在业务代码中手动 add
memory.add(UserMessage.from("消息1"));
String r1 = assistant.chat(memory.messages());  // 手动传入
memory.add(AiMessage.from(r1));
memory.add(UserMessage.from("消息2"));
// ... 永远要记得 add
```

**问题**：
- 漏 add = 上下文丢失
- 多线程 add = 数据竞争（MemoryWindowChatMemory 内部非线程安全）
- 与 AI Services 的自动记忆管理冲突

**✅ 修复**：
```java
@AiService
public interface Assistant {
    String chat(@MemoryId String sessionId, @UserMessage String message);
}
// AI Services 通过 @MemoryId 自动从 ChatMemoryProvider 获取 memory
// 无需手动 add
```

---

### 1.5 拿到 LLM 响应后用 `ObjectMapper` 解析

**❌ 反例**：
```java
String json = chatModel.chat("提取这个人的姓名、年龄").aiMessage().text();
// LLM 偶尔返回 ```json ... ``` 包裹
if (json.startsWith("```json")) {
    json = json.substring(7, json.length() - 3);
}
Person person = objectMapper.readValue(json, Person.class);
// ❌ 手动 JSON 解析
```

**问题**：
- LLM 输出格式不可控（`json` 包裹、注释、字段名变化）
- 解析失败需手动重试
- 字段名错别字无法编译期发现

**✅ 修复**：
```java
@AiService
public interface PersonExtractor {
    @SystemMessage("提取这个人的姓名、年龄")
    Person extract(@UserMessage String text);
}
// AI Services 自动 JSON 解析，解析失败有重试机制
```

---

## 类别 2：架构层级反模式（绝对禁止）

### 2.1 在 `@RestController` 里直接 `@Autowired ChatModel`

**❌ 反例**：
```java
@RestController
public class OrderController {
    @Autowired
    private ChatModel chatModel;  // ❌ Controller 持有底层模型

    @PostMapping("/orders/ask")
    public String ask(@RequestParam String question) {
        return chatModel.chat(question);
    }
}
```

**问题**：
- Controller 应该只做"接收 HTTP 请求 → 调用业务 Service → 返回结果"
- 直接调模型 = 业务逻辑泄漏到 Web 层
- 无法复用（其他 Controller 也想要同样功能时需要复制）

**✅ 修复**：
```java
@AiService
public interface OrderAssistant {
    String ask(@UserMessage String question);
}

@RestController
public class OrderController {
    @Autowired
    private OrderAssistant orderAssistant;  // ✅ 注入 AI Service 接口

    @PostMapping("/orders/ask")
    public String ask(@RequestParam String question) {
        return orderAssistant.ask(question);
    }
}
```

**架构原则**：Controller 只做 Web 关注点，AI Service 持有业务关注点。

---

### 2.2 在方法体内 `AiServices.create(...)`

**❌ 反例**：
```java
@Service
public class OrderService {
    public String ask(String question) {
        // ❌ 每次方法调用都创建 AI Service
        Assistant assistant = AiServices.create(Assistant.class, chatModel);
        return assistant.chat(question);
    }
}
```

**问题**：
- 每次调用都创建代理对象，浪费性能
- 无法被 Spring 容器管理
- 配置无法集中（每次要传同样的参数）

**✅ 修复**：
```java
// 方式 1：@AiService 注解（推荐）
@AiService
public interface Assistant {
    String chat(@UserMessage String message);
}
// Spring 自动创建 Bean，注入即可

// 方式 2：@Configuration 中 @Bean
@Bean
public Assistant assistant(ChatModel chatModel) {
    return AiServices.builder(Assistant.class)
        .chatLanguageModel(chatModel)
        .build();
}
```

---

### 2.3 业务代码 if/else 路由多 AI Service

**❌ 反例**：
```java
@Service
public class CustomerService {
    @Autowired private BillingAssistant billingAssistant;
    @Autowired private TechSupportAssistant techSupportAssistant;
    @Autowired private RefundAssistant refundAssistant;

    public String handle(String userInput, String userId) {
        // ❌ 业务代码硬编码路由
        if (userInput.contains("账单")) {
            return billingAssistant.chat(userId, userInput);
        } else if (userInput.contains("技术")) {
            return techSupportAssistant.chat(userId, userInput);
        } else if (userInput.contains("退款")) {
            return refundAssistant.chat(userId, userInput);
        }
        throw new IllegalArgumentException("无法识别");
    }
}
```

**问题**：
- 路由逻辑硬编码，新增场景要改业务代码
- LLM 完全可以自己判断该调哪个 Agent
- 维护成本随 Agent 数量线性增长

**✅ 修复（子 skill 7 agents-advanced）**：
```java
@AiService
public interface CustomerSupportAgent {
    @SystemMessage("""
        你是客服 Agent。根据用户问题，调用合适的工具：
        - 账单问题 → billingTool
        - 技术问题 → techSupportTool
        - 退款问题 → refundTool
    """)
    String handle(@MemoryId String userId, @UserMessage String userInput);
}

// Subagent 模式：每个专门 Agent 作为一个 @Tool
@Component
public class CustomerSupportTools {
    @Autowired private BillingAssistant billing;
    @Autowired private TechSupportAssistant techSupport;
    @Autowired private RefundAssistant refund;

    @Tool("处理账单问题")
    String billingTool(String question) {
        return billing.chat(question);
    }
    // ...
}
```

**优势**：路由决策交给 LLM，新增 Agent 只需加 `@Tool`。

---

### 2.4 Tool 类混入业务逻辑

**❌ 反例**：
```java
@Component
public class OrderTools {
    @Autowired private OrderRepository orderRepository;
    @Autowired private OrderService orderService;  // ❌ 业务 Service

    @Tool("查询订单")
    public Order getOrder(String orderNo) {
        // ❌ Tool 方法内直接调 Service 业务方法
        return orderService.getOrderWithFullLogic(orderNo);
    }

    @Tool("取消订单")
    public String cancelOrder(String orderNo) {
        // ❌ Tool 方法内执行复杂业务逻辑
        if (orderService.canCancel(orderNo)) {
            orderService.cancel(orderNo);
            return "已取消";
        }
        return "无法取消";
    }
}
```

**问题**：
- Tool 方法应该"纯净"——只做"获取信息"或"执行原子操作"
- 复杂业务逻辑应在 Service 层，Tool 只调用 Service 的原子方法
- Tool 与业务耦合导致无法独立测试

**✅ 修复**：
```java
@Component
public class OrderTools {
    @Autowired private OrderQueryService orderQuery;  // 只读原子方法
    @Autowired private OrderCommandService orderCommand;  // 写原子方法

    @Tool("根据订单号查询订单基本信息")
    public OrderInfo getOrder(@ToolParam("订单号") String orderNo) {
        return orderQuery.getBasicInfo(orderNo);  // ✅ 原子
    }

    @Tool("取消指定订单")
    public String cancelOrder(@ToolParam("订单号") String orderNo) {
        return orderCommand.cancel(orderNo);  // ✅ 原子
    }
}

// 业务逻辑在 OrderQueryService / OrderCommandService 中
@Service
public class OrderCommandService {
    public String cancel(String orderNo) {
        // 复杂业务逻辑
    }
}
```

**原则**：Tool 是"业务能力的窗口"，不是"业务的容器"。

---

## 类别 3：依赖与配置层级反模式（绝对禁止）

### 3.1 `application.yml` 硬编码 `api-key: sk-xxx`

**❌ 反例**：
```yaml
langchain4j:
  open-ai:
    chat-model:
      api-key: sk-proj-abcd1234efgh5678ijkl9012mnop  # ❌ 硬编码
      model-name: gpt-4o
```

**问题**：
- API Key 提交到 Git = 严重安全事件
- 多环境（dev/staging/prod）需不同 Key，硬编码难管理
- 同事拿到代码就能用你的额度

**✅ 修复**：
```yaml
langchain4j:
  open-ai:
    chat-model:
      api-key: ${OPENAI_API_KEY}  # ✅ 环境变量
      model-name: gpt-4o
```

**生产强化**：
```bash
# 启动时从密钥管理服务注入
export OPENAI_API_KEY=$(vault read -field=value secret/openai)
java -jar app.jar
```

---

### 3.2 依赖 `langchain4j-open-ai` 不锁版本

**❌ 反例**：
```xml
<dependencies>
  <dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j</artifactId>
    <!-- ❌ 没锁版本 -->
  </dependency>
  <dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-open-ai</artifactId>
    <!-- ❌ 没锁版本 -->
  </dependency>
</dependencies>
```

**问题**：
- 某次 `mvn install` 可能拉到不兼容版本
- 团队成员版本不一致
- Spring Boot Parent 不管理 langchain4j

**✅ 修复（必须用 BOM）**：
```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>dev.langchain4j</groupId>
      <artifactId>langchain4j-bom</artifactId>
      <version>1.15.1</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>

<dependencies>
  <dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j</artifactId>
    <!-- ✅ 版本由 BOM 管理 -->
  </dependency>
  <dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-open-ai</artifactId>
    <!-- ✅ 版本由 BOM 管理 -->
  </dependency>
</dependencies>
```

---

### 3.3 多 ChatModel Bean 不指定 `@Primary` / `@Qualifier`

**❌ 反例**：
```java
@Configuration
public class ModelConfig {
    @Bean
    public ChatModel openAiModel() {
        return OpenAiChatModel.builder()
            .apiKey(System.getenv("OPENAI_API_KEY"))
            .modelName("gpt-4o")
            .build();
    }

    @Bean
    public ChatModel ollamaModel() {
        return OllamaChatModel.builder()
            .baseUrl("http://localhost:11434")
            .modelName("qwen2.5:7b")
            .build();
    }
    // ❌ 启动报错：ChatModel Bean 不唯一
}
```

**✅ 修复**：
```java
@Configuration
public class ModelConfig {
    @Bean
    @Primary  // ✅ 默认注入这个
    public ChatModel openAiModel() { ... }

    @Bean
    public ChatModel ollamaModel() { ... }
}

// 或使用 @Qualifier 精确指定
@AiService
public interface Assistant {
    String chat(@UserMessage String message);
}

@Configuration
public class AiServiceConfig {
    @Bean
    public Assistant assistant(@Qualifier("ollamaModel") ChatModel model) {
        return AiServices.create(Assistant.class, model);
    }
}
```

---

### 3.4 Stream Controller 漏加 `langchain4j-reactor` 依赖

**❌ 反例**：
```java
@GetMapping(value = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<String> stream(@RequestParam String message) {
    // ❌ Flux 报 NoClassDefFoundError
    return Flux.create(...);
}
```

**✅ 修复（pom.xml 必加）**：
```xml
<dependency>
  <groupId>dev.langchain4j</groupId>
  <artifactId>langchain4j-reactor</artifactId>
</dependency>
```

---

## 类别 4：并发与安全层级反模式（绝对禁止）⚠️ 新增

> 详细并发模式与修复方案见 `langchain4j-concurrency-safety` 子 skill。本节只列反模式。

### 4.1 共享 `InMemoryChatMemory` 多线程调用

**❌ 反例**：
```java
// ❌ 单例 Bean + 多线程调用同一 memoryId
@Service
public class ChatService {
    private final ChatMemory memory = MessageWindowChatMemory.withMaxMessages(10);
    // ↑ 共享实例

    public String chat(String userId, String message) {
        // 多线程（多设备）并发调用 → 官方明确不支持
        return assistant.chat(userId, message);
    }
}
```

**⚠️ 官方警告**（langchain4j 1.15.1 文档原文）：
> "AI Service should not be called concurrently for the same @MemoryId,
>  as it can lead to corrupted ChatMemory."

**✅ 修复**：使用 `ChatMemoryProvider` + Redis 持久化，详见子 skill 4/8。

---

### 4.2 `synchronized` 块内调 `ChatModel`

**❌ 反例**：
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

**✅ 修复**：
```java
@Service
public class ChatService {
    // ✅ 不加锁，让虚拟线程自然处理
    public String chat(String message) {
        return chatModel.chat(message);
    }

    // 如果必须加锁，用 ReentrantLock（不 pin 载体线程）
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

---

### 4.3 生产用默认 `InMemoryChatMemoryStore`

**❌ 反例**：
```java
ChatMemory memory = MessageWindowChatMemory.builder()
    .id(sessionId)
    .maxMessages(100)
    .build();
// ❌ 默认 InMemoryChatMemoryStore，重启丢失
```

**✅ 修复**：
```java
// 引入 langchain4j-community-redis
ChatMemoryStore redisStore = RedisChatMemoryStore.builder()
    .host("localhost").port(6379)
    .ttl(3600L)
    .prefix("chat:")
    .build();

ChatMemory memory = MessageWindowChatMemory.builder()
    .id(sessionId)
    .maxMessages(100)
    .chatMemoryStore(redisStore)
    .build();
```

---

### 4.4 SSE 流式响应无 `doOnCancel` 清理

**❌ 反例**：
```java
@GetMapping(value = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<String> stream(@RequestParam String message) {
    // ❌ 客户端断开时，LLM 调用仍在执行
    return streamingModel.stream(message);
}
```

**问题**：
- 客户端浏览器关闭 → 后端 LLM 调用继续执行
- 浪费 Token、占用连接池

**✅ 修复**：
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

### 4.5 长期记忆无版本号（并发覆盖）

**❌ 反例**：
```java
@Service
public class UserPreferenceService {
    @Cacheable("user-pref")
    public String getPreference(String userId) {
        return repository.findById(userId).map(User::getPreference).orElse("");
    }

    public void updatePreference(String userId, String newPref) {
        // ❌ 无版本控制，两个并发更新会丢失一个
        repository.update(userId, newPref);
    }
}
```

**✅ 修复**（乐观锁）：
```java
public void updatePreference(String userId, String newPref, int expectedVersion) {
    // CAS 操作
    int rows = repository.updateIfVersionMatches(userId, newPref, expectedVersion);
    if (rows == 0) {
        throw new VersionConflictException(userId);
    }
}
```

---

## 红绿灯总结

| 类别 | 反模式数 | 严重度 |
|---|---|---|
| API 层级 | 5 | 🔴 必修复 |
| 架构层级 | 4 | 🔴 必修复 |
| 依赖与配置 | 4 | 🔴 必修复 |
| 并发与安全 | 5 | 🔴 必修复（新增） |
| **总计** | **18 条** | **全部 🔴** |

**使用规则**：AI 生成任何 langchain4j 代码前，必须主动对照本清单。发现任何一条违反 → 必须修复后才能输出。
