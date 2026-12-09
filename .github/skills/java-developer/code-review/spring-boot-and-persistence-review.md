# Spring Boot & Persistence Code Review

Targeted review guide for auditing Spring Boot 3+ applications, dependency injection, `@Transactional` boundaries, JPA/Hibernate & JDBC data access, and HTTP resilience.

---

## 1. Dependency Injection & Bean Lifecycle

- [ ] **Constructor Injection Only**:
  - Flag `@Autowired` on fields or setters. Require `private final` fields with constructor injection (or `@RequiredArgsConstructor`).
- [ ] **No `Foo` + `FooImpl` Bloat**:
  - Flag single-implementation service interfaces (`UserService` + `UserServiceImpl`) unless multiple implementations or dynamic proxies are required.
- [ ] **Configuration Binding**:
  - Flag scattered `@Value("${...}")` fields for related settings. Prefer `@Validated` `@ConfigurationProperties` Java `record`s.
- [ ] **Prototype / Request Scope Trap**:
  - Flag injecting a `@RequestScope` or `@Prototype` bean directly into a singleton `@Service` without `ObjectProvider<T>` or proxy mode.

---

## 2. `@Transactional` Pitfalls

- [ ] **Self-Invocation Bypass**:
  - Flag `this.saveOrder(...)` calling a `@Transactional` method on the same bean—Spring AOP proxies bypass self-calls. Extract to a collaborator bean or use `TransactionTemplate`.
- [ ] **External I/O Inside Transactions**:
  - Flag `@Transactional` methods making outbound HTTP calls (`RestClient`, `WebClient`), sending emails, or sleeping. This holds HikariCP database connections hostage and causes pool exhaustion under load (`[P0 - Blocker]`).
- [ ] **Checked Exception Rollback**:
  - Flag `@Transactional` on methods throwing checked exceptions without `rollbackFor = Exception.class` (Spring only rolls back on `RuntimeException` and `Error` by default).
- [ ] **Read-Only Optimization**:
  - Flag read-only query service methods missing `@Transactional(readOnly = true)` (skips Hibernate dirty-checking snapshots and enables read-replica routing).

---

## 3. JPA / Hibernate & JDBC Data Access

- [ ] **N+1 Query Detection**:
  - Flag iterating over entities and accessing lazy `@OneToMany` / `@ManyToOne` associations inside a loop. Require `JOIN FETCH`, `@EntityGraph`, or DTO/record projections.
- [ ] **Open Session in View (`OSIV`)**:
  - Verify `spring.jpa.open-in-view=false` is set so lazy-loading queries cannot silently execute during JSON serialization in the controller layer.
- [ ] **Lombok `@Data` on `@Entity`**:
  - Flag `@Data`, `@EqualsAndHashCode`, or `@ToString` (without `exclude`) on JPA `@Entity` classes (`[P1 - Major]`). Generated `equals`/`hashCode` breaks `Set` membership after ID generation and triggers lazy-loading `LazyInitializationException`s.
- [ ] **Unbounded `findAll()` & Bulk Loops**:
  - Flag `repository.findAll()` without pagination (`Pageable` / `Slice`) on growing tables, or `for (...) { repo.save(e); }` instead of `saveAll` / JDBC batching / bulk JPQL `@Modifying` update.
- [ ] **Streaming Large Exports**:
  - For exports/ETL over 10k+ rows, prefer `JdbcTemplate.query(..., RowCallbackHandler)` or `JdbcClient` streaming over JPA entity hydration.

---

## 4. Web Layer, Validation & Resilience

- [ ] **Jakarta Namespace**:
  - Ensure `jakarta.*` packages (`jakarta.validation`, `jakarta.persistence`) are used consistently in Spring Boot 3+ (never `javax.*`).
- [ ] **Input Validation & Error Contract**:
  - Flag controller `@RequestBody` / `@ModelAttribute` parameters missing `@Valid`, and verify `@RestControllerAdvice` returns consistent RFC 7807 `ProblemDetail` payloads without leaking stack traces.
- [ ] **HTTP Client Timeouts**:
  - Flag `RestClient.create()` or `WebClient.builder().build()` without explicit connect and read/response timeouts (`[P1 - Major]`).
- [ ] **Actuator Exposure**:
  - Flag `management.endpoints.web.exposure.include=*` in non-local configs; expose only `health`, `info`, `metrics`/`prometheus`.

---

## 5. Spring Boot & Persistence Refactoring Diffs

### Diff 1: Transaction Holding HTTP Call + N+1 Entity Fetch $\to$ Scoped Transaction + Projection
```java
// ❌ BEFORE ([P0] HTTP call inside @Transactional + [P1] N+1 lazy access + Entity leaked to API)
@Transactional
public List<OrderResponse> syncAndList(String customerId) {
    externalAuditClient.notifyAccess(customerId); // Holds DB connection during HTTP I/O!
    return orderRepository.findByCustomerId(customerId).stream()
            .map(o -> new OrderResponse(o.getId(), o.getItems().size())) // N+1 queries!
            .toList();
}

// ✅ AFTER (HTTP outside transaction, readOnly query, single-query projection)
public List<OrderSummary> syncAndList(String customerId, Pageable pageable) {
    externalAuditClient.notifyAccess(customerId);
    return findSummaries(customerId, pageable);
}

@Transactional(readOnly = true)
public List<OrderSummary> findSummaries(String customerId, Pageable pageable) {
    return orderRepository.findSummariesByCustomerId(customerId, pageable).getContent();
}
```
