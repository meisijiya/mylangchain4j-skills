---
name: langchain4j-tools-and-mcp
description: Use when defining @Tool methods, @ToolParam descriptions, Function Calling in langchain4j 1.15.1, registering tools via Class instance / Lambda / Spring @Component / ToolProvider, integrating MCP (Model Context Protocol) clients with StdioMcpTransport or HttpMcpTransport, McpClient + McpToolProvider, or handling tool execution errors and virtual thread safety in tool methods.
---

# LangChain4j @Tool 工具调用与 MCP 集成

> 🎯 **核心信条**：工具是 LLM 的"手和脚"——`@Tool` 注解让 LLM 自主决定何时调哪个方法
> 🏷️ **版本基线**：langchain4j **1.15.1**
> 📦 **关键依赖**：`langchain4j` + `langchain4j-mcp`（MCP 时）

---

## 一、为什么 @Tool 是 Agent 能力的核心？

### 1.1 对比：手写 Function Calling vs @Tool

**❌ 手写 Function Calling（5 步）**：
```java
// 1. 手动定义工具 schema
List<Map<String, Object>> tools = List.of(Map.of(
    "type", "function",
    "function", Map.of("name", "getWeather", "description", "获取天气",
                       "parameters", Map.of("type", "object", "properties", Map.of("city", Map.of("type", "string"))))
));
// 2. 把 schema 发给 LLM
// 3. 拿到 LLM 调工具的指令（手解析 JSON）
// 4. 自己调方法
// 5. 把结果发回 LLM（手拼格式）
```

**✅ @Tool 注解（1 步）**：
```java
class WeatherTools {
    @Tool("获取天气")
    String getWeather(@ToolParam("城市") String city) {
        return "Sunny in " + city;
    }
}
// 框架自动：生成 schema、解析 LLM 指令、调方法、回传结果
```

**收益**：90% 样板代码消失，类型安全，LLM 决策智能化。

### 1.2 @Tool 自动帮你做的事

| 工作 | 传统方式 | @Tool |
|------|---------|-------|
| 工具 schema | 手写 JSON | 注解反射自动生成 |
| LLM 决策 | 看 prompt 提示 | 框架注入 tool_choice |
| 参数解析 | 手解析 LLM 输出的 args | 自动反序列化 |
| 工具调用 | if/else 路由 | 反射自动调方法 |
| 结果回传 | 手拼 message | 框架自动转 ToolExecutionMessage |
| 多轮工具调用 | 手维护 | 框架自动循环 |

---

## 二、渐进式三段式

### 第一段：极简骨架（10 行最小可运行）

📂 详见 `references/skeleton.md`

**3 步启用**：
1. 写一个 `@Component` 工具类，方法标 `@Tool`
2. 注入到 AI Service 配置：`.tools(new MyTools())`
3. LLM 自主决定调哪个方法

### 第二段：高阶进阶

📂 详见 `references/advanced.md`

涵盖：
- @Tool 注解详解（description / name / returnBehavior）
- @ToolParam 详细描述
- 5 种工具注册方式
- 复杂参数（POJO、List、Optional）
- 错误处理（返回错误 vs 抛异常）
- **MCP 集成**（stdio + HTTP/SSE）
- 动态 ToolProvider
- 并发安全工具方法

### 第三段：常见错误与修复

📂 详见 `references/pitfalls.md`

10 大常见错误表格，详见 references。

---

## 三、@Tool 注解速查

### 3.1 方法级别注解

| 注解 | 作用 | 示例 |
|------|------|------|
| `@Tool` | 标记方法为工具 | `@Tool("获取天气") String getWeather(...)` |
| `@ToolParam` | 描述工具参数 | `@ToolParam("城市名") String city` |

### 3.2 @Tool 关键参数

| 参数 | 作用 | 默认 |
|------|------|------|
| `value()` | 工具描述（LLM 用此决定何时调用） | ""（必须填写） |
| `name()` | 工具名（暴露给 LLM） | 方法名 |

### 3.3 @ToolParam 关键参数

| 参数 | 作用 |
|------|------|
| `value()` | 参数描述（LLM 用此理解参数含义） |
| `required()` | 是否必填（默认 true） |

---

## 四、5 种工具注册方式对比

| 方式 | 代码 | 适用场景 |
|------|------|---------|
| **Class 实例** | `.tools(new WeatherTools())` | 工具类无 Spring 依赖 |
| **Spring @Component** | `@Component class WeatherTools` + 注入 | 推荐，依赖 Spring 生态 |
| **Lambda** | `.tools("search", desc, q -> search(q))` | 快速原型 |
| **ToolProvider** | `.toolProvider(provider)` | 动态工具（运行时决定） |
| **MCP** | `.toolProvider(McpToolProvider)` | 远程工具（跨进程） |

---

## 五、最佳实践

### 5.1 工具方法设计三原则

1. **纯净**：只做"获取信息"或"执行原子操作"，不混入业务逻辑
2. **明确 description**：让 LLM 准确知道何时调用
3. **明确 @ToolParam**：让 LLM 准确传参

### 5.2 何时不该用 @Tool

- 工具方法参数是"内部状态"（应用上下文、用户 session）—— LLM 不知道
- 工具方法有副作用且不可逆（删除、支付）—— 应用层校验 + HITL
- 工具方法返回值过大（> 1MB）—— 影响 LLM 上下文窗口

### 5.3 工具 vs Service 调用

| 维度 | @Tool | 普通 Service |
|------|-------|------------|
| 调用方 | LLM | 业务代码 |
| 决定权 | LLM 自主 | 代码显式 |
| 参数来源 | LLM 从对话中提取 | 业务参数 |
| 错误处理 | 返回错误字符串让 LLM 调整 | 抛业务异常 |

---

## 六、MCP（Model Context Protocol）集成

### 6.1 两种传输方式

| 方式 | 适用 | 示例 |
|------|------|------|
| **stdio** | 本地子进程 MCP Server | `npx -y @modelcontextprotocol/server-everything` |
| **HTTP + SSE** | 远程 MCP Server | `http://localhost:3001/sse` |

### 6.2 完整配置示例

```java
McpTransport transport = new StdioMcpTransport.Builder()
    .command(List.of("npx", "-y", "@modelcontextprotocol/server-everything@0.6.2"))
    .logEvents(true)
    .build();

McpClient mcpClient = new DefaultMcpClient.Builder()
    .transport(transport)
    .build();

ToolProvider toolProvider = McpToolProvider.builder()
    .mcpClients(List.of(mcpClient))
    .build();

Assistant assistant = AiServices.builder(Assistant.class)
    .chatLanguageModel(model)
    .toolProvider(toolProvider)  // ← MCP 工具自动注册
    .build();
```

---

## 七、与其他子 skill 的关系

```
ai-services（本 skill 之前）── 地基：AI Service 接口
    ↓
本 skill (tools-and-mcp)     ── 扩展：@Tool 工具调用
    ↓
    ├── concurrency-safety：工具方法在虚拟线程上的安全
    ├── rag：用 @Tool 包装 RAG 检索（备选方案）
    └── agents-advanced：Subagent 通过 @Tool 互相调用
```

---

## 八、必读引用

- 📂 [极简骨架](./references/skeleton.md)
- 📂 [高阶进阶](./references/advanced.md)
- 📂 [常见错误](./references/pitfalls.md)
- 📂 [主 skill 反模式黑名单 - 架构层级](../langchain4j-springboot-master/references/anti-patterns.md#类别-2架构层级反模式绝对禁止)
- 📂 [主 skill 决策树 - 决策点 5](../langchain4j-springboot-master/references/decision-tree.md)
- 📂 [springboot3-skill 协同指南](../langchain4j-springboot-master/references/springboot3-compatibility.md)

---

## 九 🤝 springboot3-skill 协同：@Tool → Service 模式

> 当 springboot3-skill 加载时，`@Tool` 必须**只调业务 Service**。详见 `../langchain4j-springboot-master/references/springboot3-compatibility.md` 的 JC-1 / JC-2 / JC-4 / JC-10。

### 9.1 核心规则

`@Tool` 方法体内的业务逻辑必须**通过 Service 层**访问，**不**直接调 Mapper。

### 9.2 5 大必含模式

1. **`@Tool` 类必须是 `@Component`**：能被 Spring 注入
2. **`@Tool` 类通过构造器注入 Service**：不通过 @Autowired 字段注入（虚拟线程友好）
3. **`@Tool` 返回 VO**：不用 Entity（继承 springboot3 防错点 1）
4. **`@Tool` 列表方法必须接 pageNo/pageSize 参数**（继承 springboot3 防错点 5）
5. **`@Tool` 不在方法体内做事务管理**：依赖 Service 层的 @Transactional

### 9.3 完整示例（与 springboot3-skill 协同）

```java
@Component
@RequiredArgsConstructor
public class OrderQueryTools {
    private final OrderService orderService;  // ✅ 注入 Service（不注入 Mapper）

    @Tool("按客户 ID 分页查订单")
    public PageResult<OrderVO> queryByCustomerId(
        @ToolParam("客户 ID") Long customerId,
        @ToolParam("页码，从 1 开始") int pageNo,
        @ToolParam("每页条数") int pageSize
    ) {
        // ✅ 调 Service（事务管理 + VO 转换 + 分页 都在 Service 内部）
        return orderService.pageByCustomerId(customerId, pageNo, pageSize);
    }
}
```

```java
@Component
@RequiredArgsConstructor
public class CustomerQueryTools {
    private final CustomerService customerService;

    @Tool("按名字查客户（返回 VO）")
    public CustomerVO queryByName(@ToolParam("名字") String name) {
        // ✅ 业务 Service 转 VO + 异常处理 + 鉴权
        return customerService.findByName(name)
            .orElseThrow(() -> new BizException(4041, "客户不存在"));
    }
}
```

### 9.4 ❌ 错误示例（违反 JC-1 + JC-2 + JC-10）

```java
@Component
public class BadOrderTools {
    @Autowired OrderMapper orderMapper;  // ❌ 直接注入 Mapper

    @Tool
    public List<Order> queryByCustomerId(Long customerId) {  // ❌ 返回 List<Entity>
        return orderMapper.selectList(
            new LambdaQueryWrapper<Order>().eq(Order::getCustomerId, customerId)
        );
    }
}
```

**为什么是错的**：
- 违反 springboot3 防错点 1（不应返回 Entity 给 Controller 之外的层）
- 违反 springboot3-skill 的"AI 不直连 DB"边界（JC-10）
- 未来 springboot3-skill 加缓存/分页/审计时无法拦截

---

**接下来阅读顺序**：
1. 跑通 `skeleton.md` 的 10 行最小例子
2. 按需深入 `advanced.md` 的 MCP / ToolProvider / 错误处理
3. 出问题对照 `pitfalls.md` 修复
4. 跟 springboot3-skill 协同时必读 `springboot3-compatibility.md` 的 §4.1
