---
name: langchain4j-springboot-master
description: Use when building Spring Boot 3.5.12 + langchain4j 1.15.1 applications, AI Services, Java LLM integration, RAG, Tool calling, ChatMemory, streaming, multi-Agent, MCP, DashScope, Qwen, DeepSeek, Ollama, OpenAI, Anthropic, or any Java LLM agentic workflow requiring high-level declarative APIs. Triggered by mentions of @SystemMessage, @UserMessage, @Tool, @MemoryId, @V, @AiService, ChatModel, EmbeddingStore, ContentRetriever, TokenStream, Flux SSE, Subagents, LangGraph4j, virtual threads, or ChatMemory thread safety. Also use when incrementally adding Agent capabilities to existing Spring Boot projects. **Companion skill** to springboot3-vibecoding-developer (https://github.com/meisijiya/mySpringBoot3-skill) — when BOTH are loaded, enforce springboot3-skill's 10 防错点 + this skill's 18 反模式 simultaneously. See `references/springboot3-compatibility.md`.
---

# LangChain4j Spring Boot Vibecoding Master

> 🎯 **目标读者**：Java + Spring Boot 熟练、但缺架构视角的初级开发者（含在校大学生）
> 🏷️ **版本基线**：langchain4j **1.15.1**（最新 GA）+ Spring Boot **3.5+** + Java **21+**（虚拟线程）
> ⚠️ **必读警告**：**禁止使用 `ChatModel.predict(String)` / 手拼消息链等低级 API**，详见 `references/anti-patterns.md`

---

## 一、设计哲学（5 行版本）

LangChain4j 的灵魂是"**为 Java 而生**"——能用接口 + 注解解决，绝不降级到 `ChatModel`。三大信条：

1. **声明式优先**：`@AiService` 接口 + `@SystemMessage` + `@Tool` → 框架自动生成实现
2. **类型安全优于字符串拼接**：返回 POJO 而非解析 JSON；`@V` 注入而非 `PromptTemplate.apply()`
3. **高并发自觉**：虚拟线程是朋友，`synchronized` 是敌人；`@MemoryId` 不能并发

**为什么这套哲学重要**：你（初级开发者）的目标不是"记住所有 API"，而是"培养架构审视能力"——看到一段 langchain4j 代码，能在 5 秒内判断它属于哪一层抽象、是否触犯反模式。

---

## 二、API 选型决策树

> 8 场景对应 8 推荐。下表是"该不该这样做"的快速判断。

| 我要做什么 | ✅ 优先用 | ❌ 严禁用 | 子 skill |
|------------|---------|---------|---------|
| 单轮对话 | `@AiService` 接口 + `String chat()` | `ChatModel.chat(String)` | `langchain4j-ai-services` |
| 多轮对话 | `@MemoryId` + `ChatMemoryProvider` | 手动维护 `List<ChatMessage>` | `langchain4j-memory-patterns` |
| 工具调用 | `@Tool` 方法 + `.tools(bean)` | 手写 Function Calling JSON | `langchain4j-tools-and-mcp` |
| 检索增强 | `.contentRetriever(retriever)` | SystemMessage 拼"请搜索" | `langchain4j-rag` |
| 流式输出 | `TokenStream` + `Flux<ServerSentEvent>` | 手动 `collect(handler)` | `langchain4j-streaming-sse` |
| 结构化输出 | 接口方法返回 POJO | 拿到 String 后 `ObjectMapper` | `langchain4j-ai-services` |
| 多 Agent | Subagents + ToolProvider | 写一堆 if/else 分发 | `langchain4j-agents-advanced` |
| 高并发 | `spring.threads.virtual.enabled=true` + Per-Session 锁 | 共享 `InMemoryChatMemory` + `synchronized` | `langchain4j-concurrency-safety` |
| **老项目集成** | **三阶段嵌入（评估 → 嵌入 → 共存）** | **破坏性重构** | **本 skill 的 integration-guide.md** |

📋 完整决策树见 `references/decision-tree.md`。

---

## 三、反模式黑名单（速查版）

> 完整版（含反例代码 + 修复代码）见 **`references/anti-patterns.md`**。

### API 层级（绝对禁止）
- ❌ `ChatModel.chat(String)` 返回 String 后手解析 JSON
- ❌ 手拼 `UserMessage.from() + AiMessage.from()` 消息链
- ❌ `PromptTemplate.from(...).apply(map)` 替换变量
- ❌ 手动 `ChatMemory.add(message)` 维护历史
- ❌ 拿到 LLM 响应后 `ObjectMapper` 解析

### 架构层级（绝对禁止）
- ❌ 在 `@RestController` 里 `@Autowired ChatModel`（应注入 `@AiService` 接口）
- ❌ 在方法体内 `AiServices.create(...)`（应 `@AiService` 注解或 `@Bean`）
- ❌ 业务代码 if/else 路由多 AI Service（应 Subagent / ContentRetriever）
- ❌ Tool 类混入业务逻辑（应独立 `@Component`，方法纯净）

### 依赖与配置层级（绝对禁止）
- ❌ `application.yml` 硬编码 `api-key: sk-xxx`（必须 `${ENV_VAR}`）
- ❌ 依赖 `langchain4j-open-ai` 不锁版本（必须 BOM 统一管理）
- ❌ 同项目多 ChatModel Bean 不指定 `@Primary` / `@Qualifier`
- ❌ Stream Controller 漏加 `langchain4j-reactor` 依赖

### 并发与安全层级（绝对禁止）⚠️ 新增
- ❌ 共享 `InMemoryChatMemory` 多线程调用（官方明确不支持同 `@MemoryId` 并发）
- ❌ `synchronized` 块内调 `ChatModel`（虚拟线程会 pin 载体线程）
- ❌ 默认 `InMemoryChatMemoryStore` 用于生产（重启丢失）
- ❌ SSE 流式响应无 `doOnCancel`（客户端断开仍消耗 Token）
- ❌ 长期记忆（用户偏好）无版本号（并发覆盖丢失）

---

## 四、子 skill 路由表

> 主 skill 是"哲学总纲 + 路由"，具体写法由子 skill 提供。**主 skill 与子 skill 可同时加载**——主 skill 的反模式黑名单全程生效。

| 场景关键词 | 加载子 skill |
|------------|--------------|
| pom.xml / application.yml / ChatModel Bean / Controller / Maven 依赖 | `langchain4j-springboot-setup` |
| @AiService / @SystemMessage / @UserMessage / @V / 结构化 POJO 输出 | `langchain4j-ai-services` |
| @Tool / @ToolParam / MCP / Function Calling | `langchain4j-tools-and-mcp` |
| ChatMemory / @MemoryId / 多用户 / 对话历史 / Redis 持久化 | `langchain4j-memory-patterns` |
| RAG / EmbeddingStore / ContentRetriever / 向量检索 / 知识库 | `langchain4j-rag` |
| 流式 / TokenStream / Flux / SSE / ServerSentEvent | `langchain4j-streaming-sse` |
| Subagent / Multi-Agent / LangGraph4j / 状态机 / HITL | `langchain4j-agents-advanced` |
| 虚拟线程 / 线程安全 / @MemoryId 并发 / 流式中断 / 429 限流 | `langchain4j-concurrency-safety` |

### 子 skill 间的引用关系

```
子 skill 2 (ai-services)  ── 地基：单接口的声明式编程
       ↓
   ┌───┴────┬────────┬─────────┐
   ↓        ↓        ↓         ↓
子 3     子 4     子 5      子 6
tools   memory    rag    streaming
   │        │        │         │
   └────────┴────────┴─────────┘
                ↓
        子 7 (agents-advanced)  ── 进阶：多 Agent 编排
                ↓
        子 8 (concurrency-safety) ── 横切：所有子 skill 的并发安全
```

**关键关系**：
- 子 skill 2 是**地基**，所有其他子 skill 都基于它
- 子 skill 3/4/5/6 是**功能扩展**，可单独使用
- 子 skill 7 是**架构升级**，建立在 2-6 之上
- 子 skill 8 是**横切关注点**，与所有子 skill 并列

---

## 五、增量集成路径（已有项目加 Agent 能力）

> 详细评估清单 + 三种嵌入模式 + 共存与回滚见 **`references/integration-guide.md`**。

**两阶段路径速查**：

**阶段 1：项目现状评估**（10 项检查表）
- 现有 ChatModel Bean / Service 层 / 用户体系 / Controller 路由 / SSE / 数据库 / 监控 / 异常体系 / 部署架构 → 评估可复用性

**阶段 2：三种嵌入模式选型**

| 模式 | 适用 | 风险 | 推荐度 |
|---|---|---|---|
| A：单点嵌入 | 单 Controller 加 AI | 低 | 最小 PoC |
| B：单模块嵌入 | 新建 `agent` 模块并列 | 中 | ⭐ 推荐 |
| C：多模块渐进 | 多个业务模块加 @Tool 包装 | 中高 | 大规模重构 |

**绝对禁止**：破坏性重构已有 2 万行代码。

---

## 五点五 🤝 与 springboot3-skill 协同（2026-06 新增）

> 当用户**同时加载 springboot3-skill**（[GitHub](https://github.com/meisijiya/mySpringBoot3-skill)）时，本 skill 必须**同时遵守** springboot3-skill 的所有规则。
> 详见 **`references/springboot3-compatibility.md`**（必读）。

### springboot3-skill 8 条铁律（必须遵守）

| # | springboot3 规则 | 本 skill 必须做的对应行为 |
|---|----------------|-------------------------|
| 1 | 防错点 1：Controller 出参是 VO 不是 Entity | @Tool 方法返回 VO（调 Service.toVO()） |
| 2 | 防错点 2：写代码前问 3-5 个澄清问题 | @AiService 方法名和参数要先跟用户确认 |
| 3 | 防错点 3：分步生成，每步用户确认 | @Tool 工具类一次只生成一个，不批量 |
| 4 | 防错点 4：DTO 加 @Valid | @V 注解加在 @Tool 方法的 @ToolParam 上 |
| 5 | 防错点 5：列表必须分页 | @Tool 列表方法必须接受 pageNo/pageSize 参数 |
| 6 | 防错点 7：不推过复杂方案 | 不主动推 Redis 做缓存（QPS<100 用 Plus 二级缓存） |
| 7 | 调度纪律：主 skill 不写业务代码 | @AiService 调 Service 层，不直接调 Mapper |
| 8 | 鉴权：security-jwt 子 skill | @MemoryId 用 JWT 的 userId，不用随机 UUID |

**违反 springboot3-skill 规则 = 协同失败**。AI 输出代码前应自检这 8 条。

### 协同加载时的加载顺序

1. ✅ **先加载 springboot3-vibecoding-developer**（搭骨架）
2. ✅ **再加载本 skill**（加 AI 能力）
3. ✅ **同时存在时**：springboot3 10 防错点 + 本 skill 18 反模式 = 28 条联合防御

---

## 六、调用方式

**用户视角**（vibecoding 自然语言）：
```
"帮我用 Spring Boot 加一个 AI 客服接口，能调用 GPT-4o"
"我想做一个企业知识库问答系统"
"我的项目要支撑 1000 QPS 的 Agent 服务"
"老项目加 AI 能力，但不要破坏现有代码"
```

**AI 加载逻辑**：
1. 识别 langchain4j 关键词 → 自动加载**本主 skill**
2. 根据决策树判断场景归属 → 加载对应**子 skill**
3. 主 skill 的反模式黑名单 + 决策树**全程生效**

---

## 七、版本与依赖基线

| 组件 | 版本 | 备注 |
|------|------|------|
| langchain4j | 1.15.1 | 最新 GA，2026-05-28 |
| langchain4j-spring-boot-starter | **1.15.1-beta25** | starter 仍是 beta ⚠️ |
| Spring Boot | **3.5.12** | 与 springboot3-skill 严格对齐 |
| Java | 21+ | 虚拟线程 GA |
| Maven | 3.9+ | 推荐使用 BOM 统一版本 |
| 国内模型 | DashScope / DeepSeek / Ollama | OpenAI 兼容模式接入 |

**Maven 依赖核心 4 件套**：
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
    <artifactId>langchain4j</artifactId>  <!-- AI Services 核心 -->
  </dependency>
  <dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-spring-boot-starter</artifactId>  <!-- Spring Boot 自动配置 -->
  </dependency>
  <dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-open-ai-spring-boot-starter</artifactId>  <!-- 任意一个 Provider -->
  </dependency>
  <dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-reactor</artifactId>  <!-- 流式输出必须 -->
  </dependency>
</dependencies>
```

---

## 八、参考资料

- [langchain4j 官方文档](https://docs.langchain4j.dev/)
- [langchain4j 中文站](https://langchain4j.cn/)
- [langchain4j-examples 示例](https://github.com/langchain4j/langchain4j-examples)
- [Spring AI Alibaba](https://github.com/alibaba/spring-ai-alibaba)
- [Java 21 虚拟线程](https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html)
- [Resilience4j 文档](https://resilience4j.readme.io/)
- [Langfuse 文档](https://langfuse.com/docs)

---

**主 skill 完成。下一步**：编写 8 个子 skill（从地基 `langchain4j-ai-services` 开始）。
