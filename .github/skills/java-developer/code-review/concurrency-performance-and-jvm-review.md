# Concurrency, Performance & JVM Code Review

Targeted review guide for auditing Java concurrency, Virtual Threads, `CompletableFuture`, collections/stream allocations, and JVM / low-latency mechanical sympathy.

---

## 1. Virtual Threads & Structured Concurrency (Java 21+)

- [ ] **Pinning Audit (`synchronized` + Blocking I/O)**:
  - Flag `synchronized` blocks or methods that perform JDBC calls, HTTP requests, file I/O, or `Thread.sleep()` on Java 21–23. Replace with `ReentrantLock` (`lock.lock(); try { ... } finally { lock.unlock(); }`).
  - *(Note: Java 24+ JEP 491 fixes `synchronized` pinning, but `ReentrantLock` remains portable across Java 21 LTS.)*
- [ ] **No Virtual Thread Pooling**:
  - Flag `Executors.newFixedThreadPool(...)` or `ThreadPoolExecutor` backed by `Thread.ofVirtual().factory()`. Virtual threads are lightweight and disposable—use `Executors.newVirtualThreadPerTaskExecutor()`.
- [ ] **CPU-Bound Workloads**:
  - Flag offloading pure CPU-intensive loops (encryption, image processing, heavy math) onto virtual threads; use a bounded platform pool (`Runtime.getRuntime().availableProcessors()`) or `ForkJoinPool`.
- [ ] **`ThreadLocal` vs `ScopedValue`**:
  - Flag mutable `ThreadLocal` used with virtual threads where thousands/millions of threads may be spawned, risking retained heap graphs. Prefer `ScopedValue` (Java 25+) or ensure strict `try { ... } finally { local.remove(); }`.

---

## 2. `CompletableFuture` & Async Pipeline Audit

- [ ] **Explicit Executor for Blocking Calls**:
  - Flag `CompletableFuture.supplyAsync(() -> blockingCall())` without a second `Executor` argument. It defaults to `ForkJoinPool.commonPool()`, starving CPU-bound tasks across the JVM.
- [ ] **Mandatory Timeouts**:
  - Flag `.get()` or `.join()` without `.orTimeout(duration, unit)` or `.completeOnTimeout(fallback, duration, unit)`. Unbounded waits leak threads and hang request handlers.
- [ ] **Exception Propagation**:
  - Flag `.exceptionally(...)` that returns `null` or swallows errors silently; ensure failures are logged with context or mapped to a typed fallback/domain exception.

---

## 3. Streams, Collections & Allocation Traps

- [ ] **Primitive Boxing in Hot Paths**:
  - Flag `Stream<Integer>`, `List<Long>`, or `Map<Integer, Double>` inside tight loops or large aggregations. Use `IntStream`, `LongStream`, `DoubleStream`, or primitive arrays/collections.
- [ ] **Collection Choice Mismatches**:
  - Flag `LinkedList` (poor CPU cache locality, high node allocation) — prefer `ArrayList` or `ArrayDeque`.
  - Flag `HashSet<MyEnum>` / `HashMap<MyEnum, V>` — prefer `EnumSet` / `EnumMap`.
  - Flag `new ArrayList<>()` inside loops when size is known — pre-size with `new ArrayList<>(expectedSize)` or `HashMap.newHashMap(expectedSize)` (Java 19+).
- [ ] **Unbounded Materialization**:
  - Flag `.collect(Collectors.toList())` / `.toList()` on large DB/file streams. Stream lazily or process in fixed chunks.
- [ ] **String Concatenation in Loops**:
  - Flag `str += ...` inside loops; use `StringBuilder` with initial capacity or `String.join(...)` / `Collectors.joining(...)`.

---

## 4. Low-Latency, Reflection & Off-Heap Review

- [ ] **Reflection in Hot Paths**:
  - Flag `Class.forName`, `Method.invoke`, or `Field.get` inside per-request or per-message loops. Require compile-time codegen (MapStruct), `MethodHandles`, or `VarHandle` cached in `static final` fields.
- [ ] **FFM `Arena` Lifecycle (Java 22+)**:
  - Flag `Arena.ofConfined()` or `Arena.ofShared()` not wrapped in `try-with-resources`, or `Arena.global()` allocated dynamically in loops (permanent off-heap leak).
- [ ] **False Sharing & Lock Contention**:
  - On high-throughput concurrent counters/ring-buffers, check for `LongAdder` / `VarHandle` CAS instead of `synchronized` or contended `AtomicLong`, and `@Contended` padding where cache-line bouncing is measured.

---

## 5. Concurrency & Performance Refactoring Diffs

### Diff 1: `synchronized` Pinning + CommonPool Starvation $\to$ Virtual-Thread-Safe
```java
// ❌ BEFORE ([P1] synchronized pinning + [P1] blocking commonPool without timeout)
public synchronized UserProfile loadProfile(String userId) {
    CompletableFuture<Account> acc = CompletableFuture.supplyAsync(() -> accountClient.fetch(userId));
    CompletableFuture<Prefs> prefs = CompletableFuture.supplyAsync(() -> prefsClient.fetch(userId));
    return new UserProfile(acc.join(), prefs.join());
}

// ✅ AFTER (Virtual threads per task, bounded timeout, no synchronized monitor pinning)
private final ExecutorService vtExecutor = Executors.newVirtualThreadPerTaskExecutor();

public UserProfile loadProfile(String userId) {
    var accFuture = CompletableFuture.supplyAsync(() -> accountClient.fetch(userId), vtExecutor)
            .orTimeout(3, TimeUnit.SECONDS);
    var prefsFuture = CompletableFuture.supplyAsync(() -> prefsClient.fetch(userId), vtExecutor)
            .orTimeout(3, TimeUnit.SECONDS);
    return new UserProfile(accFuture.join(), prefsFuture.join());
}
```

### Diff 2: Boxed Stream Allocation $\to$ Primitive Stream
```java
// ❌ BEFORE ([P2] unnecessary Integer boxing on large collection)
int total = orders.stream()
        .map(Order::itemCount)
        .reduce(0, Integer::sum);

// ✅ AFTER (Zero-boxing IntStream)
int total = orders.stream()
        .mapToInt(Order::itemCount)
        .sum();
```
