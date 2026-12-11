# Lead review of the follower notes

2026-12-11. Checked each note against the research in `docs/research/pruner/`. Not binding; `decisions.md` is.

Note on sources: the working tree has uncommitted edits to most files. Followers read the committed versions, so names like "Hurts solved", "Continuous needs a trigger" (`decisions.md`) and the "consolidate map first" decision (`HANDOVER.md`, now deleted) exist only in `HEAD`.

## 1. `notes-1-no-access.md`: don't use it

- Misreads pruner as a tool that judges skills in a skills repo (CORE/SHARPEN/PARK/CUT). Per `decisions.md` it writes a frozen architecture baseline into the project's own `docs/` and checks changes for structural fit.
- Contradicts the binding skill split: says pruner "does not implement delivery"; `decisions.md` says pruner deploys `deliver` and `unticketed`.
- Cause: the handover prompt assumes repo access. For a follower without it, use `briefs/validate-open.md`, which stands on its own.

## 2. `notes-2-own-pass.md`: reasonable, mostly repeats `review-notes.md`

- Close to `review-notes.md`: baseline before more tickets, Explore/Plan skip CLAUDE.md, Bugbot's single reviewer, self-edit guard, inner-researcher brief, map down to ~12 tickets.
- Own points: human owner benefits first (review-notes: reviewer first). Catches that review-notes still calls pruner a "one-time interview" while `decisions.md` makes it continuous.
- Small errors: "C-18 ≤13" (C-18 is 1 pointer + ≤10 deep links; ≤13 is C-50's critic column); "44 tickets" (README: 45).
- Questions are not new: Q1, Q3, Q4, Q5 = review-notes §8 Q1, Q5, Q6, Q4; Q2 is settled in `decisions.md`.
- Cuts the glossary engineering presets, the ops contract and the sociotech topic, which `decisions.md` keeps in scope. Postponing past v1 fits; cutting doesn't.

## 3. `notes-3-reassessment.md`: the strongest

Citations hold up against the committed files; nothing settled is reopened.

Adds:
- An assembly and reconciliation contract: confirmed agreements become baseline content and instructions in both skills; one owner per rule, flows route instead of copying policy. Not covered by `map-draft.md` §Not yet specified.
- Observed facts, inferred patterns, approved rules and unknowns kept apart; repeated bad code never promoted. A real risk of the as-is preset.
- Trigger gaps: squash/rebase drops the `Structural-delta:` trailer; human commits lack one. Fine-tune from `git log` trailers misses both.
- Biggest risk named: baseline, generated skills and agent behaviour diverge. Fine-tune reconciles all three outputs.
- A no-op re-run; unmanaged customizations preserved.
- Six new questions; Q1, Q2 and Q5 are the sharpest.

Weak spots:
- Drops the 20% question: "retain breadth, reduce depth" keeps setup, fine-tune and both skills end to end, defers little. The over-build risk (45 tickets, no baseline written) remains.
- Citation ranges too wide to check (e.g. research-orchestration §§3–8, research-cost §§3–6).
- "Semantically equivalent outputs" needs a definition or comparison method; "test … across all target harnesses" conflicts with its own Q4.
- Few concrete artefacts: no template, file names or example skills.

Lead picks for its questions (open for the user):
1. Manual edits allowed outside pruner-owned sections; fine-tune proposes on a branch, the human resolves conflicts.
2. Tailoring changes applicability, checks and approvers only; phase order stays fixed.
3. Fixtures: Repo A (existing agent flow, heavy setup) and this skill repo (near-empty).
4. Claude Code and Codex supported; Cursor/Grok, OpenCode, Antigravity experimental until the worktree-cleanup risk is checked.
5. A human approves every baseline or flow change; fine-tune lists structural commits without a trailer.
6. Open: current evals measure steps and tokens, not correctness.

## Open

- The "consolidate map first" decision lives only in the deleted `HANDOVER.md`; add it to `decisions.md` or it is lost to the next follower.
- The −16–21% and "uv 1.6x" figures are still unchecked against the Gloaguen paper (`briefs/validate-open.md` Q1).
