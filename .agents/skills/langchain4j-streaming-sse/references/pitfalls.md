# 常见错误

## 🎯 目标

列举 Langchain4j 流式 SSE 实现中的 10 大常见错误与解决方案。

---

## ❌ 错误 1：漏 langchain4j-reactor 依赖

### 问题描述

缺少 `langchain4j-reactor` 依赖，导致无法使用 Reactor 集成。

### 错误现象

```
java.lang.ClassNotFoundException: dev.langchain4j.model.chat.StreamingChatLanguageModel
```

### 解决方案

```xml
<!-- ✅ 正确：添加 reactor 依赖 -->
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-reactor</artifactId>
    <version>1.15.1</version>
</dependency>
```

---

## ❌ 错误 2：客户端断开不取消 LLM

### 问题描述

客户端断开连接后，LLM 继续生成响应，造成资源浪费。

### 错误现象

- 服务器资源持续占用
- LLM API 调用费用增加
- 线程池耗尽

### 解决方案

```java
/**
 * ✅ 正确：添加 doOnCancel 处理
 * 参考子 skill 8：concurrency-safety
 */
return stream.doOnCancel(() -> {
    log.info("客户端断开，取消 LLM 调用");
    // 执行清理逻辑
});
```

---

## ❌ 错误 3：无心跳（长连接超时）

### 问题描述

SSE 长连接没有心跳机制，导致 Nginx/负载均衡器超时断开。

### 错误现象

- 连接在 60 秒后断开
- 客户端收到错误
- 响应不完整

### 解决方案

```java
/**
 * ✅ 正确：添加心跳机制
 */
Flux<ServerSentEvent<String>> heartbeat = Flux.interval(Duration.ofSeconds(15))
    .map(seq -> ServerSentEvent.<String>builder()
        .id("heartbeat-" + seq)
        .event("heartbeat")
        .data("")
        .build());

return Flux.merge(dataStream, heartbeat);
```

---

## ❌ 错误 4：流式与同步混用

### 问题描述

在同一 Controller 中混合使用同步和流式响应，导致行为不一致。

### 错误现象

- 同步端点正常，流式端点无响应
- 响应格式混乱
- 客户端解析错误

### 解决方案

```java
// ✅ 正确：同步和流式分开定义

/**
 * 同步端点
 */
@GetMapping(value = "/sync", produces = MediaType.APPLICATION_JSON_VALUE)
public String sync(@RequestParam String message) {
    return chatModel.chat(message);
}

/**
 * 流式端点
 */
@GetMapping(value = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<ServerSentEvent<String>> stream(@RequestParam String message) {
    // ... 流式实现
}
```

---

## ❌ 错误 5：Flux 未指定背压策略

### 问题描述

`Flux.create` 未指定背压策略，导致内存溢出或数据丢失。

### 错误现象

- 内存持续增长
- OutOfMemoryError
- 元素丢失

### 解决方案

```java
// ✅ 正确：指定背压策略
Flux.create(sink -> {
    // ... 流式处理
}, FluxSink.OverflowStrategy.BUFFER);  // 指定背压策略

// 或者使用 onBackpressureBuffer
Flux.create(sink -> {
    // ... 流式处理
})
.onBackpressureBuffer(1000);  // 缓冲 1000 个元素
```

---

## ❌ 错误 6：Sink 回调未处理 onError

### 问题描述

`StreamingChatResponseHandler.onError` 未正确处理错误，导致流静默失败。

### 错误现象

- 响应中途停止
- 客户端无响应
- 错误日志缺失

### 解决方案

```java
/**
 * ✅ 正确：完整处理所有回调
 */
@Override
public void onError(Throwable error) {
    log.error("流式响应错误", error);
    sink.error(error);  // 必须调用 sink.error
}
```

---

## ❌ 错误 7：流式响应无超时

### 问题描述

流式响应没有设置超时，可能导致无限等待。

### 错误现象

- 连接永远不关闭
- 资源泄漏
- 客户端超时

### 解决方案

```java
/**
 * ✅ 正确：添加超时处理
 */
return stream.timeout(Duration.ofSeconds(60))
    .onErrorResume(e -> {
        return Flux.just(ServerSentEvent.<String>builder()
            .data("[错误] 请求超时")
            .build());
    });
```

---

## ❌ 错误 8：onCompleteResponse 未调用 sink.complete()

### 问题描述

`onCompleteResponse` 未调用 `sink.complete()`，导致流永远不结束。

### 错误现象

- SSE 连接不关闭
- 客户端一直等待
- 资源泄漏

### 解决方案

```java
/**
 * ✅ 正确：完成时调用 sink.complete()
 */
@Override
public void onCompleteResponse(ChatResponse response) {
    log.info("流式响应完成");
    sink.complete();  // 必须调用！
}
```

---

## ❌ 错误 9：流式 Controller 误用 produces="application/json"

### 问题描述

流式端点错误地使用 `application/json` 媒体类型，导致响应格式错误。

### 错误现象

- 客户端收到 JSON 数组而非 SSE 流
- 响应格式混乱
- 解析错误

### 解决方案

```java
// ❌ 错误
@GetMapping(value = "/stream", produces = MediaType.APPLICATION_JSON_VALUE)

// ✅ 正确：使用 TEXT_EVENT_STREAM_VALUE
@GetMapping(value = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
```

---

## ❌ 错误 10：SSE 在 Nginx 反向代理后断流

### 问题描述

SSE 响应在 Nginx 反向代理后被截断或延迟。

### 错误现象

- 响应不完整
- 延迟增加
- 连接超时

### 解决方案

```nginx
# ✅ Nginx 配置优化
server {
    location /chat/stream {
        # 代理缓冲设置
        proxy_buffering off;
        proxy_cache off;
        
        # 超时设置
        proxy_read_timeout 300s;
        proxy_send_timeout 300s;
        
        # SSE 特定头
        proxy_set_header Connection '';
        proxy_http_version 1.1;
        chunked_transfer_encoding off;
        
        # 禁用 gzip（SSE 已压缩）
        gzip off;
    }
}
```

---

## 📋 检查清单

实现流式 SSE 时，请确认：

- [ ] 已添加 `langchain4j-reactor` 依赖
- [ ] 客户端断开时有 `doOnCancel` 处理
- [ ] 实现了心跳机制（每 15-30 秒）
- [ ] 同步和流式端点分开定义
- [ ] Flux 指定了背压策略
- [ ] `onError` 回调正确处理错误
- [ ] 设置了合理的超时时间
- [ ] `onCompleteResponse` 调用了 `sink.complete()`
- [ ] 流式端点使用 `TEXT_EVENT_STREAM_VALUE`
- [ ] Nginx 配置了正确的 SSE 代理参数

---

## 🔗 相关资源

- [SSE 规范](https://html.spec.whatwg.org/multipage/server-sent-events.html)
- [Nginx SSE 配置](https://www.nginx.com/blog/sse-delivery-nginx-streaming-http/)
- [Spring WebFlux SSE](https://docs.spring.io/spring-framework/reference/web/webflux-webflux-codecs.html)
