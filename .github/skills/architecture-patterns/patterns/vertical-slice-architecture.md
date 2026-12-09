# Vertical Slice Architecture (VSA)

Popularized by **Jimmy Bogard** (2018), Vertical Slice Architecture organizes code around **business features / use cases** rather than technical horizontal layers (`Controllers`, `Services`, `Repositories`).

---

## 1. Core Concept: Minimize Coupling *Between* Slices, Maximize Cohesion *Within* a Slice

Traditional layered architecture groups files by technical role, forcing a single feature change to touch 4–5 folders. VSA groups everything needed for one request/feature into a single vertical slice.

```mermaid
flowchart TB
    subgraph VSA["Vertical Slice Architecture"]
        direction LR
        subgraph S1["Slice: CreateOrder"]
            E1["Endpoint"] --> V1["Validator"] --> H1["Handler"] --> D1["ORM / Domain"]
        end
        subgraph S2["Slice: GetOrderSummary"]
            E2["Endpoint"] --> H2["Handler"] --> D2["Raw SQL / Read Model"]
        end
        subgraph S3["Slice: CancelOrder"]
            E3["Endpoint"] --> H3["Handler"] --> D3["Domain Aggregate"]
        end
    end
```

### Core Principles
1. **Axis of Change = Feature**: Add, modify, or delete a feature by touching one folder/file.
2. **Per-Slice Design Freedom**: `GetOrderSummary` can use a fast raw SQL query, while `PlaceOrder` uses a rich domain aggregate—no forced uniformity.
3. **Avoid Premature Shared Abstractions**: Do not create a shared `OrderService` just because two slices touch the `orders` table. Extract shared logic only when true domain invariants or behavior genuinely repeat.

---

## 2. When to Use Vertical Slice Architecture

### Use It When:
- **High feature velocity & frequent product iteration**: Teams ship independent endpoints, workflows, or user stories weekly.
- **CQRS / Request-Handler style APIs**: Reads and writes have very different needs (fast denormalized reads vs. validated transactional writes).
- **Mixed complexity across endpoints**: Some endpoints are simple CRUD, while others have complex rules—VSA avoids forcing heavy Onion/Hexagonal ceremony onto simple endpoints.
- **Small-to-medium agile squads**: Developers own a feature end-to-end without merge conflicts across shared `Service` or `Repository` mega-files.

### Avoid It When:
- **Heavy cross-feature invariant coupling**: If 15 different endpoints mutate the same complex state machine with overlapping business rules, naive VSA without a shared Domain core leads to duplicated or inconsistent rules.
- **Strict framework/DB swapability is mandated**: If you must swap databases or run the exact same use case across multiple protocols (CLI + gRPC + HTTP) without duplication, pair VSA handlers with **Hexagonal** ports or a shared **Domain** core.

---

## 3. Canonical Directory Layout

```text
src/
└── Features/
    ├── Orders/
    │   ├── CreateOrder/
    │   │   ├── CreateOrderEndpoint.cs / route.ts
    │   │   ├── CreateOrderCommand.cs
    │   │   ├── CreateOrderValidator.cs
    │   │   └── CreateOrderHandler.cs
    │   ├── GetOrderById/
    │   │   ├── GetOrderByIdEndpoint.cs
    │   │   └── GetOrderByIdHandler.cs      # Direct read query, no repo needed
    │   └── CancelOrder/
    │       ├── CancelOrderEndpoint.cs
    │       └── CancelOrderHandler.cs
    └── Shared/                             # Cross-cutting only (Auth, Logging, DB Context)
        └── Persistence/
```

*(For C#/.NET examples with MediatR, see [C# Architecture & DI](file:///.github/skills/csharp-developer/core/architecture-and-di.md).)*

---

## 4. VSA + Domain Core (The Sweet Spot)

VSA does **not** mean "no domain model":
- **Simple Query Slices**: Query the database directly and project to a response DTO.
- **Complex Command Slices**: Delegate invariant checks and state transitions to a rich `Domain` entity/aggregate (just like Onion/Hexagonal), while keeping the slice handler thin.
- **Cross-Cutting Concerns**: Handle logging, validation, auth, and transactions in middleware or a mediator pipeline—not inside every slice.

---

## 5. Common Pitfalls & Guardrails

- **Pitfall: Copy-Paste Domain Rules** — Duplicating a complex pricing or eligibility formula in 4 slices. *Fix:* Extract a cohesive `Domain` policy or pure function when the rule represents a single business truth (not accidental similarity).
- **Pitfall: Slice-to-Slice Direct Calls** — Slice A calling Slice B's handler directly creates hidden coupling. *Fix:* Extract shared logic into a domain service/helper, or communicate asynchronously via domain events.
- **Pitfall: God `Shared/` Folder** — Dumping everything into `Common/` or `Shared/` recreates the horizontal tangle VSA was meant to eliminate. *Fix:* Keep `Shared/` strictly for cross-cutting infrastructure and true shared domain primitives.
