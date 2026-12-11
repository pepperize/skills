# Proposal: Git-First SDLC Architecture & Maintenance Skill (part 1)

Source: external proposal, pasted by the user on 2026-12-11. Kept as received; the fit against this research is in [`fit.md`](fit.md).

## Objective

Build a reusable skill (`sdlc-architect`) that bootstraps, enforces, and maintains project architecture across the full SDLC directly from a repository's `docs/` directory, serving both human decision-makers and coding agents.

## 1. Core design principles

- `docs/` as single source of truth: store all architectural invariants, ADRs, SDLC gate definitions, runbooks, and agent operational rules in version-controlled Markdown/YAML inside `docs/`.
- Git-first and idempotent: perform all bootstrapping, template upgrades, and drift repairs via deterministic scripts on isolated branches/worktrees, producing clean, reviewable diffs.
- Bounded autonomy: let agents draft specs, ADRs, code, and docs independently, while requiring explicit human sign-off at high-impact gates (architecture shifts, security/data contracts, releases).

## 2. Recommended skill structure

```text
skills/sdlc-architect/
├── SKILL.md                 # Trigger routing, workflow phases, stop conditions, handoff format
├── templates/               # Stack-parameterized docs/, CI workflows, PR/commit templates
├── scripts/                 # Idempotent bootstrap, template sync, and gate verification runners
└── references/              # Detailed gate rubrics, ADR templates, and risk-tier checklists
```

## 3. Execution blueprint

1. Define the `docs/` contract:
   - `docs/architecture/` (system boundaries, invariants, `ADR-XXXX-*.md`)
   - `docs/sdlc/gates.yaml` (stage gates, risk tiers, required Git evidence)
   - `docs/sdlc/state.yaml` (installed skill version, managed file manifest)
   - `docs/agent-context.md` (concise repo layout, test/lint commands, worktree & guardrail rules)
2. Separate managed vs. owned zones: mark skill-managed sections/files clearly so `sync` updates templates and CI gates without overwriting project-specific ADRs or domain code.
3. Implement risk-tiered SDLC gates:
   - Architecture/spec: boundary and security review + ADR required before structural changes.
   - Implementation: scoped diffs, clean architecture boundaries, unit/integration tests.
   - Verification/security: automated tests, linting, secret/dependency checks, explicit failure disposition.
   - Docs/release: behavior-to-docs parity, rollback verification, release tagging.
4. Encode human + agent ergonomics:
   - Keep ADRs concise (Context, Decision, Consequences, Rejected Alternatives) for fast human review.
   - Give agents deterministic file paths, machine-checkable exit criteria, explicit halt rules when blocked, and a standard handoff summary.

## 4. Recommended implementation order

1. Draft `SKILL.md` with routing (`bootstrap`, `audit`, `gate-check`, `sync-docs`) and stop conditions.
2. Create the minimal `docs/` template set and `state.yaml` manifest.
3. Build an idempotent `bootstrap/sync` script and a `gate-check` validator.
4. Validate end-to-end on one pilot repository before expanding stack profiles.
