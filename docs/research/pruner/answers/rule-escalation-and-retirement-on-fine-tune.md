# Rule escalation and retirement on fine-tune
Status: proposed answer, not decided.

## Answer

**Inputs (read-only, nothing installed).** The per-ID and per-class counts from "Review verdict record and evidence harvest" (trailers `Structural-delta`, `Fit`, `Checked`, `Violated`, `Waives`, `Change`; reverts; PIR "Baseline feedback" IDs), the `Why:` tag on each rule line, its `Checked by:`, `.pruner.yml` (`read_at`, `declined`), and the drift sweep. Window = `read_at..HEAD`; "2 runs" = this window plus the previous one.

**1. The rule ladder.** A rule's rung is its `Checked by:` value. No new field.

| Rung | `Checked by:` | Who checks |
|---|---|---|
| 0 | `unchecked` | nobody required (prose) |
| 1 | `review#n` | every fit reviewer, cited in `review.md` Cites |
| 2 | `<task>` (existing lint/test, a gates row) | the gate, exit code |

**2. Rule signals → one proposal each** (rule = AD-n, P-n, trap line, DoD/DoR row, `review#n` check).

| Signal (window) | Proposal |
|---|---|
| Rung 0, `Violated` ≥2 distinct changes, or any PIR citing it | climb to rung 1; rewrite shorter if it was cited but misread |
| Rung 1, `Violated` ≥2 distinct changes (reviewers catch it, authors keep breaking it) | climb to rung 2 if an existing tool config can express it (`Checked by:` moves to that task); else a `Missing:` line naming the gap (Command contract §7). The user adds the lint; the next sweep finds it ("New tool config" signal) |
| Rule now enforced by a lint/test, or visible in code | delete the prose, keep `Checked by:` (admission test 1) |
| `Checked by:` doesn't resolve to a task, job or `review#n` | drop to `unchecked`, drift row (decided in Command contract) |
| `Waives:` ≥2 distinct changes | narrow the rule's `applies_to` or wording; AD-n → P-n; or delete. Options in that order |
| `review#n` overturned ≥2 (Fit mismatch from the optional host step, or `Waives: review#n`) | reword the check, or cut it (decisions.md §Checks) |
| Uncited 2 runs **and** ≥5 merged changes touched its `applies_to` in those runs | deletion candidate. `Why: preset` lines: 1 run is enough (Evidence gate answer) |
| Uncited, but fewer than 5 changes touched its paths | nothing: silence in a cold area is not evidence |

Exempt from silence-based deletion: `Why: incident` lines and rules on F3 protected boundaries. They leave only through waives, a lint taking over, or an explicit user request.

Edit path (Baseline freeze answer): a `Checked by:` change, trap line or DoD row = row edit, no ADR. Rewriting, demoting or deleting an AD-n = ADR. One ADR per fine-tune run covers all its AD-n changes (`ADR-nnnn fine-tune <date>: rule changes`), one bullet per ID. P-n and `Why: preset` lines never confirmed with evidence: no ADR, the trailer names them.

**3. Change classes and the ladder** (thresholds owned by "Autonomy ladder", reused).

| Signal per class × boundary (window) | Proposal |
|---|---|
| ≥20 merged, all with `Fit:`, 0 reverts, 0 fix-of-fix within 14 days, 0 observe not-ok, class max rung A0 | raise to A0, with an ADR |
| Change fail at an A0 class (revert, hotfix/fix-of-fix ≤14 days, observe not-ok) and no lowering PR yet | lower to A1 (catch-up for reverts the flow skills didn't see, e.g. human commits); no ADR |
| A1+ class with ≥2 change fails | DoD row for that class or a trap line; no rung change (already human-reviewed) |
| Unreviewed merges (no `Fit:`) | counted apart, never clean; an A0 class with any unreviewed merge is an `integrity` drift row |

Change fail = DORA's change fail rate per class: reverts plus hotfixes.

**4. Post-mortem feedback.** Each PIR "Baseline feedback" item since `read_at` gets a state:

| State | Test | Report |
|---|---|---|
| landed | a merged commit after the PIR date cites the item's ID in `Structural-delta:` | listed, no action |
| declined | a `declined` entry with the PIR link, or an ADR `Status: rejected` | listed, no action |
| open | neither | drift row (kind `structure`, evidence = PIR link), proposal per research-ops §10 table |

A repeat root cause (a second PIR citing the same ID) climbs that rule one rung regardless of counts.

**5. Accepted mismatches (DV-n, S-13).** Paths inside a live DV-n are skipped by every signal above and by the divergence sweep. Fine-tune proposes only when: the end date passed (re-date, fix ticket, or turn the as-is into the rule via ADR); `until next touch` and a merged change touched its paths with the gap unchanged; or the pattern is gone (delete the row).

**6. Declined proposals.** A decline is recorded where the accept would have been:

| Declined proposal | Recorded as |
|---|---|
| Would have needed an ADR (AD-n change, boundary, A0 raise, PIR structural cause) | ADR, `Status: rejected` (MADR status), one per run as in §2 |
| Anything else (delete a line, climb a rung, DoD row, lower a rung, collapse) | `.pruner.yml` `declined: {what: "<proposal> <ID>", on, why}` |

Key = proposal kind + ID, so declining "delete AD-7" doesn't block "climb AD-7". Never expires; deleting the line re-enables it (Saved answers answer).

**7. The report** (fine-tune PR body, after the drift table; rows only where a proposal exists; zero rows → omitted):

```md
Rules: <n> proposals · Classes: <n> · PIR items: <landed>/<declined>/<open>
| ID | Rung | Why | Cited | Violated | Waived | Touches | Proposal | ADR |
| Class | Boundary | Rung | Merged | Clean | Change-fail | Unreviewed | Proposal |
```

Every row is picked or declined by the user; picked rows become edits on the fine-tune branch. Counts are never committed.

## Why

- Ladder prose → review → lint: OpenAI turns review feedback into docs, then into lints when docs aren't enough, with remediation in the message (https://openai.com/index/harness-engineering/; research-frontier "Fine-tune"); Factory maps AGENTS.md rules to IDs tagged by enforcement (https://factory.com/using-linters-to-direct-agents). Markdown-only (decisions.md) stops rung 2 at "propose", so `Missing:` is the hand-off (C-44, C-54).
- Retire on negative signal: Bugbot learned rules go candidate → active → disabled after "consistent negative signal", with no published thresholds (https://cursor.com/blog/bugbot-learning). Hence our own small, stated numbers: research-noise §3.6 (violated ≥2, waived ≥2, uncited 2 runs), checked by the Falsifier.
- Activity guard: uncited in a cold area says nothing; CC-2's critic (rare-but-critical areas such as payments) and research-ops §15 (SRE checklists keep items justified by a past failure, https://sre.google/sre-book/reliable-product-launches/) justify the incident and protected exemptions.
- Corrected twice as the trigger: Claude Code best practices (https://code.claude.com/docs/en/best-practices), research-noise §3.4; emphasis never the fix.
- Class moves: DORA change fail rate = deployments needing immediate intervention, rollback or hotfix (https://dora.dev/guides/dora-metrics-four-keys/); research-agile §3.3 start low, raise with evidence; C-70 + CC-6 merged (Evidence gate answer); revert-time lowering already decided in the Autonomy ladder answer.
- PIR landing: research-ops §10 table and harvest rule; C-45, C-68 falsifiers ("PIR feedback never lands").
- Charter: output = feedback loop keeping the baseline thin; cost = after the change (fewer repeat violations, fewer review rounds, fewer tokens per routed page); constraint = integrity kept by the exemptions and ADRs on AD-n; collaboration kept by propose-and-confirm and recorded declines.

## Open conflicts settled

**Declined proposal as ADR (C-43) vs ADR only for one-way doors (CC-7, research-cost §9).** Pick: record a decline where the accept would have gone. ADR `rejected` only when the accepted proposal would itself have needed an ADR (one-way door or AD-n/boundary, File layout answer §4); everything else is a `declined` line in `.pruner.yml`. Why: both claims share one falsifier, "re-proposed/re-litigated"; `.pruner.yml` already stops re-proposal for free (Saved answers answer), while an ADR per declined line deletion would flood `docs/adr/` with two-way decisions. MADR's `rejected` status covers the one-way case without a new format (https://adr.github.io/madr/).

## Assumed from blockers

- Baseline freeze and drift contract: as its proposed answer (AD-n edits need an ADR; DV-n no ADR; drift kinds; declined → saved answers).
- Structural-fit review contract: `review#n` checks, blocking rule, verdict fields as proposed.
- Review verdict record and evidence harvest: trailer block and per-ID/per-class counts as proposed; `review-log.md` removed.
- Autonomy ladder: raise = 20 clean merges + ADR; lowering proposed at revert time, any baseline PR.
- Command contract and quality gates: `Checked by: <task>`, `Missing:` line, unresolved → `unchecked`.
- Incident and post-mortem flows: PIR template carries a "Baseline feedback" section listing IDs; PIR home is linked.
- Fine-tune git signals: fix-of-fix = a fix touching the same files within 14 days; agent and human commits both counted; windows per run.

## Disagrees with decisions.md

None. Note against the File layout answer (not binding): it puts every AD-n retirement behind its own ADR; this answer batches them into one ADR per fine-tune run and skips the ADR for never-evidenced `Why: preset` lines.

## Needs the user

1. Thresholds 2/2/2 runs plus the ≥5-touch activity guard? Pick: yes, stated in `.pruner.yml` `budgets`-style, overridable.
2. One ADR per fine-tune run for all AD-n changes, instead of one per rule? Pick: one per run.
3. Exempt `Why: incident` and F3-protected rules from silence-based deletion? Pick: yes.
4. Repeat PIR on the same ID climbs a rung with no count? Pick: yes.

## Falsifier

- Climbed rules show no drop in `Violated` over the next 2 runs (per-ID counts; drift items per fine-tune).
- Deleted rules come back: a PIR or ≥2 violations name the removed concern within 2 runs (escaped defects in post-mortems).
- A declined item is re-proposed (saved answers; Collaboration measure "questions re-asked").
- Lowered or raised classes show no change in change-fail rate (class table, reverts in `git log`).
- Most proposals are declined across runs (CC-5 falsifier): the signals are noise; raise thresholds.
- Open PIR items grow run over run (C-45, C-68).
