# Follower notes 2: own pass with repo access

Kept as received (2026-12-11). Section names it cites ("hurts-solved", HANDOVER) refer to the committed versions of `decisions.md` and `HANDOVER.md`. See `lead-review.md` §2.

---

# Follower notes — pruner (own pass, 2026-12-11)

Read: decisions.md (binding), HANDOVER, README, map-draft (full), claims-ledger (admission + C-1–C-50), research-noise (head), proposals/pruner/fit.md §3–5. Previous follower-notes.md treated as prior view, not truth.

## 1. What it is, who benefits first
A continuous meta-skill that freezes a thin baseline (as-is shape + direction, AD-n, placement, mechanical checks) so any later change can be judged for structural fit without re-deriving architecture. **Human owner benefits first** (maintenance load, override rights). Reviewer second (checkable verdict). Agent third (routing is still the untested hypothesis). Disagree with prior notes §1 (reviewer-first) and README "agent work cheaper" framing: decisions.md continuous + natural-grain + human-confirmed puts the owner in control.

## 2. Ship next week (~20%)
Keep:
- Setup that writes as-is boundaries table (Owns/Does NOT own) + AD-n with Checked-by + quality-gates table (mechanical vs judgment) (decisions natural-grain, C-4, C-6).
- Structural-fit checklist (≤8 checks, judgment blocks only with ID+evidence) + Structural-delta trailer (decisions hurts-solved).
- Minimal AGENTS.md block: commands + ≤5 routing rows (C-18).
- pruner deploys deliver + unticketed (decisions skill-split); both write the delta trailer.
Cut/postpone: style-kit depth, glossary engineering presets (G-1 vs C-1), ops contract, sociotech D1–D6, mini-ATAM, full harness matrix, fan-out, observe/incident flows, depth dials, Pareto-25 numerology.

## 3. Over-built / weak / not bet-on without eval
- 44 tickets before one real baseline written (map-draft). More consolidation is the wrong next step.
- Contradictions: AGENTS block budget (C-18 ≤13 vs C-50 four command lines), frontmatter keys, "one topic per round" vs ≤4 batched (decisions).
- Weak: Gloaguen "testing out −16–21%", "uv 1.6x" appear in decisions but not clearly sourced in research files; Lulla numbers from summary. Routing (C-19) explicitly untested. C-24 ≤2k invented. Parallel reviewer gains (C-36) contradicted by Bugbot moving to one agent.
- Prior notes over-weight one-time interview; decisions make it continuous.

## 4. Missing day-one / first re-run
- Concrete baseline template a human fills in <15 min + one worked example on Repo A.
- Explicit "frozen" contract: version, who may edit baseline files, self-edit guard (agent PR editing the yardstick).
- Inner-researcher brief (decisions starts with it; map "Not yet specified").
- How bulk-accepted presets avoid becoming the generated files Gloaguen penalises.
- Re-run: resolve check for cited paths/IDs/commands; fine-tune from Structural-delta trailers (decisions already decides the trigger).

## 5. Frozen baseline + structural-fit: right core?
Yes. Failure order: (1) ignored (Explore/Plan skip CLAUDE.md — briefs must name pages), (2) baseline drift or self-approval, (3) setup tax that gets bulk-accepted, (4) judgment noise. Measure precision on labelled diffs, not only tokens.

## 6. Flow skills: part of pruner or sibling?
Part of the deliverable set, not inside pruner. decisions.md skill-split is binding: pepperize/skills ships pruner + deliver + unticketed; pruner deploys the two. Disagree with prior notes treating them as pure sibling package. Orchestrator needs only: worktree, Status block + .agents/handoff, numbered chat questions (subagents cannot ask), one writer. Full matrix across 5 tools is later.

## 7. Map shape
Too wide. Merge/drop to ~12: prototype (hand-write baseline for Repo A) first. Merge Entry+Owned+Layout, Review contract+Verdict+Where checks, DoD+Ladder, Harness variants+Packaging. Drop Style-kit depth (mapping only), glossary, ops, sociotech until after v1. Add: baseline self-edit guard + inner-researcher brief.

## 8. Questions
1. Prototype first (hand-written baseline + one eval) before more tickets?
2. Confirm skill-split: pruner deploys deliver/unticketed, no tend mode?
3. One reviewer by default, fan-out opt-in?
4. ARCHITECTURE.md + index human-only (out of agent routing)?
5. Source of the −16–21% / uv numbers — your reading of the paper?
