# Reviewer fan-out and vertical-flow recipe
Status: proposed answer, not decided.

## Answer

1. **Where the recipe lives.** In the baseline, as `review.md#recipe` (≤12 lines above the ≤8 checks). The hops in it are filled in with the project's own layers from the placement table. Both flow variants, `/code-review`-style reviewers and human reviewers cite `review.md#recipe`. Flows don't copy it (one fact, one owner).
2. **The recipe** (preset text; `<…>` gets tailored at setup):
   ```text
   0. Input: diff from the merge base, ticket AC, plan's structural-delta line. Not implement.md, not the author's chat.
   1. Read baseline pages as of the merge base. A diff that edits them is judged as "needs rule change", never used as the yardstick.
   2. Run the `review` command line, diff-scoped. Cite failing checks by task name. Don't re-check what a tool proves.
   3. Name each entry point the diff touches (route, handler, job, consumer, CLI) via the placement table.
   4. Walk <entry → application → domain → adapter → data>, one hop at a time, only along paths the diff touches.
   5. At each hop: owning boundary (Owns / Does NOT own), dependency direction (AD-n), placement row, DV-n in force.
   6. Read whole changed functions, not hunks. Grep one hop out for callers of changed signatures.
   7. At data: migration/schema compatibility, transaction and idempotency rules (AD-n) for that store.
   8. Then what checks can't see: new dependency, tests deleted/skipped/weakened, suppression or threshold added, gating job removed.
   9. Verdict per review.md#verdict. A blocking finding needs ID/gate/DoD row/repro + file:line + failure case; else advisory.
      Findings outside the diff become follow-up tasks.
   ```
3. **One reviewer or fan-out.** The preset is **one fresh, read-only reviewer** that walks the whole recipe across all touched boundaries. Fan-out is conditional:

   | Condition | Review shape |
   |---|---|
   | A0, or A1 with one boundary | One reviewer (fresh subagent if the harness has subagents, else same-session, logged) |
   | ≥2 touched boundaries that have pages, **and** rung ≥ A2 | Fan-out: one reviewer **per touched boundary**, max 4. More than 4 → stop and propose a split (DoR one-boundary rule) |
   | Any rung, ≥2 boundaries, combined Review load > 2k tokens per profile row | Fan-out per boundary (keeps each load within the `flows.md#review` budget) |
   | Never | One reviewer per check. Standing or persistent per-boundary agents. A reviewer that writes code |

4. **Fan-out mechanics** (harness variant only):
   - **Segment:** each reviewer gets the diff filtered to its boundary's `applies_to` globs, plus the Review profile for that boundary. It walks only its own hops.
   - **Seams:** a cross-boundary call is owned by the **caller's** boundary reviewer. It checks the dependency-direction AD-n and the interaction line, so no edge falls between segments.
   - **Merge:** the orchestrator merges mechanically. Findings are deduped by (ID, file:line). Verdict = worst (needs rule change > deviation > fits). Structural delta = union of IDs. Rung = max. Failing check names = union.
   - **Verifier:** one fresh subagent re-checks **only the blocking findings** against the code. Each one it can't reproduce from its cited evidence is demoted to advisory. No verifier for the single-reviewer shape: there, step 9's evidence rule does that job.
5. **Writer and rounds.**
   - Only the single writer (the implement subagent, resumed) fixes.
   - The writer may dispute a blocking finding, with file evidence, in `implement.md`. The round-2 reviewer rules on the dispute; if it's still disputed, the human decides.
   - ≤2 review rounds (CC-3). Round 2 reads round-1 `review.md` plus `git diff <round1-sha>..HEAD`, and checks only the round-1 blocking findings and that new diff. Where the harness can resume, the same reviewer is resumed for round 2.
   - Still blocking after round 2 → escalate (HITL in the orchestrator).
6. **What each reviewer loads:**
   - Load: the `flows.md#review` row (`review.md`, the AD-n/P-n/DV-n rows cited via `applies_to`, the touched `boundaries/<b>.md`), resolved into the four-line brief.
   - Never: `implement.md`, plan details beyond AC and delta, other boundaries' pages, the author's conversation.
   - Return: ≤1.5k tokens.
7. **Unharnessed variant** (plain steps, same gates, same `review.md` hand-off):
   - The same session starts the review phase only after `implement.md` is written.
   - It writes `Reviewer: same-session` in `review.md`.
   - It re-reads the diff from git, not from memory, and follows the recipe one boundary per section, in order. No fan-out, no verifier.
   - At rung ≥ A2, deliver waits for a non-author review (a human, another session or a hosted reviewer). The author never approves its own work.
8. **`review.md` hand-off shape** (contents only; where it persists belongs to the review-verdict-record ticket):
   - Header: verdict · structural delta · rung · checks run / failing · reviewer shape (`same-session` / `fresh` / `fan-out N + verifier`) · round.
   - Then one row per finding: blocking|advisory · ID/gate · file:line · failure case · segment.

## Why

- **Recipe = navigation plus a baseline overlay.**
  - Google says look at the main parts first, then the rest in logical order (https://google.github.io/eng-practices/review/reviewer/navigate.html). Its "What to look for" covers design, functionality and tests (https://google.github.io/eng-practices/review/reviewer/looking-for.html). MS reads changed lines in logical order with full files, and lets automation own style (https://microsoft.github.io/code-with-engineering-playbook/code-reviews/process-guidance/reviewer-guidance/).
  - The vertical walk is that logical order, made concrete by the placement table (research-quality-gates §6; C-52 core).
  - Charter: serves the baseline and both flows. It lowers review cost during the change (no re-deriving the architecture) and keeps integrity: every hop checks a cited ID.
- **Check output first** (step 2): tools prove what they can, and agents only get diff-scoped findings (research-quality-gates §5). Claude Code Review skips "anything CI already enforces" (research-frontier §Anthropic).
- **Baseline from base** (step 1): Claude Code Review reads REVIEW.md "from the base or default branch and never from the pull request's own changes" (https://code.claude.com/docs/en/code-review). Copilot reads from the PR head (research-frontier "Disagreements"). Without this rule, a diff could rewrite its own yardstick (review-notes §4 self-edit guard).
- **One reviewer by default.**
  - Bugbot's first design ran 8 parallel passes with majority vote plus a validator. Moving to one agentic reviewer gave "their largest gains": resolution rate went from 52% to over 70%, and resolved bugs per PR from ≈0.2 to ≈0.5 (https://cursor.com/blog/building-bugbot).
  - Multi-agent systems use ≈15× the tokens of chat. Also: "most coding tasks involve fewer truly parallelizable tasks than research" (https://www.anthropic.com/engineering/multi-agent-research-system).
  - Review is already ≈59% of tokens (Salim, https://arxiv.org/abs/2601.14470; research-orchestration §2). Fan-out multiplies the largest cost line.
- **Fan-out kept for wide, risky diffs.**
  - Claude Code Review runs several finders in parallel, then verify, dedupe and rank (https://code.claude.com/docs/en/code-review). Cognition: read-only parallel contributors work, single-threaded writes (https://cognition.com/blog/multi-agents-working).
  - The split is by boundary, not by check: the per-task budget is per boundary (`answers/flow-loading-profiles.md` cell rule; topic-groups §5, review ≈1.95k per boundary). A per-check split reloads the same diff 8 times, which is Bugbot's dropped design. research-orchestration §5 already limits parallel reviewers to A2.
- **Verifier only on blocking findings:** precision over recall (OpenAI; Anthropic "a reviewer asked to find problems will always find something", research-frontier §Anthropic; CC-4). Re-checking advisories costs tokens and never changes the gate.
- **Writer filters, rounds capped:** Cognition has the coder filter findings with its fuller context. Repo A's review ≤2 loops and fresh review without `implement.md` (`docs/agents/steps/review.md`, orchestration.md) are kept.

## Open conflicts settled

- **C-36 (one reviewer per check or boundary) vs S-7 (no standing agent per boundary, one writer per story):**
  - Both hold once scoped. S-7 forbids *standing* per-boundary agents and parallel *writers*. Fan-out reviewers are ephemeral, read-only, spawned per review round from the diff, and gone after it.
  - Pick: per **boundary** (never per check), conditional on ≥2 boundaries and A2+ or budget overflow. One writer fixes.
  - Ledger effect: C-36 becomes "conditional preset, per boundary". S-7 is unchanged.
- **Merging verdicts (unstated in research):** a mechanical merge by the orchestrator plus a verifier on blocking findings only. There is no voting: Bugbot dropped majority vote, and voting needs N passes over the same segment.
- **Recipe home: flow skill vs baseline:** baseline `review.md#recipe`. The hops are project-specific, and non-flow reviewers (humans, hosted bots via includes) need it too.

## Assumed from blockers

- Structural-fit review contract: `review.md` holds ≤8 checks and `#verdict` (fits / deviation / needs rule change, delta, cited IDs, failing checks, file evidence, rung). Blocking per CC-4.
- Flow loading profiles: `flows.md#review` row as in `answers/flow-loading-profiles.md`. ≤2k tokens per boundary, `review` command line, four-line brief.
- Harness and unharnessed flow variants: model b′, with HITL inline in the orchestrator and AFK subagents in the story worktree (C-59, C-73). The unharnessed variant runs every phase inline, writes hand-off files before the next phase and logs same-session review.

## Disagrees with decisions.md

None. decisions.md allows "one of many parallel review agents". This keeps that, but makes it conditional rather than the default. Step 9 widens "cited ID" to ID/gate/DoD row/repro (CC-4), as the Structural-fit review contract ticket already proposes.

## Needs the user

1. One reviewer as preset, fan-out conditional? **Pick: yes.** Alt: fan-out on every multi-boundary diff.
2. Fan-out trigger is ≥2 boundaries with pages **and** A2+ (or budget overflow), cap 4? **Pick: yes.** Alt: ≥2 boundaries at any rung.
3. Recipe lives in `review.md#recipe`, not in the flow skills? **Pick: yes.** Alt: generic recipe in the flow skill, hops in `structure.md`.
4. Verifier re-checks only blocking findings, and only in fan-out? **Pick: yes.** Alt: verifier on every review.
5. Unharnessed at A2+ waits for a non-author reviewer before deliver? **Pick: yes.** Alt: same-session review logged at any rung.

## Falsifier

- **Fan-out (C-36):** labelled multi-boundary diffs, one reviewer vs per-boundary fan-out + verifier. Measure: accepted findings per token, structural-fit verdict precision (README measures: integrity, cost). If fan-out finds no more accepted blocking findings at ≥2× tokens → drop fan-out. If one reviewer misses cross-boundary violations that fan-out catches → lower the trigger.
- **Recipe (C-52):** N parallel reviewers on the same diff, recipe vs free-form. Measure: verdict agreement and false-positive rate (README measures: integrity). If there's no gain → cut the recipe to steps 0–2 and 9.
- **Seams:** a labelled cross-boundary violation missed by every segment reviewer → the caller-owns-edge rule fails; use one reviewer for seams.
- **Unharnessed:** same-session verdict precision well below a fresh reviewer's on the same diffs → require a fresh reviewer at A1 too. Read from evals.
- **Round cap:** escalations at round 2 that the human mostly answers with "continue" (CC-3 falsifier, read from hand-off files) → raise the cap.
