# sdlc-architect proposal: fit against pruner

For: the user and the follower session. Compares [`part-1.md`](part-1.md) with `decisions.md` (binding), `map-draft.md`, `claims-ledger.md` and `follower-notes.md`. Nothing here is binding until the user answers §5. Added as new files only: README, map and ledger don't link here yet.

## 1. Already covered (keep ours)

| Proposal | Ours | Where |
|---|---|---|
| `docs/` as source of truth | `docs/architecture/`, `docs/adr/`, `docs/workflow/` | decisions.md layout; README §Output layout |
| Boundaries, invariants in `docs/architecture/` | B-x boundary pages, AD-n with "Checked by" | README §Output layout; C-4 |
| `docs/architecture/ADR-XXXX-*.md` | `docs/adr/NNNN-*.md`, MADR, superseded not edited | README §Output layout |
| ADR: context, decision, consequences, rejected alternatives | MADR + "record a rejected proposal as an ADR" | README goodie 5 |
| Managed vs owned zones | Marked blocks, idempotent markers, reject unmatched | map "Owned pages or marked blocks"; research-inner §4 |
| Bounded autonomy, human sign-off at high-impact gates | A0–A3 ladder, F1–F9 facts (F8 new dependency → A2) | research-agile; map "Autonomy ladder" |
| Implementation gate: scoped diffs, boundaries, tests | Structural-fit checklist, testing matrix, DoD per boundary | C-35, C-37; map "Definition of Done and Ready" |
| Verification gate: tests, lint | Quality-gates table: check, command, CI job, ratchet | research-quality-gates §12 |
| `audit` / `sync-docs` | Fine-tune mode: drift table, "no change" valid | README §Fine-tune; C-41, C-43 |
| `gate-check` | Verify step (mechanical + reader test) and structural-fit review | C-33, C-35 |
| Halt rules, handoff summary | Escalation, `.agents/handoff/<KEY>/` + Status block | C-58; research-flows |
| Pilot one repo first | Prototype ticket first: Repo A + pep/skills | follower-notes §7 |

## 2. New, worth adopting

1. **Version + managed-file manifest** (`state.yaml`). Fills follower-notes §4 "Frozen undefined: no version marker". Merge with the saved answers file (C-34): one state file holds skill version, managed files with hashes, saved answers. Re-run compares hashes to find human edits inside managed zones.
2. **Every setup and fine-tune lands as a branch + reviewable diff.** Gives the missing self-edit guard (follower-notes §4): an agent can't bend the baseline it's judged by without a human-approved PR. Fits "no commits without ask".
3. **Non-empty structural delta needs an ADR.** Tightens C-37: "structural delta: none" passes; any AD-n, boundary or placement change links a new or superseding ADR, else the verdict is "needs rule change" (gives C-35 its missing path).
4. **Explicit failure disposition.** Each failing or skipped check in a flow gets fix / waive (DV-n, reason) / defer (ticket). Closes "check fails outside scope" without silent skips.
5. **Required evidence per gate.** Add an "Evidence" column to the DoD/ladder rows: which file, command output or link proves the gate (e.g. ADR path, rollback note). Machine-checkable, still markdown.
6. **Security and release rows** in the quality-gates table, only when detected: secret scan, dependency audit, rollback verified (research-ops), docs parity = drift check. Recorded, never installed.

## 3. Conflicts with decisions.md

| Proposal | Decision it breaks | Proposed handling |
|---|---|---|
| `scripts/` bootstrap, sync, gate-check runners | "Markdown only, no tooling installed" | Allow scripts **inside the skill** only (pep precedent: `dotnet-agent-instructions` bundles an idempotent marker installer), never copied into the project. Optional: the agent can do the same by hand |
| `templates/` with CI workflows | "No CI, no generators"; README §Out: tool and CI setup | Drop. The quality-gates table records existing CI jobs |
| PR/commit templates | Workflow pointers: link existing owner doc first | Opt-in workflow page, not a `.github/` template |
| `docs/sdlc/gates.yaml`, `state.yaml` | Markdown only | Gates stay a markdown table with stable IDs. State file: markdown frontmatter or YAML, ask (§5) |
| `docs/agent-context.md` with repo layout | Gloaguen: overviews and listings don't cut steps; admission gate 1 | Keep commands, guardrails, worktree rules in the AGENTS.md marked block; drop layout |
| `docs/sdlc/` folder | `docs/architecture/` + `docs/workflow/` | Keep ours |
| Agents draft ADRs and docs independently | Human-confirmed beats generated (Gloaguen +20–23% cost) | Agent proposes, human confirms every section; drafts only via the PR in §2.2 |
| Stack-parameterized templates, stack profiles | Language-agnostic; style kits mapped to project terms | Detection tags per type, no stack profiles |
| "Enforces" architecture | Baseline is a yardstick; existing enforcement linked, not set up | Enforce = review verdict + recorded checks |
| Name `sdlc-architect`, full SDLC | `pruner`, thin, top level + important flows | Decided: `pruner` (decisions.md) |

## 4. Proposed map additions

Not written into `map-draft.md` (existing file). Fold in on the next consolidation:

- **Baseline state manifest**: merge into "Saved answers and resume" + "Baseline freeze and drift contract". Question: format, location, what a hash mismatch does.
- **Skill-side scripts**: new ticket. Question: none / optional marker-and-manifest helper / full gate-check runner.
- **Baseline changes via PR**: into "Baseline freeze and drift contract" (self-edit guard).
- **Structural delta → ADR**: into "Structural-fit review contract".
- **Failure disposition + evidence column**: into "Definition of Done and Ready per boundary" and "Command contract and quality gates".

Claims to add to the ledger: state manifest, branch-only baseline changes, delta→ADR, failure disposition (next free IDs at consolidation).

## 5. Questions for the user

1. Scripts: none, or skill-side helpers only (never in the project)?
2. State file: YAML (`docs/architecture/state.yaml`) or markdown frontmatter on `index.md`?
3. Every setup/fine-tune output on its own branch as a PR: preset?
4. Structural delta ≠ none requires an ADR: preset or opt-in?
5. ~~Keep the name?~~ Decided: `pruner`.
