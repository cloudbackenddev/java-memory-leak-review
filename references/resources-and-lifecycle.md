# Group C & D — Resource Leaks & Hibernate/JPA

Detailed code samples for patterns C1–C8 and D1–D3.

---

## C1 — Unclosed JDBC Resources

### ❌ Leaky
```java
Connection conn = dataSource.getConnection();
PreparedStatement ps = conn.prepareStatement("SELECT * FROM users WHERE id = ?");
ps.setString(1, userId);
ResultSet rs = ps.executeQuery();
// exception here → conn, ps, rs never closed
// With HikariCP cachePrepStmts=true, unclosed PreparedStatements pile up in the pool cache
```

### ✅ Fixed
```java
try (Connection conn = dataSource.getConnection();
     PreparedStatement ps = conn.prepareStatement("SELECT * FROM users WHERE id = ?")) {
    ps.setString(1, userId);
    try (ResultSet rs = ps.executeQuery()) {
        // process results
    }
}
```

### HikariCP-specific gotcha
If using `cachePrepStmts=true` and PreparedStatements are leaked (not closed), the cache grows indefinitely. Fix:
```properties
# application.properties — disable if leaking, or ensure all statements are closed
spring.datasource.hikari.data-source-properties.cachePrepStmts=false
```

**What to look for**: `dataSource.getConnection()`, `conn.prepareStatement()`, `conn.createStatement()` — verify they're in try-with-resources. Check `application.yml` for `cachePrepStmts: true` combined with legacy code that doesn't close statements.

---

## C2 — Unclosed I/O Streams

### ❌ Leaky
```java
InputStream is = new FileInputStream("data.csv");
BufferedReader reader = new BufferedReader(new InputStreamReader(is));
String line = reader.readLine();
// exception or early return → stream never closed
```

### ✅ Fixed
```java
try (BufferedReader reader = new BufferedReader(
        new InputStreamReader(new FileInputStream("data.csv")))) {
    String line = reader.readLine();
    // process
}
```

**What to look for**: `new FileInputStream`, `new FileOutputStream`, `new BufferedReader`, `getClass().getResourceAsStream()` — verify try-with-resources wrapping.

---

## C3 — Unclosed Sessions / Entity Managers

### ❌ Leaky
```java
Session session = sessionFactory.openSession();
// manual query
List<User> users = session.createQuery("FROM User", User.class).list();
// session never closed — holds 1st-level cache + JDBC connection
```

```java
EntityManager em = emf.createEntityManager();
// used but never closed
```

### ✅ Fixed
```java
try (Session session = sessionFactory.openSession()) {
    List<User> users = session.createQuery("FROM User", User.class).list();
}
```

**What to look for**: `sessionFactory.openSession()`, `emf.createEntityManager()` — verify they're closed. Spring-managed `@PersistenceContext` EntityManagers are handled automatically, but manual creation is not.

---

## C4 — WebSocket / SSE Connections Not Cleaned Up

### ❌ Leaky
```java
@Component
public class WebSocketHandler extends TextWebSocketHandler {
    private final Set<WebSocketSession> sessions = ConcurrentHashMap.newKeySet();

    @Override
    public void afterConnectionEstablished(WebSocketSession session) {
        sessions.add(session);  // never removed on disconnect
    }
}
```

### ✅ Fixed
```java
@Override
public void afterConnectionEstablished(WebSocketSession session) {
    sessions.add(session);
}

@Override
public void afterConnectionClosed(WebSocketSession session, CloseStatus status) {
    sessions.remove(session);  // cleanup on disconnect
}
```

For `SseEmitter`:
```java
SseEmitter emitter = new SseEmitter(30_000L);  // 30s timeout
emitter.onTimeout(emitter::complete);
emitter.onCompletion(() -> emitters.remove(emitter));
emitter.onError(e -> emitters.remove(emitter));
```

**What to look for**: `WebSocketSession` or `SseEmitter` stored in collections without removal in `afterConnectionClosed` / `onCompletion` / `onTimeout`.

---

## C5 — Direct ByteBuffer Allocation Without Release

### ❌ Leaky
```java
ByteBuffer buffer = ByteBuffer.allocateDirect(1024 * 1024);  // 1MB off-heap
// used but never explicitly cleaned — relies on GC + Cleaner
// under rapid allocation, GC can't keep up → OutOfMemoryError: Direct buffer memory
```

### ✅ Fixed
```java
// Prefer heap buffers unless I/O performance demands direct
ByteBuffer buffer = ByteBuffer.allocate(1024 * 1024);  // heap, GC-managed
```

In Spring WebClient / WebFlux — ensure response bodies are always consumed:
```java
// ❌ Leaky — response body DataBuffers never released
webClient.get().uri("/data").retrieve().toBodilessEntity();  // if body exists, it leaks

// ✅ Fixed — always consume or release
webClient.get().uri("/data").retrieve()
    .bodyToMono(String.class)
    .subscribe();
```

**What to look for**: `ByteBuffer.allocateDirect()` in application code. In WebFlux apps, look for `DataBuffer` objects not consumed — these use direct memory under the hood.

---

## D1 — Hibernate Persistence Context Bloat

### ❌ Leaky
```java
@Transactional
public void importData(List<Item> items) {
    for (Item item : items) {
        entityManager.persist(item);
        // 1st-level cache holds EVERY persisted entity in this transaction
        // 100K items = 100K objects pinned in memory for the entire tx
    }
}
```

### ✅ Fixed
```java
@Transactional
public void importData(List<Item> items) {
    int batchSize = 50;
    for (int i = 0; i < items.size(); i++) {
        entityManager.persist(items.get(i));
        if (i > 0 && i % batchSize == 0) {
            entityManager.flush();   // write to DB
            entityManager.clear();   // release 1st-level cache
        }
    }
    entityManager.flush();
}
```

**What to look for**: `entityManager.persist()` / `session.save()` / `repository.save()` inside loops within `@Transactional`. No `flush()` + `clear()` = unbounded persistence context.

---

## D2 — Unnecessary Hibernate Second-Level Cache

### ❌ Wasteful
```properties
# application.properties
spring.jpa.properties.hibernate.cache.use_second_level_cache=true
spring.jpa.properties.hibernate.cache.region.factory_class=org.hibernate.cache.ehcache.EhCacheRegionFactory
```

```java
@Entity
@Cacheable
@org.hibernate.annotations.Cache(usage = CacheConcurrencyStrategy.READ_WRITE)
public class Order {
    // Updated every few minutes — cache is always stale
    // Entities pile up in L2 cache consuming heap
}
```

### ✅ Fixed
```properties
# application.properties
spring.jpa.properties.hibernate.cache.use_second_level_cache=false
```

Or selectively disable for frequently-updated entities while keeping it for truly static reference data.

**What to look for**: `use_second_level_cache: true` in config + `@Cacheable` / `@Cache` on entities that are updated frequently. Duplicate caching if Redis/external cache is also used (cache the same data twice).

---

## D3 — Missing @Transactional(readOnly = true)

### ❌ Wasteful
```java
@Transactional  // read-write mode — Hibernate tracks dirty state for every entity
public List<User> getAllUsers() {
    return userRepository.findAll();
    // Hibernate keeps a copy of each entity's original state for change detection
    // On a large result set, this doubles memory usage
}
```

### ✅ Fixed
```java
@Transactional(readOnly = true)  // Hibernate skips dirty checking — less memory
public List<User> getAllUsers() {
    return userRepository.findAll();
}
```

**What to look for**: `@Transactional` (without `readOnly = true`) on methods that only read data. Especially impactful when loading large collections.

---

## C6 — Bean Holding Resources Without @PreDestroy Cleanup

### ❌ Leaky
```java
@Component
public class ReportScheduler {
    private ScheduledExecutorService scheduler;
    private Connection reportingDbConnection;

    @PostConstruct
    public void init() {
        scheduler = Executors.newScheduledThreadPool(2);
        reportingDbConnection = dataSource.getConnection();
        // Resources acquired at startup — but never released when Spring shuts down
    }
    // No @PreDestroy — scheduler threads and DB connection leak on context shutdown
}
```

```java
@Component
public class MetricsCollector {
    private final List<Closeable> openHandles = new ArrayList<>();

    public void registerHandle(Closeable handle) {
        openHandles.add(handle);  // accumulates, never closed
    }
    // No @PreDestroy to close handles on shutdown
}
```

### ✅ Fixed
```java
@Component
public class ReportScheduler {
    private ScheduledExecutorService scheduler;
    private Connection reportingDbConnection;

    @PostConstruct
    public void init() throws SQLException {
        scheduler = Executors.newScheduledThreadPool(2);
        reportingDbConnection = dataSource.getConnection();
    }

    @PreDestroy
    public void cleanup() throws SQLException {
        if (scheduler != null) {
            scheduler.shutdown();
            try {
                if (!scheduler.awaitTermination(5, TimeUnit.SECONDS)) {
                    scheduler.shutdownNow();
                }
            } catch (InterruptedException e) {
                scheduler.shutdownNow();
                Thread.currentThread().interrupt();
            }
        }
        if (reportingDbConnection != null && !reportingDbConnection.isClosed()) {
            reportingDbConnection.close();
        }
    }
}
```

**What to look for**:
- `@PostConstruct` methods that open connections, create executors, start threads, or acquire file handles — check whether a matching `@PreDestroy` exists
- `@Component`/`@Service` beans that implement `InitializingBean` (`afterPropertiesSet()`) without implementing `DisposableBean` (`destroy()`)
- `ExecutorService`, `ScheduledExecutorService`, `Connection`, `Channel`, `InputStream` fields in Spring beans with no `@PreDestroy` or `implements DisposableBean`
- Beans that call `executor.submit()` or `scheduler.scheduleAtFixedRate()` in `@PostConstruct` but have no shutdown logic

---

## C7 — HttpSession Storing Large Objects Without Expiration

### ❌ Leaky
```java
@GetMapping("/search")
public List<Result> search(@RequestParam String query, HttpSession session) {
    List<Result> results = searchService.search(query);
    session.setAttribute("lastResults", results);  // entire result set stored in session
    // Session lives until timeout (default 30 min) — results pinned in heap
    return results;
}
```

```java
// Storing large domain objects or byte arrays in session
session.setAttribute("reportData", largeReport);      // 5MB report object
session.setAttribute("uploadedFile", fileBytes);      // entire file in session
session.setAttribute("userProfile", fullUserEntity);  // entity with lazy collections
```

```java
// Default session timeout — 30 minutes of large objects per active user
// 1000 concurrent users × 5MB session data = 5GB heap just for sessions
```

### ✅ Fixed
```java
@GetMapping("/search")
public List<Result> search(@RequestParam String query, HttpSession session) {
    List<Result> results = searchService.search(query);
    // Store only a reference ID, not the data itself
    String cacheKey = cacheService.store(results);
    session.setAttribute("lastResultsKey", cacheKey);  // just a String
    return results;
}
```

```java
// Set short session timeout for memory-sensitive apps
// In application.properties:
// server.servlet.session.timeout=5m
```

```java
// Explicitly remove session attributes when no longer needed
session.removeAttribute("reportData");

// Or invalidate the session when the user logs out
session.invalidate();
```

**What to look for**:
- `session.setAttribute(key, largeObject)` where the value is a `List`, `byte[]`, entity object, or any object with nested collections
- No corresponding `session.removeAttribute()` or `session.invalidate()` in logout/completion handlers
- `server.servlet.session.timeout` not set or set to a large value (default is 30 minutes)
- Multiple session attributes accumulating across requests without cleanup — each active user session holds all of them simultaneously

---

## C8 — Classloader Leak on WAR Redeployment

### ❌ Leaky
```java
// JDBC driver registered at startup but never deregistered on shutdown
// DriverManager holds a strong reference to the driver, which was loaded
// by the webapp classloader — preventing the classloader from being GC'd

@SpringBootApplication
public class MyApplication {
    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
        // Driver registered automatically by JDBC 4.0 SPI — never deregistered
    }
}
// On undeploy: WebappClassLoader → Driver → DriverManager (GC root)
// → classloader cannot be collected → all app classes stay in Metaspace
```

```java
// Background thread started at startup, never stopped on shutdown
// Thread holds a reference to its context classloader (the webapp classloader)
@Component
public class BackgroundPoller {
    @PostConstruct
    public void start() {
        Thread t = new Thread(() -> {
            while (true) {  // runs forever — no shutdown signal
                poll();
                Thread.sleep(5000);
            }
        });
        t.setDaemon(false);  // non-daemon thread keeps JVM alive AND holds classloader ref
        t.start();
        // No @PreDestroy to stop this thread — on redeploy, old thread keeps old classloader alive
    }
}
```

```java
// Static variable in application code referencing an app class
// Static vars are tied to the classloader that loaded the class
public class AppRegistry {
    public static final List<Handler> HANDLERS = new ArrayList<>();
    // On redeploy: new classloader loads new AppRegistry
    // Old classloader's AppRegistry.HANDLERS still referenced by old threads → leak
}
```

### ✅ Fixed — Deregister JDBC drivers on shutdown
```java
@Component
public class JdbcDriverCleanup {

    @PreDestroy
    public void deregisterDrivers() {
        // Deregister all JDBC drivers loaded by this classloader
        Enumeration<Driver> drivers = DriverManager.getDrivers();
        while (drivers.hasMoreElements()) {
            Driver driver = drivers.nextElement();
            if (driver.getClass().getClassLoader() == getClass().getClassLoader()) {
                try {
                    DriverManager.deregisterDriver(driver);
                } catch (SQLException e) {
                    // log warning
                }
            }
        }
    }
}
```

### ✅ Fixed — Stoppable background thread
```java
@Component
public class BackgroundPoller {
    private volatile boolean running = false;
    private Thread pollerThread;

    @PostConstruct
    public void start() {
        running = true;
        pollerThread = new Thread(() -> {
            while (running) {
                poll();
                try { Thread.sleep(5000); } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                    break;
                }
            }
        });
        pollerThread.setDaemon(true);  // daemon thread — JVM can exit without waiting
        pollerThread.start();
    }

    @PreDestroy
    public void stop() {
        running = false;
        if (pollerThread != null) {
            pollerThread.interrupt();
        }
    }
}
```

**What to look for** (WAR deployments and hot-reload scenarios):
- `new Thread(` with an infinite loop and no `@PreDestroy` stop mechanism — thread holds webapp classloader reference
- Non-daemon threads (`t.setDaemon(false)` or no `setDaemon` call) started in `@PostConstruct` without shutdown logic
- No `JdbcDriverCleanup` or equivalent `@PreDestroy` deregistering JDBC drivers — especially with non-Spring-managed DataSources
- `static` fields in application classes holding collections or objects — on redeploy, old classloader's statics are kept alive by any surviving reference
- `spring-boot-devtools` on production classpath (see E8) — its restart classloader compounds this issue
- Deployment as WAR to external Tomcat/Jetty without `<optional>true</optional>` on devtools dependency

**OOM result**: `OutOfMemoryError: Metaspace` — old `WebappClassLoader` instances accumulate with each redeploy, each holding the full set of application classes in Metaspace.
