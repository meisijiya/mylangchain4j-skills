# 高阶进阶

## 主题 1：@Tool 注解详解

### description 参数
让 LLM 知道何时调用此工具。

```java
@Tool(value = "搜索知识库", name = "searchKnowledge")
String search(@ToolParam(value = "搜索关键词", required = true) String query) {
    return knowledgeBase.search(query);
}
```

### @ToolParam 详细描述
```java
@Tool("计算")
double calculate(
    @ToolParam(value = "第一个数", required = true) double a,
    @ToolParam(value = "第二个数", required = true) double b,
    @ToolParam(value = "运算符", required = false, defaultValue = "+") String op
) {
    return switch (op) {
        case "-" -> a - b;
        case "*" -> a * b;
        case "/" -> b != 0 ? a / b : 0;
        default -> a + b;
    };
}
```

### 必传参数 vs 可选参数
```java
@Tool("创建订单")
Order createOrder(
    @ToolParam("商品ID") String productId,      // 必传
    @ToolParam(value = "数量", required = false) Integer qty,  // 可选
    @ToolParam(value = "备注", required = false) String note   // 可选
) {
    return orderService.create(productId, qty != null ? qty : 1, note);
}
```

### 复杂参数（POJO、List、Map）
```java
@Tool("批量创建用户")
String batchCreate(@ToolParam("用户列表") List<UserDTO> users) {
    users.forEach(userService::create);
    return "Created " + users.size() + " users";
}
```

### 返回值类型
```java
@Tool("获取用户详情")
UserDTO getUser(@ToolParam("用户ID") String userId) {
    return userService.findById(userId);
}

@Tool("发送通知")
void sendNotification(@ToolParam("消息") String message) {
    notificationService.send(message);
}
```

---

## 主题 2：工具注册方式

### Class 实例
```java
AiServices.builder(Assistant.class)
    .tools(new MyTools())
    .build();
```

### Lambda
```java
AiServices.builder(Assistant.class)
    .tools("search", query -> searchService.search(query))
    .build();
```

### Spring @Component + 自动注入
```java
@Component
@RequiredArgsConstructor
class WeatherTools {
    private final WeatherService weatherService;

    @Tool("获取天气")
    String getWeather(@ToolParam("城市") String city) {
        return weatherService.getWeather(city);
    }
}

// 自动注入
@Bean
Assistant assistant(ChatLanguageModel model, WeatherTools weatherTools) {
    return AiServices.builder(Assistant.class)
        .chatLanguageModel(model)
        .tools(weatherTools)
        .build();
}
```

### 多个工具类组合
```java
AiServices.builder(Assistant.class)
    .tools(new WeatherTools(), new CalculatorTools(), new SearchTools())
    .build();
```

### ToolProvider 动态工具
```java
ToolProvider toolProvider = (toolProviderRequest) -> {
    if (toolProviderRequest.userMessage().singleText().contains("天气")) {
        ToolSpecification spec = ToolSpecification.builder()
            .name("getWeather")
            .description("获取天气")
            .addParameter("city", type("string"))
            .build();
        return ToolProviderResult.builder()
            .add(spec, (toolExecutionRequest, memoryId) -> 
                "Sunny in " + toolExecutionRequest.arguments())
            .build();
    }
    return null;
};

AiServices.builder(Assistant.class)
    .toolProvider(toolProvider)
    .build();
```

---

## 主题 3：错误处理

### 工具返回 null / 抛异常
```java
@Tool("查询用户")
String queryUser(@ToolParam("用户ID") String userId) {
    User user = userService.findById(userId);
    if (user == null) {
        return "错误：用户不存在";  // ✅ 返回错误字符串
    }
    return user.getName();
}
```

### 返回错误字符串 vs 抛 ToolExecutionException
```java
@Tool("转账")
String transfer(@ToolParam("金额") double amount) {
    if (amount <= 0) {
        return "错误：金额必须大于0";  // ✅ 让 LLM 知道并调整
    }
    try {
        transferService.transfer(amount);
        return "转账成功";
    } catch (Exception e) {
        return "错误：" + e.getMessage();  // ✅ 返回错误信息
    }
}
```

### 重试机制
```java
@Tool("调用外部API")
String callExternalApi(@ToolParam("URL") String url) {
    int maxRetries = 3;
    for (int i = 0; i < maxRetries; i++) {
        try {
            return httpClient.get(url);
        } catch (Exception e) {
            if (i == maxRetries - 1) {
                return "错误：重试" + maxRetries + "次后仍失败";
            }
        }
    }
    return "错误：未知错误";
}
```

### 降级响应
```java
@Tool("获取推荐")
String getRecommendations(@ToolParam("用户ID") String userId) {
    try {
        return recommendationEngine.getRecommendations(userId);
    } catch (Exception e) {
        // 降级：返回热门推荐
        return recommendationService.getPopular();
    }
}
```

---

## 主题 4：MCP 集成

### 两种传输方式
- **stdio**：本地子进程通信（适合本地 MCP 服务器）
- **HTTP+SSE**：远程服务器通信（适合云端 MCP 服务）

### StdioMcpTransport 用法
```java
McpTransport transport = new StdioMcpTransport.Builder()
    .command(List.of("docker", "run", "-i", "mcp/github"))
    .logEvents(true)
    .build();

McpClient mcpClient = new DefaultMcpClient.Builder()
    .transport(transport)
    .build();
```

### HttpMcpTransport 用法
```java
McpTransport transport = new HttpMcpTransport.Builder()
    .url("http://localhost:8080/mcp")
    .logEvents(true)
    .build();

McpClient mcpClient = new DefaultMcpClient.Builder()
    .transport(transport)
    .build();
```

### McpToolProvider
```java
ToolProvider toolProvider = McpToolProvider.builder()
    .mcpClients(List.of(mcpClient))
    .build();

AiServices.builder(Assistant.class)
    .chatLanguageModel(model)
    .toolProvider(toolProvider)
    .build();
```

### MCP 工具自动注册为 @Tool
```java
// MCP 工具自动转换为 ToolSpecification
// LLM 调用时自动通过 McpToolExecutor 执行
// 无需手动转换
```

### 多个 MCP Client 组合
```java
McpClient githubClient = new DefaultMcpClient.Builder()
    .transport(githubTransport)
    .build();

McpClient filesystemClient = new DefaultMcpClient.Builder()
    .transport(fsTransport)
    .build();

ToolProvider toolProvider = McpToolProvider.builder()
    .mcpClients(List.of(githubClient, filesystemClient))
    .failIfOneServerFails(false)  // 容错：一个失败不影响其他
    .build();
```

### 工具过滤
```java
ToolProvider toolProvider = McpToolProvider.builder()
    .mcpClients(mcpClient)
    .filterToolNames("get_issue", "list_issues")  // 只保留指定工具
    .build();
```

---

## 主题 5：并发安全工具

### 工具方法在虚拟线程上的执行
```java
@Component
class SafeTools {
    private final AtomicLong counter = new AtomicLong(0);

    @Tool("计数器")
    long increment() {
        // ✅ AtomicLong 线程安全
        return counter.incrementAndGet();
    }
}
```

### 避免 synchronized 改用 ReentrantLock
```java
@Component
class SafeTools {
    private final ReentrantLock lock = new ReentrantLock();
    private List<String> buffer = new ArrayList<>();

    @Tool("添加到缓冲区")
    String addToBuffer(@ToolParam("数据") String data) {
        lock.lock();
        try {
            buffer.add(data);
            return "已添加";
        } finally {
            lock.unlock();
        }
    }
}
```

### 工具中的 HTTP 调用最佳实践
```java
@Component
class HttpTools {
    private final HttpClient client = HttpClient.newBuilder()
        .connectTimeout(Duration.ofSeconds(5))
        .build();

    @Tool("调用外部API")
    String callApi(@ToolParam("URL") String url) {
        try {
            HttpRequest request = HttpRequest.newBuilder()
                .uri(URI.create(url))
                .timeout(Duration.ofSeconds(10))
                .build();
            return client.send(request, HttpResponse.BodyHandlers.ofString())
                .body();
        } catch (Exception e) {
            return "错误：HTTP调用失败 - " + e.getMessage();
        }
    }
}
```

### 工具调用超时
```java
ToolProvider toolProvider = McpToolProvider.builder()
    .mcpClients(mcpClient)
    .timeout(Duration.ofSeconds(30))
    .build();
```
