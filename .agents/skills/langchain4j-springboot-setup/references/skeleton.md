# LangChain4j Spring Boot 最小可运行骨架

> 🎯 5 步搭建一个能跑的 Spring Boot + langchain4j 项目
> 🏷️ 版本基线：langchain4j 1.15.1 + Spring Boot 3.5+ + Java 21+

---

## 步骤 1：pom.xml 核心依赖

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.5.0</version>
    </parent>

    <groupId>com.example</groupId>
    <artifactId>ai-demo</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>ai-demo</name>

    <properties>
        <java.version>21</java.version>
        <langchain4j.version>1.15.1</langchain4j.version>
    </properties>

    <!-- BOM 统一版本管理（必须！） -->
    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>dev.langchain4j</groupId>
                <artifactId>langchain4j-bom</artifactId>
                <version>${langchain4j.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <dependencies>
        <!-- Spring Boot Web -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <!-- langchain4j AI Services 核心 -->
        <dependency>
            <groupId>dev.langchain4j</groupId>
            <artifactId>langchain4j</artifactId>
        </dependency>

        <!-- Spring Boot 自动配置 -->
        <dependency>
            <groupId>dev.langchain4j</groupId>
            <artifactId>langchain4j-spring-boot-starter</artifactId>
        </dependency>

        <!-- OpenAI Provider（国内模型也用这个 starter） -->
        <dependency>
            <groupId>dev.langchain4j</groupId>
            <artifactId>langchain4j-open-ai-spring-boot-starter</artifactId>
        </dependency>

        <!-- 流式输出支持（即使暂不用也建议加上） -->
        <dependency>
            <groupId>dev.langchain4j</groupId>
            <artifactId>langchain4j-reactor</artifactId>
        </dependency>

        <!-- 测试 -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

> ⚠️ **版本由 BOM 管理**，langchain4j 依赖不要写 `<version>` 标签。

---

## 步骤 2：application.yml 配置

```yaml
# src/main/resources/application.yml

langchain4j:
  open-ai:
    chat-model:
      api-key: ${OPENAI_API_KEY}
      model-name: gpt-4o
      log-requests: true
      log-responses: true
      timeout: PT30S
      max-retries: 3

spring:
  threads:
    virtual:
      enabled: true  # Java 21 虚拟线程
```

> 📌 **环境变量设置**：
> ```bash
> export OPENAI_API_KEY=sk-proj-xxxx
> ```

---

## 步骤 3：主应用类

```java
package com.example.ai;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class AiApplication {

    public static void main(String[] args) {
        SpringApplication.run(AiApplication.class, args);
    }
}
```

> ⚠️ **包路径要求**：主应用类必须在根包下，确保能扫描到所有子包的 Bean。

---

## 步骤 4：定义 AI Service 接口

### 方式 A：@AiService 注解（推荐）

```java
package com.example.ai.assistant;

import dev.langchain4j.service.SystemMessage;
import dev.langchain4j.service.UserMessage;
import dev.langchain4j.service.spring.AiService;

@AiService
public interface Assistant {

    @SystemMessage("你是一个友好的中文助手")
    String chat(@UserMessage String message);
}
```

### 方式 B：手动 @Bean（多模型场景）

```java
package com.example.ai.config;

import dev.langchain4j.model.chat.ChatModel;
import dev.langchain4j.service.AiServices;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class AiServiceConfig {

    @Bean
    public Assistant assistant(ChatModel chatModel) {
        return AiServices.builder(Assistant.class)
                .chatLanguageModel(chatModel)
                .build();
    }
}
```

> 💡 **推荐方式 A**：`@AiService` 注解由 starter 自动配置，无需手动创建 Bean。

---

## 步骤 5：Controller 调用 AI Service

```java
package com.example.ai.controller;

import com.example.ai.assistant.Assistant;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api")
public class ChatController {

    private final Assistant assistant;

    // 构造器注入（推荐）
    public ChatController(Assistant assistant) {
        this.assistant = assistant;
    }

    @PostMapping("/chat")
    public String chat(@RequestParam String message) {
        return assistant.chat(message);
    }
}
```

> ⚠️ **反模式**：禁止在 Controller 里 `@Autowired ChatModel` 直接调用。详见主 skill 反模式黑名单 2.1。

---

## 验证命令

```bash
# 1. 设置环境变量
export OPENAI_API_KEY=sk-proj-xxxx

# 2. 启动项目
mvn spring-boot:run

# 3. 调用测试
curl -X POST "http://localhost:8080/api/chat?message=你好，请自我介绍"

# 4. 预期返回：LLM 的自我介绍文本
```

---

## 完整目录结构

```
ai-demo/
├── pom.xml
├── src/
│   └── main/
│       ├── java/
│       │   └── com/example/ai/
│       │       ├── AiApplication.java
│       │       ├── assistant/
│       │       │   └── Assistant.java
│       │       └── controller/
│       │           └── ChatController.java
│       └── resources/
│           └── application.yml
```

---

## 下一步

骨架跑通后，按需加载：
- 需要结构化输出 → `langchain4j-ai-services` 子 skill
- 需要工具调用 → `langchain4j-tools-and-mcp` 子 skill
- 需要多轮对话 → `langchain4j-memory-patterns` 子 skill
- 需要流式输出 → `langchain4j-streaming-sse` 子 skill
- 需要多模型切换 / 国内模型 → `references/advanced.md`
