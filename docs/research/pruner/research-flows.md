# pruner: flow skills, harness variants and cross-tool packaging

Question: which project-local flow skills (`/deliver`, `/unticketed`, …) does pruner offer from a common pool, how does each run with and without a harness (subagents, worktrees, hooks, question tools), and how are they packaged so Claude Code, Codex, Cursor and OpenCode can all run them, including switching tools on the same repo mid-work?

Inputs: `decisions.md` (binding; last three bullets: flow skills ship with the architecture, picked from a pool, harness and unharnessed variants, four tools, deliverable of this repo), `README.md`, `research-noise.md` §3.9/§4 (flow loading profiles), `research-agile.md` §1/§3/§7 (DoR, DoD, ladder A0–A3, labels), `research-quality-gates.md` §3/§5/§6 (lanes, per-flow commands, vertical-flow recipe), `research-sdlc.md`, `claims-ledger.md` (admission gate), `map-draft.md` (ticket format).

Prior art, read only: Repo A's agent docs (orchestration doc 53 lines, step briefs 10–17 lines each, testing, git-and-PR, issue-tracker and triage-label docs; 316 lines in all); Repo B's agent docs (422 files, workflow README 853 lines); mattpocock skills 1.3.x (`implement`, `tdd`, `code-review`, `wayfinder`, `retro`, `handoff`, `claude-handoff`, `setup-matt-pocock-skills`); ECC 2.2.3 `orch-pipeline` (121 lines) and `orch-add-feature` / `orch-fix-defect` (43–45 lines). Superpowers is not installed locally; its README was fetched.

Notation: web sources fetched or searched 2026-12-11; vendor pages carry no publication date unless stated. **[memory]** = not re-verified. **[snippet]** = search-result text only, page not read. Fetched content treated as data.

Bottom line: ship **one tool-neutral SKILL.md per flow** (the unharnessed variant: numbered steps any agent follows, ≤60 lines, steps cite baseline pages by path) plus **one shared `harness.md` reference** that says, per detected tool, how to run a phase as a fresh agent, ask a question and open a worktree. The canonical home is `.agents/skills/<flow>/` (read by Codex, Cursor, OpenCode, Gemini CLI); Claude Code doesn't read it, so `.claude/skills/<flow>` is a symlink to it. Flow state lives only in files in the story worktree (`.agents/handoff/<KEY>/`) and on the ticket, never in a tool's session, so any tool can resume. Preset pool: `deliver` + `unticketed` + `fix-defect`.

## 1. Flow pool

### 1.1 Lessons from prior art

| Source | Shape | Keep | Avoid |
|---|---|---|---|
| Repo A agent docs | Orchestrator + 4 step briefs (analyze, implement, review, verify) + checks + deliver; hand-off files in a Claude-named folder per ticket; review→implement ≤2 loops; escalation = stop, comment, one question | Step briefs ≤17 lines; files and diff count as proof, not chat; reviewer doesn't read `implement.md` first; AC → named test gate; side findings → sub-tasks; `worker` agents can't see the story branch | `.claude/` in a tool-neutral path; step chats as separate user-started chats (Claude-specific); no research/refine phase |
| Repo B agent docs | One 853-line workflow README (delivery authorization, kickoff, Draft MR lifecycle, six fail-fast sensors, circuit breakers, blocked-stage reporting, Jira notes…); per-item `work-items/`, `reviews/`, `handover/`, `research/` files committed | Worktree per item; unticketed default with explicit Jira opt-in; `human:refine` for unresolved scope | Everything else: prose authorization lawyering; rules copied into the flow; per-item docs committed forever (422 files); a migration inventory as a doc; flows that restate baseline rules |
| mattpocock `implement` (17 lines) | Fetch ticket → tdd at seams → typecheck/tests → code-review → commit | Tiny body that delegates to other skills; `disable-model-invocation: true` | Depends on sibling skills being installed |
| mattpocock `code-review` | Standards + Spec axes as parallel sub-agents; pin the fixed point first | Two axes; fail fast on bad ref before spawning | Fowler smell baseline (the baseline is the yardstick) |
| mattpocock `handoff` / `claude-handoff` | Handoff doc to `$TMPDIR`; reference artefacts by path, never duplicate; second form launches `claude --bg` | "Don't duplicate specs, plans, ADRs, diffs: reference them" | `$TMPDIR` isn't shared across worktrees or machines; `claude --bg` is Claude-only |
| mattpocock `retro` | Proposes environment fixes: navigation pointers, automated checks, standards, AGENTS.md cuts | Post-mortem flow shape (§1.2) | n/a |
| ECC `orch-pipeline` | Size classifier (trivial/small/standard/large) picks a phase mask; two human gates (after plan, before commit); thin per-operation wrappers (add-feature, fix-defect, change-feature, refine-code, build-mvp) | Right-sizing; first-move rule per operation (fix = failing regression test); "planning docs are the handoff, no hidden state" | Hard-wired ECC agent names; 80% coverage rule; commit gate on every change |
| Superpowers (README, https://github.com/obra/superpowers) | brainstorming → using-git-worktrees → writing-plans (2–5 min tasks) → subagent-driven-development or executing-plans → TDD → requesting-code-review → finishing-a-development-branch | Two execution modes: subagent per task vs one session (= harness vs unharnessed here); one install per harness (Claude, Codex, Cursor, OpenCode, Gemini, Copilot CLI, Grok Build…) | Plans with code inside (research-noise: review doubles) |
| Superpowers `references/gemini-tools.md` | Maps generic actions to Gemini tools: `invoke_agent`, `write_todos`, `activate_skill`, `ask_user` | One per-tool mapping file instead of per-tool skill copies | No fallback when a tool has no subagent |

### 1.2 Catalog

Phases use one vocabulary across flows. Profiles are research-noise §4 (Plan, Implement, Test, Review, PR); lanes and commands are research-quality-gates §3/§5 (`dev`, `test`, `fix`, `review` lines in the AGENTS.md block; lanes edit / pre-commit / pre-push / PR CI / nightly). Rungs are research-agile §7; "computed" means F1–F9 decide, the column gives the usual result.

| Flow | Phases | Input | Hand-off artefacts | Gates (stop for a human) | Default rung | Pool status |
|---|---|---|---|---|---|---|
| `deliver` (ticketed) | worktree → research → refine → plan → implement → check → review → verify → deliver | ticket key | `plan.md`, `implement.md`, `review.md`, `verify.md`; plan + verify as ticket comments | DoR fails → `human:refine`; rung ≥ A2 → plan ok; review loop >2; A3 at deliver | computed, usually A1 | preset |
| `unticketed` | scope → branch → plan (chat) → implement → check → self-review → commit | goal in chat | none, or `plan.md` if it spans sessions/tools | delta beyond placement row, protected boundary, new dependency → "needs a ticket", stop | A1 (A0 only docs-only) | preset |
| `fix-defect` | repro → (research) → plan → red test → fix → check → review → verify → deliver | ticket key or bug report | `plan.md` with repro, `review.md`, `verify.md` | no repro after N tries → `human:refine`; else as deliver | A1 | preset |
| `spike` / research | question → sources → findings → options + pick | question or ticket | one findings file in `docs/research/<topic>/` or a ticket comment | none; output is a decision for a human | n/a (no code); A0 if committed docs-only | opt-in |
| `refine` | read ticket → check DoR → propose split, AC → named check, boundary, delta → comment | ticket key | ticket comment only | always: a human applies `ready-for-agent` (who-may-apply rule) | n/a | opt-in |
| `review-only` | pin base → run `review` lane → vertical-flow recipe → fit verdict | PR or branch + base | `review.md` or PR comment | none; verdict only | n/a | opt-in |
| `post-mortem` | timeline pointer → cause → structural fix → baseline proposal (ADR, AD-n, trap line, check) | incident link | post-mortem file (team's home); proposed baseline diff | always: baseline files are A3 | A3 | opt-in |
| `dependency-bump` | classify (patch/lock/minor/major/new) → read changelog for majors → bump → check → audit | package or bot PR | none; PR body lists the class | new package or major → A2 | A0 patch/lock, A2 new/major | opt-in |
| `docs-only` | scope → edit → link check → commit | goal | none | baseline file touched → A3 | A0 outside baseline files | opt-in (or folded into `unticketed`) |
| `release` | changelog → version per scheme → tag/notes draft → checklist | version or milestone | release notes draft | always: tagging and publishing are human | A3 | opt-in, only for libraries/CLIs/apps with a release topic |
| `epic` orchestration | read children → order by Blocks links and shared projects → epic branch → one `deliver` per story (≤2 parallel, no shared integration-test project) → build after each merge → full suite → PR to main | epic key | order comment on epic; per-story hand-off dirs | unclear story → ask; PR to main is human-merged | per story; epic PR A2+ | opt-in |

Phase detail (shared by every flow that has the phase):

| Phase | Does | Loads (profile) | Runs (lane / command) | Writes | Harness need |
|---|---|---|---|---|---|
| worktree | branch `<type>/<slug>-<KEY>` from base; worktree at a tool-neutral path; Status block | block only | none | `plan.md` Status | worktree support optional; `git worktree add` always works |
| research | ticket, comments, links; touched boundary; closest example; read-only | Plan | none | notes into plan.md draft | fresh read-only agent (Explore-type), tracker CLI |
| refine | DoR rows R1–R8; split proposal; AC → check | Plan + DoR section of `workflow-agreements.md` | none | ticket comment, label | question tool, tracker CLI |
| plan | Goal, Scope, Approach (example), AC → test, Checks, Structural delta, Rung | Plan | none | `plan.md`, ticket comment | question tool for the plan ok |
| implement | test first, stay in Scope, small commits | Implement + Test | edit lane (format, file lint), `dev`, `test` filtered | commits, `implement.md` | edit hooks optional |
| check | build, unit, affected integration, pre-push lane | Test | `dev`, `test`, pre-push lane; `fix` = rerun failing task | command output in `implement.md` | background tasks for slow suites |
| review | fresh context; spec + standards + structural fit; vertical-flow recipe on diff from base | Review | `review` command (diff-scoped) | `review.md` | fresh subagent, no access to implement.md first |
| verify | each AC → evidence; DoD rows; diff stat vs Scope | DoD section of `workflow-agreements.md` + plan | named tests, `review` lane result | `verify.md`, ticket comment | fresh subagent; app run where tests can't show it |
| deliver | push, PR by rung; ticket state; never self-approve | PR | PR CI (host) | PR, ticket comment, labels | tracker + host CLI (`gh`, `glab`, `acli`) |

### 1.3 Right-sizing

ECC's size classifier is the right idea, but the baseline already has the inputs: change type (F5), structural delta (F1), protected boundary (F3). A flow skill doesn't need its own size table:
- **Phase mask from the ladder.** Delta none + one boundary + A0/A1 class → research and plan collapse into one short plan block; review stays. A2 → full phases plus the plan gate. A3 → stop after plan.
- **First-move rule per flow** (ECC): `deliver` feature = new failing AC tests; `fix-defect` = failing repro test; refactor (inside `unticketed` or `deliver`) = tests untouched and green before and after.

## 2. Harness vs unharnessed

### 2.1 What a phase needs from a tool

| Capability | Used by | Unharnessed fallback (plain markdown step) |
|---|---|---|
| Fresh-context subagent | research (read-only), review, verify | Run the phase in the same session after writing the previous hand-off file; for review/verify, re-read only ticket + plan + diff and say so in `review.md` ("same-session review"). Weaker independence, logged. |
| Worktree | worktree phase, parallel stories | `git worktree add <path> -b <branch> <base>`; or branch in place when the tree is clean. Path in Status. |
| Structured question tool | refine, plan gate, escalation | One chat question: options as a numbered list, pick first, "or tell me". |
| Hooks | edit lane (format, lint per edit), stop checks | Run the `dev` line after each logical step; the check phase catches the rest. |
| Background tasks | slow test suites, parallel reviewers | Run in the foreground, one at a time. |
| Issue-tracker CLI | research, refine, plan/verify comments, labels, deliver | Ask the user to paste the ticket; write comments into the hand-off file and list them as "to post" in the report. |
| Host CLI (`gh`, `glab`) | deliver | Push and print the PR title/body for the user. |

### 2.2 Per tool (fetched 2026-12-11 unless marked)

| | Claude Code | Codex | Cursor | OpenCode |
|---|---|---|---|---|
| Subagents | `.claude/agents/*.md`; built-in Explore, Plan, general-purpose; nest up to 3 levels; Explore/Plan skip CLAUDE.md (https://code.claude.com/docs/en/sub-agents) | `.codex/agents/*.toml` (`name`, `description`, `developer_instructions`); built-in `default`, `worker`, `explorer`; spawned on request **or when AGENTS.md or a skill asks**; GA 2026-03-16 [snippet] (https://learn.chatgpt.com/docs/agent-configuration/subagents) | `.cursor/agents/`, also reads `.claude/agents/`; built-in Explore, Browser; parallel via several Task calls; one level deep; foreground or background (docs now served as "Grok Build", https://docs.grok.com/build/agents-window/subagents) | `.opencode/agents/*.md`, mode primary/subagent; built-in Build, Plan, General, Explore; `subagent` tool runs a background child session (https://opencode.ai/docs/agents/) |
| Worktrees | subagent `isolation: worktree`, **branches from the default branch**; `--worktree` session flag [memory] | App only: Codex-managed worktrees, detached HEAD, Handoff moves a thread between local and worktree, **git-ignored files don't move** unless listed in `.worktreeinclude`, deleted on thread archive (https://learn.chatgpt.com/docs/environments/git-worktrees.md [snippet]); CLI: none documented | Subagent isolation: own worktree and branch locally, or cloud VM; merged only when the parent merges | Not documented |
| Question tool | `AskUserQuestion`; removed from every subagent | `request_user_input`, Plan mode only by default; Default-mode flag experimental [snippet, community posts] | Not documented | `question` tool: header, prompt, choices, free text always allowed (https://opencode.ai/docs/tools [snippet]) |
| Hooks | yes (`.claude/settings.json`; research-quality-gates §5) | [memory] | `.cursor/hooks.json` [memory; docs link only] | plugins [memory] |
| Manual-only skill | `disable-model-invocation: true` | `agents/openai.yaml` `policy.allow_implicit_invocation: false` | `disable-model-invocation: true` | `disable-model-invocation: true` or `metadata.opencode/autoinvoke: false` |

Gemini CLI (not a target, but cheap): `.gemini/skills` and `.agents/skills`; `invoke_agent`, `ask_user`, `activate_skill` (https://geminicli.com/docs/cli/skills/ [snippet]; superpowers `references/gemini-tools.md`). Copilot: `.github/skills`, `.claude/skills`, `~/.copilot/skills` (https://code.visualstudio.com/docs/agents/reference/agent-skills-reference [snippet]).

Two traps the harness variant must handle:
1. **Subagent worktrees don't see the story branch.** Claude's `isolation: worktree` branches from the default branch (fetched); Repo A already learned that its `worker` agent misses the story branch and the hand-off files. Rule: phase subagents run **in the story worktree**, never in their own isolation worktree. Only `epic` uses separate worktrees, one per story, created by the flow itself.
2. **Subagents can't ask the user** (Claude removes `AskUserQuestion` from subagents; Codex gates its tool to Plan mode). Rule: a subagent writes its open question into its hand-off file and stops; the main session asks.

### 2.3 Minimal hand-off files

Directory: `.agents/handoff/<KEY or slug>/` inside the story worktree, git-ignored (one line in `.gitignore`), deleted with the worktree after merge. Tool-neutral name, unlike Repo A's Claude-named hand-off folder. At most four files:

| File | Written by | Holds | Budget |
|---|---|---|---|
| `plan.md` | worktree + plan | **Status block** (phase, branch, base, worktree path, rung, last tool, open question) + Goal, Scope, Approach, AC → test, Checks, Structural delta | ≤40 lines |
| `implement.md` | implement + check | files changed (one line each), tests added, commands run with pass/fail, side findings | ≤25 |
| `review.md` | review | Blocking / Advisory findings: file:line, rule ID or AC, failure case; verdict fits / deviation / rule change | ≤30 |
| `verify.md` | verify | AC → evidence → pass/fail; DoD rows; diff-stat vs Scope | ≤25 |

Status block (the only state a resuming tool needs):

```markdown
Status: review (round 1) · branch feat/refund-limit-ABC-123 · base main
Worktree: ../app-worktrees/feat-refund-limit-ABC-123 · rung A1 · last tool: codex
Open question: none
```

Durable decisions go to the ticket as comments (plan, verify summary, escalations), so a cloud agent, another machine or a git-ignored-file-dropping handoff still finds them. Hand-off files never get committed: that's the Repo B failure (per-item `work-items/`, `reviews/`, `handover/` piling up).

### 2.4 Harness extras: one shared reference, not per-tool copies

Per flow, `SKILL.md` is the unharnessed variant. Harness behaviour comes from **one** `harness.md` per repo, referenced by every flow (shape of the Superpowers tool-mapping file). Sketch (10 lines):

```markdown
# Harness extras (read only if your tool has them; otherwise follow SKILL.md as written)
Fresh agent for research, review, verify — run it in the story worktree, never an isolation worktree:
- Claude Code: Agent tool; research → Explore; review/verify → general-purpose with the step text as prompt.
- Codex: spawn a subagent (explorer for research, default for review/verify); this file asks for it.
- Cursor: Task call; research → Explore; review/verify readonly: true.
- OpenCode: subagent tool; research → explore, review/verify → general.
Ask: Claude AskUserQuestion · OpenCode question · Codex request_user_input in Plan mode, else chat · Cursor chat.
Subagents never ask: they write "Open question:" in the Status block and stop.
Worktree: create it yourself with git worktree add at the Status path; don't use tool-managed worktrees for the story.
Background: run the slow integration lane in the background where supported; never two runs of one shared test DB.
```

Optional per-tool agent shims (opt-in, one line of body each, pointing at the phase text): `.claude/agents/reviewer.md`, `.codex/agents/reviewer.toml`, `.cursor/agents/reviewer.md`, `.opencode/agents/reviewer.md`. They add little over passing the step text as the prompt; ship only when the user wants named reviewer agents.

## 3. Cross-harness packaging and switching

### 3.1 The open standard

Agent Skills (https://agentskills.io, spec https://agentskills.io/specification.md; originally Anthropic, open format): a folder with `SKILL.md`; required `name` (≤64, lowercase/digits/hyphen, **must match the folder**) and `description` (≤1024); optional `license`, `compatibility` (≤500), `metadata` (string map), `allowed-tools` (experimental); optional `scripts/`, `references/`, `assets/`; progressive disclosure (metadata ~100 tokens at start, body <5000 tokens on activation, files on demand); body <500 lines; references one level deep; `skills-ref validate`. `disable-model-invocation` is **not** in the spec: Claude Code, Cursor and OpenCode honour it; Codex uses `agents/openai.yaml`. Claude Code docs say claude.ai uploads and the Skills API reject unknown fields (https://code.claude.com/docs/en/skills); whether `skills-ref validate` flags it is untested.

### 3.2 Discovery and invocation per tool

| Tool | Project skill dirs read | Always-loaded file | Invoke a flow | Old command mechanism |
|---|---|---|---|---|
| Claude Code | `.claude/skills/` (+ nested, `--add-dir`, plugins); **not** `.agents/skills` | `CLAUDE.md` (AGENTS.md via `@AGENTS.md` import or symlink) | `/deliver ABC-123` (`$ARGUMENTS`) | `.claude/commands/*.md` merged into skills; still work |
| Codex | `.agents/skills/` cwd up to repo root; `~/.agents/skills`; `/etc/codex/skills` (https://learn.chatgpt.com/docs/build-skills) | `AGENTS.md` root → cwd, `AGENTS.override.md`, fallback names configurable, 32 KiB cap (https://learn.chatgpt.com/docs/agent-configuration/agents-md) | `$deliver ABC-123` or `/skills` | custom prompts [memory: deprecated for skills] |
| Cursor | `.agents/skills/`, `.cursor/skills/`; compat `.claude/skills/`, `.codex/skills/` (https://docs.grok.com/build/agents-window/skills) | `AGENTS.md` root and nested; `.cursor/rules/*.mdc` | `/deliver ABC-123` | `.cursor/commands` → migrated to skills with `disable-model-invocation: true` (`/migrate-to-skills`, 2.4) |
| OpenCode | `.opencode/skills/`, `.claude/skills/`, `.agents/skills/`, cwd up to fs root (https://opencode.ai/docs/skills/) | `AGENTS.md` [memory: CLAUDE.md fallback] | `@deliver` mention, or the `skill` tool; `/deliver` only via a command file | `.opencode/commands/<name>.md` with `$ARGUMENTS`, `agent`, `subagent: true` (https://opencode.ai/docs/commands/) |

Note: every cursor.com/docs URL fetched today 308-redirects to docs.grok.com ("Grok Build"). Product identity is in flux (research-agile risk 14 saw the same); cite mechanisms, not settings.

### 3.3 One source, thin shims

```text
AGENTS.md                              always-loaded block (pruner's marked block)
CLAUDE.md -> AGENTS.md                 symlink, or one line "@AGENTS.md" (C-22)
.agents/skills/
  deliver/SKILL.md                     canonical flow (unharnessed variant), ≤60 lines
  deliver/agents/openai.yaml           Codex: allow_implicit_invocation: false
  unticketed/SKILL.md, fix-defect/SKILL.md, ...
  flows-harness/harness.md             shared harness extras (§2.4), not a skill: no SKILL.md   [or references/ in each flow]
.claude/skills/deliver -> ../../.agents/skills/deliver     symlink per flow (Claude Code only reader that needs it)
.opencode/commands/deliver.md          opt-in 3-line shim: "Load skill deliver; follow it for $ARGUMENTS"
.agents/handoff/                       git-ignored state (§2.3)
```

- **Why `.agents/skills` canonical:** read natively by Codex, Cursor, OpenCode, Gemini CLI; only Claude Code needs a shim. The reverse (`.claude/skills` canonical) misses Codex and Gemini.
- **Symlink risks:** Windows checkouts without `core.symlinks` get a text file; OpenCode and Cursor read both dirs and may list the skill twice (OpenCode: later registration wins by ID; Cursor: untested). Fallback shim when symlinks are off: a 5-line `.claude/skills/deliver/SKILL.md` with the same `name`/`description` whose body is "Read and follow `.agents/skills/deliver/SKILL.md`." One extra Read, no duplicated rules.
- **`harness.md` location:** a shared file avoids four copies; but the spec wants references inside the skill folder, one level deep. Options: (a) `.agents/skills/<flow>/references/harness.md` generated per flow (duplicate, ~30 lines × N), (b) one repo file `docs/agents/harness.md` that flows cite by path (one source, outside the skill). Preset: (b), since flows already cite baseline pages by path.

### 3.4 What breaks when switching tools mid-work

| Breaks | Why | Mitigation in the flow |
|---|---|---|
| State in a tool's session (todos, plan mode, memory) | Not portable | Status block + hand-off files are the only state; every flow starts with "Resume: read Status" |
| Hand-off path named after a tool | `.claude/handoff` reads as Claude-only | `.agents/handoff/<KEY>/` |
| Git-ignored hand-off files vanish | Codex Handoff and Codex/Claude/Cursor-managed worktrees start from git; ignored files don't follow (Codex docs) | Flow creates the story worktree itself at a fixed path; phases run in it; plan and verify mirrored to the ticket |
| Tool-managed worktree paths and detached HEAD | Claude `.claude/worktrees/`, Codex app-managed (detached HEAD), Grok `~/.grok/worktrees` | Path and branch recorded in Status; any tool `cd`s there; tool-managed worktrees only for throwaway subagent work |
| Subagent worktree from default branch | Claude `isolation: worktree`; Repo A `worker` | Phase subagents run in the story worktree (§2.2 trap 1) |
| Always-loaded file differs | Claude reads CLAUDE.md, others AGENTS.md | Symlink or `@AGENTS.md` (C-22) |
| Invocation syntax differs | `/deliver`, `$deliver`, `@deliver` | Flows are named the same everywhere; README line lists the three forms |
| Questions asked in one tool, answered in another | Pending question lives in a UI | "Open question:" line in Status; next tool asks it again |
| Two tools on one worktree at once | Two writers | One tool per worktree; Status names the last tool; a second tool only reads |
| Labels and ticket state | Live in the tracker | Tool-neutral already; who-may-apply table (research-agile §4) applies to every tool |
| Auth and sandbox | Codex sandbox may block network/push; `gh`/`acli` auth is per machine | Deliver phase checks the CLI first; on failure prints the PR body and stops ("unharnessed deliver") |
| Hook coverage | Edit-lane hooks exist only in some tools | Check phase runs the same lane commands explicitly; hooks are speed, never the gate |

## 4. Questions and presets

Asked after the baseline topics (flows need the profiles, command contract, DoD and ladder first). Inner research detects tools by `.claude/`, `.codex/`, `.cursor/`, `.opencode/`, `.agents/`, `.gemini/`, `AGENTS.md`, `CLAUDE.md`, and the tracker by remotes, `acli`/`gh`/`glab` availability, or an existing `docs/agents/issue-tracker.md` (mattpocock setup).

| # | Topic | Question (≤100 chars) | Preset | Alternatives |
|---|---|---|---|---|
| Q1 | Pool | Which flow skills should this repo ship? | deliver, unticketed, fix-defect | + spike, review-only, dependency-bump, docs-only, refine, post-mortem, release, epic · Other |
| Q2 | Tools | Which agent tools work on this repo? | Detected ones checked | Claude Code · Codex · Cursor · OpenCode · Gemini CLI · Other |
| Q3 | Variants | Plain steps only, or plain steps plus harness extras for the tools above? | Plain core + `docs/agents/harness.md` for detected tools | Plain only · Per-tool agent shims too |
| Q4 | Home | Where do the flow skills live? | `.agents/skills/` + `.claude/skills` symlinks | `.claude/skills/` only (no Codex) · copies per tool · Other |
| Q5 | State | Where do hand-off files live? | `.agents/handoff/<KEY>/`, git-ignored, in the worktree | Committed on the branch, removed before PR · ticket comments only |
| Q6 | Worktree | How does a ticket start? | New worktree per ticket at `../<repo>-worktrees/<branch>` | Branch in place · `.worktrees/<branch>` in repo (ignored) · tool decides |
| Q7 | Tracker | Which tracker do ticketed flows use? | Detected (repo-answered, confirm) | GitHub · Jira · GitLab · local markdown · none (deliver off) |
| Q8 | Fresh agents | Which phases run as a fresh agent when the tool has one? | research, review, verify | review only · none |
| Q9 | Gates | When must the agent stop for a human before deliver? | DoR fails, rung ≥ A2 after plan, review loop > 2 | Always after plan · Never (ladder only) |

Batching: Q1–Q3 in one call (multi-select), Q4–Q6 in one call (low stakes, preset usually accepted), Q7 repo-answered, Q8–Q9 in one call. Fine-tune re-asks only Q1–Q3 when new tool dirs appear or a flow was never invoked.

Generation rules (how a flow skill stays thin):
- ≤60 lines per flow (`unticketed` ≤40, `harness.md` ≤30). Counted by the verify step.
- Steps cite baseline pages by path and anchor (`docs/architecture/flows.md`, `quality-gates.md`, `workflow-agreements.md#definition-of-ready`, `review.md`) and IDs; they never copy a rule, a command list or a checklist. A flow line that restates a baseline line fails admission test 1.
- Commands come only from the AGENTS.md block's four per-flow lines; the flow names the line (`dev`, `test`, `review`), not the command.
- One phase = one numbered step: verb, what to load, what to run, what to write, when to stop.
- Generic text lives in pruner `references/flows/<flow>.md` (the pool, a deliverable of this repo); setup fills paths, tracker CLI and branch pattern, then writes the project copy. Fine-tune diffs the project copy against the template and the baseline (drift: a cited page or anchor no longer exists).
- Alternative not preset: install generic flow skills globally from the skills repo that read `docs/architecture/flows.md` at run time. One upgrade path, but every contributor installs it per tool, and it can't be tailored. Project-local wins for the switching requirement (the repo carries everything).

## 5. Examples

Generic repo, preset baseline paths. Both are tool-agnostic: nothing in the body names a tool; harness behaviour is one pointer line.

### 5.1 `.agents/skills/deliver/SKILL.md` (40 lines)

```markdown
---
name: deliver
description: Deliver one ticket end to end in its own worktree: research, refine, plan, implement, check, review, verify, deliver. Use when the user names a ticket key and asks to deliver, build or fix it. Not for work without a ticket (use unticketed).
disable-model-invocation: true
---
# Deliver <KEY>

Input: one ticket key. State: `.agents/handoff/<KEY>/` in the worktree (git-ignored); the files and the diff are the proof, not chat.
Each phase loads only its row in `docs/architecture/flows.md`. Cite rule IDs; don't copy pages.
Commands: the `dev`, `test`, `review` lines in AGENTS.md. Tool extras (fresh agents, questions): `docs/agents/harness.md`.
Resume: if `plan.md` exists, read its Status line and continue at that phase.

1. **Worktree.** Branch `<type>/<slug>-<KEY>` from the base in `docs/agents/git-and-prs.md`, in a worktree at
   `../<repo>-worktrees/<branch>`; reuse it if it exists. Write the Status block at the top of `plan.md`.
2. **Research** (read-only). Read the ticket, comments, parent and links (`docs/agents/issue-tracker.md`).
   Name the touched boundary (B-x) and the closest existing example. Plan profile.
3. **Refine.** Check `docs/architecture/workflow-agreements.md#definition-of-ready`. A failed row: comment the
   gap on the ticket, set `human:refine`, stop.
4. **Plan.** Write `plan.md`: Goal; Scope (files the change may touch, the rest read-only); Approach (example
   to follow); each AC → test name or check; Checks; Structural delta; Rung from the ladder. Post it as a
   ticket comment. Rung A2 or higher: wait for a human ok.
5. **Implement.** Implement profile. Test first: AC tests red, then green. A file outside Scope: escalate.
   Small commits per `docs/agents/git-and-prs.md`. Write `implement.md`: files, tests, commands with result,
   side findings.
6. **Check.** Run `dev`, `test`, then the pre-push lane in `docs/architecture/quality-gates.md`. To get green,
   never add suppressions, loosen thresholds, or edit, skip or delete existing tests.
7. **Review** (fresh context). Review profile. Don't read `implement.md` first. Run `review` on the diff from
   base, then the vertical-flow recipe in `docs/architecture/review.md`. Write `review.md`: Blocking and
   Advisory findings, each with file:line, rule ID or AC, and a failure case; verdict fits / deviation /
   rule change. Blocking: back to 5. After two loops: escalate.
8. **Verify** (fresh context). Each AC → evidence (test name, command output) → pass/fail. Each DoD row in
   `workflow-agreements.md#definition-of-done`. `git diff --stat` against base stays inside Scope. Write
   `verify.md`. No evidence is a fail: back to 5.
9. **Deliver.** By rung: A0/A1 push and open the PR (title = commit subject; body: what and why, structural
   delta, ticket link); A2 also `human:review`; A3 stop and hand to a human. Never approve or merge your
   own PR. Comment the verify summary on the ticket. Status: delivered.

Escalate: write the reason in Status, comment on the ticket, ask one question with options and your pick, stop.
Subagents don't ask: they write "Open question:" in Status and stop.
Side findings: a new ticket, never part of this change.
```

### 5.2 `.agents/skills/unticketed/SKILL.md` (22 lines)

```markdown
---
name: unticketed
description: Small ad-hoc change without a ticket: scope, short plan, implement, check, self-review, commit. Use when the user asks for a change and names no ticket. Not for ticketed work (deliver) or bugs that need a repro (fix-defect).
disable-model-invocation: true
---
# Unticketed: <goal>

Each step loads only its row in `docs/architecture/flows.md`. Commands: the `dev`, `test`, `review` lines in AGENTS.md.
State: none, unless the work spans sessions or tools; then `.agents/handoff/<slug>/plan.md` with a Status line.

1. **Scope.** Restate the goal in one line. Plan profile. Stop and say "needs a ticket" if it touches a
   protected boundary or a baseline file, adds a dependency, or the structural delta is more than a
   placement row (ladder in `docs/architecture/workflow-agreements.md`).
2. **Branch.** Never on the default branch: `<type>/<slug>` per `docs/agents/git-and-prs.md`. Use a worktree
   only if the current tree has unrelated changes.
3. **Plan** in chat: files, the test or check that proves it, structural delta. Wait only if the user asked to see plans.
4. **Implement.** Implement profile. Test first where behaviour changes.
5. **Check.** `dev`, then `test`. No suppressions, loosened thresholds or edited tests to get green.
6. **Self-review.** `review` on the diff, then the vertical-flow recipe in `docs/architecture/review.md`.
   Fix blocking findings once; report the rest.
7. **Commit** per `docs/agents/git-and-prs.md`. Push or open a PR only when the user asked.
   Report: files, commands with result, structural delta, rung.
```

Plus `.agents/skills/<flow>/agents/openai.yaml` (Codex, matches the skill repo's conventions):

```yaml
interface:
  display_name: "Deliver"
  short_description: "Deliver one ticket end to end"
policy:
  allow_implicit_invocation: false
```

## 6. Risks

| # | Risk | Mitigation |
|---|---|---|
| 1 | Repo B relapse: flows grow into a workflow manual (853 lines, 422 files) | Line budgets checked on verify and fine-tune; flows cite pages, never copy; hand-off files never committed; admission gate per flow line |
| 2 | Flow and baseline drift (a cited anchor or command line disappears) | Verify step resolves every path and anchor in every flow; fine-tune lists broken citations as drift |
| 3 | `disable-model-invocation` not in the Agent Skills spec; strict validators may reject it | Eval with `skills-ref validate`; fallback: Codex `openai.yaml` only and rely on specific descriptions |
| 4 | Symlinks break on Windows or duplicate skills in Cursor/OpenCode | Pointer-shim fallback (§3.3); eval for duplicate listing per tool |
| 5 | Tool docs move fast (cursor.com → docs.grok.com; Codex docs → learn.chatgpt.com; OpenCode V1 → V2 frontmatter) | `harness.md` names mechanisms in one line each; fine-tune re-checks it; flows never name a tool |
| 6 | Same-session review in unharnessed mode is weak (author reviews itself) | Logged as "same-session review" in `review.md`; ladder treats it like no independent review: A0 not eligible |
| 7 | Git-ignored state lost on tool-managed worktrees or other machines | Flow-owned worktree path; plan and verify mirrored to the ticket |
| 8 | Subagents asked to ask the user deadlock | Rule: subagents write "Open question:" and stop; main session asks |
| 9 | Fresh-agent phases cost tokens (Anthropic: subagents help only for parallelism or fresh eyes; research-frontier) | Fresh agents preset only for review and verify (fresh eyes) and research (read-only, condensed return); unticketed has none |
| 10 | Parallel stories collide on shared test resources | `epic` runs ≤2 stories and never two runs of one integration-test project (Repo A's testing doc); listed on the testing page |
| 11 | Agent self-labels or self-approves | Who-may-apply table; deliver step forbids approving or merging its own PR; `ready-for-agent` only by a human |
| 12 | Pool sprawl: many flows nobody invokes | Preset three; fine-tune offers to remove flows never invoked (user confirms) |
| 13 | Codex question tool limited to Plan mode | Chat fallback is the default text; `harness.md` names Plan mode where it helps |

## 7. Proposed claims (ledger format)

| ID | Claim | Source(s) | Strongest critic | Evidence | Verdict | Falsified if | Map ticket |
|---|---|---|---|---|---|---|---|
| C-55 | Flow skills cite baseline pages and per-flow command lines, ≤60 lines, no copied rules | decisions.md; Repo A steps; mattpocock `implement`; Repo B as counterexample | Agents skip linked pages and improvise | prior-art practice | core preset | Runs with the flow load more doc tokens than profile budgets, or skip cited pages | Flow skill ↔ baseline flow profiles |
| C-56 | One tool-neutral SKILL.md per flow; harness extras in one shared reference | Superpowers tool mapping; Agent Skills spec | Per-tool tuned skills use each tool better | practitioner | core preset | Harnessed runs with the shared file do no better than plain runs | Harness and unharnessed flow variants |
| C-57 | Canonical `.agents/skills`, Claude via symlink or pointer shim | Codex, Cursor, OpenCode, Gemini docs; Claude skills docs | Duplicate listing; Windows symlinks | vendor guidance | preset | A target tool fails to list or invoke the flow, or lists it twice | Cross-harness skill packaging and switching |
| C-58 | State only in `.agents/handoff/<KEY>/` + ticket; Status block enables resume in any tool | Repo A hand-off; mattpocock handoff "reference, don't duplicate"; Codex worktree docs | Ignored files lost on managed worktrees | prior-art practice | core preset | A switched tool can't resume from Status without re-asking | Cross-harness skill packaging and switching |
| C-59 | Phase subagents run in the story worktree, never an isolation worktree | Claude `isolation: worktree` from default branch; Repo A `worker` lesson | Parallel safety needs isolation | vendor guidance + prior-art practice | core preset | Review in the story worktree is contaminated by concurrent writes | Harness and unharnessed flow variants |
| C-60 | Rung from the ladder sets the phase mask; no separate size classifier | ECC orch-pipeline; research-agile F1–F9 | Ladder facts unknown before research | untested | preset | Small tasks run full phases, or A2 tasks skip the plan gate | Flow pool and phase catalog |

## 8. Proposed map tickets

New tickets in map-draft format:

### Flow pool and phase catalog
`wayfinder:grilling`

## Question

Which flows are in the pool (deliver, unticketed, fix-defect, spike, refine, review-only, post-mortem, dependency-bump, docs-only, release, epic), which three are the preset, what are each flow's phases, inputs, hand-off artefacts, human gates and default rung, and does the ladder rung set the phase mask instead of a size classifier?

Context: research-flows.md §1, §4; decisions.md last three bullets; research-agile §3–§7 (rungs, who-may-apply); Repo A's orchestration doc and step briefs; ECC orch-pipeline; claims C-60.
Blocked by: Definition of Done and Ready per boundary; Autonomy ladder and auto-merge eligibility; Flow loading profiles.

### Harness and unharnessed flow variants
`wayfinder:grilling`

## Question

What is the plain-step fallback for each harness capability (fresh agent, worktree, question tool, hooks, background, tracker CLI), what goes in the one shared `harness.md` per repo and where it lives, which phases run as fresh agents by preset, how subagents raise questions, and are per-tool agent shims opt-in?

Context: research-flows.md §2; Claude sub-agents docs (isolation from default branch, no AskUserQuestion in subagents); Codex subagents and `request_user_input`; Cursor/Grok Build subagents; OpenCode agents and `question` tool; superpowers tool mapping; claims C-56, C-59.
Blocked by: Flow pool and phase catalog; Codex structured question equivalent.

### Cross-harness skill packaging and switching
`wayfinder:prototype`

## Question

Does `.agents/skills/<flow>/` as the single source with `.claude/skills` symlinks (or pointer shims) and optional `.opencode/commands` shims list and invoke the flows correctly in Claude Code, Codex, Cursor and OpenCode, without duplicates, and can a ticket started in one tool be resumed in another from the Status block and `.agents/handoff/<KEY>/` alone? Judged on a fixture repo run in each tool.

Context: research-flows.md §3; Agent Skills spec; per-tool skill and AGENTS.md docs (§3.2); Codex worktree Handoff and ignored files; claims C-22, C-57, C-58.
Blocked by: Harness and unharnessed flow variants; Thin loaders per tool or one AGENTS.md block.

### Flow skill ↔ baseline flow profiles
`wayfinder:grilling`

## Question

How does each flow phase map to a loading profile (Plan, Implement, Test, Review, PR) and a per-flow command line (`dev`, `test`, `fix`, `review`), which baseline anchors may a flow cite (flows.md, quality-gates.md, workflow-agreements.md DoR/DoD/ladder, review.md), what are the line budgets (deliver ≤60, unticketed ≤40, harness ≤30), and how do verify and fine-tune detect a flow citing a missing page, anchor or command?

Context: research-flows.md §1.2 phase table, §4 generation rules, §5 examples; research-noise §3.9, §4; research-quality-gates §5, §6; claims C-24, C-50, C-55.
Blocked by: Flow loading profiles; Command contract and quality gates; Flow pool and phase catalog.

Additions to existing tickets:
- **Codex structured question equivalent**: partly answered: `request_user_input` exists, gated to Plan mode by default, Default-mode flag experimental [community sources]; OpenCode has a `question` tool; Gemini `ask_user`; Cursor none documented. Fallback = numbered chat options, preset first.
- **Workflow pointers or pages**: flows become skills, not `docs/workflow/` pages; `docs/agents/git-and-prs.md` and `issue-tracker.md` stay the owners the flows cite.
- **Flow loading profiles**: add a "Phase" column so flow steps name the profile row; profiles must exist before flows are generated.
- **Thin loaders per tool or one AGENTS.md block**: the skill-dir shims (§3.3) are a second kind of loader; decide both together.
- **Verify step and reader test**: add mechanical checks: every flow ≤ budget, every cited path and anchor resolves, every flow `name` matches its folder, symlinks resolve; reader-test question "which file tells you the current phase of ABCX?".
- **SKILL.md and references split**: add `references/flows/<flow>.md` templates and `references/flows/harness.md` to pruner.
- **Evals with and without the baseline**: add cases: deliver on a fixture ticket per tool; switch tool after plan and resume; unticketed task that should stop with "needs a ticket"; `skills-ref validate` on generated flows.

Wiring: Flow pool and phase catalog ← Definition of Done and Ready per boundary; Autonomy ladder and auto-merge eligibility; Flow loading profiles. Harness and unharnessed flow variants ← Flow pool and phase catalog; Codex structured question equivalent. Cross-harness skill packaging and switching ← Harness and unharnessed flow variants; Thin loaders per tool or one AGENTS.md block. Flow skill ↔ baseline flow profiles ← Flow loading profiles; Command contract and quality gates; Flow pool and phase catalog. SKILL.md and references split also ← all four.
