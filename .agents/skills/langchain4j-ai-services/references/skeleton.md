# AI Services 极简骨架

> 🎯 **目标**：用 10 行代码跑通一个 AI Service 接口

---

## 步骤 1：pom.xml 核心 4 件套

```xml
<dependencies>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
  </dependency>
  <dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-spring-boot-starter</artifactId>
  </dependency>
  <dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-open-ai-spring-boot-starter</artifactId>
  </dependency>
</dependencies>
```

> 用 BOM 统一版本（在父 pom 中管理）

---

## 步骤 2：application.yml 配 ChatModel

```yaml
langchain4j:
  open-ai:
    chat-model:
      api-key: ${OPENAI_API_KEY}
      model-name: gpt-4o-mini
```

---

## 步骤 3：定义 AI Service 接口（核心 10 行）

```java
package com.example.demo;

import dev.langchain4j.service.spring.AiService;
import dev.langchain4j.service.UserMessage;

@AiService  // ← 一行注解，框架自动生成实现
public interface Assistant {
    String chat(@UserMessage String message);
}
```

---

## 步骤 4：Controller 注入 AI Service

```java
package com.example.demo;

import org.springframework.web.bind.annotation.*;
import org.springframework.beans.factory.annotation.Autowired;

@RestController
@RequestMapping("/api")
public class ChatController {
    @Autowired
    private Assistant assistant;  // ← Spring 自动注入，无需 @Bean

    @PostMapping("/chat")
    public String chat(@RequestParam String message) {
        return assistant.chat(message);
    }
}
```

---

## 步骤 5：启动类

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

---

## 测试

```bash
export OPENAI_API_KEY=sk-...
mvn spring-boot:run
curl -X POST "http://localhost:8080/api/chat?message=你好"
```

返回：`{"reply": "你好！有什么可以帮助你的吗？"}`

---

## 关键要点（10 行理解）

| 行 | 内容 | 关键 |
|---|------|------|
| 1 | `@AiService` 注解 | 一行让接口变成 Bean |
| 2 | `interface Assistant` | 不需要写实现类 |
| 3 | `String chat(@UserMessage String message)` | 第一个 String 参数自动是用户消息 |
| 4 | `@Autowired Assistant` | Spring 自动注入 |
| 5 | `assistant.chat(message)` | 直接调用，框架处理所有底层 |

---

## 下一步

- 加 `@SystemMessage` 设定角色 → 看 `advanced.md` 第 1 节
- 加 `@V` 变量注入 → 看 `advanced.md` 第 2 节
- 返回 POJO 结构化输出 → 看 `advanced.md` 第 3 节
- 加 `@MemoryId` 多轮对话 → 看 `advanced.md` 第 4 节
