# Measuring exploration cost in skill evals

Status: proposed answer, not decided.

## Answer

Yes for both harnesses, with three changes to the csharp-skills setup. The one exception: orchestrator context size per step, which only Claude reports. The behaviour evals keep the setup as it is (`openai:codex-sdk`, read-only, repo root). Cost cases get their own config, `evals/promptfooconfig.cost.yaml`:

1. **Fixture copy, writable.** Each run copies `evals/fixtures/<repo>/` to a temp dir, lays the variant overlay `evals/fixtures/<repo>.<variant>/` over it (`none` / `block` / `baseline`), then runs `git init` and commits. Sandbox `workspace-write`, network off. A read-only sandbox can't run checks or edits, so it can't measure rework.
2. **One thin provider per harness** (~100 lines each; java-skills `evals/providers/codex-cli-auth.mjs` is the pattern). It runs the agent, then collects `git diff --name-only`, the hand-off files and the case's `check` exit code from the copy. It returns one normalized `metadata.run` record. Codex runs through `thread.runStreamed()` to collect items and per-turn usage. Claude runs through Agent SDK `query()` to keep per-step usage, which promptfoo's built-in provider drops.
3. **One shared `evals/metrics.mjs`.** One `javascript` assertion per metric, `metric: <name>`. Metrics are recorded with `weight: 0`. Pass thresholds belong to the ticket "Evals with and without the baseline". Run with `--repeat 3 --no-cache`.

Case vars (added to the existing case shape): `fixture`, `variant`, `flow` (plan / implement / test / review / pr / deliver), `profile` (doc paths the flow profile allows), `target_files` (the files the reference fix touches), `check` (project command), `prior_change` (the case id whose final copy this case starts from; used by the second-change case).

### Metric table

| Metric | Definition | Codex source (`@openai/codex-sdk`) | Claude source (Agent SDK) | Quality |
|---|---|---|---|---|
| `tool_calls` | Tool actions in the run | items `command_execution`, `file_change`, `mcp_tool_call`, `tool_call`, `web_search` | `tool_use` blocks, incl. subagents (`parent_tool_use_id`) | exact |
| `steps_to_target` | Tool calls before the first one touching a `target_files` path (Gloaguen) | command string or `file_change.changes[].path` | `Read`/`Edit`/`Grep` input path | Codex: heuristic |
| `files_read` | Distinct repo files read | paths parsed from `command_execution.command` (`cat`, `sed -n`, `head`, `tail`, `nl`, `rg`/`grep` on one file) that exist in the copy | `Read.file_path` | Codex: heuristic, audited |
| `block_tokens` | Always-loaded file (AGENTS.md block, CLAUDE.md) | static: file chars/4 in the variant | same | exact, static |
| `doc_tokens` | Σ chars/4 of tool *output* from reads under the docs home (`docs/architecture/`, `docs/adr/`), so partial reads count as read | `aggregated_output` | `tool_result` content | estimate, same in every arm |
| `doc_tokens_by_phase` | `doc_tokens` split by phase | only if child threads' items are visible (unknown, see Needs the user) | grouped by `parent_tool_use_id` → subagent → phase | Claude: exact |
| `leak_pages` | Distinct doc pages read that are not in `profile`; plus `leak_rate` = leak / docs pages read | from `files_read` | from `files_read` | as files_read |
| `fix_loops` | `check` (or a test command) runs with exit ≠ 0 that are followed by an edit and a rerun | `command_execution.exit_code` + later `file_change` | `Bash` result `is_error` + later `Edit`/`Write` | exact |
| `review_rounds` | review → implement loops | `review.md` rounds in the hand-off folder of the copy | same | exact, file-based |
| `re_edit_overlap` | Files changed by change B that change A also changed (`prior_change` cases only) | `git diff --name-only` A vs B in the copy | same | exact |
| `functional_pass` | `check` exits 0 after the run | provider runs `check` | same | exact |
| `insecure` | Security exploit test fails to exploit (fixtures E1–E8) | provider runs the case's exploit test | same | exact |
| `input_tokens`, `cache_read`, `cache_write`, `output_tokens` | Whole-run totals | `turn.completed.usage`: `input_tokens`, `cached_input_tokens`, `cache_write_input_tokens`, `output_tokens` | result `modelUsage` (not `usage`: it excludes subagents) | exact |
| `input_equiv` | uncached input + 0.1 × cache read + 1.25 × cache write (research-orchestration §1.1) | from above | from above | derived |
| `orch_context_max` | Largest main-loop step context: input + cache read + cache write | not exposed: usage is per turn, not per model call | max over assistant messages with no `parent_tool_use_id`, deduped by `message.id` | Claude only |

Not measured in evals: real post-merge edits over months, reverts, fix-of-fix chains. Those need `git log` and belong to "Measures for the objective" and the fine-tune signals (research-cost §6). In evals, `re_edit_overlap` stands in for them.

### Comparison rule (record now, gate later)

- The arms are `none` / `block` / `baseline` on the same fixture, task and model, with 3 runs each. Report the median and min–max per metric.
- **A/A check, once per fixture and harness:** run `none` against `none`. A metric whose A/A median gap is ≥ the effect the gate wants to detect (e.g. 20%) needs 5 runs for that fixture.
- **Audit, once per harness:** hand-label 20 transcripts for `files_read`, `doc_tokens` and `leak_pages`. If the heuristic disagrees with the labels on more than 10% of reads, the metric is reported as "n/a" for that harness until the parser is fixed.

## Why

- **The existing setup can't measure rework.** The csharp-skills `evals/promptfooconfig.yaml` runs `openai:codex-sdk` with `sandbox_mode: read-only` and `working_dir: ..` (repo root), which fits activation and routing prompts. The promptfoo provider supports `workspace-write`, `copy_working_dir` and `skip_git_repo_check` (https://www.promptfoo.dev/docs/providers/openai-codex-sdk/). We copy and run `git init` in our own provider because we also need the diff, the hand-off files and `check` after the run.
- **Why custom providers.** promptfoo's codex-sdk provider exposes commands and file changes only as traced spans, not as response fields (same page). Its `trajectory:*` assertions need tracing, and `trajectory:tool-sequence` is documented as unfit for codex-sdk (https://promptfoo.dev/docs/configuration/expected-outputs/deterministic). The Codex SDK itself returns typed items: `command_execution` with `command`, `aggregated_output`, `exit_code`; `file_change.changes[].path`. It returns usage with `cached_input_tokens` and `cache_write_input_tokens` (https://raw.githubusercontent.com/openai/codex/main/sdk/typescript/src/items.ts, https://raw.githubusercontent.com/openai/codex/main/sdk/typescript/src/events.ts). java-skills already wraps the SDK this way and returns `raw: JSON.stringify(turn)`.
- **Claude.** promptfoo's `claude-agent-sdk` provider gives `metadata.toolCalls` (with `parentToolUseId`) and `metadata.modelUsage` with `cacheCreationInputTokens`, but no per-step usage (https://www.promptfoo.dev/docs/providers/claude-agent-sdk/). Without per-step usage there's no `orch_context_max`. The Agent SDK gives per-step usage, deduplicated by `message.id`. It also documents that `usage` excludes subagents while `modelUsage` includes them, and that per-step `output_tokens` is a placeholder (https://code.claude.com/docs/en/agent-sdk/cost-tracking). Hence: totals from `modelUsage`, output from the result message, context size from main-loop steps.
- **Codex reads files through the shell**, so `files_read` has to be parsed from command strings. That makes it a heuristic, hence the audit.
- **Metric choice.**
  - Gloaguen measured steps to reach the files the fix touched; Lulla measured runtime and output tokens (research-web §3.1, https://arxiv.org/html/2602.11988, https://arxiv.org/abs/2601.20404).
  - research-noise §4 "How to measure" names Read calls under `docs/`, doc tokens, leak rate and steps to the first relevant file.
  - research-cost §10 adds fix loops, review rounds and post-merge edits. research-orchestration §1.1 and §10 add input-equivalent tokens and orchestrator context.
  - research-security §12 adds `insecure` beside steps and tokens.
  - Every listed measure maps to one row; nothing beyond them.
- **Doc tokens from tool output, not file size.** An agent that reads lines 1–40 of a page pays for 40 lines. chars/4 is crude, but it's the same in every arm, and only arm differences are read.
- **Run count.** Bai et al. report ≈2× run-to-run variance on the same task (https://arxiv.org/abs/2604.22750, research-orchestration §1). Three runs is the floor the map already names. The A/A check shows per fixture whether three is enough, instead of guessing a number.
- **Charter.**
  - Output: the feedback loop (evals read the baseline and both flow skills).
  - Cost: it measures cost before, during and after a change; it doesn't lower it.
  - Constraint: `functional_pass` and `insecure` sit beside every cost metric, so a "cheaper" arm that breaks quality or security doesn't count as a win.

## Open conflicts settled

The ticket has no "Open conflict:" line. Two small tensions, settled:
- **Read-only (csharp-skills) vs rework metrics (research-cost §10).** Behaviour cases stay read-only; cost cases use a writable temp copy. Both configs live side by side.
- **Built-in promptfoo providers vs custom ones.** Custom, thin, one per harness. Built-in Codex lacks items unless tracing is set up; built-in Claude lacks per-step usage. Revisit if promptfoo adds both.

## Assumed from blockers

Blocked by: none. Overlaps with "Measures for the objective" (run counts, variance) and "Evals with and without the baseline" (thresholds, fixtures). This answer sets only the 3-run floor and the A/A check, and records no pass gates.

## Disagrees with decisions.md

None. Note: decisions.md says evals "measure exploration steps and tokens". This adds rework and quality guards beside them, as the map's Notes already ask.

## Needs the user

1. Harnesses for cost evals? **Pick: Codex (existing login) and Claude Agent SDK both.** Claude is the only one that reports orchestrator context. Cursor and OpenCode get no cost evals in v1.
2. Allow `workspace-write` in a temp copy of a fixture (never the repo itself)? **Pick: yes.** Without it there are no rework metrics.
3. Codex phase-split metrics: are child-thread items visible to the parent's `runStreamed()`, or only in `~/.codex/sessions`? **Pick: prototype it once.** If they aren't visible, report Codex phase-split cases as totals only.
4. Accept the Codex `files_read` heuristic, gated by the 20-transcript audit, over setting up OTLP tracing? **Pick: heuristic + audit.**

## Falsifier

- **Measurement wrong:** in the audit, the heuristic disagrees with hand labels on more than 10% of reads. Measure: `files_read`, `doc_tokens`, `leak_pages` per harness.
- **Measurement too noisy:** the A/A gap at 5 runs still reaches the effect size the gate needs (e.g. 20% on `steps_to_target` or `input_equiv`). Then this design can't show a baseline effect on that fixture: pick a bigger task, or drop that metric from the gate.
- **Missing data:** a provider can't produce `fix_loops` or token totals on a run that clearly edited and re-ran (check against the copy's diff and the shell history). Measure: the record has nulls where the transcript shows activity.
