# Group A & B — Collections, Caching & Object Lifecycle

Detailed code samples for patterns A1–A6 and B1–B10.

---

## A1 — Unbounded Collection in Singleton Bean

### ❌ Leaky
```java
@Component
public class SessionTracker {
    private final Map<String, SessionData> sessions = new ConcurrentHashMap<>();

    public void register(String sessionId, SessionData data) {
        sessions.put(sessionId, data);  // no limit, no expiry, no removal
    }
}
```

```java
// Static variant — even more dangerous, lives for entire JVM lifetime
public class Cache {
    public static Map<String, Object> DATA = new HashMap<>();
}
```

### ✅ Fixed
```java
@Component
public class SessionTracker {
    private final Cache<String, SessionData> sessions = Caffeine.newBuilder()
            .maximumSize(10_000)
            .expireAfterWrite(Duration.ofMinutes(30))
            .build();

    public void register(String sessionId, SessionData data) {
        sessions.put(sessionId, data);
    }
}
```

Or use scheduled cleanup:
```java
@Scheduled(fixedDelay = 3_600_000)
public void cleanup() {
    sessionMap.entrySet().removeIf(e -> e.getValue().isExpired());
}
```

Or use a self-evicting `LinkedHashMap` for simple cases without Caffeine:
```java
// Bounded LRU cache — evicts eldest entry when size exceeds limit
private final Map<String, SessionData> sessions = Collections.synchronizedMap(
    new LinkedHashMap<>(16, 0.75f, true) {
        @Override
        protected boolean removeEldestEntry(Map.Entry<String, SessionData> eldest) {
            return size() > 1000;  // cap at 1000 entries
        }
    }
);
```

**What to look for**: Any `Map`, `List`, `Set`, `Queue` field in a `@Component`/`@Service`/`@Controller` with `.put()` or `.add()` but no `.remove()`, no size bound, and no scheduled eviction.

**`WeakHashMap` caution**: `WeakHashMap` is sometimes used as a "self-cleaning" cache — entries are removed when the key is garbage-collected. However, if the key is a `String` literal or any other strongly-referenced object, it will never be GC'd and the map still grows forever. Only use `WeakHashMap` when keys are objects with no other strong references (e.g., class instances, not string IDs). Prefer Caffeine for production caches.

---

## A2 — Controller or Singleton Holding Request State

### ❌ Leaky
```java
@RestController
public class UserController {
    private List<User> recentUsers = new ArrayList<>();  // SINGLETON — shared across ALL requests

    @GetMapping("/users")
    public List<User> getUsers() {
        List<User> users = userService.findAll();
        recentUsers.addAll(users);  // grows with every request, never cleared
        return users;
    }
}
```

### ✅ Fixed
```java
@RestController
public class UserController {
    private final UserService userService;  // immutable, stateless

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/users")
    public List<User> getUsers() {
        return userService.findAll();  // no state accumulated
    }
}
```

**What to look for**: Any non-final, mutable instance field (`List`, `Map`, `Set`, counter, buffer) in `@RestController`, `@Controller`, or `@Component`.

---

## A3 — @Cacheable Without Eviction

### ❌ Leaky
```java
@Cacheable("users")
public User getUser(String id) {
    return userRepository.findById(id);
}
// Default cache = ConcurrentMapCache = NO eviction = grows forever
```

### ✅ Fixed
```properties
# application.properties
spring.cache.type=caffeine
spring.cache.caffeine.spec=maximumSize=1000,expireAfterWrite=10m
```

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.github.ben-manes.caffeine</groupId>
    <artifactId>caffeine</artifactId>
</dependency>
```

**What to look for**: `@Cacheable` → check `application.properties` for `spring.cache` config. If absent or using `spring.cache.type=simple`, it's an unbounded in-memory map.

---

## A4 — Loading Entire Tables Into Memory

### ❌ Leaky
```java
List<Order> orders = orderRepository.findAll();
// 500K rows → all loaded into heap → OOM
```

### ✅ Fixed — Pagination
```java
Page<Order> page = orderRepository.findAll(PageRequest.of(0, 100));
```

### ✅ Fixed — Streaming
```java
@Query("SELECT o FROM Order o")
Stream<Order> streamAll();

// Usage — MUST use try-with-resources to close the underlying cursor
try (Stream<Order> orders = orderRepository.streamAll()) {
    orders.forEach(this::processOrder);
}
```

**What to look for**: `repository.findAll()` without `Pageable`, or `@Query` returning `List<Entity>` with no `LIMIT` / bounded `WHERE`.

---

## A5 — Full Entity Fetch When DTO Suffices

### ❌ Wasteful
```java
List<User> users = userRepository.findAll();
// User has @OneToMany roles, @ManyToMany permissions, @Lob profileImage
// API only needs username + email
```

### ✅ Fixed — Interface Projection
```java
public interface UserSummary {
    String getUsername();
    String getEmail();
}

List<UserSummary> findAllBy();  // Spring generates SELECT username, email only
```

### ✅ Fixed — @EntityGraph for selective loading
```java
// Load only the 'roles' association, not everything
@Query("SELECT u FROM User u")
@EntityGraph(attributePaths = {"roles"})
List<User> findAllWithRoles();
```

**What to look for**: Endpoints returning `List<Entity>` where the entity has `@OneToMany(fetch = EAGER)`, `@ManyToMany(fetch = EAGER)`, or `@Lob` fields. Check if a DTO projection exists.

---

## A6 — Unvalidated Array/Buffer Allocation Size

### ❌ Dangerous
```java
@PostMapping("/upload")
public void processFile(@RequestParam int chunkSize) {
    byte[] buffer = new byte[chunkSize];  // chunkSize from user input — no validation!
    // If chunkSize = Integer.MAX_VALUE → OutOfMemoryError: Requested array size exceeds VM limit
}
```

```java
// Calculated size without overflow check
int totalSize = width * height * bytesPerPixel;  // can overflow to negative or huge value
byte[] imageBuffer = new byte[totalSize];
```

```java
// Reading size from file header without bounds check
int recordCount = dataInputStream.readInt();  // from untrusted file
String[] records = new String[recordCount];  // recordCount could be 2 billion
```

### ✅ Fixed
```java
private static final int MAX_CHUNK_SIZE = 10 * 1024 * 1024;  // 10MB cap

@PostMapping("/upload")
public void processFile(@RequestParam int chunkSize) {
    if (chunkSize <= 0 || chunkSize > MAX_CHUNK_SIZE) {
        throw new IllegalArgumentException("Chunk size must be between 1 and " + MAX_CHUNK_SIZE);
    }
    byte[] buffer = new byte[chunkSize];
}
```

```java
// Safe multiplication with overflow check
long totalSize = (long) width * height * bytesPerPixel;
if (totalSize > MAX_BUFFER_SIZE || totalSize <= 0) {
    throw new IllegalArgumentException("Image too large");
}
byte[] imageBuffer = new byte[(int) totalSize];
```

**What to look for**: `new byte[variable]`, `new int[variable]`, `new String[variable]`, `ByteBuffer.allocate(variable)` where the size variable comes from:
- User/HTTP input (`@RequestParam`, `@PathVariable`, request body)
- File headers or deserialized data
- Arithmetic that could overflow (`width * height * channels`)

---

## B1 — ThreadLocal Not Removed

### ❌ Leaky
```java
public class RequestContext {
    private static final ThreadLocal<UserContext> context = new ThreadLocal<>();

    public static void set(UserContext uc) {
        context.set(uc);  // set, but never removed
    }
}
```

### ✅ Fixed
```java
public class RequestContext {
    private static final ThreadLocal<UserContext> context = new ThreadLocal<>();

    public static void set(UserContext uc) { context.set(uc); }
    public static void clear() { context.remove(); }
}

// Usage in filter/interceptor — MUST be in finally:
try {
    RequestContext.set(userContext);
    chain.doFilter(request, response);
} finally {
    RequestContext.clear();
}
```

**What to look for**: `ThreadLocal.set()` calls → trace whether `remove()` is always called in a `finally` block. In Tomcat / `@Async` / `ExecutorService`, threads are reused — values persist across requests.

---

## B2 — MDC / Logging Context Not Cleared

### ❌ Leaky
```java
MDC.put("payload", largeObject.toString());      // entire payload as String
MDC.put("requestBody", objectMapper.writeValueAsString(request));
// MDC uses ThreadLocal — never cleared = stays on the pooled thread
```

### ✅ Fixed
```java
try {
    MDC.put("requestId", requestId);
    MDC.put("userId", userId);         // keep MDC values small
    // ... process
} finally {
    MDC.clear();
}
```

**What to look for**: `MDC.put()` without `MDC.remove()` / `MDC.clear()` in finally. Dangerous when storing large serialized objects.

---

## B3 — Listener / Callback Never Unregistered

### ❌ Leaky
```java
@Component
public class OrderListener {
    private final List<Order> processedOrders = new ArrayList<>();  // accumulates forever

    @EventListener
    public void onOrderEvent(OrderEvent event) {
        processedOrders.add(event.getOrder());
    }
}
```

```java
EventBus.register(this);  // missing: EventBus.unregister(this)
```

### ✅ Fixed
```java
@Component
public class OrderListener {
    @EventListener
    public void onOrderEvent(OrderEvent event) {
        orderProcessor.process(event.getOrder());  // stateless — no accumulation
    }
}
```

**What to look for**: `@EventListener`/`ApplicationListener` beans with mutable instance fields. Also `EventBus.register()`, `addListener()`, `addObserver()`, `subscribe()` without corresponding deregistration.

---

## B4 — Lambda / Closure Capturing Large Objects

### ❌ Leaky
```java
byte[] bigPayload = readEntireFile();  // 100MB
executor.submit(() -> process(bigPayload));
// bigPayload pinned in heap until task completes — cannot be GC'd
```

```java
@Async
public void sendNotification(User user) {
    // 'user' entity with entire lazy-loaded object graph captured
}
```

### ✅ Fixed
```java
int payloadSize = bigPayload.length;
String checksum = computeChecksum(bigPayload);
executor.submit(() -> processMetadata(payloadSize, checksum));
// bigPayload is now eligible for GC immediately
```

**What to look for**: Lambdas passed to `executor.submit()`, `CompletableFuture.supplyAsync()`, `@Async`, or `@Scheduled` that reference large variables from the enclosing scope.

---

## B5 — Mutable Keys in Map/Set

### ❌ Leaky
```java
Map<User, String> map = new HashMap<>();
User user = new User("alice@example.com");
map.put(user, "data");

user.setEmail("bob@example.com");  // hashCode changed after insertion!
// Original entry unreachable via get() but still in the map — leaked
```

### ✅ Fixed
- Use immutable objects as keys (`record`, or class with `final` fields)
- Never mutate an object after using it as a Map/Set key

**What to look for**: Mutable objects as `HashMap`/`HashSet` keys. Check if `equals()`/`hashCode()` depend on fields that are modified after insertion.

---

## B6 — Anonymous / Inner Class Holding Outer Reference

### ❌ Leaky
```java
public class DataProcessor {
    private byte[] largeBuffer = new byte[50_000_000];  // 50MB

    public Runnable createTask() {
        // Non-static inner class — implicitly holds reference to DataProcessor
        return new Runnable() {
            @Override
            public void run() {
                System.out.println("Processing...");
                // Doesn't use largeBuffer, but DataProcessor (with its 50MB) can't be GC'd
            }
        };
    }
}

// If the Runnable is stored in an executor queue, DataProcessor stays alive
executor.submit(dataProcessor.createTask());
```

### ✅ Fixed
```java
public class DataProcessor {
    private byte[] largeBuffer = new byte[50_000_000];

    public Runnable createTask() {
        // Use a static inner class or a lambda that captures nothing from 'this'
        return DataProcessor::doProcessing;
    }

    private static void doProcessing() {
        System.out.println("Processing...");
    }
}
```

**What to look for**: Non-static inner classes or anonymous classes created inside objects with large fields. Especially dangerous when the inner instance is stored in executors, schedulers, collections, or event buses with longer lifetimes than the outer object.

---

## B7 — Strong References to ClassLoaders

### ❌ Leaky
```java
private static final List<ClassLoader> loaders = new ArrayList<>();

public void loadPlugin(String jarPath) {
    URLClassLoader cl = new URLClassLoader(new URL[]{new URL(jarPath)});
    loaders.add(cl);  // Strong reference — ClassLoader + all its classes + Metaspace never freed
}
```

### ✅ Fixed
```java
private static final List<WeakReference<ClassLoader>> loaders = new ArrayList<>();

public void loadPlugin(String jarPath) {
    URLClassLoader cl = new URLClassLoader(new URL[]{new URL(jarPath)});
    loaders.add(new WeakReference<>(cl));
    // When ClassLoader is no longer used, GC can reclaim it + Metaspace
}
```

**What to look for**: `static` collections holding `ClassLoader` references. Common in plugin systems, OSGi, hot-reload frameworks. Prevents Metaspace cleanup → `OutOfMemoryError: Metaspace`.

---

## B8 — Storing Servlet / Request Objects in Static or Long-Lived Fields

### ❌ Leaky
```java
// Static field holding a request object — prevents GC of the entire request graph
public class RequestHolder {
    public static HttpServletRequest currentRequest;  // NEVER do this
}
```

```java
// Instance field in a singleton bean holding session/request objects
@Component
public class AuditService {
    private HttpSession lastSession;       // singleton holds session reference
    private SecurityContext securityCtx;   // holds authentication + principal objects

    public void audit(HttpSession session) {
        this.lastSession = session;        // session + all its attributes pinned in heap
    }
}
```

```java
// Async processing capturing the full request object
@Async
public void processAsync(HttpServletRequest request) {
    // request object (+ all headers, body, session, attributes) kept alive
    // until async task completes — can be minutes after the HTTP response was sent
    String body = IOUtils.toString(request.getInputStream());
}
```

### ✅ Fixed
```java
// Extract only the values you need — never store the servlet object itself
@Async
public void processAsync(String userId, String requestBody) {
    // Only primitive/value types captured — request object can be GC'd immediately
}

// Call site:
public ResponseEntity<?> handle(HttpServletRequest request) {
    String userId = request.getHeader("X-User-Id");
    String body = IOUtils.toString(request.getInputStream());
    processAsync(userId, body);  // pass extracted values, not the request
    return ResponseEntity.accepted().build();
}
```

**What to look for**:
- `static HttpServletRequest`, `static HttpSession`, `static SecurityContext` fields anywhere
- Instance fields of type `HttpServletRequest`, `HttpSession`, `ServletContext`, `SecurityContext` in `@Component`/`@Service` singletons
- `@Async` or `executor.submit()` methods that accept `HttpServletRequest` or `HttpSession` as parameters — the entire request object graph (headers, body, session attributes, authentication) stays in heap until the async task finishes

---

## B9 — Slow or Blocking finalize() Methods

### ❌ Leaky
```java
public class HeavyResource {
    private byte[] data = new byte[10_000_000];  // 10MB

    @Override
    protected void finalize() throws Throwable {
        // Slow cleanup — network call, file flush, DB update
        remoteAuditService.logDisposal(this.id);  // blocks finalizer thread
        super.finalize();
    }
}
```

**What happens internally:**
- JVM has a single `Finalizer` thread processing the finalizer queue
- Objects with `finalize()` overrides are placed in the queue before GC can reclaim them
- If `finalize()` is slow (I/O, network, locks), the queue backs up
- Backed-up queue = thousands of 10MB objects waiting → heap exhaustion
- Even after `finalize()` completes, the object needs *another* GC cycle to actually be freed

```java
// Also dangerous: finalizer that throws an exception
@Override
protected void finalize() throws Throwable {
    riskyCleanup();  // throws RuntimeException
    // Exception is silently swallowed by JVM — cleanup never happens
    // Object stays in finalizer queue indefinitely
}
```

### ✅ Fixed
```java
// Implement AutoCloseable instead — explicit, deterministic cleanup
public class HeavyResource implements AutoCloseable {
    private byte[] data = new byte[10_000_000];

    @Override
    public void close() {
        // cleanup logic here — called explicitly, not by GC
        data = null;
    }
}

// Usage — try-with-resources guarantees close() is called
try (HeavyResource resource = new HeavyResource()) {
    resource.process();
}  // close() called here, data eligible for GC immediately
```

**Note on finalize() deprecation:** The `finalize()` method has been **deprecated since Java 9** and should not be used in modern Java applications. For Java 9+ projects, use these alternatives:

- **`AutoCloseable` with try-with-resources** (preferred) — explicit, deterministic cleanup as shown above
- **`java.lang.ref.Cleaner`** (Java 9+) — for cases where you need cleanup tied to GC but want better control than finalize()
- **`java.lang.ref.PhantomReference`** — for advanced cleanup scenarios requiring post-GC notification

```java
// Modern alternative: Cleaner (Java 9+)
public class HeavyResource {
    private static final Cleaner cleaner = Cleaner.create();
    private final Cleaner.Cleanable cleanable;
    private byte[] data = new byte[10_000_000];

    public HeavyResource() {
        this.cleanable = cleaner.register(this, new CleanupAction(data));
    }

    private static class CleanupAction implements Runnable {
        private byte[] data;
        
        CleanupAction(byte[] data) {
            this.data = data;
        }
        
        @Override
        public void run() {
            // Cleanup logic — runs when object becomes phantom-reachable
            data = null;
        }
    }
    
    public void close() {
        cleanable.clean();  // Explicit cleanup
    }
}
```

**What to look for**:
- Any class overriding `finalize()` — grep for `protected.*finalize\(\)` or `void finalize()`
- `finalize()` methods containing I/O operations, network calls, database access, or `synchronized` blocks — these block the single finalizer thread
- Classes that override `finalize()` but do NOT implement `AutoCloseable` — no deterministic cleanup path
- Large objects (byte arrays, collections, entity graphs) in classes with `finalize()` — each instance stays in heap through at least two GC cycles

---

## B10 — @Scheduled Tasks Accumulating State

### ❌ Leaky
```java
@Component
public class MetricsCollector {
    private final List<Metric> collected = new ArrayList<>();  // instance field

    @Scheduled(fixedRate = 5000)
    public void collect() {
        collected.add(fetchMetrics());  // adds every 5s, never cleared
        // After 1 hour: 720 entries. After 1 day: 17,280 entries. Growing forever.
    }
}
```

```java
@Component
public class EventPoller {
    private final Map<String, Event> seen = new HashMap<>();

    @Scheduled(fixedDelay = 1000)
    public void poll() {
        List<Event> events = eventSource.fetchNew();
        events.forEach(e -> seen.put(e.getId(), e));  // deduplication map — never evicted
    }
}
```

### ✅ Fixed — Process and discard
```java
@Component
public class MetricsCollector {
    @Scheduled(fixedRate = 5000)
    public void collect() {
        Metric metric = fetchMetrics();
        metricsRepository.save(metric);  // persist immediately, no in-memory accumulation
    }
}
```

### ✅ Fixed — Bounded deduplication with eviction
```java
@Component
public class EventPoller {
    private final Cache<String, Event> seen = Caffeine.newBuilder()
            .maximumSize(10_000)
            .expireAfterWrite(Duration.ofMinutes(10))
            .build();

    @Scheduled(fixedDelay = 1000)
    public void poll() {
        List<Event> events = eventSource.fetchNew();
        events.stream()
              .filter(e -> seen.getIfPresent(e.getId()) == null)
              .forEach(e -> {
                  seen.put(e.getId(), e);
                  process(e);
              });
    }
}
```

**What to look for**: `@Scheduled` methods that call `.add()`, `.put()`, `.addAll()` on an instance-level `List`, `Map`, `Set`, or `Queue` field — with no corresponding removal, eviction, or size bound. The scheduled method runs indefinitely, so even a small addition per tick compounds into a large leak over hours or days.
