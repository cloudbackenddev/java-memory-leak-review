# OOM Error Type → Pattern Mapping

When the user reports a specific `OutOfMemoryError` message, use this table to prioritize which patterns to scan first.

---

## Quick Triage Table

| OOM Error Message | Primary Patterns to Check | Memory Region |
|---|---|---|
| `OutOfMemoryError: Java heap space` | A1, A2, A3, A4, A5, A6, B1, B3, B4, D1, F6 | Heap (Young + Old Gen) |
| `OutOfMemoryError: GC overhead limit exceeded` | A1, A2, A3, A4, D1, B1 | Heap (same root cause as above) |
| `OutOfMemoryError: Metaspace` | E1, E2, E5, E6, E7, E8, B7, C8 | Metaspace (native) |
| `OutOfMemoryError: Unable to create new native thread` | F1, F2, E4 | Native (thread stacks) |
| `OutOfMemoryError: Direct buffer memory` | C5 | Direct Buffer (native) |
| `OutOfMemoryError: Requested array size exceeds VM limit` | A6 | Heap |
| `OutOfMemoryError: Kill process or sacrifice child` | All (container exceeded total memory limit) | OS-level (OOM Killer) |
| `OutOfMemoryError: Permgen space` | E1, E2, E5, B7 (Java 7 and below — same as Metaspace) | PermGen (legacy) |
| `OutOfMemoryError: reason stack_trace_with_native_method` | JNI / native code — outside static review scope | JNI (native) |

---

## Detail by OOM Type

### 1. Java Heap Space / GC Overhead Limit Exceeded

**Same root cause** — heap is full, GC can't reclaim enough memory.

**Priority scan order**:
1. **A1** — Unbounded collections in singletons (static maps, growing lists)
2. **A3** — @Cacheable without eviction (default ConcurrentMapCache)
3. **D1** — Hibernate persistence context in batch loops
4. **A4** — `findAll()` loading entire tables
5. **B1** — ThreadLocal not removed (values pile up on pooled threads)
6. **A2** — Controllers holding request state
7. **B8** — Servlet/request objects stored in static or singleton fields
8. **F6** — Multiple ObjectMapper instances (metadata cache duplication)
9. **B4** — Lambdas capturing large objects submitted to executors
10. **A6** — Unvalidated array allocation from external input
11. **B9** — Slow `finalize()` methods backing up the finalizer queue
12. **B10** — `@Scheduled` tasks accumulating state in instance collections
13. **C7** — `HttpSession` storing large objects without expiration
14. **C6** — Beans holding resources (executors, connections) without `@PreDestroy`

### 2. Metaspace

**Root cause** — too many class definitions loaded, or class loaders not unloaded.

**Priority scan order**:
1. **E1** — Prototype-scoped beans generating CGLIB proxy classes per instance
2. **E5** — Dynamic class generation (Groovy, javassist, Reflection proxies)
3. **E2** — Unnecessary starter dependencies loading thousands of classes
4. **C8** — WAR redeployment: non-daemon threads, underegistered JDBC drivers, static vars holding classloader
5. **E8** — Spring DevTools on production classpath (restart classloader accumulation)
6. **B7** — Strong references to ClassLoaders preventing unload

**Static code indicators**:
- `@Scope("prototype")` + `@Autowired`
- `ClassPool.makeClass()`, `javassist` imports
- `Proxy.newProxyInstance()` in loops or per-request
- `new GroovyShell()` / `GroovyClassLoader` creating scripts at runtime
- Excessive `spring-boot-starter-*` in pom.xml (>10 starters)
- Test libraries without `<scope>test</scope>` in pom.xml
- `spring-boot-devtools` without `<optional>true</optional>` in pom.xml
- `new Thread(` with infinite loop and no `@PreDestroy` stop — non-daemon thread holds classloader
- No JDBC driver deregistration in `@PreDestroy` for WAR deployments

### 3. Unable to Create New Native Thread

**Root cause** — too many threads consuming native stack memory (~1MB each).

**Priority scan order**:
1. **F1** — `new Thread()`, unbounded `Executors.newCachedThreadPool()`
2. **F2** — Oversized Tomcat/Undertow default thread pool (200 threads)
3. **E4** — Oversized HikariCP connection pool (each connection may spawn threads)

**Static code indicators**:
- `new Thread(` anywhere in application code
- `Executors.newCachedThreadPool()` or `Executors.newFixedThreadPool()` without queue bounds
- `ExecutorService` created inside `@GetMapping`/`@PostMapping`/request handler methods (per-request pool)
- `@Async` without a custom `ThreadPoolTaskExecutor` bean
- `server.tomcat.threads.max` left at default 200

### 4. Direct Buffer Memory

**Root cause** — `ByteBuffer.allocateDirect()` or NIO framework buffers exhausting off-heap direct memory.

**Priority scan order**:
1. **C5** — Explicit `ByteBuffer.allocateDirect()` calls
2. **C5** — Spring WebClient `DataBuffer` not consumed/released
3. **C5** — RestTemplate → WebClient migration shifting allocation from heap to direct buffer

**Static code indicators**:
- `ByteBuffer.allocateDirect(` in application code
- `WebClient` usage without consuming response bodies
- Missing `-XX:MaxDirectMemorySize` in JVM flags after WebClient migration

### 5. Requested Array Size Exceeds VM Limit

**Root cause** — code attempts to allocate an array larger than `Integer.MAX_VALUE`.

**Priority scan order**:
1. **A6** — Array/buffer size from user input or unchecked arithmetic

**Static code indicators**:
- `new byte[variable]`, `new int[variable]` where `variable` is computed or from external input
- Missing bounds checking before allocation
- Multiplication that could overflow: `width * height * 4` for image buffers

### 6. Kill Process or Sacrifice Child (OOM Killer)

**Root cause** — container/OS total memory exceeded. Could be any combination of heap + native.

This is a catch-all — scan **all groups** with emphasis on:
1. Total heap configuration (`-Xmx` too high for container limit)
2. Thread count (F1, F2)
3. Direct buffers (C5)
4. Metaspace (E1, E2, E5)

**Config indicators**:
- Missing `-XX:+UseContainerSupport` (Java 8u191+)
- Missing `-XX:MaxRAMPercentage` in containerized deployments
- `-Xmx` set higher than ~75% of container memory limit
- `-Xms` != `-Xmx` (heap grows at runtime, may surprise OOM Killer)
