# LangChain4j 增量集成路径（老项目加 Agent 能力）

> 🎯 **目标场景**：已有 Spring Boot 项目（数千~数万行代码）想"加 Agent 能力"，但**不能破坏现有代码**。
> ⚠️ **核心原则**：**评估先行，嵌入优先，反对破坏性重构**。

---

## 总览：两阶段路径

```
阶段 1：项目现状评估（10 项检查）  →  生成"项目盘点报告"
       ↓
阶段 2：三种嵌入模式选型          →  选择 A/B/C 模式
       ↓
   共存模式（与旧代码并存）       →  Feature Flag 切流
       ↓
   灰度与回滚（10% → 100%）       →  异常率 < 5% 才全量
```

---

## 阶段 1：项目现状评估（10 项检查表）

> 输出物：`project-assessment.md`（学员必须填写，作为嵌入方案依据）

### 检查项 1：现有 LLM 客户端？

- [ ] 项目中**已有** OpenAI / Anthropic / DashScope SDK 调用？
  - 是 → 评估能否**复用**其 API Key 管理和 HTTP 客户端
  - 否 → 直接引入 langchain4j
- [ ] 封装在哪一层？（`utils/` / `service/` / `config/`？）
  - 决定我们能否注入 langchain4j 共用 Bean

### 检查项 2：现有 Service 层有哪些？

- [ ] 列出**核心业务 Service**（如 `OrderService`、`UserService`、`ProductService`）
- [ ] 每个 Service 有**哪些方法**？
- [ ] **哪些方法适合包装为 `@Tool`？**（判据：参数清晰、返回值可序列化、无副作用或副作用明确）
- [ ] **哪些方法必须保持纯净？**（判据：复杂业务逻辑、长事务、分布式调用）

### 检查项 3：现有用户/会话体系？

- [ ] 用户身份：基于 Session / JWT / Spring Security？
- [ ] 能否拿到 `currentUserId`？
- [ ] 现有"会话"概念是否存在？（如客服工单、订单号）
- [ ] **多设备登录同一用户**是常态还是例外？

### 检查项 4：现有 Controller 路由？

- [ ] 现有 URL 命名规范？（`/api/v1/...` / `/api/...`）
- [ ] 是否有 `/agent/*` / `/ai/*` 路径冲突？
- [ ] 能否新增**独立子路径**承载 AI 接口（如 `/api/agent/*`）？

### 检查项 5：现有 SSE / WebSocket？

- [ ] 已有 SSE / WebSocket 实现？
  - 是 → 评估能否复用其连接管理、心跳检测
  - 否 → 引入 langchain4j-reactor + WebFlux

### 检查项 6：现有数据库？

- [ ] 主库类型：MySQL / PostgreSQL / Oracle？
- [ ] 能否用 ChatMemoryStore 适配？
  - **是**：写一个自定义 `ChatMemoryStore` 实现
  - **否**：引入 Redis 作为中间层

### 检查项 7：现有监控/日志？

- [ ] 日志框架：Logback / Log4j2？
- [ ] APM：SkyWalking / Prometheus / 自研？
- [ ] 能否集成 Langfuse / OpenTelemetry？
  - **是**：补充 `langchain4j-micrometer-metrics` 依赖
  - **否**：先用日志兜底

### 检查项 8：现有异常处理体系？

- [ ] 全局异常处理器：`@ControllerAdvice`？
- [ ] 业务异常基类？
- [ ] LLM 幻觉、超时、限流如何归类？

### 检查项 9：现有部署架构？

- [ ] 单体 / 微服务？
- [ ] K8s / VM / Docker？
- [ ] 虚拟线程支持？
  - Java 21+ + `spring.threads.virtual.enabled=true` → 启用
  - Java 17- → 维持传统线程池
- [ ] 水平扩展能力？无状态服务？

### 检查项 10：现有 ChatMemory 兼容？

- [ ] 是否需要**复用历史对话**？
  - 是 → 写迁移脚本将旧数据导入 Redis ChatMemoryStore
  - 否 → 全新开始

### 评估输出

完成 10 项检查后，输出 `project-assessment.md`，包含：

```markdown
# 项目盘点报告

## 可复用资源
- ChatModel Bean 复用：[是/否]
- 现有 Service 包装为 @Tool：[列出 X 个 Service / Y 个方法]
- 用户体系映射 @MemoryId：[方案]
- 数据库复用 ChatMemoryStore：[是/否]

## 必须新增
- langchain4j 依赖：哪些
- Redis：[是/否]
- Langfuse：[是/否]

## 风险点
- 现有 X 代码可能受影响：[列出]
- 虚拟线程兼容：[是/否]

## 推荐嵌入模式
- [A / B / C]
- 理由：[...]
```

---

## 阶段 2：三种嵌入模式

### 模式 A：单点嵌入（最小侵入）

**适用场景**：
- 学员是项目 Contributor / 实习生
- 只想加 1-2 个 AI 接口（如 `/api/agent/chat`）
- 不想影响任何现有代码

**改动清单**：
- 新增 1 个 `Assistant.java`（AI Service 接口）
- 新增 1 个 `OrderTools.java`（`@Tool` 工具类）
- 新增 1 个 `AgentController.java`（AI 接口端点）
- `pom.xml` 加 4 个 langchain4j 依赖
- `application.yml` 加 1 段 langchain4j 配置

**风险**：🟢 低

**回滚方案**：删除 4 个新增文件 + 撤销 pom/application.yml 改动

**示例结构**：
```
现有项目
├── pom.xml  ← 改：加依赖
├── src/main/resources/
│   └── application.yml  ← 改：加配置
├── src/main/java/com/example/
│   ├── order/        ← 不动
│   ├── user/         ← 不动
│   ├── payment/      ← 不动
│   └── agent/        ← ✨ 新增目录
│       ├── Assistant.java       @AiService
│       ├── OrderTools.java      @Tool 包装 OrderService
│       └── AgentController.java /api/agent/chat
```

---

### 模式 B：单模块嵌入（推荐）⭐

**适用场景**：
- 学员是项目 Owner / 主要维护者
- 想集中管理所有 AI 能力
- 后续可能扩展为完整 AI 子系统

**改动清单**：
- 新增独立 `agent` 模块（如果是多模块项目）
- 模块内：
  - `AgentApplication.java`（可选独立启动）
  - `Assistant.java` + 多个 AI Service 接口
  - `Tools/` 目录（多个 `@Tool` 类）
  - `Memory/` 目录（ChatMemoryProvider + Redis 配置）
  - `Controller/` 目录（多个 AI 端点）
  - `Config/` 目录（ChatModel Bean、RAG 配置）
- `pom.xml`（主项目）：加 agent 模块依赖

**风险**：🟡 中

**回滚方案**：删除 agent 模块

**示例结构（多模块）**：
```
my-project
├── pom.xml              ← 改：加 agent 子模块
├── order-module/        ← 不动
├── user-module/         ← 不动
├── payment-module/      ← 不动
└── agent-module/        ← ✨ 新增
    ├── pom.xml          ← 写：依赖 langchain4j
    ├── src/main/java/com/example/agent/
    │   ├── Assistant.java
    │   ├── CustomerSupportAgent.java
    │   ├── tools/
    │   │   ├── OrderTools.java
    │   │   ├── UserTools.java
    │   │   └── PaymentTools.java
    │   ├── memory/
    │   │   ├── ChatMemoryConfig.java
    │   │   └── RedisChatMemoryStoreConfig.java
    │   ├── config/
    │   │   └── ChatModelConfig.java
    │   └── controller/
    │       ├── ChatController.java
    │       └── StreamController.java
```

**示例结构（单模块但按包隔离）**：
```
my-project
├── pom.xml              ← 改：加依赖
├── src/main/java/com/example/
│   ├── order/           ← 不动
│   ├── user/            ← 不动
│   ├── payment/         ← 不动
│   └── agent/           ← ✨ 新增包
│       ├── Assistant.java
│       ├── tools/
│       ├── config/
│       └── controller/
```

---

### 模式 C：多模块渐进嵌入（大规模重构）

**适用场景**：
- 企业级项目，5 万行以上代码
- 想在多个业务模块逐步加入 AI 能力
- 时间跨度长（季度级）

**改动清单**：
- 每个业务模块（如 order、user、payment）加 `Tools/` 包
- AI Service 集中在 `agent` 模块
- 通过 Feign / HTTP 调用整合各模块工具

**风险**：🟠 中高（涉及跨模块改动）

**回滚方案**：按模块灰度切换，单模块故障不影响其他

**关键原则**：
- **每个业务模块的 Tools 类只依赖本模块的内部 API**（不跨模块调用）
- **AI Service 编排层做工具组合**（避免反向依赖）
- **接口契约先行**（先定义 @Tool 签名，再实现）

---

## 共存模式（与旧代码并存）

### 共存 1：旧 API + 新 AI Service

**场景**：项目已有 `OrderController.queryOrder()`，新增 AI Service 也要"查询订单"

**方案**：Feature Flag 切流
```java
@RestController
public class OrderController {
    @Autowired private OrderService orderService;
    @Autowired private OrderAssistant orderAssistant;
    @Value("${feature.ai.enabled:false}")
    private boolean aiEnabled;

    @GetMapping("/orders/{id}")
    public Order get(@PathVariable String id) {
        if (aiEnabled) {
            // 新路径：AI 增强的查询
            return orderAssistant.smartQuery(id);
        }
        // 旧路径：直接 Service
        return orderService.query(id);
    }
}
```

### 共存 2：旧 Controller + 新 SSE Controller

**场景**：项目无流式输出，AI 接口需要 SSE

**方案**：新路径独立承载
```
/api/v1/orders/*          ← 旧 Controller，不动
/api/agent/chat           ← 新 SSE Controller
/api/agent/stream         ← 新流式端点
```

**路由分层原则**：AI 接口放独立前缀，避免与业务接口混用。

### 共存 3：旧日志 + 新 Langfuse

**场景**：项目已有 Logback 日志，想加入 Langfuse 追踪 LLM 调用

**方案**：双写
```yaml
# 旧日志（保留）
logging:
  level:
    com.example.agent: INFO

# 新 Langfuse
spring:
  ai:
    observability:
      langfuse:
        enabled: true
        public-key: ${LANGFUSE_PUBLIC_KEY}
        secret-key: ${LANGFUSE_SECRET_KEY}
```

---

## 灰度与回滚

### 灰度切流（10% → 50% → 100%）

```java
@RestController
public class AgentController {
    @Autowired private OrderAssistant oldAssistant;
    @Autowired private OrderAssistantV2 newAssistant;
    @Value("${agent.rollout.percentage:0}")
    private int rolloutPercentage;

    @PostMapping("/chat")
    public String chat(@RequestParam String userId, @RequestParam String msg) {
        // 灰度：按 userId 哈希分流
        if (Math.abs(userId.hashCode()) % 100 < rolloutPercentage) {
            return newAssistant.chat(userId, msg);  // 新
        }
        return oldAssistant.chat(userId, msg);  // 旧
    }
}
```

### AB 测试

| 维度 | A 组（旧） | B 组（新） |
|---|---|---|
| 用户分流 | 50% | 50% |
| 关键指标 | 响应时间、错误率、用户满意度 | 同上 |
| 决策阈值 | 错误率 < 5% 且满意度持平 | 同上 |

### 自动回滚

```java
@RestController
public class AgentController {
    @Autowired private MetricsService metrics;

    @PostMapping("/chat")
    public String chat(...) {
        try {
            String response = newAssistant.chat(userId, msg);
            metrics.recordSuccess("new-assistant");
            return response;
        } catch (Exception e) {
            metrics.recordFailure("new-assistant");
            // 异常率 > 5% 自动回退到旧
            if (metrics.getFailureRate("new-assistant") > 0.05) {
                return oldAssistant.chat(userId, msg);
            }
            throw e;
        }
    }
}
```

---

## 反模式（增量场景的"绝对禁止"）

- ❌ **破坏性重构**：把现有 2 万行代码全部重写为 AI Service 风格
- ❌ **直接改现有 Service**：在 `OrderService` 内部添加 `chat()` 方法
- ❌ **强行使用 @MemoryId 复用现有 userId**：可能导致多设备并发问题
- ❌ **跳过评估阶段**：直接开始写代码，事后才发现与现有架构冲突
- ❌ **一刀切切换**：100% 切到 AI，旧代码全部删除

---

## 验收清单

完成嵌入后，逐项验证：

- [ ] 现有所有原有功能正常（回归测试 100% 通过）
- [ ] AI 接口可独立访问
- [ ] Feature Flag 切流生效
- [ ] 多设备并发不出现 ChatMemory 错乱
- [ ] 异常率 < 5%
- [ ] 监控可视化（Langfuse / Micrometer 指标可见）
- [ ] 回滚方案验证（Feature Flag 切回旧实现）
