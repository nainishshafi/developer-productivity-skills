# Onion Architecture (Jeffrey Palermo)

Proposed by **Jeffrey Palermo** in 2008, Onion Architecture solves the fundamental flaw of traditional N-Tier (layered) architecture: **database-centric coupling**, where business logic depends directly on data access and ORMs.

---

## 1. Core Concept & Concentric Rings

All dependencies point **inward toward the center**. Inner rings define interfaces; outer rings implement them via Dependency Inversion (DIP).

```mermaid
flowchart LR
    subgraph Outer["Outer Ring: Infrastructure / UI / Tests"]
        UI["Web Controllers / CLI"]
        DB["EF Core / JPA / SQL"]
        Ext["Email / Payment SDKs"]
    end
    subgraph App["Application Services Ring"]
        UseCases["Use Case Orchestration\n& Port Interfaces"]
    end
    subgraph DomSvc["Domain Services Ring"]
        Svc["Domain Services &\nRepository Interfaces"]
    end
    subgraph Core["Center: Domain Model"]
        Ent["Entities, Value Objects,\nDomain Events, Invariants"]
    end

    Outer --> App
    App --> DomSvc
    DomSvc --> Core
```

### The Four Rings (Inside-Out)
1. **Domain Model (Center)**: Pure business entities, value objects, enums, and domain invariants. **Zero** external dependencies (no ORM annotations, no HTTP/JSON libraries).
2. **Domain Services**: Stateless domain operations spanning multiple entities and **repository interfaces** (ports) owned by the domain.
3. **Application Services**: Use-case orchestration (transactions, authorization checks, calling domain services, dispatching domain events).
4. **Infrastructure / UI / Tests (Outermost)**: Web APIs, UI, database implementations (ORM/SQL), message brokers, third-party SDKs, and test suites.

---

## 2. When to Use Onion Architecture

### Use It When:
- **Domain complexity is high**: Rich business rules, invariants, state transitions, and DDD tactical patterns (Aggregates, Value Objects).
- **Long-lived enterprise systems**: You need the core domain to survive framework, ORM, or database migrations over 5–10+ years.
- **Explicit internal structure matters**: Large teams benefit from clear ring boundaries (`Domain` vs. `DomainServices` vs. `ApplicationServices` vs. `Infrastructure`).

### Avoid It When:
- **Simple CRUD / data-centric apps**: Mapping DTOs through 4 rings just to `SELECT` or `INSERT` a row creates massive boilerplate.
- **High-churn, independent features**: If every feature needs its own query shape and minimal shared domain logic, **Vertical Slice Architecture (VSA)** is faster and cleaner.
- **Reporting / BI / ETL pipelines**: Data-transformation workloads are naturally pipeline-oriented, not domain-entity-oriented.

---

## 3. Canonical Directory Layout (Language-Agnostic)

```text
src/
├── Domain/                     # Center ring (0 dependencies)
│   ├── Orders/
│   │   ├── Order.cs / order.ts
│   │   ├── OrderStatus.cs
│   │   └── IOrderRepository.cs # Interface owned by Domain
│   └── Services/
│       └── PricingService.cs
├── Application/                # Use-case ring (depends on Domain)
│   ├── Orders/
│   │   ├── PlaceOrderHandler.cs
│   │   └── INotificationSender.cs
├── Infrastructure/             # Outer ring (depends on Application + Domain)
│   ├── Persistence/
│   │   └── SqlOrderRepository.cs
│   └── Messaging/
│       └── SmtpNotificationSender.cs
└── WebApi/                     # Outer ring (Composition Root + Controllers)
    ├── Controllers/OrdersController.cs
    └── Program.cs / main.ts
```

---

## 4. Onion vs. Clean Architecture vs. Traditional N-Tier

- **vs. Traditional N-Tier (`UI -> BLL -> DAL -> DB`)**: N-Tier puts the Database/DAL at the bottom so business logic depends on the database. Onion inverts this so the Domain is at the center and the database is a plug-in at the edge.
- **vs. Clean Architecture (Robert C. Martin)**: Clean Architecture is a generalization of Onion and Hexagonal. Onion's rings map directly to Clean's *Entities* (`Domain Model`), *Use Cases* (`Application Services`), *Interface Adapters*, and *Frameworks & Drivers*.

---

## 5. Common Pitfalls & Guardrails

- **Pitfall: Anemic Domain Model** — Putting all business rules in `ApplicationServices` while `Domain` entities are dumb data bags. *Fix:* Keep invariant enforcement and state transitions inside `Domain` entities/value objects.
- **Pitfall: Leaky ORM Entities** — Decorating `Domain` classes with `@Entity`, `[Column]`, or `sequelize` base classes. *Fix:* Map between ORM persistence models in `Infrastructure` and pure `Domain` entities (or use persistence-ignorant ORM mapping files).
- **Pitfall: Generic `IRepository<T>`** — Exposing `IQueryable` or generic CRUD methods on domain repositories leaks persistence semantics. *Fix:* Define domain-specific repository methods (e.g., `FindPendingByCustomer(CustomerId)`).
