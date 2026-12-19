# Flow pool and phase catalog
Status: proposed answer, not decided.

## Answer

**1. Preset is two flows, not three: `deliver` and `unticketed`.** Everything that differs only in its first move, branch base or DoD rows is a **change type** inside them, not a flow. A flow earns a pool slot only if its input or output differs (no code, no writer, many tickets, after deploy).

| Asked-about flow | Becomes | First move / extra rule |
|---|---|---|
| fix-defect | change type `bugfix` in `deliver` / `unticketed` | failing repro test first; no repro after the implement cap → `human:refine` |
| hotfix | change type `hotfix` in `deliver` | base = release branch per the boundary's release line; fix on trunk, cherry-pick to `release/*`, never merge back; DoD O4 + O7; rung ≥A1, never A0 |
| security-fix | change type (research-ops §9.3) | DoD O8; restricted ticket stays restricted in hand-off files |
| dependency-bump | change type `dependency` in `unticketed` (bot PR) or `deliver` | classify patch/lock/minor/major/new first; majors read changelog; F8 |
| docs-only | change type `docs-only` in `unticketed` | baseline file touched → A3, stop |

**2. Pool (10 flows).** Phases use the catalog in 3; "→" order, `[ ]` = dropped by the rung mask (rule 5).

| Flow | Status | Phases | Input | Hand-off | Human gates | Default rung | Offered at setup when |
|---|---|---|---|---|---|---|---|
| `deliver` | preset | worktree → research → refine → plan → implement → check → review → verify → deliver → ci | ticket key | `plan.md`, `implement.md`, `review.md`, `verify.md`; plan + verify as ticket comments | DoR fails; plan ok at ≥A2; any cap hit; A3 after plan | computed, usually A1 | a tracker is detected (else off, Q7) |
| `unticketed` | preset | scope → branch → plan (chat) → implement → check → review (self or fresh) → commit → ci (when a PR was opened) | goal in chat | none; `plan.md` only if it spans sessions or tools | "needs a ticket" (delta beyond placement row, protected boundary, baseline file, new package); any cap hit | A1; A0 docs-only/lockfile | always |
| `spike` | opt-in | question → sources → findings → options + pick | question or ticket | findings file under `docs/research/<topic>/` or ticket comment | output is a decision for a human | n/a; A0 if committed docs-only | always offered, unchecked |
| `refine` | opt-in | research → refine → plan draft → comment (per ticket, no worktree) | ticket key(s) | ticket comment only | a human applies `ready-for-agent` | n/a | tracker detected |
| `review-only` | opt-in | pin base → `review` line → vertical-flow recipe → verdict | PR or branch + base | `review.md` or PR comment | none; verdict only, never approves | n/a | always offered, unchecked |
| `epic` | opt-in | order children by Blocks → epic branch → one `deliver` per story (≤2 parallel, no shared integration-test resource) → build after each merge → full suite → PR to main | epic key | order comment; per-story hand-off dirs | unclear story; PR to main human-merged | per story; epic PR ≥A2 | tracker has parent/epic links |
| `release` | opt-in | changelog → version per scheme → notes draft → checklist | version or milestone | notes draft | tagging and publishing always human | A3 | project tier `release` (lib, CLI, mobile, firmware) |
| `observe` | opt-in | load contract → read-only queries → Outcome or "inconclusive" | PR after deploy | evidence block Outcome | revert PR only, a human merges | n/a | tier `deployed`; shape owned by "Ship-and-observe evidence and observe phase" |
| `incident` | opt-in | read-only investigation → timeline draft → comms draft → revert PR proposal | incident link | timeline + comms drafts | never declares resolved; comms sent by a human | n/a | tier `deployed`; detail owned by "Incident and post-mortem flows" |
| `post-mortem` | opt-in (decisions.md) | timeline pointer → causes → actions as tickets → Baseline feedback proposal | incident link | PIR draft; proposed baseline diff for fine-tune | baseline files are A3 | A3 | tier `deployed` |

**3. Phase catalog** (one vocabulary for every flow; profile = row in `flows.md`; runs-in preset, owned in detail by "Orchestrator ownership and phase execution"; "session" = unharnessed, same session).

| Phase | Does | Profile | Writes | Runs in | Stop when | Cap → over cap |
|---|---|---|---|---|---|---|
| worktree / branch | branch from base (release branch for `hotfix`), named per `development/branches.md` (detected pattern, else `<type>/<slug>-<KEY>`; `unticketed` `<type>/<slug>`); flow-made worktree at the branches.md path; Status block | block only | Status in `plan.md` | orchestrator | worktree exists, Status written | – |
| research (AFK) | ticket, links, touched boundary B-x, closest example; read-only | Plan | ≤1.5k-token summary into `plan.md` draft | fresh read-only subagent / session | boundary + example named | 1 pass → open questions go to refine |
| refine (HITL) | DoR rows; split proposal; AC → named check | Plan + `#dor` | ticket comment, `human:refine` if failed | orchestrator | DoR met | 1 question round → `human:refine`, stop |
| plan (HITL) | Goal, Scope (files), Approach, AC → test, Checks, Structural delta, Rung | Plan | `plan.md` + ticket comment | orchestrator | all fields filled, ≤1 page | >1 page → propose split; ≥A2 → wait for plan ok |
| implement | test first, stay in Scope, small commits | Implement + Test | commits, `implement.md` | one writer subagent, resumed / session | AC tests green | file outside Scope → escalate |
| check | `dev`, `test`, pre-push lane | Test | command results in `implement.md` | writer runs; orchestrator re-runs the gate | gates green | ≤3 fix tries per failing check → escalate with check name; never suppress, loosen or edit tests |
| review | `review` line on diff from base, vertical-flow recipe, fit verdict | Review | `review.md` (Blocking / Advisory, file:line, ID) | fresh subagent each round / session, logged "same-session review" | no blocking finding (blocking = cites ID, DoD row, gate or repro) | ≤2 review → implement rounds → escalate |
| verify | each AC → evidence; DoD rows for the change type; diff stat inside Scope | Verify | `verify.md` + ticket comment | fresh read-only subagent / session | every AC and DoD row has evidence | back to implement once → escalate |
| deliver / commit | push, PR or merge by rung; `Structural-delta:` trailer; never self-approve | PR | PR, ticket state | orchestrator | rung action done | – |
| ci (decisions.md round 2) | attended: one blocking `ci-watch` (≤2× PR-lane budget); red check → failed job log → its gates row → rerun task locally → fix → push → fresh review of the new commits; green + A0 merged within the watch → `cleanup` own worktree and branch. Unattended: skipped; a re-run on a branch with a red PR check starts here | Test + Review | fix commits, `Flaky: <job>` / CI result in Status | orchestrator watches; writer fixes; fresh reviewer | all checks green, or merged and cleaned | ≤3 fix tries per check (shared with check), ≤2 review rounds (shared) → escalate; watch cap → park "PR open, CI pending"; never edit tests, loosen or suppress |

**4. Re-plan rule (fix-of-fix).** A fix-of-fix is a commit that changes lines a previous fix commit in the same run changed. After the **2nd** fix-of-fix: stop patching, back to plan once (Approach rewritten, reason in Status). A second re-plan in one run → escalate. Escalate always = reason in Status, ticket comment, one question with options and a pick, stop (Repo A).

**5. The rung sets the phase mask; no size classifier (C-60 kept).** Research and plan always run (the rung needs F-facts that only exist after them); the mask applies from implement on. The rung is recomputed from the diff at review and may only rise; a rise adds the missing phases (e.g. plan gate), it never removes one.

| Rung | Mask after plan |
|---|---|
| A0 | implement → check → review (fresh if the tool has subagents; A0 needs an independent reviewer) → deliver; verify folded into review |
| A1 small (delta none, one boundary, plan ≤10 lines) | as A0, verify folded into review |
| A1 | full |
| A2 | full + refine HITL + plan gate |
| A3 | stop after plan; hand to a human |

**6. Setup question (one multi-select, Q1 of research-flows §4).** Presets `deliver` + `unticketed` checked; only flows whose "Offered when" holds are listed, unchecked. Fine-tune re-asks only when the tier, tracker or tool dirs changed, and asks once whether any installed opt-in flow went unused; removal needs the user's yes.

## Why

- **decisions.md fixes the outputs at `/deliver` and `/unticketed`** (§Skill split, §Purpose); README §Goal lists three outputs with only those two flows. A third preset skill is a third thing to re-tailor on every baseline change ("Alignment is part of the goal"). Charter: lowers after-change cost (fewer skills to keep aligned); falsifier below.
- **Fix-defect, hotfix, dependency, docs-only already exist as DoD change types with their own rows and max rung** (research-agile §7 DoD template; research-ops §9.1 O4/O7/O8). The only delta research-flows §1.2 shows for `fix-defect` is the first move (repro test) and a `human:refine` exit, which ECC also models as a "first-move rule per operation" (research-flows §1.3). A change-type row carries that in one line; a flow would copy deliver's nine phases.
- **Hotfix rule**: "Cherry-picks from the trunk to branch ONLY"; release branches "are not merged back into trunk" (https://trunkbaseddevelopment.com/branch-for-release/); Google SRE release engineering, same model (https://sre.google/sre-book/release-engineering/, research-ops §1).
- **Analyze split**: research is read-only and verbose, so a fresh subagent returning a summary; refine and plan are HITL decisions that must reach the writer, so they stay with the orchestrator (research-orchestration §5; Repo A orchestration.md phase table). Plan → implement → independent review → verify is vendor consensus (research-frontier Consensus 6).
- **Caps**: Repo A caps review → implement at 2; 45.1% of merged Claude Code PRs still needed revisions (Watanabe, https://arxiv.org/abs/2509.14745, research-agile §2.3); research-cost §5.1 sets fix ≤3 per check and "fix-of-fix → re-plan, not a third patch"; Anthropic: "it's also common to include stopping conditions (such as a maximum number of iterations) to maintain control" (https://www.anthropic.com/engineering/building-effective-agents). CC-3 core.
- **Rung mask**: ECC orch-pipeline needs a size classifier because it has no baseline; F1–F9 already carry size and risk (research-agile §5, research-flows §1.3, research-orchestration §5 table). Computing the rung at plan settles C-60's critic "ladder facts unknown before research". Anthropic: "finding the simplest solution possible, and only increasing complexity when needed" (same URL).
- **Opt-in flows kept** have a different input or output: no code (spike, refine), no writer (review-only, observe, incident), many tickets (epic, refine), human-only publishing (release), PIR (post-mortem). G8.2 and decisions.md §Topics (post-mortem flow opt-in) agree.

## Open conflicts settled

The ticket has no "Open conflict:" line. Tensions found in the sources:
- **Preset three (research-flows §1.2, G8.1, the ticket) vs two (decisions.md §Skill split):** two; `fix-defect` becomes change type `bugfix`. decisions.md wins and is also the smaller answer.
- **`/post-mortem` preset for deployed tier (research-ops §9.3) vs opt-in (decisions.md):** opt-in, offered only for tier `deployed`; post-mortem feedback into the baseline stays preset (C-45).
- **`docs-only` as own flow or folded into `unticketed` (research-flows §1.2):** folded.
- **Re-plan trigger "second fix-of-fix" (CC-3) vs "a second fix on the same files" (research-cost §5.1):** CC-3 count, with fix-of-fix defined by overlapping changed lines in one run (checkable from `git log -L`/diff, no judgment).

## Assumed from blockers

- Definition of Done and Ready per boundary: DoR R1–R8 at `workflow-agreements.md#dor`; DoD base rows D1–D5 plus change-type rows (research-agile §7) extended with `hotfix`, `security-fix`, `revert`, `new-deployable`, `ops-config` and O-rows (research-ops §9.1).
- Autonomy ladder and auto-merge eligibility: A0–A3 computed from F1–F12 as in research-agile §5/§7 and research-ops §9.2; the authoring agent never approves.
- Flow loading profiles: seven rows in `docs/architecture/flows.md` (Plan, Implement, Test, Review, PR, Verify, Operate) as in `answers/flow-loading-profiles.md`.

## Disagrees with decisions.md

None. The ticket's "which three are the preset" and G8.1 disagree with decisions.md; this answer follows decisions.md.

## Needs the user

1. Preset = `deliver` + `unticketed` only, fix-defect as change type `bugfix`? **Pick: yes.** Alt: ship `fix-defect` as a third preset flow.
2. Hotfix as change type inside `deliver` (release-branch base, O4, O7)? **Pick: yes.** Alt: own opt-in `hotfix` flow.
3. `refine` stays an opt-in flow (batch refinement without a worktree)? **Pick: yes.** Alt: drop it; `deliver` A3 / DoR-fail covers single tickets.
4. Research and plan always run, mask applies after plan? **Pick: yes.** Alt: skip research for unticketed-sized work up front (risks a wrong rung).
5. Unused-flow removal asked at fine-tune, no usage trailer? **Pick: yes.** Alt: add a `Flow:` commit trailer to count runs.

## Falsifier

- **Folding fails** if, on the fixture bug tasks (Measures for the objective, 2 routine + 1 unticketed), `deliver` with change type `bugfix` skips the red repro test in >1 of 3 runs, or fix rounds per change are higher than a separate `fix-defect` flow on the same tasks → restore `fix-defect` (measures: fix tries per change; checks green before review).
- **Caps fail** if escalations at a cap mostly get "just continue" from the human (CC-3 falsifier; read from hand-off Status lines), or near-done work is cut off: raise the cap.
- **Mask fails** if A1-small tasks still run every phase (steps and tokens per task, evals) or an A2 change merges without the plan gate (verdict record, `git log`) (C-60 falsifier).
- **Pool fails** if an opt-in flow is installed but unused across two fine-tunes in most fixture projects → cut it from the pool.
- Holds across languages; harness-dependent only in "runs in", which the unharnessed column covers.
