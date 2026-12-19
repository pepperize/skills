# pruner governance proposal: fit against the research

Maps [`governance.md`](governance.md) against `decisions.md` (binding), `claims-ledger.md`, `map-draft.md`, `research-*.md` and the `answers/` experiment (proposed, not binding), as the proposal's §9 asks. Its picks were accepted on 2026-12-14; see §6.

## 1. Verdict

The proposal restates what decisions.md already holds, in different words. The objective sentence (§1), the three-skill split (§3), the loop (§6), scope protection (§8) and success criterion (§10) are already decided. §4.1 (with/without evals) and §4.5 (rule admission and removal) are already covered almost entirely by the ledger and the answers. Real gaps are small:

- **Friction that git can't see** (§4.4): repeated context discovery, the same rule clarified again, human interventions. Fine-tune reads only git signals today.
- **Change impact at plan time** (§4.2): the baseline routes reading but doesn't make the plan name adjacent boundaries, the contracts that must stay stable, or what to leave alone.
- **Two eval measures** (§4.1): unnecessary modifications and human interventions aren't measured.
- **Agent lens on principles** (§4.3): the "expected benefit" column is a set of untested claims and should go into the ledger as hypotheses.

## 2. Vision and model (§1–§3, §5–§7)

| Proposal | Already decided | Where | Fit |
|---|---|---|---|
| Objective: total cost of change; integrity, quality, collaboration as non-negotiable constraints | Word for word | decisions.md §Purpose, Objective | covered |
| "Continuous architecture governance system" | Adopted as the canonical definition; the Goal expands it | decisions.md §Purpose, Definition | covered (decided 2026-12-11) |
| Architecture → Execution → Evaluation → Evolution | Baseline → `deliver`/`unticketed` → mechanical + judgment checks, structural-fit verdict → fine-tune | decisions.md §How the skill runs | covered: four names for parts we have |
| Pruner on, flows within | Skill split; no tend mode | decisions.md §Skill split | covered |
| Pruner "evaluates recurring friction and outdated agreements" | Fine-tune: drift table, cost signals, expired DV-n | fine-tune git signals answer; baseline freeze answer | partly, git-visible only (§4.4) |
| Deliver "reports meaningful development friction" | Deliver reports `Structural-delta:` only | decisions.md §Re-run trigger | gap, decided, §6 |
| Baseline change incomplete until flows re-tailored | Same | decisions.md §Purpose, Alignment; keeping-aligned answer | covered |
| Principles in §5 | Bonsai stance, propose-and-confirm, Git-first, markdown only, natural grain | decisions.md §Name, §Study lessons | covered |
| §7 differentiation table | Not in decisions.md | — | positioning for the repo README, not skill content; no claim to test |

**Vocabulary.** decisions.md keeps proposal wording out of skills and generated docs ("metaphor only", plain words, existing IDs). The rule targets the bonsai words, but its spirit applies here: "Architecture / Execution / Evaluation / Evolution", "governance" and "fitness evaluations" shouldn't become modes, headings or labels in what pruner writes. "Governance" also reads as ceremony, against "gates are light". Fine in the skill repo's README; not in SKILL.md rules or generated pages.

## 3. Capabilities (§4)

### 4.1 Architecture fitness evaluations (P0): covered, two measures missing

| Proposal dimension | Covered by |
|---|---|
| With vs without baseline | evals answer: 3 fixtures, arms `none` / `as-is` / `baseline`; measures answer: 3 arms × 3 runs, paired, bootstrap CI |
| Functional correctness | Task success from hidden tests (measures answer); hard gate "no drop in quality or security" (evals answer) |
| Architectural integrity, structural-fit precision | Verdict precision ≥0.8 on 30 diffs labelled by two people; seeded drift |
| Context and exploration effort, time, cost | measuring-exploration-cost answer: 15 metrics, steps to target files, ≤2k doc tokens (C-24) |
| Review findings, rework | Rework, fix-of-fix, review rounds (measures answer, CC-5) |
| **Unnecessary modifications** | not measured |
| **Required human interventions** | only re-asked questions (M-C1, M-C2); escalations and mid-run corrections not counted |
| Speed vs cost vs correctness kept apart | Already the design: Lulla's −28.6% runtime is logged as "correctness not checked" (decisions.md §Study lessons) |
| Evals belong to pruner, not downstream | Already: fixtures in the skill repo; nothing installed downstream (markdown only) |

Proposal: add two metrics to `metrics.mjs` at weight 0, like the other 15. **M-out-of-scope**: files in the diff outside the plan's named paths and outside the task's boundary. **M-interventions**: escalations plus human messages after the first, per task. Both come from the run record that already exists (git diff, hand-off files, transcript).

### 4.2 Change impact routing (P0): mostly covered, one plan-time gap

| Proposal question | Covered by |
|---|---|
| Where the change belongs | Placement table, boundary Owns / Does NOT own, review#1 (structural-fit answer) |
| Which tests and checks are relevant | Testing matrix per boundary (T24); flows.md profile `Run` column; quality-gates lanes |
| What to read, what not | AGENTS.md routing rows; flows.md `Load / May load / Never` |
| How risky the change is | F-facts compute the rung (cross-boundary, protected path, new dependency) |
| **Adjacent boundaries affected; contracts that must stay stable** | Only partly: interaction lines are multi-team only; N/N-1 rules are conditional on migrations or schemas |
| **Unrelated areas to leave alone** | Not named per change |

The proposal rules out a separate impact system and a full dependency graph, and so does decisions.md (no dependency-cruiser, no generators). The cheap fill is in the flow, not the baseline: the plan phase of `deliver` (and `unticketed`'s scope step) writes three lines in `plan.md`, built from pages it already loads:

```
Touches: B-orders (placement row 3)
Must stay stable: AD-4, public DTO in B-orders/api
Leave alone: B-payments, B-reporting
```

Review then checks the diff against these lines (review#5 "change type honest" already compares stated vs found delta). No new page, no new ID. This also gives M-out-of-scope its scope. Fits the flow-profile answer's slot model (Write a hand-off file).

### 4.3 Agent-friendly engineering principles (P0): covered as presets, claims untested

- The principles already live in research: cohesion/coupling, deep modules, information hiding (research-testing-principles §3.1; research-glossary Ousterhout, Parnas), and T37's preset "AHA + YAGNI + deep modules". research-frontier covers vendor guidance on agent-friendly architecture.
- "Not a new style, a lens" agrees with decisions.md: style knowledge stays in the meta skill, presets stay overridable (Repo A rules out strategy classes; "justified abstractions" matches).
- The "expected benefit" column is nine claims with no measurement behind them. Gloaguen and Lulla didn't test code shape, only context files. Proposal: add them to the claims ledger as `untested`, with a kill criterion each, and read them through the existing exploration-cost evals (e.g. fixture variants with and without a deep-module refactor). They shouldn't enter `principles.md` as rules until a measure supports them; until then they can be one line of rationale on the T37 preset.
- "Don't optimise for agents at the expense of humans" is already settled: "No reader ranks first" (decisions.md §Purpose).

### 4.4 Friction-driven evolution (P1): git-visible friction covered, the rest isn't

Covered by fine-tune today (fine-tune git signals answer, CC-5, rule-escalation answer, page-pruning answer):

| Proposal example | Signal |
|---|---|
| Unnecessarily broad change propagation | Hot spots, co-change across boundaries |
| Expensive or unreliable verification | Review rounds, fix-of-fix, reverts |
| Repeated reviewer corrections | `Violated:` ≥2 per ID; `Waives:` ≥2 |
| Ambiguous ownership or placement | Placement findings (review#1), D1 owner checks |
| Excessive indirection | Not a signal; judgment at fine-tune |

Not visible in git: **repeated discovery of the same context**, **the same rule clarified again**, **human interventions on routine work**. Their only record is the hand-off folder, which is git-ignored (C-58) and gone after the worktree is cleaned up, and the ticket mirror.

The proposal rules out telemetry, friction registers and new ceremonies. The smallest fill: one optional `Friction:` line in the existing verdict trailer block (review-verdict answer: Structural-delta, Fit, Checked, Violated, Waives, Change), written only when non-empty and citing an ID or page (`Friction: B-orders placement unclear, asked twice`). Fine-tune counts repeats per ID or page with the same ≥2 threshold as `Violated:`, and the cost-row cap (7 per run) applies. An isolated line proposes nothing, which matches the proposal's "isolated difficulty is not sufficient". This changes the decided trigger, so decided, §6.

### 4.5 Rule admission and removal (P1): covered

| Proposal | Covered by |
|---|---|
| Admission: invariant, recurring mistake, non-obvious, makes review reliable | Admission gate tests 1, 2, 4 (claims-ledger); C-32; `Why:` tag (evidence-gate answer) |
| Admission: lowers expected cost | Test 3 (per-task budget); bonsai admission question |
| Removal: duplicates another source | Link, don't copy (evidence-gate answer; adopting answer) |
| Removal: already enforced by tooling | `Checked by:` existing lint/test; test 1 drops lines visible in code |
| Removal: unjustified findings | Waived ≥2 → narrow, demote or delete (rule-escalation answer); overturned judgment checks reworded or cut (decisions.md §Checks) |
| Removal: disproportionate friction | Waived count; §4.4 `Friction:` if adopted |
| No violations ≠ remove | `Why: incident` and protected-boundary rules exempt from the uncited-deletion signal |
| Deviation ≠ rule wrong | DV-n with owner and end date (natural grain, decisions.md) |
| Human-confirmed | Fine-tune proposes on a branch, never edits in place |

"Costs more to maintain than it saves" isn't checkable as written; it stays as the stance behind the four tests, not a fifth test.

### 4.6 Cross-harness continuity (P1): covered, one boundary to state

- Mid-task handover is already the design and is evaluated: C-58, cross-harness answer (four things travel: ticket key, branch, worktree path, `.agents/handoff/<KEY>/`; a fixed resume order), M-C1 (kill after phase N, resume in another harness, 0 re-asked, 0 guessed), Switch A–C fixture cells. That's the "during unfinished tasks" the proposal asks for.
- No proprietary format: hand-offs are markdown; `.pruner.yml` holds setup answers only (saved-answers answer, open: YAML vs `.pruner.md`).
- **Boundary to state:** hand-off files are git-ignored, so they travel between harnesses on one machine, not between machines or people. Across machines only the pushed branch and the ticket mirror travel. The unticketed answer already draws that line: work that must pass to another person or machine needs a ticket. The proposal's "the project owns the workflow state" holds only with that rule; otherwise it implies committing hand-offs, which C-58 rejected (noise in PRs, F4 trips on parallel work).

## 4. Loop (§6) against the decided trigger

| Proposal step | Decided |
|---|---|
| Deliver / Unticketed → verify → structural-fit review → handoff | `/deliver` phases; verdict trailer block |
| "Meaningful evidence?" → structural delta | `Structural-delta:` ≠ none → "run pruner fine-tune after merge" |
| → recurring friction | `Friction:` ≥2 per target (decided, §6) |
| Fine-tune → proposals → human confirmation → update baseline and re-tailor | Edits on a branch; A3 via F4; same PR re-tailors flows (keeping-aligned answer) |

## 5. Conflicts with decisions.md

| Proposal | decisions.md | Proposed handling |
|---|---|---|
| Deliver reports friction | Trailer carried structural delta only | Decided: optional `Friction:` line (§6) |
| "No proprietary state format" | Markdown only, but the saved-answers answer proposes `.pruner.yml` | Not new; already open in challenge.md and saved-answers answer. An open YAML file in the repo isn't proprietary; the proposal adds no pressure either way |
| Capability names (Architecture, Execution, Evaluation, Evolution) | Metaphor only, plain words, existing IDs | README only, never in generated docs or rules |

Nothing in the proposal overrides a binding decision. §8 scope protection matches decisions.md exactly.

## 6. Decided (decisions.md, 2026-12-14)

All picks accepted:

1. Definition: the opening sentence is canonical. "Governance" and the four capability names stay out of rules, modes, headings, labels and generated pages; only the Definition and SKILL.md's opening line use the word (§Name).
2. Change impact lines `Touches` / `Must stay stable` / `Leave alone` in `plan.md`; review compares the diff with them (§Flow skills; C-79).
3. Optional `Friction:` trailer line, ID- or page-cited, ≥2 per target to propose, under the cost-row cap (§Re-run trigger; C-80).
4. Eval metrics out-of-scope edits and human interventions at weight 0; speed, cost and correctness reported apart (§Study lessons).
5. Agent lens: C-81–C-89 in the claims ledger, verdict `hold`; no principle line until an eval supports it (§Engineering principles).
6. Handover boundary: hand-offs travel between harnesses on one machine; across machines or people, work needs a ticket (§Flow skills).
