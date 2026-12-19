# Flow skill ↔ baseline flow profiles
Status: proposed answer, not decided.

## Answer

**1. One binding rule.** A flow step names four slots and nothing else from the baseline: `Load:` a `flows.md` row · `Run:` a name from the block's `Run:` line · `Cite:` a section anchor from the whitelist (3) · `Write:` its hand-off file. It never names a page the row already lists, a rule ID, a DoD row number or a command text. Same text in the harness and unharnessed variants; only *who runs it* differs (`docs/agents/harness.md`).

**2. Phase binding** (`deliver`; `unticketed` uses the same rows, marked *u*).

| Phase | Load | Run | Cite | Applies | Write / gate |
|---|---|---|---|---|---|
| worktree *(u: branch)* | block only | – | `docs/development/branches.md` | branch name, base, worktree path | Status in `plan.md` |
| research | `flows.md#plan` | – | – | names B-x + closest example | ≤1.5k summary in `plan.md` |
| refine | `flows.md#plan` | – | `workflow-agreements.md#definition-of-ready` | each R-row pass/fail with one-line evidence | fail → ticket comment + Status `blocked: DoR <R-n>`; `human:refine` only if labels opted in; stop |
| plan *(u: in chat)* | `flows.md#plan` | – | `workflow-agreements.md#ladder` | rung from F-facts; delta stated | `plan.md` + ticket comment; ≥A2 wait for human ok; A3 stop |
| implement *(u)* | `flows.md#implement` | `dev`, `test` | – | Scope from plan | commits, `implement.md` |
| check *(u)* | `flows.md#test` | `dev`, `test`, `fix` | `quality-gates.md#lanes` | pre-push lane; failing row only | results in `implement.md`; ≤3 fix tries per check |
| review *(u: self)* | `flows.md#review` | `review` | `review.md` | 8 checks + recipe; CC-4 blocking rule; found delta recomputes the rung (may only rise) | `review.md` verdict block; ≤2 rounds |
| verify | `flows.md#verify` | named tests from plan | `workflow-agreements.md#definition-of-done` | DoD rows for the change type + boundary `#done-here` rows; each → evidence; deployed tier: fills evidence-block SLIs, Watch, Rollback | `verify.md`; no evidence = fail → implement once |
| deliver *(u: commit)* | `flows.md#pr` | – | `workflow-agreements.md#ladder` | rung action (table 4) | PR body: what/why, `Structural-delta:`, `Rung:`; trailer on commit |
| ci *(u, when a PR exists)* | `flows.md#test` | `ci-watch`, `fix`, `review`, `cleanup` | `quality-gates.md#gates`, `docs/development/branches.md` | attended watch; red job → its gates row; fix push → fresh review; A0 merged → cleanup (decisions.md round 2) | CI result and `Flaky:` lines in Status; ≤3 fix tries per check, shared with check |
| observe (opt-in flow `observe <PR>`) | `flows.md#operate` | contract queries | – | the row's boundary `#operations` section only | evidence block After + Outcome or `inconclusive: <reason>` |

`#operations` and O-rows are reached only through the Operate/Verify rows, never cited by a flow directly (they are per boundary).

**3. Citation whitelist** (closed; anything else fails verify):

| May cite | Anchor (heading slug) | Why the flow needs it directly |
|---|---|---|
| `docs/architecture/flows.md` | `#plan #implement #test #review #pr #verify #operate` | `Load:` slot |
| AGENTS.md block | `Run:` names `dev`, `test`, `review`, `fix` | `Run:` slot; commands have one owner |
| `docs/development/index.md` | rows `ci-watch`, `cleanup` | `Run:` slot for the ci phase; not in the block, which stays ≤13 lines |
| `docs/architecture/quality-gates.md` | `#lanes` (check), `#gates` (`Gating:` line) | lane order; gating set |
| `docs/architecture/workflow-agreements.md` | `#definition-of-ready`, `#definition-of-done`, `#ladder` | gate decisions |
| `docs/architecture/review.md` | whole page (≤40 lines) | review is a phase verb |
| owner docs | `docs/development/branches.md`, `docs/agents/issue-tracker.md`, `docs/agents/harness.md` | branch, worktree, cleanup; tracker CLI; tool extras |

Anchors are GitHub heading slugs of fixed headings (`## Definition of Ready` → `#definition-of-ready`). A heading a flow cites is frozen: renaming it is a structural delta.

**4. Deliver by rung** (the flow records, never configures merge):

| Rung | `deliver` does | `unticketed` does |
|---|---|---|
| A0 | push, open PR, `Rung: A0`; merge is left to the host's existing auto-merge | commit; push/PR only if asked |
| A1 | PR, request one human non-author | same |
| A2 | PR, request boundary owner; plan ok already given | stop: "needs a ticket" |
| A3 | stop after plan; hand to a human | stop: "needs a ticket" |
Always: never approve or merge own PR; non-`none` delta → handoff ends "run pruner fine-tune after merge" (decided). Worktree not cleaned by the ci phase → handoff ends with the `cleanup` command (decisions.md round 2).

**5. Briefs.** Harness: orchestrator resolves the row into the 4-line brief (`Read / Don't read / Run / Return`, Flow loading profiles §4), expanding the `Run:` name to the exact block task. Unharnessed: the session reads the row, then the pages in it.

**6. Line budgets** (non-blank body lines, frontmatter excluded; checked by verify and fine-tune):

| File | Budget |
|---|---|
| `deliver/SKILL.md` | ≤60; one numbered step per phase, ≤4 lines each |
| `deliver/references/orchestrator.md` (contract from Orchestrator ownership) | ≤25; read by the orchestrator only, one level deep |
| `unticketed/SKILL.md` | ≤40 |
| `docs/agents/harness.md` | ≤30 |

**7. Detecting a stale flow: one static check list, run at three points** (setup verify before write; review check 3 "Docs still match" on any PR touching a cited heading or block line, since flows are baseline files; fine-tune sweep, read from base).

| # | Check (grep/ls, nothing installed) | Fail → |
|---|---|---|
| L1 | every path in a flow file exists at base | drift row `references` |
| L2 | every `#anchor` matches a heading slug in that file | same |
| L3 | every `Load:` names a `flows.md` row; every row is used by ≥1 flow | same; unused row = collapse candidate |
| L4 | every `Run:` name is on the block's `Run:` line | same |
| L5 | no rule-ID pattern (`AD-`, `P-`, `DV-`, `D-`, `R-`+digit) and no block command text in a flow | restated rule: cut the line |
| L6 | budgets in 6; `name` = folder | split or cut |
Fine-tune proposes the re-tailored line on its branch (owner: Keeping baseline and flow skills aligned).

## Why

- **Cite sections, not rows.** A flow that names D-4 or AD-12 breaks when a row is retired or added per project; sections are stable and frozen (baseline freeze answer: IDs never renumbered, but rows retire). Charter: feedback loop; lowers after-change cost (fewer re-tailor edits); C-55 "no copied rules" made checkable by L5.
- **Profiles own page lists, flows own phases.** One fact one owner; `flows.md` exists before flows (research-flows §8, §4 generation rules; Flow loading profiles answer). Distractor cost argues for one row per phase (research-noise §1; https://www.trychroma.com/research/context-rot).
- **Commands by name.** Exact commands are the measured win (Gloaguen, https://arxiv.org/html/2602.11988; C-2, C-50) but one owner (Command contract answer §5); the harness brief expands the name, so subagents still get the exact command (research-quality-gates §5).
- **Subagents don't see AGENTS.md**, so the orchestrator resolves the row (https://code.claude.com/docs/en/sub-agents; research-frontier Routing).
- **Orchestrator contract split out.** research-flows §5.1 deliver is 40 lines; adding the 25-line contract breaks ≤60. Anthropic: keep references "one level deep from SKILL.md" (https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices); subagents never load it, so it costs only the orchestrator.
- **Anchors as heading slugs** need no ID scheme and are checkable by grep; GitHub derives them by lower-casing and replacing spaces with hyphens (https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax).
- **Three detection points** close research-flows §6 risk 2 cheaply: the PR that breaks a citation is caught by review check 3 before merge; fine-tune catches human edits without trailers (baseline freeze answer: sweep + trailers).
- **Refine without labels**: labels are opt-in (decisions.md §Topics), so the default DoR fail signal is Status + ticket comment.

## Open conflicts settled

The ticket has no "Open conflict:" line. Tensions between blocker answers:
- `#dor`/`#dod` (Flow loading profiles) vs `#definition-of-ready`/`#definition-of-done` (DoD answer, research-flows §4): heading slugs; `flows.md` cells use the long form.
- Observe profile (ticket) vs Operate row (Flow loading profiles): Operate; observe is a phase name in the Phase column.
- deliver ≤60 vs orchestrator contract ≤25 "in the deliver skill": contract in `references/orchestrator.md`.
- Four command lines (C-50, ticket) vs one `Run:` line with four names (AGENTS.md block answer): one line; flows cite names.
- `human:refine` in refine (research-flows §5.1) vs labels opt-in: label only when opted in.

## Assumed from blockers

- Flow pool and phase catalog: preset `deliver` + `unticketed`; observe, incident opt-in flows; rung mask after plan.
- Harness and unharnessed variants: one SKILL.md + `docs/agents/harness.md`; slots Load/Run/Write/Gate (this answer adds Cite).
- Flow loading profiles: seven rows in `flows.md` (Plan, Implement, Test, Review, PR, Verify, Operate).
- Command contract and quality gates: one block `Run:` line; `quality-gates.md` `## Gates`, `## Lanes`.
- Structural-fit review contract: `review.md`, 7–8 checks, verdict block, CC-4 blocking.
- DoD and DoR: `workflow-agreements.md` R1–R6, D-n rows, boundary `## Done here`.
- Autonomy ladder: A0–A3 from F1–F12, `#ladder`, `Rung:` PR line.
- Ship-and-observe (no answer yet): verify fills SLIs/Watch/Rollback; `observe <PR>` fills After/Outcome in the PR-body evidence block.
- Orchestrator ownership: orchestrator resolves briefs; ≤25-line contract.

## Disagrees with decisions.md

None.

## Needs the user

1. Flows cite sections only, never row IDs (L5 enforces)? **Pick: yes.** Alt: allow IDs for core rows (D1–D4).
2. Orchestrator contract in `deliver/references/orchestrator.md`? **Pick: yes.** Alt: raise deliver budget to ≤85.
3. Unharnessed sessions read the `flows.md` row themselves (two hops)? **Pick: yes.** Alt: setup inlines the resolved page list per step (drifts with every page move).
4. A0 deliver opens the PR and leaves merge to existing host auto-merge? **Pick: yes.** Alt: flow runs the host's merge command when green (configures behaviour; against "recorded, never configured").

## Falsifier

- Fixture runs (Measures for the objective; exploration steps, doc tokens, leak rate): a phase loads >2k doc tokens or reads >1 page outside its row → binding too loose (C-55 falsifier).
- Unharnessed runs leak >1 page more per phase than harnessed → answer 3 wrong; inline resolved lists.
- Seeded drift (rename a cited heading, drop a `Run:` name, delete a profile row): L1–L4 miss any of them, or review check 3 lets the PR merge → detection fails (drift items per fine-tune; verdict precision).
- Flows re-tailored after >1 of 5 baseline fine-tunes on fixtures despite no cited heading changing → section citations are not stable enough.
