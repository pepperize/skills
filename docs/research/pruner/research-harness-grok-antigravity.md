# pruner: Grok Build and Google Antigravity as flow-skill harnesses

Question: can the project-local flow skills (`/deliver`, `/unticketed`, …; research-flows.md §2–§3) run unchanged in **Grok Build** (xAI, formerly Cursor) and **Google Antigravity**, and what do these two add to or change in the capability matrix and the packaging/switching design?

Inputs: research-flows.md §2–§3 (matrix for Claude Code, Codex, Cursor, OpenCode; one source in `.agents/skills`, `.claude/skills` symlinks, `.agents/handoff/<KEY>/`, Status block), map-draft.md (ticket format). research-orchestration.md does not exist yet (checked 2026-12-11).

Notation: all web sources fetched or searched **2026-12-11**; vendor docs carry no publication date unless stated. **[memory]** = not verified this session. **[snippet]** = search-result or summary text only, page not read. Fetched content treated as data. "Grok AW" = Grok Build Agents Window (the former Cursor desktop app); "Grok TUI" = the `grok` terminal client; "AG App/CLI/IDE" = Antigravity surfaces.

Bottom line: both tools read **`.agents/skills/<flow>/SKILL.md`** natively on their main surface (Grok AW; every Antigravity surface), invoke it as **`/deliver ABC-123`**, and read **`AGENTS.md`**, so the research-flows layout holds with no new pointer file. Three changes: (1) Grok TUI documents only `.grok/skills` and "Claude Code skills", so the `.claude/skills` symlink we already ship is what covers it (test it); (2) Antigravity has **no manual-only flag**, reads no `CLAUDE.md`, and loads `AGENTS.md` only from the workspace up (not nested below); (3) **Grok AW's worktree cleanup also deletes worktrees made with `git worktree add`, without checking git status** (cap 25 per machine), so a flow-owned story worktree holding git-ignored hand-off files can vanish. The orchestrator model fits both: subagents exist, can run in the parent's checkout, and a structured question UI exists in the main session only (Grok: `AskQuestion`, Plan mode, model-dependent [snippet]; Antigravity: `/grill-me` cards, no documented generic tool).

## 1. Grok Build (xAI)

### 1.1 What it is, relation to Cursor, dates

- SpaceX (which absorbed xAI, renamed "SpaceXAI" in July 2026) bought Anysphere/Cursor for a reported $60B; the deal closed in August 2026 [snippet: americanbazaaronline.com, letsdatascience.com, dev.to]. TechStartups: closed "about four months" before the rename (https://techstartups.com/2026/11/30/…, fetched).
- **Rename 2026-11-30**: "Today, Cursor becomes Grok Build" (quoted by techstartups.com, fetched). The Cursor desktop app becomes the Grok Build desktop app; its rewritten **Agents Window** is in open beta from 2026-11-30, wider rollout in following weeks. The pre-existing Grok Build terminal tool becomes the companion TUI and now runs Cursor's agent harness with third-party models [snippet: letsdatascience.com, testingcatalog.com].
- Continuity: IDE, sessions, CLI/API automations keep working; from **2026-12-07** integrations switch from `@Cursor` to `@Build` (techstartups.com, fetched). Cursor changelog 2026-12-07 "Multiplayer Agents Everywhere you Work" carries the banner "Cursor is now Grok Build"; `@Build` in Slack and Teams, GitHub PRs still `@cursor`, Linear and Jira named as shared surfaces (https://cursor.com/changelog/multiplayer-slack, fetched).
- Docs: `cursor.com/docs` → `docs.grok.com/build` (308, per research-flows); `docs.x.ai/build/...` mirrors exist [snippet]. Config dirs are still **`.cursor/`** in the Agents Window (rules, agents, hooks, worktrees.json) and **`.grok/`** in the TUI. Default model Grok 4.5 [snippet].
- So: **one product brand, two surfaces with different config trees.** The docs say so: a hook "written for one surface won't run on the other unchanged" (hooks page).

### 1.2 Mechanisms per surface (docs.grok.com, fetched)

| Topic | Agents Window (ex-Cursor) | Terminal UI (`grok`) |
|---|---|---|
| Rules / instructions | `.cursor/rules/*.mdc` with `alwaysApply` / `description` / `globs`; none set = manual @-mention. Plain `.md` there ignored. `AGENTS.md` root + nested, more specific wins. CLAUDE.md not mentioned. User rules; Team rules (dashboard, enforceable). Precedence Team → Project → User. Keep rules "under 500 lines" (`/build/agents-window/rules`) | Per directory root → cwd: `AGENTS.md`, `Agents.md`, `AGENT.md`, `CLAUDE.md`, `Claude.md`, `CLAUDE.local.md`, `.grok/rules/*.md`; plus plain `.md` in `.claude/rules/`, `.cursor/rules/` (frontmatter stripped → always on). **Git-ignored files skipped.** "no size cap". `grok inspect` lists files and tokens (`/build/features/project-rules`) |
| Skills dirs | Project `.agents/skills/`, `.cursor/skills/`, nested anywhere; user `~/.agents/skills/`, `~/.cursor/skills/`; compat `.claude/skills/`, `.codex/skills/` (+ `~/`) (`/build/agents-window/skills`) | Project `./.grok/skills/` walked up to repo root; `~/.grok/skills/`; plugin `skills/`; `[skills] paths`; user `~/.agents/skills/`. "fully compatible with Claude Code … reads Claude Code … skills" with no path given. **Project `.agents/skills` not documented** (`/build/features/skills-plugins-marketplaces`) |
| Frontmatter | `name` (= folder), `description`, `paths` (globs), `disable-model-invocation`, `icon`, `color`, `metadata` | `disable-model-invocation`, `user-invocable` (literal `true` only), `argument-hint`; accepts and ignores `model`, `effort`, `license`, `compatibility` |
| Invoke | `/` + skill name attaches it to one message; Option/Alt+Enter keeps it as a Custom Mode | `/<skill-name>`; qualified `/local:commit` on collision; user commands `~/.agents/commands/` |
| Slash commands | built-ins incl. `/in-cloud`, `/autopilot`, `/apply-worktree`, `/delete-worktree`, `/best-of-n` | `/plan`, `/fork`, `/loop`, `/tasks`, `/goal`, `/workflow`, `/create-workflow`, `/config-agents`, `/skills`, `/hooks`, … (`/build/modes-and-commands`) |
| Subagents | `.cursor/agents/` (+ `.claude/agents/`, `.grok/agents/` with third-party toggle); fields `name`, `description`, `model`, `readonly`, `is_background`; built-ins Explore, Browser; parallel via several Task calls; a sub-subagent can't launch more; resumable by ID (`/build/agents-window/subagents`) | `.grok/agents/`, `~/.grok/agents/`; personas `.grok/personas/*.toml`; built-ins `general-purpose`, `explore` (read-only), `plan` (no shell, no edits); return a summary (`/build/features/subagents`). Agent messaging: agents message each other, user can message a running subagent (`/build/whats-new`) |
| Fan-out scripts | — | **Workflows**: `.grok/workflows/<name>.js` (front-matter comment `name`, `description`, `when_to_use`, `phase`; unknown keys block load); `host.agent(prompt, {readonly, schema, model})`; background; `--agent-budget`; `/name` invokes (`/build/features/workflows`) |
| Worktrees | Subagent "own environment with its own branch" when the prompt asks; local worktree or cloud VM; "Changes stay on each subagent's branch until the parent agent merges". Setup via `.cursor/worktrees.json` (`setup-worktree[-unix/-windows]`, `$ROOT_WORKTREE_PATH`). **Cleanup on an interval, cap 25 per machine (`cursor.worktreeMaxCount`), also "reclaims worktrees created outside the manager, such as those made with `git worktree add`", doesn't check git status**; skips worktrees <10 min old, held by a window, or with a running agent (`/build/agents-window/configuration/worktrees`) | `~/.grok/worktrees/<repo>/<name>`; `grok -w`, `--ref main`; **starts from current HEAD incl. uncommitted changes**; detached at base; land with ordinary git; auto-gc of session worktrees >7 days; worktrees you create yourself never expire (`/build/features/worktrees`) |
| Hooks | `.cursor/hooks.json`, `~/.cursor/hooks.json`, team, enterprise, plugins; 18 agent events incl. `preToolUse`, `afterFileEdit`, `subagentStart/Stop`, `stop`; exit 2 or `"permission":"deny"` blocks; `failClosed`; **loads Claude Code hooks** (`CLAUDE_PROJECT_DIR` alias) (`/build/agents-window/hooks`) | `.grok/hooks/*.json`, PascalCase events, project hooks need `/hooks-trust` |
| Asking the user | `AskQuestion` picker with clickable options; mainly Plan mode; **Grok 4.5 can't call it and asks in plain text**; skipped in headless `-p`; not offered over ACP [snippet: forum.cursor.com threads 165280, 152517, 173657, 172976]. Plan mode "asks clarifying questions" (format not stated); plans saved in home dir, "Save to workspace" optional (`/build/agents-window/agent/plan-mode`) | None documented. Modes Agent / Plan (only Markdown editable until approved) / Ask / Auto / Always-approve |
| Background | `is_background` subagents; Cloud Agents (`/in-cloud`, `/autopilot`) read only committed `.cursor/agents/` | `/loop`, `/tasks`, `/queue`, workflows, Cloud send (needs `origin` remote), Remote Control |
| Trackers | Cloud Agents via `@Build` in Slack, Teams, Linear, Jira; GitHub (`@cursor` in PRs) (changelog 2026-12-07); MCP | MCP; headless `grok -p` |

## 2. Google Antigravity

### 2.1 What it is, dates

- Launched **2025-11-18** with Gemini 3 as an agent-first IDE (VS Code fork) with an **Agent Manager** surface beside the editor (TechCrunch article links a 2025-11-18 piece; fetched https://techcrunch.com/2026/05/19/google-launches-antigravity-2-0-with-an-updated-desktop-app-and-cli-tool/). Built by the Windsurf team Google hired in July 2025 [snippet: blog.pragmaticengineer.com].
- **Antigravity 2.0, 2026-05-19 (Google I/O)**: desktop **App** (the Agent Manager "evolved … into a standalone desktop command center"), **CLI `agy`** (successor to Gemini CLI; users asked to migrate; Gemini CLI shutdown 2026-06-18 [snippet: dev.to]), **SDK** (Python), Web + Remote Agents, IDE extensions for 7 IDEs (https://antigravity.google/docs/overview/). Google plans to remove Agent Manager from the original IDE [snippet].
- Current docs reference App versions 2.12–2.33. No overall preview/GA label.

### 2.2 Mechanisms (antigravity.google/docs, fetched)

| Topic | Antigravity |
|---|---|
| Rules | Workspace: `AGENTS.md`, `GEMINI.md`, `.agents/AGENTS.md`, `.agents/GEMINI.md`, `.agents/rules/*.md` (legacy `.agent/rules/`); loaded **from the workspace folder up to the repo root; subfolders below are not loaded**; nested rule files need `.agents/rules.json`. Global `~/.gemini/{,config/}{AGENTS,GEMINI}.md`, `~/.gemini/config/rules/*.md`. `trigger:` **`always_on` / `model_decision` (needs `description`) / `glob` (needs `globs`) / `manual` (@-mention; not in CLI)**. AGENTS.md/GEMINI.md always on, no frontmatter. Rules without valid frontmatter "silently discarded". **24,000 bytes per file** (truncated); **20,000-token budget** for global + always-on rules, largest replaced by pointers (`/docs/rules-workflows`) |
| CLAUDE.md | Not read. Migration skill converts **user-level** `~/.claude/CLAUDE.md` into an always-on rule and `~/.claude/{skills,commands,agents}` into a plugin under `~/.gemini/config/plugins/migrated-settings/`; `$ARGUMENTS` rewritten to prose; hooks and permissions not migrated (`/docs/migration/claude-code/`) |
| Skills | Workspace **`.agents/skills/<name>/`**, also in parent folders up to repo root (legacy `.agent/skills`); global `~/.gemini/config/skills/` (IDE legacy `~/.gemini/antigravity/skills/`; CLI also `~/.gemini/skills/`, `~/.gemini/antigravity-cli/skills/`, plugin skills). Remote Agents load skills committed under `.agents/skills`. Frontmatter: `name` optional (defaults to folder), `description` required. Auto by description, or **`/<skill-name>`** in App and CLI (CLI: `/skills reload`). **No manual-only option documented** (`/docs/skills`) |
| Skill caps | Preloaded body ≤24,000 bytes (truncated from the bottom); per-read 800 lines or 46,080 bytes; **20,000-token aggregate customization budget shared by skills, custom subagents, workflows, MCP tools**, largest evicted first (evicted skills keep only their name); recommended name ≤64, description ≤1,024, body <500 lines |
| Workflows | **Deprecated.** Were `.agents/workflows/<name>.md` (12,000-char cap, `/name`). Migrate to `.agents/skills/<name>/SKILL.md`, same `/name`; skills win on name clash; `/migrate-workflows` App ≥2.12 only. Replacement: Dynamic Workflows (agent-written Python orchestrating many agents; `/run-workflow`) (`/docs/migration/workflows-to-skills.md`) |
| Slash commands | `/plan`, `/grill-me`, `/goal`, `/boost`, `/swarm`, `/teamwork`, `/run-workflow`, `/browser`, `/automation`, `/schedule`, `/agents`, `/learn`, `/diff`, … Args are free text after the command; chaining `/plan /grill-me <task>` (`/docs/slash-commands/`) |
| Subagents | `.agents/agents/<name>.md` or `<name>/agent.md`, `~/.gemini/config/agents/`, plugin `agents/`; fields `name`, `description`, `tools`, `model` (inherit/flash/pro), `commandExecutionPolicy`, `mcpServers`, `skills`. Built-ins **`research`, `browser`, `self`**. Run **asynchronously in the background**, concurrent; depth **≤10**. Workspace per invocation: **`inherit`** (parent's), **`branch`** (isolated Git worktree), **`share`**. Tool-approval requests "bubble up" to the main UI; free-form questions from subagents not described (`/docs/subagents/`) |
| Agent Manager / parallel | App = "launching, orchestrating, and inspecting autonomous agent teams"; Overview panel lists changes, artifacts, subagents; `/agents` panel in CLI; Automations (scheduled), Remote Agents (Google-managed, Pro/Ultra, default Turbo) (`/docs/features/`) |
| Worktrees | Per conversation: **Local** mode or **New Worktree** mode ("separate, isolated Git worktrees are provisioned for each agent session", one per Git checkout). Path, base branch, ignored-file handling, merge-back not documented. Hidden in the Knowledge Work layout (v2.30+) (`/docs/projects/`) |
| Browser agent | `browser` subagent: opens pages, clicks flows, screenshots, console/network; several in isolated tabs (App); CLI `/browser` via Chrome DevTools MCP; personal accounts App ≥2.30 auto-launch |
| Artifacts | Implementation plans, walkthroughs, diffs, diagrams, screenshots, browser recordings; mainly in Planning mode; inline feedback before local files change (`/docs/artifacts/`). Stored outside the repo [memory: `~/.gemini/antigravity/brain/<conversation>/`] |
| Review / HITL | Planning vs Fast mode. Plan Review Policy: **Always Ask** (recommended) / **Always Proceed**; `/plan` always waits for approval (`/docs/artifact-review/`). Permissions: App presets **Request Review** (default) / **Auto** / **Turbo**; rules `action(target)`, Deny > Ask > Allow; CLI modes `auto` / `accept-edits` / `default`, `strict`, `always-proceed` (`/docs/permissions/`) |
| Question UI | `/grill-me`: one question at a time, options with "(Recommended)" first, "Other (write your answer)", Skip; App card, CLI numbered list (`/docs/commands/grill-me/`). Generic tool name not documented; a community skill calls `ask_user_input_v0` [snippet: github.com/sickn33/antigravity-awesome-skills] |
| Hooks | **`.agents/hooks.json`**, `~/.gemini/config/hooks.json`, plugin `hooks.json`; events `SessionStart`, `PreToolUse`/`PostToolUse` (matcher e.g. `run_command`), `PreInvocation`/`PostInvocation`, `Stop` (`decision: continue`); `deny` hard-blocks; 30 s default timeout; camelCase JSON. Not Claude-compatible (`/docs/hooks/`) |
| MCP | `.agents/mcp_config.json`, `~/.gemini/config/mcp_config.json`; stdio or Streamable HTTP only (no SSE); lazy-loaded schemas unless `eager` (`/docs/mcp/`) |
| Trackers | None built in; MCP or a CLI (`acli`, `gh`) in the terminal |
| Ignore trap | Putting `.agents/` in `.gitignore` stops Antigravity indexing rules, skills, workflows [snippet: third-party repo via search]. Agent access to git-ignored files is a setting, off by default [memory: "Agent Gitignore Access", 2025 IDE] |

## 3. Capability matrix rows

Same columns as the matrix ticket asks for; append to research-flows §2.2/§3.2.

| Tool | Skill location (project) | Invocation | Subagents | Worktree | Question tool | Hooks | Background runs | Instructions file | Size caps |
|---|---|---|---|---|---|---|---|---|---|
| Grok Build Agents Window | `.agents/skills`, `.cursor/skills`, nested; compat `.claude/skills`, `.codex/skills` | `/deliver ABC-123`; `disable-model-invocation: true` honoured | `.cursor/agents/` (+ `.claude/agents`); Explore, Browser; parallel Task calls; 2 levels | Subagent branch worktree on request, merged by parent; `.cursor/worktrees.json` setup; **auto-cleanup incl. manual worktrees, cap 25** | `AskQuestion` (Plan mode, model-dependent) [snippet] | `.cursor/hooks.json` + Claude Code hooks | `is_background`, Cloud Agents (`/in-cloud`) | `AGENTS.md` root+nested, `.cursor/rules/*.mdc` | rules <500 lines advised; skills none stated |
| Grok Build TUI | `.grok/skills` (walk up); Claude Code skills (path unstated); `.agents/skills` **user-level only documented** | `/deliver …`; `disable-model-invocation`, `user-invocable` | `.grok/agents/`; general-purpose, explore, plan; agent messaging; JS workflows | `grok -w [--ref]`, `~/.grok/worktrees`, from HEAD incl. uncommitted | none documented; Plan mode | `.grok/hooks/*.json`, `/hooks-trust` | `/loop`, `/tasks`, workflows, Cloud send | `AGENTS.md` + `CLAUDE.md` family root→cwd, `.grok/rules`; ignored files skipped | "no size cap" |
| Antigravity (App / CLI / IDE) | `.agents/skills` up to repo root (legacy `.agent/skills`) | `/deliver …` (args as free text, undocumented); **no manual-only flag**; auto by description | `.agents/agents/`; research, browser, self; async, depth 10; workspace `inherit`/`branch`/`share` | Per conversation Local or New Worktree (path/base undocumented); subagent `branch` | `/grill-me` cards (options, Recommended, Other); generic tool undocumented | `.agents/hooks.json` (own schema) | async subagents, `/swarm`, Remote Agents, Automations, `/schedule` | `AGENTS.md`/`GEMINI.md` workspace → repo root, not below; `.agents/rules/*.md` with `trigger` | rule file 24 KB; always-on 20k tok; skill body 24 KB preload; 20k tok shared customization budget; reads 800 lines |

## 4. What our flow skills need there

| Need | Grok Build AW | Grok Build TUI | Antigravity |
|---|---|---|---|
| `.agents/skills` works? | Yes (fetched) | Not documented; covered via the `.claude/skills` symlink (Claude compat) or a `.grok/skills` symlink. **Test** | Yes, all surfaces incl. Remote Agents (committed copy) |
| Pointer file needed | None; `AGENTS.md` read. `harness.md` line: "Cursor/Grok AW" | None; reads `AGENTS.md` and `CLAUDE.md` | None; reads `AGENTS.md`. Our `CLAUDE.md` symlink is ignored (harmless). Nested `AGENTS.md` below the workspace not loaded: keep the block in root |
| Invoke `/deliver` | `/deliver ABC-123` | `/deliver ABC-123` | `/deliver ABC-123`; argument handling not documented: SKILL.md must say "if no key given, ask for it" |
| Manual-only | `disable-model-invocation: true` | same, plus `user-invocable` | **Not supported**: description must carry the guard ("Run only when the user types /deliver or names a ticket to deliver") |
| Frontmatter strictness | fine | unknown keys ignored | `name` optional; extra keys untested. Workflows (not skills) reject unknown keys |
| Fresh-agent phases | Task call; research → Explore, review/verify `readonly: true`; **no isolation** wording in the prompt | `explore` for research, `general-purpose` for review/verify | `research` subagent; review/verify via `self` or a custom `.agents/agents/reviewer.md`; workspace **`inherit`**, never `branch` |
| Questions | Main session only; `AskQuestion` if the model has it, else the numbered chat fallback (the Grok 4.5 default) | Chat fallback | Main session; chat fallback, or "ask like /grill-me" (one question, Recommended first). Subagents write `Open question:` and stop |
| Worktree | Flow creates it with `git worktree add`; **commit WIP at each phase end and push before long pauses**: AW cleanup may delete it | `git worktree add`, or `grok -w --ref <story-branch>` (never expires if user-made) | `git worktree add` in Local mode; don't use New Worktree mode for the story (base, path unknown) |
| Hand-off files | `.agents/handoff/` git-ignored: fine for AW reads [memory] | Fine for reads; only instruction files skip ignored paths | **Ignore only `.agents/handoff/`, never `.agents/`** (else skills vanish [snippet]); check the agent can read ignored files [memory]; fallback: `.git/info/exclude` keeps them unindexed but readable? untested |
| Orchestrator fit | Yes: main session owns worktree and questions, subagents report back | Yes; JS workflows could replace manual fan-out (opt-in) | Yes; App Agent Manager is the natural orchestrator view; Planning-mode artifacts duplicate `plan.md` |
| Hooks | Claude hooks load as-is | Separate `.grok/hooks` | Separate `.agents/hooks.json`; hooks stay speed only |
| Tracker | `acli` in terminal; Cloud Agents also via `@Build` in Jira/Linear | `acli` | `acli` or MCP |

Plan artifacts: in Antigravity Planning mode the agent writes its own implementation plan and walkthrough outside the repo. The flow must say: "`plan.md` in `.agents/handoff/<KEY>/` is the plan; an implementation-plan artifact may mirror it, never replace it." Same for Grok plan mode (plans saved in the home dir).

## 5. Switching to or from these tools mid-work

| Breaks | Tool | Mitigation |
|---|---|---|
| Story worktree deleted with its ignored hand-off files | Grok AW cleanup (manual worktrees included, no git-status check, cap 25) | Commit code each phase; plan/verify mirrored to ticket (already); `harness.md`: "Grok AW: raise `cursor.worktreeMaxCount` or keep the story worktree open in a window". Add to research-flows §3.4 |
| Tool-made worktree starts from wrong base | Grok TUI from current HEAD incl. uncommitted (good for story branch, bad if run from main checkout); Antigravity New Worktree base undocumented; Grok AW subagent worktree base undocumented | Status block path wins; only flow-made worktrees for the story |
| Plan lives in a tool artifact | Antigravity artifacts, Grok plan files in `~` | `plan.md` is the source; artifacts are views |
| Manual-only flag missing | Antigravity auto-invokes `/deliver` when a description matches | Guarded description; skill body first step "confirm the ticket key" |
| `CLAUDE.md`-only instructions | Antigravity, Grok AW (not documented) | `AGENTS.md` canonical, `CLAUDE.md` symlink (already C-22) |
| Nested `AGENTS.md` below workspace | Antigravity doesn't load | Keep the marked block in root `AGENTS.md` |
| Hooks don't carry | Antigravity `.agents/hooks.json` and Grok TUI `.grok/hooks` have own schemas; Grok AW reads Claude hooks | Check phase runs lane commands explicitly (already) |
| Question pending in a UI card | `AskQuestion`, `/grill-me` | `Open question:` in Status (already) |
| Same name, two copies | Grok AW reads `.agents/skills` and `.claude/skills` (symlink → listed twice?) | Eval for duplicates (research-flows risk 4); Grok AW is the Cursor case |
| `.agents/` ignored by mistake | Antigravity stops indexing | Generator writes `.agents/handoff/` to `.gitignore`, verify checks no broader pattern |
| Product churn | Cursor→Grok Build rename 2026-11-30, two config trees; Antigravity workflows deprecated, Gemini CLI retired | `harness.md` one line per tool, mechanisms only; fine-tune re-checks |

## 6. Risks

| # | Risk | Mitigation |
|---|---|---|
| 1 | Grok TUI doesn't read project `.agents/skills` and Claude compat doesn't cover project `.claude/skills` | Eval on fixture repo with `grok inspect` / `/skills`; fallback `.grok/skills/<flow>` symlink |
| 2 | Antigravity auto-triggers `/deliver` on loose matches (no manual-only flag) | Guarded description; first step asks for the key; eval a prompt that mentions "deliver" casually |
| 3 | Antigravity agent can't read git-ignored `.agents/handoff/` | Test; fallback: handoff dir outside ignore via `.git/info/exclude` |
| 4 | Grok AW cleanup deletes the story worktree | §5 row 1 |
| 5 | Antigravity 20k-token shared budget evicts large flows to name-only | Flows ≤60 lines (~1k tokens); few MCP servers eager |
| 6 | Secondary-source facts (acquisition price/dates, Windsurf origin) | Marked [snippet]; not load-bearing for design |

## 7. Proposed additions to map tickets

### Harness capability matrix (existing, `wayfinder:research`)

Additions:
- Scope: add **Grok Build** (Agents Window and TUI as separate rows: separate config trees `.cursor/` vs `.grok/`) and **Google Antigravity** (App, CLI, IDE share `.agents/`). Cursor rows now cite docs.grok.com; treat "Cursor" and "Grok Build AW" as one row.
- Columns fixed as: skill location, invocation, manual-only flag, subagents, worktree (who makes it, base branch, cleanup), question tool (main session / subagent), hooks, background runs, instructions file (names, nesting, ignored files), size caps.
- Open checks: Grok TUI project `.agents/skills`; Grok AW and Antigravity subagent worktree base branch; Antigravity skill args and generic question tool; Antigravity access to git-ignored files.

Context add: research-harness-grok-antigravity.md §1–§3; docs.grok.com/build (agents-window/skills, subagents, worktrees, hooks; features/project-rules, skills-plugins-marketplaces, worktrees, workflows); antigravity.google/docs (skills, rules-workflows, subagents, hooks, projects, permissions, commands/grill-me, migration/workflows-to-skills, migration/claude-code).

### Cross-harness skill packaging and switching (existing)

Question add: "…in Claude Code, Codex, Cursor/Grok Build (Agents Window and TUI), OpenCode **and Antigravity**…, and does a story worktree with git-ignored hand-off files survive tool-managed cleanup (Grok AW reclaims `git worktree add` worktrees)?"

Additions:
- Fixture eval rows: Grok AW lists `/deliver` once despite `.agents/skills` + `.claude/skills`; Grok TUI finds it (via which dir); Antigravity App and CLI find it, don't auto-invoke on a casual mention, read `.agents/handoff/` while git-ignored.
- Generation rules: ignore pattern exactly `.agents/handoff/`; descriptions carry the manual-only guard for tools without the flag; `plan.md` beats tool plan artifacts.
- Switch cases: start in Claude Code → resume in Antigravity after plan; start in Grok AW → leave the worktree idle past cleanup → resume elsewhere from ticket + branch.

Context add: claims C-57, C-58 (falsifiers extend to these tools); research-harness-grok-antigravity.md §4–§5.
Blocked by: unchanged.

### Harness and unharnessed flow variants (existing; small)

- `harness.md` gains two lines: "Grok Build: Task / explore subagent, no isolation; AskQuestion if offered, else chat; commit each phase (worktree cleanup)." "Antigravity: research/self subagent with workspace inherit; ask like /grill-me; plan.md beats the plan artifact."

### Proposed claim (ledger format)

| ID | Claim | Source(s) | Strongest critic | Evidence | Verdict | Falsified if | Map ticket |
|---|---|---|---|---|---|---|---|
| C-61 | `.agents/skills` + root `AGENTS.md` + `.claude/skills` symlinks also cover Grok Build and Antigravity with no extra pointer file | docs.grok.com skills; antigravity.google skills, rules | Grok TUI documents only `.grok/skills`; Antigravity has no manual-only flag | vendor guidance | preset | Grok TUI or Antigravity can't list or invoke `/deliver`, or Antigravity runs it unasked | Cross-harness skill packaging and switching |

## Sources (all fetched 2026-12-11 unless [snippet])

Grok Build: https://docs.grok.com/build · https://docs.grok.com/build/agents-window/skills · …/agents-window/rules · …/agents-window/subagents · …/agents-window/configuration/worktrees · …/agents-window/hooks · …/agents-window/agent/plan-mode · https://docs.grok.com/build/overview · …/features/project-rules · …/features/skills-plugins-marketplaces (fetched three times for exact wording) · …/features/subagents · …/features/worktrees · …/features/workflows · …/modes-and-commands · …/whats-new · https://cursor.com/changelog/multiplayer-slack (dated 2026-12-07) · https://techstartups.com/2026/11/30/cursor-rebrands-as-grok-build-following-spacex-acquisition-unveils-3-10x-faster-ai-coding-platform-to-challenge-claude-code-and-codex/ (dated 2026-11-30). 403, not read: x.ai/blog/grok-build-cli, x.ai/cli, thenewstack.io/spacex-cursor-grok-build, macobserver.com. [snippet]: americanbazaaronline.com/2026/12/01/…, letsdatascience.com, testingcatalog.com, forum.cursor.com threads on AskQuestion (165280, 152517, 173657, 172976), flaviocopes.com/ai-glossary/agent-skills.

Antigravity: https://antigravity.google/docs/skills · …/docs/rules-workflows · …/docs/slash-commands/ · …/docs/overview/ · …/docs/subagents/ · …/docs/hooks/ · …/docs/artifacts/ · …/docs/artifact-review/ · …/docs/migration/workflows-to-skills.md · …/docs/features/ · …/docs/projects/ · …/docs/mcp/ · …/docs/commands/grill-me/ · …/docs/permissions/ · …/docs/migration/claude-code/ · https://techcrunch.com/2026/05/19/google-launches-antigravity-2-0-with-an-updated-desktop-app-and-cli-tool/ (dated 2026-05-19). [snippet]: blog.pragmaticengineer.com (Windsurf origin), dev.to (Gemini CLI shutdown 2026-06-18), github.com/sickn33/antigravity-awesome-skills (`ask_user_input_v0`), third-party note on `.agents/` in `.gitignore`.
