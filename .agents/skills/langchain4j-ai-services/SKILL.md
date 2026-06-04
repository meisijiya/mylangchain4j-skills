---
name: langchain4j-ai-services
description: Use when defining declarative AI Service interfaces with @AiService, @SystemMessage, @UserMessage, @V variable injection, @MemoryId, @Tool binding, structured POJO return types, or any interface-based LLM programming in langchain4j 1.15.1. Triggered by mentions of "AI Service interface", "declarative interface", "interface-based LLM", "structured output", "POJO return", or any code generation task that should use the high-level AI Services paradigm instead of ChatModel.chat(). **When springboot3-skill is also loaded** (recommended), @AiService methods that touch business data MUST call Service layer (not MyBatis Mapper directly) and return VO (not Entity) — see `../langchain4j-springboot-master/references/springboot3-compatibility.md`.
---

# LangChain4j AI Services 范式

> 🎯 **核心信条**：**接口 + 注解 = AI Service**。永远先想"能否用 `@AiService` 接口"，再考虑 `ChatModel`。
> 🏷️ **适用版本**：langchain4j **1.15.1**
> 📦 **依赖**：`langchain4j`（含 `langchain4j-spring-boot-starter`）

---

## 一、为什么 AI Services 是第一公民？

### 1.1 对比：传统 vs AI Services

**❌ 传统命令式（5 步）**：
```java
// 1. 创建 ChatModel
ChatModel model = OpenAiChatModel.builder().apiKey("...").build();
// 2. 准备消息
List<ChatMessage> messages = List.of(
    SystemMessage.from("你是助手"),
    UserMessage.from("你好")
);
// 3. 拼参数（易错）
PromptTemplate template = PromptTemplate.from("请用{{style}}回答：{{q}}");
UserMessage msg = template.apply(Map.of("style", "礼貌", "q", "你好")).toUserMessage();
// 4. 调用
ChatResponse response = model.chat(msg);
// 5. 解析（易错）
String answer = response.aiMessage().text();
```

**✅ AI Services 声明式（1 步）**：
```java
@AiService
public interface Assistant {
    @SystemMessage("你是助手")
    String chat(@V("style") String style, @UserMessage String q);
}
// 用：assistant.chat("礼貌", "你好")
```

**收益**：3-5 倍代码量缩减，类型安全，框架帮你处理 90% 样板。

### 1.2 AI Services 自动帮你做的事

| 工作 | 传统方式 | AI Services |
|------|---------|-------------|
| Prompt 模板 | `PromptTemplate.from().apply()` | `@SystemMessage` + `@V` |
| 消息历史 | 手动 `List<ChatMessage>` | `@MemoryId` + ChatMemoryProvider |
| 工具调用 | 手写 Function Calling JSON | `@Tool` 注解 |
| 结构化输出 | 拿到 String 后 ObjectMapper | 直接返回 POJO |
| 流式输出 | `collect(handler)` | `TokenStream` + `onPartialResponse` |
| RAG | SystemMessage 拼"请搜索" | `.contentRetriever(retriever)` |
| Agent 编排 | if/else 路由 | Subagent + ToolProvider |

---

## 二、渐进式三段式

### 第一段：极简骨架（10 行最小可运行）

📂 详见 `references/skeleton.md`

**核心要点**：
```java
// 1. 定义接口
@AiService
public interface Assistant {
    String chat(@UserMessage String message);
}

// 2. Spring 自动注入（无需 @Bean）
@RestController
class Controller {
    @Autowired Assistant assistant;
    @PostMapping("/chat") String chat(String m) { return assistant.chat(m); }
}

// 3. application.yml 配 ChatModel（由 Spring Boot starter 自动配置）
```

### 第二段：高阶进阶

📂 详见 `references/advanced.md`

涵盖：
- `@V` 变量注入（替代 PromptTemplate）
- `@SystemMessage` 从文件加载（`fromResource=...`）
- 结构化 POJO 输出
- 多轮对话接入 ChatMemoryProvider
- `@Tool` 工具绑定
- `.contentRetriever()` RAG 注入
- 异常处理（LLM 幻觉、结构化解析失败）

### 第三段：常见错误与修复

📂 详见 `references/pitfalls.md`

| 错误 | 反例片段 | 修复 |
|------|---------|------|
| 拿到 String 后手解析 JSON | `if (json.startsWith("```json")) ...` | 改返回 POJO |
| 用 PromptTemplate.apply() | `template.apply(Map.of(...))` | 改用 `@V` |
| 方法体内 AiServices.create | `AiServices.create(Assistant.class, model)` | 改用 `@AiService` 注解 |
| SystemMessage 拼"请搜索" | `@SystemMessage("请搜索{{q}}")` | 改用 ContentRetriever |
| 返回 Object 后强转 | `Map<String, Object> result` | 改用具体 POJO |

---

## 三、注解速查

### 3.1 接口与类级别

| 注解 | 位置 | 作用 | 示例 |
|------|------|------|------|
| `@AiService` | interface | 标记为 AI Service 接口，Spring 自动生成实现 | `@AiService public interface Assistant {...}` |

### 3.2 方法级别

| 注解 | 作用 | 示例 |
|------|------|------|
| `@SystemMessage` | 系统消息模板（每次调用都带） | `@SystemMessage("你是{{role}}") String chat(@V("role") String r, @UserMessage String q)` |
| `@UserMessage` | 用户消息模板（可省略，自动用第一个 String 参数） | `@UserMessage("请用{{style}}风格回答")` |
| `@V("name")` | 注入变量到 `{{name}}` 占位符 | `@V("style") String style` |
| `@MemoryId` | 多用户隔离的记忆 ID | `String chat(@MemoryId String sessionId, @UserMessage String msg)` |

### 3.3 参数级别

| 注解 | 作用 | 示例 |
|------|------|------|
| `@UserMessage` | 标记为用户消息（可省略） | `chat(@UserMessage String msg)` |
| `@MemoryId` | 多用户隔离 ID | `chat(@MemoryId String userId, @UserMessage String msg)` |
| `@V("name")` | 模板变量 | `chat(@V("name") String userName, @UserMessage String msg)` |

### 3.4 返回类型

| 返回类型 | 行为 |
|---------|------|
| `String` | 纯文本响应（最简单） |
| `POJO` (如 `Person`) | 框架自动 JSON 解析，结构化输出 |
| `Response<POJO>` | 同上 + 访问 token 用量、finish reason 等元数据 |
| `TokenStream` | 流式输出（必须配合 `StreamingChatModel`） |
| `List<ChatMessage>` | 完整消息历史（用户 + AI 消息） |

---

## 四、最佳实践

### 4.1 接口设计三原则

1. **单一职责**：一个 AI Service 接口 = 一个业务能力
   - ❌ 一个万能 `Assistant` 接口（queryOrder、cancelOrder、recommendProduct...）
   - ✅ `OrderAssistant` + `RefundAssistant` + `ProductAssistant` 分开

2. **参数不超过 5 个**：超过 5 个考虑用 POJO 包装
   ```java
   // ❌ 6 个参数
   String chat(@V("a") String a, @V("b") String b, @V("c") String c, ...);
   
   // ✅ POJO 包装
   String chat(ChatRequest request);
   record ChatRequest(String a, String b, String c, ...) {}
   ```

3. **方法命名体现意图**：`chat()` / `extract()` / `summarize()` / `recommend()` / `translate()`

### 4.2 何时该用 ChatModel 而不是 AI Service

**AI Service 解决不了的场景**：
- 需要**完全控制**消息列表的构造（自定义 messages + tools + toolChoice 等）
- 需要**逐个 ChatMessage 操作**（如在 LLM 响应后插入自定义 ToolExecutionMessage）
- 需要**底层 API 的特殊参数**（如 `toolChoice` 强制调某个工具）

**判断原则**：先用 AI Service，**搞不定时**再降级到 ChatModel。

### 4.3 SystemMessage 编写原则

1. **明确角色身份**：`你是某公司的客服助手` 比 `你是助手` 更有效
2. **设定边界**：`不要回答与订单/退款/物流无关的问题`
3. **给出示例**（Few-Shot）：对结构化输出尤其有效
4. **指定输出格式**：`回答必须用 JSON 格式：{"key": "value"}`
5. **避免长篇大论**：50-200 字最佳，过长消耗 token 且可能干扰 LLM

---

## 五、与其他子 skill 的关系

```
ai-services（本 skill）── 地基
    ↓
    ├── memory-patterns：本 skill 接口加 @MemoryId 参数
    ├── tools-and-mcp：本 skill 接口方法 + @Tool 工具类
    ├── rag：本 skill 注入 ContentRetriever
    ├── streaming-sse：本 skill 方法返回 TokenStream
    ├── agents-advanced：本 skill 接口 + @Tool = 基础 Agent
    └── concurrency-safety：本 skill 接口在多线程下的安全使用
```

**典型组合**：
```java
@AiService  // ← 本 skill 定义
public interface SmartAssistant {
    @SystemMessage("你是{{company}}的客服")
    String chat(
        @MemoryId String userId,  // ← 来自 memory-patterns
        @V("company") String company,
        @UserMessage String msg
    );
}

// 配置时：
AiServices.builder(SmartAssistant.class)
    .chatLanguageModel(model)  // 来自 springboot-setup
    .chatMemoryProvider(provider)  // 来自 memory-patterns
    .tools(myTools)  // 来自 tools-and-mcp
    .contentRetriever(retriever)  // 来自 rag
    .build();
```

---

## 六、必读引用

- 📂 [极简骨架](./references/skeleton.md)：10 行最小可运行
- 📂 [高阶进阶](./references/advanced.md)：所有注解详解
- 📂 [常见错误](./references/pitfalls.md)：反模式修复
- 📂 [主 skill 反模式黑名单](../langchain4j-springboot-master/references/anti-patterns.md)
- 📂 [主 skill 决策树](../langchain4j-springboot-master/references/decision-tree.md)
- 📂 [springboot3-skill 协同指南](../langchain4j-springboot-master/references/springboot3-compatibility.md)

---

## 七 🤝 springboot3-skill 协同（重要！）

> 当 springboot3-skill 加载时，本子 skill 的所有代码必须遵守以下规则。详见 `../langchain4j-springboot-master/references/springboot3-compatibility.md` 的 JC-1 / JC-2 / JC-5 / JC-6 / JC-10。

### 7.1 @AiService 调 Service（不调 Mapper）

**核心规则**：`@AiService` 方法体内的业务逻辑**必须**通过 Service 层访问，**不**直接调 MyBatis Mapper。

✅ **正确**（AI 层通过 @Tool 调 Service）：
```java
@AiService
public interface CustomerAssistant {
    @Tool("查客户")
    CustomerVO queryCustomer(@ToolParam("名字") String name);
}

@Component
class CustomerTools {
    @Autowired CustomerService customerService;  // 走 Service

    @Tool
    public CustomerVO queryCustomer(String name) {
        return customerService.findByName(name).orElseThrow();
    }
}
```

❌ **错误**（AI 层直连 Mapper，违反 JC-1 + JC-10）：
```java
@Component
class CustomerTools {
    @Autowired CustomerMapper customerMapper;  // ❌ 直接调 Mapper

    @Tool
    public Customer queryCustomer(String name) {
        return customerMapper.selectByName(name);  // ❌ 返回 Entity
    }
}
```

### 7.2 @Tool 返回类型必须是 VO

继承 springboot3-skill 防错点 1：**Controller / @Tool 出参必须是 VO**。

```java
// ✅ 正确
@Tool
public CustomerVO queryCustomer(String name) { ... }

// ❌ 错误（违反 springboot3 防错点 1 + JC-2）
@Tool
public Customer queryCustomer(String name) { ... }
```

### 7.3 @Tool 列表必须分页

继承 springboot3-skill 防错点 5：列表必须分页（违反 JC-4）。

```java
@Tool("分页查客户")
public PageResult<CustomerVO> pageQuery(
    @ToolParam("页码") int pageNo,
    @ToolParam("页大小") int pageSize
) { ... }
```

### 7.4 接口与 springboot3-skill 的 service 一一对应

| springboot3-skill 生成 | 本 skill AI 接口对应 |
|----------------------|-------------------|
| `CustomerService` (findByName / page) | `CustomerAssistant.queryCustomer / pageQuery` |
| `OrderService` (findByCustomerId) | `OrderAssistant.queryOrders` |
| `ProductService` (search) | `ProductAdvisorAssistant.search` |

**1:1 映射**——每个 Service 对应一个 @AiService 子接口。

---
