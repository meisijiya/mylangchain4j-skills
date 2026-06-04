# LangChain4j API 选型决策树（完整版）

> 🎯 **使用方式**：当学员描述需求时，按本决策树逐层判断应该用哪个 API。
> 如果候选答案落在"严禁用"列 → 必须切换到"优先用"列。

---

## 决策树根节点：学员想要什么？

```
学员需求
  ↓
[决策点 1] 是否需要 LLM？
  ├─ 否 → 不适用本 skill
  └─ 是 → [决策点 2]
```

---

## 决策点 2：单轮 vs 多轮对话

```
[决策点 2] 是否需要保持对话上下文？
  ├─ 否（一次性问答）→ ✅ @AiService + String chat()
  │                       ❌ 严禁：手动维护 List<ChatMessage>
  └─ 是（多轮）→ [决策点 3]
```

---

## 决策点 3：多轮对话的隔离方式

```
[决策点 3] 怎么区分不同用户/会话？
  ├─ 单一用户（demo） → ✅ MessageWindowChatMemory.withMaxMessages(N)
  ├─ 多用户（按 userId） → ✅ @MemoryId + ChatMemoryProvider
  └─ 多用户 + 多设备 → ✅ @MemoryId + Redis ChatMemoryStore
                          ⚠️ 警惕：同 @MemoryId 不能并发
```

**决策依据**：
- 单用户单设备：内存级 ChatMemory 即可
- 多用户单设备：`@MemoryId` + 默认 `ChatMemoryProvider`
- 多用户多设备：**必须** Redis 持久化 + 评估是否需要 Per-Session 锁

---

## 决策点 4：是否需要工具调用？

```
[决策点 4] LLM 是否需要"动手"做某事？
  ├─ 否（纯文本生成）→ ✅ 直接用 AI Service
  └─ 是（查数据/调 API）→ [决策点 5]
```

---

## 决策点 5：工具实现方式

```
[决策点 5] 工具方法存在哪里？
  ├─ 现有 Service 方法 → ✅ 包装为 @Tool
  │                       ⚠️ Tool 类应只调用原子方法
  ├─ 全新功能 → ✅ 写一个 @Component 工具类
  ├─ 外部 API → ✅ 在 @Tool 方法内调 HTTP Client
  └─ 远程 MCP Server → ✅ langchain4j-mcp + ToolProvider
```

**Tool 写法优先级**：
1. `@Tool` 注解 + `@ToolParam` 描述（最常见）
2. Lambda 注入（快速原型）
3. `ToolProvider` 动态工具（多 MCP / 远程工具）

---

## 决策点 6：是否需要结构化输出？

```
[决策点 6] LLM 返回值类型？
  ├─ 纯文本（聊天）→ ✅ String chat()
  ├─ 结构化对象 → ✅ POJO 返回类型
  │                  ❌ 严禁：拿 String 后 ObjectMapper 解析
  └─ 流式输出 → ✅ TokenStream + Flux<ServerSentEvent>
                  ❌ 严禁：手写 collect(handler)
```

---

## 决策点 7：是否需要 RAG（检索增强）？

```
[决策点 7] 是否需要从外部知识库检索？
  ├─ 否（LLM 自身知识足够）→ 直接 chat
  └─ 是（企业文档/产品手册）→ [决策点 8]
```

---

## 决策点 8：RAG 实现方式

```
[决策点 8] 检索方式？
  ├─ 简单场景（< 1000 文档）→ ✅ Easy RAG
  │                            @AiService.contentRetriever(retriever)
  └─ 复杂场景（多源/混合检索）→ ✅ Advanced RAG
                                 QueryRouter + 多 ContentRetriever
```

**RAG 实现反模式**：
- ❌ SystemMessage 拼"请搜索知识库"
- ❌ `@Tool` 内手写向量检索后拼字符串
- ❌ 不分块整文档检索

---

## 决策点 9：是否需要多 Agent 协作？

```
[决策点 9] 任务复杂度？
  ├─ 单一任务（订单查询）→ 1 个 AI Service + N 个 @Tool
  ├─ 多任务（客服分诊）→ Subagent 模式
  │                       （多个 AI Service 互相调用）
  └─ 复杂工作流 → LangGraph4j 状态机
```

---

## 决策点 10：是否考虑高并发？

```
[决策点 10] 并发量级？
  ├─ < 100 QPS → 默认配置即可
  ├─ 100-1000 QPS → 启用虚拟线程 + Redis ChatMemoryStore
  └─ > 1000 QPS → 虚拟线程 + 限流 + 熔断 + 监控
```

**虚拟线程配置**：
```yaml
spring:
  threads:
    virtual:
      enabled: true  # ← 必须显式启用
```

---

## 决策点 11：是否集成到现有项目？

```
[决策点 11] 项目现状？
  ├─ 新项目 → 直接用 langchain4j-springboot-starter 全套
  └─ 老项目 → [决策点 12]
```

---

## 决策点 12：老项目嵌入模式

```
[决策点 12] 改动范围？
  ├─ 单 Controller 加 AI → ✅ 模式 A：单点嵌入
  ├─ 新建独立 agent 模块 → ✅ 模式 B：单模块嵌入（推荐）
  └─ 多个业务模块加 AI → ✅ 模式 C：多模块渐进
```

详见 `integration-guide.md`。

---

## 决策点 13：是否使用国内模型？

```
[决策点 13] 模型来源？
  ├─ OpenAI / Anthropic → 官方 starter
  ├─ DashScope（Qwen）→ langchain4j-open-ai-spring-boot-starter + 兼容 URL
  ├─ DeepSeek → langchain4j-open-ai-spring-boot-starter + DeepSeek URL
  └─ Ollama（本地）→ langchain4j-ollama-spring-boot-starter
```

**国内模型统一走 OpenAI 兼容模式**。

---

## 决策点 14：流式 vs 同步？

```
[决策点 14] 输出方式？
  ├─ 短文本（< 100 tokens）→ 同步 chat() 即可
  └─ 长文本 / 实时性要求 → ✅ TokenStream + SSE
                             必加 langchain4j-reactor 依赖
```

---

## 完整决策表（一图速查）

| 场景 | 优先方案 | 严禁方案 | 子 skill |
|------|---------|---------|---------|
| 单轮对话 | `@AiService` + `String chat()` | `ChatModel.chat(String)` | `ai-services` |
| 多轮对话（单设备） | `@MemoryId` + 默认 Provider | 手动 `List<ChatMessage>` | `memory-patterns` |
| 多轮对话（多设备） | `@MemoryId` + Redis Store | 共享 `InMemoryChatMemory` | `memory-patterns` + `concurrency-safety` |
| 工具调用（内部） | `@Tool` + `@ToolParam` | 手写 Function Calling JSON | `tools-and-mcp` |
| 工具调用（外部） | MCP Client + ToolProvider | 写一堆 if/else | `tools-and-mcp` |
| 结构化输出 | POJO 返回类型 | `ObjectMapper` 解析 | `ai-services` |
| RAG（简单） | `.contentRetriever(retriever)` | Prompt 拼"请搜索" | `rag` |
| RAG（复杂） | Advanced RAG | 单一 retriever 处理一切 | `rag` |
| 流式输出 | TokenStream + SSE | 手动 `collect` | `streaming-sse` |
| 多 Agent | Subagent + ToolProvider | if/else 路由 | `agents-advanced` |
| 复杂工作流 | LangGraph4j 状态机 | 业务代码硬编码 | `agents-advanced` |
| 高并发（< 100 QPS） | 默认配置 | 过度设计 | `concurrency-safety` |
| 高并发（100-1000 QPS） | 虚拟线程 + Redis | 共享 InMemoryChatMemory | `concurrency-safety` |
| 高并发（> 1000 QPS） | + 限流熔断监控 | 无任何防护 | `concurrency-safety` |
| 老项目集成 | 模式 A/B/C | 破坏性重构 | 主 skill `integration-guide.md` |
| 国内模型 | OpenAI 兼容模式 | 厂商私有 SDK | `springboot-setup` |

---

## 决策原则

1. **优先用声明式（接口 + 注解）**，降级到命令式（ChatModel）必须解释原因
2. **优先用框架抽象（ContentRetriever、ToolProvider）**，手写必须解释原因
3. **优先用类型安全（POJO 返回）**，字符串解析必须解释原因
4. **优先用 Spring Boot 自动配置**，手动 @Bean 必须解释原因
5. **优先考虑高并发安全**，单线程 demo 也要预留扩展空间

如果学员的方案落在"严禁"列，AI 必须**主动建议**改用"优先"列方案。
