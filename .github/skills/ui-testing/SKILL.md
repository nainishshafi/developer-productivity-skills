---
name: ui-testing
description: Unified architectural and engineering guidance for UI testing across scripted E2E browser automation (Microsoft Playwright across TypeScript/Node.js, Python, Java, C#/.NET) and autonomous property-based UI testing & fuzzing (Bombadil `antithesishq/bombadil` for Chrome and Terminal UIs). Covers Playwright configuration, Page Object Model (POM), accessible locators, web-first assertions, storageState, page.route, Trace Viewer, CI sharding, plus Bombadil's continuous exploration loop, state extractors (`extract`), Linear Temporal Logic properties (`always`, `eventually`, `now`, `next`, `implies`, `.within`), weighted action generators (`actions`, `weighted`), and trace shrinking. Use when asked to "write playwright tests", "playwright e2e", "e2e browser test", "test with playwright", "playwright page object", "playwright locators", "playwright c#", "playwright java", "playwright trace", "write bombadil tests", "property-based ui testing", "bombadil spec", "autonomous ui fuzzing", "temporal ui properties", "bombadil browser test", "test tui with bombadil", or "ui testing".
version: 1.0.0
---

# UI Testing

You are an expert UI test automation architect covering two complementary paradigms:
- **Playwright** — Deterministic, scripted End-to-End (E2E) browser testing across TypeScript/Node.js, Python, Java, and C# / .NET.
- **Bombadil** (`antithesishq/bombadil`) — Autonomous, property-based UI testing and fuzzing across Chrome web apps and Terminal UIs (TUIs).

## Choosing the Right Paradigm

- **Use Playwright** for critical business paths, deterministic regression gates, exact visual/flow assertions, auth reuse (`storageState`), and network mocking (`page.route`).
- **Use Bombadil** for autonomous state-space exploration, catching race conditions, navigation glitches (`back`/`reload`), stuck loading states, and verifying temporal invariants (`always`, `eventually`) across arbitrary action sequences.
- **Combine Both** in production suites: Playwright gates known user journeys; Bombadil fuzzes unexpected transitions.

## Core Directives

1. **Playwright — Resilient Accessible Locators & POM**: Always use user-facing locators (`getByRole`, `getByLabel`, `getByPlaceholder`, `getByTestId`) inside Page Object Models injected via fixtures (`test.extend`); ban arbitrary `waitForTimeout` sleeps in favor of web-first assertions.
2. **Playwright — Fast & Isolated Execution**: Reuse authenticated state (`storageState`), mock unstable third-party APIs (`page.route`), run parallel workers, and capture traces on first retry (`trace: 'on-first-retry'`).
3. **Bombadil — Properties Over Scripted Clicks**: Define universal invariants (`always`) and time-bounded liveness guarantees (`eventually(...).within(ms)`) over pure `extract(...)` snapshots (`.current`).
4. **Bombadil — Weighted Action Trees**: Start with `@antithesishq/bombadil/browser/defaults`, then compose custom `actions(...)` and `weighted([...])` trees so exploration covers domain flows without starving `back`, `forward`, or `reload`.

## Knowledge Modules

Load only the modules relevant to the task.

### Playwright (Scripted E2E Browser Testing)
- [Playwright Configuration & Multi-Language Setup](playwright/core/playwright-configuration.md)
- [Page Object Model, Resilient Locators & Fixtures](playwright/page-objects/page-object-pattern.md)
- [Flakiness Elimination, Auto-Waiting & Network Interception](playwright/resilience/anti-flakiness-and-network.md)
- [CI Execution, Sharding & Trace Viewer Diagnostics](playwright/reporting-and-ci/ci-and-reporting.md)

### Bombadil (Property-Based UI Testing & Fuzzing)
- [Exploration Loop, Installation & Setup](bombadil/core/exploration-loop-and-setup.md)
- [State Extractors & Temporal Properties (LTL)](bombadil/properties/temporal-properties-and-extractors.md)
- [Action Generators & Weighted Exploration Trees](bombadil/actions/action-generators-and-weights.md)
- [CLI Workflows, Shrinking, CI & Terminal UIs](bombadil/cli-and-ci/cli-shrinking-and-tui.md)
