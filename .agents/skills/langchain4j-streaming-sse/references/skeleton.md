# 最小可运行骨架

## 🎯 目标

提供完整可运行的 SSE 流式聊天端点，5 分钟内跑通。

## 📦 依赖配置

```xml
<!-- pom.xml -->
<dependencies>
    <!-- langchain4j 核心 -->
    <dependency>
        <groupId>dev.langchain4j</groupId>
        <artifactId>langchain4j-core</artifactId>
        <version>1.15.1</version>
    </dependency>
    
    <!-- OpenAI 流式实现 -->
    <dependency>
        <groupId>dev.langchain4j</groupId>
        <artifactId>langchain4j-open-ai</artifactId>
        <version>1.15.1</version>
    </dependency>
    
    <!-- Reactor 支持（必须！） -->
    <dependency>
        <groupId>dev.langchain4j</groupId>
        <artifactId>langchain4j-reactor</artifactId>
        <version>1.15.1</version>
    </dependency>
    
    <!-- Spring WebFlux -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-webflux</artifactId>
    </dependency>
</dependencies>
```

## 🔧 完整代码示例

### 1. 流式模型配置

```java
/**
 * Langchain4j 流式模型配置
 * 创建 OpenAiStreamingChatModel 实例
 */
@Configuration
public class StreamingModelConfig {
    
    /**
     * 创建流式聊天模型
     * @return StreamingChatLanguageModel 流式模型实例
     */
    @Bean
    public StreamingChatLanguageModel streamingChatModel() {
        return OpenAiStreamingChatModel.builder()
            .apiKey(System.getenv("OPENAI_API_KEY"))
            .modelName("gpt-4")
            .temperature(0.7)
            .logRequests(true)
            .logResponses(true)
            .build();
    }
}
```

### 2. SSE 流式控制器

```java
/**
 * SSE 流式聊天控制器
 * 提供 Server-Sent Events 流式响应
 */
@RestController
@RequestMapping("/chat")
public class StreamingChatController {
    
    private final StreamingChatLanguageModel streamingModel;
    
    /**
     * 构造函数注入流式模型
     * @param streamingModel 流式聊天模型
     */
    public StreamingChatController(StreamingChatLanguageModel streamingModel) {
        this.streamingModel = streamingModel;
    }
    
    /**
     * 流式聊天端点
     * @param message 用户消息
     * @return Flux<ServerSentEvent<String>> SSE 流式响应
     */
    @GetMapping(value = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public Flux<ServerSentEvent<String>> stream(@RequestParam String message) {
        return Flux.create(sink -> {
            streamingModel.chat(message, new StreamingChatResponseHandler() {
                
                /**
                 * 收到部分响应时调用
                 * @param token 当前 token
                 */
                @Override
                public void onPartialResponse(String token) {
                    sink.next(ServerSentEvent.<String>builder()
                        .data(token)
                        .build());
                }
                
                /**
                 * 响应完成时调用
                 * @param chatResponse 完整响应
                 */
                @Override
                public void onCompleteResponse(ChatResponse chatResponse) {
                    sink.complete();
                }
                
                /**
                 * 发生错误时调用
                 * @param error 异常信息
                 */
                @Override
                public void onError(Throwable error) {
                    sink.error(error);
                }
            });
        });
    }
}
```

### 3. 客户端 HTML

```html
<!DOCTYPE html>
<html>
<head>
    <title>SSE 流式聊天</title>
</head>
<body>
    <h1>Langchain4j SSE 流式聊天</h1>
    <input type="text" id="message" placeholder="输入消息...">
    <button onclick="sendMessage()">发送</button>
    <div id="response"></div>

    <script>
        /**
         * 发送消息并接收 SSE 流式响应
         */
        function sendMessage() {
            const message = document.getElementById('message').value;
            const responseDiv = document.getElementById('response');
            responseDiv.innerHTML = '';
            
            const eventSource = new EventSource(`/chat/stream?message=${encodeURIComponent(message)}`);
            
            eventSource.onmessage = function(event) {
                responseDiv.innerHTML += event.data;
            };
            
            eventSource.onerror = function() {
                eventSource.close();
            };
        }
    </script>
</body>
</html>
```

## 🚀 运行验证

```bash
# 1. 设置环境变量
export OPENAI_API_KEY="your-api-key"

# 2. 启动应用
mvn spring-boot:run

# 3. 测试流式响应
curl -N "http://localhost:8080/chat/stream?message=Hello"
```

## ✅ 预期输出

```
data:Hello

data: 

data:How

data: 

data:can

data: 

data:I

data: 

data:help

data: 

data:you

data:?
```

## ⚠️ 关键点

1. **`produces = MediaType.TEXT_EVENT_STREAM_VALUE`** - 必须指定 SSE 媒体类型
2. **`Flux.create`** - 桥接回调式 API 到响应式流
3. **`StreamingChatResponseHandler`** - langchain4j 流式回调接口
4. **`ServerSentEvent.builder().data(token)`** - 构造 SSE 事件

## 🔗 下一步

- [高阶进阶](advanced.md) - 背压/心跳/取消/完整实现
- [常见错误](pitfalls.md) - 10 大坑点与解决方案
