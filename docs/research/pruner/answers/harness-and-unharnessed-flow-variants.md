# Harness and unharnessed flow variants
Status: proposed answer, not decided.

## Answer

**1. Shape: one flow file, one harness file.** Each flow is one tool-neutral `SKILL.md` whose numbered steps are the unharnessed variant (C-56). The harness variant is that same file plus one repo file, `docs/agents/harness.md` (≤30 lines, detected tools only, written by setup from pruner's `references/harness-matrix.md`). No second copy of any flow. Each phase step carries the same four slots in both variants: `Load:` (flows.md row), `Run:` (command-line name), `Write:` (hand-off file), `Gate:` (stop rule). Only *who runs the step* differs, and only harness.md says how. Rule line in every flow: "Use a harness extra only if it is in your tool list now; else follow the step as written."

**2. `/deliver` per phase** (rung A1 standard; the rung mask from Orchestrator ownership shrinks it).

| Phase | Gate (both variants) | Writes before next phase | Harness variant | Unharnessed step |
|---|---|---|---|---|
| worktree | branch check prints story branch | Status block in `plan.md` | flow runs `git worktree add` with the branch name and path from `development/branches.md`; session moves in; never tool-managed isolation | same command; user reopens the tool there if it can't move |
| research | read-only; ≤1.5k summary | research notes in `plan.md` draft | fresh read-only subagent, brief = resolved Plan row | inline; read only the Plan row |
| refine | DoR rows pass, else `human:refine`, stop | gap comment on ticket | main session, structured question tool | main session, numbered chat options, pick first, "or tell me" |
| plan | rung ≥A2: human ok | `plan.md` (+ Decisions), ticket comment | main session; question tool | same, chat options |
| implement | tests red→green; out-of-Scope file → escalate | `implement.md`, commits | one writer subagent, resumed across fix rounds | inline, same session |
| check | lane commands green; no suppressions | results in `implement.md` | writer runs; main session re-runs the gate trimmed | inline; run lanes explicitly (hooks never the gate) |
| review | ≤2 loops; blocking needs ID + file | `review.md` | fresh subagent, not shown `implement.md`; diff from base | inline after writing `implement.md`; re-read only ticket + plan + diff; first line `Mode: same-session` |
| verify | every AC has evidence | `verify.md`, ticket comment | fresh read-only subagent | inline; `Mode: same-session` |
| deliver | by rung; never self-approve | Status: delivered | `gh`/tracker CLI | push; if CLI missing print PR body and stop |
| ci (decisions.md round 2) | ≤3 fix tries per check; fix push → fresh review; never edit tests | CI result, `Flaky:` lines in Status | orchestrator runs `ci-watch` (blocking, capped); writer fixes; fresh reviewer per fix push; A0 merged in the watch → `cleanup` | same watch command inline; no host CLI → park "PR open, CI pending"; review of a fix push logs `Mode: same-session` |

**3. Unharnessed rules** (5 lines in SKILL.md, not harness.md): every phase inline; the hand-off file is written and saved before the next phase starts; review and verify start with "re-read ticket, plan.md and `git diff <base>` only" and log `Mode: same-session`; a same-session review never makes a change auto-merge eligible (counts as no independent review); background and parallel runs become foreground, one at a time.

**4. `docs/agents/harness.md`** (preset home, cited by path from every flow; ≤30 lines):
```text
# Harness extras: use a line only if your tool has it now; else follow the flow as written
Fresh agent (research, review, verify) and writer (implement): run in the story worktree, never an isolation worktree.
Prompt = phase step + abs worktree path + resolved flows.md row + "you can't ask the user; on a decision write Open question and stop".
Ask (main session only): <tool line per detected tool>.
Resume a paused agent: <tool line>; agent IDs from another tool or session are void: respawn from the hand-off file.
Background: slow lane only; never two runs of one shared test DB.
Claude Code: Agent tool, Explore for research, general-purpose for the rest; no `isolation`; resume via SendMessage; AskUserQuestion.
Codex: "spawn a subagent" (explorer/default); open the worktree folder, not a managed worktree; Plan mode for clickable questions, else chat.
Cursor / Grok Build AW: Task call, review/verify `readonly: true`; AskQuestion if offered, else chat; commit at each phase end (worktree cleanup).
Grok Build TUI: explore / general-purpose subagents; chat questions; `grok -w --ref <story-branch>` allowed.
OpenCode: subagent tool (explore / general); `question` tool.
Antigravity: research or self subagent, workspace `inherit`, never `branch`; ask like /grill-me; plan.md beats the plan artifact.
```
Lines for undetected tools are omitted. Generic lines (2–6) always ship.

**5. Fresh agents by preset:** research, review, verify fresh; implement one writer subagent resumed across rounds, from A1 standard up. A0, A1 small and `/unticketed`: one session plus one fresh reviewer where the tool has subagents. Asked as Q8 (preset first, alternatives: review only · none).

**6. Open-question protocol (C-75, core):** subagent writes `Open question: <q> · options: a) … b) … · pick: a · blocks: <phase>` into its hand-off file and Status, ends with the same line, stops; batches all questions into one stop; never guesses. Main session asks (question tool or chat), writes the answer under `Decisions` in `plan.md`, clears the line, resumes the same agent (respawn if it can't). Unattended (no one to ask): ticket comment + refine label, stop. Unharnessed: the same line is used only when the session must stop and hand over (e.g. leaving for the day); otherwise it asks directly.

**7. Opt-ins:**

| Extra | Status | Why |
|---|---|---|
| Per-tool agent shims (`.claude/agents/reviewer.md`, `.codex/agents/*.toml`, …) | opt-in (Q3 alternative) | one-line body pointing at the phase text; adds names, not behaviour |
| Claude `context: fork` phase skills | opt-in, Claude only | not portable; the step text as prompt does the same |
| Claude conversation fork for the writer | opt-in | carries plan dialogue and cache, also research noise |
| Agent teams | not offered | experimental, off by default, much higher tokens, no resume of in-process teammates |
| Hooks | never installed; existing hooks named in harness.md as speed only | markdown only (decisions.md) |

**8. Prototype (how the ticket is judged):** write `/deliver` once (SKILL.md + harness.md) and run one fixture ticket twice in Claude Code: harnessed, and with the Agent tool denied (unharnessed). Pass: same set of hand-off files with the same sections, same gates hit in the same order, same Status at each phase end, `Mode: same-session` present only in the unharnessed run, zero guessed decisions. Then record tokens and Blocking findings per run (≥3 runs each, Bai variance).

## Why

- Output: `/deliver` and `/unticketed` (both variants) and resume. Cost: during (fresh review catches more, inline is cheaper on small changes) and after (any tool resumes from files). Constraint: collaboration (no deadlocked questions), integrity (fresh reviewer, same-session logged and rung-capped).
- One file + shared extras: research-flows §2.4, §3.3 option (b); superpowers' per-tool mapping, "trust the actual tool list" (https://raw.githubusercontent.com/obra/superpowers/main/skills/using-superpowers/references/codex-tools.md); Harness capability matrix answer §1, §3. Two copies per flow would double drift (research-flows risk 1, 2).
- Fallback per capability: research-flows §2.1. Same gates and files both ways: Repo A "the files and the diff are the proof"; research-orchestration §2.3.
- Story worktree, not isolation: Claude `isolation: worktree` "branches from your default branch rather than the parent session's HEAD"; subagents start in the main conversation's cwd (https://code.claude.com/docs/en/sub-agents); Codex managed worktrees detached HEAD, ignored files dropped (research-orchestration §1); research-frontier Consensus 10; C-59.
- Subagents can't ask: `AskUserQuestion` removed from every subagent; resume via `SendMessage` with full history (https://code.claude.com/docs/en/sub-agents). Codex question tool Plan-only (research-orchestration §1).
- Fresh-agent preset: Cognition, clean-context reviewer and single writer (https://cognition.com/blog/multi-agents-working); token estimate b′ ≈0.6× one session on full tickets, one session cheapest on small ones (research-orchestration §1.1, §5).
- Agent teams: "experimental and disabled by default", "significantly more tokens", `/resume` does not restore in-process teammates (https://code.claude.com/docs/en/agent-teams); ≈7× in plan mode (research-orchestration §1, costs doc). Enabling teams also turns named subagents into teammates (same page): one more reason not to ship it.
- Grok/Antigravity lines: research-harness-grok-antigravity §4, §7.

## Open conflicts settled

The ticket has no "Open conflict:" line; these source disagreements are settled here:
- **harness.md home: per-flow `references/harness.md` vs one repo file** (research-flows §3.3). Pick: `docs/agents/harness.md`, one source; flows already cite repo pages by path.
- **Fresh agents: research/review/verify (research-flows Q8) vs implement also as a subagent (research-orchestration §5).** Pick both: "fresh" = research, review, verify; implement is a resumed writer subagent, not fresh. A1 small and below stay inline.
- **Same-session review: "A0 not eligible" (research-flows risk 6) vs "one fresh reviewer at A0 when the tool has one" (research-orchestration §5).** Pick: fresh reviewer whenever subagents exist; same-session review is allowed but never counts toward auto-merge.
- **Cursor questions: chat (research-flows §2.4) vs AskQuestion (grok-antigravity §1.2).** Pick: AskQuestion if offered, else chat (matrix rule 3).

## Assumed from blockers

- Flow pool and phase catalog: `/deliver` phases as decisions.md lists them, research (AFK) split from plan (HITL); rung sets the phase mask (C-60).
- Harness capability matrix: its proposed answer (matrix in pruner, project `docs/agents/harness.md`, rule 3, question contract).
- Orchestrator ownership and phase execution: b′ preset (HITL inline, AFK subagents in the story worktree, one writer resumed, flow-owned worktree; C-73, C-74, C-76); (a) for A0, small A1 and `/unticketed`.

## Disagrees with decisions.md

None. Two readings to confirm: (1) decisions.md names two variants per flow; here they are one SKILL.md plus a shared harness.md, not two files. (2) decisions.md lists hooks as a harness-variant feature; here no hook is installed (markdown-only rule), existing hooks are only named.

## Needs the user

1. Agent teams: not offered (pick), or opt-in for Claude-only repos?
2. Same-session review never makes a change auto-merge eligible (pick), or allowed at A0 docs-only?
3. Implement as a resumed writer subagent from A1 standard up (pick), or inline everywhere with only research/review/verify fresh?
4. Harness prototype in Claude Code only (Agent tool denied for the unharnessed run) (pick), or also one run in Codex?

## Falsifier

- Prototype runs differ in hand-off files, sections, gate order or Status: the one-file shape fails; split variants. Read by: prototype pass/fail; Collaboration measure (resume from files).
- Harnessed runs catch no more Blocking findings than same-session runs, or cost >1.2× tokens (C-77): drop fresh agents to review only. Read by: Cost measure (tokens, review rounds) and integrity measure (verdict precision) on labelled diffs.
- Any guessed decision or deadlock in a subagent run: Open-question protocol fails (C-75). Read by: evals, questions re-asked.
- A run without the tool listed in harness.md follows a harness line anyway, or harness.md exceeds 30 lines after setup: tighten rule 3 or the generator. Read by: verify step line count; eval transcripts.
