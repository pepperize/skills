# Review verdict record and evidence harvest
Status: proposed answer, not decided.

## Answer

**1. The record is a trailer block in the commit that lands on the target branch.** No log file and no PR comment is the record. A PR comment is only what the reviewer shows people.

| Trailer | Value | Written by | When |
|---|---|---|---|
| `Structural-delta:` | `none` or IDs (decided) | author states, reviewer verifies | always |
| `Fit:` | `fits` / `deviation` / `rule-change` | reviewer; deliver copies it word for word from `review.md` | when a review ran |
| `Checked:` | IDs the reviewer judged the diff against, advisory findings included | reviewer | when a review ran |
| `Violated:` | IDs with a blocking finding in any round, fixed or not | reviewer | only if any |
| `Waives:` | `<ID> (<reason>)`, one per line (already decided for P-n, now any ID) | the human who accepts it, or the reviewer with that human's OK | only if any |
| `Change:` | `<change-type> <rung>`, e.g. `refactor A1` | plan sets it, reviewer confirms it | always |

- No `Fit:` line means the change was not reviewed. Fine-tune counts it in its own class and never treats it as clean.
- Where the block goes depends on the merge mode. Squash: the end of the squash message. Merge commit: the merge commit. Rebase: the PR's last commit. Deliver writes the same block as the last paragraph of the PR body. On GitHub that copy lands in the squash commit when the repo uses "title and description". Setup records the repo's merge mode as a repo-answered fact.
- Cost: ≤6 lines per change, and nothing is loaded into any profile.

**2. Harvest (fine-tune step, read-only, no tooling).**

1. Range: `git log --first-parent <read_at>..<default-branch> --format='%H%x1f%B%x1e'`. `read_at` comes from `.pruner.yml` (saved answers). With squash or merge commits, first-parent gives one commit per change.
2. Parse: match lines `^(Structural-delta|Fit|Checked|Violated|Waives|Change): ` anywhere in the message. Don't rely only on git's trailer parser: GitHub's default squash message for a multi-commit PR is a commit list, which pushes the block out of the final paragraph.
3. Reverts: a commit body line `This reverts commit <sha>` links back to the reverted change. Its `Change:` class takes a revert.
4. Post-mortems: grep the PIR "Baseline feedback" sections in the linked post-mortem home for IDs. Each ID found counts as cited.
5. Optional host step, only when `gh`/`glab` is authenticated: read the observe `Outcome:` from the evidence block and the review comments. Compare the trailer `Fit:` against the reviewer's posted verdict. A mismatch is a drift item. Without the CLI the report says "outcome: reverts only".

**3. Output tables (fine-tune report only, never committed as a log).**

Per ID: `ID | cited | violated | waived | last cited (sha)`. Cited = in `Structural-delta`, `Checked`, `Violated`, `Waives` or a PIR.

Per change class (`Change:`): `class | merged | clean | reverted | observe not-ok | unreviewed`. Clean = `Fit: fits`, no `Violated`, no `Waives`, not reverted inside the window, and no observe outcome other than `ok`.

Thresholds and the proposals they lead to belong to "Rule escalation and retirement on fine-tune" (research-noise §3.6 numbers are the starting point). This ticket supplies only the counts.

**4. `review-log.md` goes.** It is removed from the layout. Verdicts from `review-only` runs on PRs this flow doesn't merge stay as PR comments. The optional host step reads them.

## Why

- **Git is the only store every repo has.** Trailers are a standard place for structured key–value lines in a commit message. Keys may repeat, so one `Waives:` line per ID works (https://git-scm.com/docs/git-interpret-trailers). `git log` reads them offline, on any host, after a host migration and in the unharnessed variant. A PR comment needs `gh`/`glab`, auth and network, and `/unticketed` direct commits have no PR. Hand-off `review.md` is git-ignored (CasinoPortal orchestration §Hand-offs), so it can't be the record.
- **It reuses what is already decided.** The `Structural-delta:` trailer and the fine-tune scan since `read_at` are in decisions.md §How the skill runs and answers/saved-answers-and-resume. The `Waives:` trailer comes from answers/testing-and-principles-presets. This answer adds four keys to the same scan, not a second mechanism.
- **Why regex instead of the trailer parser.** git only treats the final blank-line-separated block as trailers (https://git-scm.com/docs/git-interpret-trailers). GitHub's default squash message for several commits is "PR title and a list of the commits", while "title and description" is a repo setting (https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/configuring-commit-squashing-for-pull-requests). Writing the block into the PR body and the last commit, then matching by line, survives all three merge modes without changing merge settings (decisions.md: never configures merge settings).
- **Why not `review-log.md`.** (a) It sits under `docs/architecture/**`, so writing it in every PR trips F4, "baseline file touched → A3" (research-agile §5). Every PR would become human-only. (b) Parallel PRs appending at the end of one file conflict. (c) Someone would have to commit into the reviewed branch, either the author agent (self-reporting) or the reviewer (mixed authorship). research-noise §3.6 picked it before F4 existed.
- **Fields map 1:1 to consumers.**
  - Cited/violated/waived feed admission test 2 and C-44 (claims-ledger §Admission gate; research-noise §3.6).
  - `Change:` and reverts feed C-70 change-fail per class, and the clean-merge count for raising a class to A0 (research-agile §9).
  - The ops drift row "Change-fail per class … verdict record, `git log`" (research-ops §13) and research-cost §6's review-round and repeat-finding rows read from the same harvest.
  - `Structural-delta:` against the verified delta gives M-I4 (answers/measures-for-the-objective).
- **Charter.** Output: the feedback loop. Cost: lowers fine-tune cost after the change: one `git log`, no API, no queue file. Constraint: integrity holds because the reviewer, not the author, owns `Fit/Checked/Violated`, and the optional host compare catches copies that don't match. Collaboration: any harness or person reads the record from git alone.

## Open conflicts settled

The ticket names none. One implicit conflict:
- **research-noise §3.6 and answers/file-layout (`review-log.md`) vs research-sdlc gap 4 (PR comment, trailer).** Pick: trailer. The reasons are F4, merge conflicts and host independence, above.

## Assumed from blockers

- Structural-fit review contract: the verdict is `fits / deviation / rule-change`. It carries cited IDs, file evidence, the verified delta and the rung. The reviewer is never the author and reads the baseline from base. Its output lands in `review.md`, and deliver can copy it.

## Disagrees with decisions.md

None. It disagrees with two research files, not decisions.md: answers/file-layout-frontmatter-and-stable-ids (lists `<home>/review-log.md`) and research-noise §3.6 (setup question "Record review verdicts … in review-log.md?"). Both would drop that file and that question.

## Needs the user

1. Drop `review-log.md` and use only trailers? Pick: yes. Alternative: keep it as a fine-tune-written summary, which adds a file but no per-PR writes.
2. Is `Checked:` (IDs judged against, no finding) worth a line, or should cited count only findings and the delta? Pick: keep it. Without it, rules that work silently look "never cited" and get offered for deletion.
3. Make the host step (`gh` outcome and verdict compare) a preset when `gh` is authenticated, or opt-in? Pick: preset when it's available, skipped silently otherwise.
4. Should fine-tune flag a missing PR-body block on GitHub repos whose squash setting isn't "title and description"? Pick: yes, as a drift item, not a setting change.

## Falsifier

- Harvest misses a reviewed change: on two real repos (squash and merge-commit), <95% of merged reviewed PRs yield a parsed `Fit:` line. Measure: drift items per fine-tune and the M-I4 coverage in the F instrument.
- Trailer `Fit:` disagrees with the reviewer's posted verdict on >5% of changes, which means copies are unreliable. Then the record must move to a reviewer-owned PR comment. Measure: M-I4 / host compare.
- Rules offered for deletion as "never cited" turn out load-bearing when ablated, so `Checked:` isn't capturing use. Measure: verdict precision (M-I1) after deletions; C-32 falsifier.
- Per-class counts are too sparse to move a rung within 3 fine-tunes (C-70 critic: small samples). Then the class key is too fine; collapse `Change:` to change type only. Measure: G instrument trend.
