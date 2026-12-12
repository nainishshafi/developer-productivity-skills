# Action Generators & Weighted Exploration Trees

Bombadil explores the UI using **action generators** arranged in a tree. By default, branches are selected uniformly, and you can shape exploration probabilities with `weighted`.

## Using Default Browser Actions

For most web applications, start by re-exporting Bombadil's built-in browser defaults, which provide clicks, form inputs, scrolling, and browser navigation:

```typescript
export * from "@antithesishq/bombadil/browser/defaults";
```

Individual default generators are also importable from `@antithesishq/bombadil/browser/defaults/actions` (`clicks`, `back`, `forward`, `reload`, etc.).

## Defining Custom Action Generators (`actions`)

Use `actions` from `@antithesishq/bombadil/browser` to return an array of `ActionTemplate` values based on the current UI state:

```typescript
import { actions } from "@antithesishq/bombadil/browser";

export const domainActions = actions(() => {
  return [
    // Return custom action templates tailored to available UI controls
  ];
});
```

## Steering Exploration with `weighted`

Combine default and custom action generators into a probability-weighted tree using `weighted` from `@antithesishq/bombadil`. Each entry is a `[weight, generator]` tuple:

```typescript
import { weighted } from "@antithesishq/bombadil";
import { back, clicks, forward, reload } from "@antithesishq/bombadil/browser/defaults/actions";

export const navigation = weighted([
  [10, clicks],   // Heavily favor interactive element clicks
  [1, back],      // Occasional browser back navigation
  [1, forward],   // Occasional browser forward navigation
  [1, reload],    // Occasional full page reload
]);
```

### Best Practices for Action Weights
- **Keep `back`, `forward`, and `reload` non-zero**: Many real-world SPA state bugs (stale closures, broken URL state, lost form drafts) only surface when history navigation or reloads interleave with clicks.
- **Avoid starving deep flows**: If an app requires authentication or multi-step setup, give setup/domain actions higher weight or seed the starting state so the explorer reaches deep screens quickly.
- **Scope destructive or external actions**: Filter out external links (OAuth/third-party sites) or destructive admin actions unless intentionally testing them in an isolated environment.
