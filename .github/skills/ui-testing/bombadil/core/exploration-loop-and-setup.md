# Bombadil Exploration Loop, Installation & Setup

Bombadil (`antithesishq/bombadil`, created by Oskar Wickström at Antithesis) is a property-based UI testing and fuzzing framework. Instead of executing a fixed script of clicks and assertions, it drives live Chrome browsers and terminal UIs through a continuous state-exploration loop.

## The Continuous Exploration Loop

On every iteration against a live target, Bombadil executes four phases:

1. **Extract state**: Runs `extract(...)` observers against the current UI state (such as DOM nodes, text, or terminal cells) to produce plain data snapshots.
2. **Evaluate properties**: Checks invariants (`always`), guarantees (`eventually`), and temporal formulas over the extracted state history, recording any violations.
3. **Select and perform an action**: Chooses the next action from configured action generators (weighted trees of clicks, inputs, scrolling, navigation, or custom actions) based on the current state and executes it.
4. **Await events**: Waits for meaningful events—such as DOM mutations, navigations, or timeouts—before repeating the cycle.

```
  ┌──────────────────┐
  │ 1. Extract State │ ◄──────────────────────┐
  └────────┬─────────┘                        │
           ▼                                  │
  ┌─────────────────────┐                     │
  │ 2. Evaluate         │                     │
  │    Properties (LTL) │                     │
  └────────┬────────────┘                     │
           ▼                                  │
  ┌──────────────────────┐                    │
  │ 3. Select & Perform  │                    │
  │    Action (Weighted) │                    │
  └────────┬─────────────┘                    │
           ▼                                  │
  ┌──────────────────────┐                    │
  │ 4. Await Events      │ ───────────────────┘
  │    (DOM / Nav / TMO) │
  └──────────────────────┘
```

## Installation

### TypeScript / Node.js Specifications
Install `@antithesishq/bombadil` as a dev dependency to get TypeScript type definitions, temporal combinators, and default browser action generators:

```bash
npm install --save-dev @antithesishq/bombadil
```

Add a script to `package.json`:

```json
{
  "scripts": {
    "test:bombadil": "bombadil browser test --time-limit=1m http://localhost:3000"
  }
}
```

### CLI & Engine Binaries
The core engine is written in Rust (`lib/bombadil`, `lib/bombadil-cli`) and can be installed or run via:
- **Precompiled Binaries**: Download `bombadil-aarch64-darwin` or `bombadil-x86_64-linux` from GitHub Releases (`antithesishq/bombadil`).
- **Nix**: `nix run github:antithesishq/bombadil -- --version`
- **Docker**: `docker run antithesishq/bombadil --version`
- **Cargo (from source)**:
  ```bash
  cargo build -p bombadil-cli
  RUST_LOG=bombadil=debug cargo run -- browser test http://localhost:3000 --headless
  ```

## Minimal Specification File

Create a TypeScript spec (e.g., `bombadil.spec.ts`) that exports properties and default browser actions:

```typescript
import { always, extract } from "@antithesishq/bombadil";
export * from "@antithesishq/bombadil/browser/defaults";

const heading = extract(
  (state) => state.document.querySelector("h1")?.textContent?.trim() ?? ""
);

export const alwaysHasHeading = always(() => heading.current.length > 0);
```

## When to Use Bombadil vs. Playwright

| Dimension | Bombadil (`bombadil-tester`) | Playwright (`playwright-tester`) |
|-----------|------------------------------|----------------------------------|
| **Paradigm** | Property-based autonomous exploration | Scripted deterministic user journeys |
| **Assertions** | Temporal formulas (`always`, `eventually`) over state history | Point-in-time web-first assertions (`expect(locator)`) |
| **Strength** | Finding unexpected state bugs, race conditions, navigation glitches, stuck UIs | Verifying exact business workflows, visual/checkout regression gates |
| **Reproduction** | Trace shrinking to minimal failing action sequence | Deterministic replay + Trace Viewer |
