---
name: langchain4j-agents-advanced
description: Use when building advanced Agent systems with langchain4j 1.15.1 - Subagent patterns, LangGraph4j state machines, HITL human-in-the-loop, Sequential/Parallel/Hierarchical workflows, Agent monitoring, or multi-agent orchestration. Triggered by mentions of "Agent", "Subagent", "Multi-Agent", "LangGraph4j", "状态机", "HITL", "人机协同", "Sequential", "Parallel", "Hierarchical", "agentic", "Agent Monitor", "CustomerSupportAgent", "路由", "工作流", or any complex agent orchestration beyond basic AI Service + @Tool.
---

# LangChain4j 高级 Agent 范式

> 🎯 **核心信条**：**AI Service + @Tool = 基础 Agent**。复杂场景用 Subagent、LangGraph4j、工作流编排。
> 🏷️ **适用版本**：langchain4j **1.15.1**
> 📦 **依赖**：`langchain4j` + `langchain4j-spring-boot-starter` + `langgraph4j`（可选）

---

## 一、为什么需要高级 Agent？

### 1.1 基础 Agent 的局限

**基础 Agent（AI Service + @Tool）**：
```java
@AiService
public interface Assistant {
    @SystemMessage("你是助手，可以查询天气和翻译")
    String chat(@UserMessage String msg);
}

@Component
class Tools {
    @Tool("查询天气")
    String getWeather(String city) { return "Sunny in " + city; }
    
    @Tool("翻译文本")
    String translate(String text) { return "Translated: " + text; }
}
```

**问题**：
- 所有工具平铺在一个 Agent 中，职责不清
- 新增工具需要修改 Agent 的 SystemMessage
- 无法处理复杂的多步骤工作流
- 缺乏状态管理和错误恢复

### 1.2 高级 Agent 的价值

| 场景 | 基础 Agent | 高级 Agent |
|------|-----------|-----------|
| 简单问答 | ✅ 够用 | ❌ 过度设计 |
| 客服路由 | ❌ if/else 硬编码 | ✅ Subagent 自动路由 |
| 复杂审批流 | ❌ 无法实现 | ✅ HITL + 状态机 |
| 数据处理管道 | ❌ 单步执行 | ✅ Sequential/Parallel |
| 错误恢复 | ❌ 从头开始 | ✅ 状态持久化 + 恢复 |

---

## 二、渐进式三段式

### 第一段：极简骨架（10 行最小可运行）

📂 详见 `references/skeleton.md`

**核心要点**：
```java
// 1. 基础 Agent = AI Service + @Tool
@Component
class WeatherTools {
    @Tool("获取天气")
    String getWeather(@ToolParam("城市") String city) {
        return "Sunny, 22°C in " + city;
    }
}

@AiService
public interface WeatherAgent {
    @SystemMessage("你可以查询天气")
    String chat(@UserMessage String msg);
}

// 2. Subagent = 一个 Agent 调用另一个 Agent 作为 @Tool
@Component
class SubagentTools {
    @Autowired WeatherAgent weatherAgent;
    
    @Tool("处理天气相关问题")
    String handleWeather(String question) {
        return weatherAgent.chat(question);
    }
}
```

### 第二段：高阶进阶

📂 详见 `references/advanced.md`

涵盖：
- **基础 Agent**：AI Service + @Tool 组合，ReAct 模式
- **Subagent 模式**：多 Agent 分工，CustomerSupportAgent 路由示例
- **LangGraph4j 状态机**：状态定义、节点、边、循环、条件分支
- **HITL 人机协同**：关键决策点确认、工具调用审批、中断 + 恢复
- **工作流模式**：Sequential、Parallel、Hierarchical、MapReduce
- **Agent Monitor**：执行轨迹、Token 消耗、Langfuse 集成

### 第三段：常见错误与修复

📂 详见 `references/pitfalls.md`

| 错误 | 问题 | 修复 |
|------|------|------|
| 业务代码 if/else 路由多 Agent | 路由硬编码，新增 Agent 要改代码 | Subagent 模式，LLM 自动路由 |
| Agent 状态丢失（异常中断） | 重启后从头开始 | 状态持久化 + 恢复机制 |
| 无 HITL 机制（高风险操作） | AI 自主执行危险操作 | 关键点人工确认 |
| Agent 循环调用（无 maxIterations） | 无限循环消耗 Token | 设置 maxIterations 限制 |
| Subagent 嵌套过深 | 响应延迟高，难以调试 | 控制嵌套层级（≤3） |
| 工具调用无超时 | 长时间阻塞 | 设置超时 + 降级 |
| 工具返回值过大（token 超限） | LLM 上下文溢出 | 分页、摘要、截断 |
| Agent 并发安全（同 memoryId） | 数据竞争 | 独立 memoryId + 锁 |
| Agent 状态未持久化（重启丢失） | 会话中断 | Redis 持久化 |
| 监控缺失（无法追踪问题） | 生产问题难排查 | Langfuse 集成 |

---

## 三、决策树：何时用哪种模式

```
用户请求
    ↓
是否需要多步骤？ ──否──→ 基础 Agent（AI Service + @Tool）
    ↓是
是否需要状态机？ ──否──→ Subagent 模式
    ↓是
是否需要人工介入？ ──否──→ LangGraph4j 状态机
    ↓是
HITL + LangGraph4j
```

---

## 四、与其他子 skill 的关系

```
ai-services（地基）── 本 skill 的基础
    ↓
    ├── tools-and-mcp：本 skill 的 @Tool 工具层
    ├── memory-patterns：本 skill 的 @MemoryId 多用户隔离
    ├── concurrency-safety：本 skill 的并发安全
    ├── rag：本 skill 的知识增强
    └── agents-advanced（本 skill）：高级 Agent 编排
```

**典型组合**：
```java
@AiService  // ← 来自 ai-services
public interface CustomerSupportAgent {
    @SystemMessage("你是客服Agent，根据问题类型调用对应工具")
    String handle(
        @MemoryId String userId,  // ← 来自 memory-patterns
        @UserMessage String userInput
    );
}

// 工具层：Subagent 模式
@Component
class CustomerSupportTools {
    @Autowired BillingAgent billing;      // ← 来自本 skill 的 Subagent
    @Autowired TechSupportAgent techSupport;
    @Autowired RefundAgent refund;
    
    @Tool("处理账单问题")
    String billingTool(String q) { return billing.chat(q); }
    // ...
}
```

---

## 五、快速参考

### Subagent 模式速查

| 模式 | 适用场景 | 示例 |
|------|---------|------|
| 路由 | 用户意图分类 | CustomerSupportAgent → Billing/Tech/Refund |
| 链式 | 多步骤流水线 | Research → Write → Review |
| 并行 | 独立任务加速 | 同时查天气 + 查汇率 + 查新闻 |

### LangGraph4j 速查

| 概念 | 说明 |
|------|------|
| State | 共享状态对象（record） |
| Node | 处理节点（@Component） |
| Edge | 状态转移（条件判断） |
| START/END | 图的入口/出口 |

### HITL 速查

| 场景 | 实现方式 |
|------|---------|
| 关键决策确认 | 中断 → 人工审批 → 恢复 |
| 工具调用审批 | 前置拦截 → 人工确认 → 执行 |
| 异常处理 | 捕获 → 人工介入 → 重试/跳过 |

---

## 六、必读引用

- 📂 [极简骨架](./references/skeleton.md)：最小可运行示例
- 📂 [高阶进阶](./references/advanced.md)：完整模式详解
- 📂 [常见错误](./references/pitfalls.md)：反模式修复
- 📂 [主 skill 反模式黑名单](../langchain4j-springboot-master/references/anti-patterns.md)
- 📂 [主 skill 决策树](../langchain4j-springboot-master/references/decision-tree.md)
