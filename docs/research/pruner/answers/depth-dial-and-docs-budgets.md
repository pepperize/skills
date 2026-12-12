# Depth dial and docs budgets
Status: proposed answer, not decided.

## Answer

**1. Four levels, no more.** Stored per topic in saved answers only. No `depth` frontmatter key: a page that exists is a `page`.

| Level | Written as | Cost per task |
|---|---|---|
| `off` | nothing; one fog line | 0 |
| `pointer` | one routing row or catalog line to an existing owner doc | ~25 tokens |
| `one-liner` | one `catalog.md` line with the rule inline, no page (≤3 lines) | ~25–50 tokens |
| `page` | own page (≤80 lines) or topic brief (≤40), loaded by anchor | ≤1.2k |

**2. Preset per tier** (tiers from "Core and conditional topics per project type"):

| Tier | Preset | Raised to `page` when |
|---|---|---|
| Core topic (rules, gates, review, agreements, testing…) | `page` | ≥3 lines pass the admission gate; else `one-liner` |
| Boundary | row in the `index.md` boundaries table | hot (rule 3) **and** ≥3 gated local lines; or an override |
| Conditional (detected) | `one-liner` | ≥3 gated lines with `Why:` other than `preset` |
| Workflow and spec | `pointer` | opt-in only (C-25, C-27) |
| Everything else | `off` | fine-tune raises it on a cost signal |

Question (tuning round, one bulk screen): a table of topics with their preset depth; per row "preset · one level down · `off` · Other".

**3. Depth by churn (CC-2, preset).**
- Count: non-merge commits per boundary over the last 12 months (all history if the repo is younger). A commit counts for every boundary it touches. Skip generated/vendored paths, lockfile-only and bot commits.
- Hot set: sort by count, take the smallest set reaching ≥80% of commits.
- Overrides (page even when cold, if ≥3 gated lines exist): a found trap (`Why: trap`), a boundary on the protected list, an open DV-n, a boundary named in a post-mortem, or a deployed ops tier.
- Hot but <3 gated lines: still a row. Churn qualifies a page, it never fills one.
- Greenfield: no churn. Every boundary is a `(planned)` row; protected boundaries get a page only if the user names rules.
- Question: "Pages only for boundaries taking most commits, plus traps and protected ones?" yes (preset) · all boundaries · by hand · Other. Window: 12 months (preset) · 6 months · all history.

**4. Budgets.** Tokens = chars/4. No tooling.

| Scope | Budget (preset) | Owner of the number |
|---|---|---|
| Always-loaded block | ≤13 lines | AGENTS.md block and routing rows |
| Always-loaded chain (all AGENTS.md/CLAUDE.md/rules the harness concatenates) | report only; warn at 16 KiB (half of the Codex 32 KiB cap) | this ticket |
| Page / topic brief / catalog / ARCHITECTURE.md / index | ≤80 / ≤40 / ≤40 / ≤40 / ≤80 lines | File layout, frontmatter and stable IDs |
| **Docs per simple task, per context window** | **≤2k tokens beyond the block** | this ticket |
| Review, per reviewer | ≤2k beyond the block: `review.md` + cited rows + one boundary page | this ticket |

- "Simple task" = one boundary, change class A0–A1.
- "Per context window": each `/deliver` phase chat counts on its own. `/unticketed` counts as one window.
- A structural task (≥2 boundaries) may add ≤1.2k per extra boundary. Review fans out by boundary instead.
- Question: "Docs budget per simple task?" ≤2k (preset) · ≤4k · ≤1k (tight) · Other.

**5. Docs stopping rules** (research-cost §5.2, with the one change in Conflicts):
1. Stop writing a page when the next line fails an admission test or the page hits its budget. A line over budget must replace another (gate test 3).
2. A rule is done with Statement, `Checked by` and one trigger example. Rationale goes to an ADR only for one-way doors.
3. ≤10 routing rows. Stop when the hot set and the overrides are covered.
4. One diagram, ≤12 nodes. The table wins.
5. Completeness is not a goal: unknowns go to the fog list (≤5 lines).
6. No "related pages" lists. Profiles name anchors, not pages.

**6. Load report.** Setup verify step, printed in the run report and the setup PR body. It is never a file, and fine-tune recomputes it.

| Section | Columns |
|---|---|
| Per flow profile | phase · files#anchors · est. tokens · budget · ok/over |
| Always-loaded chain | file · bytes · est. tokens · vs 32 KiB (Codex) and 20k tokens (Antigravity) |
| Per file | file · lines · budget · ok/over |
| Depth | topic · level · reason (`hot 41%`, `trap src/x`, `protected`, `<3 lines`, `preset`) |
| Hot set | boundary · commits · share · page/row |

Setup does not write a file that is over budget: it cuts first or asks. An overrun the user accepts is recorded as a drift item. Fine-tune moves between levels in "Page pruning and collapse on fine-tune".

## Why

- Every loaded line costs: generated files +20–23% cost, developer-written up to +19% (Gloaguen, https://arxiv.org/html/2602.11988). One distractor lowers accuracy (Chroma, https://www.trychroma.com/research/context-rot). Source: research-noise §1.
- Levels follow the just-in-time, three-tier loading of Anthropic's skills docs: metadata always, body when triggered, files "none until accessed" (https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview). research-noise §3.8 L0–L3 maps onto it.
- Codex drops files silently past 32 KiB combined (https://learn.chatgpt.com/docs/agent-configuration/agents-md). Antigravity's always-on budget is 20k tokens, and the largest file gets demoted to a pointer (research-harness-grok-antigravity §rules). pruner can't see other content sharing the chain, so it warns at half the cap and never fails on it.
- Churn locates faults and cost. Top 20% of files held 71–85% of faults (Ostrand 2004). Relative churn predicts defect density (Nagappan & Ball 2005). Ranking per boundary, not per file, follows Walkinshaw & Minku 2018. All in research-cost §1.2.
- Overrides answer the review-notes §3 critique ("churn-only depth misses cold critical code") and the CC-2 counter-evidence (payments).
- The per-task figures in topic-groups §5 show every phase except review fits ≤2k when loaded by anchor. Review at ~1.95k per boundary is why the budget is per reviewer.
- `catalog.md` as L1 follows the entry-file answer, which keeps plan at ~0.6k instead of ~1.2k through `index.md`.
- Per window, not per whole task: `/deliver` phases run in separate chats, so tokens loaded don't add up across them (decisions.md flow skills). `/unticketed` is one chat, so it counts as one window.
- Charter: serves the baseline and both flows. It lowers cost during the change (exploration, review) and keeps integrity through the overrides and the gate. Falsifiers below.

## Open conflicts settled

- **Page bar: research-noise §3.1 (≥3 lines) vs research-cost §5.2 (≥3 lines AND hot spot or trap).** Pick: the hot-spot condition applies to boundaries only. Churn is a per-boundary signal. Core topic pages (rules, gates, review) are read by every change, so line count alone decides them.
- **Unit of the ≤2k budget: whole task (C-24) vs per phase (topic-groups §5).** Pick: per context window. That is what the model actually holds, and it lets `/deliver` and `/unticketed` be judged by one rule.
- **≤2k is invented (review-notes §3) vs core preset (C-24).** Keep it as a pre-registered preset, re-set only after arm A of the eval, never after seeing arm C (measures-for-the-objective).
- **Boundary page ≤80 vs "≤80 (cap 120)" (topic-groups §5).** Pick ≤80. Over that, the page splits behind a pointer; the split rule belongs to File layout. A cap above the budget is a second budget.
- **AGENTS block ≤13 / ≤15 / 20–40 / 1+≤10.** Not settled here: owned by "AGENTS.md block and routing rows". This ticket only reports the whole chain against the harness caps.
- **`depth` frontmatter key (research-noise §3.1) vs saved answers.** One fact, one owner: saved answers only.

## Assumed from blockers

- File layout, frontmatter and stable IDs: topic-groups §5 file set, with the entry-file answer's `catalog.md` ≤40 and `ARCHITECTURE.md` ≤40; pages ≤80; topic briefs ≤40; anchored sections ≤25 lines; frontmatter core = `summary`, `read_when`.
- Evidence gate for presets: the four admission tests and the `Why:` kinds as in that answer. A "gated line" is a line that passes all four.

## Disagrees with decisions.md

None.

## Needs the user

1. Budget per context window, not per whole task? **Pick: yes.**
2. Drop the `depth` frontmatter key and keep depth in saved answers only? **Pick: yes.**
3. Churn window? **Pick: 12 months**, all history if the repo is younger.
4. Cold overrides: trap, protected, open DV-n, post-mortem, deployed tier? **Pick: all five.** The alternative is trap + protected only.
5. Always-loaded chain: warn at 16 KiB, or also block? **Pick: warn only.** pruner doesn't own the rest of the chain.

## Falsifier

- **Budget:** on simple fixtures, arm C task success falls below arm A (M-Q1), or docs tokens per window go over 2k (C-24 eval row). Then the budget or the levels are wrong.
- **Churn depth:** fix-of-fix, reverts or escaped defects cluster in boundaries rated cold and without an override (M-Q3, M-Q4, CC-2 falsifier). Then churn is the wrong signal.
- **One-liners:** a topic at `one-liner` shows more exploration steps or lower verdict precision (M-I1) than the same topic at `page` on labelled diffs. Then the page bar is too high.
- **Estimate:** chars/4 is off by more than 25% from the harness's own token count on the fixtures. Then the load report needs a per-harness factor.
