# LangChain4j Spring Boot 10 大常见错误

> ⚠️ 初级开发者高频踩坑清单
> 🏷️ 版本基线：langchain4j 1.15.1 + Spring Boot 3.5+ + Java 21+
> 🔗 反模式完整版见主 skill `references/anti-patterns.md`

---

## 错误 1：硬编码 API Key

| 维度 | 内容 |
|------|------|
| ❌ 反例 | `api-key: sk-proj-abcd1234efgh` |
| ✅ 正例 | `api-key: ${OPENAI_API_KEY}` |
| 后果 | 密钥泄露到 Git，安全事件 |
| 修复 | 使用环境变量或密钥管理服务 |

```yaml
# ❌ 反例
langchain4j:
  open-ai:
    chat-model:
      api-key: sk-proj-abcd1234  # 硬编码

# ✅ 正例
langchain4j:
  open-ai:
    chat-model:
      api-key: ${OPENAI_API_KEY}  # 环境变量
```

```bash
export OPENAI_API_KEY=sk-proj-xxxx
```

---

## 错误 2：不锁版本（不用 BOM）

| 维度 | 内容 |
|------|------|
| ❌ 反例 | 各依赖手动写 `<version>` |
| ✅ 正例 | 使用 `langchain4j-bom` 统一管理 |
| 后果 | 版本不一致导致运行时 ClassNotFoundError |
| 修复 | 添加 BOM 依赖管理 |

```xml
<!-- ❌ 反例：手动锁版本 -->
<dependency>
  <groupId>dev.langchain4j</groupId>
  <artifactId>langchain4j</artifactId>
  <version>1.15.0</version>  <!-- 可能与其他组件不兼容 -->
</dependency>
<dependency>
  <groupId>dev.langchain4j</groupId>
  <artifactId>langchain4j-open-ai</artifactId>
  <version>1.14.0</version>  <!-- 版本不一致！ -->
</dependency>

<!-- ✅ 正例：BOM 统一管理 -->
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
    <!-- 无需 version -->
  </dependency>
  <dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-open-ai</artifactId>
    <!-- 无需 version -->
  </dependency>
</dependencies>
```

---

## 错误 3：多模型 Bean 冲突

| 维度 | 内容 |
|------|------|
| ❌ 反例 | 多个 ChatModel Bean 不指定主 Bean |
| ✅ 正例 | 用 `@Primary` 指定默认，`@Qualifier` 精确指定 |
| 后果 | 启动报 `NoUniqueBeanDefinitionException` |
| 修复 | 添加 `@Primary` 或 `@Qualifier` |

```java
// ❌ 反例
@Bean
public ChatModel openAiModel() { ... }

@Bean
public ChatModel ollamaModel() { ... }
// 启动报错：ChatModel Bean 不唯一

// ✅ 正例
@Bean
@Primary
public ChatModel openAiModel() { ... }  // 默认注入这个

@Bean("ollamaModel")
public ChatModel ollamaModel() { ... }  // 用 @Qualifier 指定
```

---

## 错误 4：漏 langchain4j-reactor 依赖

| 维度 | 内容 |
|------|------|
| ❌ 反例 | 使用 `Flux<ServerSentEvent>` 但没有 reactor 依赖 |
| ✅ 正例 | pom.xml 添加 `langchain4j-reactor` |
| 后果 | 运行时报 `NoClassDefFoundError: reactor/core/publisher/Flux` |
| 修复 | 添加依赖 |

```xml
<!-- ✅ 必须加上 -->
<dependency>
  <groupId>dev.langchain4j</groupId>
  <artifactId>langchain4j-reactor</artifactId>
</dependency>
```

```java
// 没有 reactor 依赖时，这段代码会报错
@GetMapping(value = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<String> stream(@RequestParam String message) {
    return streamingModel.stream(message);  // ❌ NoClassDefFoundError
}
```

---

## 错误 5：国内模型走错 starter

| 维度 | 内容 |
|------|------|
| ❌ 反例 | DashScope 用厂商私有 SDK |
| ✅ 正例 | 统一走 `langchain4j-open-ai-spring-boot-starter` |
| 后果 | 配置不生效或 API 不兼容 |
| 修复 | 使用 OpenAI 兼容模式 |

```yaml
# ❌ 反例：使用不存在的 starter
langchain4j:
  dashscope:
    chat-model:
      api-key: ${DASHSCOPE_API_KEY}

# ✅ 正例：OpenAI 兼容模式
langchain4j:
  open-ai:
    chat-model:
      api-key: ${DASHSCOPE_API_KEY}
      model-name: qwen-plus
      base-url: https://dashscope.aliyuncs.com/compatible-mode/v1
```

---

## 错误 6：配置文件没有 @ConfigurationProperties

| 维度 | 内容 |
|------|------|
| ❌ 反例 | 手动读取 yml 配置但缺少绑定注解 |
| ✅ 正例 | 使用 starter 自动配置（无需手动绑定） |
| 后果 | 配置项不生效 |
| 修复 | 使用 starter 自动配置 |

> 💡 langchain4j Spring Boot Starter 已内置 `@ConfigurationProperties`，只需在 `application.yml` 中配置即可，无需手动绑定。

```java
// ❌ 不需要这样做
@ConfigurationProperties(prefix = "langchain4j.open-ai.chat-model")
public class ChatModelProperties {
    private String apiKey;
    // 手动绑定...
}

// ✅ starter 自动处理，直接在 yml 配置即可
```

---

## 错误 7：漏 Java 21 配置（虚拟线程）

| 维度 | 内容 |
|------|------|
| ❌ 反例 | application.yml 没有 `spring.threads.virtual.enabled` |
| ✅ 正例 | 添加 `spring.threads.virtual.enabled: true` |
| 后果 | LLM 阻塞调用占用平台线程，高并发时线程耗尽 |
| 修复 | 启用虚拟线程 |

```yaml
# ❌ 反例
spring:
  main:
    web-application-type: reactive

# ✅ 正例
spring:
  threads:
    virtual:
      enabled: true  # Java 21+ 虚拟线程
```

> ⚠️ 需要 Java 21+。Java 17 及以下不支持此配置。

---

## 错误 8：ChatModel Bean 与 starter 自动配置冲突

| 维度 | 内容 |
|------|------|
| ❌ 反例 | 手动 @Bean 定义了 ChatModel，starter 也自动配置了 |
| ✅ 正例 | 二选一：用 starter 自动配置，或手动 @Bean 加 @Primary |
| 后果 | 多个 ChatModel Bean 冲突 |
| 修复 | 明确选择一种方式 |

```java
// ❌ 反例：手动 @Bean + starter 自动配置同时存在
@Configuration
public class Config {
    @Bean
    public ChatModel chatModel() {
        return OpenAiChatModel.builder()
                .apiKey(System.getenv("OPENAI_API_KEY"))
                .modelName("gpt-4o")
                .build();
    }
}
// 同时 application.yml 也配置了 langchain4j.open-ai.chat-model
// → 两个 ChatModel Bean，冲突！

// ✅ 正例 1：只用 starter 自动配置
// application.yml 配置即可，不需要手动 @Bean

// ✅ 正例 2：只用手动 @Bean
// application.yml 不配置 langchain4j.open-ai.chat-model
// 手动 @Bean 加 @Primary
```

---

## 错误 9：启动类扫描路径错误

| 维度 | 内容 |
|------|------|
| ❌ 反例 | AI Service 接口在主应用类的父包或平行包下 |
| ✅ 正例 | 确保所有 Bean 在主应用类同级或子包下 |
| 后果 | `NoSuchBeanDefinitionException` 或 `@AiService` 不生效 |
| 修复 | 调整包结构 |

```
# ❌ 错误的包结构
com.example.other/           ← AI Service 在这里
└── Assistant.java
com.example.ai/              ← @SpringBootApplication 在这里
└── AiApplication.java
# → 扫描不到 com.example.other 下的 Bean

# ✅ 正确的包结构
com.example.ai/              ← @SpringBootApplication 在这里
├── AiApplication.java
├── assistant/
│   └── Assistant.java       ← ✅ 能扫描到
└── controller/
    └── ChatController.java  ← ✅ 能扫描到
```

---

## 错误 10：缺 log-requests 导致问题难调试

| 维度 | 内容 |
|------|------|
| ❌ 反例 | application.yml 没有日志配置 |
| ✅ 正例 | 开启 `log-requests: true` 和 `log-responses: true` |
| 后果 | LLM 调用失败时无法定位问题 |
| 添加日志配置 | 开发环境必开 |

```yaml
# ❌ 反例：无日志
langchain4j:
  open-ai:
    chat-model:
      api-key: ${OPENAI_API_KEY}
      model-name: gpt-4o

# ✅ 正例：开启日志
langchain4j:
  open-ai:
    chat-model:
      api-key: ${OPENAI_API_KEY}
      model-name: gpt-4o
      log-requests: true    # 记录发送给 LLM 的请求
      log-responses: true   # 记录 LLM 返回的响应
```

> 💡 日志输出示例：
> ```
> [langchain4j] Request: OpenAiChatModelRequest(model=gpt-4o, messages=[...])
> [langchain4j] Response: OpenAiChatModelResponse(text=你好！我是...)
> ```

---

## 速查表

| # | 错误 | 严重度 | 修复难度 |
|---|------|--------|----------|
| 1 | 硬编码 api-key | 🔴 安全 | 简单 |
| 2 | 不锁版本 | 🔴 稳定性 | 简单 |
| 3 | 多模型 Bean 冲突 | 🔴 启动 | 简单 |
| 4 | 漏 reactor 依赖 | 🔴 运行时 | 简单 |
| 5 | 国内模型走错 starter | 🔴 连接 | 中等 |
| 6 | 漏 @ConfigurationProperties | 🟡 配置 | N/A（starter 自动处理） |
| 7 | 漏 Java 21 配置 | 🔴 并发 | 简单 |
| 8 | ChatModel Bean 冲突 | 🔴 启动 | 中等 |
| 9 | 启动类扫描路径错误 | 🔴 启动 | 中等（需调整包结构） |
| 10 | 缺 log-requests | 🟡 调试 | 简单 |

> 📌 **修复优先级**：先修 🔴（影响启动和运行），再修 🟡（影响调试和维护）。
