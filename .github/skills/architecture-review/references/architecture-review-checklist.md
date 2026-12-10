# Architecture Review Checklist

Use this checklist when reviewing a codebase, ADR, RFC, or pull request. Mark each applicable item **PASS**, **FAIL**, or **N/A** with file/component evidence.

---

## 1. Macro-Architecture & Module Boundaries
- [ ] **Right-Sized Topology**: Deployment topology matches actual team size and scaling needs (no "Next Netflix syndrome" or premature microservices for <20 devs without orthogonal scaling pain).
- [ ] **Functional Over Technical Partitioning**: Top-level modules/packages represent business domains (`orders`, `billing`, `inventory`), not horizontal technical layers (`controllers`, `services`, `repositories`).
- [ ] **Explicit Public Contracts**: Modules/services expose narrow public APIs (`Contracts`, `ModuleApi`, events) and hide internal domain entities and repositories.
- [ ] **No Cyclic Dependencies**: Dependency graph between modules is a strict DAG; cycles (e.g., `Order` ↔ `Payment`) are broken via domain events or dependency inversion.
- [ ] **Tiny Shared Kernel**: `shared` / `common` modules contain only basic utilities and cross-cutting primitives—not core business logic.
- [ ] **No Distributed Monolith**: Independently deployed services do not share a database, deploy in lockstep, or form fragile synchronous RPC chains.

## 2. Data Ownership & Persistence
- [ ] **Isolated Schema / Data Ownership**: Each bounded context owns its tables/schema exclusively (no cross-module SQL `JOIN`s, foreign keys, or shared mutable tables).
- [ ] **Decoupled Cross-Module Reads**: Cross-module data needs use public module APIs or event-driven read projections rather than direct table queries.
- [ ] **Safe Schema Evolution**: Database migrations support zero-downtime rolling deploys and rollbacks (expand-and-contract pattern).
- [ ] **Transactional Outbox (Where Needed)**: Cross-module or cross-service state changes + event publishing are atomic (no dual-write race conditions).

## 3. Internal Dependency Direction & Code Hygiene
- [ ] **Inward Dependency Direction** *(Onion / Hexagonal)*: Domain core has zero dependencies on ORMs, web frameworks, or external SDKs.
- [ ] **Feature Cohesion** *(Vertical Slice)*: Feature slices are self-contained without forced cross-slice abstraction or copy-pasted business invariants.
- [ ] **No Over-Engineering**: No 1:1 single-implementation interfaces (`IService` → `Service`), redundant DTO mapping layers, or speculative abstractions.
- [ ] **Thin Composition Root & Config-Driven Adapters**: When domain/layer folders are used, the entrypoint (`main.py`, `app.ts`, `Program.cs`) stays a thin composition root (wiring DI, lifecycle, and mounted routers) rather than holding all route handlers inline, and adapters read shared defaults/scopes from config rather than hardcoding cross-domain lists.

## 4. Distributed Systems & Network Resilience *(Microservices & External I/O)*
- [ ] **Strict Idempotency Keys**: All mutating, payment, promo, and cashback endpoints enforce idempotency keys across retries and concurrent requests.
- [ ] **Bounded Timeouts & Retries**: Every network call has explicit connect/read timeouts and bounded retries with exponential backoff + jitter (preventing retry storms).
- [ ] **Circuit Breakers & Graceful Degradation**: Non-critical dependencies (recommendations, loyalty, promos) fail open/degrade gracefully without blocking core checkout/order paths.
- [ ] **Minimal Synchronous Hops**: Critical user journeys avoid deep synchronous RPC fan-out chains that amplify tail latency on unreliable mobile networks.

## 5. Runtime Isolation & Operability *(Monoliths & Services)*
- [ ] **Scoped Transactions**: Database transactions stay within a single module/aggregate; no long-held or cross-module transactions.
- [ ] **Resource Pool Isolation (Bulkheads)**: Heavy/noisy workloads (batch reports, exports) cannot starve shared DB connection pools or HTTP worker threads.
- [ ] **Graceful Shutdown & Task Draining**: Background task managers drain or cancel in-flight tasks via lifecycle hooks (`lifespan`, `SIGTERM`) on shutdown.
- [ ] **Automated Architecture Fitness Tests**: Module boundaries and cycle checks are enforced in CI (`Spring Modulith`, `ArchUnit`, `NetArchTest`, `eslint-plugin-boundaries`, `import-linter`).
- [ ] **Vendor-Neutral Observability**: Structured logging, metrics, and distributed tracing (OpenTelemetry) are wired across module/service boundaries.
