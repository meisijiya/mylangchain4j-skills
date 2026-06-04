# MyLangChain4j Skills — Spring Boot Vibecoding 辅助 Skill 套件

> 🎯 **专为 Java + Spring Boot 熟练、缺架构视角的初级开发者设计**
> 🏷️ **目标框架**：langchain4j **1.15.1** + Spring Boot **3.5+** + Java **21+**
> 🤖 **使用模式**：AI Agent 编程辅助（vibecoding）

---

## 一、项目介绍

这是一个**面向初级 Java 程序员**的 langchain4j vibecoding 辅助 skill 套件。它**不是** langchain4j 的教程或文档，而是**给 AI 编程工具的"行为规范"**——让 AI 工具在帮你写 langchain4j 代码时：

- ✅ **强制使用高级 API**（`@AiService` 接口而非 `ChatModel.chat(String)`）
- ✅ **规避 18 类反模式**（手拼 JSON、PromptTemplate、synchronized 滥用等）
- ✅ **自动注入架构视角**（为什么这个抽象更好、什么时候用哪个 API）
- ✅ **覆盖高并发与线程安全**（虚拟线程、ChatMemory 持久化、4 大并发场景）
- ✅ **支持老项目增量集成**（不破坏性重构，10 项评估 + 3 模式 + 灰度回滚）

### 与"普通 AI 输出的 langchain4j 代码"对比

| 维度 | 普通 AI 输出 | 本 skill 引导的输出 |
|------|-------------|-------------------|
| **API 抽象层** | 直接用 `ChatModel.chat(String)` | `@AiService` 接口 + 注解 |
| **Prompt 模板** | `PromptTemplate.from(...).apply(map)` | `@SystemMessage` + `@V` |
| **结构化输出** | String → `ObjectMapper` 解析 | POJO 返回类型 |
| **多轮记忆** | 共享 `InMemoryChatMemory` + 多线程 | `@MemoryId` + `ChatMemoryProvider` + Redis |
| **高并发** | `synchronized` + 平台线程池 | 虚拟线程 + `ReentrantLock` + Per-Session 锁 |
| **老项目集成** | 建议"重构整个项目" | 10 项评估 + 3 模式 + 灰度回滚 |

---

## 二、目录结构

```
mylangchain4j-skills/
├── .agents/skills/                              # ⭐ Skill 库（9 个 skill）
│   ├── langchain4j-springboot-master/          # 主 skill（轻量总纲）
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── anti-patterns.md                 # 18 条反模式 + 反例 + 修复
│   │       ├── decision-tree.md                 # 14 决策点
│   │       └── integration-guide.md             # 老项目增量集成两阶段路径
│   ├── langchain4j-springboot-setup/           # 子 skill 1
│   ├── langchain4j-ai-services/                # 子 skill 2 ★ 地基
│   ├── langchain4j-tools-and-mcp/              # 子 skill 3
│   ├── langchain4j-memory-patterns/            # 子 skill 4
│   ├── langchain4j-rag/                        # 子 skill 5
│   ├── langchain4j-streaming-sse/              # 子 skill 6
│   ├── langchain4j-agents-advanced/            # 子 skill 7
│   └── langchain4j-concurrency-safety/         # 子 skill 8 ★ 横切关注点
├── docs/
│   └── plans/
│       └── 2026-06-04-langchain4j-vibecoding-skill-design.md
└── README.md
```

**统计**：9 个 skill / 36 个文件 / 11,485 行 / 303 KB

---

## 三、快速开始：如何让 AI 工具加载这些 skill

### 3.1 放置 skill 目录

将本项目（`mylangchain4j-skills/`）的 `.agents/skills/` 目录复制到：

| AI 工具 | 位置 |
|--------|------|
| **OpenCode / Claude Code / Cursor** | `~/.agents/skills/`（推荐） 或 `<项目>/.agents/skills/` |
| **其他** | 参考各工具文档 |

```bash
# 推荐：用户级（所有项目生效）
cp -r .agents/skills/* ~/.agents/skills/

# 或：项目级（仅当前项目）
cp -r .agents/skills <你的项目>/
```

### 3.2 验证 skill 已加载

在你的 AI 工具中输入：

```
"列出你知道的所有 langchain4j 相关 skill"
```

如果返回 `langchain4j-springboot-master` 和 8 个子 skill，说明加载成功。

### 3.3 第一次使用

```
你："用 Spring Boot 加一个 AI 客服接口，能调用 GPT-4o"

AI：（自动加载 langchain4j-springboot-master + 决策树识别为"基础聊天"场景
     → 自动加载 langchain4j-ai-services 子 skill
     → 全程参考 anti-patterns.md 18 条反模式
     → 输出符合 @AiService 范式的高级 API 代码）
```

---

## 四、全局视角：作为学习者如何用 skill 指挥 vibecoding

> 🎓 **本节是核心**：本 skill 不是"代码片段库"，而是**架构师视角的代理**。它帮你从"能跑就行"升级到"架构合理"。

### 4.1 vibecoding 三大误区（初级开发者常踩）

1. **"能跑就行"陷阱**：`ChatModel.chat(String)` 能跑通，但后期维护成本 10 倍
2. **"模仿 AI 默认输出"陷阱**：AI 默认输出"用 RestTemplate 直接调 OpenAI API"是错的
3. **"看不到深层问题"陷阱**：同 `@MemoryId` 并发调用 = 数据竞争（初级开发者不会主动想到）

### 4.2 skill 的核心价值：弥补初级开发者的"视角盲区"

| 视角盲区 | 后果 | skill 如何解决 |
|---------|------|---------------|
| 看不到"高级 API 优于低级 API" | 写 5 倍代码量 | 强制用 `@AiService` |
| 看不到"高并发风险" | synchronized + 共享内存 = 数据竞争 | 强制虚拟线程 + Redis |
| 看不到"破坏性重构风险" | 建议"重构 2 万行老项目" | 10 项评估 + 3 模式 + 灰度 |
| 看不到"多设备并发" | 同一 user 多端登录数据错乱 | Per-Session 锁 + 长期记忆乐观锁 |

### 4.3 学习者使用 skill 的三步法

#### 步骤 1：描述需求（自然语言）

```
"我想做一个企业知识库问答系统"
"我的项目要支撑 1000 QPS"
"老项目加 AI 能力，不能破坏现有代码"
```

#### 步骤 2：让 AI 加载 skill（自动或显式）

- **自动触发**：description 包含 20+ 触发词（`@Tool`、`@MemoryId`、`RAG`、`虚拟线程`等）
- **显式加载**：`/skill langchain4j-springboot-master`（部分工具支持）

#### 步骤 3：审查 AI 输出（关键！）

不要盲目接受 AI 生成的代码。按 **"反模式黑名单 + 决策树"** 审查：

```markdown
✅ AI 用了 @AiService 接口？ → 符合 API 层级
✅ AI 用了 BOM 统一版本？ → 符合依赖与配置层级
✅ AI 用了 ContentRetriever？ → RAG 没在 Prompt 拼"请搜索"
✅ AI 启用了虚拟线程？ → 高并发准备
✅ AI 用了 Redis 持久化 ChatMemory？ → 多设备支持
```

如果任何一条不满足，**主动要求 AI 修复**：

```
"你的实现里用了 ChatModel.chat(String) 直接调用底层 API，
这违反了 langchain4j 的声明式范式。请改用 @AiService 接口模式。
参考 anti-patterns.md 第 1.1 条。"
```

### 4.4 培养"架构审视能力"的具体路径

#### 第 1 周：地基
- 读 `langchain4j-ai-services/SKILL.md`
- 写一个最简单的 `@AiService` 接口
- **思考**：为什么接口比直接调 `ChatModel` 更好？

#### 第 2 周：基础扩展
- 读 `langchain4j-tools-and-mcp/SKILL.md` + `langchain4j-rag/SKILL.md`
- 加 1 个 `@Tool` 工具 + 1 个 RAG 检索
- **思考**：工具调用的本质是什么？RAG 的本质是什么？

#### 第 3 周：记忆与流式
- 读 `langchain4j-memory-patterns/SKILL.md` + `langchain4j-streaming-sse/SKILL.md`
- 加 `@MemoryId` 多轮对话 + SSE 流式输出
- **思考**：记忆的生命周期？流式与同步的取舍？

#### 第 4 周：高并发专题 ⭐（区分初级与中级）
- 读 `langchain4j-concurrency-safety/SKILL.md`（最重要）
- 跑通 1000 并发 demo
- **思考**：为什么 `synchronized` 是虚拟线程的敌人？为什么同 `@MemoryId` 不能并发？

#### 第 5 周：老项目集成（实战）
- 读 `langchain4j-springboot-master/references/integration-guide.md`
- 找一个老项目（导师的或自己的）用"模式 B：单模块嵌入"加 AI 能力
- **思考**：为什么不能破坏性重构？Feature Flag 切流如何实现？

---

## 五、子 skill 速查表

| # | Skill | 触发关键词 | 主要内容 |
|:--:|:---|:---|:---|
| 0 | **langchain4j-springboot-master** | langchain4j、Spring Boot + LLM、Java Agent | 🏛️ 哲学 + 决策树 + 18 条反模式 + 路由 |
| 1 | **langchain4j-springboot-setup** | pom.xml、application.yml、ChatModel Bean | Maven BOM、多模型、国内模型 OpenAI 兼容 |
| 2 | **langchain4j-ai-services** | @AiService、@SystemMessage、@V、POJO | ⭐ **地基**：声明式接口范式 |
| 3 | **langchain4j-tools-and-mcp** | @Tool、@ToolParam、MCP、Function Calling | 5 种注册方式 + MCP stdio/HTTP |
| 4 | **langchain4j-memory-patterns** | @MemoryId、ChatMemory、Redis 持久化 | 多用户隔离 + 持久化 |
| 5 | **langchain4j-rag** | RAG、EmbeddingStore、ContentRetriever、向量检索 | Easy/Advanced RAG + 混合检索 |
| 6 | **langchain4j-streaming-sse** | 流式、TokenStream、Flux、ServerSentEvent | 背压 + 心跳 + doOnCancel |
| 7 | **langchain4j-agents-advanced** | Agent、Subagent、LangGraph4j、HITL | 多 Agent 编排 |
| 8 | **langchain4j-concurrency-safety** | 虚拟线程、Pin、Per-Session 锁、429 | ⭐ **横切关注点**：4 大并发场景修复 |

---

## 六、适用人群

✅ **适合**：
- 大学在校生 / 初级 Java 程序员
- Java SE + Spring Boot 熟练
- 想要培养架构审视能力
- 想要使用 AI 工具开发 Agent 应用
- 对 langchain4j 感兴趣但被低级 API 困扰

❌ **不适合**：
- 高级架构师（可能觉得"约束太多"）
- 不熟悉 Spring Boot 的初学者
- 想用其他 LLM 框架（Spring AI、Koog 等）

---

## 七点五 🤝 与 springboot3-skill 协同（2026-06 新增）

### 📦 独立使用 vs 协同使用

> **重要**：两个 skill **既可独立使用，也可协同使用**——完全由你决定。

| 模式 | 用法 | 适用场景 |
|------|------|---------|
| **🟢 独立使用本 skill** | 只加载 LangChain4j skill，做纯 AI 应用（如聊天机器人、文档问答） | 已有其他业务框架的项目 |
| **🟢 独立使用 springboot3-skill** | 只加载 springboot3-skill，做传统业务后台 | 不需要 AI 能力的项目 |
| **🟡🟢 协同使用（推荐）** | 两个 skill 同时加载，做"AI 增强业务应用" | AI 客服 / 智能 CRM / RAG 知识库 |

> 本 skill 套件设计为可与 **[springboot3-skill](https://github.com/meisijiya/mySpringBoot3-skill)** **完美协同**。
> 两者技术栈完全对齐（Java 21 / Spring Boot 3.5+），关注点互补：
> - **springboot3-skill 做"骨"**：项目骨架、CRUD、ORM、Auth、Deploy、Debug
> - **本 skill 做"魂"**：LLM、RAG、Tools、Memory、Agent、Concurrency

### 7.5.1 协同分工

| 关注点 | springboot3-skill 负责 | 本 skill 负责 |
|--------|----------------------|--------------|
| 项目骨架 + pom.xml | ✅ quickstart | - |
| 业务 Crud（Entity/Mapper/Service/Controller） | ✅ crud-gen | - |
| Spring Security + JWT | ✅ security-jwt 子 skill | - |
| 部署（Docker/profile） | ✅ deploy 子 skill | - |
| 调试（堆栈分析） | ✅ debug 子 skill | - |
| LLM 调用（@AiService） | - | ✅ ai-services |
| 工具调用（@Tool） | - | ✅ tools-and-mcp |
| 多轮记忆（@MemoryId） | - | ✅ memory-patterns |
| RAG（向量检索） | - | ✅ rag |
| 流式输出（SSE） | - | ✅ streaming-sse |
| Agent 编排 | - | ✅ agents-advanced |
| 高并发（虚拟线程） | ⚠️ 基础 | ✅ concurrency-safety |

### 7.5.2 协同使用流程

1. 用户用 `springboot3-quickstart` 生成 Spring Boot 3.5.12 + Java 21 骨架
2. 用户调 `springboot3-crud-gen` 生成业务模块（Customer/Order/...）
3. 用户调 `springboot3-security-jwt` 加登录
4. 用户告诉 AI："用 LangChain4j 让 AI 能查客户数据"
5. AI 自动加载本 skill 的 ai-services + tools-and-mcp + memory-patterns
6. 用户调 `springboot3-deploy` 部署

### 7.5.3 协同的 5 大必读规则

1. **版本对齐**：本 skill 锁 langchain4j 1.15.1 + spring-boot **3.5.12**（与 springboot3-skill 同步）
2. **BOM 统一**：pom 用 `langchain4j-bom` + `spring-boot-starter-parent` 双 BOM
3. **@Tool 不直接调 MyBatis**：必须调 springboot3-skill 的 Service 层（防 springboot3 防错点 1：不要直接返回 Entity）
4. **@MemoryId 用 userId**：从 springboot3-security-jwt 的 JWT 中提取，不用随机 UUID
5. **虚拟线程**：依赖 springboot3-skill 的 `spring.threads.virtual.enabled=true`（不要自己配线程池）

详细见本仓库 `.agents/skills/langchain4j-springboot-master/references/springboot3-compatibility.md`（10 大联合反模式 + pom.xml 模板 + 4 个标准跨 skill 调用模式）。

---

## 七、核心反模式速查（避坑清单）

> 完整版见 [anti-patterns.md](./.agents/skills/langchain4j-springboot-master/references/anti-patterns.md)（18 条）

### 7.1 API 层级（5 条）
- ❌ `ChatModel.chat(String)` 后手解析 JSON
- ❌ 手拼 `UserMessage.from() + AiMessage.from()` 消息链
- ❌ `PromptTemplate.from().apply(map)` 替换变量
- ❌ 手动 `ChatMemory.add()` 维护历史
- ❌ 拿到 String 后 `ObjectMapper` 解析

### 7.2 架构层级（4 条）
- ❌ Controller 里 `@Autowired ChatModel`
- ❌ 方法体内 `AiServices.create(...)`
- ❌ 业务代码 if/else 路由多 AI Service
- ❌ Tool 类混入业务逻辑

### 7.3 依赖与配置层级（4 条）
- ❌ `application.yml` 硬编码 `api-key`
- ❌ 依赖不锁版本
- ❌ 多 ChatModel Bean 不指定 `@Primary`
- ❌ Stream Controller 漏加 `langchain4j-reactor`

### 7.4 并发与安全层级（5 条）⭐ 新增
- ❌ 共享 `InMemoryChatMemory` + 多线程
- ❌ `synchronized` 块内调 ChatModel（虚拟线程 Pin）
- ❌ 生产用 `InMemoryChatMemoryStore`
- ❌ SSE 无 `doOnCancel`
- ❌ 长期记忆无版本号

---

## 八、设计哲学

本 skill 套件遵循三大核心原则：

1. **声明式优先**：`@AiService` 接口 + 注解 = AI Service。永远先想"能否用接口 + 注解"，再考虑 `ChatModel`。
2. **类型安全优于字符串拼接**：返回 POJO 而非解析 JSON；`@V` 注入而非 `PromptTemplate.apply()`。
3. **高并发自觉**：虚拟线程是朋友，`synchronized` 是敌人；`@MemoryId` 不能并发。

### 为什么是"哲学"而非"教程"？

教程告诉你"这个 API 怎么用"，但哲学告诉你"为什么这个 API 比那个 API 好"。**初级开发者的成长瓶颈不是不知道 API，而是看不出 API 之间的层次差异。**

---

## 九、技术栈基线

| 组件 | 版本 |
|------|------|
| langchain4j | **1.15.1**（最新 GA，2026-05-28） |
| langchain4j-spring-boot-starter | **1.15.1-beta25** ⚠️（starter 仍是 beta） |
| Spring Boot | **3.5.12**（与 springboot3-skill 严格对齐） |
| Java | **21+**（虚拟线程 GA） |
| Maven | 3.9+（推荐 BOM 统一版本） |
| 国内模型 | DashScope / DeepSeek / Ollama（OpenAI 兼容模式） |

---

## 十、TDD 验证

本 skill 套件按 writing-skills 规范的 RED-GREEN-REFACTOR 流程开发：

- **RED**：4 个 subagent 在无 skill 状态下生成反例基线（全部命中 18 条反模式）
- **GREEN**：编写 36 个文件
- **REFACTOR**：用 4 个 subagent 在有 skill 状态下重写代码，验证反模式规避率

详细对比见 `docs/plans/2026-06-04-langchain4j-vibecoding-skill-design.md`。

---

## 十一、贡献指南

欢迎贡献！但请遵守：
1. 所有代码示例必须基于 langchain4j **1.15.1**+（不用过时 API）
2. 避免在主 skill 添加内容（保持轻量 200 行内）
3. 子 skill 遵循"渐进式三段式"（极简骨架 + 高阶进阶 + 常见错误）
4. 新增反模式必须在 `anti-patterns.md` 中显式禁止
5. 提交前跑 4 个压力场景验证

---

## 十二、参考资料

- [langchain4j 官方文档](https://docs.langchain4j.dev/)
- [langchain4j 中文站](https://langchain4j.cn/)
- [langchain4j-examples 示例](https://github.com/langchain4j/langchain4j-examples)
- [Spring AI Alibaba](https://github.com/alibaba/spring-ai-alibaba)
- [Java 21 虚拟线程](https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html)
- [Resilience4j 文档](https://resilience4j.readme.io/)
- [Langfuse 文档](https://langfuse.com/docs)

---

## 十三、License

MIT License

---

**项目维护者**：meisijiya
**项目地址**：git@github.com:meisijiya/mylangchain4j-skills.git
**版本**：v1.0（2026-06-04）
**最后更新**：2026-06-04
