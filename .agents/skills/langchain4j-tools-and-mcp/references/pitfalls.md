# 10 大常见错误

## 1. @ToolParam 缺失描述

❌ **反例**
```java
@Tool("计算")
double calculate(double a, double b) {  // LLM 不知道参数含义
    return a + b;
}
```

✅ **正例**
```java
@Tool("计算两数之和")
double calculate(
    @ToolParam(value = "第一个数", required = true) double a,
    @ToolParam(value = "第二个数", required = true) double b
) {
    return a + b;
}
```

**原因**：LLM 需要参数描述来正确填充工具调用参数。

---

## 2. 工具返回 null（应返回错误字符串）

❌ **反例**
```java
@Tool("查询用户")
String queryUser(@ToolParam("用户ID") String userId) {
    User user = userService.findById(userId);
    if (user == null) {
        return null;  // LLM 看到 null，无法理解
    }
    return user.getName();
}
```

✅ **正例**
```java
@Tool("查询用户")
String queryUser(@ToolParam("用户ID") String userId) {
    User user = userService.findById(userId);
    if (user == null) {
        return "错误：用户不存在";  // LLM 看到错误，可以调整策略
    }
    return user.getName();
}
```

**原因**：null 对 LLM 无意义，返回错误字符串让 LLM 知道发生了什么。

---

## 3. 工具方法混入业务逻辑

❌ **反例**
```java
@Tool("创建订单")
String createOrder(@ToolParam("商品ID") String productId) {
    // 混入业务逻辑：校验、库存检查、支付
    if (!productService.exists(productId)) {
        return "商品不存在";
    }
    if (inventoryService.getStock(productId) <= 0) {
        return "库存不足";
    }
    Order order = orderService.create(productId);
    paymentService.charge(order.getId());
    return "订单已创建并支付";
}
```

✅ **正例**
```java
@Tool("创建订单")
String createOrder(@ToolParam("商品ID") String productId) {
    try {
        Order order = orderService.create(productId);
        return "订单已创建，订单号：" + order.getId();
    } catch (Exception e) {
        return "错误：" + e.getMessage();
    }
}

@Tool("支付订单")
String payOrder(@ToolParam("订单号") String orderId) {
    try {
        paymentService.charge(orderId);
        return "支付成功";
    } catch (Exception e) {
        return "错误：" + e.getMessage();
    }
}
```

**原因**：工具应职责单一，复杂业务逻辑应拆分为多个工具。

---

## 4. 工具方法内使用 synchronized（pin 虚拟线程）

❌ **反例**
```java
@Component
class BufferTools {
    private List<String> buffer = new ArrayList<>();

    @Tool("添加到缓冲区")
    synchronized String addToBuffer(@ToolParam("数据") String data) {  // pin 虚拟线程
        buffer.add(data);
        return "已添加";
    }
}
```

✅ **正例**
```java
@Component
class BufferTools {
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

**原因**：synchronized 会 pin 虚拟线程，影响并发性能。

---

## 5. 工具抛异常未处理

❌ **反例**
```java
@Tool("读取文件")
String readFile(@ToolParam("路径") String path) throws IOException {
    return Files.readString(Path.of(path));  // 抛出未处理异常
}
```

✅ **正例**
```java
@Tool("读取文件")
String readFile(@ToolParam("路径") String path) {
    try {
        return Files.readString(Path.of(path));
    } catch (IOException e) {
        return "错误：读取文件失败 - " + e.getMessage();
    }
}
```

**原因**：未处理异常会导致工具调用失败，LLM 无法获得有效反馈。

---

## 6. Lambda 工具缺少 description

❌ **反例**
```java
AiServices.builder(Assistant.class)
    .tools("search", query -> searchService.search(query))  // 缺少描述
    .build();
```

✅ **正例**
```java
AiServices.builder(Assistant.class)
    .tools("search", "搜索知识库，返回相关文档", 
           query -> searchService.search(query))
    .build();
```

**原因**：LLM 需要工具描述来决定何时调用。

---

## 7. MCP 客户端未配置超时

❌ **反例**
```java
McpClient mcpClient = new DefaultMcpClient.Builder()
    .transport(transport)
    .build();  // 无超时配置
```

✅ **正例**
```java
McpClient mcpClient = new DefaultMcpClient.Builder()
    .transport(transport)
    .timeout(Duration.ofSeconds(30))
    .build();
```

**原因**：无超时可能导致工具调用无限等待。

---

## 8. MCP 传输方式选错

❌ **反例**
```java
// 远程服务器用 stdio
McpTransport transport = new StdioMcpTransport.Builder()
    .command(List.of("ssh", "remote-server", "mcp-server"))
    .build();  // 不合理
```

✅ **正例**
```java
// 远程服务器用 HTTP+SSE
McpTransport transport = new HttpMcpTransport.Builder()
    .url("http://remote-server:8080/mcp")
    .build();
```

**规则**：
- **stdio**：本地子进程（Docker、本地命令）
- **HTTP+SSE**：远程服务器、微服务

---

## 9. 工具方法没加 @Component

❌ **反例**
```java
class MyTools {
    @Tool("获取天气")
    String getWeather(@ToolParam("城市") String city) {
        return "Sunny in " + city;
    }
}

// 注入失败
@Autowired
MyTools myTools;  // null
```

✅ **正例**
```java
@Component
class MyTools {
    @Tool("获取天气")
    String getWeather(@ToolParam("城市") String city) {
        return "Sunny in " + city;
    }
}

// 注入成功
@Autowired
MyTools myTools;  // 正常
```

**原因**：Spring 不会管理未加 @Component 的类。

---

## 10. 工具类暴露内部状态

❌ **反例**
```java
@Component
class UserTools {
    private User currentUser;  // 暴露内部状态

    @Tool("获取当前用户")
    String getCurrentUser() {
        return currentUser.getName();
    }

    @Tool("设置当前用户")
    void setCurrentUser(@ToolParam("用户") User user) {
        this.currentUser = user;  // LLM 可以随意设置
    }
}
```

✅ **正例**
```java
@Component
class UserTools {
    private final UserService userService;

    @Tool("获取用户")
    String getUser(@ToolParam("用户ID") String userId) {
        User user = userService.findById(userId);
        return user != null ? user.getName() : "用户不存在";
    }

    @Tool("更新用户")
    String updateUser(
        @ToolParam("用户ID") String userId,
        @ToolParam("新名称") String newName
    ) {
        try {
            userService.updateName(userId, newName);
            return "更新成功";
        } catch (Exception e) {
            return "错误：" + e.getMessage();
        }
    }
}
```

**原因**：工具应无状态，通过参数传递上下文。

---

## 交叉引用：反模式黑名单

| 本 skill 错误 | 反模式黑名单对应项 |
|--------------|------------------|
| @ToolParam 缺失描述 | 缺少文档注释 |
| 工具返回 null | 空值未处理 |
| 工具混入业务逻辑 | 单一职责原则违反 |
| 使用 synchronized | 并发安全问题 |
| 抛异常未处理 | 异常处理不当 |
| Lambda 缺 description | 代码可读性差 |
| MCP 未配置超时 | 资源泄漏 |
| 传输方式选错 | 架构设计错误 |
| 没加 @Component | Spring 配置错误 |
| 暴露内部状态 | 封装性破坏 |
