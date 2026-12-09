# Monolith, Modular Monolith & Microservices

Choosing between a **Traditional Monolith**, a **Modular Monolith**, and **Microservices** is a **macro-architecture** decision about deployment units, data ownership, and team autonomy—distinct from (and complementary to) internal code patterns like [Onion](onion-architecture.md), [Hexagonal](hexagonal-architecture.md), and [Vertical Slice Architecture](vertical-slice-architecture.md).

---

## 1. The Monolith Spectrum & Distributed Trade-offs

Not all monoliths are the same. Understanding the distinction between different types of monoliths prevents teams from falling into **"Next Netflix syndrome"**—prematurely adopting microservices to solve what is actually a **module boundary** problem. Apply **Pain-Driven Architecture**: start simple and introduce distributed boundaries only when real pain points (slow delivery, team contention, orthogonal scaling) actually materialize.

```mermaid
flowchart LR
    T["Traditional Layered Monolith\n(Shared DB, horizontal layers)"] -->|"Unchecked coupling"| BBoM["Big Ball of Mud\n(No boundaries, tangled deps)"]
    T -->|"Enforce bounded contexts\n& schema isolation"| MM["Modular Monolith\n(1 deployable, strict modules)"]
    MM -->|"Extract only when scaling/org\nboundaries strictly require it"| MS["Microservices\n(N deployables, independent DBs)"]
    MS -->|"Shared DB / lockstep deploys"| DM["Distributed Monolith\n(Worst of both worlds)"]
```

### The Four Archetypes

1. **Traditional (Layered) Monolith**:
   - Single deployable unit organized horizontally (`Controllers` → `Services` → `Repositories` → single shared database).
   - **Strength**: Zero network overhead, simple local debugging, ACID transactions across everything, fast initial MVP delivery.
   - **Failure mode ("Big Ball of Mud")**: Without module boundaries, any service can join any table or call any other service, leading to tangled dependencies, risky deployments, and slow test suites.

2. **Modular Monolith**:
   - Single deployable unit partitioned vertically into **self-contained business modules** (Bounded Contexts such as `Billing`, `Inventory`, `Identity`).
   - Each module owns its **private domain logic and data** (separate DB schemas or non-overlapping table ownership) and exposes **only a narrow public API** (in-process facade/interface or domain events) to other modules.
   - **Strength**: Retains monolith operational simplicity (one CI/CD pipeline, one process, zero network latency) while delivering microservice-grade logical decoupling.

3. **Microservices**:
   - Multiple independently deployable processes, each owning its own database/datastore and communicating over a network (HTTP/gRPC, Kafka/RabbitMQ).
   - **Strength**: Independent deployment cadence, orthogonal horizontal scaling, technology heterogeneity, and strict fault/team isolation for large orgs.
   - **Cost**: Network serialization, eventual consistency, distributed tracing, saga/outbox orchestration, and higher DevOps overhead.

4. **Distributed Monolith (Anti-Pattern)**:
   - Services are split across network boundaries, **but** they still share a database, require synchronized lockstep deployments, or form synchronous RPC call chains where one failure cascades everywhere.
   - **Rule**: A distributed monolith has all the operational cost of microservices and all the coupling of a Big Ball of Mud. Always prefer a **Modular Monolith** over a distributed monolith.

---

## 2. Quick Comparison Matrix

| Criterion | Traditional Monolith | Modular Monolith | Microservices |
| :--- | :--- | :--- | :--- |
| **Deployment Units** | 1 | 1 | Many (1 per service) |
| **Database Ownership** | Single shared schema | 1 DB, **isolated schemas/tables per module** | Separate DB per service |
| **Inter-Module Calls** | Direct method calls anywhere | **Public module API / in-process events only** | Network (REST/gRPC/Message Broker) |
| **Transactions** | Single ACID transaction | ACID within module; **events/outbox across modules** | Eventual consistency (Sagas/Outbox) |
| **Operational Overhead** | Very Low | Low | High (orchestration, tracing, retries) |
| **Refactoring Cost** | Easy early, hard at scale | Easy (IDE rename/move across modules) | High (versioned APIs, contract tests) |
| **Best Fit** | Small MVPs, 1–3 devs, short-lived tools | **Default for most SaaS & enterprise apps (2–50 devs)** | Large orgs (50+ devs), orthogonal scaling/SLAs |
| **Main Risk** | Degrades into Big Ball of Mud | Boundary erosion if not enforced by CI/tests | Premature distribution, network latency, ops drag |

---

## 3. Decision Tree: Which Macro-Architecture Should You Pick?

```mermaid
flowchart TD
    Start["What is your team & system context?"] --> Q1{"Small MVP / <3 devs /\nsimple CRUD domain?"}
    Q1 -- "Yes" --> Mono["Start with a clean Monolith\n(or Vertical Slices)"]
    Q1 -- "No (Growing team or\nmultiple domain areas)" --> Q2{"Do you strictly need independent\ndeployments, polyglot runtimes,\nor orthogonal scaling per domain?"}
    Q2 -- "No" --> ModMono["Choose Modular Monolith\n(Default recommendation)"]
    Q2 -- "Yes (Proven bottleneck or\nlarge autonomous teams)" --> Micro["Extract targeted Microservices\n(Keep the rest modular)"]
```

### Choose **Modular Monolith** When:
- You are building a **new non-trivial system** and want clean boundaries without paying the distributed-systems tax on Day 1.
- You have **multiple teams or domain areas** (`Orders`, `Billing`, `Shipping`) working in one codebase and want to prevent merge conflicts and cross-domain spaghetti.
- You want a **low-risk path to microservices later**: well-isolated modules can be extracted into standalone services via Strangler Fig without rewriting domain logic.

### Choose **Traditional Monolith** When:
- Building a **small MVP, prototype, or internal tool** with 1–3 developers where speed of validation matters more than long-term modular boundaries.
- Even then, organize by **Vertical Slices** (`Features/...`) rather than giant horizontal `Services/` folders so it can evolve cleanly.

### Extract **Microservices** Only When:
- **Orthogonal scaling**: One subsystem (e.g., video transcoding, ML inference, high-throughput ingestion) has drastically different CPU/memory/SLA needs from the rest of the app.
- **Independent deployment / compliance**: PCI/HIPAA isolation or 50+ engineers stepping on each other's release trains.
- **Proven organizational boundary**: Conway's Law dictates separate teams with separate release lifecycles.

---

## 4. Designing a Modular Monolith (4 Non-Negotiable Rules)

A Modular Monolith fails if "modules" are just folders. Enforce these four boundaries:

1. **Functional Over Technical Partitioning & Explicit Public APIs**:
   - Partition top-level packages/folders by **functional sub-domains** (`catalog`, `order`, `inventory`, `payment`, `shipping`), never by technical layers (`controller`, `service`, `entity`, `repository`). Use layered, VSA, or hexagonal structure *inside* each module.
   - Each module exposes a thin public contract (`ModuleApi` / `Contracts` / `Events`) and keeps its domain entities, repositories, and handlers `internal` / package-private. Other modules may **never** reach into internal repositories or entities.
   - **Keep Shared Modules Tiny**: Restrict `shared` / `common` modules to basic utilities and cross-cutting primitives—never dump core business logic there. If two modules are heavily coupled, merge them or re-evaluate boundaries instead of forcing an artificial split.

2. **Data Isolation Progression (Toward Private Schemas)**:
   - Evolve data decoupling in stages: **Unrestricted shared access** → **Single-writer / multiple-reader tables** → **Module-owned private schemas** (e.g., `billing.invoices`, `inventory.stock`) with separate `DbContext`/ORM mappings.
   - Never `JOIN` or enforce foreign keys across module schemas. If `Orders` needs a customer's display name, query `Identity`'s public module API or maintain a read projection updated via domain events.

3. **Break Cyclic Dependencies & Decouple Cross-Module Flows**:
   - Circular dependencies between modules (`Order` ↔ `Payment`) create tight coupling and break build rules. Break cycles using **in-process domain events** (or a transactional Outbox table) or **dependency inversion** (extracting an interface).
   - Within a module: use strong ACID transactions. Across modules: prefer asynchronous events so `Billing` reacts to `OrderPlaced` without `Orders` knowing how `Billing` works.

4. **Enforce Boundaries with Tooling & Build-Module Graduation**:
   - Lock in dependency rules and cycle checks in CI so violations fail the build:
     - **Java / Spring**: `Spring Modulith` (verifies boundaries, runs module-scoped tests, auto-generates dependency diagrams) and `ArchUnit` (`noClasses().that().resideInAPackage("..billing..").should().dependOnClassesThat().resideInAPackage("..inventory.internal..")`)
     - **C# / .NET**: `NetArchTest` / `ArchUnitNET`
     - **TypeScript / JS**: `eslint-plugin-boundaries` or Nx module boundary rules
     - **Python**: `import-linter` contracts
   - **Graduating Stricter Isolation**: Once package-level boundaries stabilize, teams can promote modules to **separate build modules** (Maven/Gradle modules, `.csproj` assemblies, workspace packages) for compile-time enforcement and selective packaging.

---

## 5. Combining Macro & Internal Architectures

Macro-architecture (how you deploy and partition domains) composes directly with internal application patterns:

```text
src/
├── Modules/
│   ├── Billing/                          # Bounded Context (Modular Monolith)
│   │   ├── Billing.Contracts/            # Public DTOs, Commands, Integration Events
│   │   ├── Features/                     # Vertical Slice Architecture (VSA)
│   │   │   ├── IssueInvoice/
│   │   │   └── ProcessRefund/
│   │   ├── Domain/                       # Onion/Rich Domain invariants (zero infra deps)
│   │   └── Infrastructure/               # Hexagonal Adapters (Stripe, Postgres schema: billing)
│   └── Inventory/
│       ├── Inventory.Contracts/
│       └── ...                           # Own schema: inventory
└── Host/                                 # Single composition root & HTTP/worker entrypoint
```

- **Outer boundary**: **Modular Monolith** (strict bounded contexts + isolated schemas).
- **Inside each module**: **Vertical Slice Architecture (VSA)** for feature cohesion.
- **Complex slices / external I/O**: **Onion** domain cores and **Hexagonal** ports/adapters for swappable external gateways.

---

## 6. Runtime Pitfalls of Sharing a Process

Because modules in a Modular Monolith share a single runtime, watch for operational coupling:
- **Shared Transactions**: Accidentally spanning one DB transaction across multiple modules couples their failure modes and lock lifetimes.
- **Connection & Thread Pool Starvation**: A slow or noisy module (e.g., bulk reporting) can exhaust the shared DB connection pool or HTTP worker threads for critical modules (e.g., checkout).
- **Deadlocks & Container/API Collisions**: Conflicting lock acquisition orders across tables or overlapping DI bean/route registrations in the shared host.

---

## 7. Real-World Failure Case: Microservice Sprawl (Uber Eats India → DOMA)

Over-granular microservices introduce distributed failure modes that do not exist in a Modular Monolith. Uber's 2,200+ microservice sprawl (later 4,000+) in high-volume, network-constrained markets like Uber Eats India illustrates four classic traps:

- **Missing Cross-Service Idempotency**: Without strict idempotency keys across separate `order` and `payment` microservices, concurrent/repeated retries on spotty mobile networks allowed users to claim multiple cashback payouts for a single order.
- **Synchronous Hop Latency**: Chaining synchronous RPC calls across dozens of services (pricing, promo validation, restaurant availability, courier dispatch) over congested 3G/4G networks caused cascading timeouts and failed checkouts.
- **Cross-Team Coordination Drag**: Adapting rigid global microservices for local workflows (Cash on Delivery, UPI, street-level pin drops, tiered discounting) required coordinating changes across dozens of global teams—destroying feature velocity.
- **Cascading Retry Storms**: During flash sales, failures in non-critical services (promo engines, loyalty trackers) triggered aggressive retry loops that degraded core order placement.

> [!TIP]
> **The Industry Convergence**: These exact pain points drove Uber to refactor 4,000+ services into **Domain-Oriented Microservice Architecture (DOMA)**—grouping fine-grained services back into cohesive domain layers behind clean gateway APIs, the distributed equivalent of **Modular Monolith** boundaries.

---

## 8. Migration Path: Monolith → Modular Monolith → Microservices

1. **Untangle the Big Ball of Mud**: Identify bounded contexts, break cyclic dependencies (via domain events or dependency inversion), and reorganize top-level packages by functional domain rather than technical layer.
2. **Isolate Data Ownership**: Progress from shared tables → single-writer/multiple-reader → module-owned private schemas, eliminating cross-schema `JOIN`s and foreign keys.
3. **Add Fitness Tests & Build Modules**: Lock in module boundaries with `Spring Modulith` / `ArchUnit` / `NetArchTest` / `import-linter` / `eslint-plugin-boundaries`, graduating to separate build modules if stricter isolation is needed.
4. **Extract Deliberately (If Ever Needed)**: Separate persistence, remove any remaining shared transactions or cross-schema queries, and introduce network/event boundaries. Monitor closely and **be ready to roll back** if extraction causes business disruption—no domain rewrite is required when module boundaries are already clean. *(See [Legacy Code Modernization](file:///.github/skills/legacy-code-modernization/SKILL.md) for Strangler Fig & Branch by Abstraction mechanics.)*
