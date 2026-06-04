---
name: langchain4j-springboot-setup
description: Use when building a new Spring Boot 3.5.12 + langchain4j 1.15.1 project from scratch. Triggers on: pom.xml, application.yml, ChatModel Bean, Controller, Maven dependency, Spring Boot starter, DashScope, Qwen, DeepSeek, Ollama, OpenAI, Anthropic, virtual thread config, dependency injection, Bean conflict, @Primary, @Qualifier, reactor dependency, BOM version management. Also use for initial project scaffolding, dependency setup, configuration file creation, verifying ChatModel auto-configuration, and validating Spring Boot + langchain4j integration works end-to-end. **MUST be compatible with springboot3-skill's version baseline** (3.5.12 / Java 21 / MyBatis-Plus 3.5.15 / JJWT 0.12.6) — see `../langchain4j-springboot-master/references/springboot3-compatibility.md`.
---

# LangChain4j Spring Boot 项目搭建

> 🎯 **目标读者**：初级 Java 程序员，需要在 Spring Boot + langchain4j 环境下快速搭建可运行项目
> 🏷️ **版本基线**：langchain4j **1.15.1** + Spring Boot **3.5+** + Java **21+**
> 🔗 **前置阅读**：主 skill `langchain4j-springboot-master` 的反模式黑名单（全程生效）

---

## 一、极简骨架：5 步搭建

> 从零到跑通只需 5 步。完整代码见 `references/skeleton.md`。

### 步骤 1：pom.xml 核心依赖

```xml
<!-- BOM 统一版本（必须！） -->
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
```

### 步骤 2：application.yml 配置

```yaml
langchain4j:
  open-ai:
    chat-model:
      api-key: ${OPENAI_API_KEY}
      model-name: gpt-4o
      log-requests: true
      log-responses: true

spring:
  threads:
    virtual:
      enabled: true  # Java 21 虚拟线程
```

### 步骤 3：主应用类

```java
@SpringBootApplication
public class AiApplication {
    public static void main(String[] args) {
        SpringApplication.run(AiApplication.class, args);
    }
}
```

### 步骤 4：定义 AI Service 接口

```java
@AiService
public interface Assistant {
    @SystemMessage("你是一个友好的助手")
    String chat(@UserMessage String message);
}
```

### 步骤 5：Controller 调用

```java
@RestController
public class ChatController {
    private final Assistant assistant;

    public ChatController(Assistant assistant) {
        this.assistant = assistant;
    }

    @PostMapping("/chat")
    public String chat(@RequestParam String message) {
        return assistant.chat(message);
    }
}
```

### 验证命令

```bash
mvn spring-boot:run
curl -X POST "http://localhost:8080/chat?message=你好"
```

---

## 二、高阶进阶

> 详细代码示例见 `references/advanced.md`。

### 多模型切换

同时配置 OpenAI + Anthropic + Ollama，用 `@Primary` 指定默认，`@Qualifier` 指定特定模型。

### BOM 统一版本

所有 langchain4j 组件版本由 BOM 管理，禁止手动指定版本号。

### 虚拟线程配置

```yaml
spring:
  threads:
    virtual:
      enabled: true
```

### 国内模型接入

DashScope / DeepSeek 走 OpenAI 兼容模式，使用 `langchain4j-open-ai-spring-boot-starter`。

### 环境变量与密钥管理

生产环境禁止硬编码 API Key，必须通过 `${ENV_VAR}` 或密钥管理服务注入。

---

## 三、常见错误表格

> 完整 10 大错误见 `references/pitfalls.md`。

| # | 错误 | 后果 | 修复 |
|---|------|------|------|
| 1 | 硬编码 api-key | 安全泄露 | `${ENV_VAR}` |
| 2 | 不锁版本 | 依赖冲突 | BOM 统一管理 |
| 3 | 多模型 Bean 冲突 | 启动报错 | `@Primary` / `@Qualifier` |
| 4 | 漏 reactor 依赖 | Flux 报错 | 加 `langchain4j-reactor` |
| 5 | 国内模型走错 starter | 无法连接 | 用 OpenAI 兼容 starter |
| 6 | 漏 @ConfigurationProperties | 配置不生效 | starter 自动处理 |
| 7 | 漏 Java 21 配置 | 虚拟线程不生效 | `spring.threads.virtual.enabled=true` |
| 8 | ChatModel Bean 冲突 | 自动配置覆盖 | 手动 @Bean 加 @Primary |
| 9 | 启动类扫描路径错误 | Bean 找不到 | 确保包路径正确 |
| 10 | 缺 log-requests | 调试困难 | 开启日志配置 |

---

## 四、与其他子 skill 的引用关系

```
本 skill（springboot-setup）── 地基：项目骨架 + 依赖 + 配置
       ↓
   ┌───┴────┬────────┬─────────┐
   ↓        ↓        ↓         ↓
子 2      子 3     子 4      子 5
ai-services tools   memory    rag
   │        │        │         │
   └────────┴────────┴─────────┘
                ↓
        子 6 (streaming-sse)
                ↓
        子 7 (agents-advanced)
                ↓
        子 8 (concurrency-safety)
```

| 子 skill | 场景关键词 | 何时加载 |
|----------|-----------|---------|
| `langchain4j-ai-services` | @AiService, @SystemMessage, @UserMessage, 结构化输出 | 需要声明式 AI 接口时 |
| `langchain4j-tools-and-mcp` | @Tool, MCP, Function Calling | 需要工具调用时 |
| `langchain4j-memory-patterns` | ChatMemory, @MemoryId, 多轮对话 | 需要对话记忆时 |
| `langchain4j-rag` | RAG, EmbeddingStore, 向量检索 | 需要知识库检索时 |
| `langchain4j-streaming-sse` | 流式, TokenStream, Flux, SSE | 需要流式输出时 |
| `langchain4j-agents-advanced` | Multi-Agent, LangGraph4j | 需要多 Agent 编排时 |
| `langchain4j-concurrency-safety` | 虚拟线程, 线程安全, @MemoryId 并发 | 需要高并发保障时 |

---

## 五、调用方式

**用户视角**（自然语言触发）：
```
"帮我搭一个 Spring Boot + langchain4j 的项目"
"新建一个能调 OpenAI 的 Spring Boot 工程"
"pom.xml 怎么加 langchain4j 依赖"
"application.yml 配 ChatModel"
"项目启动报 ChatModel Bean 不唯一"
"接 DashScope / DeepSeek / Ollama 怎么配"
```

**AI 加载逻辑**：
1. 识别项目搭建关键词 → 自动加载本 skill
2. 根据用户需求判断是否需要进阶功能 → 加载对应子 skill
3. 主 skill 反模式黑名单全程生效

---

## 六、版本基线速查

| 组件 | 版本 | 备注 |
|------|------|------|
| langchain4j | 1.15.1 | 最新 GA |
| langchain4j-spring-boot-starter | **1.15.1-beta25** | ⚠️ starter 仍是 beta |
| Spring Boot | **3.5.12** | 与 springboot3-skill 严格对齐 |
| Java | 21+ | 虚拟线程 GA |
| Maven | 3.9+ | BOM 支持 |
| langchain4j-bom | 1.15.1 | 统一版本管理 |

**核心 4 件套**（缺一不可）：
1. `langchain4j` — AI Services 核心
2. `langchain4j-spring-boot-starter` — Spring Boot 自动配置
3. `langchain4j-open-ai-spring-boot-starter`（或对应 Provider）— 模型接入
4. `langchain4j-reactor` — 流式输出（即使暂不用也建议加上）

---

## 七 🤝 springboot3-skill 协同配置

> **本 skill 默认配置 springboot3-skill 兼容**。详见 `../langchain4j-springboot-master/references/springboot3-compatibility.md`。

### 7.1 关键协同点

1. **Spring Boot 版本**：**3.5.12**（与 springboot3-skill 严格对齐，不允许浮动）
2. **BOM 双管**：
   - `spring-boot-starter-parent 3.5.12` 作 parent POM
   - `langchain4j-bom 1.15.1` 在 `<dependencyManagement>` import
3. **业务栈**（来自 springboot3-skill）：
   - `mybatis-plus-spring-boot3-starter 3.5.15`
   - `spring-boot-starter-security`
   - `jjwt 0.12.6`
   - `h2`（dev）
4. **AI 栈**（本 skill）：
   - `langchain4j-spring-boot-starter 1.15.1-beta25` ⚠️ 注意 beta 后缀
   - `langchain4j-open-ai-spring-boot-starter 1.15.1-beta25`
   - `langchain4j-reactor`（SSE 必装）
   - `langchain4j-community-redis`（生产持久化 ChatMemory）

### 7.2 application.yml 必加段

```yaml
# ============================================================
# springboot3-skill 协同配置（必加）
# ============================================================
spring:
  threads:
    virtual:
      enabled: true   # Java 21 虚拟线程（springboot3-skill 必开）

# dev profile 用 H2，prod profile 用 MySQL
---
spring:
  config:
    activate:
      on-profile: dev
  datasource:
    url: jdbc:h2:mem:testdb
    driver-class-name: org.h2.Driver
  jpa:
    hibernate:
      ddl-auto: create-drop
---
spring:
  config:
    activate:
      on-profile: prod
  datasource:
    url: jdbc:mysql://${DB_HOST}:${DB_PORT}/${DB_NAME}?useSSL=false&serverTimezone=Asia/Shanghai
    username: ${DB_USER}
    password: ${DB_PASSWORD:CHANGEME}   # 必改
```

### 7.3 完整 pom.xml 模板

见 `../langchain4j-springboot-master/references/springboot3-compatibility.md` §2。

---

**本 skill 完成。下一步**：加载 `references/skeleton.md` 获取完整可运行代码。
