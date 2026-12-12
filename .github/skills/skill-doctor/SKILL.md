---
name: skill-doctor
description: >-
  Reads unprocessed learnings from project-memory (journal and ledger), triages whether each lesson should update an existing skill, scaffold a new skill via skill-creator, or be skipped, applies anti-bloat edits to the right skill module, audits and optimizes existing skills (diagnosing vague triggers, bloated instructions, orphan assets, edge-case blind spots, and missing verification steps to propose targeted patches), and marks learnings as promoted. Runs periodically inside software-factory-agent or on demand. Use when asked to "skill doctor", "run skill doctor", "update skills from memory", "evolve skills from learnings", "heal skills", "promote learnings to skills", "audit skill health", "audit skill", "optimize skill", or "inspect skill quality".
version: 1.4.0
---

# Skill Doctor

Closed-loop continuous improvement skill that converts hard-won `project-memory` learnings into durable repository skills—updating existing skill modules, creating new skills when recurring capability gaps emerge, and auditing all skill health.

---

## When to Use This Skill

- Immediately when a task establishes a reusable learning, including user corrections and remediation findings.
- After debugging a tricky platform, security, framework, or tooling trap that future sessions must not repeat.
- When auditing or optimizing an existing skill's `SKILL.md`, `references/`, and `scripts/` for vague triggers, instruction bloat, edge-case blind spots, or missing verification steps.
- When asked to `"run skill doctor"`, `"update skills from memory"`, `"evolve skills from learnings"`, `"promote learnings to skills"`, `"audit skill health"`, or `"optimize skill <name>"`.

---

## Mode A — Memory-Driven Skill Evolution

### Immediate Promotion Requirement

Process every newly established learning in the same task. For a reusable rule, update its owning skill as soon as the evidence is sufficient; saving memory alone is incomplete. Do not wait for a batch threshold, another user request, or final delivery. Deduplicate rules already enforced and keep transient task details in memory. Validate the patch and global visibility before marking it promoted. If permissions or unresolved evidence block promotion, record and disclose the specific pending target instead of claiming completion.

### Step 1 — Harvest Unprocessed & Current-Session Learnings

1. **Project Memory:** Retrieve pending `journal` and `ledger` learnings via the `project-memory` MCP tool `get_unprocessed_learnings`, or run the diagnostic CLI:

   ```powershell
   .\.venv\Scripts\python.exe .github/skills/skill-doctor/scripts/skill-doctor.py diagnose
   ```

   *(Prefer local `.venv` (`.\.venv\Scripts\python.exe` / `.venv/bin/python`) or shared `agent-venv` (`$env:USERPROFILE\.gemini\agent-venv\Scripts\python.exe` / `~/.gemini/agent-venv/bin/python`).)*

2. **Current-Session Learnings:** Sweep the active conversation for **all** reusable lessons not yet promoted (user corrections, bugs diagnosed, API/runtime traps, and architectural refactors), even if they were not saved to `project-memory`. Do not skip promotion or exit early just because `get_unprocessed_learnings` returns `0`.

If `0` pending memory learnings **and** `0` unpromoted session learnings exist, run `audit-skills` to verify repository health and exit cleanly.

---

### Step 2 — Triage & Route Each Learning

Consult [references/skill-evolution-rubric.md](references/skill-evolution-rubric.md) and classify each pending memory into one of three actions:

| Classification | Criteria | Action |
|---|---|---|
| **`UPDATE_EXISTING_SKILL`** | Matches an existing skill domain and adds a reusable pitfall, guardrail, command convention, or pattern not yet documented. | Edit the target skill module (or `SKILL.md` / `references/`) and mark `promoted`. |
| **`CREATE_NEW_SKILL`** | An established reusable workflow has no suitable existing owning skill. | Scaffold a focused skill via `skill-creator`, populate and register it, validate, and mark `promoted`; do not wait for a second learning. |
| **`SKIP_TRANSIENT`** | Already documented in the target skill (`ALREADY_COVERED`) or one-off task/ticket state (`SKIP_TRANSIENT`). | Do not bloat skills; mark `skipped` so it is not re-triaged. |

---

### Step 3 — Apply Skill Updates Safely (Anti-Bloat Guardrails)

1. **Modular Knowledge-Pack Skills** (e.g., `java-developer`, `python-developer`, `typescript-developer`, `react-developer`, `csharp-developer`, `powershell-writer`):
   - **NEVER bloat the lean `SKILL.md` router** (keep under 60 lines).
   - Add new pitfalls, patterns, or guardrails to the matching topical submodule (`core/`, `runtime-and-memory/`, `concurrency/`, `security/`, `testing/`, etc.) or `references/`.
2. **Task / Reference Skills**:
   - Update the relevant section (`## Workflow`, `## Common Pitfalls`, or `references/*.md`), or harden helper scripts in `scripts/`.
   - Route reusable language/library lessons to their owning skills; keep repository-specific commands local. If filesystem permissions prevent an owning-skill update, record that limit and pending target rather than treating a local copy as completion of the global update.
3. **Zero Personal Paths & Secret Hygiene**:
   - Never embed local user directory paths (`C:\Users\...`, `/home/...`) or secrets in skill docs or scripts.
4. **Bump Semantic Version**:
   - Increment `version` in the updated `SKILL.md` frontmatter (`PATCH` for pitfalls/clarifications; `MINOR` for new sections or scripts).

---

### Step 4 — Scaffold New Skills (When Warranted)

When `CREATE_NEW_SKILL` is selected:
1. Run `skill-creator` scaffolding:
   ```powershell
   node .github/skills/skill-creator/scripts/scaffold-skill.js <skill-name> .github/skills [--modular]
   ```
2. Populate `SKILL.md` (with 5–8 realistic trigger phrases in `description`) and supporting modules/references/scripts using the harvested learnings.
3. Register the new skill in:
   - `.github/agents/software-factory-agent.md` (skill count + routing matrix)
   - `.github/skills/agent-orchestrator/scripts/orchestrator-context-manager.py` (stage mapping if applicable)
   - `README.md` (Skills Catalog table, category section, and directory tree)

---

### Step 5 — Validate & Mark Learnings Promoted

1. Run the skill health audit:
   ```powershell
   .\.venv\Scripts\python.exe .github/skills/skill-doctor/scripts/skill-doctor.py audit-skills
   ```
2. Validate all `SKILL.md` frontmatter and YAML files:
   ```powershell
   npm run validate:skills --prefix mcp/sql-connector
   ```
   If the prescribed validator or environment is unavailable, perform scoped checks of changed frontmatter, versions, reference targets and whitespace. Report these as manual validation, not an automated catalog audit; do not invent passing scanner results.
   Validate actual reference links outside fenced examples; placeholder targets in Markdown templates are not missing skill assets.
3. If any Python/JS/TS scripts were created or modified, verify low over-engineering risk (`score < 40`):
   ```powershell
   .\.venv\Scripts\python.exe .github/skills/agent-orchestrator/scripts/orchestrator-context-manager.py check-overengineering --file <modified-script>
   ```
4. Mark processed memory IDs via `project-memory` MCP `mark_learning_promoted` (or CLI `skill-doctor.py mark --ids <id1,id2> --status promoted --target-skill <skill>`).

---

## Mode B — Skill Auditor & Optimizer

Use this mode when asked to audit, diagnose, or optimize an existing skill (or all skills):

1. **Run Static Quality & Structural Audit**:
   ```powershell
   .\.venv\Scripts\python.exe .github/skills/skill-doctor/scripts/skill-doctor.py audit-skills --skill <skill-name>
   ```
   *(Omit `--skill <skill-name>` to audit the entire `.github/skills/` catalog; add `--strict` to fail on warnings.)*
2. **Inspect Skill Files & Diagnose Semantic Weaknesses**:
   Read the target skill's `SKILL.md`, `references/*.md`, and `scripts/*`, evaluating against [references/skill-evolution-rubric.md](references/skill-evolution-rubric.md):
   - **Vague Trigger Descriptions**: Missing concrete `"Use when..."` scenarios or 5–8 quoted trigger phrases.
   - **Bloated / Noisy Instructions**: Modular `SKILL.md` routers exceeding ~65 lines, redundant prose, or unlinked orphan files in `references/` / `scripts/`.
   - **Import-heavy examples**: Search fenced code examples in all skill Markdown for imports and language equivalents (`from ... import`, `using`, `#include`). Length is a review signal, not a failure. Before removing an import, check whether the snippet uses its symbols. Keep imports for used framework APIs, annotations, types, and application classes even in excerpts; they show dependency provenance. Remove only verified unused imports, and never replace import blocks based on count alone. Verify copy-ready examples with the stated toolchain; label incomplete examples and describe missing setup. Do not change packaged source files based on import count alone.
   - **Edge-Case Blind Spots**: Bare `python`/`py` calls instead of local `.venv` or `~/.gemini/agent-venv`, unsafe shell quoting, or missing platform caveats (Windows vs POSIX).
   - **Missing Verification Steps**: Task skills with `scripts/` lacking expected output, exit-code, or post-edit validation commands (and run `check-overengineering` on scripts).
3. **Propose & Apply Targeted Patches**:
   - Present or apply **minimal, localized diffs** (do not rewrite working sections from scratch), bump `version` in `SKILL.md` frontmatter, and re-run `audit-skills --skill <skill-name>` + `npm run validate:skills --prefix mcp/sql-connector` to verify zero errors.

---

## Additional Resources

- [Skill Evolution Rubric](references/skill-evolution-rubric.md) — Triage decision matrix, deduplication rules, modular router protection, and versioning guide.
- [Skill Doctor CLI](scripts/skill-doctor.py) — Automated diagnostic, schema migration, skill audit, and promotion-marking script.
