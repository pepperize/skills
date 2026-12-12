# Round 1: draft estimate

Status: closed · 2026-12-11. Your answers below are written into `../../decisions.md` (marked "round 1"). Open for round 2: the quality rubric behind the Q7 gate.

Views: [Person A](person-a.md) (accept, with refinements on 7 and 11) · [Person B](person-b.md) (accept all as stated, with notes). Neither had `questions.md`; both worked from the posted summary.

## Your answers (round 1)

Given 2026-12-11 after both views. Round 1 answers, not yet written into `decisions.md`.

| # | Answer |
|---|---|
| 1 | **Rules authorize.** Add D-n, R-n, `review#n`. Only a frozen rule (AD-n, B-x, P-n, D-n, R-n) plus file evidence can block; `review#n` only carries a finding forward. R-n blocks implement, D-n blocks deliver |
| 2 | **Registered, never polled.** A CI-only check may block when its gates row says why it can't run locally and where its evidence is. States `passed / failed / pending / not run`. Unattended runs end at "PR open, CI pending"; branch protection waits, the agent never polls |
| 3 | **Security exception with safeguards.** Rotate secrets first (human; unattended runs park). Exposed holes → restricted ticket, outside the baseline. Security DV-n need owner, end date, risk-acceptance line. No fixes during discovery |
| 4 | **`.pruner.yml`, no agent loads it** (Person B's wording). Reading: the pruner run itself reads and writes it; flow skills and delivery agents never route or load it. To confirm in round 2 |
| 5 | **`/unticketed` = hotfixes, ad-hoc, sidecar, very small tasks, no tracker.** At A2 it continues with the PR as the record (scope, plan, acceptance, structural delta; owner approves at merge). A3 still stops. Unattended runs stop at A2 and leave the note in the PR or hand-off, never in the tracker. Replaces README §Goal's "stops with needs a ticket" |
| 6 | **Grok Build and Antigravity supported**, each marked intended / verified / benchmarked; "verified" only after its compatibility evals pass |
| 7 | **Hard gates + missed criticals.** Block a release: ≤2k pruner docs per phase window, ≤1 page outside its phase, no quality or security drop, precision ≥0.8, 0 missed planted critical violations. Effect sizes only move claim verdicts. Numbers in a release checklist. Quality rubric still open |
| 8 | **Exempt.** ADRs keep MADR fields; `.pruner.yml` is state, not a page |
| 9 | **Bulk row as fallback.** CODEOWNERS or catalog first; unknown owners stay unknown |
| 10 | **No fixture repos.** pruner is standalone, applied to other projects. Release gates run on small synthetic cases in the skill's `evals/cases/`; measures read in applied projects (trailers, review verdicts, fix-of-fix) only move claim verdicts |
| 11 | **Agents label; `human:` labels override.** An override counts as a disagreement and goes to fine-tune as an unclear rule |
| 12 | **Codex + Claude Agent SDK** for cost evals; flow compatibility on all supported tools; run metadata recorded, paired runs, limit in the claims ledger |
| 13 | **New: park, never wait.** Any gate that needs a human parks the work unattended: label, hand-off note, stop. No waiting or polling; CI-pending (Q2) and A2 (Q5) follow it |

## Per question (views before your answers)

| # | Question | Our pick | Person A | Person B | Draft estimate |
|---|---|---|---|---|---|
| 1 | Blocking citations | `review#n`, D-n, R-n added; no O-n | Accept; `review#n` identifies, never authorizes | Accept; keep "ID + file evidence", overturned findings cut on fine-tune | **Pick + A's rule.** A blocking finding cites a frozen rule (AD-n, B-x, P-n, D-n, R-n) plus file evidence; `review#n` only carries an unresolved one forward. R-n blocks entering implement, D-n blocks deliver. B's ID-growth risk is answered by the same rule |
| 2 | CI-only checks block | Yes, `Local = CI only` | Accept if registered and inspectable | Accept, phrased narrowly | **Pick + both.** Narrow wording (B) plus two row fields (A): "why not local", "evidence at". States `passed / failed / pending / not run`; local green never stands in for CI |
| 3 | Security exception | Restricted ticket for exposed holes; security DV-n need an end date | Accept; four-row treatment, owner and risk acceptance | Accept; ticket follows normal flow after rotation | **Pick + both.** Matches the secure-coding answer's split (exposed → ticket, pattern gap → dated DV-n). Add owner + risk-acceptance line on security DV-n, no remediation during discovery, ticket runs the normal flow after rotation |
| 4 | `.pruner.yml` | Yes, never loaded by agents | "Never loaded as routine delivery context"; pruner reads it; reconcile, never overwrite | "Never routed or loaded by agents or flow skills" | **Pick, A's wording.** B's wording would also bar pruner itself, which must read it. State only: no rules, prompts or secrets; Markdown stays the contract |
| 5 | `/unticketed` A2 | Yes, A2 only, drop if reverts rise | Experiment; widen the rollback signal | Accept; plan gate and owner approval explicit in the skill | **Pick, rollback widened**: revert rate, fix-of-fix, review rounds, structural violations vs ticketed A2 (all in Measures). Small sample: drop when worse on 2 of 4 |
| 6 | Grok Build, Antigravity | Supported with fixture evals | Intended / verified / benchmarked labels | Claim gated on evals existing before release | **Pick + both.** Same idea: a tool is listed as verified only after its compatibility evals pass |
| 7 | Release gates | Hard gates block, effect sizes move verdicts | Define window, quality rubric, add recall and missed criticals | Accept; publish numbers in a release checklist | **Pick, refined.** Window = pruner-controlled docs per phase, always-loaded block included. Add missed criticals = 0 on seeded criticals as a hard gate (recall M-I2 exists only as "beats no-baseline"). Numbers in a release checklist. Quality rubric still open |
| 8 | Frontmatter exemptions | Exempt | Accept | Accept | **Pick** |
| 9 | Multi-team without CODEOWNERS | Yes, bulk row | Accept; unknown owners stay unknown | Accept; CODEOWNERS first, row as fallback | **Pick + both notes** |
| 10 | Fixtures | Repo A snapshot, Orders API, small lib/CLI | Pin revisions, sanitize Repo A, holdout set | Accept | **Pick + A's three** |
| 11 | Labelling 30 diffs | You + blind agent, disagreements dropped | Keep disputed as a third label | Accept; record agreement rate | **Split: leans to A.** Score agreed diffs only, report disputed and the agreement rate (B), send each disputed diff to fine-tune as a rule-wording drift row. Dropping them hides the cases that show unclear rules |
| 12 | Cost eval harnesses | Codex + Claude Agent SDK, ~216 runs | Record run metadata, paired runs | Accept for v1; limitation in claims ledger | **Pick + both notes** |

## Where the views differ

- **Q11:** A keeps disputed diffs, B accepts dropping them. Draft leans to A, adding B's agreement rate.
- **Q4:** A lets pruner read the state; B's wording bars every agent. Draft takes A, since pruner must read it.
- **Q7:** A adds recall and a quality rubric; B accepts the numbers as they are. Draft adds missed criticals only; the rubric stays open.

## Shared by both

- Every pick holds; the changes are wording and guard rails, not reversals.
- Same top risks: ID growth (Q1), CI-only loophole (Q2), A2 reverts (Q5).
- Both lean light: A warns against a "heavyweight process engine", B against gate growth. Every added field must fit an existing row or budget; none adds a page or phase.

## Still open

- Q7: what is the quality rubric and its comparator?
- Q5: is "worse on 2 of 4" a fair drop rule with few A2 PRs?
- Q11: who adjudicates disputed diffs, or do they stay unscored?
