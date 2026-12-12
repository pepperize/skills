# Page pruning and collapse on fine-tune
Status: proposed answer, not decided.

## Answer

**1. Five actions, one table.** Fine-tune proposes only these, as rows of kind `shape` in the drift table (Baseline freeze answer), shown after `references`. Each row is one line patch on the fine-tune branch; nothing is applied without a yes.

| Action | Target | Result |
|---|---|---|
| collapse | page → `one-liner` | page file deleted; one `catalog.md` line keeps ≤2 strongest rules inline plus a link to the ADR/code owning the rest |
| depth down | `one-liner` → `pointer` or `off`; `pointer` → `off` | catalog line removed or turned into a link; `off` gets one fog line |
| depth up | `off` → `one-liner`; `one-liner` → `page` | new line/page drafted only from evidence lines (trap path, PIR, violated ID), never from presets alone |
| merge | topic page or brief A into topic page B, or a topic section into one boundary page | A deleted; its non-duplicate lines move to B; B stays within budget |
| delete | page or topic | page file deleted, topic set `off` |

Not in this ticket: merging or splitting **boundaries** (ADR, structure drift), retiring rules (Rule escalation ticket), dead boundaries whose code is gone (structure drift).

**2. Never pruned.** Core files (`index.md`, `catalog.md`, `rules.md`, `structure.md`, `quality-gates.md`, `review.md`, `flows.md`, `ARCHITECTURE.md`). A page while any CC-2 override holds: `Why: trap`, protected boundary, open DV-n, named in a post-mortem since last run, deployed ops tier. A page younger than **90 days or 2 fine-tune runs** (grace; age = first commit of the file).

**3. Signals and thresholds** (all read-only; counts from the trailer harvest, the hot set from Depth dial rule 3, routing from `flows.md`, the AGENTS.md block and `review.md`):

| # | Signal | Fires when (preset, untested) | Proposal |
|---|---|---|---|
| S1 | Idle page | not routed (no `flows.md` cell, routing row or `review.md` check names it) **and** none of its IDs cited in the harvest window | collapse |
| S2 | Cold boundary page | boundary out of the hot set for the 12-month window **and** no ID cited since last run **and** no override | collapse to table row (C-17, file-layout §5) |
| S3 | Thin page | <3 lines pass the admission gate after the dedupe re-tag (research-noise §3.5) | collapse |
| S4 | Duplicate page | every gated line also on another page, in README/code, or in an owner doc | delete (link moves to the owner) |
| S5 | Overlapping pages | same normalized `read_when`, or A's `applies_to` globs a subset of B's, **and** merged size ≤ B's budget after dedupe | merge A into B |
| S6 | Off but present | topic `depth: off` in `.pruner.yml` while its page exists | delete |
| S7 | One-liner outgrown | catalog line >3 lines, or its IDs `violated` ≥2 in window | depth up to `page` |
| S8 | Hot without depth | boundary enters the hot set and ≥3 evidence lines exist | depth up to `page` |
| S9 | Over budget | page or profile sum over budget (Depth dial §4) | split by moving one topic to a brief, or cut named lines |
| S10 | Unrouted but cited | routed nowhere, IDs cited ≥1 | add the profile cell or routing row (not a prune) |

Routed-but-uncited pages are **not** collapsed: their lines go to the deletion test in Rule escalation and retirement. Churn qualifies a page; it never fills one (Depth dial §3).

**4. What survives a collapse.** AD-n rows on the collapsed page move to `rules.md` with their IDs (≤10 global; if full, the collapse is not proposed). P-n, DV-n move to their home file. Traps go to the catalog line or `index.md` boundary row (`Details` cell). Nothing is retired, so no ADR. The catalog one-liner text is stored as the topic's `value` in `.pruner.yml` (catalog is rebuilt from it, Adopting existing docs answer).

**5. Run cap and order.** ≤5 `shape` rows per run, ranked by est. tokens removed from profile loads (chars/4), then up-moves. The rest wait; the report says "N more shape candidates". No candidates → no rows.

**6. Question.** Batched, ≤4 rows per structured-question call, each: `<action> (Recommended)` with the evidence and the lines that move · `Keep as is, don't ask again` · `Not now` · Other. Evidence shown: commits in window, cite count + last sha, profile cells, duplicated lines side by side.

**7. Remembering rejections.** `Keep as is` writes to `.pruner.yml` `declined`:

```yaml
declined:
  - {action: collapse, target: boundaries/billing.md, signal: S2, on: 2026-12-11}
```

- Suppression key = `action` + `target`. Any signal for the same action on the same target stays silent; the opposite action is still allowed.
- `Not now` writes nothing; the row may come back next run.
- No expiry. Re-enable by deleting the line (Saved answers rule 6). The report prints one line: "K declined shape proposals still match a signal."
- An ADR is written only when the declined proposal would have retired an AD-n or merged a boundary; plain page moves are two-way doors.

**8. Usage evidence.** Not in v1. Session transcripts as an extra S1 input stay in "Not yet specified"; static routing plus citations decide.

## Why

- **Pruning must be a routine; small fresh docs beat big stale ones.** Google docguide: docs "work best when they are alive but frequently trimmed"; "Default to delete" (https://github.com/google/styleguide/blob/gh-pages/docguide/best_practices.md). OpenAI's doc-gardening agent and Osmani's monthly audit (research-noise §1, https://openai.com/index/harness-engineering/). Fine-tune is that routine (research-noise §1 "What follows" 5).
- **Distractors cost accuracy** (Chroma, https://www.trychroma.com/research/context-rot) and extra docs cost tokens and steps (Gloaguen, https://arxiv.org/html/2602.11988): an unrouted page that still sits in the catalog is a near-topic distractor. Collapse lowers the plan-phase catalog and profile load; it serves the baseline and, via `flows.md`, both flow skills.
- **Signals reuse what other answers already produce:** citation counts (Review verdict record answer §3), hot set (Depth dial §3, CC-2), profile membership (Flow loading profiles §6 "every routed page appears in a profile, else collapse candidate"), dedupe tag (research-noise §3.5), merge signals (research-noise §3.3), collapse rule (research-noise §3.7), cold page (research-cost §6). No new instrument.
- **Overrides and grace answer CC-2's critic** ("misses rare-but-critical ones, e.g. payments"): traps, protected and post-mortem boundaries never drop on churn alone; new pages get time to be cited.
- **Collapse keeps integrity:** IDs move, not retire, so the structural-fit checklist still resolves every cited ID (file-layout §3: IDs never reused or renumbered) and no ADR is needed (file-layout §4: ADR only for boundary or AD-n changes).
- **Cap of 5 rows:** question rounds are a human cost (M-C4); Pareto over completeness (research-cost §5.2).
- **Declined list, not ADR:** Saved answers answer already gives `declined` this job; CC-7 and file-layout §4 keep ADRs for one-way doors. A page move is reverted by one line patch.

## Open conflicts settled

The ticket names no "Open conflict:" line. Conflicts found in its context:
1. **Declined → ADR (C-43, research-cost §6, README goodie 5) vs `.pruner.yml declined` (Saved answers) and CC-7.** Pick: `declined` for all shape rows; ADR only if the proposal touched an AD-n or a boundary. Why: one owner, two-way doors stay cheap; C-43's falsifier ("re-proposes declined items") is met by the suppression key either way.
2. **Collapse trigger: unrouted+uncited (research-noise §3.7) vs cold by commits (research-cost §6) vs "fails split rule or nobody cites it" (file-layout §5).** Pick: keep all three as S1/S2/S3, each needing *uncited* (S1, S2) or failed gate (S3); routed-but-uncited goes to the rule deletion test instead. Why: routing alone is the hypothesis evals test; a routed page may be loaded without being cited.
3. **Retired IDs tombstoned (Baseline freeze) vs deleted (file-layout §3).** Not needed here: collapse moves IDs, never retires them.

## Assumed from blockers

- Baseline freeze and drift contract: drift table + `Pruner-run:` trailer as proposed; `shape` added as one more row kind.
- Depth dial and docs budgets: four levels, depth only in `.pruner.yml`, hot set and overrides as proposed.
- Flow loading profiles: `flows.md` with seven rows; static "every routed page in a profile" check exists.
- Review verdict record and evidence harvest: per-ID `cited | violated | waived` from trailers since `read_at`.
- Fine-tune git signals and divergence report: hot set per boundary over 12 months, bot/generated commits skipped; it owns bringing `off` topics back (S7/S8 only draft the page once that signal fires).

## Disagrees with decisions.md

None. (Disagrees with README goodie 5 / C-43's "as ADR"; README is not binding.)

## Needs the user

1. Collapse grace: 90 days or 2 runs (pick) · 30 days · none?
2. Declined rows never expire (pick) · expire after 12 months?
3. Shape rows per run: ≤5 (pick) · unlimited?
4. Transcript usage evidence: not in v1 (pick) · opt-in when the user points at transcripts?

## Falsifier

- Collapsed pages are re-raised by S7/S8 within two runs (flapping): thresholds wrong. Read by: drift items per fine-tune; `declined`/accepted ratio in `.pruner.yml`.
- Shape rows are declined most of the time (M-C3 edited vs confirmed): signals are noise, cut S1–S5 to the one users accept.
- After collapses, eval leak rate or `steps_to_target` gets worse, or `functional_pass` drops on tasks in the collapsed boundary (Measuring exploration cost: `leak_pages`, `steps_to_target`; M-Q1).
- Escaped defects (M-Q4) cluster in boundaries whose pages were collapsed: CC-2's critic was right; widen overrides.
