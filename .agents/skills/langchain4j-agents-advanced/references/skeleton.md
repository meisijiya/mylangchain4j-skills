# LangChain4j Agent 极简骨架

> 🎯 **最小可运行示例**：10 行代码实现基础 Agent

---

## 1. 基础 Agent（AI Service + @Tool）

### 1.1 工具类

```java
@Component
class WeatherTools {
    @Tool("获取指定城市的天气信息")
    String getWeather(@ToolParam("城市名称") String city) {
        // 实际项目中调用天气 API
        return "Sunny, 22°C in " + city;
    }
}
```

### 1.2 AI Service 接口

```java
@AiService
public interface WeatherAgent {
    @SystemMessage("你是一个天气助手，可以查询指定城市的天气信息")
    String chat(@UserMessage String message);
}
```

### 1.3 Spring Boot 自动配置

```yaml
# application.yml
langchain4j:
  open-ai:
    chat-model:
      api-key: ${OPENAI_API_KEY}
      model-name: gpt-4o
```

### 1.4 使用示例

```java
@RestController
class AgentController {
    @Autowired WeatherAgent weatherAgent;
    
    @GetMapping("/weather")
    String getWeather(@RequestParam String city) {
        return weatherAgent.chat("查询" + city + "的天气");
    }
}
```

---

## 2. Subagent 模式（Agent 调用 Agent）

### 2.1 基础 Agent（被调用方）

```java
@AiService
public interface WeatherAgent {
    @SystemMessage("你是一个天气助手")
    String chat(@UserMessage String message);
}

@Component
class WeatherTools {
    @Tool("获取天气")
    String getWeather(@ToolParam("城市") String city) {
        return "Sunny, 22°C in " + city;
    }
}
```

### 2.2 路由 Agent（调用方）

```java
@AiService
public interface RouterAgent {
    @SystemMessage("""
        你是路由Agent。根据用户问题，调用合适的工具：
        - 天气相关 → weatherTool
        - 其他问题 → 直接回答
    """)
    String chat(@UserMessage String message);
}

@Component
class RouterTools {
    @Autowired WeatherAgent weatherAgent;
    
    @Tool("处理天气相关问题")
    String weatherTool(@ToolParam("用户问题") String question) {
        return weatherAgent.chat(question);
    }
}
```

### 2.3 使用示例

```java
@RestController
class AgentController {
    @Autowired RouterAgent routerAgent;
    
    @GetMapping("/chat")
    String chat(@RequestParam String message) {
        return routerAgent.chat(message);
    }
}
```

---

## 3. 并行 Agent 模式

### 3.1 多个独立 Agent

```java
@AiService
public interface WeatherAgent {
    @SystemMessage("你是天气助手")
    String chat(@UserMessage String message);
}

@AiService
public interface NewsAgent {
    @SystemMessage("你是新闻助手")
    String chat(@UserMessage String message);
}

@AiService
public interface FinanceAgent {
    @SystemMessage("你是金融助手")
    String chat(@UserMessage String message);
}
```

### 3.2 并行调用工具

```java
@Component
class ParallelTools {
    @Autowired WeatherAgent weatherAgent;
    @Autowired NewsAgent newsAgent;
    @Autowired FinanceAgent financeAgent;
    
    @Tool("并行获取天气、新闻、金融信息")
    String getParallelInfo(@ToolParam("城市") String city) {
        // 使用 CompletableFuture 并行调用
        CompletableFuture<String> weatherFuture = 
            CompletableFuture.supplyAsync(() -> weatherAgent.chat("查询" + city + "天气"));
        CompletableFuture<String> newsFuture = 
            CompletableFuture.supplyAsync(() -> newsAgent.chat("查询" + city + "最新新闻"));
        CompletableFuture<String> financeFuture = 
            CompletableFuture.supplyAsync(() -> financeAgent.chat("查询" + city + "金融指数"));
        
        CompletableFuture.allOf(weatherFuture, newsFuture, financeFuture).join();
        
        return String.format("天气: %s\n新闻: %s\n金融: %s",
            weatherFuture.join(), newsFuture.join(), financeFuture.join());
    }
}
```

---

## 4. 带记忆的 Agent

### 4.1 多用户隔离

```java
@AiService
public interface ChatAgent {
    @SystemMessage("你是助手")
    String chat(@MemoryId String userId, @UserMessage String message);
}
```

### 4.2 配置 ChatMemoryProvider

```java
@Configuration
class MemoryConfig {
    @Bean
    ChatMemoryProvider chatMemoryProvider() {
        return memoryId -> MessageWindowChatMemory.withMaxMessages(20);
    }
}
```

---

## 5. 完整最小项目结构

```
src/main/java/com/example/
├── AgentApplication.java          # 启动类
├── agent/
│   ├── WeatherAgent.java          # AI Service 接口
│   ├── WeatherTools.java          # 工具类
│   ├── RouterAgent.java           # 路由 Agent（可选）
│   └── RouterTools.java           # 路由工具（可选）
└── controller/
    └── AgentController.java       # REST 接口
```

---

## 6. 关键要点

| 要点 | 说明 |
|------|------|
| AI Service 是核心 | 永远先想 `@AiService` 接口 |
| @Tool 是能力 | 工具类提供具体能力 |
| Subagent 是分工 | 一个 Agent 调用另一个 Agent |
| Spring 自动装配 | 无需手动 `AiServices.create()` |
| @MemoryId 隔离 | 多用户场景必须加 |
