---
name: langchain4j-streaming-sse
description: Use when implementing streaming chat responses in langchain4j 1.15.1 with StreamingChatLanguageModel, TokenStream, Flux<ServerSentEvent>, Spring WebFlux SSE endpoints, handling client disconnects via doOnCancel, configuring backpressure strategies, adding heartbeat keepalive to prevent timeout disconnections, integrating resilience4j retry for 429 rate limit, or exposing partial response streaming to browser clients via EventSource.
---

# LangChain4j 流式输出与 SSE 集成

> 🎯 **核心目标**：让 LLM 逐 token 输出，实现"打字机效果"实时推送到前端
> 🏷️ **版本基线**：langchain4j **1.15.1** + Spring Boot **3.5+** + Java **21+**
> 📦 **关键依赖**：`langchain4j` + `langchain4j-reactor`（**必加**）+ `spring-boot-starter-webflux`

---

## 一、为什么流式输出是"必备"能力？

### 1.1 对比：同步 vs 流式

| 维度 | 同步 | 流式 |
|------|------|------|
| **首 token 延迟** | 等 LLM 完整响应（2-10s） | 50-500ms |
| **用户体验** | 空白 → 整段出现 | 逐字出现（聊天感） |
| **超时风险** | 高（10s 容易超时） | 低 |
| **实现复杂度** | 低 | 中等 |
| **依赖** | `langchain4j` | `langchain4j` + `langchain4j-reactor` |

### 1.2 关键概念

| 概念 | 作用 |
|------|------|
| `StreamingChatLanguageModel` | 流式模型（vs `ChatLanguageModel`） |
| `TokenStream` | 框架的流式句柄（onPartialResponse / onComplete / onError） |
| `Flux<ServerSentEvent>` | WebFlux SSE 端点返回类型 |
| `langchain4j-reactor` | 桥接模块（**必加依赖**） |
| `doOnCancel` | 客户端断开回调（**必须**实现） |

---

## 二、渐进式三段式

### 第一段：极简骨架（5 分钟上手）

📂 详见 `references/skeleton.md`

**3 步启用**：
1. 加依赖：`langchain4j-reactor`
2. 注入 `StreamingChatLanguageModel` Bean
3. Controller 返回 `Flux<ServerSentEvent<String>>`

### 第二段：高阶进阶

📂 详见 `references/advanced.md`

涵盖：
- StreamingChatLanguageModel 注入
- TokenStream 详解
- WebFlux SSE 完整实现
- 背压控制（onBackpressureBuffer / Drop / Latest）
- 心跳 keepalive
- 客户端断开处理（doOnCancel）
- 错误处理 + 降级
- AI Service 流式接口
- 浏览器 EventSource 客户端

### 第三段：常见错误与修复

📂 详见 `references/pitfalls.md`

10 大常见错误，详见 references。

---

## 三、最小可运行示例（10 行）

```java
@GetMapping(value = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<ServerSentEvent<String>> stream(@RequestParam String message) {
    return Flux.create(sink -> {
        streamingModel.chat(message, new StreamingChatResponseHandler() {
            @Override public void onPartialResponse(String token) {
                sink.next(ServerSentEvent.<String>builder().data(token).build());
            }
            @Override public void onCompleteResponse(ChatResponse r) {
                sink.complete();
            }
            @Override public void onError(Throwable e) {
                sink.error(e);
            }
        });
    });
}
```

---

## 四、关键提醒（4 条必读）

1. ⚠️ **必须添加 `langchain4j-reactor` 依赖**，否则 Flux 报 NoClassDefFoundError
2. ⚠️ **客户端断开必须取消 LLM 调用**（用 `doOnCancel`），否则浪费 Token
3. ⚠️ **长连接必须实现心跳**（SSE keepalive），否则 Nginx / 代理超时断开
4. ⚠️ **Flux 必须指定背压策略**，避免 OOM

---

## 五、与子 skill 8（concurrency-safety）的强引用

流式输出的**中断处理**是高并发安全的核心场景之一：

```java
return streamingModel.stream(message)
    .doOnCancel(() -> {
        // 客户端断开 → 取消 LLM 调用
        log.warn("客户端断开，取消 LLM 调用");
        // 实际取消：streamingModel.cancel(streamId);
    })
    .timeout(Duration.ofSeconds(30))  // 超时降级
    .onErrorResume(e -> Flux.just("服务繁忙，请稍后重试"));
```

**不实现 doOnCancel = Token 浪费 + 连接池泄漏**。详见子 skill 8。

---

## 六、与其他子 skill 的关系

```
ai-services（地基）── AI Service 接口
    ↓
本 skill (streaming-sse) ── 流式返回
    ↓
    ├── concurrency-safety：流式中断处理
    ├── memory-patterns：流式多轮对话（@MemoryId）
    └── tools-and-mcp：流式 + 工具调用
```

---

## 七、必读引用

- 📂 [极简骨架](./references/skeleton.md)
- 📂 [高阶进阶](./references/advanced.md)
- 📂 [常见错误](./references/pitfalls.md)
- 📂 [子 skill 8：并发安全](../langchain4j-concurrency-safety/SKILL.md)
- 📂 [主 skill 反模式黑名单 - 依赖配置](../langchain4j-springboot-master/references/anti-patterns.md#类别-3依赖与配置层级反模式绝对禁止)

---

**接下来阅读顺序**：
1. 加依赖 + 跑通 `skeleton.md`
2. 接入 doOnCancel 中断处理
3. 加上心跳 keepalive
4. 压测 1000 并发，读 `langchain4j-concurrency-safety`
