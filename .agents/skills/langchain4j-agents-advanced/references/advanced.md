# LangChain4j Agent 高阶进阶

> 🎯 **深度详解**：从基础 Agent 到复杂工作流编排

---

## 主题 1：基础 Agent（AI Service + @Tool）

### 1.1 核心模式

```java
@AiService
public interface Assistant {
    @SystemMessage("你是助手，可以查询天气和翻译")
    String chat(@UserMessage String message);
}

@Component
class Tools {
    @Tool("查询指定城市天气")
    String getWeather(@ToolParam("城市") String city) {
        return "Sunny, 22°C in " + city;
    }
    
    @Tool("将中文翻译成英文")
    String translate(@ToolParam("中文文本") String text) {
        return "Translated: " + text;
    }
}
```

### 1.2 LLM 自主决策

- LLM 根据用户意图自动选择调用哪个工具
- 无需 if/else 路由代码
- 工具描述（`@Tool("...")`）是关键——描述越清晰，LLM 路由越准确

### 1.3 多轮工具调用（ReAct 模式）

```java
@AiService
public interface ReActAgent {
    @SystemMessage("""
        你是ReAct Agent。思考过程：
        1. 观察用户问题
        2. 决定是否需要调用工具
        3. 执行工具
        4. 根据工具结果决定下一步
        5. 直到能回答用户问题
    """)
    String chat(@UserMessage String message);
}
```

**LLM 会自动循环**：
```
用户: "北京天气怎么样？适合穿什么？"
→ LLM 调用 getWeather("北京")
→ 得到 "Sunny, 22°C in 北京"
→ LLM 再次思考：温度 22°C，适合穿薄外套
→ 最终回答用户
```

---

## 主题 2：Subagent 模式

### 2.1 核心思想

**一个 Agent 调用另一个 AI Service 作为 @Tool**，实现多 Agent 分工协作。

### 2.2 CustomerSupportAgent 示例

#### 2.2.1 专门 Agent 定义

```java
@AiService
public interface BillingAgent {
    @SystemMessage("你是账单专家，处理账单相关问题")
    String chat(@MemoryId String userId, @UserMessage String question);
}

@AiService
public interface TechSupportAgent {
    @SystemMessage("你是技术支持专家，处理技术问题")
    String chat(@MemoryId String userId, @UserMessage String question);
}

@AiService
public interface RefundAgent {
    @SystemMessage("你是退款专家，处理退款申请")
    String chat(@MemoryId String userId, @UserMessage String question);
}
```

#### 2.2.2 路由 Agent + 工具

```java
@AiService
public interface CustomerSupportAgent {
    @SystemMessage("""
        你是客服路由Agent。根据用户问题类型，调用对应的专家工具：
        - 账单问题 → billingTool
        - 技术问题 → techSupportTool
        - 退款问题 → refundTool
        如果无法判断，直接回答一般性问题
    """)
    String handle(@MemoryId String userId, @UserMessage String userInput);
}

@Component
class CustomerSupportTools {
    @Autowired BillingAgent billingAgent;
    @Autowired TechSupportAgent techSupportAgent;
    @Autowired RefundAgent refundAgent;
    
    @Tool("处理账单相关问题")
    String billingTool(
        @ToolParam("用户ID") String userId,
        @ToolParam("用户问题") String question
    ) {
        return billingAgent.chat(userId, question);
    }
    
    @Tool("处理技术支持问题")
    String techSupportTool(
        @ToolParam("用户ID") String userId,
        @ToolParam("用户问题") String question
    ) {
        return techSupportAgent.chat(userId, question);
    }
    
    @Tool("处理退款申请")
    String refundTool(
        @ToolParam("用户ID") String userId,
        @ToolParam("用户问题") String question
    ) {
        return refundAgent.chat(userId, question);
    }
}
```

#### 2.2.3 使用示例

```java
@RestController
class SupportController {
    @Autowired CustomerSupportAgent supportAgent;
    
    @PostMapping("/support")
    String support(@RequestParam String userId, @RequestParam String message) {
        return supportAgent.handle(userId, message);
    }
}
```

### 2.3 Subagent 嵌套层级

| 层级 | 说明 | 建议 |
|------|------|------|
| L1 | 基础 Agent + @Tool | 简单场景 |
| L2 | 路由 Agent → 专门 Agent | 中等复杂度 |
| L3 | 路由 Agent → 专门 Agent → 执行 Agent | 复杂场景（≤3 层） |
| L4+ | 过深嵌套 | ❌ 避免，响应延迟高，难调试 |

---

## 主题 3：LangGraph4j 状态机

### 3.1 简介

**langgraph4j** 是独立项目，提供状态机编排能力，与 langchain4j 集成。

**依赖**：
```xml
<dependency>
    <groupId>org.bsc.langgraph4j</groupId>
    <artifactId>langgraph4j</artifactId>
    <version>0.2.0</version>
</dependency>
```

### 3.2 状态定义

```java
// 共享状态对象
public record AgentState(
    String userInput,
    String currentStep,
    String result,
    Map<String, Object> metadata
) {
    public static AgentState initial(String input) {
        return new AgentState(input, "start", null, Map.of());
    }
}
```

### 3.3 节点定义

```java
@Component
class AgentNodes {
    @Autowired ChatModel chatModel;
    
    // 路由节点
    public AgentState route(AgentState state) {
        String intent = classifyIntent(state.userInput());
        return new AgentState(
            state.userInput(), 
            "route", 
            intent, 
            state.metadata()
        );
    }
    
    // 处理节点
    public AgentState process(AgentState state) {
        String response = chatModel.chat(state.userInput());
        return new AgentState(
            state.userInput(),
            "process",
            response,
            state.metadata()
        );
    }
    
    // 决策节点
    public AgentState decide(AgentState state) {
        if (state.result() == null) {
            return new AgentState(state.userInput(), "retry", null, state.metadata());
        }
        return new AgentState(state.userInput(), "done", state.result(), state.metadata());
    }
}
```

### 3.4 边定义（状态转移）

```java
@Configuration
class GraphConfig {
    @Bean
    StateGraph<AgentState> agentGraph(AgentNodes nodes) {
        StateGraph<AgentState> graph = new StateGraph<>(AgentState.class);
        
        // 添加节点
        graph.addNode("route", nodes::route);
        graph.addNode("process", nodes::process);
        graph.addNode("decide", nodes::decide);
        graph.addNode("done", s -> s);
        
        // 添加边
        graph.addEdge(START, "route");
        graph.addEdge("route", "process");
        graph.addEdge("process", "decide");
        
        // 条件边
        graph.addConditionalEdge(
            "decide",
            state -> state.currentStep().equals("retry") ? "route" : "done",
            Map.of("route", "route", "done", "done")
        );
        
        graph.addEdge("done", END);
        
        return graph;
    }
}
```

### 3.5 循环 / 条件分支

```java
// 循环：重试机制
graph.addConditionalEdge(
    "decide",
    state -> {
        if (state.result() == null && state.retryCount() < 3) {
            return "retry";
        }
        return "done";
    },
    Map.of("retry", "process", "done", "done")
);

// 条件分支：根据用户意图
graph.addConditionalEdge(
    "route",
    state -> {
        String intent = classifyIntent(state.userInput());
        if ("billing".equals(intent)) return "billing";
        if ("tech".equals(intent)) return "tech";
        return "general";
    },
    Map.of("billing", "billingNode", "tech", "techNode", "general", "generalNode")
);
```

### 3.6 与 langchain4j 集成

```java
@Component
class LangGraphAgent {
    @Autowired StateGraph<AgentState> graph;
    @Autowired ChatModel chatModel;
    
    public String chat(String input) {
        CompiledGraph<AgentState> compiled = graph.compile();
        AgentState initialState = AgentState.initial(input);
        
        AgentState finalState = compiled.invoke(initialState);
        return finalState.result();
    }
}
```

---

## 主题 4：HITL（Human-In-The-Loop）人机协同

### 4.1 关键决策点的人工确认

```java
@AiService
public interface ApprovalAgent {
    @SystemMessage("""
        你是审批助手。对于以下操作，必须先获取人工确认：
        - 金额 > 10000 元的转账
        - 删除用户数据
        - 发送外部通知
    """)
    String handle(@UserMessage String request);
}

@Component
class ApprovalTools {
    @Tool("执行转账操作（需要人工确认）")
    String transfer(
        @ToolParam("金额") double amount,
        @ToolParam("收款方") String to
    ) {
        // 检查是否需要人工确认
        if (amount > 10000) {
            // 中断执行，等待人工确认
            throw new HumanApprovalRequiredException(
                "转账 " + amount + " 元给 " + to + " 需要人工确认"
            );
        }
        // 直接执行
        return doTransfer(amount, to);
    }
}
```

### 4.2 工具调用的审批

```java
@Component
class HITLMiddleware {
    @Autowired ApprovalService approvalService;
    
    // 前置拦截器
    public boolean preToolCall(ToolExecutionRequest request) {
        String toolName = request.name();
        Map<String, Object> args = request.arguments();
        
        // 高风险操作需要审批
        if ("transfer".equals(toolName) && (double) args.get("amount") > 10000) {
            return approvalService.requestApproval(
                "高风险转账: " + args
            );
        }
        return true; // 直接放行
    }
}
```

### 4.3 中断 + 恢复

```java
@Service
class HITLService {
    @Autowired ChatMemoryProvider memoryProvider;
    
    // 中断执行
    public String interrupt(String sessionId, String reason) {
        ChatMemory memory = memoryProvider.get(sessionId);
        // 保存中断状态
        memory.add(SystemMessage.from("执行已中断，等待人工确认: " + reason));
        return "请人工确认后继续";
    }
    
    // 恢复执行
    public String resume(String sessionId, String decision) {
        ChatMemory memory = memoryProvider.get(sessionId);
        memory.add(UserMessage.from("人工确认: " + decision));
        // 继续执行
        return agent.chat(sessionId, "继续执行");
    }
}
```

---

## 主题 5：Sequential / Parallel / Hierarchical 工作流

### 5.1 SequentialAgent（顺序执行）

```java
@Component
class SequentialWorkflow {
    @Autowired ResearchAgent researchAgent;
    @Autowired WritingAgent writingAgent;
    @Autowired ReviewAgent reviewAgent;
    
    @Tool("执行顺序工作流：调研→写作→审核")
    String executeSequential(@ToolParam("任务描述") String task) {
        // 1. 调研
        String research = researchAgent.chat(task);
        
        // 2. 写作
        String draft = writingAgent.chat("基于以下调研写报告: " + research);
        
        // 3. 审核
        String review = reviewAgent.chat("审核以下报告: " + draft);
        
        return "最终报告: " + draft + "\n审核意见: " + review;
    }
}
```

### 5.2 ParallelAgent（并行执行）

```java
@Component
class ParallelWorkflow {
    @Autowired WeatherAgent weatherAgent;
    @Autowired NewsAgent newsAgent;
    @Autowired FinanceAgent financeAgent;
    
    @Tool("并行获取多维度信息")
    String executeParallel(@ToolParam("城市") String city) {
        // 并行调用
        CompletableFuture<String> weather = 
            CompletableFuture.supplyAsync(() -> weatherAgent.chat(city + "天气"));
        CompletableFuture<String> news = 
            CompletableFuture.supplyAsync(() -> newsAgent.chat(city + "新闻"));
        CompletableFuture<String> finance = 
            CompletableFuture.supplyAsync(() -> financeAgent.chat(city + "金融"));
        
        // 等待所有完成
        CompletableFuture.allOf(weather, news, finance).join();
        
        return String.format("天气: %s\n新闻: %s\n金融: %s",
            weather.join(), news.join(), finance.join());
    }
}
```

### 5.3 HierarchicalAgent（主从结构）

```java
@AiService
public interface ManagerAgent {
    @SystemMessage("""
        你是项目经理。根据任务类型，分配给对应的执行者：
        - 开发任务 → assignToDeveloper
        - 测试任务 → assignToTester
        - 设计任务 → assignToDesigner
    """)
    String manage(@UserMessage String task);
}

@Component
class ManagerTools {
    @Autowired DeveloperAgent developer;
    @Autowired TesterAgent tester;
    @Autowired DesignerAgent designer;
    
    @Tool("分配开发任务")
    String assignToDeveloper(@ToolParam("任务") String task) {
        return developer.chat(task);
    }
    
    @Tool("分配测试任务")
    String assignToTester(@ToolParam("任务") String task) {
        return tester.chat(task);
    }
    
    @Tool("分配设计任务")
    String assignToDesigner(@ToolParam("任务") String task) {
        return designer.chat(task);
    }
}
```

### 5.4 MapReduceAgent（分布式处理）

```java
@Component
class MapReduceWorkflow {
    @Autowired SplitterAgent splitter;
    @Autowired ProcessorAgent processor;
    @Autowired ReducerAgent reducer;
    
    @Tool("MapReduce处理大规模数据")
    String executeMapReduce(@ToolParam("原始数据") String data) {
        // Map: 分割数据
        List<String> chunks = splitter.split(data);
        
        // 并行处理
        List<String> results = chunks.parallelStream()
            .map(chunk -> processor.process(chunk))
            .toList();
        
        // Reduce: 汇总结果
        return reducer.reduce(results);
    }
}
```

---

## 主题 6：Agent Monitor

### 6.1 执行轨迹

```java
@Component
class AgentMonitor {
    private final List<AgentTrace> traces = new ArrayList<>();
    
    public void recordTrace(String agentId, String input, String output, long duration) {
        traces.add(new AgentTrace(agentId, input, output, duration, Instant.now()));
    }
    
    public List<AgentTrace> getTraces(String agentId) {
        return traces.stream()
            .filter(t -> t.agentId().equals(agentId))
            .toList();
    }
}
```

### 6.2 Token 消耗

```java
@Component
class TokenMonitor {
    private final Map<String, TokenUsage> usageMap = new ConcurrentHashMap<>();
    
    public void recordUsage(String agentId, TokenUsage usage) {
        usageMap.merge(agentId, usage, (existing, newUsage) -> 
            new TokenUsage(
                existing.inputTokens() + newUsage.inputTokens(),
                existing.outputTokens() + newUsage.outputTokens()
            )
        );
    }
    
    public TokenUsage getUsage(String agentId) {
        return usageMap.getOrDefault(agentId, new TokenUsage(0, 0));
    }
}
```

### 6.3 工具调用次数

```java
@Component
class ToolCallMonitor {
    private final Map<String, AtomicInteger> callCounts = new ConcurrentHashMap<>();
    
    public void recordToolCall(String toolName) {
        callCounts.computeIfAbsent(toolName, k -> new AtomicInteger(0))
                   .incrementAndGet();
    }
    
    public Map<String, Integer> getCallStats() {
        return callCounts.entrySet().stream()
            .collect(Collectors.toMap(
                Map.Entry::getKey,
                e -> e.getValue().get()
            ));
    }
}
```

### 6.4 Langfuse 集成

```java
@Configuration
class LangfuseConfig {
    @Bean
    public LangfuseClient langfuseClient() {
        return LangfuseClient.builder()
            .publicKey(System.getenv("LANGFUSE_PUBLIC_KEY"))
            .secretKey(System.getenv("LANGFUSE_SECRET_KEY"))
            .baseUrl("https://cloud.langfuse.com")
            .build();
    }
}

@Component
class LangfuseAgentMonitor {
    @Autowired LangfuseClient langfuse;
    
    public void traceAgentExecution(String agentId, String input, String output) {
        Trace trace = Trace.builder()
            .name(agentId)
            .input(input)
            .output(output)
            .build();
        
        langfuse.trace(trace);
    }
}
```

---

## 七、模式对比速查

| 模式 | 适用场景 | 优点 | 缺点 |
|------|---------|------|------|
| 基础 Agent | 简单问答 | 简单、快速 | 功能有限 |
| Subagent | 多角色分工 | 职责清晰 | 嵌套过深难调试 |
| LangGraph4j | 复杂工作流 | 状态管理、可视化 | 学习曲线陡 |
| HITL | 高风险操作 | 安全可控 | 响应延迟 |
| Sequential | 流水线任务 | 简单可靠 | 不能并行 |
| Parallel | 独立任务 | 速度快 | 资源消耗大 |
| Hierarchical | 团队协作 | 分工明确 | 管理复杂 |
| MapReduce | 大数据处理 | 可扩展 | 实现复杂 |
