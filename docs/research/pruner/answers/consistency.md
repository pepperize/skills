# Consistency pass

Status: proposed, not decided · 2026-12-11. Merges six group checks and one shared-names sweep over the 48 answers. decisions.md stays binding; nothing here overrides it.

## Shared names

One pick per name. Rows marked † differ from the sweep's pick because a group resolution beat it (see Contradictions settled, rows 1–12).

| kind | pick | variants replaced |
|---|---|---|
| file | `<doc home>/catalog.md`, skill-owned whole file, rebuilt from frontmatter, no markers | `<!-- pruner:start catalog -->` block in `index.md` |
| file | no `review-log.md`; verdicts in commit trailers + PR-body block; mini-ATAM output in the fine-tune PR body | `<doc home>/review-log.md` |
| folder | `.agents/handoff/<id>/`, id = ticket KEY, else goal slug, else incident id; git-ignore `.agents/handoff/` | `.agents/handoff/<KEY>/`, `<slug>/`, `<handoff>/<incident-id>/` |
| file | `## Not yet documented` (≤5 lines) in the `catalog.md` footer, one link line in `index.md` | fog footer in `index.md` |
| file | ops contract in `operations.md`, one `## B-x` section, anchor `operations.md#b-x`; split to boundary `#operations` past 80 lines | `boundaries/<b>.md#operations` as home |
| budget | ops contract ≤12 lines per deployed boundary | ≤20 |
| budget † | `operations.md` ≤80 (split threshold) | ≤40 with split at 40 |
| label | ops tier `none \| release \| deployed`; table shows `deployed*`; contract Tier line `SLO-critical: yes\|no`; mobile/firmware rows from the type tag | `release + server`, `release + fleet`, `slo_critical` |
| label | boundaries table column `Ops tier`; `Ring/layer` added to file-layout's column list | `Ops` |
| label | team tiers `solo`, `one team`, `multi-team` | `enterprise` tier, `solo / one / multi` |
| budget | ≤8 routing rows incl. review row, block ≤13 lines, ≤1,600 bytes | ≤10 rows |
| marker | CLAUDE.md import block named `claude` | `agents-import` |
| marker | one `Run: dev · test · review · fix` line | four command lines |
| marker | no phase rows (pointer line names `flows.md`); one review row: ``Reviewing a change: apply `<doc home>/review.md`, read from the base branch.`` | `Starting a flow phase → flows.md`, `verify → …#definition-of-done`, `Reviewing a diff → review.md` |
| label † | 5 lanes `edit · pre-commit · pre-push · PR · main/nightly`; scope `changed \| affected \| whole`; command-contract's nine gates columns incl. `Gate` | 6 lanes with `main`; `full`; testing's column names |
| budget | `testing.md` ≤60, `principles.md` ≤60 | 80, 40 |
| budget | `review.md` ≤40, recipe ≤12 | ≤30, recipe ≤15 |
| budget | ship-and-observe evidence block: 6 lines | ≤10 |
| budget | questions per call = min(4, host cap), same in setup and fine-tune | fine-tune ≤3 |
| phase | question-round-mechanics' 10-round plan; round 9 = `Tuning`; every "round N" renumbered; greenfield keeps its own plan | core-topics round plan, "noise round" |
| frontmatter key | five keys in order `summary, read_when, applies_to, boundary, verified_against`; no `depth` (lives in `.pruner.yml`) | `depth` key |
| ID prefix | retired ID: row deleted; per-prefix counter in `.pruner.yml` `ids:`; never reused | `retired: ADR-nnnn` tombstone |
| label | `rules.md#deviations` | `rules.md#dv` |
| ID prefix | `ADR-NNNN` (e.g. `ADR-0001`) | `ADR-nnnn`, `ADR 0001` |
| ID prefix † | one `D-n` sequence for DoD rows, ops and security folded in; O1–O8 only as line labels inside the evidence block, never cited | separate `O-n` rows, `D-S1`–`D-S5` |
| ID prefix | `R-n` = DoR rows R1–R6 only; DoD base D1–D4; agent-access rules = "Agent access rule 1–5"; reader questions Q1–Q10 | R1–R8, D1–D5, R1–R5 access, R1–R10 reader |
| ID prefix | divergence signals `DIV1`–`DIV6`; secure-coding rows `SEC-row 1–7`; prune signals `PS1`–`PS10`; `S-n` claim IDs unchanged | `D1`–`D6`, `S1`–`S7`, `S1`–`S10` |
| label | `#definition-of-ready`, `#definition-of-done` | `#dor`, `#dod` |
| label † | fit verdict `fits \| deviation \| rule change`, same text in `review.md` and the `Fit:` trailer | `rule-change`, `needs rule change` |
| marker | `Mode: same-session \| fresh \| fan-out N + verifier`, first line of `review.md` and `verify.md` | `Reviewer: same-session`, "logged same-session" |
| trailer † | one key `Change: <type> <rung> (<facts>)`, in the trailer block and its PR-body copy | separate `Rung: A1 (…)` PR line |
| trailer | window start = `.pruner.yml` `run.read_at`; `Pruner-run:` trailer optional, counts only | last `Pruner-run:` commit as window |
| trailer | `Waives: <ID> (<reason>)`, one line per ID, any ID except AD-n | P-n only; any ID |
| label † | drift kinds: integrity, structure, references, gates, ops, cost, shape, divergence (after v1); then rule-escalation's Rules/Classes tables; flow rows are plain `references` rows | integrity, structure, cost, references, shape, … |
| frontmatter key | `declined: {what: "<action> <target>", on, why?}`, suppression key = action + target | `{what, on}`, `{action, target, signal, on}` |
| frontmatter key | provenance `how: detected \| bulk \| asked \| hand` + `pick: preset \| alt \| other`; M-C3 derived | `confirmed / edited / bulk` |
| mode | two modes `setup`, `fine-tune`; adopt = setup step; resume = run state (`run.phase` ≠ `done`) | Adopt mode, Resume mode |
| label | detection: `.pruner.yml` (phase → resume or fine-tune) → `pruner:start agents` block → `catalog.md` precedence line → foreign docs (setup + adopt) → none | catalog block signal |
| phase † | profile `Operate`; `observe` is a phase; `/observe <PR>` opt-in, offered (unchecked) at tier `deployed`; once on it is the preset entry point | `Observe` profile; observe on by default |
| label † | change types `docs-only`, `bugfix`, `dependency` (lockfile/patch and new as ladder sub-cases); hotfix = `bugfix` on the release-branch base, not a DoD type | `docs`, `fix-defect`, `hotfix` type |
| label | "rung" = A0–A3 only; `Checked by:` ∈ `<task> \| review#n \| host:<check> \| unchecked` | rule "rung 0/1/2", `review #n`, bare `review` |
| label | step slots `Load:`, `Run:`, `Cite:`, `Write:`, `Gate:` | 4-slot variants |
| label | eval arms `none`, `as-is` (FX1 only), `block`, `baseline` (+ ablations); fixtures FX1–FX3 per evals answer | A/B/C/D arms; OSS FX2 |
| label | human touches per change (M-C4) | human minutes per change |
| label | `area:<boundary>` (B-x slug) | `area:<boundary-ID>` |
| budget † | 12-month churn window for every ranking (depth, routing rows, import sampling) | 180 days |
| file † | create a 1-line `@AGENTS.md` CLAUDE.md when Claude Code is detected and none exists; never a new symlink | write nothing; symlink as option 2 |

## Contradictions settled

Rows 1–12 are between groups (or between a group and the sweep). Rows 13+ are the group-internal ones, kept short; full text is in each group check.

| topic | answers | resolution | why |
|---|---|---|---|
| 1. Fit verdict token | structural-fit (`rule change`), review-verdict (`rule-change`); sweep picked hyphen, review group picked space | `rule change`, also in the `Fit:` trailer | Owner ticket chose it from the ledger (C-35). Harvest matches the whole `^Fit: ` line, so a space parses fine. |
| 2. `Waives:` scope | one-rule-list, structural-fit (P-n only); review-verdict, rule-escalation (any ID); review group picked P-n only, sweep picked any-but-AD-n | any ID except AD-n | Keeps the invariant guard the review group wanted and the `Waives: review#n` path rule-escalation needs to count overturned checks. |
| 3. Rung record | autonomy-ladder, when-unticketed (`Rung:` line); review-verdict, fine-tune-signals (`Change:` trailer); sweep kept both | one `Change: <type> <rung> (<facts>)` line; `Rung:` dropped | One fact, one owner. Harvest already parses `Change:`; facts fit in the same line and stay visible in the PR-body copy. |
| 4. O-n rows | DoD answer (fold into D-n); freeze, file-layout, ship-and-observe, flow-pool (O-n); sweep kept O-n; review and flows groups folded | one D-n sequence; O1–O8 only as evidence-block line labels | DoD owner settled it; two groups agree; flows cite sections, not row IDs, so nothing breaks. |
| 5. `operations.md` budget | file-layout (40), operational-contract (split at 80); baseline group → 80, content group → 40 | ≤80, split past 80 | The rule both groups used elsewhere: the topic ticket owns its page's budget (same rule set testing.md to 60). |
| 6. Round numbers | core-topics plan used by content group (testing round 8, tuning round 10); QRM plan used by sweep and run group | QRM: T6, T8, T38, T39 in round 4; T24a/b in round 6; DoD/DoR in round 8; tidying, T36/T37/T40, evidence-gate lines on the round-9 Tuning screen; ops tier on round 1; deployed +1, multi-team +1 after round 3 | QRM owns mechanics; SKILL.md split already follows it. Total stays 10 (12 at most). |
| 7. `declined` shape | saved-answers, rule-escalation, page-pruning; run group picked `{action, target, signal?, on}`, fine-tune group and sweep picked `{what, on, why?}` | `{what: "<action> <target>", on, why?}`, key = action + target | Saved-answers owns the file; `what` encodes the match key the run group asked for; signal name goes in `why`. |
| 8. Drift-kind order | freeze, fine-tune-signals, page-pruning, keeping-aligned, rule-escalation; sweep vs fine-tune group | integrity, structure, references, gates, ops, cost, shape, divergence (after v1), then Rules/Classes | Freeze owns the table; new kinds append without moving freeze's order. |
| 9. Hotfix | flow-pool (type `hotfix`); DoD answer (no such type); sweep added it, flows group refused | `bugfix` with release-branch base from the ops contract's Release row; flow-pool keeps the branch rule, cites no O-rows | DoD owns the type list; one change, one type. |
| 10. Observe default | ship-and-observe ("the preset"); flow-pool, DoD (opt-in); sweep said checked by default | opt-in, offered at `deployed`; `/observe <PR>` is the preset entry point once on | decisions.md wording is optional; two answers make it opt-in; "preset" in ship-and-observe ranks entry points only. |
| 11. Creating CLAUDE.md | agents-md-block (create), thin-loaders (don't); sweep left it a user question, baseline group settled it | create the 1-line import; block `claude`; never a new symlink | Concrete silent failure (CLAUDE.local.md makes Claude skip AGENTS.md); cost is one line. Question dropped. |
| 12. Churn window | depth-dial, file-layout, fine-tune-signals, page-pruning (12 months); agents-md-block, verify M7 (180 days); baseline group took the 180-day pick | 12 months everywhere | One hot set drives depth, rows and sampling; depth-dial Q3 in the same group already settled 12 months. |
| 13. flows.md / workflow-agreements.md always written | baseline group (depth bar applies), flows group (always when a flow skill is deployed) | always written when `/deliver` or `/unticketed` is deployed; with a team DoD/DoR the page keeps the cited headings plus link lines | Flows cite fixed anchors (flow-skill L2); a one-liner breaks every citation. |
| 14. Catalog home | entry-file, owned-pages, file-layout, adopting, thin-loaders | `catalog.md` file; owned-pages gets a 4th file kind (skill-owned rebuilt file) | Entry-file owns it; 9 answers follow. |
| 15. Fog home | entry-file, file-layout, verify | `catalog.md` footer + index link | Entry-file deferred to verify. |
| 16. Routing-row cap | agents-md-block, depth-dial, thin-loaders | ≤8; others say "the block's row cap" | Block owner; ≤10 can't fit 13 lines. |
| 17. Greenfield rows | greenfield, agents-md-block, depth-dial | pointer-only block + review row | Rows need page targets. |
| 18. Boundary page split | file-layout, depth-dial, page-pruning | ≥3 admitted lines AND (hot set or one of five overrides) | Write and prune rules stay symmetric. |
| 19. Ops tiers and size | core-topics, operational-contract | 3 tiers, ≤12 lines | Ops owner, C-62. |
| 20. T24a/b, T39 asked | core-topics, testing, QRM | T24a/b asked; T39 only if mixed | Testing owner; decisions.md full topic. |
| 21. Engineering glossary in core | core-topics, file-layout, glossary, skill-md | `terms.md` ≤20 rows in core set | decisions.md §Glossary. |
| 22. ADR for P-n ↔ AD-n | one-rule-list, file-layout, rule-escalation | yes, batched per run allowed | decisions.md ADR rule. |
| 23. P-n thresholds | one-rule-list, rule-escalation | ≥2 / ≥2 / 2 runs + ≥5 changes | Rule-escalation owns fine-tune moves. |
| 24. P-n in foreign standards doc | one-rule-list, adopting, testing | cite `doc#anchor`; writing P-n IDs is option 2 | Link-default, C-31. |
| 25. Existing ARCHITECTURE.md | entry-file, adopting | link preset; adopt in place option 2 | Adopting's evidence. |
| 26. Planned gate rows | greenfield, command-contract | `(planned)` rows non-gating; header "All rows mechanical except (planned)" | Wording only. |
| 27. Core pages vs depth bar | file-layout, depth-dial | 8 core files always; bar for testing, principles (flows/agreements per row 13) | Cited by ID in every flow. |
| 28. Team tier detection | core-topics, ownership | ownership rules; multi-team +1 round | T29 owner. |
| 29. Test-term owner | glossary, testing | `testing.md ## Terms` (≤6 rows) | Glossary settled it. |
| 30. Command hazards | testing, command-contract, workflow-pointers | `quality-gates.md ## Commands`; setup as link when README has it | No commands page exists. |
| 31. DV-n scope | secure-coding, ownership, one-rule-list | DV-n = AD-n only; socio mismatch as `shared: x, y until <date>` | One-rule owner. |
| 32. Interaction line admission | evidence-gate, ownership | confirmed cross-team edge is enough | Co-change is after v1. |
| 33. Security pages | glossary, secure-coding, workflow, file-layout | add terms.md, security.md (≥5 rows), opt-in CONTRIBUTING; security terms on cross-cutting.md until security.md exists | Additions, not rivals. |
| 34. Questions per call | QRM, harness-matrix | min(4, host cap); no fine-tune ≤3 | No source for 3. |
| 35. Chat fallback format | QRM, harness-matrix | lettered options, no written Other, "or tell me", plus `ok` shortcut | Harness owns the contract. |
| 36. Fine-tune option order | QRM, saved-answers, page-pruning, fine-tune-signals | replay rows: Keep as is first; evidence rows: proposal first | Both are "recommended first". |
| 37. Verify vs write order | verify, skill-md, saved-answers, QRM | rounds → draft → write tree → verify (≤2 loops) → commit; phase enum adds `verified` | Verify needs files on disk. |
| 38. Claude reads AGENTS.md | harness-matrix, thin-loaders, agents-md-block | fix matrix row: AGENTS.md when no CLAUDE.md, else via import | Official doc cited. |
| 39. Clean merge | autonomy-ladder, review-verdict | Fit fits, not reverted, no fix-of-fix in 14 days, observe ok/n.a. | Caught-in-review is the gate working. |
| 40. Review round 2 | reviewer-fan-out, orchestrator, harness-variants, flow-pool | fresh reviewer + round-1 review.md + diff | Survives tool switch; C-74. |
| 41. Same-session at A0 | reviewer-fan-out, autonomy-ladder, harness-variants | allowed, never satisfies A0 | Author never approves own work. |
| 42. DoR R2 vs F1 | DoD, autonomy-ladder | refine only at ≥A2 deltas | Ladder owns rungs. |
| 43. D3 vs check 4 | DoD, structural-fit, autonomy-ladder | D3 "without a stated reason", Checked by review#4 | One owner per rule. |
| 44. One-boundary DoR vs cap 4 | DoD, reviewer-fan-out | DoR proposes split; cap 4 is the review limit | Scopes differ. |
| 45. Gate loosening fact | structural-fit, autonomy-ladder | add to ladder F4 (≥A2) | Ladder is the only scale. |
| 46. Codex review lines | where-review, agents-md-block | count against the ≤8 rows | Hard block budget. |
| 47. fix-defect preset | orchestrator, flow-pool, cross-harness | two presets; `bugfix` type | decisions.md §Skill split. |
| 48. Research at A0 | flow-pool, orchestrator | runs at every rung in deliver; none in unticketed | Rung known only after research. |
| 49. Agent teams | harness-variants, cross-harness | not offered | Resume and token cost. |
| 50. Evidence-block fillers | flow-skill, ship-and-observe | plan: SLIs, Watch; verify: Rollback; deliver: Rollout; observe: rest | Block owner. |
| 51. Operate for post-mortem | flow-loading, incident | post-mortem may also load PIR template, catalog row, cited AD-n/trap lines | Feedback must cite IDs. |
| 52. /incident, /post-mortem | flow-pool, incident | incident spec only after v1; PIR at A1, offered at deployed or a PIR home | Incident owner. |
| 53. Unticketed default rung | flow-pool, autonomy-ladder | A1; A0 only if host already auto-merges or earned | Ladder owns presets. |
| 54. Retired IDs | freeze, file-layout, page-pruning | delete + counter | File-layout owns IDs. |
| 55. Fine-tune window | freeze, fine-tune-signals, saved-answers, review-verdict, rule-escalation | `read_at`; 14-day look-back for attribution only | Saved-answers owns state. |
| 56. Revert → rung | fine-tune-signals, autonomy-ladder, rule-escalation | A0→A1 catch-up only; A1+ needs ≥2 fails for a DoD/trap row | Ladder owns rungs. |
| 57. Shape signals | fine-tune-signals, page-pruning, file-layout | page-pruning owns PS2, PS8, PS9 | One signal, one proposal. |
| 58. AD-n retire without ADR | rule-escalation, file-layout, freeze | batched ADR per run; `Why: preset` exemption only for P-n and non-AD | ADR rule. |
| 59. Flow citation contract | keeping-aligned, flow-skill, cross-harness, operational-contract | flow-skill whitelist; L1–L6 + Body/Block/Version; project block = paths + tracker/branch pattern | Flow-skill owns slots. |
| 60. Fix-of-fix | measures, fine-tune-signals, rule-escalation | fine-tune-signals' definition, cited | Harvest owner. |
| 61. Eval arms and tasks | measures, evals, measuring-cost | evals' arms, FX2, task mix | Evals owner. |
| 62. Unticketed stop cell | evals, when-unticketed | draft + plan.md, no push, no PR, nothing on default branch | Unticketed owner. |
| 63. Baseline-file list home | freeze, file-layout, autonomy-ladder | `structure.md` beside protected paths | One checkable list. |
| 64. Flow-loading assumptions | flow-loading | one `Run:` line; depth from `.pruner.yml` | Owners agree. |
| 65. DoR/DoD anchors, slots | flow-loading, flow-pool, flow-skill, harness-variants | heading slugs; 5 slots | Owner tickets. |

## Still open

- **Unticketed at A2: stop, or "continue here as A2"?** (flow-skill-baseline-flow-profiles vs when-unticketed-work-needs-a-ticket). Until answered, flow-skill keeps the hard stop. Question 5 in questions.md.

## Answers to amend

Each line names what changes; numbers refer to Contradictions settled rows or Shared names.

- adopting-existing-docs: `rules.md#dv` → `#deviations`; detection signal 2 → `pruner:start agents` block.
- agent-access-to-production-signals: contract "≤20 lines on the boundary page" → ≤12 lines in `operations.md#b-x`; rules R1–R5 → "Agent access rule 1–5".
- agents-md-block-and-routing-rows: assumed `depth` key → read from `.pruner.yml`; review row text → where-review wording; 180-day row ranking → 12 months; Codex review lines count against the 8 rows.
- autonomy-ladder-and-auto-merge-eligibility: §7 `Rung:` PR line → `Change: <type> <rung> (<facts>)`; F2 "needs rule change" → `rule change`; F4 adds "gate config loosened → ≥A2"; F10 "O2" and "D-n/O-n" → D-n row; `slo_critical` → `SLO-critical: yes`; human minutes → touches (M-C4); clean merge per row 39; lockfile/patch and new as `dependency` sub-cases.
- baseline-freeze-and-drift-contract: drop `review-log.md` from not-frozen list and mini-ATAM (→ fine-tune PR body); `catalog` block → `catalog.md`; retired tombstone → delete + counter; window → `read_at`, `Pruner-run:` counts only; drift order per row 8; baseline-file list → `structure.md`; O-n → D-n; `ADR-nnnn` → `ADR-NNNN`; "needs rule change" → `rule change`; D1–D6 → DIV1–DIV6; human minutes → touches.
- command-contract-and-quality-gates: Gates header "All rows mechanical except (planned)"; last lane `main/nightly`; `Checked by: review` + number → `review#n`.
- core-and-conditional-topics-per-project-type: 5 ops tiers → 3, contract ≤20 → ≤12; drop `enterprise` tier; round plan → QRM numbers; T24a/b off → asked round 6; T29 in round 4 → +1 after round 3 (multi-team); add `terms.md` to core; D1–D6 → DIV1–DIV6.
- cross-harness-skill-packaging-and-switching: "preset three" → two; drop agent teams from §6; project block = paths + tracker/branch pattern (no commands, no rung); `.agents/handoff/<KEY>/` → `<id>`.
- definition-of-done-and-ready-per-boundary: R2 → refine only for AD-n/boundary/rule-change deltas; D3 reworded (row 43); ops home → `operations.md#b-x`; `docs` → `docs-only`; round 9 → round 8; D-n O7 row only when observe is on; `verify → …` routing row removed; human minutes → touches.
- depth-dial-and-docs-budgets: stopping rule 3 "≤10 routing rows" → "the block's row cap"; flows/agreements exempt from the bar when a flow skill is deployed.
- entry-file-and-page-catalog-home: fog → `catalog.md` footer; `rules.md#dv` → `#deviations`; drop review-log exclusion; existing ARCHITECTURE.md → link preset; foreign catalog lines from `adopted:` entries.
- evals-with-and-without-the-baseline: G3 unticketed stop cell per row 62; A2 continue as its own cell.
- evidence-gate-for-presets: S-2 row → "cross-team dependency edges, user-confirmed"; `ADR-<NNNN>` → `ADR-NNNN`; evidence-gate questions sit on the round-9 Tuning screen.
- file-layout-frontmatter-and-stable-ids: drop `review-log.md` and index "fog footer"; testing/principles 80 → 60; operations 40 → 80; review.md 30 → 40; add `terms.md`, `security.md`, opt-in `docs/CONTRIBUTING.md`; add `Ring/layer` column; split rule per row 18; `.pruner.yml` `ids:` counters; batched ADR allowed.
- fine-tune-git-signals-and-divergence-report: D1–D6 → DIV1–DIV6; window → `read_at` (+14-day look-back); revert row per row 56; drop Hot-without-depth, Cold-with-depth, Docs-carry rows; `cost` position per row 8; `rule-change` → `rule change`.
- flow-loading-profiles: Operate row → `operations.md#b-x`; post-mortem May-load per row 51; `#dor/#dod` → slugs; four command lines → one `Run:`; depth from `.pruner.yml`; drop `Starting a flow phase` row; "noise round" → Tuning; frontmatter key list → file-layout's five; drop review-log footer.
- flow-pool-and-phase-catalog: no fix-defect flow; research in deliver at every rung; incident spec only after v1; post-mortem A1, offer condition; R1–R8/D1–D5 → R1–R6/D1–D4; hotfix row → `bugfix` on release base, no O-rows; unticketed default A1; `#dor/#dod` → slugs; "needs rule change" → `rule change`; "logged same-session" → `Mode:`.
- flow-skill-baseline-flow-profiles: SLIs/Watch → plan row, Rollout → deliver; no direct `#operations`; 5 slots; `Rung:` → `Change:`; A2 stop row waits on question 5.
- glossary-pages-and-engineering-term-presets: security terms on `cross-cutting.md` until `security.md` exists.
- greenfield-path: T26 rows → pointer-only block; `ADR 0001` → `ADR-0001`; tiers `solo / one team / multi-team`.
- harness-and-unharnessed-flow-variants: slots add `Cite:`; `Mode:` field takes fan-out values.
- harness-capability-matrix: Claude row per row 38; drop "fine-tune ≤3"; chat-fallback contract keeps the `ok` shortcut.
- incident-and-post-mortem-flows: `<handoff>/<incident-id>/` → `.agents/handoff/<id>/`; O5 cite → D-n; agent-access R-labels; human minutes → touches.
- keeping-baseline-and-flow-skills-aligned: adopt flow-skill whitelist; no `#operations` citation; quality-gates by `#lanes/#gates`; "like `catalog`" → `catalog.md`; flow rows plain `references`; Load/Run/Cite/Write/Gate.
- measures-for-the-objective: arms and FX2 per evals; M-Q3 cites fine-tune-signals; M-C3 from `how`/`pick`.
- one-rule-list-or-p-n-beside-ad-n: thresholds 3 → ≥2 rules (row 23); Q2 option order (row 24); promotion needs ADR; `Waives:` any ID except AD-n.
- operational-contract-per-boundary: column `Ops` → `Ops tier`; agent-access cites → "Agent access rule n"; human minutes → touches.
- orchestrator-ownership-and-phase-execution: drop `fix-defect` row; §5 research wording (row 48); same-session marker → `Mode:`; handoff `<KEY>` → `<id>`.
- owned-pages-or-marked-blocks: `catalog` block → `catalog.md` (4th file kind); mode-detection paragraph → shared detection order; "→ adopt" is a setup step.
- ownership-and-socio-technical-fit: socio mismatch → `shared: …until <date>` owner cell, not DV-n.
- page-pruning-and-collapse-on-fine-tune: `declined` shape; S1–S10 → PS1–PS10; drift order; retired-ID note → delete + counter.
- question-round-mechanics: round 4 adds T38/T39; round 9 screen adds tidying, T36/T37/T40, evidence-gate lines; ops tier on round 1; chat-fallback format per row 35.
- review-verdict-record-and-evidence-harvest: `Fit: rule-change` → `rule change`; `Waives:` "now any ID" → any ID except AD-n; clean definition per row 39; `Change:` carries facts.
- reviewer-fan-out-and-vertical-flow-recipe: drop resume clause; same-session never satisfies A0; "DoR one-boundary rule" → "review cap"; "needs rule change" → `rule change`; `Reviewer:` → `Mode:`.
- rule-escalation-and-retirement-on-fine-tune: "rung 0/1/2" → `unchecked` / `review#n` / `<task>`; `Fit` token; `declined` shape; `ADR-nnnn` → `ADR-NNNN`.
- saved-answers-and-resume: mode table → two modes + resume state; `declined` shape; add `ids:`; phase enum adds `verified`; replay vs evidence option order.
- secure-coding-defaults-preset: D-S1–D-S5 → D-n; S1–S7 → SEC-row 1–7; `Checked by: judgment` → `review#n`; S2 DV-n only when written as AD-n; round → QRM round 4.
- ship-and-observe-evidence-and-observe-phase: `/observe` "the preset" → opt-in at `deployed`, preset entry once on; O1–O7 as labels only; `Observe` → `Operate`; deliver hand-off line only when observe is on.
- skill-md-and-references-split: evidence block ≤10 → 6; Modes line drop Resume; review.md 30 → 40.
- structural-fit-review-contract: check 8 "O-rows" → D-n; check 6 cites ladder F4.
- style-kit-depth: `Ring/layer` stays (file-layout adds it).
- testing-and-principles-presets: 6 lanes → 5 (`main/nightly`); `full` → `whole`; drop "no definitions", add ≤6 term rows; G5.6 hazard → `quality-gates.md ## Commands`; rounds → QRM numbers.
- thin-loaders-per-tool-or-one-agents-md-block: `agents-import` → `claude`; create the import CLAUDE.md; drop symlink option; "≤10 routing rows" → "the block's row cap".
- verify-step-and-reader-test: M4 "catalog block" → `catalog.md`; R1–R10 → Q1–Q10; M7 180 days → 12 months; R6 path → `.agents/handoff/<id>/`.
- when-unticketed-work-needs-a-ticket: `Rung: A2 (<facts>) · no ticket` → `Change: <type> A2 (<facts>, no ticket)`; `Rung:` greps → `Change:`; "needs rule change" → `rule change`.
- where-review-checks-live-per-harness: review.md ≤30 → ≤40; recipe ≤15 → ≤12; Codex lines count against rows.
- workflow-pointers-or-pages: `area:<boundary-ID>` → `area:<boundary>`; fog → `catalog.md` footer.
