# Ship-and-observe evidence and observe phase
Status: proposed answer, not decided.

## Answer

**1. Block: six lines, only for changes in a `deployed` boundary** (ops tier from Operational contract per boundary). It's absent for `none` and `release` tiers. Runbook is dropped from the block: a change that alters how to operate a boundary edits the contract (A3), so the block doesn't repeat that link.

```markdown
### Ship and observe
SLIs: B-payments availability, latency (SLO-critical) | none
Watch: [alert PaymentsBurnRate](<link>) · `<contract query>`
Rollback: `<contract mechanism>` · valid | broken → roll-forward plan: <line> · staging test: <link> | untested
Rollout: flag `payments.refund-v2` off | canary 5% → 100% | trunk deploy
Before: avail 99.95%, p99 610 ms · <window>, <source> | pending
After: avail 99.94%, p99 640 ms · canary vs control | week-over-week, <window> · Outcome: ok | regressed → revert <PR> | regressed → fix forward <PR> | inconclusive: <reason> | pending (due <date>)
```

**2. Who fills which line**

| Line | Phase | From | DoD row |
|---|---|---|---|
| SLIs | plan | contract SLI table, or `none` with a reason | O1 |
| Watch | plan | contract Watch row plus query | O2 (SLO-critical) |
| Rollback | verify | contract Rollback row; migration/schema/config changes state validity (N/N-1) or a roll-forward plan | O4; O5 where the DoD asks for it |
| Rollout | deliver | flag state, canary stage or plain deploy | none |
| Before | observe (the deploy start). Verify fills it only when deploy follows merge within the window | the same query as After | O7 |
| After, Outcome | observe | comparison rules (§3) | O7 |

Merge-time DoD reads O1, O2, O4 and O5. O7 is the only post-merge row: it is due `window` after deploy, or after flag ramp when the flag ships off.

**3. Comparison rules** (5 lines in the observe phase; the evidence comes from the SRE workbook and Argo Rollouts):

| Rule | Preset |
|---|---|
| Method | Use canary vs control at the same time when the contract names a canary or a staged rollout. Otherwise compare week-over-week: the same-length window, same weekday and hour, one week earlier. The line states which method was used. A plain "last hour vs next hour" comparison is not allowed. |
| Window | Use the canary stage length. Without a canary: the contract's `Window`, preset 1 h. It never runs shorter than the metric interval and always covers at least one work unit (cron, batch). |
| Normalise | Use ratios, rates and percentiles only. Never use raw counts or raw log lines (Agent access R2). |
| Regressed | The Watch alert fired in the window, or After crosses the contract's alert threshold, or canary is worse than control beyond the contract's tolerance. |
| Inconclusive | The query failed, or `Agent access: none` and no human supplied numbers, or there were fewer events than the contract's `min sample` (preset 100 per window), or a concurrent deploy or incident hit the same boundary, or no tolerance is stated and the delta is not zero. In every case the reason is written. Never treat this as "ok". |

Agent authority: the agent may write `ok` only when no rule above triggered. `regressed` proposes a revert PR (A1) and pings the owner. A human picks revert or fix forward. The agent never touches flags, alerts or deploys (contract header line).

**4. Home: the PR body, as one source.**
- Plan, verify and deliver write the block into the PR body. Observe edits the After line in place and adds one PR comment ("Outcome: …", so it notifies). GitHub, GitLab and Bitbucket all allow body edits after merge.
- No PR (direct trunk push or `/unticketed` without a PR): the block goes into the ticket comment. With no ticket either, a note on the commit is not used. The change then needs a PR, and that is the rule for deployed boundaries.
- The hand-off file keeps only a pointer (`evidence: PR #n`). It is git-ignored and removed with the worktree, so it can't be the record.
- The ticket gets nothing. Fine-tune and the verdict record harvest PR bodies.

**5. Observe phase: one phase, two entry points.**
- `/observe <PR>` is a re-entrant pool flow and the preset. It loads the Operate profile only (the boundary's contract section plus the PR block). It runs the contract queries, fills Before (if pending), After and Outcome, and then stops. Its gate: Outcome is not `pending`.
- Inside `/deliver`: when the deploy finishes within the session (CD), deliver runs the same phase inline after the window. Otherwise its hand-off ends with `run /observe <PR> after deploy (due <date>)`. The skill never schedules it.
- `/unticketed` follows the same rule for deployed boundaries.
- Harness variant: a subagent runs `/observe` with the read-only credential, and the deliver session may wait out the window. Unharnessed variant: the same five lines as a checklist that a human or any agent follows, and a human pastes numbers when `Agent access: none`.
- Flag shipped off: Outcome is `pending (at ramp)`, and observe runs at each ramp step the team names.

**6. Prototype pass criteria** (mocked change: B-payments refund behind a flag, canary 5%, both variants):
- Each phase writes only its own lines.
- Both variants produce identical blocks from the same fixture numbers.
- A regressed fixture yields a revert PR proposal and no flag or alert action.
- A low-traffic fixture yields `inconclusive: <reason>`.
- A cold `/observe <PR>` from another harness resumes from the PR body alone.

## Why

- **Fields.** These are research-ops §6.1 and §12.3, minus Runbook (the contract owns it; one fact, one owner). Before moves to observe: the deploy can come hours after merge (§6.2), so a pre-merge value would compare different windows.
- **Canary vs control first.** The SRE workbook says before/after evaluation is risky because time moves metrics, and it treats canarying as an A/B test of canary against control at the same time (https://sre.google/workbook/canarying-releases/, "Before/After Evaluation Is Risky"). Week-over-week is the cheap fallback for the weekday/weekend noise the workbook names. Metrics should be SLIs (errors, latency), and the set stays small. Metric interval ≤ canary duration; a noninteractive canary spans at least one work unit (same page). These rules give the window rows.
- **Inconclusive as a first-class state.** Argo Rollouts defines an analysis that is "neither successful, nor failed" as Inconclusive and pauses for a human to resume or abort (https://argo-rollouts.readthedocs.io/en/stable/features/analysis/). The same shape applies here: no auto-ok, and a human decides. It also addresses research-ops §6.3 risk 4 (false "resolved" claims).
- **Read-only only, revert PR as the sole write.** Agent access R1–R4; research-ops §6.3 (Azure SRE Agent Review mode, Grafana `--disable-write`).
- **PR body home.** The verdict record and fine-tune already read PRs and trailers (decisions.md re-run trigger). A git-ignored hand-off file is lost (Repo A orchestration). A second copy in the ticket would break one-source.
- **Re-entrant `/observe`.** C-67: deploy timing differs from merge timing. The critic says CD teams see it in-session, so the inline path covers them with the same phase and no second text. Charter: this serves `/deliver` and the feedback loop. It lowers after-change cost (a cheaper revert decision, fewer fix-of-fix commits). It keeps quality without slowing the merge, because O7 is post-merge.

## Open conflicts settled

- **Inside `/deliver` vs `/observe <PR>`** (research-ops §11 offers both): pick both entry points on one phase, with `/observe` as the preset. A separate flow alone misses CD teams; inline alone breaks when deploy lags merge.
- **Before line filled in verify (§6.1) vs observe (§9.3):** pick observe. Verify fills it only when deploy closely follows merge.
- **Runbook in the block (§6.1) vs not (§12.3):** pick not. It is a contract change.
- **Profile name Observe (map) vs Operate (Flow loading profiles answer):** pick Operate, already answered.

## Assumed from blockers

- Operational contract per boundary: as its answer. It provides the tier column, contract in `operations.md` per `## B-x`, the Watch and Rollback rows and the agent-never header. It adds optional `Window`, `min sample` and `tolerance` fields to the SLI row (new here; preset 1 h / 100 / none).
- Flow pool and phase catalog: observe is a pool phase that `/observe` and `/deliver` share. `/incident` and `/post-mortem` are separate.
- Harness and unharnessed flow variants: each phase has a harness variant (subagent, worktree) and a plain-checklist variant with identical outputs.
- Agent access to production signals: as its answer. CLI first, read-only credential or `none`, exact query per signal, R1–R5.

## Disagrees with decisions.md

None. One note: decisions.md says "A task can carry its operational evidence". Here that evidence lives in the PR, not the ticket.

## Needs the user

1. Is the block's home the PR body, with a ticket comment only when there is no PR? **Pick: yes.** Alt: ticket comment always.
2. Default window without a canary? **Pick: 1 h, week-over-week.** Alt: 24 h.
3. May an agent write `Outcome: ok` without a human? **Pick: yes, only when no regressed or inconclusive rule fires.** Alt: a human always confirms.
4. Should `/unticketed` require a PR for changes in a deployed boundary? **Pick: yes.** Alt: ticket comment or nothing.

## Falsifier

- C-65 fails if blocks across fine-tune runs are mostly `inconclusive` or `pending` past due, or if no revert or fix-forward decision cites one. Measures: delivery quality (reverts and fix-of-fix commits in `git log`) and the fine-tune drift row "evidence blocks missing or always inconclusive".
- C-67 fails if `/observe` is skipped on most deployed changes, which shows as O7 unmet in the verdict record. It also fails if the inline path covers almost all runs; then drop `/observe` as a separate entry point.
- The prototype fails if the two variants produce different blocks, or if a cold resume from the PR body alone needs re-asked questions. Measure: collaboration, resume from files.
- The comparison rules fail if replayed regressions are scored `ok`, or more than half of true no-change fixtures score `regressed`. Measure: eval on labelled fixtures.
