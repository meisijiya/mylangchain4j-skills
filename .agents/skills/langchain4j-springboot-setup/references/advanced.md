# LangChain4j Spring Boot 高阶配置

> 🎯 项目骨架跑通后的进阶配置指南
> 🏷️ 版本基线：langchain4j 1.15.1 + Spring Boot 3.5+ + Java 21+

---

## 1. BOM 统一版本管理

> ⚠️ 反模式 3.2：依赖 langchain4j 组件不锁版本。

所有 langchain4j 组件版本必须由 BOM 管理，禁止手动指定 `<version>`：

```xml
<!-- ✅ 正确：BOM 管理 -->
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>dev.langchain4j</groupId>
      <artifactId>langchain4j-bom</artifactId>
      <version>1.15.1</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>

<dependencies>
  <dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j</artifactId>
    <!-- ✅ 无需 version，BOM 管理 -->
  </dependency>
</dependencies>
```

---

## 2. 多模型切换

> ⚠️ 反模式 3.3：多 ChatModel Bean 不指定 @Primary / @Qualifier。

### 场景：同时配置 OpenAI + Anthropic + Ollama

```java
package com.example.ai.config;

import dev.langchain4j.model.chat.ChatModel;
import dev.langchain4j.model.openai.OpenAiChatModel;
import dev.langchain4j.model.anthropic.AnthropicChatModel;
import dev.langchain4j.model.ollama.OllamaChatModel;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Primary;

@Configuration
public class MultiModelConfig {

    @Bean
    @Primary  // ✅ 默认注入 OpenAI
    public ChatModel openAiModel() {
        return OpenAiChatModel.builder()
                .apiKey(System.getenv("OPENAI_API_KEY"))
                .modelName("gpt-4o")
                .build();
    }

    @Bean("anthropicModel")
    public ChatModel anthropicModel() {
        return AnthropicChatModel.builder()
                .apiKey(System.getenv("ANTHROPIC_API_KEY"))
                .modelName("claude-sonnet-4-20250514")
                .build();
    }

    @Bean("ollamaModel")
    public ChatModel ollamaModel() {
        return OllamaChatModel.builder()
                .baseUrl("http://localhost:11434")
                .modelName("qwen2.5:7b")
                .build();
    }
}
```

### 使用 @Qualifier 指定模型

```java
// 使用 Anthropic 模型的 AI Service
@Configuration
public class AiServiceConfig {

    @Bean
    public Assistant anthropicAssistant(
            @Qualifier("anthropicModel") ChatModel model) {
        return AiServices.builder(Assistant.class)
                .chatLanguageModel(model)
                .build();
    }

    @Bean
    public Assistant ollamaAssistant(
            @Qualifier("ollamaModel") ChatModel model) {
        return AiServices.builder(Assistant.class)
                .chatLanguageModel(model)
                .build();
    }
}
```

> 💡 `@Primary` 标记的 Bean 是默认注入目标；其他 Bean 用 `@Qualifier` 精确指定。

---

## 3. 国内模型接入

### DashScope（通义千问）

```yaml
langchain4j:
  open-ai:
    chat-model:
      api-key: ${DASHSCOPE_API_KEY}
      model-name: qwen-plus
      base-url: https://dashscope.aliyuncs.com/compatible-mode/v1
```

### DeepSeek

```yaml
langchain4j:
  open-ai:
    chat-model:
      api-key: ${DEEPSEEK_API_KEY}
      model-name: deepseek-chat
      base-url: https://api.deepseek.com
```

### 统一配置方式

国内模型均走 OpenAI 兼容模式，使用同一个 `langchain4j-open-ai-spring-boot-starter`：

```bash
# 环境变量
export DASHSCOPE_API_KEY=sk-xxxx
# 或
export DEEPSEEK_API_KEY=sk-xxxx
```

> ⚠️ **反模式 5**：国内模型不要用厂商私有 SDK starter，统一走 OpenAI 兼容模式。

---

## 4. Ollama 本地部署

```yaml
# application.yml
langchain4j:
  ollama:
    chat-model:
      base-url: http://localhost:11434
      model-name: qwen2.5:7b
      temperature: 0.7
```

```xml
<!-- pom.xml 需要额外依赖 -->
<dependency>
  <groupId>dev.langchain4j</groupId>
  <artifactId>langchain4j-ollama-spring-boot-starter</artifactId>
</dependency>
```

```bash
# 安装并启动 Ollama
curl -fsSL https://ollama.com/install.sh | sh
ollama pull qwen2.5:7b
ollama serve
```

---

## 5. 虚拟线程配置

```yaml
spring:
  threads:
    virtual:
      enabled: true
```

> 📌 **Java 21+ 才支持**。虚拟线程让 LLM 阻塞调用不再占用平台线程，大幅提升并发能力。
>
> ⚠️ **反模式 4.2**：不要在虚拟线程场景使用 `synchronized`，会导致线程 pinning。详见主 skill 反模式黑名单。

---

## 6. 环境变量 vs 配置文件（生产安全）

### ❌ 反例：硬编码

```yaml
langchain4j:
  open-ai:
    chat-model:
      api-key: sk-proj-abcd1234  # ❌ 提交到 Git = 安全泄露
```

### ✅ 正例：环境变量

```yaml
langchain4j:
  open-ai:
    chat-model:
      api-key: ${OPENAI_API_KEY}  # ✅ 从环境变量读取
```

### 生产强化：密钥管理服务

```bash
# 从 Vault 注入
export OPENAI_API_KEY=$(vault read -field=value secret/openai)
java -jar app.jar
```

---

## 7. 日志配置

### 开启请求/响应日志

```yaml
langchain4j:
  open-ai:
    chat-model:
      log-requests: true
      log-responses: true
```

### 自定义日志级别

```yaml
logging:
  level:
    dev.langchain4j: DEBUG
    dev.langchain4j.model.openai: TRACE
```

> 💡 开发环境建议全开，生产环境关闭 `log-responses` 避免日志过大。

---

## 8. Timeout 和 max-retries 配置

```yaml
langchain4j:
  open-ai:
    chat-model:
      timeout: PT30S           # 30 秒超时
      max-retries: 3           # 失败重试 3 次
      log-requests: true
      log-responses: true
```

| 参数 | 说明 | 推荐值 |
|------|------|--------|
| `timeout` | 请求超时时间（ISO-8601） | PT30S ~ PT60S |
| `max-retries` | 失败重试次数 | 2 ~ 3 |
| `log-requests` | 记录请求日志 | 开发 true / 生产 false |
| `log-responses` | 记录响应日志 | 开发 true / 生产 false |

---

## 9. @AiService 自动扫描路径配置

`@AiService` 注解默认扫描 `@SpringBootApplication` 所在包及其子包。

如果 AI Service 接口不在主应用类同级或子包下，需确保包路径正确：

```
com.example.ai              ← @SpringBootApplication 在这里
├── assistant/              ← ✅ 能扫描到
│   └── Assistant.java
├── config/                 ← ✅ 能扫描到
│   └── MultiModelConfig.java
└── controller/             ← ✅ 能扫描到
    └── ChatController.java
```

> ⚠️ **反模式 9**：如果 AI Service 接口放在主应用类的父包或平行包下，Spring 扫描不到，会报 `NoSuchBeanDefinitionException`。

---

## 10. 启动类与自动配置

### 自动配置生效条件

langchain4j Spring Boot Starter 的自动配置需要：

1. ✅ `langchain4j-spring-boot-starter` 在 classpath
2. ✅ 对应 Provider starter（如 `langchain4j-open-ai-spring-boot-starter`）
3. ✅ `application.yml` 中有对应配置项
4. ✅ 主应用类包路径正确

### 自动配置的 Bean

| Bean 类型 | 自动创建条件 | 说明 |
|-----------|-------------|------|
| `ChatModel` | 配置了对应 Provider | 由 starter 自动创建 |
| `EmbeddingModel` | 配置了 Embedding Provider | 用于 RAG |
| `StreamingChatModel` | 配置了 Provider + reactor | 流式输出 |

> 💡 如果手动定义了同类型 `@Bean`，自动配置会退让（`@ConditionalOnMissingBean`）。

---

## 配置速查表

| 配置项 | 说明 | 默认值 |
|--------|------|--------|
| `langchain4j.open-ai.chat-model.api-key` | API 密钥 | 必填 |
| `langchain4j.open-ai.chat-model.model-name` | 模型名称 | gpt-4o |
| `langchain4j.open-ai.chat-model.base-url` | API 地址（国内模型用） | 官方 URL |
| `langchain4j.open-ai.chat-model.timeout` | 超时时间 | PT60S |
| `langchain4j.open-ai.chat-model.max-retries` | 重试次数 | 3 |
| `langchain4j.open-ai.chat-model.log-requests` | 请求日志 | false |
| `langchain4j.open-ai.chat-model.log-responses` | 响应日志 | false |
| `spring.threads.virtual.enabled` | 虚拟线程 | false |
