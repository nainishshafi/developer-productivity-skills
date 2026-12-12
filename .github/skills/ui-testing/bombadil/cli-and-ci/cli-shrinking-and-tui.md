# CLI Workflows, Shrinking, CI & Terminal UIs

## CLI Commands

The `bombadil` CLI drives browser and terminal test campaigns, fuzzing, trace shrinking, and trace inspection.

```bash
# Run a bounded property-based browser test against a local or staging origin
bombadil browser test --time-limit=1m http://localhost:3000

# Run headlessly in CI
bombadil browser test --headless --time-limit=2m http://localhost:3000

# Fuzzing, trace shrinking, and inspection subcommands
bombadil browser fuzz [OPTIONS] <ORIGIN>
bombadil browser shrink [OPTIONS] <TRACE>
bombadil browser inspect [OPTIONS] <TRACE>
```

### Exit Code Semantics

Use exit codes in CI scripts to distinguish infrastructure errors from property violations:

| Exit Code | Meaning |
|-----------|---------|
| `0` | Test or fuzzing campaign completed without violations (or reached time limit cleanly) |
| `1` | General / CLI / runtime error |
| `2` | Property violation(s) detected (takes precedence over general errors) |

## Trace Shrinking

When Bombadil detects a property violation during random exploration, the raw failing trace may contain dozens of irrelevant intermediate actions. Use `bombadil browser shrink` to minimize the interaction sequence down to a minimal reproducible counterexample, and `bombadil browser inspect` to examine the state transitions and extracted snapshots at each step.

## CI/CD & Antithesis Integration

- **Local & CI**: Run `bombadil browser test --headless --time-limit=2m <ORIGIN>` as a non-blocking nightly/PR fuzzing job or post-deploy staging check, archiving failing traces as CI artifacts.
- **Antithesis Platform**: Because Bombadil is built by Antithesis, specifications can scale from local Chrome runs into deterministic simulation environments inside the Antithesis platform for deeper fault-injection and concurrency fuzzing.

## Terminal UI (TUI) Testing

Beyond web browsers, Bombadil supports property-based testing of **terminal user interfaces (TUIs)** via pseudo-terminals (`portable-pty`) and virtual terminal emulation (`libghostty-vt`), applying the same exploration loop:
1. Extract text/cursor/screen state from the virtual terminal buffer.
2. Evaluate temporal properties over terminal state transitions.
3. Generate keyboard/control inputs autonomously and await terminal output updates.
