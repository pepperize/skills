# Autonomy ladder and auto-merge eligibility
Status: proposed answer, not decided.

## Answer

**Home:** `workflow-agreements.md#ladder` (anchor already used by Flow loading profiles), ≤25 lines: rung table, fact table, eligibility line, overrides, `Checked by`. Frozen: lowering a rung = any baseline PR; raising = ADR (Baseline freeze answer).

**1. Rungs (preset, four, no others).**

| Rung | Who merges | Approver | Intake |
|---|---|---|---|
| A0 | Host auto-merge once green | Non-author fit reviewer (human, or AI under a base-branch policy) on the last push | ticket ready, or bot (Renovate) |
| A1 | Human | One human non-author; owner team for agent code | ready |
| A2 | Human, after a human refines the plan | Boundary owner (CODEOWNER/path reviewer) | refine first |
| A3 | Human only; agent may draft | Human; ADR first when a rule changes | human-only |

**2. Facts that decide the rung.** Rung = the highest any fact sets. Facts read the base-branch baseline and the diff only. An AI risk score may raise a rung, never lower it.

| Fact | Effect |
|---|---|
| F1 Structural delta (verified by fit reviewer) | none → A0/A1 · placement row → A1 · AD-n or boundary → A2 · rule change → A3 |
| F2 Fit verdict | fits → no effect · deviation → ≥A1 · needs rule change → A3 |
| F3 Protected boundary, or another team's boundary | ≥A2. Offered as protected at setup: money, auth, crypto wrappers, validators, migrations, public API, regulated scope (from inner research) |
| F4 Baseline or policy file | → A3. Extended: ops contract → A3; deploy, flag, prod-env config → ≥A2 |
| F5 Change type | picks DoD rows and the class's max rung (table 4) |
| F6 DoD rows lack evidence | not A0 |
| F7 Existing test modified, skipped or deleted | ≥A1 |
| F8 New dependency | ≥A2 |
| F9 Regulated scope | as the linked policy says; never A0 |
| F10 SLO-critical path | never A0; ≥A1 with O2 |
| F11 Irreversible (destructive migration, external side effect, shipped binary) | ≥A2 |
| F12 Error-budget freeze active (human reads the linked policy) | non-fixes in that boundary held; fixes and security-fix +1 rung |

**3. Eligibility line (written verbatim on the page):**
`A0 when the class is A0 for its boundary, F1 = none, F2 = fits on the last push, F3/F4/F7–F11 = no, no F12 freeze, F6 complete, every Gating check green, no Ratchet growth.`
Any push that changes the diff re-runs it (mirrors GitHub "dismiss stale approvals").

**4. Class max rung (preset; rows come from the DoD ticket's change types).**

| Class | Max rung | A0 needs |
|---|---|---|
| docs-only outside baseline files · lockfile/patch dependency · test additions only | A0 | earned (5) or already auto-merged by the host |
| bugfix · feature · refactor · security-fix · revert | A1 | – |
| migration · new dependency · new-deployable · ops-config | A2 | – |
| baseline/policy edit · rule change | A3 | – |

Per-boundary overrides: one row only where a boundary differs (`B-payments: all ≥A2`).

**5. Start rung and moves.**
- Setup, existing repo: all classes A1, except classes the host already auto-merges (e.g. Renovate `automerge` on lockfile/patch), recorded as A0 with that file as `Checked by`.
- Greenfield: all A1. No A0 until code and history exist.
- Raise to A0 (class × boundary): fine-tune proposal after ≥20 merges of that class with 0 reverts and 0 fix-of-fix within 14 days; merged with an ADR.
- Lower: see conflict below. Never restored automatically.

**6. Revert rung:** preset A1, fast human non-author review. It inherits F4 and F11 from the reverted change (a reverted baseline file stays A3; undoing a destructive migration is a new forward migration, ≥A2). Allowed under an F12 freeze (it is a fix). A0 revert only if the team's existing host policy already does it, recorded as found.

**7. Recording the rung without labels (default; labels are opt-in):** one PR line `Rung: A1 (F3 B-payments, F7)` next to `Structural-delta:`; the hand-off file repeats it.

**8. Labels, only when opted in.** Rule: anyone lowers autonomy; only a non-author raises it. The `agent:`/`human:` prefix names who acts next, one owner label per open item (decisions.md, owner prefix). Owner team stewards agent code; the requester is author of record and never approves (S-3).

| Label | Axis | May apply | Never |
|---|---|---|---|
| `human:triage`, `human:answer`, `human:refine`, `human:implement`, `human:block` | intake | anyone, incl. the working agent | – |
| `agent:ready` | intake | human, or triage after human confirmation | the agent that wrote the brief |
| `agent:<step>` | intake | the working agent | – |
| `human:review` | merge | anyone, incl. author and CI | removed only by a human |
| `agent:merge` | merge | CI eligibility check reading base, or human non-author | authoring agent; dropped on every diff-changing push |
| `area:<boundary>` | routing | anyone; set derived from the boundaries table | labels not in the table (drift row) |

**9. Checked by.** One column on each rung row and the protected list: the host mechanism and where it lives (`ruleset main`, `.github/CODEOWNERS`, `.claude/approvals.yml`, `APPROVAL_POLICY.md`, `renovate.json`, merge queue) or `unchecked`. Fine-tune reads them read-only and writes mismatches as `integrity` drift rows (host auto-merges an A1 class; protected path lacks a code owner; baseline files unprotected). pruner never writes or edits them.

## Why

- **Rate the change, not the team.** Level schemes rate tools or teams (Sourcegraph https://sourcegraph.com/blog/levels-of-code-ai, Swarmia); only Dash0's "selective auto-merge" works per service, and only the baseline knows boundaries (research-agile §3.1). Serves baseline and `/deliver`; lowers review cost (A0 skips human minutes) without trading integrity (F1–F4 keep rule changes human).
- **Highest fact wins, deterministic inputs.** AI risk scores are opaque (research-agile §8 #10); facts are checkable from base + diff, so two agents give the same rung. Keeps collaboration: any harness computes it.
- **A0 classes:** docs 82.1% accepted vs features 66.1% (Pinna, https://arxiv.org/abs/2602.08915); Renovate calls lock file maintenance "the lowest risk type of update to automerge" and waits for passing checks (https://docs.renovatebot.com/key-concepts/automerge/). F7 from ImpossibleBench test gaming (https://arxiv.org/abs/2510.20270).
- **Approver rules:** Copilot agent never approves, nor the requester (https://docs.github.com/en/copilot/concepts/agents/coding-agent/risks-and-mitigations); Claude Approvals reads policy from the default branch (https://code.claude.com/docs/en/approvals-policy.md); stale approvals dismissed on diff-changing pushes (https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets).
- **F10–F12** from research-ops §9.2 (C-66); F3 cross-team from S-4 (research-sociotech §10); security paths as F3 from research-security §11; Gating/Ratchet from the Command contract answer §3, §7.
- **Start at A1, earn A0.** Auto-approve rises with experience (Anthropic measuring autonomy, research-agile §3.3); greenfield has no evidence (research-agile §8 #15; greenfield-path answer; question-round answer pick 4). **N = 20:** 0 failures in 20 bounds the failure rate at ≤15% (95%) by the rule of three (Hanley & Lippman-Hand, JAMA 1983, https://jamanetwork.com/journals/jama/article-abstract/389714); 10 would only bound 30%. Low-traffic classes simply stay A1: cheap, safe default.
- **No-label default:** labels are opt-in (decisions.md); a PR line costs one line and travels across harnesses.

## Open conflicts settled

**Revert lowers a rung until a clean merge (CC-6) vs propose on fine-tune (C-70).** Pick: **propose, but at revert time, and only for A0 classes.** When `/deliver` or `/unticketed` produce or see a revert or hotfix of an A0 merge, the hand-off ends with "propose: lower <class> in B-x to A1" as a baseline PR; anyone may merge it (lowering needs no ADR). Fine-tune also lists change-fail per class (CC-5 signals). Why: an automatic drop needs runtime state the frozen baseline can't hold, and CC-6's critic (punishing a right-call infra revert) is answered by a human declining. Waiting for the fine-tune cadence would leave a failing class at A0, so the trigger is immediate. A1+ classes are already human-reviewed; one revert there changes nothing. Restoring needs the normal raise path (20 clean merges + ADR), not "one clean merge". Matches the evidence-gate answer (C-70 + CC-6 merged, propose only).

## Assumed from blockers

- **DoD and DoR per boundary:** change types incl. `new-deployable`, `ops-config`, `security-fix`, `revert`; D-n/O-n rows with evidence in `workflow-agreements.md`; F6 reads them.
- **Structural-fit review contract:** non-author reviewer reads base, returns fits / deviation / needs rule change and the verified delta; carries F1, F2, F7.
- **Baseline freeze and drift contract:** baseline-file list is F4; lowering = any baseline PR, raising = ADR; ladder vs host mismatch is an `integrity` drift row.
- **Command contract and quality gates:** `Gating:` line and `Ratchet:` lines on `quality-gates.md`.
- **Operational contract per boundary:** `slo_critical`, rollback path, ops tier and linked budget policy per deployed boundary.
- **Ownership and socio-technical fit:** owner column in the boundaries table; tier detection; S-3 applies from one team up.

## Disagrees with decisions.md

None. decisions.md says "delta none + DoD met → auto-merge eligible"; the eligibility line adds class, gating checks and ratchet as conditions, a refinement, not a reversal.

## Needs the user

1. Raise threshold: **20 clean merges, 14-day window** (pick) · 10 · team-set.
2. Existing repo start: **all A1 except what the host already auto-merges** (pick) · A0 for docs/lockfile from day one.
3. Solo repo (no second human): **requester may approve A1, recorded as `Approver: requester (solo)`** (pick) · every agent PR A2 with a waiting period.
4. Revert rung: **A1** (pick) · A0 when checks are green.
5. Lower on revert: **A0 classes only** (pick) · any class one rung.

## Falsifier

- A0 merges show no lower human minutes per change, or a revert/fix-of-fix rate not below A1's for the same class (Cost: human minutes; Quality: reverts and fix-of-fix from `git log` and `Rung:` lines).
- Two agents computing the rung for the same labelled diff disagree on >5% of fixtures (Integrity: verdict precision evals); then the facts aren't deterministic.
- Ladder vs host `integrity` drift rows recur and are declined run after run (Integrity: drift items per fine-tune); then the agreement and enforcement split for good.
- Lowered classes show no fewer reverts after the drop (C-70/CC-6 falsifier).
Conditional: holds for any host with required checks and auto-merge; hosts without auto-merge collapse A0 into A1.
