# Question-round mechanics

Status: proposed answer, not decided.

## Answer

**Unit.** A *round* is one call to the host's question tool. One topic per question, preset first ("(Recommended)"), up to 3 alternatives, "Other" from the tool. Cap per call = host cap: Claude 4, Codex 3, chat fallback 4.

**Call rule.** A call holds only questions whose inputs (research-topics §4 order) are all answered. No question in a call may depend on another in the same call.

**Stakes.** A question is *high-stakes* if it has dependents, or changing it later means code or rule churn. Everything else is *low-stakes*.

| High-stakes: always its own question, never in a bulk screen | Low-stakes: batched, bulk-accept allowed |
|---|---|
| T1 purpose, T4 style, T4b deploy shape, T5 boundaries, T6 AD-n rules, T24a shape, T24b school, ladder rungs, protected boundaries, SLO (link or "none") | doc home, T3 pins, T25 ADR home, gate inventory and command contract, gating line, notation, depth, budgets, admission gate, fix cap, review rounds, blocking rule, spike timebox, ADR threshold, tidying, hand-off state, block location, owner tier |

**Repo-answered → confirmation.** The inner researcher tags each answer `in code` / `in README` / `nowhere`, with a file path as evidence. An answer with evidence leaves the question set and becomes one row on the facts screen: `kept: <value> (<path>)`. Contradicting evidence (doc vs code) is never a fact: it is asked as a question, with code as the preset for "what is".

**Bulk screen** (facts and low-stakes presets). Print a numbered table (item, value, evidence or why), then one question: `Accept all N?` with options **Accept all (Recommended)** · **Ask each** · Other (give the row numbers to change). "Ask each" runs the rows as normal questions, cap per call. Each answer is saved as `how: detected | bulk | asked`.

**First-run round plan** (core set, solo or one team, not deployed):

| # | Round | Questions | Kind |
|---|---|---|---|
| 1 | Repo facts | doc home, T3 pins, ADR folder, gate inventory and command contract, enforcement pointer, owner tier (one-team owner line) | bulk screen |
| 2 | Purpose and style | T1, T4, T4b | asked, 3 questions |
| 3 | Boundaries | T5 (+ owner per boundary, owner source: multi-team only; solo: none) | asked |
| 4 | Rules and placement | T6, T8 | asked |
| 5 | Deviations | T23 DV-n rows, ≤4 per call (more → bulk "accept as DV" screen) | asked or bulk |
| 6 | Gates and tests | gating and ratchet line, T24 matrix, T24a, T24b | asked |
| 7 | Review | T28 checklist, G6.1 vertical-flow recipe, G6.2 delta line | asked |
| 8 | Agreements | AC → named check, DoD rows, sizing and WIP, ladder rungs (preset "all A1") | asked |
| 9 | Tuning | depth, budgets, admission gate, fix cap, review rounds, blocking rule, spike timebox, ADR threshold, tidying | one bulk screen |
| 10 | Flows and routing | deliver/unticketed variants, hand-off state, T26 routing rows, T27 block location | asked (block location from facts) |

Then verify and the reader test (no question). Protected boundaries, labels, the enforcement pointer and T24c–f either come from facts or start at `depth: off`. Conditional extras: multi-team +1 (ownership questions after round 3), deployed boundaries +1 (ops tier and evidence block as facts; signals, owner and rollback as one table per boundary in a bulk screen), detected DDD +1 (T9–T11). Every other topic starts at `depth: off` in the fog list.

**Re-open.** Each saved answer stores `needs:` (its upstream IDs from §4). When an answer changes, every dependent gets `stale`. Dependents whose preset changes as a result are asked again. The others go onto one "still holds?" bulk screen. Nothing is written before the last round (draft before write, C-29), so a re-open costs questions, not rewrites. A changed T4 re-opens everything below it.

**Fine-tune.** Same order, only drift and flagged items. Option 1 is "Keep as is", option 2 the new preset. Unflagged items aren't shown.

**Fallback without a structured tool** (Codex outside Plan mode, Cursor/Grok without AskQuestion, any chat):

```text
Q1 <question ≤100 chars>
  1) <preset> (Recommended) 2) <alt> 3) <alt> 4) Other: write it
Q2 ...
Reply e.g. "1 1, 2 3", or "ok" to take every Recommended.
```

Same cap (4), same bulk screen as a table plus "reply ok, or list row numbers". The skill stops and waits. It never assumes an answer. Subagents never ask (C-75): the inner researcher writes open questions into its findings, and the main session asks them.

## Why

- **8–10 rounds:** decided (decisions.md §How the skill runs). research-cost §4 reaches it only with the 25-topic core set. topic-groups §4 counts 15–20 rounds even with bulk-confirm and suggests "one B screen per group". Pulling every repo-answered item of every group onto one facts screen (round 1) is that cut, taken further.
- **Call rule from dependency order:** research-topics §4 (style before boundaries before rules). README flow step 5: a changed upstream answer re-opens everything below it.
- **Stakes split:** topic-groups §4 column B already marks "never T4", "never T24a/b" and "never SLO targets". research-agile §6 adds the ladder and protected boundaries (they decide who may merge). research-ops §11 makes SLOs link-or-none.
- **Repo-answered = confirmation:** research-topics §10 ("kept: …"), research-testing-principles §5 (standards doc answers T37/T38/T40), research-gaps §3 "Cost control" ("ask only where the inner research found ambiguity") and §3 conflicting docs (code wins for "what is").
- **One tuning screen:** research-noise §3 intro (one batched round after the topic set; fine-tune re-asks only flagged items) and research-cost §7 (one cost round, ≤4 per call, after the topic set) both put their round in the same place with the same rule, so they merge.
- **Agreements in one round:** research-agile §9 allows ≤3 rounds for ten topics. The core set needs four of them (research-cost §4 G7.2, G7.3, G7.7, plus the ladder). Labels are opt-in (decisions.md), and the enforcement pointer is repo-answered.
- **Ownership:** research-sociotech §6–§7 (solo: skip; one team: one line; multi-team: one round after T5). decisions.md T29 is conditional.
- **Host caps:** Claude AskUserQuestion takes 1–4 questions with 2–4 options each (https://code.claude.com/docs/en/agent-sdk/approvals). It isn't available in subagents (https://github.com/anthropics/claude-code/issues/20275; research-orchestration §1). Codex `request_user_input` is Plan mode only by default (https://community.openai.com/t/feature-request-allow-request-user-input-in-default-mode/1395392). A third-party implementation caps it at 1–3 questions (https://docs.rs/crate/codewhale-tui/latest/source/src/tools/user_input.rs), unverified against OpenAI's docs. Cursor/Grok AskQuestion falls back to chat: research-harness-grok-antigravity §Asking the user. Chat fallback shape: research-flows §3 (numbered list, pick first, "or tell me").
- **`how:` field:** feeds the README Collaboration measure ("sections confirmed vs bulk-accepted") and C-30's falsifier ("users bulk-accept everything").

## Open conflicts settled

- **15–20 rounds (topic-groups §4) vs 8–10 (decisions, research-cost §4):** 8–10. The core set plus one facts screen for the whole run gets there. Conditional groups add rounds only on detection.
- **Separate noise round (research-noise §3) and cost round (research-cost §7):** merged into round 9, because both sit after the topic set and both are low-stakes.
- **Agile ≤3 rounds (research-agile §9) vs the core set:** 1 round in the first run. DoR, labels and protected boundaries start from facts or `depth: off`, and fine-tune raises them.
- **Ops ≤4 rounds (research-ops §11):** only for deployed boundaries, at most +1 in the first run (tier and evidence block as facts, the rest as one table per boundary). SLO targets are never asked.
- **Batch cap of 4 vs Codex at 3:** the cap is per host (min of 4 and the host's cap). The decided "≤4" stays the ceiling.

## Assumed from blockers

- **Harness capability matrix:** question tool per host: Claude AskUserQuestion (4×4, main session only); Codex `request_user_input` (Plan mode, ≤3); OpenCode `question`; Cursor/Grok AskQuestion when the model has it. Everything else uses the chat fallback.
- **Core and conditional topics per project type:** the 25-topic core set of research-cost §4. G4 (DDD), G9 (ops) and T29 (ownership) enter only on detection. Everything else starts at `depth: off`.

## Disagrees with decisions.md

- Minor: decisions.md says "the preset is the first option". In fine-tune this answer puts "Keep as is" first, because the current answer is the de-facto preset there. research-noise §3 and research-testing-principles §5 only say "Keep as is" is *added*.
- Minor: the "≤4 per call" ceiling becomes "≤ the host cap" (3 on Codex). This refines the decision; it doesn't override it.

## Needs the user

1. Merge the noise and cost rounds into one tuning bulk screen? **Pick: yes.**
2. In fine-tune, make "Keep as is" option 1? **Pick: yes.**
3. May independent high-stakes questions share one call (e.g. T1 + T4 + T4b)? **Pick: yes, up to the host cap, never in a bulk screen.**
4. Ask the ladder in the first run with preset "all A1 until fine-tune shows clean merges"? **Pick: yes. It's one question, and `/deliver` needs a rung.**

## Falsifier

On the mocked run over one repo, and later in evals, read from the saved-answers file and the transcript:
- Median rounds above 10 on a solo or one-team repo, or above 12 with conditional groups (C-30 bar ~15). Measure: Collaboration and cost (rounds per setup).
- More than 80% of answers `how: bulk` with zero edits, *and* the reader test or the structural-fit verdict is no better than a one-shot baseline (C-29 falsifier: confirmed docs no better than generated ones). Measure: sections confirmed vs bulk-accepted; verdict precision.
- A re-open leaves a stale dependent unasked, or fine-tune re-asks unflagged items. Measure: questions re-asked.
- A fact marked `kept` is overturned in the first fine-tune more than once per run. Measure: drift items per fine-tune.
