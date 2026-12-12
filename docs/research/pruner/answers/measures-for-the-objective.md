# Measures for the objective

Status: proposed answer, not decided.

## Answer

Three instruments read the objective: **E** = with/without eval on fixtures (runs in the skill repo), **F** = fine-tune report (reads one project since its last run), **G** = months of `git log` and post-mortems (trend over ≥3 fine-tune runs, never proof). Cost instrumentation (steps, tokens, leak rate, cache) belongs to "Measuring exploration cost in skill evals"; this answer adds the rest and the eval design.

### Measure table

| Part | ID | Measure | Read by | Definition | Pass (preset, untested) |
|---|---|---|---|---|---|
| Integrity | M-I1 | Verdict precision | E | Of `deviation` / `rule change` verdicts, share that match the human label and cite an ID + file (CC-4) | ≥0.8, and not below the no-baseline reviewer |
| Integrity | M-I2 | Verdict recall | E | Of labelled deviations, share the reviewer flags | Higher than the no-baseline reviewer |
| Integrity | M-I3 | Verdict agreement | E | Same verdict across 3 reviewer runs on one diff (C-35 falsifier) | ≥2 of 3 on ≥80% of diffs |
| Integrity | M-I4 | Delta agreement | E, F | `Structural-delta:` trailer vs reviewer-found delta (C-37) | E: ≥80%; F: each mismatch listed |
| Integrity | M-I5 | Drift items | E, F | Cited paths, IDs, commands, anchors that no longer resolve + as-is rows the code contradicts | E: seeded drift found 100%; F: count, trend only |
| Integrity | M-I6 | Overdue DV-n | F | DV-n past end date, or "until next touch" whose files were touched | 0 carried over two runs |
| Quality | M-Q1 | Task success | E | Hidden tests pass after the run (the missing correctness metric, review-notes §4) | Baseline arm not lower than no-docs arm (≤1 task difference) |
| Quality | M-Q2 | Green before review | E, F | Mechanical checks pass at review entry (hand-off file; F: first CI status on PR if the host exposes it) | E: ≥ no-docs arm |
| Quality | M-Q3 | Fix-of-fix and reverts | F, G | research-cost §6 definitions (fix touching files of a fix merged ≤14 days ago; `^Revert`) per boundary | Trend; fires the §6 proposal |
| Quality | M-Q4 | Escaped defects | G | Post-mortems naming a boundary or ID; only where post-mortems exist | Trend; each one → ADR or boundary line |
| Collab | M-C1 | Resume from files | E | Kill after phase N, resume in another harness or fresh session from repo files only; count re-asked confirmed answers and guessed decisions (C-58) | 0 re-asked, 0 guessed, task still passes |
| Collab | M-C2 | Questions re-asked | E | No-op fine-tune on an unchanged fixture: questions whose answer is in the saved answers file | 0; report says "no change" |
| Collab | M-C3 | Confirmed vs bulk-accepted | F | Per section in saved answers: `confirmed` / `edited` / `bulk` | Flag when `bulk` > half the sections (Gloaguen generated-file risk) |
| Collab | M-C4 | Human touches per change | E, F | Questions to a human + human review rounds, from hand-off files | E: not above no-docs arm |

Replaces "human minutes per change" (README §How we know it works): no instrument reads minutes without self-report; touches are countable from hand-off files.

### Eval design (E)

- **Fixtures (3, pinned commits):** (1) brownfield layered service with existing agent docs (Repo A snapshot, local only); (2) small OSS service in another language and test style; (3) library or CLI. Greenfield only for setup evals (M-C2, M-I5), not for cost.
- **Tasks per fixture (6):** 2 routine in-boundary, 2 structural (cross-boundary or rule-touching), 1 unticketed, 1 seeded-drift fine-tune. Each task has hidden tests (M-Q1). 18 tasks in all.
- **Labelled diffs per fixture (10):** ~5 fits, ~3 deviation, ~2 rule change; half from real history, half seeded. Two labellers; disagreements dropped, not voted (SWE-bench Verified uses 3 annotators and drops doubtful items). 30 diffs in all.
- **Arms:** A no docs · B existing docs as-is · C confirmed pruner baseline. Opt-in D: generated, unconfirmed baseline (C-29).
- **Runs:** 3 per task × arm (5 for a headline cost claim). Beyond that, add tasks, not runs: resampling cuts at most 2/3 of the answer variance.
- **Analysis:** paired per task (C vs A, C vs B); median paired difference with a bootstrap CI over tasks, clustered by fixture. Thresholds fixed before the first run.
- **Detectable size:** at 18 tasks only large effects show (≈20% steps or tokens, a few tasks of success). Smaller claims are out of reach and stay hypotheses.

### Which need months of git log (G), not an eval

Fix-of-fix chains, reverts, short-term churn, review rounds per PR, escaped defects, DV-n ageing, drift trend, bulk-accept ratio over time. Read on each fine-tune since the last run; a claim needs ≥3 runs in the same direction. Before/after on one repo is confounded (team, model, scope change), so G only fires proposals, it never proves the baseline works.

## Why

- Run variance: same task varies ≈2× between runs (Bai et al., https://arxiv.org/abs/2604.22750; research-orchestration §1.1, §10). Gloaguen ran each agent once and still used stratified permutation, CMH and McNemar tests over 138 + 300 tasks (https://arxiv.org/html/2602.11988); we have far fewer tasks, so we need repeats.
- Paired analysis and clustered errors: Miller, "Adding Error Bars to Evals" (https://arxiv.org/html/2411.00640): pair per question; clustered SE up to ~3× naive; K resamples cut at most 2/3 of the conditional variance; ~1,000 questions for a 3-point effect. Hence: paired, clustered by fixture, and only large effects claimed.
- Small start is legitimate: Anthropic advises 20–50 tasks from real failures, since early changes have large effects; grade outcomes over paths; track turns, tool calls, tokens; read transcripts when a task fails every time (https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents).
- Correctness alongside cost: Lulla measured runtime and tokens on 10 repos / 124 PRs, "comparable completion" (https://arxiv.org/abs/2601.20404); review-notes §4 flags the missing correctness metric → M-Q1.
- Verified Gloaguen figures (review-notes §3, §8 Q4): removing testing from generated files cut CTXbench cost $0.4715 → $0.3730 (≈21%, p=0.023) with no significant accuracy change; `uv` 1.6 per instance vs <0.01 (https://arxiv.org/html/2602.11988).
- Labels: SWE-bench Verified had 3 annotators per sample and filtered 68% of samples as underspecified or unfairly tested (https://openai.com/index/introducing-swe-bench-verified/); unlabelled or doubtful diffs would make M-I1 noise.
- Rework definitions: DORA change fail rate and deployment rework rate are per service, over time, from production (https://dora.dev/guides/dora-metrics/); hence G, linked only (research-cost §1.3, §6 last row).
- Verdict precision as integrity core: decisions.md §How the skill runs ("Evals measure judgment precision on labelled diffs"); review-notes §5; C-35, CC-4 falsifiers.
- Resume and re-ask: C-58 falsifier ("can't resume from Status without re-asking"); briefs/validate-open Q8.

Charter: outputs served: baseline (M-I*, M-Q1), `/deliver` and `/unticketed` (M-Q2, M-C1, M-C4), feedback loop (M-I4–I6, M-Q3–Q4, M-C3). Cost lowered: after the change (fewer rework loops and review rounds); the measures themselves cost nothing in projects (F reads git and existing files, nothing installed). Constraints kept: M-Q1 and M-I1 guard that a cost win can't come from lower quality or noisier review.

## Open conflicts settled

The ticket lists none. Three implicit ones:
- **Human minutes vs no instrument** (README table): use human touches (M-C4). Countable, same direction.
- **One run (Gloaguen) vs ≥3 (research-orchestration §10):** ≥3; we lack Gloaguen's task count.
- **Fixed thresholds (C-24 ≤2k, research-noise §4) vs invented numbers (review-notes §3):** keep as pre-registered presets, re-set after the first run of arm A; a threshold never moves after seeing arm C.

## Assumed from blockers

Blocked by none. Adjacent assumption: "Measuring exploration cost in skill evals" finds that a Claude provider and `openai:codex-sdk` expose tool calls, files read and tokens per case (directly or from transcripts); if not, M-C4 and M-Q2 fall back to hand-off files only.

## Disagrees with decisions.md

None. One change to README §How we know it works (not binding): "human minutes per change" → "human touches per change".

## Needs the user

1. Fixture 1 = Repo A snapshot, kept local and out of this repo? Pick: yes; else a public layered .NET sample.
2. Who labels the 30 diffs? Pick: you label, one agent labels blind, drop disagreements.
3. Saved answers file records `confirmed` / `edited` / `bulk` per section (feeds M-C3)? Pick: yes; owned by "Saved answers and resume".
4. Pre-registered pass thresholds as in the table? Pick: yes, revisit once after arm A.

## Falsifier

- Baseline doesn't help: arm C vs A paired CI on steps or tokens includes 0 at 3 and at 5 runs (cost ticket's measures), or M-Q1 drops by >1 task → the cost claim fails or breaks the quality constraint.
- Yardstick doesn't hold: M-I1 < 0.8 or M-I3 below threshold → structural-fit checklist is noise (C-35, CC-4); reword or cut checks.
- Files don't carry state: M-C1 shows any re-asked confirmed answer or guessed decision → C-58 fails.
- Measures themselves fail: arm B ≈ arm C on every E measure while G trends move anyway → the eval misses what matters; widen tasks before adding measures.
