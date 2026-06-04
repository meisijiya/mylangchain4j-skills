# 极简骨架：10 行最小可运行

```java
@Component
class MyTools {
    @Tool("获取天气")
    String getWeather(@ToolParam("城市") String city) {
        return "Sunny in " + city;
    }
}

@AiService
public interface Assistant {
    String chat(@UserMessage String msg);
}
```

**配置注入：**
```java
@Bean
Assistant assistant(ChatLanguageModel model, MyTools myTools) {
    return AiServices.builder(Assistant.class)
        .chatLanguageModel(model)
        .tools(myTools)
        .build();
}
```

**调用示例：**
```java
String result = assistant.chat("北京天气怎么样？");
// LLM 自动调用 getWeather("北京") → "Sunny in 北京"
```
