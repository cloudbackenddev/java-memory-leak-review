---
name: java-memory-leak-review
description: >
  Static code review for Java and Spring Boot memory leaks. Use when asked to
  review Java code for memory leaks, find heap issues, audit Spring Boot memory
  usage, check for OOM risks, or when the user mentions memory problems, RAM
  growth, OutOfMemoryError, GC pressure, or heap exhaustion in a Java/Spring
  application — even if they don't say "memory leak" explicitly.
---

# Java / Spring Boot Memory Leak — Static Code Review

Review the codebase by scanning for the leak patterns listed below.
For each finding, report: **file, line, pattern ID, severity (CRITICAL / HIGH / MEDIUM), and a one-line fix suggestion.**

Load detailed bad/good code samples from:
- [references/collections-and-caching.md](references/collections-and-caching.md) — Groups A & B (A1–A6, B1–B10)
- [references/resources-and-lifecycle.md](references/resources-and-lifecycle.md) — Groups C & D (C1–C8, D1–D3)
- [references/spring-config.md](references/spring-config.md) — Groups E & F (E1–E8, F1–F6)

When triaging a specific `OutOfMemoryError` message, use:
- [references/oom-types.md](references/oom-types.md) — Maps each OOM error type → relevant pattern IDs

---

## Review Checklist

Scan the code in this order. Stop and report any match.

### Group A — Unbounded Data Growth

| ID | Pattern | What to grep / look for |
|----|---------|------------------------|
| A1 | **Unbounded collection in singleton bean** | `Map`, `List`, `Set`, `Queue` field in `@Component`/`@Service`/`@Controller` that is **added to but never bounded, evicted, or cleared**. Especially dangerous when `static`. |
| A2 | **Controller or singleton holding request state** | Mutable instance fields (lists, maps, counters) in `@RestController` or `@Component` — singletons accumulate state across all requests. |
| A3 | **@Cacheable without eviction** | `@Cacheable` with no matching Caffeine/EhCache/Redis config that sets `maximumSize` or `expireAfterWrite`. Default `ConcurrentMapCache` = **no eviction**. |
| A4 | **Loading entire tables into memory** | `repository.findAll()` without pagination on tables that can grow large. Also `@Query` returning `List<Entity>` for unbounded result sets. |
| A5 | **Full entity fetch when DTO suffices** | Fetching full entities with eager relationships when only a few fields are needed. Missing DTO projections with `@OneToMany(fetch = EAGER)`. |
| A6 | **Unvalidated array/buffer allocation size** | `new byte[userInput]`, `new int[calculatedSize]`, `ByteBuffer.allocate(size)` where size comes from external input or unchecked calculation. Can trigger `Requested array size exceeds VM limit`. |

### Group B — Object Lifecycle & References

| ID | Pattern | What to grep / look for |
|----|---------|------------------------|
| B1 | **ThreadLocal not removed** | `ThreadLocal.set()` without `remove()` in `finally`. In thread pools, values leak across requests. |
| B2 | **MDC / logging context not cleared** | `MDC.put()` without `MDC.remove()` or `MDC.clear()` in finally. Storing large objects in MDC compounds the leak. |
| B3 | **Listener / callback never unregistered** | `EventBus.register()`, `addListener()`, `subscribe()`, `@EventListener` beans that accumulate state. |
| B4 | **Lambda / closure capturing large objects** | Lambdas passed to `executor.submit()`, `CompletableFuture`, `@Async` that capture large byte arrays or request-scoped objects. |
| B5 | **Mutable keys in Map/Set** | Objects used as `HashMap`/`HashSet` keys whose `hashCode()`/`equals()` depend on mutable fields. Mutation after insertion makes entries unreachable. |
| B6 | **Anonymous/inner class holding outer reference** | Non-static inner classes implicitly hold a reference to the outer class. If the inner instance outlives the outer (e.g., stored in executor, scheduler, collection), the outer cannot be GC'd. |
| B7 | **Strong references to ClassLoaders** | `static List<ClassLoader>` or similar — prevents classloader GC in plugin/hot-reload scenarios, causing Metaspace leaks. Use `WeakReference<ClassLoader>`. |
| B8 | **Storing servlet/request objects in static or long-lived fields** | `static HttpServletRequest`, `HttpSession`, or `SecurityContext` in singleton beans or async tasks. Pins the entire request object graph (headers, body, session attributes, auth) in heap long after the HTTP response is sent. |
| B9 | **Slow or blocking finalize() methods** | Classes overriding `finalize()` with I/O, network calls, or locks. The single JVM finalizer thread backs up, leaving large objects queued in heap through multiple GC cycles before reclaim. |
| B10 | **@Scheduled tasks accumulating state** | `@Scheduled` methods calling `.add()`/`.put()` on an instance-level collection with no eviction or removal. Runs indefinitely — small additions per tick compound into large leaks over hours. |

### Group C — Resource Leaks

| ID | Pattern | What to grep / look for |
|----|---------|------------------------|
| C1 | **Unclosed JDBC resources** | `Connection`, `PreparedStatement`, `ResultSet` obtained but not in try-with-resources. Also check for unclosed PreparedStatements in legacy code (HikariCP `cachePrepStmts` compounds this). |
| C2 | **Unclosed I/O streams** | `InputStream`, `OutputStream`, `Reader`, `Writer` opened without try-with-resources or finally close. |
| C3 | **Unclosed sessions / entity managers** | `Session`, `EntityManager`, `Channel` obtained manually but not closed in finally. |
| C4 | **WebSocket / SSE connections not cleaned up** | `WebSocketSession`, `SseEmitter` stored in collections without removal on disconnect/timeout. |
| C5 | **Direct ByteBuffer allocation without release** | `ByteBuffer.allocateDirect()` without cleanup. Also WebClient/Netty `DataBuffer` leaks. **Caution**: migrating from `RestTemplate` to `WebClient` shifts allocation from heap to Direct Buffer — monitor `-XX:MaxDirectMemorySize`. |
| C6 | **Bean holding resources without @PreDestroy cleanup** | `@PostConstruct` acquires `ExecutorService`, `Connection`, `Channel`, or file handles with no matching `@PreDestroy` to release them. Resources leak on Spring context shutdown. |
| C7 | **HttpSession storing large objects without expiration** | `session.setAttribute()` storing `List`, `byte[]`, entities, or large objects. No `removeAttribute()`/`invalidate()` on logout. Default 30-min timeout × concurrent users = large heap footprint. |
| C8 | **Classloader leak on WAR redeployment** | Non-daemon threads, underegistered JDBC drivers, or static vars holding webapp classloader references. On each redeploy, old `WebappClassLoader` + all app classes stay in Metaspace. |

### Group D — Hibernate / JPA

| ID | Pattern | What to grep / look for |
|----|---------|------------------------|
| D1 | **Persistence context bloat** | `entityManager.persist()` / `session.save()` in loop inside `@Transactional` without periodic `flush()` + `clear()`. First-level cache holds every entity. |
| D2 | **Unnecessary second-level cache** | Hibernate L2 cache enabled (`use_second_level_cache: true`) for entities that update frequently — stale entries pile up with no benefit. |
| D3 | **Missing @Transactional(readOnly=true)** | Read-only queries without `readOnly = true` — Hibernate tracks dirty state for every entity loaded, wasting memory. |

### Group E — Spring Boot Configuration

| ID | Pattern | What to grep / look for |
|----|---------|------------------------|
| E1 | **Prototype-scoped beans + CGLIB proxy explosion** | `@Scope("prototype")` on a bean `@Autowired` into a singleton. Each instance generates CGLIB proxy classes in Metaspace — never GC'd. |
| E2 | **Unused dependencies loading thousands of classes** | Unnecessary `spring-boot-starter-*` in `pom.xml`/`build.gradle`. Test libraries without `<scope>test</scope>`. Each starter pulls transitive deps that load classes into Metaspace. Run `mvn dependency:tree` and question each. |
| E3 | **Actuator hoarding data in memory** | Spring Actuator storing HTTP traces (`management.trace.http.enabled=true`) or metrics history in memory by default. No `management.endpoints.enabled-by-default=false` means all endpoints active. |
| E4 | **Oversized connection pool** | HikariCP `spring.datasource.hikari.maximum-pool-size` left at default (10) across many pods — each connection consumes memory. Tune to actual concurrent query load. |
| E5 | **Dynamic class generation at runtime** | Groovy scripts, `javassist`, `Reflection.newProxyInstance()`, heavy CGLIB usage generating classes at runtime. Each class consumes Metaspace and is rarely unloaded. → `OutOfMemoryError: Metaspace`. |
| E6 | **Beans loaded at startup that are never used** | Heavy `@Service`/`@Component` beans doing expensive work in constructors (loading files, building caches). No `spring.main.lazy-initialization=true` or `@Lazy` on rarely-used beans. |
| E7 | **Loading heavy beans when feature is disabled** | `@Configuration`/`@Bean` for optional features (analytics, reporting, integrations) with no `@ConditionalOnProperty`, `@ConditionalOnClass`, or `@Profile` guard. Bean loads even when the feature toggle is off. |
| E8 | **Spring DevTools enabled in production** | `spring-boot-devtools` on production classpath without `<optional>true</optional>`. Restart classloader accumulates loaded classes and holds references preventing GC. → `OutOfMemoryError: Metaspace`. |

### Group F — Threads & Logging

| ID | Pattern | What to grep / look for |
|----|---------|------------------------|
| F1 | **Unmanaged thread creation** | `new Thread()`, `Executors.newCachedThreadPool()` without bounds, `@Async` without custom executor. Also `ExecutorService` created inside request handlers (per-request pool creation) — never shut down, threads accumulate. Each thread ≈ 1MB native stack. |
| F2 | **Oversized Tomcat thread pool** | Default `server.tomcat.threads.max=200` when actual concurrency is much lower. Each idle thread wastes ~1MB. |
| F3 | **Excessive payload logging** | Filters/interceptors logging full request/response bodies via `request.getInputStream()`. Spikes heap under load. |
| F4 | **DEBUG logging in production** | `logging.level.root=DEBUG` or Hibernate SQL logging at DEBUG — creates massive String object churn and GC pressure. |
| F5 | **Oversized Logback async queue** | `<queueSize>5000</queueSize>` in Logback `AsyncAppender` — thousands of log messages buffered in heap. Use ≤ 512. |
| F6 | **Multiple ObjectMapper instances** | `new ObjectMapper()` in each service class. Each instance caches class metadata separately — duplicated across N services. Use a shared `@Bean`. |

---

## Review Procedure

1. **Grep phase** — Search for the keywords/annotations listed in the tables above across all `.java`, `.yml`, `.properties`, `.xml` files.
2. **Context check** — For each hit, read surrounding code to confirm the anti-pattern.
3. **Severity assignment**:
   - **CRITICAL** — Will definitely leak (e.g., static unbounded map, ThreadLocal without remove, unclosed Connection)
   - **HIGH** — Very likely to leak under production load (e.g., @Cacheable without config, findAll on large table, prototype scope + CGLIB)
   - **MEDIUM** — Potential issue depending on usage (e.g., eager fetch, large payload logging, oversized thread pool)
4. **Report** — Output a markdown table: `File | Line | Pattern | Severity | Finding | Fix`.
5. **Summary** — Count findings by severity and group. Recommend top 3 fixes by impact.
6. **OOM triage** — If the user reports a specific `OutOfMemoryError` message, consult [references/oom-types.md](references/oom-types.md) to prioritize which patterns to scan first.
