# Follower notes 1: first pass without repo access

Kept as received (2026-12-11). The follower had no access to `docs/research/pruner/`; see `lead-review.md` §1 before relying on it.

---

# Follower notes — pruner (first pass)

No access to `docs/research/pruner/` (repo private/404). Notes based on prompt + public analogues (scope-pruner, mattpocock/skills wayfinder). No settled claims from prior session treated as binding.

## Goal in my words
Pruner is a meta-skill that keeps a skills repo (or any multi-skill project) from accreting breadth faster than depth. It freezes a baseline of what the project is for, then reviews proposed or existing skills/flows for structural fit: keep/sharpen/park/cut. Primary beneficiary is the human owner who must live with the long-term maintenance load. Agent and reviewer benefit only secondarily (cleaner context, fewer false paths). Disagree with any framing that puts agent convenience first.

## Ship next week (keep ~20%)
Keep:
- Frozen baseline artifact (vision + primary loop, ≤1 page)
- Structural-fit verdict vocabulary (CORE / SHARPEN / PARK / CUT) + short rationale
- Read-only review mode that emits a ledger entry
- Minimal wayfinder-style map index (single issue or file that only gists + links)

Cut/postpone:
- Full orchestrator model across 5+ runtimes
- Flow skills (`/deliver`, `/unticketed`, …) as first-class citizens
- Automated re-run/patrol loops
- Detailed cost/drift models
- Cross-tool adapters

## Over-built / weak / not bet-on without eval
- Any claim that a particular orchestrator pattern "works across Claude Code, Codex, Cursor/Grok Build, OpenCode and Antigravity" without runtime-specific evals.
- Elaborate map shapes before a single real ticket has been resolved end-to-end.
- Assertions about drift detection or cost savings (no numbers, no before/after).
- Treating prior research notes as evidence rather than hypotheses.

## Missing for day-one / first re-run
- Concrete baseline template a human can fill in <15 min.
- One worked example of a real skill being pruned (verdict + ledger line).
- Explicit "who invokes, when, with what inputs" contract.
- Escape hatch: how a human overrides a CUT without fighting the skill.
- Re-run: what "stale" means and how the baseline itself is updated.

## Frozen baseline + structural-fit: right core?
Yes, as the kernel. Failure modes in practice, ranked:
1. Being ignored (skill exists but no one runs it before adding a skill).
2. Drift of the baseline itself (never revised, becomes cargo-cult).
3. Cost (review tax higher than the accretion it prevents).
4. Over-formalism that makes SHARPEN feel like rejection.

## Flow skills: part of pruner or sibling?
Sibling. Pruner judges whether a flow skill should exist or stay; it does not implement delivery, ticketing, or unticketed work. Orchestrator needs only: (a) a stable place to read the baseline, (b) a way to append a ledger entry, (c) no assumption of a shared runtime or shared memory. Everything else is adapter work that belongs elsewhere.

## Map draft shape for wayfinder
Prefer the simplest index: one map artifact that lists open decisions and links to the tickets that hold the real text. Merge anything that is "research notes" into existing tickets; drop pure process tickets that do not change a decision. First ticket should be "write and freeze the baseline" — nothing else is meaningful until that exists.

## Questions before going further
1. Who is the actual first user of pruner (you, a team, external skill authors)?
2. Is the baseline allowed to live outside the repo (Notion, issue, AGENTS.md)?
3. What does "success" look like after 30 days — fewer skills, higher depth, or something measurable?
4. Do you want pruner to be invocable by agents by default, or human-only until proven?
5. Can I get read access to the existing research files, or should I continue from the prompt alone?
