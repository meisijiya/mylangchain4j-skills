# AI Services 高阶进阶

> 从 10 行骨架走向生产级 AI Service 接口

---

## 1. @SystemMessage 设定角色

```java
@AiService
public interface Assistant {
    @SystemMessage("""
        你是 Acme 公司的客服助手，名叫 Alice。
        - 你的职责是回答订单、退款、物流问题
        - 礼貌、专业、简洁
        - 不要回答与业务无关的话题
        """)
    String chat(@UserMessage String message);
}
```

**多行 SystemMessage 用 `"""text blocks"""`**，注意缩进会被原样保留。

### 1.1 从外部文件加载（推荐用于长 prompt）

```java
@AiService
public interface Assistant {
    @SystemMessage(fromResource = "prompts/assistant-system.txt")
    String chat(@UserMessage String message);
}
```

文件 `src/main/resources/prompts/assistant-system.txt`：
```
你是 Acme 公司的客服助手，名叫 Alice。
- 你的职责是回答订单、退款、物流问题
- 礼貌、专业、简洁
```

**优势**：prompt 改动无需重新编译，方便运营调整。

---

## 2. @V 变量注入（替代 PromptTemplate）

**❌ 传统 PromptTemplate**：
```java
PromptTemplate t = PromptTemplate.from("你是{{role}}，请用{{style}}回答");
UserMessage msg = t.apply(Map.of("role", "客服", "style", "礼貌")).toUserMessage();
String r = chatModel.chat(msg).aiMessage().text();
```

**✅ @V 注解**：
```java
@AiService
public interface Assistant {
    @SystemMessage("你是{{role}}，请用{{style}}回答")
    String chat(
        @V("role") String role,
        @V("style") String style,
        @UserMessage String question
    );
}

// 用
String r = assistant.chat("客服", "礼貌", "怎么退货？");
```

**优势**：类型安全，IDE 自动补全，参数顺序自由。

---

## 3. 结构化 POJO 输出

**❌ 手动解析 JSON**：
```java
String json = chatModel.chat("提取姓名、年龄").aiMessage().text();
if (json.startsWith("```json")) json = json.substring(7);
Person p = objectMapper.readValue(json, Person.class);
```

**✅ 直接返回 POJO**：
```java
record Person(String name, int age) {}

@AiService
public interface PersonExtractor {
    @SystemMessage("从文本中提取人物的姓名和年龄。返回 JSON 格式。")
    Person extract(@UserMessage String text);
}

// 用
Person p = extractor.extract("张三今年 25 岁");
// Person[name=张三, age=25]
```

**框架自动完成**：
- 注入 LLM schema（Person 的字段）
- LLM 返回结构化 JSON
- 框架自动 parse 成 POJO
- 解析失败自动重试

### 3.1 复杂 POJO（嵌套 + 集合）

```java
record Address(String city, String street) {}
record Person(String name, int age, Address address, List<String> hobbies) {}

@AiService
public interface PersonExtractor {
    Person extract(@UserMessage String text);
}
```

LLM 会自动生成嵌套结构。

### 3.2 错误处理

```java
try {
    Person p = extractor.extract(text);
} catch (OutputParsingException e) {
    // 解析失败（LLM 幻觉 / 字段缺失）
    log.warn("LLM 输出无法解析为 Person: {}", e.getMessage());
    // 降级策略：返回默认值 / 重试 / 抛业务异常
}
```

---

## 4. @MemoryId 多轮对话

```java
@AiService
public interface Assistant {
    @SystemMessage("你是助手")
    String chat(@MemoryId String sessionId, @UserMessage String message);
}
```

**配置 ChatMemoryProvider**（详见 `langchain4j-memory-patterns` 子 skill）：

```java
@Configuration
public class MemoryConfig {
    @Bean
    ChatMemoryProvider chatMemoryProvider() {
        return memoryId -> MessageWindowChatMemory.withMaxMessages(20);
    }
}
```

**用**：
```java
// 同一 sessionId 共享记忆
assistant.chat("session-1", "我叫张三");    // session-1 记忆 ["我叫张三"]
assistant.chat("session-1", "我叫什么？");  // session-1 记得 → "你叫张三"
assistant.chat("session-2", "我叫什么？");  // session-2 不知道 → "请告诉我"
```

**⚠️ 官方警告**：同 `@MemoryId` 不能并发调用，详见 `langchain4j-concurrency-safety`。

---

## 5. @Tool 工具绑定

详见 `langchain4j-tools-and-mcp` 子 skill。简略：

```java
@Component
class MyTools {
    @Tool("查询订单")
    Order getOrder(@ToolParam("订单号") String orderNo) {
        return orderService.query(orderNo);
    }
}

@AiService
public interface Assistant {
    String chat(@UserMessage String msg);
}

// 配置时 .tools(new MyTools())
```

---

## 6. RAG 内容检索器

详见 `langchain4j-rag` 子 skill。简略：

```java
@AiService
public interface Assistant {
    String chat(@UserMessage String question);
}

// 配置
ContentRetriever retriever = EmbeddingStoreContentRetriever.builder()
    .embeddingStore(store)
    .embeddingModel(embeddingModel)
    .maxResults(3)
    .build();

AiServices.builder(Assistant.class)
    .chatLanguageModel(model)
    .contentRetriever(retriever)
    .build();
```

**优势**：LLM 收到的问题会自动附带检索内容，无需在 SystemMessage 拼"请搜索"。

---

## 7. 流式输出

详见 `langchain4j-streaming-sse` 子 skill。简略：

```java
@AiService
public interface StreamingAssistant {
    TokenStream stream(@UserMessage String message);
}

// 用
streamingAssistant.stream("讲个故事")
    .onPartialResponse(token -> System.out.print(token))
    .onCompleteResponse(resp -> System.out.println("DONE"))
    .onError(e -> log.error("Stream error", e))
    .start();
```

**注意**：必须用 `StreamingChatLanguageModel`，且 `@AiService` 不能放在 Spring 接口上（因为要 builder）。

---

## 8. Response<POJO> 元数据

```java
record Person(String name, int age) {}

@AiService
public interface PersonExtractor {
    @SystemMessage("...")
    Response<Person> extract(@UserMessage String text);
}

Response<Person> resp = extractor.extract(text);
Person p = resp.content();
TokenUsage usage = resp.tokenUsage();  // token 消耗
FinishReason reason = resp.finishReason();  // 停止原因
```

**生产用途**：成本控制（按 token 计费）、限流（接近上限时拒绝）、调试。

---

## 9. 异常处理全景

| 异常 | 触发 | 处理 |
|------|------|------|
| `OutputParsingException` | LLM 输出无法 parse 成 POJO | 重试 1-2 次 → 降级 |
| `HallucinatedToolNameException` | LLM 调了不存在的 tool | 重新声明工具 |
| `ToolExecutionException` | tool 内部抛异常 | tool 方法内 try-catch |
| `ModelProviderException` | API 错误（401/429/500） | 退避重试（详见子 skill 8） |
| `TimeoutException` | LLM 调用超时 | 降级响应 + 监控告警 |

**生产建议**：
```java
try {
    return assistant.chat(message);
} catch (ModelProviderException e) {
    if (e.statusCode() == 429) {
        // 限流：返回排队提示
        return "当前请求过多，请稍后重试";
    }
    throw e;
}
```

---

## 10. Spring Boot @AiService 完整配置

```java
@AiService(
    wiringMode = AiServiceWiringMode.EXPLICIT,  // ← 显式注入，避免 Bean 冲突
    chatModel = "openAiChatModel",             // ← 指定 Bean 名称
    chatMemoryProvider = "chatMemoryProvider", // ← 详见子 skill 4
    contentRetriever = "contentRetriever",     // ← 详见子 skill 5
    tools = {"orderTools", "userTools"}        // ← 详见子 skill 3
)
public interface Assistant {
    String chat(@MemoryId String userId, @UserMessage String msg);
}
```

**多模型场景**：用 `wiringMode = EXPLICIT` 显式指定。

---

## 进阶检查清单

完成本阶段后，你的 AI Service 应该具备：

- [ ] `@SystemMessage` 设定角色
- [ ] `@V` 变量注入替代 PromptTemplate
- [ ] 返回 POJO 而非 String
- [ ] `@MemoryId` 多轮对话
- [ ] 异常处理（解析失败、API 错误）
- [ ] `Response<POJO>` 获取 token 用量
- [ ] 工具绑定（如需要）
- [ ] RAG 检索器（如需要）
- [ ] 流式输出（如需要）
