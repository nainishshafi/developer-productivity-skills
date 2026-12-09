# Java Code Review & Clean Code Rubric

Senior-level code review rubric for modern Java (17/21/25 LTS) and Spring Boot 3+ emphasizing **idiomatic modern Java**, **clean code principles (SOLID, DRY, KISS, YAGNI)**, **null & concurrency safety**, **bounded memory**, and **anti-bloat architecture**.

---

## 1. The 8-Dimension Java Code Review Matrix

### Dimension 1: Modern Java Idioms & Type Modeling
- [ ] **Records for Immutable Data**: Are DTOs, API payloads, query projections, and value objects modeled as `record`s instead of verbose POJOs or Lombok `@Data` classes?
- [ ] **Closed Hierarchies (`sealed` + Pattern Matching)**: Are closed domain states/events modeled with `sealed interface` / `permits` and exhaustive `switch` expressions (no `default` branch hiding missing cases)?
- [ ] **`Optional` Discipline**: Is `Optional<T>` used strictly as a return type? Flag `Optional` in method parameters, entity/DTO fields, collection elements, or unchecked `.get()` calls.
- [ ] **Text Blocks & `var` Hygiene**: Are multi-line SQL/JSON strings using `"""` text blocks, and is `var` used only when the RHS type is obvious (`var orders = new ArrayList<Order>();`, never `var x = service.fetch();`)?

### Dimension 2: Clean Code, SOLID & Anti-Bloat (YAGNI)
- [ ] **No Mandatory `Foo` + `FooImpl` 1:1 Interfaces**: Are single-implementation interfaces avoided unless multiple runtime implementations or dynamic proxies are genuinely needed?
- [ ] **No Anemic Pass-Through DTO Chains**: Are redundant `Entity -> Domain -> ServiceDto -> ResponseDto` layers eliminated when fields copy verbatim without differing invariants?
- [ ] **Composition Over Inheritance**: Are deep `abstract BaseService` hierarchies replaced with `final` classes, constructor-injected collaborators, and functional interfaces?
- [ ] **Shallow Nesting & Early Returns**: Are guard clauses and early returns used at the top of methods instead of deeply nested `if/else` pyramids?
- [ ] **Anti-Bloat Check**: Run [`detect-overengineering`](file:///.github/skills/detect-overengineering/SKILL.md) on large Java PRs to catch trampoline methods and speculative abstractions.

### Dimension 3: Null Safety, Immutability & Collections
- [ ] **Unmodifiable Collections by Default**: Are `List.of()`, `Set.of()`, `Map.of()`, and `stream.toList()` used instead of `Arrays.asList()` or exposed mutable collections?
- [ ] **Right Collection for the Key/Task**: Are `EnumSet`/`EnumMap` used for `enum` keys, `ArrayDeque` instead of `Stack`/`LinkedList`, and `ConcurrentHashMap` instead of `Collections.synchronizedMap`?
- [ ] **Monetary & Temporal Precision**: Is `BigDecimal` (with explicit `RoundingMode`, constructed from `String`) used for money instead of `double`/`float`, and `Instant` / `LocalDate` + injected `Clock` used instead of `java.util.Date` or `System.currentTimeMillis()`?
- [ ] **`equals` / `hashCode` Integrity**: Are mutable fields excluded from `equals`/`hashCode` (especially on JPA `@Entity` classes and `HashMap` keys)?

### Dimension 4: Exception Handling & Resource Management
- [ ] **Try-with-Resources**: Are all `AutoCloseable` resources (`InputStream`, `Connection`, `Stream<Path>`, `Arena`) managed in `try (...)` blocks?
- [ ] **No Swallowed Exceptions**: Are `catch (Exception e) {}` or `catch (Throwable t)` blocks absent? Are caught exceptions either handled meaningfully, logged once at the boundary with context, or rethrown preserving the cause (`throw new OrderException("...", e)`)?
- [ ] **Domain Exceptions Over Control Flow**: Are exceptions reserved for exceptional paths rather than normal validation/lookup control flow?

### Dimension 5: Concurrency & Virtual Threads Hygiene
- [ ] **Virtual Thread Pinning (Java 21–23)**: Are `synchronized` blocks/methods wrapping blocking I/O (HTTP, JDBC, file I/O) replaced with `ReentrantLock`? (Note: JEP 491 resolves `synchronized` pinning in Java 24+, but `ReentrantLock` remains safe across all LTS baselines.)
- [ ] **Never Pool Virtual Threads**: Are virtual threads created per task (`Executors.newVirtualThreadPerTaskExecutor()`), never wrapped in fixed-size pools?
- [ ] **Bounded Executors & Timeouts**: Do `CompletableFuture` chains specify explicit timeouts (`orTimeout`) and avoid blocking `ForkJoinPool.commonPool()`?
- [ ] **Context Propagation**: Is `ScopedValue` (Java 25+) preferred over mutable `ThreadLocal` for request/tenant context, and are legacy `ThreadLocal`s always `.remove()`d in `finally`?

### Dimension 6: Spring Boot & Data Access Boundaries
- [ ] **Constructor Injection**: Are dependencies `private final` injected via constructor (never `@Autowired` field injection)?
- [ ] **`@Transactional` Boundaries**: Are transactions kept short (no outbound HTTP calls inside `@Transactional`), free of self-invocation (`this.internalMethod()`), and marked `readOnly = true` for queries?
- [ ] **Bounded Memory & N+1 Prevention**: Are large datasets streamed (`RowCallbackHandler`, `Slice`, Spring Batch) instead of `findAll()` into heap, and are `JOIN FETCH` / `@EntityGraph` used to prevent N+1 queries?
- [ ] **HTTP Client & Config Safety**: Are `RestClient` / `@HttpExchange` configured with connect & read timeouts, and is config bound via `@Validated` `@ConfigurationProperties` records?

### Dimension 7: Security & Input Validation
- [ ] **Boundary Validation**: Are controller/command inputs validated with Jakarta Bean Validation (`@Valid`, `@NotBlank`, `@Size`)?
- [ ] **Injection Prevention**: Are SQL/JPQL queries parameterized (no string concatenation), and are dynamic file paths canonicalized against path traversal?
- [ ] **Safe Deserialization & Secrets**: Is `ObjectInputStream` avoided on untrusted data, and are secrets/tokens/PII excluded from logs and `toString()`?

### Dimension 8: Testing Quality & Ground Truth
- [ ] **Testability Without Reflection**: Are collaborators and `Clock` injected so unit tests run with JUnit 5 + Mockito without `ReflectionTestUtils`?
- [ ] **Real Engine Integration Tests**: Do persistence/integration tests use Testcontainers (`@ServiceConnection`) rather than H2 in-memory approximations?
- [ ] **Hallucination Check**: Cross-check generated tests against real source symbols using [`scan-halucinated-tests`](file:///.github/skills/scan-halucinated-tests/SKILL.md).

---

## 2. Severity Classification Standards

| Severity | Java / Spring Boot Examples | Action Required |
|---|---|---|
| **`[P0 - Blocker]`** | SQL/JPQL string concatenation injection; `ObjectInputStream` on untrusted input; resource leak (`Connection`/`Stream` not closed); unawaited/infinite retry loop; `double` used for financial amounts; `Optional.get()` without check on nullable path; `@Transactional` wrapping external HTTP calls causing connection pool exhaustion. | **Block merge** — fix immediately. |
| **`[P1 - Major]`** | Field `@Autowired` injection; `synchronized` around blocking I/O on Java 21; N+1 JPA query in loop; `findAll()` loading unbounded table into memory; Lombok `@Data` on JPA `@Entity`; `catch (Exception e)` swallowing errors; `@Transactional` self-invocation; missing timeouts on `RestClient`/`WebClient`. | **Must fix** before PR approval. |
| **`[P2 - Minor]`** | 1:1 `FooService`/`FooServiceImpl` interface bloat; verbose POJO instead of `record`; `collect(Collectors.toList())` instead of `.toList()`; `HashMap<MyEnum, V>` instead of `EnumMap`; `ReflectionTestUtils` in unit tests. | **Recommended** cleanup. |
| **`[P3 - Nit]`** | `var` clarity improvements; missing `final` on local helper classes; Javadoc or naming polish. | **Optional** polish. |

---

## 3. High-Impact Code Review Refactoring Diffs

### Diff 1: Bloated Legacy Service $\to$ Clean Idiomatic Java 21+ Service
```java
// ❌ BEFORE ([P1] field injection, [P0] Optional.get(), [P1] swallowed exception, [P2] 1:1 interface bloat)
@Service
public class OrderServiceImpl implements OrderService {
    @Autowired
    private OrderRepository orderRepo;

    public OrderDto getOrder(String id) {
        try {
            Order entity = orderRepo.findById(id).get();
            OrderDto dto = new OrderDto();
            dto.setId(entity.getId());
            dto.setTotal(entity.getTotal());
            return dto;
        } catch (Exception e) {
            return null;
        }
    }
}

// ✅ AFTER (Constructor injection, no redundant interface, record projection, explicit error)
@Service
public final class OrderService {
    private final OrderRepository orderRepo;

    public OrderService(OrderRepository orderRepo) {
        this.orderRepo = orderRepo;
    }

    public OrderSummary getOrder(String id) {
        return orderRepo.findSummaryById(id)
                .orElseThrow(() -> new OrderNotFoundException(id));
    }
}

public record OrderSummary(String id, BigDecimal total) {}
```

### Diff 2: Imperative `if/else` Type Dispatch $\to$ Sealed Hierarchy + Exhaustive Switch
```java
// ❌ BEFORE ([P2] String/instanceof ladder prone to silent fallthrough)
public BigDecimal calculateFee(Payment payment) {
    if (payment instanceof CardPayment card) {
        return card.amount().multiply(new BigDecimal("0.029"));
    } else if (payment instanceof AchPayment) {
        return new BigDecimal("0.50");
    }
    throw new IllegalArgumentException("Unknown payment");
}

// ✅ AFTER (Sealed interface + compiler-verified exhaustive switch)
public sealed interface Payment permits CardPayment, AchPayment {}
public record CardPayment(BigDecimal amount) implements Payment {}
public record AchPayment(BigDecimal amount) implements Payment {}

public BigDecimal calculateFee(Payment payment) {
    return switch (payment) {
        case CardPayment(var amount) -> amount.multiply(new BigDecimal("0.029"));
        case AchPayment _ -> new BigDecimal("0.50");
    };
}
```
