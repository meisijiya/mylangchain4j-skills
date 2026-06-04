# LangChain4j Agent 常见错误

> ⚠️ **10 大反模式**：这些错误会导致 Agent 系统不稳定、难维护、出问题难排查

---

## 1. 业务代码 if/else 路由多 Agent

### ❌ 反例

```java
@Service
public class CustomerService {
    @Autowired private BillingAgent billing;
    @Autowired private TechSupportAgent techSupport;
    @Autowired private RefundAgent refund;
    
    public String handle(String input, String userId) {
        // ❌ 业务代码硬编码路由
        if (input.contains("账单")) {
            return billing.chat(userId, input);
        } else if (input.contains("技术")) {
            return techSupport.chat(userId, input);
        } else if (input.contains("退款")) {
            return refund.chat(userId, input);
        }
        throw new IllegalArgumentException("无法识别");
    }
}
```

### 问题

- 路由逻辑硬编码，新增 Agent 要改业务代码
- LLM 完全可以自己判断该调哪个 Agent
- 维护成本随 Agent 数量线性增长

### ✅ 修复：Subagent 模式

```java
@AiService
public interface CustomerSupportAgent {
    @SystemMessage("""
        你是客服Agent。根据用户问题，调用合适的工具：
        - 账单问题 → billingTool
        - 技术问题 → techSupportTool
        - 退款问题 → refundTool
    """)
    String handle(@MemoryId String userId, @UserMessage String userInput);
}

@Component
class CustomerSupportTools {
    @Autowired BillingAgent billing;
    @Autowired TechSupportAgent techSupport;
    @Autowired RefundAgent refund;
    
    @Tool("处理账单问题")
    String billingTool(String userId, String question) {
        return billing.chat(userId, question);
    }
    
    @Tool("处理技术问题")
    String techSupportTool(String userId, String question) {
        return techSupport.chat(userId, question);
    }
    
    @Tool("处理退款问题")
    String refundTool(String userId, String question) {
        return refund.chat(userId, question);
    }
}
```

**优势**：路由决策交给 LLM，新增 Agent 只需加 `@Tool`。

---

## 2. Agent 状态丢失（异常中断）

### ❌ 反例

```java
@AiService
public interface WorkflowAgent {
    @SystemMessage("执行多步骤工作流")
    String execute(@UserMessage String task);
}

@Service
class WorkflowService {
    @Autowired WorkflowAgent agent;
    
    public String run(String task) {
        // ❌ 异常中断后，状态丢失，需要从头开始
        try {
            return agent.execute(task);
        } catch (Exception e) {
            // 状态丢失，无法恢复
            return "执行失败，请重试";
        }
    }
}
```

### 问题

- 异常中断后，已执行的步骤丢失
- 用户需要重新开始，体验差
- 长时间运行的工作流风险高

### ✅ 修复：状态持久化 + 恢复机制

```java
@Component
class WorkflowStateStore {
    @Autowired RedisTemplate<String, Object> redis;
    
    public void saveState(String taskId, WorkflowState state) {
        redis.opsForHash().put("workflow:" + taskId, "state", state);
    }
    
    public WorkflowState getState(String taskId) {
        return (WorkflowState) redis.opsForHash().get("workflow:" + taskId, "state");
    }
}

@Service
class WorkflowService {
    @Autowired WorkflowAgent agent;
    @Autowired WorkflowStateStore stateStore;
    
    public String run(String task) {
        String taskId = UUID.randomUUID().toString();
        
        try {
            // 保存初始状态
            stateStore.saveState(taskId, WorkflowState.initial(task));
            
            // 执行工作流
            return agent.execute(taskId, task);
        } catch (Exception e) {
            // 恢复状态
            WorkflowState state = stateStore.getState(taskId);
            if (state != null && state.canResume()) {
                return agent.resume(taskId, state);
            }
            return "执行失败，请重试";
        }
    }
}
```

---

## 3. 无 HITL 机制（高风险操作）

### ❌ 反例

```java
@Component
class FinancialTools {
    @Tool("执行转账")
    String transfer(@ToolParam("金额") double amount, @ToolParam("收款方") String to) {
        // ❌ 任何金额都直接执行，无人工确认
        return doTransfer(amount, to);
    }
}
```

### 问题

- AI 自主执行高风险操作（大额转账、删除数据）
- 无审批流程，出错无法挽回
- 违反合规要求

### ✅ 修复：关键决策点人工确认

```java
@Component
class FinancialTools {
    @Tool("执行转账（大额需要人工确认）")
    String transfer(@ToolParam("金额") double amount, @ToolParam("收款方") String to) {
        if (amount > 10000) {
            // 中断执行，等待人工确认
            throw new HumanApprovalRequiredException(
                "转账 " + amount + " 元给 " + to + " 需要人工确认"
            );
        }
        return doTransfer(amount, to);
    }
}

@Component
class HITLMiddleware {
    public boolean preToolCall(ToolExecutionRequest request) {
        if ("transfer".equals(request.name())) {
            double amount = (double) request.arguments().get("amount");
            if (amount > 10000) {
                // 发送审批请求
                return approvalService.requestApproval(request);
            }
        }
        return true;
    }
}
```

---

## 4. Agent 循环调用（无 maxIterations）

### ❌ 反例

```java
@AiService
public interface ReActAgent {
    @SystemMessage("思考、行动、观察，直到解决问题")
    String solve(@UserMessage String problem);
}
// ❌ 无 maxIterations 限制，可能无限循环
```

### 问题

- LLM 可能陷入死循环，反复调用同一工具
- Token 消耗失控
- 服务响应超时

### ✅ 修复：设置 maxIterations 限制

```java
@AiService
public interface ReActAgent {
    @SystemMessage("思考、行动、观察，直到解决问题")
    String solve(@UserMessage String problem);
}

@Configuration
class AgentConfig {
    @Bean
    public ReActAgent reActAgent(ChatModel model) {
        return AiServices.builder(ReActAgent.class)
            .chatLanguageModel(model)
            .maxToolExecutions(5)  // ✅ 限制最多 5 次工具调用
            .build();
    }
}
```

**推荐值**：
- 简单任务：3-5 次
- 复杂任务：10-15 次
- 绝对上限：20 次（超过通常意味着逻辑有问题）

---

## 5. Subagent 嵌套过深

### ❌ 反例

```java
// L1: 路由 Agent
@AiService
public interface RouterAgent {
    @SystemMessage("路由到对应的专家")
    String route(@UserMessage String input);
}

// L2: 专家 Agent
@AiService
public interface ExpertAgent {
    @SystemMessage("你是专家")
    String expert(@UserMessage String input);
}

// L3: 执行 Agent
@AiService
public interface ExecutorAgent {
    @SystemMessage("执行具体任务")
    String execute(@UserMessage String input);
}

// ❌ 三层嵌套：Router → Expert → Executor
// 响应延迟 = L1延迟 + L2延迟 + L3延迟
```

### 问题

- 每层嵌套增加一次 LLM 调用延迟
- 调试困难，出错难以定位
- Token 消耗指数级增长

### ✅ 修复：控制嵌套层级（≤3）

```java
// 扁平化设计：路由 Agent 直接调用执行工具
@AiService
public interface RouterAgent {
    @SystemMessage("""
        你是路由Agent。根据问题类型，直接调用对应工具：
        - 账单问题 → billingTool
        - 技术问题 → techSupportTool
    """)
    String route(@UserMessage String input);
}

@Component
class RouterTools {
    @Tool("处理账单问题")
    String billingTool(String input) {
        // 直接调用 Service，不再嵌套 Agent
        return billingService.process(input);
    }
}
```

**原则**：能扁平化就扁平化，Agent 嵌套 ≤ 3 层。

---

## 6. 工具调用无超时

### ❌ 反例

```java
@Component
class ExternalTools {
    @Tool("调用外部 API")
    String callExternalApi(@ToolParam("请求") String request) {
        // ❌ 无超时设置，外部服务卡住会阻塞整个 Agent
        return httpClient.execute(request);
    }
}
```

### 问题

- 外部服务响应慢或无响应，Agent 阻塞
- 用户长时间等待，体验差
- 线程资源被占用

### ✅ 修复：设置超时 + 降级

```java
@Component
class ExternalTools {
    @Autowired OkHttpClient httpClient;
    
    @Tool("调用外部 API（超时 5 秒）")
    String callExternalApi(@ToolParam("请求") String request) {
        try {
            Request httpRequest = new Request.Builder()
                .url(request)
                .build();
            
            try (Response response = httpClient.newCall(httpRequest)
                    .execute()) {  // ✅ 超时在 OkHttpClient 配置
                return response.body().string();
            }
        } catch (Exception e) {
            // 降级处理
            return "外部服务暂时不可用，请稍后重试";
        }
    }
}

// 配置超时
@Bean
OkHttpClient okHttpClient() {
    return new OkHttpClient.Builder()
        .connectTimeout(5, TimeUnit.SECONDS)
        .readTimeout(5, TimeUnit.SECONDS)
        .build();
}
```

---

## 7. 工具返回值过大（token 超限）

### ❌ 反例

```java
@Component
class DatabaseTools {
    @Tool("查询所有用户")
    String getAllUsers() {
        // ❌ 返回所有用户数据，可能超出 LLM 上下文限制
        List<User> users = userRepository.findAll();
        return objectMapper.writeValueAsString(users);
    }
}
```

### 问题

- 返回数据量过大，超出 LLM 上下文窗口
- Token 消耗激增
- LLM 可能截断或忽略部分数据

### ✅ 修复：分页、摘要、截断

```java
@Component
class DatabaseTools {
    @Tool("查询用户（分页）")
    String getUsers(
        @ToolParam("页码") int page,
        @ToolParam("每页数量") int size
    ) {
        List<User> users = userRepository.findAll(
            PageRequest.of(page, Math.min(size, 20))  // ✅ 限制每页最多 20 条
        );
        return objectMapper.writeValueAsString(users);
    }
    
    @Tool("查询用户摘要")
    String getUserSummary(@ToolParam("查询条件") String condition) {
        // ✅ 返回摘要而非完整数据
        long count = userRepository.countByCondition(condition);
        return "符合条件的用户共 " + count + " 人";
    }
}
```

**原则**：工具返回值控制在 1000 token 以内。

---

## 8. Agent 并发安全（同 memoryId）

### ❌ 反例

```java
@Service
public class ChatService {
    @Autowired ChatAgent agent;
    
    public String chat(String userId, String message) {
        // ❌ 同一 userId 并发调用，会导致内存数据竞争
        return agent.chat(userId, message);
    }
}
```

### 问题

- 同一 memoryId 并发调用，ChatMemory 数据竞争
- 官方明确不支持："AI Service should not be called concurrently for the same @MemoryId"
- 消息历史混乱、丢失

### ✅ 修复：独立 memoryId + 锁

```java
@Service
public class ChatService {
    @Autowired ChatAgent agent;
    private final Map<String, ReentrantLock> locks = new ConcurrentHashMap<>();
    
    public String chat(String userId, String message) {
        // ✅ 使用独立的锁，确保同一用户串行执行
        ReentrantLock lock = locks.computeIfAbsent(userId, k -> new ReentrantLock());
        lock.lock();
        try {
            return agent.chat(userId, message);
        } finally {
            lock.unlock();
        }
    }
}
```

**原则**：同一 memoryId 的请求必须串行处理。

---

## 9. Agent 状态未持久化（重启丢失）

### ❌ 反例

```java
@Configuration
class AgentConfig {
    @Bean
    ChatMemoryProvider chatMemoryProvider() {
        // ❌ 内存存储，重启后丢失
        return memoryId -> MessageWindowChatMemory.withMaxMessages(20);
    }
}
```

### 问题

- 服务重启后，所有对话历史丢失
- 用户需要重新开始对话
- 长期记忆无法保留

### ✅ 修复：Redis 持久化

```xml
<!-- pom.xml -->
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-community-redis</artifactId>
</dependency>
```

```java
@Configuration
class AgentConfig {
    @Bean
    ChatMemoryProvider chatMemoryProvider(RedisChatMemoryStore redisStore) {
        return memoryId -> MessageWindowChatMemory.builder()
            .id(memoryId)
            .maxMessages(20)
            .chatMemoryStore(redisStore)  // ✅ Redis 持久化
            .build();
    }
    
    @Bean
    RedisChatMemoryStore redisChatMemoryStore() {
        return RedisChatMemoryStore.builder()
            .host("localhost")
            .port(6379)
            .ttl(86400L)  // 24 小时过期
            .prefix("chat:")
            .build();
    }
}
```

---

## 9. Agent 状态未持久化（重启丢失）

### ❌ 反例

```java
@Service
class WorkflowService {
    private final Map<String, WorkflowState> states = new ConcurrentHashMap<>();
    
    public String execute(String taskId, String input) {
        // ❌ 内存状态，重启后丢失
        states.put(taskId, WorkflowState.initial(input));
        return agent.execute(taskId, input);
    }
}
```

### 问题

- 服务重启后，所有工作流状态丢失
- 长时间运行的任务中断后无法恢复
- 用户需要重新开始

### ✅ 修复：Redis 持久化 + 恢复机制

```java
@Service
class WorkflowService {
    @Autowired RedisTemplate<String, Object> redis;
    @Autowired WorkflowAgent agent;
    
    public String execute(String taskId, String input) {
        // 保存初始状态
        WorkflowState state = WorkflowState.initial(input);
        redis.opsForHash().put("workflow:" + taskId, "state", state);
        
        try {
            return agent.execute(taskId, input);
        } catch (Exception e) {
            // 从 Redis 恢复状态
            WorkflowState savedState = (WorkflowState) redis.opsForHash()
                .get("workflow:" + taskId, "state");
            if (savedState != null) {
                return agent.resume(taskId, savedState);
            }
            throw e;
        }
    }
}
```

---

## 10. 监控缺失（无法追踪问题）

### ❌ 反例

```java
@AiService
public interface Agent {
    @SystemMessage("你是助手")
    String chat(@UserMessage String message);
}

// ❌ 无监控，出问题无法定位
```

### 问题

- 生产环境出问题无法定位原因
- 无法统计 Token 消耗
- 无法分析工具调用频率

### ✅ 修复：Langfuse 集成

```java
@Component
class AgentWithMonitoring {
    @Autowired LangfuseClient langfuse;
    @Autowired ChatModel chatModel;
    
    public String chat(String input) {
        Trace trace = Trace.builder()
            .name("agent-chat")
            .input(input)
            .build();
        
        try {
            String output = chatModel.chat(input);
            trace.output(output);
            trace.status("success");
            return output;
        } catch (Exception e) {
            trace.status("error");
            trace.errorMessage(e.getMessage());
            throw e;
        } finally {
            langfuse.trace(trace);
        }
    }
}
```

**监控指标**：
- 执行轨迹（输入/输出/耗时）
- Token 消耗（输入/输出）
- 工具调用次数
- 错误率

---

## 速查表

| # | 错误 | 严重度 | 修复方式 |
|---|------|--------|---------|
| 1 | if/else 路由多 Agent | 🔴 高 | Subagent 模式 |
| 2 | 状态丢失（异常中断） | 🔴 高 | 状态持久化 |
| 3 | 无 HITL 机制 | 🔴 高 | 关键点人工确认 |
| 4 | 无 maxIterations | 🟡 中 | 设置调用上限 |
| 5 | 嵌套过深 | 🟡 中 | 控制 ≤3 层 |
| 6 | 工具无超时 | 🔴 高 | 超时 + 降级 |
| 7 | 返回值过大 | 🟡 中 | 分页/摘要/截断 |
| 8 | 并发安全 | 🔴 高 | 独立 memoryId + 锁 |
| 9 | 状态未持久化 | 🔴 高 | Redis 持久化 |
| 10 | 监控缺失 | 🟡 中 | Langfuse 集成 |

**参考**：[主 skill 反模式黑名单](../langchain4j-springboot-master/references/anti-patterns.md)
