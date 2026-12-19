# Flow loading profiles
Status: proposed answer, not decided.

## Answer

1. **Yes, the skill writes profiles, as one baseline page: `docs/architecture/flows.md`** (≤25 lines, frontmatter like every page, frozen like every page). Nothing agent-loaded goes in `index.md`. Profiles are written before any flow skill is tailored (research-flows §8), because flows cite them.
2. **Rows are profiles, not flows.** Seven rows; flow phases map onto them through the "Phase" column. `Operate` exists only when a boundary has the deployed ops tier.

   | Profile | Phase (flow steps that use it) | Load | May load (task or diff names it) | Never | Run |
   |---|---|---|---|---|---|
   | Plan | research, refine, plan, spike | `catalog.md`; `boundaries/<b>.md#owns` + local AD-n; `rules.md` rows the change crosses; refine only: `workflow-agreements.md#dor` | `topics/<t>.md` (brief); ADR the delta crosses; `quality.md` goal (NFR-heavy); `quality-gates.md` row for the Checks line | `testing.md`, `principles.md`, other boundaries' pages | – |
   | Implement | implement, fix | `plan.md`; `boundaries/<b>.md`; `structure.md#placement` row; P-n rows the plan names | topic brief section by anchor; `cross-cutting.md` row | `catalog.md`, ADR bodies (cite IDs), `testing.md` beyond `#<b>` | `dev`, `test` (filtered) |
   | Test | implement (tests), check, ci | `testing.md#<b>` (matrix row, lane) | known local failures (`development/setup.md`); `quality-gates.md` row of a failing check; failed CI job log (ci) | architecture pages, ADRs, `principles.md` | `test`, `fix` |
   | Review | review, self-review, review-only | `review.md`; AD-n / P-n / DV-n rows the diff cites via `applies_to`; touched `boundaries/<b>.md` | ADR in the structural delta; `testing.md#<b>` when the diff touches tests; `quality-gates.md` row of a failing check | `implement.md`, plan details beyond AC and delta, other boundaries' pages | `review` |
   | PR | deliver, commit | PR/git owner doc (pointer); plan's structural-delta line; ladder line `workflow-agreements.md#ladder` | label list (opt-in labels only) | everything else | – |
   | Verify | verify | `workflow-agreements.md#dod` rows for the change type; plan AC list | O-rows (deployed tier); `review.md` verdict | architecture pages, ADRs, `principles.md` | named tests from plan |
   | Operate | observe, incident, post-mortem draft | `boundaries/<b>.md#operations` only | linked incident process (pointer, incident only) | dashboards, runbook bodies, logs beyond the contract's named queries, alert or flag config | contract's read-only queries |

   Footer line, applies to every row: "Never in any profile: tool docs and configs, `ARCHITECTURE.md`, `index.md`, `review-log.md`, `.pruner.yml`, 'related pages' lists."
3. **Cell rules.**
   - Cells name paths with anchors or IDs, never copies. `<b>` is the touched boundary, `<t>` the topic; one profile load = one boundary (fan-out splits by boundary).
   - A cell may name only a page at `depth: page` or a catalog line (`one-liner`); `pointer` topics appear as their owner doc; `off` topics never appear.
   - "Run" holds the block's command-line **name** (`dev`, `test`, `fix`, `review`) or "contract queries". The command text has one owner: `docs/development/index.md` (decisions.md round 2); the block names the tasks. `quality-gates.md` is loaded only by its failing row, never whole; `development/setup.md` only when a command fails for environment reasons.
   - Each row's Load sum ≤ the per-task budget (≤2k tokens, chars/4); Review ≤2k per boundary.
4. **How flows quote them.**
   - Flow SKILL.md step: one line per phase, `Load: flows.md#<profile>` (same text in harness and unharnessed variants). No page lists in the flow.
   - Harness variant: the orchestrator resolves the row into the subagent brief, because Explore/Plan subagents start without CLAUDE.md/AGENTS.md. Brief format, four lines:
     ```text
     Read: docs/architecture/boundaries/payments.md (Owns, AD-12), docs/architecture/rules.md#ad-12
     Don't read: docs/architecture/testing.md, other boundary pages
     Run: make check-review   (review); cite failing checks by task name
     Return: ≤1.5k tokens; cite IDs, don't quote pages
     ```
   - Unharnessed variant: the same session reads the row and follows it; no brief.
   - AGENTS.md block: one routing row, `Starting a flow phase → docs/architecture/flows.md`. Boundary routing rows stay; no per-phase rows in the block.
5. **Question round.** One question in the noise round (bulk-confirm screen): "Use flow loading profiles?" Options: presets above (preset) · routing rows only, no `flows.md` · Other. No per-boundary question at setup; boundary-specific extras are a fine-tune edit when a leak or a miss shows up.
6. **Verify and fine-tune (static, markdown-only).** Every path and anchor in `flows.md` resolves; every row sum ≤ budget; every routed page appears in at least one profile (else collapse candidate); every flow `Load:` names an existing row. Failures are drift items, fixed by cut or split.

## Why

- **Distractors cost accuracy, not just tokens.** One near-topic irrelevant item drops accuracy; four drop it more (Chroma, https://www.trychroma.com/research/context-rot; research-noise §1). A Never column is the only place that says "don't load the related page". Charter: `/deliver`, `/unticketed` per phase; lowers cost during the change (steps, tokens); keeps integrity because Review still loads every cited rule.
- **Subagents don't see the block.** Claude Code: "Explore and Plan start without your CLAUDE.md files" (https://code.claude.com/docs/en/sub-agents, fetched 2026-12-11); the page advises restating rules in the delegation prompt. So the brief must carry resolved paths, and the profile is what it is resolved from (research-frontier §Routing; review-notes §5 failure 1).
- **Just-in-time identifiers, small summaries.** Anthropic keeps paths in context and loads on demand; subagents return ~1–2k tokens (https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents; research-noise §1). The Return line encodes this.
- **Rows by profile, not by flow.** 11 pool flows × 9 phases is a matrix nobody confirms (topic-groups §3; review-notes §3 over-built). Flows share phases (research-flows §1.2 phase detail), so seven rows cover every flow; the Phase column is the join.
- **Run holds names, not commands.** Exact commands are the measured win (Gloaguen, https://arxiv.org/html/2602.11988; C-2, C-50), but a second copy in `flows.md` drifts. The brief expands the name to the exact command, so agents still get it (research-quality-gates §5).
- **Review is the token sink** (Salim et al. ≈59% of tokens in review, https://arxiv.org/abs/2601.14470; research-orchestration §5), so Review is diff-scoped, one boundary per load, and excludes `implement.md` (fresh eyes, research-orchestration §5).
- **Operate loads the contract only.** Agents in ops gather read-only evidence with named queries; dashboards and runbook bodies are large and change outside git (research-ops §6.2, §9.3, §16).
- **Budgets fit.** topic-groups §5 estimates: plan ~1.3k, impl ~1.6k, test ~0.45k, review ~1.95k per boundary, PR ~0.5k, verify ~0.55k, operate ~0.4k, all under C-24's 2k.

## Open conflicts settled

- **`index.md` section vs `flows.md`** (research-noise §3.9): `flows.md`. `index.md` is human-only (decisions.md layout; entry-file answer); profiles are agent-loaded.
- **5 profiles (research-noise §4) vs 9 phase columns (topic-groups §3) vs the ticket's 7 (incl. observe, incident):** 7 rows, with Verify added (DoD evidence differs from Review) and observe + incident merged into Operate (same load: contract only). Refine folds into Plan with the DoR anchor; check folds into Test (research-flows §1.2).
- **Check loads `quality-gates.md` whole (topic-groups §3 `L`) vs only the failing row (research-quality-gates §5):** failing row only. The check's own message is the fix guidance.
- **Brief says `Run: make check-review` (research-quality-gates §5) vs one fact one owner:** `flows.md` names the line; the brief expands it.
- **Per-boundary confirm questions (research-noise §3.9) vs round budget (C-30, topic-groups §4):** one bulk-confirm question; boundary extras on fine-tune.
- **Depth dial + profiles as one ticket (review-notes §7):** kept apart in the file, asked in the same noise round. Profiles depend on depth (cell rule 3), not the reverse.

## Assumed from blockers

- Entry file and page catalog home: `catalog.md` is the agent router (Plan loads it); `index.md` and `ARCHITECTURE.md` are never agent-loaded (`answers/entry-file-and-page-catalog-home.md`).
- File layout, frontmatter and stable IDs: pages carry `summary`, `read_when`, `applies_to`, `boundary`, `depth`; anchors (`#owns`, `#operations`, `#dor`, `#dod`, `#ladder`) and AD-n/P-n/DV-n IDs are stable.
- Depth dial and docs budgets: levels `off/pointer/one-liner/page`; per-task preset ≤2k doc tokens beyond the block; page ≤80 lines.
- Command contract and quality gates: the block holds four command lines `dev/test/fix/review`; `quality-gates.md` owns the table; the runner task name is the check ID.

## Disagrees with decisions.md

None. decisions.md says each phase loads "only its flow profile from the baseline"; this gives that profile a home and a shape.

## Needs the user

1. Profiles in their own `flows.md`? **Pick: yes.** Alt: routing rows only (no profiles); `index.md#profiles`.
2. Seven rows, observe and incident merged into Operate? **Pick: yes.** Alt: separate Observe and Incident rows.
3. Run column holds command-line names, not commands? **Pick: yes.** Alt: exact commands in the cell (duplicate of the block).
4. One bulk-confirm question, no per-boundary questions at setup? **Pick: yes.** Alt: one confirm per boundary with a page.
5. One routing row in the block pointing at `flows.md`? **Pick: yes.** Alt: no block row; flows cite `flows.md` themselves (saves a block line; unharnessed ad-hoc agents won't find it).

## Falsifier

- Evals per phase (Measuring exploration cost in skill evals; Measures for the objective: exploration steps and doc tokens per task): compare block only / block + routing rows / block + profiles on the same fixture tasks.
  - Profiles add nothing if doc tokens and steps with profiles are within run-to-run noise of routing rows only → drop `flows.md`, keep routing rows.
  - Profiles fail if leak rate (Read under `docs/` outside the row) >1 page per phase, a phase exceeds 2k doc tokens, or steps to first relevant source file are worse than no docs.
- Integrity constraint: Review with the profile misses a cited-rule violation that Review with the full baseline catches (structural-fit verdict precision on labelled diffs) → the Review row is too thin.
- Cross-harness: unharnessed runs (no briefs) leak more than harnessed ones by >1 page → the flow `Load:` line is not enough and needs the resolved list inline.
