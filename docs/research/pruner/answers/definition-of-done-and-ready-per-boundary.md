# Definition of Done and Ready per boundary
Status: proposed answer, not decided.

## Answer

**1. Home: one page, `docs/architecture/workflow-agreements.md`, ≤80 lines** (shared with the ladder; DoR+DoD ≤45 of them). Sections: `## Definition of Ready`, `## Acceptance criteria`, `## Definition of Done`, `## Sizing and WIP`, then the ladder sections. Frontmatter `read_when: refine, plan, verify`. Per-boundary rows live on the boundary page under `## Done here`. Neither the testing page nor the AGENTS.md block holds DoD rows. The block holds at most one routing row: "verify → workflow-agreements.md#definition-of-done".

**2. DoR: a gate into `ready-for-agent` only. Elsewhere it is a guideline.** Six lines. A ticket that fails one goes to `human:refine` (or `ready-for-human`). It is never blocked from human work.

| ID | Line | Fails → |
|---|---|---|
| R1 | Boundary named (B-x). If its owner team differs from the requester's, that team is named | new or unowned boundary → `human:refine` |
| R2 | Expected structural delta: none / placement row / AD-n / boundary | not none → `human:refine` |
| R3 | Change type from the DoD type list | unknown → `human:refine` |
| R4 | Each acceptance criterion names its test or check (bugfix: the repro) | `human:refine` |
| R5 | One boundary, one change type, one reviewable PR. Else split, structural slice first | split proposed, human confirms |
| R6 | No open blocker or `needs-info` | wait |

`Applied by: a human, or triage after human confirmation; never the agent that wrote the brief.` Dropped from the research-agile §7 template: R6 "protected boundaries listed" (derived from R1 and the boundary table, so inferable) and R8 "out of scope" (no evidence it prevents a mistake). Only on when the repo has ticketed work (tracker detected or `/deliver` deployed).

**3. Acceptance criteria:** one line in the page. Each AC is one line that names its test or check. Use given/when/then only when there is a precondition. No Gherkin unless the repo already runs it. Not required for docs, dependency, refactor or revert: the type row is the AC.

**4. DoD: the team DoD is linked on line 1 (`Adds to team DoD: <link>` or `No team DoD`). Every row has the shape `ID | Row | Applies to | Evidence | Checked by`.** `Checked by` = a gates task name (Command contract), `review`, `host:<check>`, or `unchecked`. Rows have no rung column: the ladder owns rungs.

Core rows (all projects):

| ID | Row | Applies to | Evidence | Checked by |
|---|---|---|---|---|
| D1 | `Gating:` line of quality-gates.md green (pointer, no restated checks) | all | CI status | host required checks |
| D2 | New behaviour has a test that fails on the old code | bugfix, feature | test name | review |
| D3 | No existing test deleted, skipped or loosened | all | diff | review |
| D4 | Structural delta stated; fit verdict "fits" or a recorded deviation | all | `Structural-delta:` trailer, verdict | review |

Change-type rows. These are written only when the type is on, and each type row is one line:

| Type | On when | Row (evidence) |
|---|---|---|
| docs | always | links resolve; no baseline file touched (diff) |
| bugfix | always | repro test red before, green after (test name) |
| feature | always | each AC → named test; boundary page still true (review) |
| refactor | always | tests untouched and green; no public API change (diff) |
| dependency | always | lockfile/patch only, or new package named in PR; majors: changelog read |
| revert | always | reverts exactly the named merge; trailer names it; deployed boundary → post-mortem trigger checked |
| migration | migrations folder found | expand/contract kept (N/N-1); `<migration test task>` |
| security-fix | T19a on, SECURITY.md or a scanner gate | regression test reproduces the hole; root cause → AD-n/P-n/check proposed (SSDF RV.3); fix-by date if an SLA is linked/recorded |
| new-deployable | a boundary has ops tier `deployed` | readiness rows of the contract met (signals, alert link, owner, runbook) |
| ops-config | same | contract rollback path still valid; files listed in PR |

Deployed-tier rows (one D-n each, `Applies to: B-x with tier deployed`): evidence block present with SLIs or "none" (O1+O2), rollback valid or roll-forward stated (O4), outcome recorded in the window (O7, only when the observe phase is opted in). O3 stays in the contract's flag rule. O5 and O8 are opt-in. Security surface rows D-S1–D-S3 join as D-n only for detected surfaces (Secure-coding defaults). D-S4 restates CI, so it becomes D1. D-S5 becomes the `security-fix` row.

**5. One ID sequence, D-n, for every DoD row, ops and security included.** Numbers are never reused. A per-boundary row takes the next D-n and is defined only on its boundary page.

**6. Per-boundary rows only where a trap exists:** a found trap, a DV-n, a user-named mistake, or a fine-tune signal (admission test 2). Not asked per boundary. They are offered in round 9 as detected rows.

**7. Sizing and WIP** (3 lines): `One boundary, one change type, one PR a reviewer reads in one sitting` (a line threshold is opt-in). `Open agent PRs awaiting human review ≤ N per reviewer` (asked, preset 2). `Shared resources: see quality-gates.md#commands` (the G5.6 hazard line owns the list; this page links it). Recorded, never enforced. The board owns enforcement.

**8. Route instead of write.** Inner research looks for a team DoD/DoR: a PR template checklist, CONTRIBUTING, an issue template, or a linked wiki/Jira page.

| Found | Write |
|---|---|
| Nothing | Sections 2–7 as preset |
| Team DoD in repo or reachable | Link line + only rows the team DoD lacks that pass the admission gate. A covered row is dropped, never restated |
| Team DoD covers all of D1–D4 and the on types | DoD section = the link line + per-boundary rows only |
| Team DoR | Link + R1, R2 only (boundary and delta are never in a team DoR) |
| Team DoD only behind auth (agents can't read it) | Link + preset rows, marked "confirm vs team DoD" in the question |
| Org DoD as a standard | Linked as the minimum; rows may only add |

**9. Fine-tune signals may propose rows, never write them.** Fix-of-fix ≥2 in a boundary within 14 days → propose a change-type or `Done here` row. Revert ≥1 since the last run → propose a row (the rung change belongs to the ladder). The proposal cites the commits. A human confirms, and a declined one is recorded so it isn't re-proposed (C-43). A row not cited by review or a post-mortem since the last run is offered for deletion.

**10. Question (round 9, one B screen):** "Which Definition of Done and Ready does this repo use?" Options: the preset (sections 2–7, type rows from detection) · link team DoD + only the missing rows · DoD only, no DoR · Other.

## Why

- DoR as a gate only into `ready-for-agent`: the Scrum Guide has no DoR, only items "deemed ready for selection" (https://scrumguides.org/scrum-guide.html). Cohn and Scrum.org call a DoR gate a stage-gate (research-agile §1.1). An AFK agent can't negotiate mid-task, so the gate is right for that one door only (research-agile §1.1, §8 risk 7).
- "Route, rows may only add": the Scrum Guide says an org DoD is followed "as a minimum", and teams sharing a product share one DoD (same URL). So the baseline extends; it never replaces.
- Evidence and Checked by per row: admission test 4 and C-4. D1 as a pointer: admission test 1 (a row that only restates CI is inferable), research-agile §1.2.
- Rows per change type: agent PR acceptance differs by type (Pinna et al., https://arxiv.org/abs/2602.08915). Revisions cluster in bug fixes and project standards (Watanabe et al., https://arxiv.org/abs/2509.14745). The 45% revision rate is the cost this lowers during review (research-cost §6).
- Extra types `new-deployable`, `ops-config`, `security-fix`, `revert`: research-ops §9.1, research-security §7, C-71 / SEC-9. SSDF RV.3 root-cause analysis: https://csrc.nist.gov/pubs/sp/800/218/final [memory, not re-fetched].
- WIP as a recorded number: the Kanban Guide requires members to "explicitly control" WIP as part of their Definition of Workflow, with no fixed mechanism (https://kanbanguides.org/english/). No study gives an agent WIP value, so 2 is an untested preset (research-agile §2.4). Review is the bottleneck (Newman et al., research-agile §2.3).
- Shared-resource list owned by quality-gates.md: testing-and-principles answer ("G5.6 hazard line on the commands page"); one fact, one owner.
- Fix-of-fix and revert proposals: research-cost §6 thresholds; admission test 2 at fine-tune; C-70 "propose only".
- Repo A prior art: "every acceptance criterion maps to a named test or check" as the analyze gate, and the shared-DB hazard in its testing doc. That is R4 and the G5.6 line, both already used in practice.
- Charter: serves the baseline and `/deliver` (refine applies DoR, verify applies DoD) and the feedback loop (row proposals). It lowers cost before the change (fewer unclear tickets reach agents) and during review (rows cited by ID, no "is it done?" round). It keeps quality (D2, D3 against test gaming) and collaboration (who applies DoR; team DoD respected).

## Open conflicts settled

The ticket names no "Open conflict:" line. These conflicts sit in the research it cites:
- **Rows in workflow-agreements.md vs the testing page (research-gaps #3).** Pick: workflow-agreements.md. Verify loads DoD and test loads testing.md: two profiles, two pages. Testing stays off always-loaded files (Gloaguen).
- **Max rung column in the DoD table (research-agile §7) vs ladder ownership.** Pick: no rung column. The ladder ticket owns rungs, so one fact has one owner.
- **DoR core (review-notes-2) vs preset (core answer, G7.1).** Pick: preset, on when ticketed work is detected. R4 (AC → check) and R5 (sizing) are core anyway via G7.2 and G7.7.
- **O-n and D-S-n prefixes vs one D-n.** Pick: one D-n sequence. Three prefixes add IDs for no checkable gain.
- **D-S4 "security gates green" (research-security §7) vs admission test 1.** Pick: fold into D1.

## Assumed from blockers

- Core and conditional topics: G7.2, G7.3 and G7.7 are core. G7.1 DoR and G7.6 are preset. G7.5 is conditional on ops tier. All are asked in round 9 (answer exists).
- Testing and principles presets: `testing.md` holds the matrix, not DoD. The shared-test-resource hazard is a line on quality-gates.md (answer exists).
- File layout, frontmatter and stable IDs: pages live at `docs/architecture/*.md` with frontmatter. IDs are stable and never renumbered. Anchors follow section headings (`#definition-of-done`).
- Command contract and quality gates: runner task name = Checked by. The `Gating:` line is what D1 cites (answer exists).
- Operational contract per boundary: each boundary has an ops tier (none/release/deployed). The contract is a section of the boundary page with rollback path, readiness rows and flag rule. Owner comes from the boundaries table.

## Disagrees with decisions.md

- decisions.md §Name lists "existing IDs (B-x, AD-n, DV-n, P-n, F-facts, A0–A3)". This answer adds **D-n** and **R-n**. The map ticket already names D-n, and DoD rows must be citable by ID for review and fine-tune. Not overridden: the user decides (see below).

## Needs the user

1. Add D-n and R-n to the frozen ID list? Pick: yes. Without them, review findings can't cite a DoD row, and CC-4 blocking needs an ID.
2. Agent WIP preset: 2 open agent PRs per reviewer? Pick: 2, asked, untested.
3. DoR on by default for every ticketed repo, or only when the user opts into `ready-for-agent`? Pick: on when ticketed work is detected.
4. `revert` as a core type for every repo? Pick: yes. Reverts happen everywhere, and the row is one line.

## Falsifier

- DoD rows never cited by ID in review verdicts or `/deliver` verify hand-offs across a fine-tune window. Measure: verdict record. The rows are then noise; cut to D1–D4.
- Agent PR revision rate (research-cost §6) or review rounds per change don't drop with the page versus without it. Measure: evals with and without the baseline; hand-off files.
- Tickets pile up in `human:refine` (DoR turned into a stage gate), so human minutes per change rise. Measure: hand-off files, tracker counts.
- Fix-of-fix or revert-proposed rows show no fewer repeats in that type or boundary by the next fine-tune. Measure: `git log` fix-of-fix and reverts per class.
- Holds across languages and harnesses: markdown plus task names and trailers. It is conditional on ticketed work for the DoR only.
