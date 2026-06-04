# 高阶进阶

## 🎯 目标

深入讲解 Langchain4j 流式输出的 8 大核心主题。

---

## 主题 1：StreamingChatLanguageModel

### 与 ChatModel 的区别

| 特性 | ChatModel | StreamingChatLanguageModel |
|:---|:---|:---|
| 返回方式 | 同步返回完整响应 | 逐 token 流式返回 |
| 响应时间 | 等待完整生成 | 即时开始返回 |
| 内存占用 | 高（存储完整响应） | 低（逐 token 处理） |
| 适用场景 | 短文本、快速响应 | 长文本、实时交互 |

### OpenAiStreamingChatModel 构造

```java
/**
 * 创建 OpenAI 流式聊天模型
 * 支持自定义配置参数
 */
StreamingChatLanguageModel model = OpenAiStreamingChatModel.builder()
    .apiKey(System.getenv("OPENAI_API_KEY"))
    .modelName("gpt-4")
    .temperature(0.7)
    .maxTokens(2000)
    .timeout(Duration.ofSeconds(60))
    .logRequests(true)
    .logResponses(true)
    .build();
```

### 自定义 Executor

```java
/**
 * 自定义线程池用于流式处理
 * 避免阻塞主线程
 */
ThreadPoolExecutor executor = new ThreadPoolExecutor(
    10,                     // 核心线数
    50,                     // 最大线程数
    60L, TimeUnit.SECONDS,  // 空闲超时
    new LinkedBlockingQueue<>(1000),  // 任务队列
    new ThreadPoolExecutor.CallerRunsPolicy()  // 拒绝策略
);

StreamingChatLanguageModel model = OpenAiStreamingChatModel.builder()
    .apiKey(apiKey)
    .modelName("gpt-4")
    .executor(executor)  // 自定义执行器
    .build();
```

---

## 主题 2：TokenStream

### 核心回调方法

```java
/**
 * TokenStream 流式响应处理器
 * 处理逐 token 响应和完成事件
 */
TokenStream tokenStream = model.chat("Hello");

tokenStream
    /**
     * 收到部分响应时调用
     * @param token 当前 token 文本
     */
    .onPartialResponse(token -> {
        System.out.print(token);
    })
    /**
     * 响应完成时调用
     * @param chatResponse 完整响应对象
     */
    .onCompleteResponse(chatResponse -> {
        System.out.println("\n[完成]");
    })
    /**
     * 发生错误时调用
     * @param error 异常信息
     */
    .onError(error -> {
        System.err.println("错误: " + error.getMessage());
    })
    /**
     * 启动流式处理（必须调用！）
     */
    .start();
```

### 与 Sinks.Many 桥接

```java
/**
 * 将 TokenStream 桥接到 Reactor Sinks.Many
 * 实现响应式流处理
 */
public Flux<String> streamWithSink(String message) {
    Sinks.Many<String> sink = Sinks.many().multicast().onBackpressureBuffer();
    
    model.chat(message, new StreamingChatResponseHandler() {
        /**
         * 收到 token 时推送到 sink
         */
        @Override
        public void onPartialResponse(String token) {
            sink.tryEmitNext(token);
        }
        
        /**
         * 完成时关闭 sink
         */
        @Override
        public void onCompleteResponse(ChatResponse response) {
            sink.tryEmitComplete();
        }
        
        /**
         * 错误时推送错误
         */
        @Override
        public void onError(Throwable error) {
            sink.tryEmitError(error);
        }
    });
    
    return sink.asFlux();
}
```

---

## 主题 3：langchain4j-reactor 集成

### 依赖说明

```xml
<!-- 必须添加此依赖才能使用 Reactor 集成 -->
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-reactor</artifactId>
    <version>1.15.1</version>
</dependency>
```

### Flux / Mono 桥接

```java
/**
 * 使用 Reactor 流式处理
 * 返回 Flux<String> 逐 token 响应
 */
public Flux<String> streamWithReactor(String message) {
    return Flux.create(sink -> {
        model.chat(message, new StreamingChatResponseHandler() {
            @Override
            public void onPartialResponse(String token) {
                sink.next(token);
            }
            
            @Override
            public void onCompleteResponse(ChatResponse response) {
                sink.complete();
            }
            
            @Override
            public void onError(Throwable error) {
                sink.error(error);
            }
        });
    });
}

/**
 * 单次调用返回 Mono
 */
public Mono<String> singleCall(String message) {
    return Mono.fromCallable(() -> model.chat(message));
}
```

### 背压策略

```java
/**
 * 带背压策略的 Flux
 * 处理生产者消费者速率不匹配
 */
public Flux<String> streamWithBackpressure(String message) {
    return Flux.create(sink -> {
        model.chat(message, new StreamingChatResponseHandler() {
            @Override
            public void onPartialResponse(String token) {
                // 检查背压
                if (sink.isCancelled()) {
                    return;
                }
                sink.next(token);
            }
            
            @Override
            public void onCompleteResponse(ChatResponse response) {
                sink.complete();
            }
            
            @Override
            public void onError(Throwable error) {
                sink.error(error);
            }
        });
    }, FluxSink.OverflowStrategy.BUFFER);  // 背压策略：缓冲
}
```

---

## 主题 4：SSE 完整实现

### MediaType.TEXT_EVENT_STREAM_VALUE

```java
/**
 * SSE 端点配置
 * 必须指定 TEXT_EVENT_STREAM_VALUE 媒体类型
 */
@GetMapping(value = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<ServerSentEvent<String>> stream() {
    // ...
}
```

### ServerSentEvent 构造

```java
/**
 * 构造 SSE 事件
 * 支持 data、id、event、retry 等字段
 */
ServerSentEvent<String> event = ServerSentEvent.<String>builder()
    .id(UUID.randomUUID().toString())      // 事件 ID
    .event("message")                       // 事件类型
    .data(token)                           // 数据内容
    .reconnectTime(Duration.ofSeconds(30))  // 重连时间
    .build();
```

### 心跳（keepalive）实现

```java
/**
 * 带心跳的 SSE 流
 * 防止长连接超时断开
 */
@GetMapping(value = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<ServerSentEvent<String>> streamWithHeartbeat(@RequestParam String message) {
    Flux<ServerSentEvent<String>> dataStream = Flux.create(sink -> {
        streamingModel.chat(message, new StreamingChatResponseHandler() {
            @Override
            public void onPartialResponse(String token) {
                sink.next(ServerSentEvent.<String>builder()
                    .data(token)
                    .build());
            }
            
            @Override
            public void onCompleteResponse(ChatResponse response) {
                sink.complete();
            }
            
            @Override
            public void onError(Throwable error) {
                sink.error(error);
            }
        });
    });
    
    // 心跳流：每 15 秒发送一次
    Flux<ServerSentEvent<String>> heartbeat = Flux.interval(Duration.ofSeconds(15))
        .map(seq -> ServerSentEvent.<String>builder()
            .id("heartbeat-" + seq)
            .event("heartbeat")
            .data("")
            .build());
    
    // 合并数据流和心跳流
    return Flux.merge(dataStream, heartbeat);
}
```

### 客户端断开处理（doOnCancel）

```java
/**
 * 客户端断开时取消 LLM 调用
 * 避免资源浪费（参考子 skill 8：concurrency-safety）
 */
@GetMapping(value = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<ServerSentEvent<String>> streamWithCancel(@RequestParam String message) {
    AtomicReference<StreamingChatResponseHandler> handlerRef = new AtomicReference<>();
    
    Flux<ServerSentEvent<String>> stream = Flux.create(sink -> {
        StreamingChatResponseHandler handler = new StreamingChatResponseHandler() {
            @Override
            public void onPartialResponse(String token) {
                sink.next(ServerSentEvent.<String>builder()
                    .data(token)
                    .build());
            }
            
            @Override
            public void onCompleteResponse(ChatResponse response) {
                sink.complete();
            }
            
            @Override
            public void onError(Throwable error) {
                sink.error(error);
            }
        };
        handlerRef.set(handler);
        streamingModel.chat(message, handler);
    });
    
    return stream.doOnCancel(() -> {
        // 客户端断开时的清理逻辑
        log.info("客户端断开，清理资源");
        // 注意：langchain4j 1.15.1 尚未提供直接取消 TokenStream 的 API
        // 实际项目中可能需要自行实现取消机制
    });
}
```

### 错误处理与降级

```java
/**
 * 带错误处理的 SSE 流
 * 实现降级策略
 */
@GetMapping(value = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<ServerSentEvent<String>> streamWithErrorHandling(@RequestParam String message) {
    return Flux.create(sink -> {
        streamingModel.chat(message, new StreamingChatResponseHandler() {
            @Override
            public void onPartialResponse(String token) {
                sink.next(ServerSentEvent.<String>builder()
                    .data(token)
                    .build());
            }
            
            @Override
            public void onCompleteResponse(ChatResponse response) {
                sink.complete();
            }
            
            @Override
            public void onError(Throwable error) {
                // 错误降级：返回友好提示
                sink.next(ServerSentEvent.<String>builder()
                    .data("[错误] 服务暂时不可用，请稍后重试")
                    .build());
                sink.complete();
            }
        });
    })
    .timeout(Duration.ofSeconds(60))  // 超时处理
    .onErrorResume(e -> {
        // 全局错误处理
        return Flux.just(ServerSentEvent.<String>builder()
            .data("[错误] 请求超时")
            .build());
    });
}
```

---

## 主题 5：背压控制

### onBackpressureBuffer

```java
/**
 * 缓冲背压策略
 * 缓存所有未处理的元素，可能消耗大量内存
 */
Flux<ServerSentEvent<String>> stream = Flux.create(sink -> {
    // ... 流式处理
}, FluxSink.OverflowStrategy.BUFFER)
.onBackpressureBuffer(1000);  // 最大缓冲 1000 个元素
```

### onBackpressureDrop

```java
/**
 * 丢弃背压策略
 * 丢弃无法处理的元素
 */
Flux<ServerSentEvent<String>> stream = Flux.create(sink -> {
    // ... 流式处理
}, FluxSink.OverflowStrategy.DROP)
.onBackpressureDrop(dropped -> {
    log.warn("丢弃元素: {}", dropped);
});
```

### onBackpressureLatest

```java
/**
 * 最新背压策略
 * 只保留最新的元素
 */
Flux<ServerSentEvent<String>> stream = Flux.create(sink -> {
    // ... 流式处理
}, FluxSink.OverflowStrategy.LATEST)
.onBackpressureLatest();
```

### 与 LLM 速率匹配

```java
/**
 * 自适应背压策略
 * 根据 LLM 生成速率动态调整
 */
@GetMapping(value = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<ServerSentEvent<String>> streamWithAdaptiveBackpressure(@RequestParam String message) {
    return Flux.create(sink -> {
        // 启用日志监控
        log.info("开始流式响应，消息: {}", message);
        
        streamingModel.chat(message, new StreamingChatResponseHandler() {
            private long tokenCount = 0;
            
            @Override
            public void onPartialResponse(String token) {
                tokenCount++;
                if (tokenCount % 100 == 0) {
                    log.debug("已处理 {} 个 token", tokenCount);
                }
                sink.next(ServerSentEvent.<String>builder()
                    .data(token)
                    .build());
            }
            
            @Override
            public void onCompleteResponse(ChatResponse response) {
                log.info("流式响应完成，共 {} 个 token", tokenCount);
                sink.complete();
            }
            
            @Override
            public void onError(Throwable error) {
                log.error("流式响应错误", error);
                sink.error(error);
            }
        });
    }, FluxSink.OverflowStrategy.BUFFER)
    .onBackpressureBuffer(500, dropped -> {
        log.warn("背压丢弃: {}", dropped);
    })
    .limitRate(100);  // 限制每次请求最多 100 个元素
}
```

---

## 主题 6：客户端实现

### EventSource API

```javascript
/**
 * 使用 EventSource API 接收 SSE
 * 自动重连，简单易用
 */
function streamWithEventSource(message) {
    const eventSource = new EventSource(`/chat/stream?message=${encodeURIComponent(message)}`);
    const responseDiv = document.getElementById('response');
    responseDiv.innerHTML = '';
    
    eventSource.onmessage = function(event) {
        responseDiv.innerHTML += event.data;
    };
    
    eventSource.addEventListener('heartbeat', function(event) {
        // 处理心跳事件
        console.log('收到心跳');
    });
    
    eventSource.onerror = function(error) {
        console.error('SSE 错误:', error);
        eventSource.close();
    };
}
```

### fetch + reader（带 POST body）

```javascript
/**
 * 使用 fetch API 接收 SSE
 * 支持 POST 请求和自定义 headers
 */
async function streamWithFetch(message) {
    const responseDiv = document.getElementById('response');
    responseDiv.innerHTML = '';
    
    try {
        const response = await fetch('/chat/stream', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json'
            },
            body: JSON.stringify({ message: message })
        });
        
        const reader = response.body.getReader();
        const decoder = new TextDecoder();
        
        while (true) {
            const { done, value } = await reader.read();
            if (done) break;
            
            const text = decoder.decode(value);
            // 解析 SSE 格式
            const lines = text.split('\n');
            for (const line of lines) {
                if (line.startsWith('data:')) {
                    const data = line.slice(5).trim();
                    if (data) {
                        responseDiv.innerHTML += data;
                    }
                }
            }
        }
    } catch (error) {
        console.error('流式响应错误:', error);
    }
}
```

---

## 主题 7：AI Service 流式接口

### @AiService + TokenStream 返回类型

```java
/**
 * 使用 @AiService 注解定义流式接口
 * 自动实现流式响应
 */
@AiService
public interface StreamingAssistant {
    
    /**
     * 流式聊天接口
     * @param message 用户消息
     * @return TokenStream 流式响应
     */
    TokenStream chat(String message);
}

// 使用示例
@RestController
public class AiServiceController {
    
    private final StreamingAssistant assistant;
    
    /**
     * 构造函数注入
     */
    public AiServiceController(StreamingAssistant assistant) {
        this.assistant = assistant;
    }
    
    /**
     * 流式聊天端点
     */
    @GetMapping(value = "/ai/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public Flux<ServerSentEvent<String>> stream(@RequestParam String message) {
        return Flux.create(sink -> {
            TokenStream tokenStream = assistant.chat(message);
            tokenStream
                .onPartialResponse(token -> {
                    sink.next(ServerSentEvent.<String>builder()
                        .data(token)
                        .build());
                })
                .onCompleteResponse(response -> sink.complete())
                .onError(sink::error)
                .start();
        });
    }
}
```

### 不用 @AiService（builder 模式）

```java
/**
 * 使用 Builder 模式创建 AI Service
 * 不需要 @AiService 注解
 */
StreamingAssistant assistant = AiServices.builder(StreamingAssistant.class)
    .chatLanguageModel(streamingModel)
    .build();

// 或者使用流式专用配置
StreamingAssistant assistant = AiServices.builder(StreamingAssistant.class)
    .streamingChatLanguageModel(streamingModel)
    .build();
```

---

## 主题 8：与并发安全（子 skill 8）的引用

### 客户端断开不取消 LLM = 资源浪费

```java
/**
 * ⚠️ 错误示例：客户端断开后 LLM 继续生成
 * 造成资源浪费（参考子 skill 8：concurrency-safety）
 */
@GetMapping(value = "/bad/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<ServerSentEvent<String>> badStream(@RequestParam String message) {
    return Flux.create(sink -> {
        streamingModel.chat(message, new StreamingChatResponseHandler() {
            @Override
            public void onPartialResponse(String token) {
                sink.next(ServerSentEvent.<String>builder()
                    .data(token)
                    .build());
            }
            
            @Override
            public void onCompleteResponse(ChatResponse response) {
                sink.complete();
            }
            
            @Override
            public void onError(Throwable error) {
                sink.error(error);
            }
        });
    });
    // ❌ 没有 doOnCancel 处理！
}
```

### 完整的 doOnCancel 链

```java
/**
 * ✅ 正确示例：客户端断开时取消 LLM 调用
 * 实现完整的资源清理链（参考子 skill 8：concurrency-safety）
 */
@GetMapping(value = "/good/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<ServerSentEvent<String>> goodStream(@RequestParam String message) {
    AtomicBoolean cancelled = new AtomicBoolean(false);
    AtomicReference<StreamingChatResponseHandler> handlerRef = new AtomicReference<>();
    
    Flux<ServerSentEvent<String>> stream = Flux.create(sink -> {
        StreamingChatResponseHandler handler = new StreamingChatResponseHandler() {
            @Override
            public void onPartialResponse(String token) {
                if (!cancelled.get()) {
                    sink.next(ServerSentEvent.<String>builder()
                        .data(token)
                        .build());
                }
            }
            
            @Override
            public void onCompleteResponse(ChatResponse response) {
                if (!cancelled.get()) {
                    sink.complete();
                }
            }
            
            @Override
            public void onError(Throwable error) {
                if (!cancelled.get()) {
                    sink.error(error);
                }
            }
        };
        handlerRef.set(handler);
        streamingModel.chat(message, handler);
    });
    
    return stream
        .doOnCancel(() -> {
            // 标记取消状态
            cancelled.set(true);
            log.info("客户端断开，取消 LLM 调用");
            
            // 执行清理逻辑
            cleanupResources();
        })
        .doOnTerminate(() -> {
            // 终止时清理
            log.info("流终止，执行清理");
        });
}

/**
 * 资源清理方法
 * 根据实际需求实现
 */
private void cleanupResources() {
    // 1. 取消 HTTP 请求（如果支持）
    // 2. 释放线程池资源
    // 3. 清理缓存
    // 4. 记录监控指标
}
```

---

## 📚 参考链接

- [langchain4j-reactor GitHub](https://github.com/langchain4j/langchain4j-reactor)
- [Reactor Core 文档](https://projectreactor.io/docs/core/release/reference/)
- [Spring WebFlux SSE](https://docs.spring.io/spring-framework/reference/web/webflux-webflux-codecs.html)
