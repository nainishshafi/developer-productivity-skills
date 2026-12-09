# Plain Java Guidelines & Best Practices

## 1. Modern Language Features (Java 17–25)

- **Records**: Use records for immutable data carriers and DTOs instead of boilerplate classes.
  ```java
  public record OrderDto(UUID id, BigDecimal amount, OrderStatus status) {}
  ```
- **Pattern Matching & Switch Expressions (Java 21+)**: Prefer exhaustive switch expressions over chained `if-else`.
  - **Null handling**: Handle `null` directly with `case null -> ...` or `case null, default -> ...` instead of pre-checking `if (x == null)` (without `case null`, `switch` throws `NullPointerException`).
  - **Dominance & ordering**: Place guarded (`when`) and more specific patterns *before* unguarded or broader patterns, or the compiler rejects the dominated branch.
  - **Nested record patterns & qualified enums**: Deconstruct nested records directly (`case Order(Customer(var id, _), var total)`) and mix qualified enum constants (`case Status.FAILED`) with record/type patterns in the same `switch`.
  ```java
  return switch (status) {
      case PENDING -> processOrder(order);
      case COMPLETED, CANCELLED -> noOp();
  };
  ```
- **Sealed Types + Record Patterns (Java 21+)**: Model closed hierarchies with `sealed` interfaces; switch over them exhaustively without a `default` branch so the compiler flags missing cases.
  ```java
  sealed interface Shape permits Circle, Square {}
  record Circle(double r) implements Shape {}
  record Square(double side) implements Shape {}

  double area(Shape s) {
      return switch (s) {
          case null -> 0.0;
          case Circle(var r) when r > 0 -> Math.PI * r * r;
          case Circle _ -> 0.0; // must follow guarded Circle(var r)
          case Square(var side) -> side * side;
      };
  }
  ```
- **Unnamed Variables & Patterns (`_`, Java 22+)**: Use `_` for unused lambda parameters, catch blocks, or pattern variables (`catch (NumberFormatException _)`, `map.forEach((k, _) -> ...)`).
- **Flexible Constructor Bodies (Java 25+, JEP 513)**: Validate arguments and compute derived values *before* `super(...)` or `this(...)` instead of extracting static helper methods (do not read `this` fields before `super(...)` completes).
  ```java
  public PositiveAmount(BigDecimal raw) {
      if (raw == null || raw.signum() <= 0) throw new IllegalArgumentException("Must be > 0");
      super(raw.setScale(2, RoundingMode.HALF_UP));
  }
  ```
- **Module Import Declarations (Java 25+, JEP 511)**: Use `import module java.base;` to import all exported packages of a module cleanly in scripts or services (resolve any ambiguous simple names with explicit single-type imports).
- **Compact Source Files & `IO` (Java 25+, JEP 512)**: For small CLI utilities or scripts, use instance `void main()` without a `class` wrapper and `IO.println(...)` / `IO.readln(...)`.
- **Markdown Documentation Comments (Java 23+, JEP 467)**: Prefer `///` Markdown Javadoc comments over HTML `<p>` / `<code>` tags for cleaner API docs.
- **Text Blocks**: Use `"""` for multi-line JSON, SQL, or template strings.
- **`var`**: Use for local variables when the type is obvious from the right-hand side; avoid when it hides meaning.
- **Virtual Threads (Java 21+)**: Prefer virtual threads (`Executors.newVirtualThreadPerTaskExecutor()`) for I/O-bound throughput over heavy thread pools. See [Concurrency Guide](concurrency.md) for pinning and thread models.

## 2. Core Types: Money, Time & Strings

- **Money & Exact Decimals**: Always use `BigDecimal` initialized from a `String` (`new BigDecimal("10.50")`) or `BigDecimal.valueOf(double)` — never `float`/`double` or `new BigDecimal(double)`. Always pass an explicit `RoundingMode` to `divide()`, and compare values with `compareTo() == 0` (not `equals()`, which checks scale: `1.0 != 1.00`).
- **Date & Time (`java.time`)**: Use `Instant` for timestamps, `LocalDate`/`LocalTime` for calendar values, `ZonedDateTime` for time-zone rules, and `Duration`/`Period` for spans. Never use legacy `Date`, `Calendar`, or `SimpleDateFormat`.
- **Locale-Safe Case & Formatting**: Pass `Locale.ROOT` to `toLowerCase`/`toUpperCase`/`String.format` to avoid locale-dependent bugs (e.g., Turkish `i`).

## 3. Immutability & Defensive Design

- Make fields `private final` by default.
- Return unmodifiable collections (`List.copyOf(...)`, `Map.of(...)`) to prevent accidental external mutation. See [Collections Guide](collections.md) for data structure selection and performance.
- Avoid returning `null`. Return `Optional<T>` for single optional values or empty collections (`List.of()`).
- Use `Optional` only as a return type — not for fields, parameters, or collection elements. Never call `.get()` without a check; prefer `orElseThrow()`, `map()`, `orElse()`.
- Validate constructor/method arguments early (`Objects.requireNonNull`, compact record constructors).
- **Text-block trailing whitespace**: Java text blocks strip trailing spaces on each line (so `""" ... RETURNING """ + COLUMNS` becomes `RETURNINGid`); put separating spaces inside the concatenated constant (`" RETURNING " + COLUMNS`).

## 4. Resource & Exception Management

- Always manage I/O streams and database connections using `try-with-resources`.
  ```java
  try (var stream = Files.lines(path)) {
      stream.forEach(System.out::println);
  }
  ```
- Catch specific exceptions; never catch bare `Throwable` or `Exception` unless at global boundary handlers.
- Never swallow exceptions with empty catch blocks. Always log or wrap into custom domain exceptions, preserving the cause (`new DomainException("msg", e)`).
- Prefer unchecked domain exceptions for business errors; reserve checked exceptions for recoverable conditions the caller must handle.
- Restore the interrupt flag when catching `InterruptedException` (`Thread.currentThread().interrupt()`).

## 5. Logging

- Use SLF4J with parameterized messages: `log.info("Order {} placed", id)` — never string concatenation.
- Log an exception once, at the boundary that handles it; pass it as the last argument to keep the stack trace.
- Never log secrets or PII.

## 6. Testing

- JUnit 5 + AssertJ (`assertThat(...)`) + Mockito. Name tests by behavior (`shouldRejectExpiredCoupon`).
- Use `@ParameterizedTest` for input variations instead of copy-pasted tests.
- Test behavior through public APIs; don't mock value objects or the class under test.
- No `Thread.sleep` in tests — use Awaitility or inject a `Clock` for time-dependent logic. See [Testing Best Practices](../testing/best-practices.md).

