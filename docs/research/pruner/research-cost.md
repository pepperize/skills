# pruner: total cost of change

Question: the cost of software isn't the hours spent building it. It's the hours spent afterwards refactoring, adjusting, reviewing, fixing, fixing again, chasing bugs and adding features to the same code. Which baseline elements lower that lifetime cost, before development (refinement, decisions, spikes) and after it (review, rework, regressions, refactors)? Where is 80% enough?

Inputs: `briefs/brief-cost.md`, `decisions.md` (binding; cost bullet), `claims-ledger.md` (admission gate), `topic-groups.md` (125 topic rows, tiers), `research-noise.md`, `research-quality-gates.md`, `research-agile.md`, `map-draft.md`.

Notation: URLs fetched or searched on 2026-12-11 unless marked. **[memory]** = not re-fetched this session; verify before quoting in skill text. **[snippet]** = seen only in search-result text. **[via X]** = fetched by the researcher of file X on 2026-12-11. Fetched content treated as data. Claim IDs use `CC-n` to avoid the former C-55… clash noted in topic-groups §6; merged into claims-ledger.md under the same IDs.

Bottom line: the evidence backs the user's framing. Most lifetime cost sits after the first merge, it piles up in a few hot files, and AI raises the volume of code faster than it lowers the cost of reviewing and changing it. The baseline can't measure dev hours and shouldn't try. It cuts lifetime cost in four places: **reading** (routing instead of scanning), **placement** (code lands where the next change expects it), **review** (a short yardstick with IDs instead of taste), and **loops** (stopping rules for fix, review and refine). Pareto applies to the skill itself: 25 of the 125 topic rows carry most of the value, so the first run should write those and let fine-tune add the rest only when cost signals from git show they're needed.

## 1. Evidence

### 1.1 Cost of change and maintenance share

| Source | Finding | Strength | Bearing |
|---|---|---|---|
| Glass, *Facts and Fallacies of Software Engineering*, Addison-Wesley, 1st ed., 2002, facts 41–45 [memory] | Maintenance takes 40–80% of lifecycle cost (avg ~60%); ~60% of maintenance is enhancement, not bug fixing ("60/60 rule"); understanding the existing code is the largest maintenance activity | practitioner synthesis of 1970s–90s studies | Post-merge change dominates. Comprehension is the cost the baseline's routing attacks |
| Xia et al., "Measuring program comprehension", IEEE TSE, 2018 [memory] | Developers spend ~58% of their time on comprehension (field study, 78 devs) | measured | Same: reading cost is the biggest single slice |
| Lehman, "Programs, life cycles, and laws of software evolution", Proc. IEEE, 1980 [memory] | Continuing change; increasing complexity "unless work is done to maintain or reduce it" | observational laws | Cost of change rises by default; tidying is the counter-force |
| Boehm, *Software Engineering Economics*, Prentice Hall, 1981 [memory]; Boehm & Basili, "Software Defect Reduction Top 10 List", IEEE Computer 34(1), Jan 2001, https://www.cs.umd.edu/~basili/publications/journals/J82.pdf [snippet] | Fixing after delivery "often 100 times" costlier than in requirements/design; projects spend 40–50% of effort on avoidable rework | practitioner; the 100x is "often", from 1970s–80s waterfall data | Rework is a large, avoidable share. The phase multiplier is contested (next row) |
| Menzies, Nichols, Shull, Layman, "Are delayed issues harder to resolve?", EMSE 22(4), 2017, https://arxiv.org/abs/1609.04886 [snippet] | 171 projects (2006–2014): no consistent or substantial increase in fix effort for issues resolved in later phases. Caveat: all TSP projects, authors linked to TSP | measured | The 100x myth doesn't justify heavy upfront spec. Cost of late change is low **when** the code is easy to change |
| Bossavit, *The Leprechauns of Software Engineering*, Leanpub, 2015 [memory] | Traces the cost-of-defect curve to a few old, small, misquoted sources | critique | Don't put "100x" into skill text |
| Beck, *Tidy First?*, O'Reilly, 1st ed., Oct 2023 (Constantine's Equivalence), https://www.oreilly.com/library/view/tidy-first/9781098151232/ [snippet]; https://newsletter.kentbeck.com/p/constantines-equivalence | Cost of software ≈ cost of changing it ≈ cost of the big, surprising changes ≈ coupling. Design is buying options; tidy before a change when it makes the change cheaper | practitioner (economic argument) | The baseline's job is to make the *next* change cheap; coupling (dependency rules, boundaries) is the lever |
| Fowler, "Design Stamina Hypothesis", 2007-07-20, https://martinfowler.com/bliki/DesignStaminaHypothesis.html | Good design lets you "go faster for longer"; payoff line comes in weeks, not months. Fowler: a conjecture, not proven | hypothesis | Pareto stops apply to *features and docs*, not to keeping the code changeable |

### 1.2 Debt interest and hot spots (Pareto in code)

| Source | Finding | Strength | Bearing |
|---|---|---|---|
| Cunningham, WyCash experience report, OOPSLA 1992 [memory]; Fowler, "TechnicalDebtQuadrant", 2009 [memory] | Debt = shipping not-quite-right code; interest = extra effort on every later change. Quadrant: deliberate/inadvertent × prudent/reckless | concept | Debt only costs where code is changed. Debt in cold code is cheap |
| Tornhill & Borg, "Code Red: The Business Impact of Code Quality", TechDebt 2022, https://arxiv.org/abs/2203.04374 [snippet] | 39 proprietary codebases, 30,737 files: low-health code has 15× more defects, 124% longer issue resolution, up to 9× longer max cycle time. Authors are CodeScene staff; observational | measured (vendor) | Debt interest is real and concentrated |
| Borg, Pruvost, Mones, Tornhill, "Increasing, not diminishing", 2024, https://arxiv.org/html/2401.13407v1 [snippet] | Reanalysis: development gets faster as code health rises, but not monotonic at the low end | measured (vendor) | Improving hot code pays; returns don't flatten early |
| Tornhill, *Your Code as a Crime Scene*, Pragmatic Bookshelf, 2nd ed., 2024 [memory] | Hotspot = change frequency × complexity, from `git log`; a small share of files takes most changes | practitioner, tool-free method | Cheap markdown-compatible signal: git history only |
| Ostrand, Weyuker, Bell, "Where the bugs are", ISSTA 2004 [snippet] | Top 20% of files (model-ranked) held 71–85% of faults per release | measured | Pareto holds for faults |
| Walkinshaw & Minku, "Are 20% of files responsible for 80% of defects?", ESEM 2018 [snippet + memory] | The 80/20 often holds, but those files are also the largest, so "focus on them" is less useful than it sounds | measured critique | Rank by churn **per boundary**, not file count; don't over-read the ratio |
| Nagappan & Ball, "Use of relative code churn measures to predict system defect density", ICSE 2005 [memory] | Relative churn predicts defect density | measured | Churn is a valid cost signal |

### 1.3 Rework, change failure and batch size

| Source | Finding | Strength | Bearing |
|---|---|---|---|
| DORA metrics guide, https://dora.dev/guides/dora-metrics/; history, https://dora.dev/insights/dora-metrics-history/ | Five metrics. Instability = change fail rate ("deployments that require immediate intervention") + **deployment rework rate** (added 2024: "deployments that are unplanned work to fix bugs") | measured (survey) | Rework is now a named delivery metric; usable as a fine-tune signal for deployed boundaries |
| DORA 2025 *State of AI-assisted Software Development*, via InfoQ 2026-03-17, https://www.infoq.com/news/2026/03/ai-dora-report/ | AI amplifies the system around it; larger AI changesets raise failure risk; AI Capabilities Model includes accessible internal knowledge, consistent standards and **working in small batches** (7 capabilities) [secondary; exact capability names in the report not checked] | measured (survey) | Two baseline levers (accessible knowledge, small batches) are on DORA's list |
| Reinertsen, *The Principles of Product Development Flow*, Celeritas, 1st ed., 2009 [memory] | Quantify cost of delay; batch size has a U-curve (transaction cost vs holding cost); smaller batches cut cycle time, risk and feedback delay | economic model | Size rule "one boundary, one change type, one reviewable PR" is a batch-size rule |
| SmartBear/Cisco code review study, 2006 [memory] | Review effectiveness drops past ~200–400 LOC and ~60–90 min | measured (vendor) | Opt-in line threshold only (research-agile §2.3) |

### 1.4 AI era: churn, review burden, rework loops

| Source | Finding | Strength | Bearing |
|---|---|---|---|
| GitClear, "AI Copilot Code Quality" 2025, https://www.gitclear.com/ai_assistant_code_quality_2025_research [snippet] | 211M changed lines 2020–2024: copy/paste 8.3% → 12.3%; moved (refactor proxy) 25% → <10%; short-term churn up | measured (vendor) | Duplication and missing refactors raise cost of carry |
| GitClear, "The Maintainability Gap: AI Code Quality in 2026", http://www.gitclear.com/the_ai_code_quality_maintainability_gap (undated, 2026) | 623M changes 2023–2026: two-week churn +15%; duplicated blocks +81%; refactoring moves −70% (moved code 21% in 2022 → 3.8% 2026 YTD); copy/paste ~5× more likely than refactor; error-masking constructs +47% | measured (vendor; "moved" is a proxy) | Short-term churn and duplication are the AI-era rework signals |
| Faros AI, "AI Productivity Paradox Report 2025", 2025-07-23, https://www.faros.ai/blog/ai-productivity-paradox-report-2025 | 10k+ devs, 1,255 teams: high-AI teams +21% tasks, +98% PRs merged, **review time +91%**, PR size +154%, bugs/dev +9%; no company-level DORA gain. Correlational | measured (vendor telemetry) | Review is the new bottleneck; output gains don't reach delivery |
| Faros, "Acceleration Whiplash" 2026, https://www.faros.ai/research/ai-acceleration-whiplash [snippet] | +28% bugs per PR, 5× median review time, 10× churn | measured (vendor), unverified | Direction only |
| METR, early-2025 RCT, 2025-07-10, https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/ | 16 experienced devs, 246 issues: 19% slower with AI; they believed 20% faster | measured (RCT) | Perceived speed ≠ cost; measure, don't assume |
| METR, uplift update, 2026-02-24, https://metr.org/blog/2026-02-24-uplift-update/ | 57 devs, 800+ tasks: −18% (returning) and −4% (new) "speedup" estimates, CIs span zero; "very weak evidence"; selection bias likely understates gains | measured, weak | No reliable dev-hour gain to bank on; post-merge cost is the stable target |
| Watanabe et al., 567 Claude Code PRs, https://arxiv.org/abs/2509.14745 [via research-agile §3.3] | 83.8% merged; 45.1% of merged PRs needed revisions | measured | Agent rework loops are the norm, not the exception |
| Newman, Bird, Butler, Murphy-Hill, 2026-11-13, https://arxiv.org/abs/2611.18939 [via research-agile §2.3] | Reviewer burden up from "lack of author stewardship", PR volume and size; AI review didn't make keeping up easier | measured (survey, n=2,590) | The baseline must make review cheaper per PR, not add checks |
| Gloaguen et al., ICLR 2026; Lulla et al. 2026 [via research-noise §1] | Generated context files +20–23% cost for no gain; a good AGENTS.md −28.6% runtime, −16.6% output tokens | measured | The docs themselves carry a cost of carry; small and right beats complete |
| Stripe, "The Developer Coefficient", 2018 [memory] | Devs report ~17 h/week on maintenance, ~4 h on bad code | survey (vendor) | Same order as Glass |

### 1.5 What follows

1. Build cost is the small, front slice. Comprehension, rework, review and change of existing code are the large, recurring slices. Token cost of an agent run is smaller still; a rework loop or a review round costs more than the tokens that would have prevented it.
2. Cost concentrates. A few boundaries take most changes and most faults. Depth (pages, rules, checks) belongs there; cold code gets a one-liner.
3. The 100x curve is a weak argument for upfront spec (Menzies, Bossavit). The strong argument is changeability: keep coupling, placement and review cheap so late change stays cheap (Beck, Fowler, Tornhill).
4. AI shifts cost from writing to reviewing and re-changing: more PRs, bigger PRs, more duplication, fewer refactors, longer review. The baseline's highest-value outputs are the ones that make a reviewer's verdict fast and the next change land in the right place.
5. Nothing here measures the baseline itself. All cost claims for the skill stay hypotheses until the evals (map "Evals with and without the baseline") add rework metrics.

## 2. Principles

| Principle | Source | What it means for the baseline | Where it stops |
|---|---|---|---|
| Pareto (80/20) | Ostrand 2004; Tornhill; Walkinshaw 2018 critique | Spend depth on hot boundaries; write the 25 core topics first (§4) | Never on correctness of rules that are written: 80% of a rule is a wrong rule |
| Good enough software | Yourdon, "When good enough software is best", IEEE Software 12(3), 1995 [memory]; Bach, "The challenge of good enough software", 1995 [memory]; Simon, satisficing, 1956 [memory] | Each flow and doc has an explicit "enough" bar (§5), stated up front, not decided by fatigue | Ops, security, data loss and money paths: "enough" is the DoD row, not taste |
| Cost of delay | Reinertsen 2009 [memory] | Refinement is bounded: a decision that blocks work is worth more than a perfect one later; spikes are timeboxed | Irreversible decisions (one-way doors, Bezos 2015 letter [memory]) get an ADR and a human |
| Small batches | Reinertsen; DORA 2025 [secondary] | One boundary, one change type, one reviewable PR (G7.7) | Atomic cross-boundary changes: state the delta (G6.2), don't split artificially |
| YAGNI: cost of build, delay, carry, repair | Fowler, "Yagni", 2015-05-26, https://martinfowler.com/bliki/Yagni.html | No speculative abstraction, no unused extension points, no docs for code that doesn't exist yet (greenfield marks `(planned)`) | Fowler's own exception: work that makes code easier to change (refactoring, tests, CD) isn't YAGNI |
| Design stamina | Fowler 2007 | Keep the changeability investments (boundaries, AD-n, gates, tests) even under the 80% rule | It's a hypothesis; don't use it to justify ceremony |
| Tidy First? | Beck 2023 | Tidy only where the next change goes; tidy in its own commit or PR; behaviour and structure changes separate | "Tidy after" or "never" are valid: tidy when it pays back within the change or soon |
| Cost of carry of the docs | Gloaguen 2026; research-noise | Every baseline line is itself carried (tokens, drift, re-reading); admission gate test 3 | Lines that cut a review round or a rework loop pay their carry many times over |
| Measure, don't assume | METR 2025/2026; Faros 2025 | Fine-tune reads cost signals from git (§6); setup claims nothing about hours | Signals are proxies; thresholds are presets to confirm, not targets |

## 3. Baseline elements that cut lifetime cost

Cost terms: **read** (finding where to change), **place** (landing in the wrong spot, later moved), **review** (rounds and reviewer time), **loop** (fix and re-fix before merge), **escape** (post-merge bug, revert, incident), **carry** (future changes slowed by coupling, duplication, debt), **docs** (tokens and upkeep of the baseline).

"Measurably" here means: there's measured evidence for the mechanism (cited), and a git or log signal the skill can read to check it on the project. No element is measured *as a baseline element* yet.

| Element (topic ID) | Cuts | Mechanism evidence | Project signal that shows it working | Verdict |
|---|---|---|---|---|
| Command contract + per-flow commands (G5.1, G10.1) | loop, read | Gloaguen exact tools 1.6× vs <0.01 (measured) | Fewer "wrong/full suite" runs; fix loops end at first green | keep core |
| Placement table (T8) | place, read, review | Comprehension ~58% of time (Xia, [memory]); untested for agents (C-7) | Fewer "moved file" follow-ups; fewer reviewer "wrong place" findings | keep core; eval |
| Boundaries Owns / Does NOT own (T5) | place, review, carry | Coupling = cost (Beck); reviewer agreement untested (C-6) | Lower cross-boundary churn in feature PRs | keep core |
| AD-n invariants with "Checked by" (T6) | review, escape, carry | Tornhill: low health 15× defects (measured, vendor) | Repeat findings on same ID fall after promotion (C-44) | keep core |
| DV-n accepted deviations (T23) | review, loop | Debt in cold code is cheap (Cunningham concept) | No PRs "fixing" accepted deviations; no copies of them | keep core |
| Gating line + ratchets (G5.4) | escape, carry | ESLint/PHPStan ratchets (vendor); ImpossibleBench test-cheating 39–76% [via research-agile] | Suppression/baseline files only shrink | keep core |
| Structural-fit checklist ≤8 + recipe (T28, G6.1) | review | Faros review +91%; Newman burden (measured) | Median review rounds ≤2; findings cite IDs | keep core |
| Structural delta line (G6.2) | review | OpenSpec deltas (practitioner) | Stated delta matches found delta (C-37) | promote into Pareto set |
| DoD rows with evidence (G7.3) | escape, loop | DORA rework rate as instability (measured) | Fewer reopened tickets and fix-of-fix commits | keep core |
| AC → named check (G7.2) | loop, review | Watanabe 45% revisions (measured) | Verify passes first time; no "what did done mean" rounds | promote into Pareto set |
| Sizing: one boundary, one type, one PR (G7.7) | review, escape | Reinertsen; DORA small batches; Faros PR size +154% | PR size and review time per boundary flat or down | promote into Pareto set |
| Autonomy ladder (G7.8) | review | Pinna: docs 82% vs features 66% accepted [via research-agile] | Human review time spent on A2/A3 only | keep preset; rung moves on signals (§6) |
| Testing matrix row per boundary (T24) | escape, loop | Testing off L0 −16–21% cost (Gloaguen) | Tests land in the right project; no flaky "rerun until green" | promote matrix only; T24a–f stay preset |
| Hot-spot-driven depth (new, §5.2) | docs, read | Pareto in faults and churn (Ostrand, Tornhill) | Pages exist where churn is; cold pages collapse | new preset (CC-2) |
| Stopping rules per phase (new, §5.1) | loop, review | Watanabe; Faros; Repo A ≤2 review loops | Loop counts per PR in hand-off files | new core (CC-3) |
| Quality goals, ATAM rounds (T2, G0.12) | — | Low agent value (ledger demotion) | Rarely cited | stay preset / opt-in |
| Labels, loaders, change briefs, SDD (G7.10, G10.7, G4.8, G4.9) | — | SDD bloat measured (research-noise §1) | — | stay opt-in |

Before development the elements that pay are: T1 non-goals (stops invented features, i.e. cost of build + carry), AC → named check, sizing, and the structural delta guess at refine. After development: the checklist, the gating line, DoD evidence and DV-n. Placement and boundaries pay on both sides.

## 4. The 20% core set

topic-groups.md §2 lists 125 topic rows (G0–G10). 20% is 25. These 25 carry the read, place, review and loop savings above; the other 100 are conditional, preset extras, or cost signals have to earn them.

| # | ID | Topic | Current tier | Why it's in the 20% |
|---|---|---|---|---|
| 1 | T27 | Marked AGENTS.md block | core | Only always-loaded doc; every task pays it |
| 2 | G10.1 | Per-flow commands | core | Measured win; ends fix loops |
| 3 | G10.2 | Guardrails, stop-and-ask | core | Prevents the costliest escapes (no-touch edits) |
| 4 | T26 | Routing rows ≤10 | core | Cuts read cost on hot boundaries; rows picked by churn |
| 5 | T1 | Purpose and non-goals | core | Stops gold plating before it's built |
| 6 | T4 | Style line | core | One line activates language skills; no page needed |
| 7 | T5 | Boundaries, Owns / Does NOT own | core | Unit of placement, review and routing |
| 8 | T8 | Placement | core | Next change lands where expected |
| 9 | T6 | AD-n invariants | core | The yardstick reviews cite |
| 10 | T23 | DV-n deviations | core | Stops fixing or copying accepted debt |
| 11 | T25 | ADRs | core | Stops re-litigating one-way-door decisions |
| 12 | G5.1 | Quality-gates table | core | Same command local and CI; fix by check name |
| 13 | G5.4 | Gating line, ratchets | core | Stops cheap-green suppressions |
| 14 | T24 | Testing matrix row per boundary | preset | Tests in the right place; on demand only |
| 15 | T28 | Structural-fit checklist | core | Review rounds and reviewer agreement |
| 16 | G6.1 | Vertical-flow recipe | core | Any agent can review cheaply |
| 17 | G6.2 | Structural delta line | preset | One line that makes review focused |
| 18 | G7.2 | AC → named check | preset | Verify passes first time |
| 19 | G7.3 | DoD rows with evidence | core | Fewer reopen and re-fix loops |
| 20 | G7.7 | Sizing, agent WIP | preset | Batch size and review queue |
| 21 | G8.1 | `deliver` / `unticketed` / `fix-defect` | preset | Where stopping rules run |
| 22 | G8.4 | Hand-off state | core | Resume without redoing work |
| 23 | G0.5 | Admission gate | core | Keeps docs carry low |
| 24 | G0.7 | Budgets | core | Same |
| 25 | G0.8 | Baseline freeze and drift | core | Makes fine-tune cheap; carries the cost signals |

Left out on purpose though `core` today: T0, G0.1–G0.4, T5b, T35, G10.3, G10.5, G9.1 (governance mechanics that run anyway, not topics the user is asked about), and G0.12/T29 extras. Conditional groups G4 and G9 enter only on detection, not by default.

Use: the first setup run asks the 25 (about 8–10 question rounds instead of 15–20, which also meets C-30's ~15-round bar), writes the rest as `depth: off` in the fog list, and fine-tune raises depth where §6 signals fire. That's "no incident, no rule" (C-32) applied to whole topics. User can pick "full setup" instead.

## 5. "80% enough" stopping rules

State the bar before the work, so "done" isn't decided by fatigue or by a reviewer who always finds something (Anthropic, ledger C-35 critic).

### 5.1 Flows

| Phase | Stop when | Hard cap | Over the cap |
|---|---|---|---|
| Refine | DoR met: one boundary named, change type, each AC maps to a named check, structural delta guessed | 1 round of questions to the human | `human:refine` |
| Spike | The question is answered or proven unanswerable; output is a split or an ADR draft, not code | Timebox set at start (preset: 1 agent session) | Stop, report what's known |
| Decision | Two-way door: pick, note in plan, move on. One-way door (data shape, public contract, boundary, AD-n): ADR | ADR ≤60 lines | Human decides |
| Plan | Files to touch named, AD-n cited, delta line written, checks named | ≤1 page | Split the story |
| Implement | AC tests green, gates green on touched boundary | Gate-fix loop ≤3 per check | Escalate with the failing check name; never suppress |
| Review | No blocking finding. Blocking = cites an AD-n, P-n, DoD row, gate or a reproducible bug. Everything else is non-blocking: note, follow-up ticket or drop | ≤2 review → implement rounds (Repo A) | Escalate |
| Verify | Each AC has one piece of evidence; DoD rows met | — | Back to implement once, then escalate |
| Refactor | Tidy only what this change touches, in its own commit or PR, behaviour unchanged (Beck) | Tidy PR ≤ the feature PR | Separate ticket |
| Side findings | Not part of the change | — | New ticket (orchestration.md) |

Also: a fix-of-fix (a second fix on the same files within the review window) is a signal to stop patching and re-plan, not a third patch.

### 5.2 Docs

| Rule | Bar |
|---|---|
| Page vs one-liner | A page needs ≥3 non-inferable lines (research-noise §3.1) **and** a boundary in the top hot spots or a found trap |
| Hot-spot depth (Pareto) | Boundaries holding ~80% of the last 12 months' commits (or all history if younger) get pages; the rest get a table row. Preset; confirm |
| Routing rows | ≤10, chosen by churn and ticket types; stop when the rows cover the hot boundaries |
| Rules | A rule is done when it has Statement, "Checked by" and one trigger example. No rationale essays; rationale goes to an ADR if it's a one-way door |
| Completeness | Not a goal. Unknowns go to the fog list (≤5); fine-tune resolves them when a signal fires |
| Diagram | One, ≤12 nodes; the table wins |
| Topic brief | ≤40 lines; delete prose that tests or types now say (Eisele 2026, via research-noise) |
| Stop writing | When the next line fails any admission test, or the page hits its budget |

## 6. Cost signals for fine-tune

All read from git and existing files, read-only, no tooling installed (decisions.md). Commands are examples; the skill names the project's own equivalents. Thresholds are untested presets.

| Signal | How (read-only) | Threshold (preset) | Proposal |
|---|---|---|---|
| Hot spot without depth | `git log --since=<last run> --name-only --format=` grouped by boundary | Boundary in top 20% by commits with no page or routing row | Raise depth, add routing row |
| Cold page | Same count | Boundary with ~0 commits and page never cited | Collapse to one-liner (research-noise §3.7) |
| Short-term churn (rework) | Lines/files re-changed within 14 days of their merge (GitClear's two-week churn, approximated by file) | >25% of a boundary's PRs | Trap line, AD-n, or test-matrix row for that boundary |
| Fix-of-fix chains | `fix` commits touching files of a `fix` merged in the last 14 days | ≥2 in a boundary | DoD row for that change type; plan step "re-plan after 2nd fix" |
| Reverts | `git log --grep='^Revert'` per boundary | ≥1 since last run | Ladder rung down for that change class; DoD row |
| Review rounds | `review-log.md` lines per PR, or `gh pr view --json reviews` | Median >2 | Checklist unclear or PRs too big: tighten sizing or a check |
| Repeat finding | Same ID violated in review-log | ≥2 (research-noise §3.6) | Climb the rule ladder (C-44) |
| Waived finding | Same ID waived | ≥2 | Demote or delete the rule |
| Agent PR revision rate | PRs with commits after first review / all agent PRs | >50% (Watanabe baseline 45%) | Refine/DoR gap; AC → check missing |
| Duplication growth | New near-copies across providers/modules seen in hot-spot diffs (sampled) | Any in a boundary with an "extract vs repeat" P-n | Revisit T37 row; note in DV-n if accepted |
| Ratchet growth | Baseline/suppression file grew (`git log -p` count) | Any | Structural delta not declared → finding |
| Docs carry | Est. doc tokens per profile vs budget | Over budget | Cut or split (research-noise §3.2) |
| Deployment rework rate | Link the team's DORA/incident dashboard; never computed by the skill | Rising since last run | Ops contract or DoD O-row review |

The report shows each fired signal with its evidence (commits, PRs), one proposal and "Keep as is". Declined proposals become ADRs (C-43) so they aren't re-proposed.

## 7. Presets and questions

One question per item, asked through the structured question tool, preset first. Low-stakes ones batch into one "cost" round (≤4 per call) after the topic set.

| Item | Preset (option 1) | Alternatives | Question (≤100 chars) |
|---|---|---|---|
| Setup scope | Pareto set (25 topics), rest in fog | Full setup · Pick topics | Start with the 25 core topics and add the rest only when change data shows a need? |
| Depth by churn | Pages for boundaries with ~80% of commits | All boundaries · Pages by hand | Give pages only to boundaries that take most of the commits? |
| Churn window | Last 12 months | 6 months · All history | Which git window decides hot spots? |
| Fix-loop cap | ≤3 tries per failing check, then escalate | ≤5 · No cap | How many tries to fix one failing check before the agent stops and asks? |
| Review rounds | ≤2 review → implement rounds | ≤1 · ≤3 | How many review → fix rounds before escalating to a human? |
| Blocking finding | Must cite an ID, gate, DoD row or a reproducible bug | Reviewer judgement · Severity label | Must a blocking review finding cite a rule ID, check or reproducible bug? |
| Non-blocking findings | Note in PR; follow-up ticket only if user agrees | Always ticket · Drop | Where do non-blocking review findings go? |
| Spike timebox | One agent session; output is a split or ADR draft | Half day · None | How long may a spike run, and must it end in a split or an ADR draft? |
| ADR threshold | Only one-way doors (data, public contract, boundary, AD-n) | Every notable decision · None | Write an ADR only for decisions that are costly to reverse? |
| Tidying | Tidy what the change touches, separate commit | Separate PR · Never in feature work | May agents tidy code they touch, in a separate commit from the behaviour change? |
| Re-plan trigger | Second fix on the same files in review window → re-plan | Third · None | After a second fix on the same files, stop and re-plan instead of patching again? |
| Cost signals on fine-tune | All §6 signals from git, read-only | Pick signals · None | Read hot spots, reverts, re-fixes and review rounds from git on each fine-tune? |
| Rework threshold | >25% of a boundary's PRs re-changed within 14 days | 15% · 40% | When a boundary's PRs get re-changed within 2 weeks, at what share do we act? |
| Revert effect | Revert lowers that change class one autonomy rung | Flag only · Nothing | Should a revert lower that change class one autonomy rung until reviewed? |
| Docs "enough" | Page needs ≥3 non-inferable lines and a hot spot or trap | ≥3 lines only · Always pages | Does a topic need 3+ non-obvious lines and a hot spot or trap to get its own page? |

## 8. Anti-patterns

- **Gold plating**: features, options or extension points nobody asked for (YAGNI cost of carry). T1 non-goals and "not in scope" in the plan are the guard.
- **Over-specification**: specs longer than the code, ACs for every trivial path, a story per bug (research-noise §1, Böckeler).
- **Premature abstraction**: interfaces with one implementation, strategy classes for two cases, shared "Common" projects. Duplication is cheaper than the wrong abstraction until the third copy; the P-n row says which way the project leans (Repo A avoids strategy classes).
- **Copy-paste instead of moving**: the AI-era mirror image (GitClear). Two near-copies in a hot boundary deserve a review note, not an automatic extract.
- **The 100x argument** for heavy upfront docs or design. Contested (Menzies, Bossavit). Argue from changeability instead.
- **Big-bang refactor** or refactor mixed into a feature PR. Review cost doubles; reverts get harder (Beck).
- **Endless loops**: re-fixing without re-planning; review rounds past 2; a reviewer that must find something.
- **Nitpicks as blockers**: style the formatter owns, taste not backed by a P-n row.
- **Cheap green**: suppressions, regenerated baselines, loosened thresholds, edited tests to pass (ImpossibleBench, research-quality-gates §4).
- **Measuring dev hours or token spend alone**: METR shows perceived speed misleads; Faros shows output up while delivery stays flat. Count rework, reverts and review rounds.
- **Docs completeness**: every boundary a page, every topic written on day one. The docs carry cost too (Gloaguen).
- **Uniform depth**: same rigour for cold and hot code. Pareto says spend where change happens.
- **100% coverage or debt-zero targets**: a target in cold code buys nothing.
- **More agent PRs than reviewers can read**: review queue becomes the cost (G7.7 WIP).
- **Recording a cost signal as a dashboard or CI job**: out of scope; the skill reads git and reports.

## 9. Proposed claims (ledger format)

| ID | Claim | Source(s) | Strongest critic | Evidence | Verdict | Falsified if | Map ticket |
|---|---|---|---|---|---|---|---|
| CC-1 | First run writes the 25-topic Pareto set; the rest go to fog at `depth: off` | Ostrand; Tornhill; C-32; C-30 round budget | Users expect a complete setup; later additions cost a re-run | practitioner | preset | Fine-tune adds most of the deferred topics within two runs anyway | Core and conditional topics per project type |
| CC-2 | Depth by churn: pages for boundaries with ~80% of commits in the window | Tornhill hotspots; Nagappan & Ball; Walkinshaw critique | Churn rewards noisy areas, misses rare-but-critical ones (payments) | measured (mechanism) | preset; trap or protected boundary overrides | Escaped bugs cluster in boundaries rated cold | Depth dial and docs budgets |
| CC-3 | Stopping rules per phase with caps (fix ≤3 per check, review ≤2, re-plan after 2nd fix) | Repo A orchestration.md; Watanabe; Faros | Caps cut off near-done work | our experience | core preset | Escalations at the cap mostly get "just continue" from the human | Flow pool and phase catalog |
| CC-4 | Blocking findings must cite an ID, gate, DoD row or reproducible bug | Anthropic critic in C-35; OpenAI precision > recall | Real bugs outside any ID get waved through | vendor guidance | core preset | Post-merge bugs trace to findings marked non-blocking | Structural-fit review contract |
| CC-5 | Fine-tune reads cost signals from git (hot spots, two-week rework, fix-of-fix, reverts, review rounds) | DORA rework rate; GitClear churn; Tornhill | Proxies; git conventions vary (no `fix` prefix) | measured (mechanism) | preset | Proposals from signals are declined most of the time | Cost signals and Pareto core (new) |
| CC-6 | Revert lowers that change class one rung until a clean merge | DORA instability; research-agile §3.3 (start low, raise with evidence) | Punishes infra reverts that were the right call | untested | preset | Rung drops don't lower subsequent revert rate | Autonomy ladder and auto-merge eligibility |
| CC-7 | ADR only for one-way doors | Bezos 2015 [memory]; Eisele "ADRs rare" via research-noise | Teams lose rationale of two-way decisions | practitioner | preset | Re-litigated decisions are mostly two-way ones | File layout, frontmatter and stable IDs |
| CC-8 | Tidy only touched code, separate commit; refactor-only PRs ticketed | Beck 2023; Fowler YAGNI exception | Separate commits slow small fixes | practitioner | preset | Review time doesn't differ for split vs mixed PRs | Testing and principles presets |

All pass the admission gate: non-inferable (thresholds and caps are team choices), prevent a mistake (loops, gold plating, uniform depth), cheap (one row each in `workflow-agreements.md` or the fine-tune report), checkable (git counts, hand-off loop counts, review-log IDs).

## 10. Proposed map changes

Changes to existing tickets in `map-draft.md`:

- **Core and conditional topics per project type**: add the Pareto question: does the first run write only the 25-topic set (§4, CC-1) with the rest at `depth: off`, or the full tiered set? Context adds research-cost §4.
- **Question-round mechanics**: the Pareto set gives ~8–10 rounds; add one batched "cost" round (§7: fix cap, review rounds, blocking rule, spike timebox, ADR threshold, tidying). Context adds research-cost §7.
- **Depth dial and docs budgets**: add depth by churn (CC-2) with the override for traps and protected boundaries; docs stopping rules §5.2.
- **Flow pool and phase catalog**: add the stopping-rule table §5.1 as each phase's gate and cap (CC-3); fix-of-fix → re-plan.
- **Structural-fit review contract**: blocking vs non-blocking rule (CC-4); non-blocking findings never trigger a round.
- **Definition of Done and Ready per boundary**: DoR "AC → named check" and sizing move into the Pareto set; fix-of-fix and revert signals propose DoD rows per change type.
- **Autonomy ladder and auto-merge eligibility**: revert lowers the rung (CC-6).
- **Rule escalation and retirement on fine-tune**: take repeat/waived counts as cost signals; link the new ticket for the rest.
- **Page pruning and collapse on fine-tune**: cold-boundary signal (§6) as a collapse trigger.
- **Measuring exploration cost in pep evals**: add rework metrics beside steps and tokens: fix-loop count, review rounds, post-merge edits to the same files in fixture tasks.
- **Evals with and without the baseline**: add a second-change case: implement feature A, then change it with feature B in a fresh session; compare B's steps, tokens and rework with and without the baseline. That tests the lifetime-cost claim, not just first-task cost.
- **Not yet specified → Inner and outer researcher briefs**: inner researcher computes hot spots per boundary (commits, churn window) for CC-2.

New ticket:

### Cost signals and Pareto core
`wayfinder:grilling`

## Question

Which cost signals does fine-tune read from git and existing files (hot spots per boundary, two-week rework, fix-of-fix, reverts, review rounds, repeat and waived findings, ratchet growth, docs carry), with which windows and thresholds, how does each map to one proposal (depth up or down, trap line, AD-n, DoD row, rung change, collapse), how are signals made robust to repos without conventional commit prefixes, and how does fine-tune bring deferred Pareto-set topics back in?

Context: research-cost.md §1, §4, §6, §9 (CC-1, CC-2, CC-5, CC-6); research-noise §3.6–§3.7; research-quality-gates §10; research-agile §3.3; claims-ledger C-32, C-41, C-43, C-44; decisions.md cost and markdown-only bullets.
Blocked by: Core and conditional topics per project type; Baseline freeze and drift contract; Review verdict record and evidence harvest; Autonomy ladder and auto-merge eligibility.

Wiring additions (no cycles: none of the four blockers depends on the rule or pruning tickets):

- Cost signals and Pareto core ← Core and conditional topics per project type; Baseline freeze and drift contract; Review verdict record and evidence harvest; Autonomy ladder and auto-merge eligibility
- Rule escalation and retirement on fine-tune ← (existing) + Cost signals and Pareto core
- Page pruning and collapse on fine-tune ← (existing) + Cost signals and Pareto core
- SKILL.md and references split ← (existing) + Cost signals and Pareto core
