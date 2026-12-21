# Round 3: what is still open

Status: closed · 2026-12-19. Answers written into `../../decisions.md` (marked "round 3"). Round 1 (`../round-1/round-1.md`) answered every ticket's "Needs the user" list, and round 2 settled `docs/development/`, thin vendor files, the CI loop and branches. The items below are what's left, collected from round 1 "Still open", `decisions.md` ("still open" lines), `proposals/pruner/challenge.md` §Still open and `proposals/pruner/fit.md` §7. Each pick is the recommendation.

## Questions

1. **What counts as a "quality drop" for the release gate, and against what?** decisions.md §Evals: "no quality or security drop … The quality rubric is still open" (round 1 Q7, Person A).
   - Pick: no graded rubric. Quality = M-Q1 hidden tests pass (`functional_pass` C ≥ A − 1 task) + M-Q2 green before review (C ≥ A) + `insecure` C ≤ A. Comparator: arm `none` on the same `evals/cases/`, paired runs. Every measure is mechanical, so nobody has to judge "quality".
   - Alternatives: add a blind LLM-judge maintainability score (1–5, fixed prompt) as a fourth gate; or rubric scored by you on a sample.
   - From: evals-with-and-without-the-baseline §gates; measures-for-the-objective M-Q1/M-Q2.

2. **When is `/unticketed` at A2 dropped, given few A2 PRs?** Round 1 Q5 rule: "drop when worse on 2 of 4" (revert rate, fix-of-fix, review rounds, structural violations vs ticketed A2). Still open: is that fair with a small sample?
   - Pick: no verdict before 10 unticketed A2 PRs in a project. Before that, every revert or fix-of-fix on one becomes a fine-tune drift row (a human looks at it). From 10 on, apply "worse on 2 of 4". Below 10 the drift rows decide alone.
   - Alternatives: keep 2 of 4 from the first PR; or 1 revert drops it.
   - From: when-unticketed-work-needs-a-ticket; decisions.md §How the skill runs.

3. **Who settles disputed labels for judgment precision (≥0.8)?** Round 1 Q11 was written for 30 human-labelled diffs on fixture repos. Round 1 answer 10 dropped fixture repos for synthetic `evals/cases/`.
   - Pick: release precision is scored only on synthetic cases with planted ground truth, so nothing is disputed and nobody adjudicates. In applied projects a human override of a verdict isn't scored: it goes to fine-tune as a rule-wording drift row (round 1 answer 11).
   - Alternatives: keep a 30-diff human-labelled set beside the synthetic cases (you + blind agent, disputed kept as a third label).
   - From: measures-for-the-objective M-I1; round 1 answers 10–11.

4. **May the pruner skill ship helper scripts it runs itself?** Open in challenge.md §Still open 2 and fit.md §7.4. Downstream output stays markdown only (decided).
   - Pick: yes, read-only helpers in the skill's `scripts/` (trailer scan from `git log`, doc-token budget count, link/anchor check). They are never copied into the project. Each one also has a fallback in plain instructions for hosts that can't run it.
   - Alternatives: none in v1, instructions only; or helpers only inside `evals/`.
   - From: sdlc-architect fit §7; skill-md-and-references-split.

## Housekeeping (no question, applied with the answers)

- decisions.md §Purpose "Alignment … How is still open": round 1 took keeping-baseline-and-flow-skills-aligned as the pick (anchor contract, same-PR re-tailor, preflight). Replace it with one line pointing at that answer.
- challenge.md §Still open 1 (versioning deployed flow copies): settled by the same answer (template version as a drift row). Mark it resolved.
- README §Open decisions, security questions 1–4: settled in round 1 (T19a core with edge/datastore; a grep is `mechanical` only if it's already a runner task CI calls, otherwise a search hint on a `judgment` row; tolerant fields + DTO; exposed holes → restricted ticket, the rest dated DV-n). Replace the list with "none open".
- README §Research coverage: "Next research … no research yet" for the feedback loop is stale; all three tickets have answers.

## Your answers (round 3)

| # | Answer |
|---|---|
| 1 | **Pick.** Mechanical only, no graded rubric |
| 2 | **Pick.** No verdict before 10 unticketed A2 PRs; drift rows until then |
| 3 | **Pick.** Planted ground truth only; overrides go to fine-tune, unscored |
| 4 | **None in v1.** Instructions only; eval tooling stays in `evals/` |
