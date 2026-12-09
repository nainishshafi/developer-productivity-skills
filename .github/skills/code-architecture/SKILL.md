---
name: code-architecture
description: Design and document per-workstream code architecture explaining how modules, design patterns, dependency boundaries, runtime flows, and test suites work together. Use when asked for "code architecture", "create code architecture", "how the code architecture will be used", "document module architecture", or "code arch for each".
version: 1.0.0
---

# Code Architecture

Generate concise, high-signal **per-workstream Code Architecture** documents (`code-architecture/CODE_ARCH_<WORKSTREAM>.md` + `code-architecture/README.md`) that explain **how the code is structured and used** at runtime and during development.

## Critical Guardrail (Lesson Learned)

> [!IMPORTANT]
> **Documentation vs. Empty Directory Scaffolding:**
> In a specification-first or planning repository (containing `REQUIREMENTS.md`, `ARCHITECTURE.md`, `plans/`, etc. without source code), requests like *"create folder for code architecture"* or *"code arch for each"* mean **creating a `code-architecture/` documentation folder with per-workstream `CODE_ARCH_*.md` guides**—NOT scaffolding empty `.gitkeep` source directories (`apps/`, `services/`). Only scaffold empty source directories when the user explicitly asks to scaffold code. If ambiguous, ask before creating directories.

## When to Use This Skill

- User asks for "code architecture", "code arch for each", or "how the code architecture will be used"
- User has a system architecture (`ARCHITECTURE.md`) or implementation plans (`plans/`) and needs module-level design patterns, dependency rules, and runtime interaction guides per workstream (Frontend, Core API, AI Workers, Evals, etc.)

## Workflow

### Step 1 — Identify Active Workstreams
1. Read `ARCHITECTURE.md`, `DATA_ARCHITECTURE.md`, `plans/README.md`, and `features/README.md` (if present) to identify the active workstreams.
2. Respect any user exclusions (e.g., if the user removed `infra`, do not generate `CODE_ARCH_INFRA.md`).

### Step 2 — Author `code-architecture/CODE_ARCH_<WORKSTREAM>.md`
For each workstream, include these four sections (keep each doc focused, ~60–120 lines):

1. **Architectural Pattern & Dependency Direction**
   - Name the pattern (e.g., *BFF + Functional Core / Imperative Shell*, *Modular Monolith with Ports & Adapters*, *Durable Workflow + Zero-Egress Gate*, *Batch Eval Pipeline + Statistical Gatekeeper*).
   - Include a valid Mermaid `flowchart` showing layer/module interactions and trust boundaries.
2. **Module Responsibilities & Design Patterns**
   - Table with columns: `Package / Layer | Pattern Used | How It Is Used`.
   - Ground every package name, DB table, endpoint, and rule ID in the project's existing specs.
3. **Key Runtime Flows & Guardrails**
   - Step-by-step trace of how requests, state transitions, privacy gates, or evals execute through the code layers.
4. **How Testing Binds to the Architecture**
   - Map unit tests, integration tests (e.g., Testcontainers, MSW, WireMock), and BDD runners/tags (`playwright-bdd`, `Cucumber-JVM`, `pytest-bdd`) to the exact layers they verify.

### Step 3 — Create `code-architecture/README.md` Index
- Summarize all workstreams in a single table linking each `CODE_ARCH_*.md` to its stack and corresponding `plans/IMPLEMENTATION_PLAN_*.md`.

## Quality Checklist

- [ ] No empty `.gitkeep` source directories created unless explicitly requested.
- [ ] Every workstream has its own `CODE_ARCH_<WORKSTREAM>.md` plus `code-architecture/README.md`.
- [ ] Every file path, table name, API route, and BDD tag matches the repository's actual specs.
- [ ] Mermaid diagrams use quoted labels when containing parentheses or brackets.
