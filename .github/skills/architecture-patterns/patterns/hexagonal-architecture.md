# Hexagonal Architecture (Ports & Adapters)

Proposed by **Alistair Cockburn** (2005), Hexagonal Architecture (also called **Ports and Adapters**) isolates the core application from external actors and technologies so the application can be driven equally by users, programs, automated tests, or batch scripts.

---

## 1. Core Concept: Symmetry, Ports & Adapters

Unlike layered architectures that think "top-to-bottom", Hexagonal thinks **Inside vs. Outside**:

```mermaid
flowchart LR
    subgraph Driving["Driving Side (Primary Actors)"]
        HTTP["REST / GraphQL Controller"]
        CLI["CLI / Cron Runner"]
        Test["Automated Test Suite"]
    end

    subgraph Hex["The Hexagon (Application Core)"]
        InPort["Driving Port\n(Use Case Interface)"]
        Core["Domain & Application Logic"]
        OutPort["Driven Port\n(SPI / Repository / Gateway)"]
        InPort --> Core --> OutPort
    end

    subgraph Driven["Driven Side (Secondary Actors)"]
        PG["PostgreSQL Adapter"]
        Kafka["Kafka Event Adapter"]
        Stripe["Stripe Payment Adapter"]
        Fake["In-Memory Test Adapter"]
    end

    HTTP --> InPort
    CLI --> InPort
    Test --> InPort
    OutPort --> PG
    OutPort --> Kafka
    OutPort --> Stripe
    OutPort --> Fake
```

### Key Building Blocks
- **Driving (Primary) Ports**: Interfaces *implemented by* the application core (e.g., `PlaceOrderUseCase`). External callers invoke them.
- **Driving (Primary) Adapters**: Translate external triggers (HTTP request, gRPC call, CLI command, message listener) into calls on a Driving Port.
- **Driven (Secondary) Ports**: Interfaces *required by* the application core (e.g., `OrderRepository`, `PaymentGateway`).
- **Driven (Secondary) Adapters**: Implement Driven Ports using concrete tech (PostgreSQL, Redis, Stripe SDK, or an in-memory fake for tests).

---

## 2. When to Use Hexagonal Architecture

### Use It When:
- **Multiple entry points (Driving Adapters)** drive the same business logic (e.g., REST API + gRPC + Kafka consumer + CLI).
- **External dependencies must be swappable or isolated**: Payment providers, third-party APIs, cloud queues, or databases where vendor lock-in or API churn is high.
- **Fast, deterministic testability is a top priority**: You want to run 90% of tests against the hexagon using in-memory driven adapters without spinning up Docker/DBs for every domain test.
- **Framework independence**: You want the core to be testable and compilable without booting Spring, NestJS, FastAPI, or ASP.NET.

### Avoid It When:
- **Thin CRUD / BFF / Proxy services**: If there is almost no business logic inside the hexagon, ports and adapters become pure pass-through ceremony.
- **Single-channel, query-heavy apps**: Reporting APIs that need complex SQL joins/pagination often fight against strict repository port boundaries.
- **Early-stage prototypes**: When you are still discovering product-market fit, **Vertical Slice Architecture (VSA)** lets you iterate faster with less indirection.

---

## 3. Canonical Directory Layout

```text
src/
├── core/                           # Inside the Hexagon (zero framework imports)
│   ├── domain/
│   │   └── Order.ts
│   ├── ports/
│   │   ├── in/                     # Driving ports (Use Cases)
│   │   │   └── PlaceOrderPort.ts
│   │   └── out/                    # Driven ports (Repositories, Gateways)
│   │       ├── OrderRepositoryPort.ts
│   │       └── PaymentGatewayPort.ts
│   └── application/
│       └── PlaceOrderService.ts    # Implements PlaceOrderPort, uses out ports
└── adapters/                       # Outside the Hexagon
    ├── in/                         # Driving adapters
    │   ├── web/OrderController.ts
    │   └── cli/OrderCliCommand.ts
    └── out/                        # Driven adapters
        ├── persistence/PostgresOrderRepository.ts
        └── payments/StripePaymentAdapter.ts
```

---

## 4. Hexagonal vs. Onion Architecture

| Dimension | Hexagonal Architecture | Onion Architecture |
| :--- | :--- | :--- |
| **Metaphor** | Inside vs. Outside (Ports & Adapters) | Concentric rings around Domain Model |
| **Internal Core Structure** | Unopinionated—just "the inside" | Prescribes `Domain Model` -> `Domain Services` -> `Application Services` |
| **Primary Focus** | Boundary symmetry & I/O isolation | Domain-Driven Design (DDD) layering |
| **Compatibility** | Complementary—use Hexagonal for the boundary and Onion inside the core | Complementary—Onion's outer layer *is* Hexagonal's adapters |

---

## 5. Common Pitfalls & Guardrails

- **Pitfall: Confusing Driving vs. Driven** — *Rule of thumb:* Driving adapters **call** the core; the core **calls** Driven adapters (via Driven Ports).
- **Pitfall: Domain Leakage in Port Signatures** — Passing `HttpRequest`, `DbContext`, or `ResultSet` into a port interface defeats the hexagon. *Fix:* Ports accept and return plain domain/command/result types.
- **Pitfall: Speculative Ports** — Creating ports for utilities that will never be mocked or swapped (e.g., `IGuidGenerator` or `IStringFormatter` when unnecessary). *Fix:* Only create ports at true architectural/I/O boundaries.
