# AI Services 常见错误与修复

> 5 大类常见反模式 + 修复方案 + 为什么这样修

---

## 错误 1：拿到 String 后手解析 JSON

### ❌ 反例

```java
@AiService
public interface PersonExtractor {
    String extractRaw(@UserMessage String text);  // ❌ 返回 String
}

// 调用方
String json = extractor.extractRaw("张三 25 岁");
if (json.startsWith("```json")) {
    json = json.substring(7, json.length() - 3);
}
Person p = objectMapper.readValue(json, Person.class);
```

### 问题

1. LLM 输出格式不可控（`json` 包裹、注释、字段名变化）
2. 解析失败需手动重试
3. 字段名错别字无法编译期发现
4. 调用方承担了"解析"的实现细节

### ✅ 修复

```java
record Person(String name, int age) {}

@AiService
public interface PersonExtractor {
    @SystemMessage("提取姓名和年龄，返回 JSON")
    Person extract(@UserMessage String text);  // ✅ 直接返回 POJO
}

// 调用方
Person p = extractor.extract("张三 25 岁");
// 框架自动 JSON 解析、失败重试
```

---

## 错误 2：用 PromptTemplate.apply() 替换变量

### ❌ 反例

```java
@AiService
public interface Assistant {
    String chat(@UserMessage String message);  // ❌ 没声明模板变量
}

@Service
class MyService {
    @Autowired Assistant assistant;
    @Autowired ChatModel chatModel;
    
    public String ask(String role, String style, String question) {
        // ❌ 在 Service 里手动拼 prompt
        PromptTemplate t = PromptTemplate.from("你是{{role}}，用{{style}}风格回答");
        UserMessage msg = t.apply(Map.of("role", role, "style", style)).toUserMessage();
        return chatModel.chat(msg).aiMessage().text();  // ❌ 绕过了 AI Service
    }
}
```

### 问题

1. 绕过了 AI Service 抽象（所有样板自己写）
2. 模板字符串散落业务代码中
3. 变量拼写错误无法编译期发现
4. 业务层承担了"模板拼装"职责

### ✅ 修复

```java
@AiService
public interface Assistant {
    @SystemMessage("你是{{role}}，用{{style}}风格回答")
    String chat(
        @V("role") String role,
        @V("style") String style,
        @UserMessage String question  // ✅ 框架自动拼装
    );
}

// 调用方
String r = assistant.chat("客服", "礼貌", "怎么退货？");
```

---

## 错误 3：方法体内 AiServices.create(...)

### ❌ 反例

```java
@Service
public class ChatService {
    @Autowired private ChatModel chatModel;
    
    public String chat(String message) {
        // ❌ 每次调用都创建 AI Service
        Assistant assistant = AiServices.create(Assistant.class, chatModel);
        return assistant.chat(message);
    }
}
```

### 问题

1. 每次调用创建代理对象，浪费性能
2. 无法被 Spring 容器管理
3. 配置无法集中（每次传同样参数）
4. 破坏了依赖注入原则

### ✅ 修复

```java
// 方式 1：@AiService 注解（推荐）
@AiService
public interface Assistant {
    String chat(@UserMessage String message);
}

// 方式 2：@Configuration 中 @Bean
@Configuration
public class AiServiceConfig {
    @Bean
    public Assistant assistant(ChatModel chatModel, ChatMemoryProvider provider) {
        return AiServices.builder(Assistant.class)
            .chatLanguageModel(chatModel)
            .chatMemoryProvider(provider)
            .build();
    }
}
```

---

## 错误 4：SystemMessage 拼"请搜索知识库"

### ❌ 反例

```java
@AiService
public interface Assistant {
    @SystemMessage("""
        你是助手。如果用户问到产品相关问题，请用 searchProducts() 工具搜索后回答。
        如果问到订单问题，请用 queryOrder() 工具。
        """)
    String chat(@UserMessage String message);
}
```

### 问题

1. Prompt 越长越容易出错（拼写错误、逻辑矛盾）
2. 工具调用逻辑应该由框架处理，不应让 LLM 解析自然语言指令
3. RAG 检索结果应该由 ContentRetriever 注入，无需在 Prompt 提示

### ✅ 修复

```java
@AiService
public interface Assistant {
    String chat(@UserMessage String message);  // ✅ 不在 SystemMessage 提工具
}

// 配置：工具和 RAG 由框架注入
Assistant assistant = AiServices.builder(Assistant.class)
    .chatLanguageModel(model)
    .tools(myTools)               // ← 工具自动注册
    .contentRetriever(retriever)  // ← RAG 自动注入
    .build();
```

**框架的承诺**：工具调用、RAG 注入都是自动的，无需在 Prompt 里提示。

---

## 错误 5：返回 Object 或 Map<String, Object>

### ❌ 反例

```java
@AiService
public interface Extractor {
    @SystemMessage("提取产品信息")
    Map<String, Object> extract(@UserMessage String text);  // ❌ 弱类型
}

// 调用方
Map<String, Object> data = extractor.extract("iPhone 15, $999");
String name = (String) data.get("name");  // ❌ 强转易错
Double price = (Double) data.get("price");
```

### 问题

1. 弱类型：字段名错别字无法编译期发现
2. 强制类型转换增加错误风险
3. 失去 IDE 自动补全

### ✅ 修复

```java
record Product(String name, double price) {}

@AiService
public interface Extractor {
    @SystemMessage("提取产品信息")
    Product extract(@UserMessage String text);
}

Product p = extractor.extract("iPhone 15, $999");
String name = p.name();  // ✅ 编译期类型安全
double price = p.price();
```

---

## 错误 6：业务代码 if/else 路由多 AI Service

### ❌ 反例

```java
@Service
public class CustomerService {
    @Autowired private BillingAssistant billing;
    @Autowired private TechSupportAssistant techSupport;
    @Autowired private RefundAssistant refund;
    
    public String handle(String userId, String input) {
        // ❌ 业务代码硬编码路由
        if (input.contains("账单")) {
            return billing.chat(userId, input);
        } else if (input.contains("技术")) {
            return techSupport.chat(userId, input);
        } else if (input.contains("退款")) {
            return refund.chat(userId, input);
        }
        throw new IllegalArgumentException();
    }
}
```

### 问题

1. 路由逻辑硬编码，新增场景要改业务代码
2. LLM 完全可以自己判断该调哪个 Agent
3. 维护成本随 Agent 数量线性增长

### ✅ 修复（Subagent 模式，详见子 skill 7）

```java
@AiService
public interface CustomerSupportAgent {
    @SystemMessage("你是客服 Agent，根据用户问题调用合适工具")
    String handle(@MemoryId String userId, @UserMessage String input);
}

@Component
public class CustomerSupportTools {
    @Autowired private BillingAssistant billing;
    @Autowired private TechSupportAssistant techSupport;
    @Autowired private RefundAssistant refund;
    
    @Tool("处理账单问题")
    String billingTool(String question) {
        return billing.chat(question);
    }
    @Tool("处理技术问题")
    String techSupportTool(String question) {
        return techSupport.chat(question);
    }
    @Tool("处理退款问题")
    String refundTool(String question) {
        return refund.chat(question);
    }
}
```

---

## 错误 7：在 Controller 里 @Autowired ChatModel

### ❌ 反例

```java
@RestController
public class OrderController {
    @Autowired private ChatModel chatModel;  // ❌ 注入底层模型
    
    @PostMapping("/orders/ask")
    public String ask(@RequestParam String question) {
        return chatModel.chat(question);  // ❌ 绕过 AI Service
    }
}
```

### 问题

1. Controller 应该只做 Web 关注点
2. 业务逻辑泄漏到 Web 层
3. 无法复用

### ✅ 修复

```java
@AiService
public interface OrderAssistant {
    String ask(@UserMessage String question);
}

@RestController
public class OrderController {
    @Autowired private OrderAssistant orderAssistant;  // ✅ 注入 AI Service
    
    @PostMapping("/orders/ask")
    public String ask(@RequestParam String question) {
        return orderAssistant.ask(question);
    }
}
```

---

## 错误 8：忘记配置 ChatMemoryProvider 导致"假记忆"

### ❌ 反例

```java
@AiService
public interface Assistant {
    String chat(@MemoryId String sessionId, @UserMessage String msg);
}
// ❌ 没配 ChatMemoryProvider
```

**现象**：调用 `chat("s1", "我叫张三")` 后再调 `chat("s1", "我叫什么")`，LLM 不知道"张三"。

### 问题

1. `@MemoryId` 必须配合 `ChatMemoryProvider` 才有效
2. 没有 Provider，AI Service 不知道如何存消息

### ✅ 修复

```java
@Configuration
public class MemoryConfig {
    @Bean
    ChatMemoryProvider chatMemoryProvider() {
        return memoryId -> MessageWindowChatMemory.withMaxMessages(20);
    }
}
```

详见子 skill 4 `langchain4j-memory-patterns`。

---

## 错误 9：在 @AiService 接口方法上标注 @Tool

### ❌ 反例

```java
@AiService
public interface OrderAssistant {
    @Tool  // ❌ 错！@Tool 是给工具方法的，不是 AI Service 方法
    String chat(@UserMessage String msg);
}
```

### 问题

`@Tool` 是给"被 LLM 调用的工具方法"用的注解，`@AiService` 接口方法是"LLLM 调用的入口"，两者职责不同。

### ✅ 修复

```java
// AI Service 接口（被 Controller 调用）
@AiService
public interface OrderAssistant {
    String chat(@UserMessage String msg);
}

// 工具类（被 LLM 调用）
@Component
public class OrderTools {
    @Tool("查询订单")
    Order getOrder(@ToolParam("订单号") String orderNo) { ... }
}

// 配置
AiServices.builder(OrderAssistant.class)
    .chatLanguageModel(model)
    .tools(new OrderTools())  // ← 工具注入
    .build();
```

---

## 错误 10：流式接口用同步 ChatModel

### ❌ 反例

```java
@AiService
public interface StreamingAssistant {
    TokenStream stream(@UserMessage String msg);
}
// ❌ 配的是 ChatModel（同步）而非 StreamingChatModel
```

**现象**：调用 `stream()` 时报 `IllegalStateException`。

### ✅ 修复

```java
AiServices.builder(StreamingAssistant.class)
    .streamingChatLanguageModel(streamingModel)  // ← 必须用 StreamingChatModel
    .build();
```

详见子 skill 6 `langchain4j-streaming-sse`。

---

## 速查总结

| # | 反模式 | 修复方案 |
|---|--------|---------|
| 1 | 返回 String 后手解析 JSON | 改返回 POJO |
| 2 | PromptTemplate.apply() 替换变量 | 改用 `@V` |
| 3 | 方法体内 AiServices.create() | 改用 `@AiService` 注解 |
| 4 | SystemMessage 拼"请搜索" | 改用 ContentRetriever + Tools |
| 5 | 返回 Map<String, Object> | 改用具体 POJO |
| 6 | 业务代码 if/else 路由多 AI Service | 改用 Subagent 模式 |
| 7 | Controller @Autowired ChatModel | 改用 AI Service 接口 |
| 8 | @MemoryId 没配 ChatMemoryProvider | 必须配置 Provider |
| 9 | AI Service 方法标注 @Tool | @Tool 只能标在工具方法上 |
| 10 | 流式接口用同步 ChatModel | 改用 StreamingChatModel |
