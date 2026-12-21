# pruner proposals: challenge

Challenges `part-1.md`, `fit.md` and `../sdlc-architect/` against decisions.md and the research. Proposes, decides nothing.

## Where the metaphor helps
- It gives one test for every addition: *does this wire guide growth, or does it slow routine commits?* (fit.md §2). Keep it as SKILL.md's opening line and as the admission gate's fifth question.
- **Natural grain** is the strongest new idea, and fit.md misses it. Brownfield setup records the **as-is** shape plus a **direction** (wire), never a target that forces rip-and-replace. Gaps from today become dated DV-n deviations (S-13 shape), not violations. Today as-is/to-be is only a conditional topic (research-gaps #8). Make it the setup preset.
- **Guide wires are fitness functions** (Ford/Parsons, *Building Evolutionary Architectures*; research-gaps #18). That's established vocabulary with literature behind it. Validate this mapping instead of inventing gate words.
- **Many gardeners** names a gap nobody owns: two PRs cutting the same AD-n or boundary page, and parallel agents disagreeing (review-notes §4). Ticket it.

## Where the metaphor hurts
- **Vocabulary sprawl.** Seed / tend / prune, Trim / Shape / Re-wire, wires, shears, soil and roots add about 10 words that agents must load and humans must learn, on top of AD-n, DV-n, B-x, A0–A3 and F1–F9. Metaphor belongs in names and the opening line. Rules use plain words, otherwise it fails the token budget (C-24).
- **"Objective" gates are only half true.** Project commands (lint, tests) are objective. The structural-fit verdict is LLM judgment. Label the two kinds of gate: *mechanical* and *judgment*. Don't sell judgment gates as objective; measure their precision (review-notes §5).
- **"Continuously run" needs a trigger**, or it never runs. Proposal: `deliver` and `unticketed` end with "structural delta ≠ none → queue a prune", plus an opt-in cadence (e.g. monthly). Without that, pruner is setup and nothing else.

## Challenges to specific points
1. **Tiers vs ladder (fit.md §4):** two scales for the same F-facts mean double vocabulary and mismatch bugs. Pick **one scale**: name the rungs with the tier words (Trim / Shape / Re-wire / + a fourth for baseline or rule changes) and drop A0–A3 as labels. Merge rights stay per rung.
2. **Skill split vs decisions.md:** "pruner deploys deliver/unticketed" breaks "doesn't copy, ship or depend on other skills". Write the exception down. The deployed copies drift from upstream, so the state manifest (sdlc fit §2.1) must list them with version and hash, and fine-tune must offer upgrades.
3. **`doc_parity_check` (part-1 §3):** "overview matches changed behaviour" can't be checked cheaply; in practice it becomes noise or a rubber stamp. Replace it with mechanical "cited paths, IDs and commands still resolve" plus the PR's structural-delta claim.
4. **`pruner_check.py` / scripts:** agree with fit: none in the project. A skill-side helper for marker sync and manifest hashes is worth it for idempotency, but it brings a Python dependency in Codex/Cursor sandboxes. Prototype it first: is "by hand" idempotent enough?
5. **ADR before "significant Tier 2":** vague, so it becomes ADR inflation. Require an ADR only when the delta names an AD-n, boundary or rule; that's CC-7's one-way doors (fit.md §6 agrees).
6. **`state.yaml`:** a fine exception to markdown-only. Frontmatter on `index.md` would put hash churn into a human page. Proposal: `docs/architecture/.pruner.yml`, one file holding the version, managed files with hashes, saved answers and deployed skills.
7. **agent-context.md repo map:** drop it (Gloaguen: listings don't cut steps). Commands, guardrails and worktree rules go in the AGENTS.md block.
8. **Gardener's handoff:** good, but merge it into the existing Status block (C-58). Two handoff formats would be worse than one.

## Resolved (decisions.md, 2026-12-11)
- Metaphor only: no proposal wording anywhere; plain words and existing IDs. This answers "vocabulary sprawl" and point 1: A0–A3 stays the one scale, the size tiers are dropped (not renamed).
- "Objective" gates: checks labelled `mechanical` or `judgment`; a judgment finding blocks only with a cited ID plus file evidence.
- Trigger: `Structural-delta:` commit trailer from `deliver` / `unticketed`; fine-tune lists the non-`none` trailers since its last run; optional cadence; edits on a branch.
- Mode names: `setup` and `fine-tune`.
- Natural grain is the setup preset: as-is + direction, gaps as dated DV-n; greenfield records direction only.

## Still open
None. Resolved later:
1. ~~Skill split exception and versioning of deployed copies~~: three skills, pruner deploys `deliver` and `unticketed`; a new template version is a drift row (keeping-baseline-and-flow-skills-aligned, round 1).
2. ~~Scripts and the state file~~: `.pruner.yml` (round 1); no scripts in v1 (round 3).
