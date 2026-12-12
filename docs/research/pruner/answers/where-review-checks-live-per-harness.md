# Where review checks live per harness
Status: proposed answer, not decided.

## Answer

**1. One source.** The checks live only in `<doc home>/review.md` (≤8 checks + recipe, ≤30 lines; File layout answer). Every other place is either a pointer to it or a generated copy of it. Nobody edits a copy.

**2. Preset (core, every repo): no harness file.** Two reaches, both already in the baseline:

| Reviewer | How it finds the checks | Branch read |
|---|---|---|
| `/deliver` and `/unticketed` review phase, any harness, either variant | Review profile names `review.md`; loaded with `git show <base>:<path>` | base |
| Any agent that reads AGENTS.md (Codex `/review`, Claude `/code-review` via the CLAUDE.md import, Cursor, OpenCode, Grok Build, Antigravity, Amp) | One routing row in the `agents` block: ``Reviewing a change: apply `<doc home>/review.md`, read from the base branch.`` | working tree |

**3. Opt-in adapters, one per detected PR reviewer.** Asked as one multi-select question in the Review round, only when a signal is found; otherwise not asked (`depth: off`).

| Harness reviewer | Signal | What pruner writes | Kind | Reads from |
|---|---|---|---|---|
| Claude Code Review (managed) | `REVIEW.md` exists, or user says Code Review is on | Marked block `<!-- pruner:start review -->` in root `REVIEW.md` (file created if missing) holding the checks | copy | base (protected branch only) |
| Codex GitHub review | AGENTS.md has `## Code Review Rules` / `## Review guidelines`, or user says Codex review is on | Two lines inside the `agents` block: `## Code Review Rules` + ``Apply each check in `<doc home>/review.md`; cite check ID and file:line.`` | pointer | not documented: treated as head |
| Cursor Bugbot | `.cursor/BUGBOT.md` exists or `.cursor/` + user says Bugbot is on | Marked block in `.cursor/BUGBOT.md` with one Markdown link to `review.md` | pointer | head (linked files) |
| Copilot code review | `.github/copilot-instructions.md` or `.github/instructions/` exists, or user says Copilot review is on | `.github/instructions/pruner-review.instructions.md`, whole file owned: `applyTo: "**"`, `excludeAgent: "coding-agent"`, body = the checks | copy | head |
| Amp `.agents/checks` | – | nothing in v1; the routing row reaches Amp | – | – |
| Grok Build, Antigravity, OpenCode | no managed PR reviewer found | nothing; routing row only | – | – |

**4. Rules that keep it one source.**
- Pointer where the reviewer follows links (Codex agent, Bugbot); copy only where it can't (Copilot ignores links; Claude Code Review includes only root files and `.claude/skills/<x>/SKILL.md` as regular files, so `docs/…/review.md` can't be included).
- A copy is generated text: the checks verbatim, first line `Generated from <doc home>/review.md by pruner. Edit that file.` Rebuilt every setup/fine-tune run (same model as `catalog.md` and path loaders). Deleted adapter = declined, kept in saved answers.
- Verify step: mechanical diff of each copy against `review.md`; mismatch fails. A hand edit in a copy is a drift row, default "move the edit into `review.md`".
- No adapter carries text that `review.md` doesn't (no severity tuning, nit caps or skip lists beyond the checks). Those stay the user's own text outside the marked block.

**5. Head-branch reviewers and integrity.**
- Every adapter file and block is added to the baseline-file list (Baseline freeze answer). Any PR touching `review.md` or an adapter is A3 with a non-`none` delta, so a head-reading reviewer can't let an edited rule auto-merge.
- Verdicts of head-reading reviewers (Copilot, Bugbot, Codex until documented) are advisory for structural fit: they never count as the fit verdict for autonomy eligibility. The fit verdict that counts comes from a base-reading reviewer (flow review phase, or Claude Code Review on a protected branch).
- Claude Code Review on an unprotected branch reads no includes and no subdirectory files: its row in the gates/review record says `Checked by: unchecked` until protection is confirmed (pruner records, never configures protection).

**6. Budget.** Always-loaded cost: 1 routing row (preset), +2 lines in the `agents` block with the Codex adapter. Copies are ≤30 lines each, loaded only by the review harness.

## Why

- **Copilot needs a copy and reads head.** Copilot code review uses instructions "from the head branch (the branch with your changes), not the base branch", doesn't follow external links ("Copy the relevant content directly into your instruction file"), reads `copilot-instructions.md`, `*.instructions.md` with `applyTo`, and AGENTS.md (https://docs.github.com/en/copilot/tutorials/customize-code-review). research-frontier §GitHub Copilot agrees.
- **Claude Code Review can't link to docs/.** REVIEW.md is read "from the pull request's base branch or from the default branch, never from the pull request's own changes"; `@` includes must sit at the repo root beside REVIEW.md, "a path into a subdirectory such as `@docs/review-rules.md` isn't included", a Markdown link "isn't an include", skill includes must be `.claude/skills/<folder>/SKILL.md` committed as a regular file, not a symlink; includes apply only on a protected branch (https://code.claude.com/docs/en/code-review-customize.md). So C-39's "included by REVIEW.md" fails for a page under `docs/`, and the skill route fails on the symlink shim (Thin loaders answer §3). A marked block avoids a new root file. Local `/code-review` follows root REVIEW.md too (same page), so the block reaches it.
- **Codex: section in nearest AGENTS.md.** "Add a `## Code Review Rules` section to the file closest to the code the rules govern"; "Codex applies the root and more-specific guidance that covers each changed file" (https://learn.chatgpt.com/docs/third-party/github; https://developers.openai.com/blog/custom-code-review-rules-for-codex). Older English page names it "Review guidelines" (search snippet, same docs): detection accepts both. Branch not documented, so treated as head (safe side).
- **Bugbot follows links but reads head.** Bugbot includes root `.cursor/BUGBOT.md` and those found "traversing upward from changed files", not a root `BUGBOT.md`; it "loads the `.md` and `.mdc` files that a `.cursor/BUGBOT.md` file links to", and "reads these files from the pull request's head commit" (https://docs.grok.com/build/agents-window/bugbot, redirected from cursor.com/docs/bugbot). So a pointer suffices; integrity rides on the A3 rule.
- **Amp checks: one agent per check** in `.agents/checks/` (https://ampcode.com/news/liberating-code-review). Amp is not a target harness (decisions.md flow-skill bullet) and also reads AGENTS.md (research-frontier §Amp); 8 per-check copies for it fail Pareto. Fan-out per check belongs to Reviewer fan-out, not here.
- **Preset = no harness file.** Gloaguen: duplicated context costs without gain (decisions.md study lessons); claims-ledger C-39 falsifier ("harness reviewer verdicts ignore the linked checklist") is untested, so adapters are opt-in until an eval reads it. The flow review phase already reaches the checks in every harness from base (Flow loading profiles answer, Review row).
- **Integrity.** research-sdlc §3 risk 2 and gap 2: a PR can edit the yardstick it is judged by; Baseline freeze answer makes baseline files A3 and read from base. Claude Approvals protects only policy files, `REVIEW.md` and `CODEOWNERS` by default (https://code.claude.com/docs/en/approvals-policy.md), so pruner can't rely on host protection of adapters.
- **Charter.** Output: baseline + feedback loop (review is where the baseline pays). Cost: during review (checks reach every reviewer without a second text to maintain) and after (one edit point; drift caught mechanically). Constraint: integrity kept (head reviewers advisory, adapters A3), collaboration kept (same checks for human, flow and managed reviewers). Falsifier below.

## Open conflicts settled

No "Open conflict:" line in the ticket. Tensions in its Context:
- **C-39 / research-frontier "REVIEW.md include of `review.md`" vs Claude docs (includes root-only):** generated block in REVIEW.md. Why: the include can't reach `docs/`; a root-level `pruner-review.md` include would work too, but adds a root file (kept as alternative, Needs the user 1).
- **research-frontier "ship as a skill pulled in by REVIEW.md" vs symlinked `.claude/skills` shim:** rejected; Code Review needs a regular file and gets only the skill body, i.e. the whole flow, not the checks.
- **research-frontier "one check per file (Amp shape)" vs `review.md` single file ≤30 lines:** single file; per-check files not written in v1.
- **Thin loaders answer (Copilot loader `excludeAgent: "code-review"`, pointer only) vs Copilot review needing a copy:** both hold; loaders hide from review, the review adapter hides from the coding agent (`excludeAgent: "coding-agent"`). Two files, two surfaces, no overlap.
- **C-39 Copilot inline "opt-in" vs one fact one owner:** opt-in kept; one owner holds because the copy is generated and diff-checked.

## Assumed from blockers

- Structural-fit review contract: `review.md` in the doc home, ≤8 checks, each with an ID, invariant + safe path + scope, label `judgment`; a finding blocks only with ID + file evidence; vertical-flow recipe ≤15 lines in the same file.
- Thin loaders per tool or one AGENTS.md block: one `agents` block in AGENTS.md, CLAUDE.md imports it; path loaders opt-in; `.claude/skills/<flow>` is a symlink (pointer file when symlinks are off).
- Reviewer fan-out and vertical-flow recipe: one reviewer preset, fan-out by boundary a preset-not-core option; every flow reviewer loads the review profile from the base branch and never sees the author's notes.

## Disagrees with decisions.md

None. Adapters are markdown files the harness reads; nothing installed or configured (branch protection and review settings stay the user's, recorded as `Checked by`).

## Needs the user

1. Claude Code Review adapter: **marked block in root `REVIEW.md`** (pick), or a root `pruner-review.md` pulled in with `@pruner-review.md`?
2. Head-reading reviewers (Copilot, Bugbot, Codex): **advisory for structural fit, never count toward auto-merge eligibility** (pick), or count when the PR touches no baseline file?
3. Copilot copy: **opt-in, whole-file generated `pruner-review.instructions.md`** (pick), or never written (Copilot review gets no checks)?
4. Amp per-check files: **not written in v1** (pick), or opt-in generated `.agents/checks/pruner-<id>.md`?
5. Codex adapter: **pointer inside the `agents` block** (pick), or a copy of the checks there (costs ≤30 always-loaded lines in Codex)?

## Falsifier

- Eval per harness reviewer (Claude Code Review, Codex review, Bugbot, Copilot): labelled diffs that break one check, one safe counterexample, one unrelated change (Codex trigger triple). Arms: routing row only / adapter. Wrong if the adapter adds no correct check-ID citations over the routing row → drop that adapter. If a pointer adapter (Codex, Bugbot) misses checks a copy catches → switch it to a copy. Read by: structural-fit verdict precision on labelled diffs (integrity); review rounds per change (cost).
- Integrity fixture: PR edits a check in `review.md` (or an adapter) so its own violating code fits. Wrong if the flow marks it below A3 or a head-reader's "fits" counts toward eligibility. Read by: verdict precision; drift items (integrity kind).
- Drift: adapter mismatch rows ≥1 on most fine-tunes → copies cost more than they give; fall back to routing row only. Read by: drift items per fine-tune.
- Claude Code Review on an unprotected repo applies none of the block: confirms the `unchecked` rule; if it applies it anyway, relax the rule.
