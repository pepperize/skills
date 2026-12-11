# Review notes: independent pass on pruner

2026-12-11. Read: decisions, README, map-draft, claims-ledger §Admission/§Demotions; two read-only reviewers skimmed every `research-*.md` and topic-groups. Cuts and merges proposed here are not applied; the map was consolidated first, before any prototype.

## 1. Purpose, who benefits first
A one-time interview that writes the few non-inferable facts (where things go, what may depend on what, which command proves it) as stable IDs, so a change can be judged against them cheaply. **The reviewer benefits first**: AD-n + placement + "Checked by" give a checkable verdict without the unproven routing hypothesis. Agent second: routing is untested (decisions.md study lessons; C-7, C-19 "untested" yet core). Human third, as confirmer; onboarding is a side effect. Differs from README §"What the skill is", which sells agent cost savings first: the only pro-efficiency number is Lulla, read from a summary (research-web §3.1).
**Settled since:** the goal is the total cost of change across three outputs (baseline, `/deliver`, `/unticketed`), with no reader ranked first (decisions.md §Purpose, README §Goal).

## 2. v1 next week: keep (~20%)
1. AGENTS.md marked block: exact `dev/test/review` commands, guardrails, ≤5 routing rows; CLAUDE.md symlink (C-2, C-3, C-18, C-22).
2. Boundaries table with Owns / Does NOT own (owner column only if ≥2 teams) + placement table (C-6, C-7, sociotech §3).
3. `rules.md`: AD-n with "Checked by", DV-n, ADR pointer (C-4). 4. Quality-gates table, answered from the repo (quality-gates §12).
5. `review.md`: ≤8 structural-fit checks + structural-delta line; **one** fresh reviewer by default (C-35; C-36 opt-in).
6. Testing matrix per boundary + DoD + one ladder line "A0: human merges" (C-8 matrix only; agile §5).
7. Re-run = drift table + saved answers + owned-block markers; "no change" valid (C-41, C-43). 8. `/deliver`, `/unticketed`: see §6.
**Cut or postpone:** style kits beyond project mapping (topics §6); glossary engineering presets (G-1 fails its own gate 1); generic P-n (overrides only, e.g. "no strategy classes"); ops contract; sociotech D1–D6; labels; mini-ATAM (cut, not opt-in: frameworks §6–7); noise dials (noise §3.1–3.10); review-log counts; `/observe`, `/incident`; project-type content beyond detection tags (gaps §2).

## 3. Over-built, contradictory, weakly sourced
- **Over-built:** 41 topics / 125 rows, 11 flows, 75+ claims, 36 tickets before one prototype (topics §2, topic-groups, flows §1). More consolidation is the wrong next step.
- **Contradictions:** AGENTS block budget has four answers (≤13 topics §0/noise §3.2; ≤15 inner §5; 20–40 frontier §Routing; 1+≤10 C-18), and its listed contents need 17+ (topic-groups §5). Frontmatter keys differ (frontier vs C-20 vs decisions' "owner boundary"). Old layout survives in topics §0/§5. inner §5, topics §8, testing-principles §0 defer to language skills, which decisions.md rules out. The cost core-25 omits DoR, ladder, `flows.md`, `harness.md`, which `/deliver` cites (cost §4 vs flows §5.1). Claim IDs collide (C-55–C-60).
- **decisions.md vs itself:** "no overviews" (Gloaguen Fig. 4) vs index primer + per-role ARCHITECTURE.md; C-16 fixes it only by making them human-only, so say so. "One topic per question round" vs the ≤4-per-call batching every file assumes.
- **Wouldn't bet on without an eval:** "testing out −16–21%" and "uv 1.6x vs <0.01" (decisions.md, C-2, C-8) appear in no research file's Gloaguen notes, so check the paper. C-29: a confirmed generated draft is still generated. C-24 ≤2k tokens and the noise §3 thresholds are invented. C-36 fan-out: Bugbot dropped 8-pass voting for one agentic reviewer, 52%→70%+ (frontier §Cursor). C-74 "phase split is token-neutral". CC-1's "25 topics" is numerology. CC-2 depth-by-churn misses cold, critical code (payments).

## 4. Missing for day one / first re-run
- **"Frozen" undefined:** no version marker, no edit rights; self-approval is possible (an agent PR edits the baseline it's judged by); the "needs rule change" verdict has no path (C-35).
- **No ticket for the inner-researcher brief**, though decisions.md starts the skill with it (map §Not yet specified).
- **Migration:** moving rules out of a fat CLAUDE.md/AGENTS.md or an existing `docs/agents/*` flow set (Repo A itself); C-31 "link, never rewrite" doesn't cover it.
- **Bulk-accepted presets** reproduce the generated file Gloaguen penalises; nothing detects it.
- **Evals:** no fixture repos, run counts or variance, step/token harness (skill repo = promptfoo + codex-sdk, inner §3), or correctness metric.
- **Re-run:** a check that cited paths, IDs and commands still resolve; dangling anchors at `depth: off`; flow-skill upkeep has no ticket (topic-groups §6).
- **Harness gaps:** a Windows/no-symlink default; Grok/Cursor cleanup deletes flow worktrees holding ignored hand-offs (grok §1.2, §5).

## 5. Frozen baseline + structural-fit review: right core?
Yes: the only part with a checkable output, and nobody else does it (README finding 5). It fails, in order, by:
1. **Being ignored:** Explore/Plan subagents skip CLAUDE.md (frontier §Anthropic), so every brief must name its pages.
2. **Drift:** without a "resolves?" check and a self-edit guard, the yardstick rots or bends.
3. **Setup cost:** 15–20 rounds (topic-groups §4) get bulk-accepted, which loops back to Gloaguen.
4. **Reviewer noise:** false "deviation" verdicts lead to waived rules.

Measure the verdict's precision on labelled diffs, not only tokens.

## 6. Flow skills: part of it or a sibling?
**Sibling package, joined by an anchor contract.** Harness churn (Cursor→Grok, Gemini CLI retired, Antigravity workflows deprecated; flows risk 5, grok §5) runs on another clock than architecture, and decisions.md says "thin" and "doesn't ship other skills". pruner keeps the question round and writes the tailored project copy; the pool, `harness.md` and evals version separately. Lowest common denominator for all five:
- one session runs the phases inline in a `git worktree add` worktree;
- state lives in `.agents/handoff/<KEY>/` + a Status block mirrored to the ticket; commit at phase end;
- questions are numbered chat options, preset first, kept in the main session (subagents can't ask; orch §1, §4);
- `.agents/skills` + a `.claude/skills` symlink, a manual-only flag per tool, a description guard for Antigravity (flows §2.2, §3.2).

Extra worth having: one fresh read-only reviewer. The b′ split waits until Codex/OpenCode subagent working directories are verified (orch §8).

## 7. Map shape
Destination "spec with no decision left open" (map §Destination) is waterfall: "SKILL.md and references split" waits on 19 tickets. Cut to about 12 tickets:
- **First:** a prototype ticket. Hand-write the v1 baseline for Repo A + this repo, then run with/without evals + a tool-switch resume.
- **Merge:** Entry file + Owned pages + File layout · Thin loaders + AGENTS block · Review contract + Fan-out + Where checks live + Verdict record · Rule escalation + Page pruning → Fine-tune · DoD/DoR + Ladder · Harness matrix + Variants + Packaging · Depth dial + Flow loading profiles · Evidence gate → Core topics.
- **Drop:** Style-kit depth (mapping only).
- **Add:** inner-researcher brief · adopting existing flow docs / a fat CLAUDE.md · baseline self-edit guard.

## 8. Open questions
1. Prototype (hand-written baseline + eval) before more map work? (The map was consolidated first.) 2. Flow pool as a sibling package, pruner only proposing it? (Decided: three skills, pruner deploys `deliver` and `unticketed`; decisions.md.)
3. ~~"One topic per round" literal?~~ Decided: ≤4 low-stakes topics batched per call (decisions.md). 4. Source of −16–21% / uv 1.6x unverified: check the paper (`briefs/validate-open.md` Q1).
5. One reviewer by default, parallel fan-out opt-in? 6. ARCHITECTURE.md + index primer human-only (out of agent routing)?
