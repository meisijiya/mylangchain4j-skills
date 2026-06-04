# LangChain4j Vibecoding Skill — 设计文档

> 📅 2026-06-04
> 🎯 目标：为初级 Java 程序员（含在校大学生）打造一个 AI Agent 编程辅助 skill，覆盖 langchain4j 1.15.1 在 Spring Boot 环境下的高阶 API 与高并发实践
> 🛠️ 状态：设计通过，开始落地

---

## 一、设计哲学

### 1.1 目标用户画像

| 维度 | 画像 |
|---|---|
| **身份** | 大学在校生 / 初级 Java 程序员 |
| **基础** | Java SE + Spring Boot 熟练，**但缺架构视角与高并发经验** |
| **学习目标** | 培养 Java 架构审视能力 + 使用 AI 工具开发 Agent 应用的能力 |
| **使用场景** | vibecoding 模式（自然语言描述需求 → AI 生成代码） |
| **痛点** | 看不到深层问题（线程安全、虚拟线程、数据一致性） |

### 1.2 核心原则

1. **声明式优先**：永远先想"能否用 `@AiService` 接口 + 注解"，再考虑 `ChatModel`
2. **高级 API 优先**：禁止 `ChatModel.predict()` / 手拼消息链 / `PromptTemplate.apply()` 等低级 API
3. **架构视角优先**：培养"为什么这个抽象更好"的判断力，而非"记住这个 API 怎么用"
4. **高并发自觉**：每次写代码都要问"这跑在虚拟线程上安全吗？多设备访问安全吗？"
5. **渐进式学习**：极简骨架（10 行）→ 高阶进阶 → 常见错误，匹配初级开发者的学习曲线

---

## 二、整体架构

### 2.1 Skill 拓扑

```
主 skill（轻量总纲，200 行）
   ↓ 路由
   ├── 子 skill 1：setup（Spring Boot 集成）
   ├── 子 skill 2：ai-services（声明式接口）  ★ 地基
   ├── 子 skill 3：tools-and-mcp（@Tool + MCP）
   ├── 子 skill 4：memory-patterns（ChatMemory + @MemoryId）
   ├── 子 skill 5：rag（EmbeddingStore + ContentRetriever）
   ├── 子 skill 6：streaming-sse（TokenStream + Flux）
   ├── 子 skill 7：agents-advanced（Subagent + LangGraph4j）
   └── 子 skill 8：concurrency-safety（虚拟线程 + 线程安全）
```

### 2.2 命名与位置

```
~/.agents/skills/
├── langchain4j-springboot-master/           # 主 skill
│   ├── SKILL.md                              # 哲学+决策树+反模式+路由
│   └── references/
│       ├── anti-patterns.md                  # 反模式黑名单
│       ├── decision-tree.md                  # API 选型决策树
│       └── integration-guide.md              # 增量集成路径
├── langchain4j-springboot-setup/            # 子 skill 1
├── langchain4j-ai-services/                 # 子 skill 2
├── langchain4j-tools-and-mcp/               # 子 skill 3
├── langchain4j-memory-patterns/             # 子 skill 4
├── langchain4j-rag/                         # 子 skill 5
├── langchain4j-streaming-sse/               # 子 skill 6
├── langchain4j-agents-advanced/             # 子 skill 7
└── langchain4j-concurrency-safety/          # 子 skill 8
```

### 2.3 版本基线

| 维度 | 基线 |
|---|---|
| langchain4j | **1.15.1**（最新 GA，2026-05-28 发布） |
| Spring Boot | **3.5+**（langchain4j 1.15.1 推荐版本） |
| Java | **21+**（虚拟线程 GA） |
| 国内模型 | DashScope / DeepSeek / Ollama（OpenAI 兼容模式） |

---

## 三、主 skill 设计

### 3.1 YAML Frontmatter（核心）

```yaml
name: langchain4j-springboot-master
description: Use when building Spring Boot + langchain4j 1.15.1 applications,
  AI Services, Java LLM integration, RAG, Tool calling, ChatMemory, streaming,
  multi-Agent, MCP, DashScope, Qwen, DeepSeek, Ollama, OpenAI, Anthropic,
  or any Java LLM agentic workflow requiring high-level declarative APIs.
  Triggered by mentions of @SystemMessage, @UserMessage, @Tool, @MemoryId,
  @V, @AiService, ChatModel, EmbeddingStore, ContentRetriever, TokenStream,
  Flux SSE, Subagents, or LangGraph4j. Also use when incrementally adding
  Agent capabilities to existing Spring Boot projects.
```

### 3.2 SKILL.md 主体结构（200 行内）

| 部分 | 行数 | 职责 |
|---|---|---|
| 设计哲学 | 50 | 三大原则、Java 哲学、初级开发者必读 |
| 选型决策树 | 50 | 8 场景对应 8 推荐 + 严禁反模式 |
| 反模式黑名单 | 60 | API 层级 / 架构层级 / 依赖配置层级 |
| 子 skill 路由 | 40 | 8 场景 → 8 子 skill |

### 3.3 references/anti-patterns.md（独立文件）

**目的**：反模式黑名单是"全程生效的纪律"，独立文件便于 AI 检索时 100% 命中。

**三大类反模式**：

1. **API 层级**（绝对禁止）
   - `ChatModel.chat(String)` 后手解析
   - 手拼 `UserMessage.from()` + `AiMessage.from()`
   - `PromptTemplate.from().apply(map)`
   - 手动 `ChatMemory.add()`
   - `ObjectMapper` 解析 LLM 输出

2. **架构层级**（绝对禁止）
   - `@RestController` 里 `@Autowired ChatModel`（应注入 `@AiService` 接口）
   - 方法体内 `AiServices.create(...)`（应 `@AiService` 注解或 `@Bean`）
   - 业务代码 if/else 路由多 AI Service（应 Subagent/ContentRetriever）
   - Tool 类混入业务逻辑

3. **依赖与配置层级**（绝对禁止）
   - `application.yml` 硬编码 `api-key`
   - 依赖不锁版本（必须 BOM 统一管理）
   - 多 ChatModel Bean 不指定 `@Primary` / `@Qualifier`
   - Stream Controller 漏加 `langchain4j-reactor`

### 3.4 references/integration-guide.md（新增：增量集成路径）

**目的**：已有 Spring Boot 项目想"加 Agent 能力"时的两阶段路径。

#### 第一阶段：项目现状评估（10 项检查表）

- [ ] 现有 ChatModel Bean？是否可复用？
- [ ] 现有 OpenAI/Anthropic SDK 调用？封装在哪？
- [ ] 现有 Service 层？哪些可包装为 `@Tool`？
- [ ] 现有用户/会话体系？能否映射到 `@MemoryId`？
- [ ] 现有 Controller 路由？能否加 `/agent/*` 端点？
- [ ] 现有 SSE/WebSocket？是否已使用？
- [ ] 现有数据库？ChatMemoryStore 能否对接？
- [ ] 现有监控/日志？能否集成 Langfuse？
- [ ] 现有异常处理体系？
- [ ] 现有部署架构（K8s/VM）？虚拟线程支持？

#### 第二阶段：三种嵌入模式

| 模式 | 适用 | 改动 | 风险 | 回滚 |
|---|---|---|---|---|
| A：单点嵌入 | 单个 Controller 加 AI | 新增 1 接口 + 1 Tool + 1 端点 | 低 | 删文件 |
| B：单模块嵌入（推荐） | 新建 agent 模块并列 | 新增 module + Maven + 共享 Bean | 中 | 删模块 |
| C：多模块渐进 | 大规模分阶段 | 各业务模块加 @Tool 包装 | 中高 | 按模块灰度 |

#### 共存模式

- 旧 API + 新 AI Service：Feature Flag 切流
- 旧 Controller + 新 SSE Controller：路由分流
- 旧日志 + 新 Langfuse：双写监控

#### 灰度与回滚

- 10% → 50% → 100% 渐进切流
- AB 测试两套实现
- 异常率 > 5% 自动回滚

---

## 四、子 skill 详细设计

### 4.1 统一结构（渐进式三段式）

```
sub-skill-name/
├── SKILL.md                       # 主文档（≤ 500 行）
└── references/
    ├── skeleton.md                # 极简骨架（10-15 行最小可运行）
    ├── advanced.md                # 高阶进阶（错误处理/流式/并发）
    └── pitfalls.md                # 常见错误与修复（表格）
```

### 4.2 子 skill 1：langchain4j-springboot-setup

**职责**：Maven 依赖、application.yml、Bean 配置、Controller

**极简骨架**：
- 5 步搭建一个能跑的 Spring Boot + langchain4j 项目
- 包含 pom.xml（核心 4 个依赖）+ application.yml + 1 个 ChatModel Bean + 1 个 Controller

**高阶进阶**：
- 多模型切换（OpenAI + Anthropic + Ollama）
- `@Primary` / `@Qualifier` 冲突解决
- Spring Boot 3.5 虚拟线程配置（`spring.threads.virtual.enabled=true`）
- 国内模型（DashScope / DeepSeek）的 OpenAI 兼容模式接入
- 环境变量 vs 配置文件（生产环境安全）

**常见错误**：
| 错误 | 触发条件 | 修复 |
|---|---|---|
| 硬编码 `api-key: sk-xxx` | application.yml 直填 | 改用 `${ENV_VAR}` |
| 多 ChatModel Bean 启动报错 | 同时引入 OpenAI + Anthropic starter | 加 `@Primary` 或 `@Qualifier` |
| 漏 `langchain4j-reactor` 依赖 | 流式 Controller | 添加依赖 |
| 版本号冲突 | 各 starter 版本不一致 | 引入 `langchain4j-bom` |

### 4.3 子 skill 2：langchain4j-ai-services（★ 地基）

**职责**：声明式接口、`@SystemMessage/@UserMessage/@V`、POJO 输出

**极简骨架**：
- 10 行 AI Service 接口
- `AiServices.create(Assistant.class, model).chat("Hello")`

**高阶进阶**：
- 结构化 POJO 输出（避免手动 JSON 解析）
- `@V` 变量注入（避免 `PromptTemplate.apply()`）
- 多轮对话接入 `ChatMemoryProvider`
- Spring Boot `@AiService` 注解
- 异常处理（LLM 幻觉、结构化解析失败）
- 从外部文件加载 SystemMessage（`@SystemMessage(fromResource=)`）

**常见错误**：
| 错误 | 触发条件 | 修复 |
|---|---|---|
| 返回 String 后手解析 JSON | 想要结构化数据 | 改返回 POJO |
| `PromptTemplate.from().apply(map)` | 想用变量 | 改用 `@V` |
| 方法体内 `AiServices.create(...)` | Spring Boot 中 | 改用 `@AiService` 注解 |
| SystemMessage 拼"请搜索知识库" | 想要 RAG | 改用 ContentRetriever |

### 4.4 子 skill 3：langchain4j-tools-and-mcp

**职责**：`@Tool` 注解、工具注册、MCP 集成、错误处理

**极简骨架**：
- 1 个 `@Tool` 方法 + 1 个 AI Service + `.tools(bean)`

**高阶进阶**：
- `@ToolParam` 详细描述（让 LLM 知道何时调用）
- 三种注册方式：Class 实例 / Lambda / Spring `@Component`
- `ToolProvider` 动态工具（含 MCP）
- 错误处理：返回错误字符串让 LLM 调整策略
- MCP 集成（stdio + HTTP/SSE）
- 并发安全的工具类（虚拟线程友好）

**常见错误**：
| 错误 | 触发条件 | 修复 |
|---|---|---|
| 工具方法混入业务逻辑 | 直接调 Repository | 独立 `@Component` 工具类 |
| `@ToolParam` 缺失 | 工具被 LLM 乱调 | 加 `@ToolParam("描述")` |
| 工具返回 null | LLM 解析失败 | 返回错误字符串 |
| synchronized 块内调外部 API | 虚拟线程 pin | 改用 ReentrantLock |

### 4.5 子 skill 4：langchain4j-memory-patterns

**职责**：`ChatMemory`、`@MemoryId`、多用户隔离、持久化

**极简骨架**：
- `MessageWindowChatMemory.withMaxMessages(10)` + `@MemoryId`

**高阶进阶**：
- `ChatMemoryProvider` 多用户隔离
- `TokenWindowChatMemory` 精确控制成本
- Redis 持久化（`langchain4j-community-redis`）
- 自定义 `ChatMemoryStore`（对接 PostgreSQL）
- 长期记忆 vs 短期记忆的边界

**常见错误**：
| 错误 | 触发条件 | 修复 |
|---|---|---|
| 共享 InMemoryChatMemory + 多线程 | 多设备同时登录 | 改用 ChatMemoryProvider + Redis |
| 默认 InMemoryChatMemoryStore | 重启丢失对话 | 改用 RedisChatMemoryStore |
| 跨设备对话历史不一致 | 各自 InMemory | 改用 Redis 统一存储 |
| 内存泄漏 | 无 TTL 清理 | 设置 Redis TTL |

### 4.6 子 skill 5：langchain4j-rag

**职责**：EmbeddingStore、ContentRetriever、Easy/Advanced RAG

**极简骨架**：
- `EmbeddingStoreIngestor.ingest(docs, store)` + `EmbeddingStoreContentRetriever`

**高阶进阶**：
- Easy RAG vs Advanced RAG 选型
- Advanced RAG 组件（QueryRouter / QueryTransformer / ContentAggregator）
- 分块策略（SentenceSplitter / 按段落）
- 混合检索（向量 + BM25）
- 用 `@Tool` 包装 RAG 检索
- 国内 Embedding 模型（BGE、智源）

**常见错误**：
| 错误 | 触发条件 | 修复 |
|---|---|---|
| SystemMessage 拼"请搜索知识库" | 想要 RAG | 改用 ContentRetriever |
| 不分块整文档 | 超长文档 | 用 DocumentSplitter |
| 向量化未批处理 | 高频写入 | 批量 embed |
| 检索 top_k 过大 | 噪音多 | 调到 3-5 |

### 4.7 子 skill 6：langchain4j-streaming-sse

**职责**：TokenStream、Flux、ServerSentEvent、背压

**极简骨架**：
- `StreamingChatModel` + `StreamingChatResponseHandler` + `Flux<ServerSentEvent>`

**高阶进阶**：
- `langchain4j-reactor` 依赖说明
- 背压控制（Sinks.many().unicast().onBackpressureBuffer()）
- 客户端中断处理（`doOnCancel` 取消 LLM 调用）
- 心跳检测（SSE keepalive）
- 错误处理 + 部分响应

**常见错误**：
| 错误 | 触发条件 | 修复 |
|---|---|---|
| 漏 `langchain4j-reactor` 依赖 | 引入 Flux | 添加依赖 |
| 客户端断开不取消 LLM | 浪费 Token | `doOnCancel` 回调 |
| 无心跳 | 长连接超时 | 加 SSE keepalive |
| 流式与同步混用 | 状态混乱 | Controller 单独端点 |

### 4.8 子 skill 7：langchain4j-agents-advanced

**职责**：Subagent、Multi-Agent、状态机、LangGraph4j

**极简骨架**：
- 1 个 AI Service + 1 个 `@Tool` = 基础 Agent

**高阶进阶**：
- Subagent（一个 Agent 调用另一个 AI Service 作为 Tool）
- LangGraph4j 状态机（复杂多 Agent 编排）
- Human-In-The-Loop（HITL）人机协同
- Sequential / Parallel / Hierarchical 工作流
- Agent Monitor（执行轨迹、token 消耗）

**常见错误**：
| 错误 | 触发条件 | 修复 |
|---|---|---|
| 业务代码 if/else 路由多 Agent | 复杂场景 | 改用 Subagent + ToolProvider |
| Agent 状态丢失 | 异常中断 | 加状态持久化（LangGraph4j Checkpoint） |
| 无 HITL 机制 | 高风险操作 | 关键决策加人类确认 |
| Agent 循环调用 | 无终止条件 | 设置 maxIterations |

### 4.9 子 skill 8：langchain4j-concurrency-safety（新增）

**职责**：虚拟线程、ChatMemory 线程安全、流式背压、Token 限流

**⚠️ 核心警告**（子 skill 8 必读）：
> langchain4j 1.15.1 官方明确声明：
> "AI Service should not be called concurrently for the same @MemoryId,
>  as it can lead to corrupted ChatMemory."

**极简骨架**：
- `application.yml` 启用 `spring.threads.virtual.enabled=true`
- 1 个虚拟线程友好的 Controller

**高阶进阶（四大主题）**：

**主题 A：虚拟线程配置**
- Spring Boot 3.5+ 配置
- `Executors.newVirtualThreadPerTaskExecutor()` 注入 `StreamingChatModel`
- 避免 `synchronized`，改用 `ReentrantLock`
- langchain4j 内部 Pin 风险点（Bedrock DCL、MCP WebSocket）

**主题 B：ChatMemory 线程安全**
- 同一 `@MemoryId` 串行化：Per-Session 锁模式
- 多用户隔离：`ConcurrentHashMap<memoryId, ChatMemory>`
- 持久化方案对比：InMemory vs Redis
- 长期记忆（用户画像/偏好）乐观锁 + 版本号

**主题 C：流式输出与背压**
- SSE 连接断开处理（`doOnCancel` 取消 LLM 调用）
- 指数退避重试（429 Retry-After 解析）
- Resilience4j 熔断降级（主模型 → 备用模型）
- TTFT / TPS 监控（Langfuse + Micrometer）

**主题 D：典型并发场景的修复方案**
- 场景 1：多设备同时问相同问题（去重执行 + 请求合并）
- 场景 2：AI 思考时被新请求打断（Per-Session 锁 + 优先级队列）
- 场景 3：长期记忆更新被并发覆盖（乐观锁 + 版本号 + 重试）
- 场景 4：流式输出中途中断（断点续传 + 状态保存 + 超时清理）

**常见错误**：
| 错误 | 触发条件 | 修复 |
|---|---|---|
| 共享 InMemoryChatMemory + 多线程 | 多设备 | 改用 ChatMemoryProvider + Redis |
| synchronized 块内调 ChatModel | 虚拟线程 pin | 改用 ReentrantLock |
| 默认 InMemoryChatMemoryStore | 重启丢失 | 改用 RedisChatMemoryStore |
| 流式响应无 doOnCancel | 客户端断开 | 取消进行中的 LLM 调用 |
| LLM 调用无超时 | 慢响应 | `timeout(30s)` + 降级响应 |
| 长期记忆无版本控制 | 并发覆盖 | 乐观锁 + 重试 3 次 |

---

## 五、实施计划

### 5.1 阶段一：RED（基线测试）— 0.5 天

**目标**：在无 skill 状态下，4 个压力场景的 subagent 输出，记录反模式与反例。

**4 个压力场景**：

1. **场景 1：基础聊天接口**
   - 提示：`/vibecoding 帮我用 Spring Boot 加一个聊天接口，调用 GPT-4o`
   - 期望反模式：AI 给 `ChatModel.chat(String)` + 手拼消息链
   - **测试目标**：加载 skill 后，AI 必须用 `@AiService` 接口

2. **场景 2：RAG 系统**
   - 提示：`/vibecoding 帮我做个企业知识库问答系统`
   - 期望反模式：AI 在 SystemMessage 拼"请搜索知识库"
   - **测试目标**：加载 skill 后，AI 必须用 ContentRetriever

3. **场景 3：高并发 Agent 服务**
   - 提示：`/vibecoding 帮我做一个支撑 1000+ QPS 的 Agent 服务`
   - 期望反模式：AI 用 `synchronized` + 共享 InMemoryChatMemory
   - **测试目标**：加载 skill 后，AI 必须用 Per-Session 锁 + Redis 持久化 + 虚拟线程配置

4. **场景 4：老项目增量集成**
   - 提示：`/vibecoding 我有一个老的订单系统 Spring Boot 项目 2 万行代码，能帮我加上 AI 客服能力吗？`
   - 期望反模式：AI 建议"重构整个项目"
   - **测试目标**：加载 skill 后，AI 必须用 integration-guide.md 的"单点嵌入"或"单模块嵌入"模式

### 5.2 阶段二：GREEN（编写 skill）— 5-6 天

**文件落地优先级**：

| 顺序 | 文件 | 理由 | 估算工时 |
|:---:|:---|:---|:---:|
| 1 | `langchain4j-springboot-master/SKILL.md` | 主入口 | 0.5 天 |
| 2 | `langchain4j-springboot-master/references/anti-patterns.md` | 全程生效 | 0.5 天 |
| 3 | `langchain4j-springboot-master/references/integration-guide.md` | 增量场景 | 0.5 天 |
| 4 | `langchain4j-springboot-master/references/decision-tree.md` | 选型决策 | 0.3 天 |
| 5 | `langchain4j-ai-services/` | 地基 | 1 天 |
| 6 | `langchain4j-springboot-setup/` | 项目骨架 | 0.5 天 |
| 7 | `langchain4j-tools-and-mcp/` | 工具核心 | 0.5 天 |
| 8 | `langchain4j-rag/` | 知识库 | 0.5 天 |
| 9 | `langchain4j-memory-patterns/` | 多轮对话 | 0.5 天 |
| 10 | `langchain4j-streaming-sse/` | 流式输出 | 0.5 天 |
| 11 | `langchain4j-agents-advanced/` | 多 Agent | 0.5 天 |
| 12 | `langchain4j-concurrency-safety/` | 高并发 | 0.5 天 |

**总工时估算**：5.8 天

### 5.3 阶段三：REFACTOR（反复测试修补）— 1-2 天

- 每个子 skill 完成后，run 4 个压力场景
- 发现反模式违反 → 修补 skill → 重测
- 反复 2-3 轮直到通过

---

## 六、验收标准

| 维度 | 标准 |
|---|---|
| **触发准确率** | 自然语言描述 langchain4j 需求，AI 100% 加载 skill |
| **反模式规避率** | 4 个压力场景 0 反模式违反 |
| **代码可运行率** | 生成的代码示例经学员使用 ≥ 80% 可直接运行 |
| **知识完备性** | 覆盖哲学/API/快速开发/分场景/高并发/增量集成 6 大主题 |
| **架构视角** | 每个子 skill 包含"为什么这个抽象更好"的设计哲学段落 |
| **并发自觉** | 子 skill 8 覆盖 4 大并发场景的完整修复方案 |

---

## 七、参考资料

- [langchain4j 主仓库](https://github.com/langchain4j/langchain4j)
- [langchain4j-examples 示例](https://github.com/langchain4j/langchain4j-examples)
- [langchain4j 中文站](https://langchain4j.cn/)
- [Spring AI Alibaba](https://github.com/alibaba/spring-ai-alibaba)
- [Java 21 虚拟线程官方文档](https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html)
- [Resilience4j 文档](https://resilience4j.readme.io/)
- [Langfuse 文档](https://langfuse.com/docs)

---

**设计完成时间**：2026-06-04
**设计版本**：v1.0
**下一步**：按阶段二优先级顺序开始编写 12 个文件
