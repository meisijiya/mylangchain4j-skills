---
name: springboot3-compatibility
description: Use when bridging langchain4j skills with the springboot3-vibecoding-developer skill (https://github.com/meisijiya/mySpringBoot3-skill). Triggers on: springboot3, spring-boot 3.5.12, MyBatis-Plus, Spring Security JWT, H2 dev profile, prod profile, @MemoryId userId, @Tool return VO. Required reading before any @AiService or @Tool code that touches business data. Do NOT use for non-Spring-Boot Java or non-LangChain4j LLM frameworks.
---

# springboot3-skill 协同兼容性指南

> **目的**：当用户**同时加载** springboot3-skill 和本 skill 时，本指南规定跨 skill 的一致性规则。
> 维护者：springboot3-skill 仓库 README + 本仓库本文件协同更新。

---

## 1. 版本对齐表

| 组件 | 版本 | 来源 |
|------|------|------|
| Java | 21 | springboot3-skill 锁定 |
| Spring Boot | **3.5.12** | springboot3-skill 锁定 |
| langchain4j | 1.15.1 | 本 skill 锁定 |
| langchain4j-spring-boot-starter | **1.15.1-beta25** ⚠️ | starter 仍是 beta（2026-06） |
| MyBatis-Plus | 3.5.15 | springboot3-skill 锁定 |
| JJWT | 0.12.6 | springboot3-skill 锁定 |
| Spring Security | 6.x | springboot3-skill 锁定 |
| Maven | 3.9+ | 两边都要求 |

---

## 2. pom.xml 模板（双 BOM 模式）

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.5.12</version>
    <relativePath/>
</parent>

<properties>
    <java.version>21</java.version>
    <langchain4j.version>1.15.1</langchain4j.version>
    <mybatis-plus.version>3.5.15</mybatis-plus.version>
    <jjwt.version>0.12.6</jjwt.version>
</properties>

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
    <!-- ====== 业务栈（springboot3-skill） ====== -->
    <dependency>
        <groupId>com.baomidou</groupId>
        <artifactId>mybatis-plus-spring-boot3-starter</artifactId>
        <version>${mybatis-plus.version}</version>
    </dependency>
    <dependency>
        <groupId>com.h2database</groupId>
        <artifactId>h2</artifactId>
        <scope>runtime</scope>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security</artifactId>
    </dependency>
    <dependency>
        <groupId>io.jsonwebtoken</groupId>
        <artifactId>jjwt-api</artifactId>
        <version>${jjwt.version}</version>
    </dependency>
    <dependency>
        <groupId>io.jsonwebtoken</groupId>
        <artifactId>jjwt-jackson</artifactId>
        <version>${jjwt.version}</version>
        <scope>runtime</scope>
    </dependency>

    <!-- ====== AI 栈（本 skill） ====== -->
    <dependency>
        <groupId>dev.langchain4j</groupId>
        <artifactId>langchain4j</artifactId>
    </dependency>
    <dependency>
        <groupId>dev.langchain4j</groupId>
        <artifactId>langchain4j-spring-boot-starter</artifactId>
        <version>${langchain4j.version}-beta25</version>   <!-- ⚠️ 注意 beta 后缀 -->
    </dependency>
    <dependency>
        <groupId>dev.langchain4j</groupId>
        <artifactId>langchain4j-open-ai-spring-boot-starter</artifactId>
        <version>${langchain4j.version}-beta25</version>
    </dependency>
    <dependency>
        <groupId>dev.langchain4j</groupId>
        <artifactId>langchain4j-reactor</artifactId>
    </dependency>
    <dependency>
        <groupId>dev.langchain4j.community</groupId>
        <artifactId>langchain4j-community-redis</artifactId>
    </dependency>
</dependencies>
```

---

## 3. 10 大联合反模式（JC-1 ~ JC-10）

> **JC = Joint Compatibility**（联合兼容性）。同时违反 springboot3-skill 规则 + 本 skill 规则 = 双倍错误。

| # | 反模式 | 防御责任 | 引自 |
|---|--------|---------|------|
| **JC-1** | @Tool 直接调 MyBatis-Plus mapper | langchain4j-tools-and-mcp | springboot3 防错点 1 |
| **JC-2** | @Tool 返回 Entity（字段泄露） | langchain4j-tools-and-mcp | springboot3 防错点 1 |
| **JC-3** | @MemoryId 用随机 UUID（多设备不一致） | langchain4j-memory-patterns | springboot3-security-jwt |
| **JC-4** | @Tool 列表方法不分页 | langchain4j-tools-and-mcp | springboot3 防错点 5 |
| **JC-5** | Controller 注入 ChatModel 调 chat(String) | langchain4j-ai-services | 本 skill 18 反模式 |
| **JC-6** | AI 调用链路里 @Transactional 失效 | langchain4j-ai-services | springboot3-skill CRUD |
| **JC-7** | SSE 流不调 springboot3-skill 的虚拟线程 | langchain4j-streaming-sse | springboot3-deploy |
| **JC-8** | AI 工具类用 synchronized（虚拟线程 Pin） | langchain4j-concurrency-safety | 本 skill 18 反模式 |
| **JC-9** | 业务配置和 AI 配置混在一个 application.yml | springboot3-deploy 强制 profile 拆分 | springboot3-deploy |
| **JC-10** | AI 模块直接访问 DB（绕过 Service） | springboot3-crud-gen + langchain4j-tools-and-mcp | springboot3 防错点 1 |

---

## 4. 4 个标准跨 skill 调用模式

### 4.1 @Tool 调 Service（不直接调 Mapper）

```java
@Component  // ← 必须是 Spring 组件，能注入 Service
@RequiredArgsConstructor
public class CustomerQueryTools {

    private final CustomerService customerService;  // ← 调 Service，不调 Mapper

    @Tool("按客户名查询客户信息（返回 VO，不返回 Entity）")
    public CustomerVO queryByName(@ToolParam("客户名") String name) {
        // ✅ 正确：调 Service，Service 转 VO
        return customerService.findByName(name)
            .orElseThrow(() -> new BizException(4041, "客户不存在"));
        // ❌ 错误：直接调 mapper.selectList() 返回 Entity
    }
}
```

### 4.2 @AiService 注入 Tool（Tool 调 Service 调 Mapper）

```java
@AiService
public interface CustomerAssistant {
    @SystemMessage("""
        你是一个 CRM 智能助手。可以查询客户和订单。
        - 用 queryCustomer 查客户
        - 用 queryOrders 查订单
        """)
    String chat(@MemoryId String userId, @UserMessage String message);

    @Autowired
    CustomerQueryTools customerTools();  // ← Agent 自动调用 Tool

    @Autowired
    OrderQueryTools orderTools();
}
```

### 4.3 @MemoryId 从 JWT 提取（不随机生成）

```java
// 1. 拦截器提取 userId 放进 RequestContext（springboot3-security-jwt 模式）
@Component
public class UserContextInterceptor implements HandlerInterceptor {
    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) {
        String token = request.getHeader("Authorization");
        if (token != null && token.startsWith("Bearer ")) {
            String userId = jwtUtil.extractUsername(token.substring(7));
            UserContext.setUserId(userId);
        }
        return true;
    }
}

// 2. @AiService 用 userId 作 memoryId
@AiService
public interface CustomerAssistant {
    String chat(@MemoryId String userId, @UserMessage String message);
}

// 3. Controller 直接传 userId
@RestController
@RequiredArgsConstructor
public class ChatController {
    private final CustomerAssistant assistant;

    @PostMapping("/api/chat")
    public String chat(@RequestParam String msg) {
        return assistant.chat(UserContext.getUserId(), msg);
    }
}
```

### 4.4 SSE 流开启虚拟线程

```java
// application.yml（用 springboot3-skill 的 deploy 模板）
spring:
  threads:
    virtual:
      enabled: true   # ← springboot3-skill 必开

// Controller 不用任何额外配置，自动用虚拟线程
@RestController
public class ChatStreamController {
    @GetMapping(value = "/api/chat/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public Flux<String> stream(@RequestParam String msg) {
        return assistant.stream(msg);  // 虚拟线程生效
    }
}
```

---

## 5. ai/ 包结构（springboot3-skill 严格不动）

> **关键**：springboot3-skill 生成的代码**只放 modules/，绝不进 ai/ 包**。

```
com.example.yourapp/
├── AicrmApplication.java                  # 🎯 springboot3-skill
│
├── config/                                 # 🎯 springboot3-skill
├── shared/                                 # 🎯 springboot3-skill
├── security/                               # 🎯 springboot3-skill
│
├── modules/                                # 🎯 springboot3-skill（按业务领域分包）
│   ├── customer/
│   │   ├── api/                            #   Controller + DTO
│   │   ├── domain/                         #   纯业务（零 AI 依赖）
│   │   └── infrastructure/                 #   MyBatis-Plus Mapper
│   ├── order/...
│   └── product/...
│
├── ai/                                     # 🎯 本 skill（langchain4j-skill 专属）
│   ├── assistant/                          #   @AiService 接口
│   │   ├── CustomerSupportAssistant.java
│   │   └── ProductAdvisorAssistant.java
│   ├── tool/                               #   @Tool 工具类（调 business Service）
│   │   ├── OrderQueryTool.java
│   │   └── UserLookupTool.java
│   ├── config/                             #   LangChain4j Bean 配置
│   │   ├── AiModelConfig.java
│   │   └── AiMemoryConfig.java
│   ├── prompt/                             #   提示词常量
│   │   └── PromptConstants.java
│   ├── rag/                                #   RAG 引擎
│   │   ├── DocumentIngestionService.java
│   │   ├── RetrieverConfig.java
│   │   └── vectorstore/                    #     pgvector 实现
│   └── dto/                                #   AI 专属 DTO
│       └── AiChatRequest.java
│
└── resources/
    ├── prompts/                            # 🎯 本 skill（外置提示词）
    │   ├── customer-support.system.md
    │   └── product-advisor.system.md
    ├── db/migration/                       # 🎯 springboot3-skill
    └── application.yml
```

**核心规则**：
- `ai/tool/` → `modules/*/domain/`（单向，AI 层只读业务层）
- `modules/` 永远不知道 `ai/` 存在（无反向依赖）
- `ai/` 内部禁止直连 MyBatis Mapper（必须经 Service 层）

---

## 6. 协同加载时的 AI 行为契约

当 AI 工具同时加载 springboot3-skill 和本 skill 时，**必须遵守**：

| # | 规则 | 引自 |
|---|------|------|
| 1 | ✅ 先用 springboot3-skill 搭骨架（不能跳） | springboot3-quickstart |
| 2 | ✅ 再用本 skill 加 AI 能力（基于已有骨架） | langchain4j-ai-services |
| 3 | ✅ @Tool 永远调 Service 层（不调 Mapper） | JC-1 |
| 4 | ✅ @MemoryId 永远用业务 userId（不随机） | JC-3 |
| 5 | ✅ 任何 list 接口必须分页 | springboot3 防错点 5 |
| 6 | ✅ 任何返回类型必须是 VO/DTO | springboot3 防错点 1 |
| 7 | ✅ 生产部署前必须过 springboot3-deploy 的 11 项清单 | springboot3-deploy |
| 8 | ❌ 不主动推 Redis（QPS<100 用 Plus 二级缓存） | springboot3 防错点 7 |
| 9 | ❌ 不写 synchronized（虚拟线程 Pin） | 本 skill 18 反模式 |
| 10 | ❌ 不混业务配置和 AI 配置（profile 分离） | springboot3-deploy |

**违反 = 协同失败**。

---

## 7. 虚拟线程安全细则（与 springboot3-skill 对齐）

### 7.1 必须用虚拟线程的场景

| 场景 | 安全性 | 说明 |
|------|--------|------|
| 普通 Chat 调用 | ✅ | HTTP I/O 密集，自动 yield |
| 流式输出（`Flux<String>`） | ✅ | Reactor 链路非阻塞 |
| Embedding 调用 | ✅ | HTTP 为主 |
| Token 计数 | ✅ | 纯计算 |
| 提示词加载（ClassPathResource） | ✅ | 文件 I/O，虚拟线程友好 |

### 7.2 **必须隔离到平台线程池**的场景

| 场景 | 原因 | 实现 |
|------|------|------|
| 文档解析（PDF/HTML/Word） | CPU 密集，钉住虚拟线程 | 隔离 `Executors.newFixedThreadPool(4)` |
| 嵌入模型批量向量化（> 1000 段） | 阻塞 API + 长耗时 | `@Async("documentParsingExecutor")` |
| 长期记忆检索（PGVector 全表扫描） | DB 阻塞 | 异步分页 |

### 7.3 文档解析隔离示例

```java
@Bean("documentParsingExecutor")
public Executor documentParsingExecutor() {
    return Executors.newFixedThreadPool(4);  // 平台线程池
}

@Service
@RequiredArgsConstructor
public class DocumentIngestionService {
    @Qualifier("documentParsingExecutor")
    private final Executor parsingExecutor;

    public void ingest(List<Document> docs) {
        // 解析在平台线程（不钉住虚拟线程）
        parsingExecutor.execute(() -> parseAndEmbed(docs));
    }
}
```

---

## 8. 典型协同场景速查

| 场景 | 协同流程 |
|------|---------|
| **AI 客服机器人** | quickstart → security-jwt（登录）→ crud-gen（用户/会话表）→ ai-services + memory-patterns（@MemoryId=userId）→ deploy |
| **企业知识库 RAG** | quickstart → crud-gen（文档管理）→ rag（向量检索）+ documentParsingExecutor（隔离）→ deploy |
| **AI 增强 CRM** | quickstart → security-jwt（RBAC）→ crud-gen（客户/订单/产品）→ tools-and-mcp（让 AI 查业务数据）→ deploy |
| **AI 实时聊天（高并发）** | quickstart → security-jwt（JWT）→ streaming-sse（SSE） + concurrency-safety（虚拟线程 + Per-Session 锁） |
| **AI Agent 自动化** | quickstart → security-jwt → crud-gen（任务/调度表）→ agents-advanced（多 Agent 编排） |

---

## 9. 协同验证（RED-GREEN-REFACTOR）

### RED 阶段：4 个压力场景

1. **加载后描述 AI 接口让 AI 写 ChatClient** → 必须用 `@AiService` 接口模式（**不**用 `ChatModel.chat()`）
2. **让 AI 写"按用户查订单"的 Tool** → 必须返回 `PageResult<OrderVO>`（**不**返回 `List<Order>`）
3. **让 AI 写 ChatMemory** → 必须用 `userId` 作 `@MemoryId`（**不**用 UUID）
4. **让 AI 写"PDF 解析 + 嵌入"流程** → 必须把解析放平台线程池，嵌入放虚拟线程

### GREEN 阶段：跑 4 个场景验证

每个场景失败 = Agent 改的有漏洞。

### REFACTOR 阶段

- 发现新反模式 → 加到 JC-11、JC-12...
- AI 行为漂移 → 加更严格的 MUST NOT DO
- 版本漂移 → 同步本文件 + springboot3-skill README

---

## 10. 维护协议

**本文件必须与 springboot3-skill 仓库的 README 同步**：

| 变更类型 | 同步方式 |
|---------|---------|
| springboot3-skill 升级 Spring Boot 版本 | 本文件 §1 同步 |
| springboot3-skill 新增防错点 | 本文件 §3 加 JC-x |
| 本 skill 升级 langchain4j | 本文件 §1 同步 + springboot3-skill README 通知 |
| 本 skill 新增反模式 | 本文件 §3 加 JC-x |

**冲突解决原则**：以 springboot3-skill 的稳定版本约束为基线，本 skill 主动适配。
