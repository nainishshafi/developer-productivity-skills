# State Extractors & Temporal Properties (LTL)

Bombadil specifications separate **what is observed** (`extract`) from **what must hold over time** (Linear Temporal Logic properties).

## State Extractors (`extract`)

`extract` registers an observer function that receives the current target state (for browsers, `state.document`, `state.window`, etc.) and returns a plain, serializable value on every step of the exploration loop.

- Access the latest extracted value inside any property via `.current`.
- Keep extractors pure and fast: query DOM state or compute counts/flags without mutating the page.

```typescript
import { extract } from "@antithesishq/bombadil";

const itemCount = extract(
  (state) => state.document.querySelectorAll("[data-testid='cart-item']").length
);

const isLoading = extract(
  (state) => state.document.querySelector("[aria-busy='true']") !== null
);

const errorMessage = extract(
  (state) => state.document.body.querySelector(".error")?.textContent ?? null
);
```

## Temporal Property Combinators

Export properties as named exports from your spec file. Bombadil evaluates all exported properties continuously across state transitions.

| Combinator | Meaning | Typical Use Case |
|------------|---------|------------------|
| `always(p)` | Invariant: `p` must hold in **every** explored state | No uncaught error banners, layout invariants, non-negative counters |
| `eventually(p)` | Guarantee: `p` must become true at some future state | Loading indicators clear, async saves settle |
| `.within(ms)` | Time bound on `eventually` | Transient states must resolve within `5000` ms |
| `now(fn)` | Evaluates `fn` at the current step (often returning a nested temporal formula) | Triggering a conditional `eventually` when an event occurs |
| `next(p)` | Asserts `p` holds on the immediately following state | Single-step transition invariants |
| `and(p, q)` | Both temporal formulas `p` and `q` must hold | Composing compound invariants |
| `implies(p, q)` | If `p` holds, `q` must also hold | Conditional invariants (`isLoggedIn implies hasAvatar`) |

## Common Property Patterns

### 1. Invariant: Never Show Fatal UI State
```typescript
import { always, extract } from "@antithesishq/bombadil";

const hasFatalError = extract(
  (state) => state.document.body.textContent?.includes("Something went wrong") ?? false
);

export const noFatalErrorBoundary = always(() => !hasFatalError.current);
```

### 2. Bounded Liveness: Transient Errors or Spinners Must Clear
Use `always(now(...))` to check that whenever a transient state appears, it resolves within a bounded time:

```typescript
import { always, eventually, extract, now } from "@antithesishq/bombadil";

const errorMessage = extract(
  (state) => state.document.body.querySelector(".error")?.textContent ?? null
);

export const errorEventuallyDisappears = always(
  now(() => {
    const errorText = errorMessage.current;
    if (errorText !== null) {
      return eventually(() => errorMessage.current === null).within(5000);
    }
    return true;
  })
);
```

### 3. Conditional Implication Across States
```typescript
import { always, extract, implies, now } from "@antithesishq/bombadil";

const submitDisabled = extract(
  (state) => (state.document.querySelector("button[type='submit']") as HTMLButtonElement | null)?.disabled ?? false
);

const isSubmitting = extract(
  (state) => state.document.querySelector("[data-submitting='true']") !== null
);

export const submitButtonLockedWhileSubmitting = always(
  implies(
    now(() => isSubmitting.current),
    now(() => submitDisabled.current)
  )
);
```

## Anti-Patterns to Avoid

- **Unbounded `eventually(...)`**: Without `.within(ms)`, a stuck spinner may only fail at the very end of a run instead of failing fast with a tight bound.
- **Side Effects in `extract`**: Never click, focus, or mutate DOM nodes inside `extract`; all mutations belong in action generators.
- **Overly Specific Value Assertions**: Avoid asserting exact hardcoded copy that changes frequently; assert structural invariants (non-empty, consistent counts, absence of error states).
