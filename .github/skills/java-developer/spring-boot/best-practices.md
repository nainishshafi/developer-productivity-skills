# Spring Boot Best Practices

## 1. Dependency Injection
- **Use Constructor Injection**: Avoid `@Autowired` on private fields. Constructor injection ensures immutability, facilitates unit testing without Spring context, and prevents circular dependencies.
  ```java
  @Service
  @RequiredArgsConstructor // Or explicit constructor
  public class OrderService {
      private final OrderRepository orderRepository;
      private final PaymentClient paymentClient;
  }
  ```

## 2. Validation & Error Handling
- **Bean Validation (Jakarta)**: Use annotations (`@NotNull`, `@Size`, `@Email`) on DTO fields. Add `@Valid` to controller arguments.
- **Global Exception Handling**: Use `@RestControllerAdvice` and RFC 7807 `ProblemDetail` (Spring 6 / Boot 3+) to return consistent error payloads:
  ```java
  @RestControllerAdvice
  public class GlobalExceptionHandler {
      @ExceptionHandler(ResourceNotFoundException.class)
      public ProblemDetail handleNotFound(ResourceNotFoundException ex) {
          return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
      }
  }
  ```

## 3. Configuration Management
- Use `@ConfigurationProperties` with records or typed classes instead of scattered `@Value` annotations. Add `@Validated` to fail fast on bad config.
- Keep profiles explicit (`application-dev.yml`, `application-prod.yml`).
- Never commit secrets; inject via environment variables or a secret store.

## 4. HTTP Clients, Resilience & Runtime
- Use `RestClient` (Boot 3.2+) or `@HttpExchange` declarative interfaces for synchronous calls, `WebClient` only in reactive apps. Avoid `RestTemplate` in new code.
- Always configure connect/read timeouts on outbound clients, and apply bounded retries with backoff/jitter or circuit breakers (Resilience4j / `@Retryable`) for transient failures.
- Ensure mutating endpoints (`POST`/`PATCH`) are idempotent (e.g., via `Idempotency-Key` or unique business constraints).
- **`JdbcClient` parameter binding**: Never mix `.paramSource(...)` with `.param(...)` in a single `JdbcClient` statement (`IllegalStateException`); keep all bound fields (including defaults) on the parameter record or bind all via `.param(...)`.
- **SQLite / `schema.sql` unique index upgrades**: `CREATE UNIQUE INDEX IF NOT EXISTS` is a no-op if a non-unique index with that name already exists; `DROP INDEX IF EXISTS` before `CREATE UNIQUE INDEX` when upgrading existing `.db` files.
- **SQLite & composite-ID JPA entities**: Hibernate 6.5 throws `IdentifierGenerationException` for `@GeneratedValue(strategy = GenerationType.IDENTITY)` on composite `@IdClass` entities (and SQLite forbids `AUTOINCREMENT` on composite PKs); assign monotonic IDs in Java or use non-composite keys, and gate Postgres-only native SQL (e.g., `pg_advisory_xact_lock(hashtext(?))`) on `jdbc:postgresql:` datasources.
- **Spring Security `@EnableMethodSecurity` + dev bypass & `/error`**: With `@EnableMethodSecurity` and `@PreAuthorize`, `permitAll()` alone still returns `403` because method security checks `SecurityContextHolder` roles; in dev profiles, populate `SecurityContextHolder` via a `OncePerRequestFilter`, and always permit `/error` so backend `500` exceptions are not masked as `403 Forbidden`.
- **Flowable 7 + SQLite**: Flowable 7 has no SQLite dialect and fails on H2 2.x unless `MODE=LEGACY`; when the main app uses SQLite, run Flowable 7 in a standalone service over REST (note: Flowable 7's `/external-job-api/acquire/jobs` expects a single `topic`, omits `topicName` from responses, and reports via `/external-job-api/acquire/jobs/{id}/complete|bpmnError|fail`).
- Enable graceful shutdown (`server.shutdown=graceful`, default in Boot 3.4+) so in-flight requests finish during rolling deployments.
- On Java 21+, enable virtual threads with `spring.threads.virtual.enabled=true` instead of tuning Tomcat thread pools.
- Boot 3 uses `jakarta.*` packages — never mix in `javax.persistence` / `javax.validation`.

## 5. Observability
- Include Spring Boot Actuator; expose only `health`, `info`, `metrics`/`prometheus` publicly (`liveness` and `readiness` probes enabled for Kubernetes).
- Use Micrometer (`ObservationRegistry`) for metrics and distributed tracing; propagate correlation/trace IDs (`traceId`/`spanId`) in structured logs.

## 6. Testing Strategy
- **Unit Tests**: Test service logic in isolation using JUnit 5 and Mockito (`@ExtendWith(MockitoExtension.class)`). Fast, no Spring context.
- **Slice Tests**: Use `@WebMvcTest` for controllers and `@DataJpaTest` for database queries. Use `@MockitoBean` (Boot 3.4+; `@MockBean` on older versions).
- **Integration Tests**: Use `@SpringBootTest` with Testcontainers (`@ServiceConnection`) against the real database engine — not H2 — sparingly for full end-to-end verification. See [Testing Best Practices](../testing/best-practices.md).

