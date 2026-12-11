# Proposal: `pruner` skill hand-off spec (part 1)

Source: external proposal, pasted by the user on 2026-12-11, written as a hand-off for a worker agent. Kept as received (headings and code blocks tidied). The fit against this research is in [`fit.md`](fit.md). It follows the earlier [`sdlc-architect`](../sdlc-architect/part-1.md) proposal.

## Goal

A reusable, Git-first skill named `pruner` that sets up and continuously maintains software architecture across the full SDLC from a repository's `docs/` directory, for both humans and coding agents.

## Core metaphor and design rules

- **Collaborative bonsai gardening:** architecture is a living system tended often by many humans and agents, not a static concrete blueprint.
- **Guide wires and light pruning:** gates feel like light guide wires and pruning shears (fast, objective, risk-tiered). They stop structural drift without slowing routine daily commits.
- **`docs/` as shared soil:** all architectural invariants, ADRs, gate definitions and agent rules live in version-controlled Markdown/YAML inside `docs/`.
- **Git-first and idempotent:** every operation runs cleanly in Git (isolated branches/worktrees, atomic commits, deterministic sync scripts that never overwrite project-owned code or custom ADRs).

## 1. Directory layout

```text
skills/pruner/
├── SKILL.md
├── templates/
│   ├── docs/
│   │   ├── agent-context.md
│   │   ├── architecture/
│   │   │   ├── overview.md
│   │   │   └── ADR-0000-template.md
│   │   └── sdlc/
│   │       ├── gates.yaml
│   │       └── state.yaml
│   └── github/
│       └── workflows/
│           └── pruner-gates.yml
├── scripts/
│   ├── pruner_sync.py       # Idempotent seed & template upgrade runner
│   └── pruner_check.py      # Deterministic risk-tiered gate validator
└── references/
    └── gate-rubrics.md      # Detailed pass/fail criteria for each SDLC stage
```

## 2. Starter SKILL.md

```markdown
---
name: pruner
description: Git-first continuous architecture and SDLC maintenance skill. Use frequently to seed project docs/ and gates, or to tend daily features, ADRs, boundary checks, and release readiness.
---

# Pruner — Continuous Architecture & SDLC Workflow

## Philosophy
Treat architecture like collaborative bonsai gardening: guide growth gently with clear boundaries, prune complexity early, and keep `docs/` as the shared soil for humans and agents.

## Mode Routing
1. `seed` (Bootstrap & Template Upgrade): when `docs/sdlc/state.yaml` is missing, when onboarding a repo, or when upgrading pruner templates.
2. `tend` (Frequent Daily/PR Loop): default mode for all feature work, bug fixes, refactors, ADR updates, and pre-merge checks.

## Workflow 1: seed (Setup & Sync)
1. Work on a dedicated branch (`chore/pruner-seed` or `chore/pruner-sync`).
2. Run `scripts/pruner_sync.py` to idempotently create or update managed files:
   docs/agent-context.md (managed sections only), docs/architecture/overview.md (created if absent; never overwritten),
   docs/architecture/ADR-0000-template.md, docs/sdlc/gates.yaml, docs/sdlc/state.yaml, .github/workflows/pruner-gates.yml.
3. Inspect the codebase and fill in stack commands and module boundaries in agent-context.md and overview.md.
4. Commit atomically and present a concise summary of planted files for human review.

## Workflow 2: tend (Continuous Shaping)
### Step 1: Read the Roots (before coding)
- Read agent-context.md, overview.md, and any ADRs touching the target modules.
- Classify the change into a Risk Tier (from gates.yaml):
  - Tier 1 (Trim): local fix, docs, or internal refactor with zero boundary/contract impact.
  - Tier 2 (Shape): new feature, dependency addition, or internal module interface change.
  - Tier 3 (Re-wire): cross-boundary architecture shift, auth/security change, persistence schema change, or public API break.
### Step 2: Wire Before Cutting (Tier 2 & 3)
- For Tier 3 (and significant Tier 2), create docs/architecture/ADR-XXXX-<slug>.md before implementation code.
- Brief ADRs: Context, Decision, Consequences, Alternatives Rejected.
- Stop condition: a Tier 3 change to security boundaries, external contracts or irreversible data models pauses for human approval of the ADR.
### Step 3: Shape & Prune (implementation & verification)
- Isolated branch or worktree; tightly scoped diffs.
- Add or update tests matching the tier.
- Update docs/ alongside code.
- Run `scripts/pruner_check.py --tier <1|2|3>`: tests, lint, secret hygiene, ADR presence, doc parity.
### Step 4: Gardener's Handoff (response format)
- Risk Tier & Scope · Gates Verified · Docs & ADRs Updated · Next Cut / Open Questions.
```

## 3. `docs/sdlc/gates.yaml`

```yaml
version: 1
skill: pruner
tiers:
  tier_1_trim:
    description: "Small bugfix, test, or isolated internal refactor"
    required_gates: [lint_and_format, unit_tests, secret_scan]
  tier_2_shape:
    description: "Feature addition, dependency change, or internal module boundary update"
    required_gates: [lint_and_format, unit_and_integration_tests, secret_scan, dependency_audit, doc_parity_check]
  tier_3_rewire:
    description: "Architectural shift, security/auth rule, schema migration, or public contract change"
    requires_human_approval: true
    required_gates: [adr_present_and_linked, lint_and_format, full_test_suite, secret_scan, dependency_audit, doc_parity_check, rollback_plan_documented]
gates:
  adr_present_and_linked:   { check: "New or updated ADR in docs/architecture/ referenced in commit or PR" }
  lint_and_format:          { check: "Run repository linter/formatter from docs/agent-context.md" }
  unit_tests:               { check: "Unit test suite, zero failures" }
  unit_and_integration_tests: { check: "Unit + integration suites, zero failures" }
  full_test_suite:          { check: "All automated tests incl. contract/e2e" }
  secret_scan:              { check: "No credentials, tokens or private keys in staged/branch diff" }
  dependency_audit:         { check: "New dependencies justified, no critical vulnerabilities" }
  doc_parity_check:         { check: "overview.md and runbooks match changed behavior" }
  rollback_plan_documented: { check: "Revert/migration rollback steps in ADR or release notes" }
```

## 4. `docs/agent-context.md`

Sections: Repository Map (`src/`, `tests/`, `docs/architecture/`, `docs/sdlc/`, `docs/runbooks/`); Architectural Invariants ("do not violate without a Tier 3 ADR", 3–5 entries); Standard Commands (install, lint, test, build); Git & Worktree Hygiene (never commit to `main`, atomic commits, `Ref: ADR-0004`).

## 5. Worker instructions

1. Create `skills/pruner/` with the layout above.
2. `scripts/pruner_sync.py`: `--target <repo>`, `--dry-run`; `<!-- pruner:managed:start -->` / `<!-- pruner:managed:end -->` markers keep project notes outside them; writes `state.yaml` with `skill_version`, `last_synced_at`, `managed_files`.
3. `scripts/pruner_check.py`: `--tier <1|2|3>`, `--base <ref>` (default `main`); auto-escalates the tier from `git diff --name-only <base>...HEAD` when protected paths change (`docs/architecture/`, auth/security, migrations, package manifests); runs commands from agent-context.md; checks ADR/doc updates for Tier 2/3.
4. Verify end to end on a test repo: a simulated Tier 1 fix and a Tier 3 architecture change.
