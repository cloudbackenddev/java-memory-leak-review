# Group E & F — Spring Configuration, Threads & Logging

Detailed code samples for patterns E1–E8 and F1–F6.

---

## E1 — Prototype-Scoped Beans + CGLIB Proxy Explosion

### ❌ Leaky — Metaspace Explosion
```java
@Configuration
public class ServiceConfig {
    @Bean
    @Scope("prototype")  // new instance on every injection point
    public UserService userService() {
        return new UserService();
    }
}

@Service
public class OrderService {
    @Autowired
    private UserService userService;  // new proxy class generated each time
}
```

Combined with `@Transactional`, `@Cacheable`, `@Async` on the prototype bean → each instance generates CGLIB proxy classes in Metaspace that are **never garbage collected**.

50 requests/sec × prototype beans with 4 proxied methods = 200 proxy classes/sec in Metaspace.

### ✅ Fixed
```java
@Service  // default singleton scope — one instance, one proxy
public class UserService {
    private final UserRepository userRepository;

    // Constructor injection — immutable, explicit dependencies
    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
}
```

**Red flags to grep for**:
- `@Scope("prototype")` combined with `@Autowired`
- `@Scope("request")` on beans with CGLIB-proxied methods
- Metaspace growing over time in monitoring
- Many `$$EnhancerBySpringCGLIB$$` classes in heap dumps

---

## E2 — Unnecessary Dependencies Loading Thousands of Classes

### ❌ Wasteful
```xml
<!-- pom.xml — 26 starters, most unused -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
<!-- ... 23 more starters pulling transitive deps we never use -->
<!-- Result: 18,000+ classes loaded → 1GB+ Metaspace -->

<!-- Test libraries without test scope — loaded into production classpath -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <!-- missing: <scope>test</scope> — loads Mockito, AssertJ, etc. into production -->
</dependency>
```

### ✅ Fixed
```xml
<!-- Only include what you use. Exclude unused transitive deps. -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>

<!-- Always scope test dependencies to test -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
```

**How to audit**: Run `mvn dependency:tree` or `gradle dependencies`. For each dependency, ask: "Do we use this?" Remove unused starters. Exclude transitive deps pulled in but never called.

**What to look for**: More than ~10 `spring-boot-starter-*` entries in `pom.xml`. Starters for features not used (mail, websocket, batch, integration, oauth2-client, etc.). Test libraries (`spring-boot-starter-test`, `mockito-core`, `assertj-core`) without `<scope>test</scope>`. Each one loads autoconfiguration classes + their dependencies.

---

## E3 — Actuator Hoarding Data in Memory

### ❌ Wasteful
```properties
# application.properties — stores HTTP traces and all metrics in memory
management.endpoints.web.exposure.include=*
management.trace.http.enabled=true
```

### ✅ Fixed
```properties
# application.properties
management.endpoints.enabled-by-default=false
management.endpoint.health.enabled=true
management.endpoint.health.show-details=when-authorized
management.endpoints.web.exposure.include=health,info,metrics
management.metrics.export.simple.enabled=false
management.trace.http.enabled=false
```

**What to look for**: `management.endpoints.web.exposure.include=*` or `management.trace.http.enabled=true` in config. Also `management.metrics.export.simple.enabled=true` (default) when external metrics system is in use. No `management.endpoints.enabled-by-default=false` means all endpoints are active and consuming memory.

---

## E4 — Oversized Connection Pool

### ❌ Wasteful
```properties
# application.properties — HikariCP defaults, often oversized
spring.datasource.hikari.maximum-pool-size=10
spring.datasource.hikari.minimum-idle=10
# 8 pods x 10 connections = 80 DB connections for a service handling 50 req/s
# Each connection consumes memory for buffers, caches, statement objects
```

### ✅ Fixed
```properties
# application.properties
spring.datasource.hikari.maximum-pool-size=5
spring.datasource.hikari.minimum-idle=2
spring.datasource.hikari.connection-timeout=20000
spring.datasource.hikari.idle-timeout=300000
spring.datasource.hikari.max-lifetime=1800000
```

**What to look for**: Default HikariCP settings in a multi-pod deployment. Calculate: `pods × max-pool-size` should be ≤ database's max connections. Oversized pools waste memory on idle connections.

---

## F1 — Unmanaged Thread Creation

### ❌ Leaky
```java
// Unbounded thread creation — each thread ≈ 1MB native stack
new Thread(() -> processAsync(data)).start();

// Unbounded pool — creates new thread for every task if all are busy
ExecutorService pool = Executors.newCachedThreadPool();
```

```java
// Thread pool created per-request — new pool on every HTTP call, never shut down
@RestController
public class ReportController {
    @GetMapping("/report")
    public String generateReport() {
        // New pool created for EVERY request — threads accumulate, never cleaned up
        ExecutorService pool = Executors.newFixedThreadPool(5);
        pool.submit(() -> buildSection1());
        pool.submit(() -> buildSection2());
        // pool.shutdown() missing — 5 threads leaked per request
        return "done";
    }
}
```

### ✅ Fixed
```java
@Bean
public Executor taskExecutor() {
    ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
    executor.setCorePoolSize(5);
    executor.setMaxPoolSize(20);
    executor.setQueueCapacity(100);
    executor.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
    executor.setThreadNamePrefix("async-");
    return executor;
}
```

The `CallerRunsPolicy` throttles the caller instead of creating more threads or dropping tasks.

**What to look for**:
- `new Thread(` anywhere in application code
- `Executors.newCachedThreadPool()`, `Executors.newFixedThreadPool()` in application code (not in `@Bean` methods)
- `ExecutorService` created inside `@GetMapping`, `@PostMapping`, or any request-handling method — thread pools must be singletons, not per-request
- `@Async` without a custom executor bean
- `Executors.newFixedThreadPool()` with unbounded `LinkedBlockingQueue` — the queue grows without limit even if thread count is fixed
- Thread pool creation without a corresponding `shutdown()` — leaked pools keep threads alive indefinitely
- `ExecutorService` fields in `@Component`/`@Service` beans with no `@PreDestroy` calling `shutdown()` — threads stay alive after Spring context closes

---

## F2 — Oversized Tomcat/Undertow Thread Pool

### ❌ Wasteful
```properties
# application.properties — Spring Boot default for Tomcat
server.tomcat.threads.max=200
server.tomcat.threads.min-spare=10
# For a service handling 20 concurrent requests, 180 threads are idle and wasting memory
```

### ✅ Fixed
```properties
# application.properties — tuned to actual load
server.tomcat.threads.max=50
server.tomcat.threads.min-spare=10
```

**What to look for**: Default `server.tomcat.threads.max=200` or no thread pool configuration at all. Compare with actual peak concurrent requests. Also check `spring.task.execution.pool` settings for `@Async` executors.

---

## F3 — Excessive Payload Logging

### ❌ Leaky
```java
@Component
public class RequestLoggingFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest request,
            HttpServletResponse response, FilterChain chain) {
        String body = IOUtils.toString(request.getInputStream());  // entire body in heap
        log.info("Request body: {}", body);  // 10MB file upload = 10MB String on heap
        chain.doFilter(request, response);
    }
}
```

### ✅ Fixed
```java
@Component
public class RequestLoggingFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest request,
            HttpServletResponse response, FilterChain chain) {
        log.info("Incoming: {} {} [{}B]",
            request.getMethod(),
            request.getRequestURI(),
            request.getContentLength());  // log metadata only
        chain.doFilter(request, response);
    }
}
```

**What to look for**: Filters/interceptors calling `request.getInputStream()`, `request.getReader()`, `response.getOutputStream()` to capture full bodies. Check for `CommonsRequestLoggingFilter` with `setIncludePayload(true)`.

---

## F4 — DEBUG Logging in Production

### ❌ Wasteful
```properties
# application.properties — someone enabled this during a bug hunt and forgot to revert
logging.level.root=DEBUG
logging.level.org.hibernate.SQL=DEBUG
logging.level.org.hibernate.type.descriptor.sql=TRACE
# Every SQL query, every parameter binding, every framework operation logged
# Massive String object creation -> GC pressure -> memory spikes
```

### ✅ Fixed
```properties
# application.properties
logging.level.root=INFO
logging.level.com.yourcompany=INFO
logging.level.org.hibernate.SQL=WARN
logging.level.org.hibernate.type.descriptor.sql=WARN
```

**What to look for**: `logging.level.root=DEBUG` or `logging.level.org.hibernate=DEBUG` in `application.properties` for production profiles. Also check `logback.xml` / `log4j2.xml` for DEBUG root levels.

---

## F5 — Oversized Logback Async Queue

### ❌ Wasteful
```xml
<!-- logback.xml — someone copy-pasted this from Stack Overflow -->
<appender name="ASYNC" class="ch.qos.logback.classic.AsyncAppender">
    <queueSize>5000</queueSize>  <!-- 5000 log messages buffered in heap! -->
    <appender-ref ref="CONSOLE" />
</appender>
```

### ✅ Fixed
```xml
<appender name="ASYNC" class="ch.qos.logback.classic.AsyncAppender">
    <queueSize>256</queueSize>          <!-- reasonable buffer -->
    <discardingThreshold>0</discardingThreshold>  <!-- don't silently drop -->
    <appender-ref ref="CONSOLE" />
</appender>
```

**What to look for**: `<queueSize>` values > 512 in `logback.xml` or `logback-spring.xml`. Each queued message holds the full log event + any attached objects in memory.

---

## F6 — Multiple ObjectMapper Instances

### ❌ Wasteful
```java
@Service
public class UserService {
    // Each instance caches class metadata, reflection info, serializers/deserializers
    private ObjectMapper mapper = new ObjectMapper();  // duplicated per service
}

@Service
public class OrderService {
    private ObjectMapper mapper = new ObjectMapper();  // another copy of all caches
}

// 20 service classes × ObjectMapper metadata cache = 400MB+ wasted
```

### ✅ Fixed
```java
@Configuration
public class JacksonConfig {
    @Bean
    public ObjectMapper objectMapper() {
        return new ObjectMapper()
            .setSerializationInclusion(JsonInclude.Include.NON_NULL)
            .disable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES);
    }
}

@Service
public class UserService {
    private final ObjectMapper mapper;  // shared singleton bean

    public UserService(ObjectMapper mapper) {
        this.mapper = mapper;
    }
}
```

Spring Boot auto-configures an `ObjectMapper` bean — just inject it instead of `new ObjectMapper()`.

**What to look for**: `new ObjectMapper()` anywhere in service/controller/component classes. Each instance builds its own internal cache of class introspection results, serializers, and type metadata — duplicated across every instance.

---

## E5 — Dynamic Class Generation at Runtime

### ❌ Leaky — Metaspace Exhaustion
```java
// Groovy scripts compiled per-request — each creates a new class in Metaspace
@Service
public class RuleEngine {
    public Object evaluate(String groovyScript) {
        GroovyShell shell = new GroovyShell();  // new classloader per invocation
        return shell.evaluate(groovyScript);     // new class generated every call
    }
}
```

```java
// javassist creating classes in a loop
ClassPool classPool = ClassPool.getDefault();
for (int i = 0; i < 10000; i++) {
    String className = "com.app.Dynamic" + UUID.randomUUID();
    classPool.makeClass(className).toClass();  // 10K classes in Metaspace
}
```

```java
// Reflection proxy created per-request
public <T> T createProxy(Class<T> iface, InvocationHandler handler) {
    return (T) Proxy.newProxyInstance(
        iface.getClassLoader(),
        new Class[]{iface},
        handler);  // safe in small numbers, but watch for per-request creation patterns
}
```

### ✅ Fixed
```java
// Cache compiled Groovy scripts — reuse the same class
@Service
public class RuleEngine {
    private final GroovyShell shell = new GroovyShell();
    private final Map<String, Script> cache = new ConcurrentHashMap<>();

    public Object evaluate(String scriptText) {
        Script script = cache.computeIfAbsent(scriptText, shell::parse);
        return script.run();  // reuses compiled class
    }
}
```

```java
// For javassist — check if class already exists before creating
CtClass existing = classPool.getOrNull(className);
if (existing == null) {
    existing = classPool.makeClass(className);
}
```

**What to look for**:
- `new GroovyShell()` or `new GroovyClassLoader()` created per-request or in loops
- `ClassPool.makeClass()` / `javassist` imports without caching
- `Proxy.newProxyInstance()` in hot paths (per-request, per-iteration)
- Any code that dynamically generates class names with `UUID` or counters
- Heavy use of `CGLIB`, `ByteBuddy`, or ASM in application code (vs framework-managed)
- `Class.forName()`, `getDeclaredMethods()`, `getDeclaredFields()` called repeatedly in hot paths — each call can trigger class loading and metadata allocation in Metaspace

**OOM result**: `OutOfMemoryError: Metaspace` — classes loaded into Metaspace are rarely unloaded by the JVM unless the ClassLoader that loaded them is GC'd.

---

## E6 — Beans Loaded at Startup That Are Never Used

### ❌ Wasteful
```java
// Default Spring Boot behaviour — ALL beans initialised eagerly at startup
// Beans for rarely-used features (batch jobs, report generators, admin tools)
// consume memory from the moment the app starts, even if never called

@Service
public class MonthlyReportGenerator {
    // Loads 50MB of template data in constructor — used once a month
    public MonthlyReportGenerator() {
        this.templateData = loadAllTemplates();  // 50MB allocated at startup
    }
}
```

### ✅ Fixed — Global lazy init
```properties
# application.properties
spring.main.lazy-initialization=true
# All beans deferred until first use — reduces startup memory footprint
```

### ✅ Fixed — Selective @Lazy on heavy beans
```java
@Service
@Lazy  // only initialised when first injected/called
public class MonthlyReportGenerator {
    public MonthlyReportGenerator() {
        this.templateData = loadAllTemplates();
    }
}
```

**What to look for**: No `spring.main.lazy-initialization=true` in `application.properties` for applications with many beans that are only used in specific scenarios (batch, admin, reporting). Also look for heavy `@Service`/`@Component` constructors doing expensive work (loading files, building caches, opening connections) — these run at startup for every bean.

**Caution**: Global lazy init can mask circular dependency errors until runtime. Prefer selective `@Lazy` on known heavy beans.

---

## E7 — Loading Heavy Beans When Feature Is Disabled

### ❌ Wasteful
```java
// AnalyticsProcessor loads 100MB+ of model data — but analytics is disabled in most envs
@Configuration
public class AnalyticsConfig {
    @Bean
    public AnalyticsProcessor processor() {
        return new AnalyticsProcessor();  // always loaded, even when feature is off
    }
}
```

```properties
# application.properties — feature is disabled but bean still loads
features.advanced-analytics=false
```

### ✅ Fixed
```java
@ConditionalOnProperty(
    name = "features.advanced-analytics",
    havingValue = "true"
)
@Configuration
public class AnalyticsConfig {
    @Bean
    public AnalyticsProcessor processor() {
        return new AnalyticsProcessor();  // only loaded when feature is enabled
    }
}
```

**What to look for**: `@Configuration` or `@Bean` methods for optional features (analytics, reporting, integrations, admin tools) with no `@ConditionalOnProperty`, `@ConditionalOnClass`, or `@Profile` guard. If the feature has a toggle in `application.properties` but the bean loads unconditionally, it's wasting memory in every environment where the feature is off.

---

## E8 — Spring DevTools Enabled in Production

### ❌ Leaky
```properties
# application.properties — DevTools left enabled in production build
# (no explicit disable, and spring-boot-devtools is on the classpath)
```

```xml
<!-- pom.xml — DevTools included without optional flag -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-devtools</artifactId>
    <!-- missing: <optional>true</optional> -->
    <!-- missing: <scope>runtime</scope> with profile exclusion -->
</dependency>
```

**What happens**: Spring Boot DevTools uses a **restart classloader** that reloads application classes on change. In production, this classloader is active but never triggers a clean restart — it accumulates loaded classes and holds references that prevent the base classloader from being GC'd. Each hot-reload cycle in a long-running process leaks the previous classloader and all its classes into Metaspace.

### ✅ Fixed
```xml
<!-- pom.xml — mark as optional so it's excluded from production fat-jar -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-devtools</artifactId>
    <optional>true</optional>
</dependency>
```

```properties
# application-prod.properties — explicit disable for production profile
spring.devtools.restart.enabled=false
spring.devtools.livereload.enabled=false
```

**What to look for**:
- `spring-boot-devtools` in `pom.xml`/`build.gradle` without `<optional>true</optional>` or `scope=runtime` scoped to dev profile only
- No `spring.devtools.restart.enabled=false` in production `application.properties` or `application-prod.properties`
- Production deployments using fat-JARs that include DevTools on the classpath
