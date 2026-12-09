# When to Use: Onion vs. Hexagonal vs. Vertical Slice Architecture

Choosing an application architecture is about **managing the cost of change**. Every pattern optimizes for a different axis of change and imposes a different structural tax.

> [!NOTE]
> Looking for **macro-architecture** guidance (deployables, database isolation, **Traditional Monolith vs. Modular Monolith vs. Microservices**, and avoiding a **Distributed Monolith**)? See [Monolith, Modular Monolith & Microservices](../patterns/monolith-and-modular-monolith.md).

---

## 1. Quick Decision Matrix

| Criterion | Onion Architecture (Palermo) | Hexagonal Architecture (Ports & Adapters) | Vertical Slice Architecture (VSA) |
| :--- | :--- | :--- | :--- |
| **Primary Organizer** | Concentric domain-centric rings | Inside (Application/Domain) vs. Outside (Ports & Adapters) | Business features / use-case slices |
| **Core Problem Solved** | Coupling business logic to database/ORM & UI | Coupling core logic to *any* external I/O (APIs, queues, DB, UI) | Cross-layer ceremony & ripple effects when adding features |
| **Best Domain Fit** | Rich domain logic, DDD aggregates, enterprise business rules | Integration-heavy systems, swappable I/O, strict test isolation | Feature-driven SaaS, CRUD + moderate logic, CQRS APIs |
| **Team Size & Shape** | Medium-to-large teams with domain/infra separation | Teams building platforms, SDKs, or multi-channel/protocol services | Small-to-medium agile squads owning end-to-end features |
| **Change Axis** | Domain rules evolve slower than infrastructure/frameworks | External protocols/adapters change or multiply (REST + gRPC + CLI) | Individual features are added, modified, or deleted frequently |
| **Boilerplate / Tax** | Medium–High (interfaces, DTOs, layer mapping) | Medium (ports + adapters, fewer prescribed internal rings) | Low (only add abstraction inside a slice when needed) |
| **Main Risk** | Over-layering simple queries; anemic domain + pass-through services | Confusing driving vs. driven ports; over-abstracting stable DBs | Duplicated logic across slices if shared invariants aren't factored |

---

## 2. Decision Tree: Which Pattern Should You Pick?

```mermaid
flowchart TD
    Start["What is your primary architectural driver?"] --> Q1{"Are features mostly independent\nworkflows / endpoints?"}
    Q1 -- "Yes (High feature velocity,\nCRUD + varied rules per endpoint)" --> VSA["Choose Vertical Slice Architecture (VSA)"]
    Q1 -- "No (Rich, shared domain model\nand complex invariants)" --> Q2{"Is the main risk external I/O\nswapability & multiple channels?"}
    Q2 -- "Yes (Multiple driving/driven adapters:\nREST, CLI, Kafka, 3rd-party APIs)" --> Hex["Choose Hexagonal Architecture\n(Ports & Adapters)"]
    Q2 -- "No (Enterprise DDD layering:\nDomain Model -> Domain Services -> App Services)" --> Onion["Choose Onion Architecture\n(Jeffrey Palermo)"]
    VSA --> Hybrid["Tip: Complex slices inside VSA can\nuse Hexagonal or Onion internally"]
```

---

## 3. Detailed "When to Use" & "When to Avoid" Guide

### Choose **Onion Architecture** When:
- You have a **rich, complex business domain** (e.g., banking, insurance, healthcare, ERP) where domain entities and domain services represent the core intellectual property.
- You want an explicit **internal layering structure** inside the core (`Domain Model` -> `Domain Services` -> `Application Services`) rather than leaving the core unstructured.
- Your application is long-lived (5+ years) and you expect ORMs, web frameworks, or UI technologies to be replaced while keeping the domain intact.
- **Avoid when:** Building a simple CRUD API, a small MVP, or a reporting/analytics service where 80% of requests just read/write database rows (you will end up with "lasagna architecture" of pass-through repositories).

### Choose **Hexagonal Architecture (Ports & Adapters)** When:
- Your application interacts with **multiple external systems or entry points** (e.g., HTTP REST + gRPC + Kafka consumer + scheduled CLI job driving the same core).
- You need **rock-solid, fast automated tests** by swapping real databases, payment gateways, or message brokers with in-memory test adapters.
- You want **strict boundary symmetry** (everything outside the hexagon is an equal adapter—the database is no different from a third-party REST API) without prescribing rigid internal rings.
- **Avoid when:** You have a single, stable database and a single HTTP API with trivial business logic, where creating port interfaces for every query adds ceremony without real swapability.

### Choose **Vertical Slice Architecture (VSA)** When:
- You want **high cohesion per feature and minimal coupling between features**—a developer can open one folder (`Features/Orders/CreateOrder/`) and see the endpoint, validation, handler, and query in one place.
- Different endpoints have **different architectural needs** (e.g., `GetOrderSummary` uses raw SQL/Dapper for speed, while `PlaceOrder` uses a rich domain aggregate).
- You want to **ship features fast** without touching 4 horizontal projects (`Controllers`, `Services`, `Repositories`, `Models`) for every small change.
- You are using **CQRS** (Command/Query separation) or mediator/handler pipelines.
- **Avoid when:** Dozens of features mutate the exact same complex state machine and enforce shared cross-cutting invariants—without discipline, naive VSA can duplicate business rules across slices.

---

## 4. Pragmatic Hybrids (How Senior Teams Combine Them)

These patterns are **not mutually exclusive**:

1. **Modular Monolith + VSA + Hexagonal**:
   - **Outer boundary**: Bounded contexts / modules (e.g., `Billing`, `Inventory`, `Identity`).
   - **Inside each module**: Vertical Slices for each use case (`CreateInvoice`, `IssueRefund`).
   - **Shared external integrations**: Hexagonal Ports & Adapters for payment gateways, email, or message buses.
2. **VSA with Domain Core (Onion/Rich Domain inside Slices)**:
   - Simple query slices talk directly to the database/ORM.
   - Complex command slices call into a shared `Domain` core (entities, value objects, domain services) that has zero infrastructure dependencies.
3. **Hexagonal + Onion**:
   - Hexagonal defines the **boundary** (Driving Ports, Driven Ports, Adapters).
   - Onion defines the **inside of the hexagon** (Domain Entities at the center, Domain Services, Application Services).

---

## 5. Anti-Patterns to Watch For

- **The 1:1 Interface Tax**: Creating `IOrderService` -> `OrderService` and `IOrderRepository` -> `OrderRepository` when there is only ever one implementation and no test/swap need.
- **Leaking ORM/Framework Attributes into Domain**: Putting `@Entity`, `[Table]`, or HTTP serialization attributes on core Onion/Hexagonal domain entities—this breaks inward dependency direction.
- **Anemic Domain in Onion/Hexagonal**: Moving all business logic into `ApplicationServices` while `Domain` classes are just getters/setters.
- **Copy-Paste Business Rules in VSA**: Duplicating complex tax or eligibility calculations across 5 slices instead of extracting a cohesive domain function or policy.
