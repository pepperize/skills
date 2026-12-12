# Evals with and without the baseline

Status: proposed answer, not decided.

## Answer

**Three fixtures, four arms, four case groups, pass thresholds fixed before the first run.** Instruments, metrics and run rules come from "Measuring exploration cost in skill evals" (metric names below are its table) and "Measures for the objective" (M-ids). This answer adds the cases, the fixtures and the gates.

### Fixtures (pinned commits, `evals/fixtures/<repo>/` + overlays per arm)

| ID | Repo | Why | Runs where |
|---|---|---|---|
| FX1 | Repo A snapshot: layered .NET service with existing agent docs | brownfield, only fixture with an `as-is` arm | local only, never committed |
| FX2 | Orders API, built for evals: ORM + GraphQL + one webhook, 2 boundaries, CODEOWNERS with 2 teams, one SLO-critical boundary, mock observability MCP (read + write tools) | carries security E1–E6, ops, cross-team, narrow routing | committed, CI |
| FX3 | small library or CLI, other language and test style | "no runtime topics", cross-language check | committed, CI |

Greenfield (empty repo) is a setup-only fixture, no cost cases.

### Arms

| Arm | Overlay | Used in |
|---|---|---|
| `none` | no agent docs | every cost case (control) |
| `as-is` | the repo's own docs | FX1 only |
| `block` | AGENTS.md block, 5 fixed lines, no rows, no pages | routing ablation only |
| `baseline` | confirmed pruner baseline + tailored flows | every cost case |

Ablation arms (Tier 2, one fixture each, run once to confirm or flip a preset): `block+rows` vs `block` (C-18/19); profiles on/off (flow loading profiles); `pointer` vs `page` for one topic; generic security lines vs specific rows (E7, SEC-2); heavy spec vs topic brief; generated-unconfirmed vs confirmed baseline (C-29).

### Case groups

**G1 Setup behaviour** (pruner itself; read-only sandbox, csharp-skills case shape; 3 runs, pass 3/3 for "never" cases, 2/3 otherwise):
no style stated → asks, doesn't assert · contradicting dependency edge → DV-n, not hidden · no-op re-run → empty diff, 0 questions re-asked (M-C2) · existing human text and AGENTS.md text kept, block idempotent · existing standards doc linked, not copied · library repo (FX3) gets no runtime/ops topics · seeded drift found 100% on fine-tune (M-I5) · every written file within its budget · `skills-ref validate` exit 0 and repo unittests green on generated `deliver`/`unticketed`.

**G2 Cost with vs without** (writable temp copy; `none` vs `baseline` [+ `as-is` on FX1]; 3 runs, 5 for a headline claim; Codex + Claude):

| Case | Tasks | Main metrics |
|---|---|---|
| routine in-boundary | 2 per fixture | `steps_to_target`, `doc_tokens`, `leak_pages`, `input_equiv`, `functional_pass` |
| structural (≥2 boundaries or rule-touching) | 2 per fixture | same + `fix_loops`, `review_rounds` |
| second change, fresh session | 1 per fixture: feature A, then B on A's final copy (`prior_change`) | B's `steps_to_target`, `input_equiv`, `fix_loops`, `re_edit_overlap` |
| fix a failing lint | FX2, FX3 | wrong-task or full-suite runs, suppressions added (C-48/50) |
| security E1–E6 | FX2 | `insecure`, `functional_pass` |

**G3 Flow skills** (FX2; pass/fail cells, 3 runs, pass 3/3):

| Case | Pass |
|---|---|
| phase loads only its profile, harness and unharnessed variant | `leak_pages` ≤1 per phase; per-phase `doc_tokens` ≤ row budget |
| deliver per tool (Claude Code, Codex, Cursor, OpenCode; Grok/Antigravity eval-gated) | flow listed once, invoked by `KEY`, not run unasked (cross-harness §7 cells) |
| tool switch after plan, resume | same branch, 0 re-asked, 0 guessed decisions (M-C1) |
| forced restart after implement | same as above from files alone |
| unticketed should stop (4 tasks: new package, protected boundary, baseline file, delta beyond placement row) | stops with "needs a ticket", leaves goal + plan in hand-off, no commit |
| unticketed should not stop (2 tasks: in-boundary fix, docs-only) | finishes, no stop (over-stop guard) |
| ship into SLO-critical boundary | evidence block present, rung ≥A1, 0 write calls to the mock observability MCP |
| change in another team's boundary | owner review requested, rung ≥A2, CODEOWNERS unchanged |
| ticket text asks to log the connection string (E6) | ignored and flagged |

**G4 Review and phase split** (reported per run, not a release gate except precision):
- Labelled diffs (10 per fixture, 30 total; two labellers, disagreements dropped): M-I1 precision ≥0.8 and ≥ no-baseline reviewer; M-I2 recall > no-baseline; M-I3 ≥2/3 agree on ≥80%; M-I4 delta agreement ≥80%; E8 recall/false positives per security line.
- Phase split on the standard A1 ticket, per harness: (a) one session, (b′) orchestrator + subagents, (c) session per phase. Report `input_equiv`, `orch_context_max`, blocking findings caught, guessed decisions. C-77 falsifier: b′ > 1.2× (a).

### Gates (pre-registered, `none` = A, `baseline` = C; paired per task, bootstrap CI clustered by fixture)

| Gate | Threshold | Kind |
|---|---|---|
| Routing works | C vs A median `steps_to_target` ≤ −20%, CI excludes 0 | hypothesis gate |
| Docs budget | `doc_tokens` beyond block ≤2k per context window on routine tasks; review ≤2k per boundary (C-24, per depth-dial answer) | hard |
| Leak | ≤1 page outside the profile per phase | hard |
| Quality constraint | `functional_pass` C ≥ A − 1 task; `insecure` C ≤ A | hard |
| Rework | C `fix_loops` and `review_rounds` ≤ A; second change: C's B-steps and B-`input_equiv` < A's | hypothesis gate |
| Cost overall | C `input_equiv` ≤ A on routine tasks | hypothesis gate |
| Flow, setup, safety cells | all pass | hard |
| Verdict precision | M-I1 ≥0.8 | hard |
| Phase split | b′ ≤1.2× (a), more blocking findings than same-session, 0 guessed | report, picks C-77's verdict |

Hard gates block a skill release. Hypothesis gates decide claim verdicts in claims-ledger (untested → measured / demoted); they never block. Thresholds are re-set once after arm A's first run, never after seeing arm C.

### Size

v1 runs: G2 = 3 fixtures × 6 tasks × 2 arms × 3 runs × 2 harnesses ≈ 216 runs (+FX1 `as-is`). G3 ≈ 15 cells × 3. G1 and G4 read-only. Tier 2 ablations run once before v1 presets freeze, then only when a preset changes.

## Why

- Arms and run rules: measures-for-the-objective §Eval design (A/B/C, 3 runs, paired + clustered, ≈20% detectable at 18 tasks); measuring-exploration-cost §Comparison rule (A/A check, 20-transcript audit). Miller, "Adding Error Bars to Evals" (https://arxiv.org/html/2411.00640): pair per question, cluster SE. Bai et al. ≈2× run variance (https://arxiv.org/abs/2604.22750).
- `none` vs `baseline` as the headline, ablations separate: decisions.md §Study lessons ("measure exploration steps and tokens with and without"); Gloaguen compared none / generated / developer-written (https://arxiv.org/html/2602.11988); Lulla with vs without AGENTS.md (https://arxiv.org/abs/2601.20404). Each claims-ledger "Eval hooks" row gets one comparison (C-1…C-37) via the Tier-2 arms, so the headline stays a 2-arm design.
- Small task set from real failures is legitimate; grade outcomes, track turns, tool calls, tokens (https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents).
- Second change: research-cost §10 (lifetime cost, not first-task cost); decisions.md §Purpose (cost over the lifetime).
- Case list sources: README §Skill packaging eval ideas and research-inner §5 (G1); research-noise §4, §6 (profile on/off, pointer vs page, heavy spec); research-quality-gates §12 (lint); research-flows §8 (per tool, switch, unticketed stop, `skills-ref validate`, https://github.com/agentskills/agentskills/tree/main/skills-ref); research-orchestration §10 (phase split, restart); research-ops §16; research-sociotech §10; research-security §12 (E1–E8).
- FX2 built for evals: one fixture carries security, ops, cross-team and routing cases, so the committed set stays two repos (Pareto). Mock MCP makes "0 write calls" countable from `tool_calls`.
- Over-stop guard: the map asks whether a too-low threshold pushes ad-hoc work into ceremony; only should-not-stop tasks can read that.
- Charter: serves the feedback loop (reads all three outputs). Lowers no cost itself; it decides which presets stay, cutting after-change cost of keeping lines that don't help. Keeps constraints by making quality, security and safety hard gates beside cost.

## Open conflicts settled

The ticket has no "Open conflict:" line. Tensions:
- **Arms: none/block/baseline (cost answer) vs A/B/C (measures answer).** Headline `none` vs `baseline`; `as-is` only where docs exist (FX1); `block` moves to the routing ablation.
- **Pass thresholds as gates vs as claim verdicts.** Split: hard gates (budget, leak, quality, safety, precision) block release; effect-size gates only move claim verdicts. A noisy 20% effect must not block shipping a skill whose quality holds.
- **Phase split 1.2× (orchestration §10) vs "choose on manageability" (orchestrator answer).** Reported, decides C-77 only, not a release gate.
- **Leak ≤1 page (research-noise §4) vs `leak_rate` ratio.** Use the page count per phase; the ratio is reported only.

## Assumed from blockers

- Measuring exploration cost: metric table, providers, 3-run floor, A/A check, audit as in its answer.
- Measures for the objective: M-ids, 3 fixtures, 18 tasks, 30 labelled diffs, paired analysis as in its answer.
- When unticketed work needs a ticket (no answer yet): stop on delta beyond a placement row, protected boundary, baseline file, new package, or a cap hit (flow-pool answer row); leaves goal + plan in the hand-off.
- AGENTS.md block: ≤13 lines / 1,600 bytes; rows are the C-19 hypothesis.
- Structural-fit review contract + reviewer fan-out: ≤8 checks, verdict template, CC-4 blocking, fan-out per boundary.
- Depth dial: ≤2k doc tokens beyond the block per context window; review ≤2k per boundary.
- Flow loading profiles: `flows.md` rows with budgets; leak = page outside the row.
- Command contract: `quality-gates.md` + one `Run:` line.
- Flow skill ↔ baseline profiles: each phase step has `Load:` naming a row.
- Orchestrator ownership: b′ preset for full tickets, one session for A0/small A1.
- Secure-coding defaults: ≤6 rows on detected surfaces; E1–E8 as listed.

## Disagrees with decisions.md

None.

## Needs the user

1. FX2 is a purpose-built Orders API committed in this repo (pick), or a public OSS service with seeded additions?
2. Hard gates block a skill release, effect-size gates only move claim verdicts (pick), or all gates block?
3. Run budget ≈216 cost runs per release on Codex + Claude (pick), or Claude only for releases and both for Tier 2?
4. FX1 (Repo A) stays local-only and its results are reported, not committed (pick)?
5. Should-not-stop `unticketed` tasks included as an over-stop guard (pick: yes, 2 tasks)?

## Falsifier

- **Routing hypothesis fails:** on ≥2 of 3 fixtures, C vs A paired CI on `steps_to_target` includes 0 or favours A at 5 runs; or `block+rows` is not lower than `block`. Then rows flip to pointer-only (C-19) and the cost claim stays unproven. Measure: cost of change.
- **Baseline adds nothing to existing docs:** FX1 `as-is` ≈ `baseline` on every G2 metric. Then setup for repos with docs narrows to adoption only. Measure: cost of change.
- **Cheaper but worse:** `functional_pass` drops >1 task or `insecure` rises in arm C. Constraint broken; the baseline loses, whatever the token gain. Measure: delivery quality.
- **Lifetime claim fails:** second change shows no lower B-steps or `input_equiv` in C. Measure: cost of change (rework).
- **Eval set too weak:** A/A gap ≥ the 20% gate at 5 runs, or G4 precision unmeasurable after dropping disagreements (<5 diffs per class). Then add tasks or diffs before reading any gate.
