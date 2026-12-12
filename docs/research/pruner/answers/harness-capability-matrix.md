# Harness capability matrix
Status: proposed answer, not decided.

## Answer

Three parts: one dated matrix inside pruner, one question contract, one fallback rule. Projects get only the lines for their detected tools.

**1. Where it lives.** `pruner/references/harness-matrix.md`, ≤60 lines, a `checked: <date>` line per row. Setup reads it to write the project's `docs/agents/harness.md` (≤30 lines, detected tools only; research-flows §3.3 option b). Fine-tune re-checks rows older than 6 months or for newly detected tool dirs. The matrix proposes; the running agent's own tool list decides (rule 3).

**2. Matrix (fixed columns; `?` = undocumented, becomes an eval row).**

| Tool | Skill dir (project) | Invoke | Manual-only | Subagents | Worktree: maker · base · cleanup | Ask: main · subagent | Hooks | Background | Resume by ID | Instructions: names · nesting · ignored | Caps |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Claude Code | `.claude/skills` (symlink to `.agents/skills`) | `/deliver KEY` (`$ARGUMENTS`) | `disable-model-invocation: true` | `.claude/agents`; 3 levels | `isolation: worktree` · default branch · removed if unchanged | `AskUserQuestion` · none | `.claude/settings.json` | background subagents | `SendMessage` to agent ID; `--resume` | `CLAUDE.md` (not AGENTS.md) · nested on demand · n/a | skill body <500 lines |
| Codex | `.agents/skills`, cwd→root | `$deliver KEY`, `/skills` | `agents/openai.yaml` `allow_implicit_invocation: false` | `.codex/agents/*.toml`; on request or when a skill asks | app only · detached HEAD · on archive; ignored files need `.worktreeinclude`; CLI none | `request_user_input` Plan mode only · none | ? | ? | steer thread; `codex resume` [memory] | `AGENTS.md`, override · root→cwd · ? | 32 KiB total |
| Cursor = Grok Build AW | `.agents/skills`, `.cursor/skills`, compat `.claude/skills` | `/deliver KEY` | `disable-model-invocation: true` | `.cursor/agents` (+`.claude/agents`); 1 level | subagent on request · ? · **interval cleanup incl. `git worktree add`, cap 25, no git-status check** | `AskQuestion` Plan mode, model-dependent [snippet] · none | `.cursor/hooks.json` + Claude hooks | `is_background`, Cloud | subagent by ID | `AGENTS.md` root+nested, `.mdc` rules · yes · ? | rules <500 lines |
| Grok Build TUI | `.grok/skills`; Claude skills (path unstated); project `.agents/skills` **?** | `/deliver KEY` (arg passing ?) | `disable-model-invocation`, `user-invocable` | `.grok/agents`; JS workflows | `grok -w --ref` · HEAD incl. uncommitted · user-made never expire | none · none | `.grok/hooks/*.json` + `/hooks-trust` | `/loop`, `/tasks`, workflows | ? | AGENTS.md + CLAUDE.md family · root→cwd · **ignored skipped** | none |
| OpenCode | `.agents/skills`, `.opencode/skills`, `.claude/skills` | `@deliver` / skill tool; `/deliver` via 3-line command shim | `disable-model-invocation: true` | `.opencode/agents`; `subagent` tool | none | `question` · ? | plugins [memory] | child sessions | session ID [memory] | `AGENTS.md` (CLAUDE.md fallback [memory]) · ? · ? | none stated |
| Antigravity (App/CLI/IDE) | `.agents/skills` workspace→root | `/deliver KEY` (args **?**) | **none**: guarded description | `.agents/agents`; async, depth 10; workspace `inherit`/`branch`/`share` | per conversation · **?** · ? | `/grill-me` cards, generic tool ? · approvals bubble up only | `.agents/hooks.json` (own schema) | async subagents, Remote Agents | ? | `AGENTS.md`/`GEMINI.md` · workspace→root, not below · **?** | 24 KB/file; 20k-token shared budget |

**3. One rule for missing capabilities** (goes into every flow, one line): "Use a harness extra only if it is in your tool list now; else follow the plain step." Tables never override the live tool list (superpowers' Codex mapping says the same). Plain steps per capability stay as research-flows §2.1.

**4. Question contract** (what replaces `AskUserQuestion` everywhere):

| Field | Rule | Why this size |
|---|---|---|
| Questions per call | ≤4; fine-tune ≤3 | Claude max 4; Codex smaller [memory: 1–3] |
| Options | 2–4, preset first, labelled "(Recommended)" | Claude 2–4 |
| Other | never written as an option; tools add it; chat fallback ends "or tell me" | Claude, OpenCode, `/grill-me` add it |
| Multi-select | only for set questions (tools, flows) | Claude `multiSelect`, OpenCode `multiple` |
| Text | question ≤100 chars, header ≤12 chars | Claude chip limit |
| Who asks | main session only; subagents write `Open question:` and stop (C-75) | no tool offers it to subagents |
| Fallback | numbered chat list, same order, one message per call, answers parsed as `1b 2a` | Codex Default mode, Cursor/Grok with Grok 4.5, Grok TUI, headless |

Codex: setup says once "switch to Plan mode for clickable questions"; it never blocks on it.

**5. Per-tool generation rules** (only those with an effect):
- Antigravity: description carries the manual-only guard; first step "confirm the ticket key; ask if none given"; root `AGENTS.md` only; ignore exactly `.agents/handoff/`, never `.agents/`.
- Grok AW: `harness.md` line "commit at each phase end; story worktree may be reclaimed".
- OpenCode: opt-in `.opencode/commands/deliver.md` shim for `/deliver`.
- Tool-managed worktrees (all rows): never for story phases (C-76).

**6. Open checks become fixture eval rows**, not more reading: Grok TUI lists `/deliver` from `.agents/skills` (else `.grok/skills` symlink); Grok AW and Antigravity subagent worktree base; Antigravity passes `KEY` after `/deliver`, doesn't run it on a casual "deliver", reads git-ignored `.agents/handoff/`.

## Why

- Output: `/deliver`, `/unticketed` (harness variant) and setup's question rounds. Cost: before the change (questions answered once) and after (resume in another tool, no re-asking). Constraint: collaboration; no capability claimed that a tool lacks.
- Rows: research-flows §2.2, §3.2; research-harness-grok-antigravity §1.2, §2.2, §3; research-orchestration §3, §4, §7.
- Claude: subagents lose `AskUserQuestion`; `isolation: worktree` "branches from your default branch"; resume via `SendMessage`; 3 nesting levels (https://code.claude.com/docs/en/sub-agents). 1–4 questions, 2–4 options, `multiSelect` (https://code.claude.com/docs/en/agent-sdk/user-input).
- Codex `request_user_input` Plan-only, Default-mode flag experimental: community and PR traces only (https://community.openai.com/t/feature-request-allow-request-user-input-in-default-mode/1395392, https://github.com/openai/codex/discussions/7355). Not an official doc, so it is the fallback case.
- OpenCode `question`: prompt, choices, `multiple`, free text always allowed; needs a client with the form (https://opencode.ai/docs/tools/).
- Grok TUI: "Grok automatically reads Claude Code … skills", no project `.agents/skills` path (https://docs.grok.com/build/features/skills-plugins-marketplaces). Antigravity: no manual-only switch, no argument mechanism (https://antigravity.google/docs/skills).
- Missing-capability practice: superpowers keeps per-tool mapping files and says trust the actual tool list (https://raw.githubusercontent.com/obra/superpowers/main/skills/using-superpowers/references/codex-tools.md); mattpocock setup skills ask one section at a time in chat with the pick first (research-github §2). Both fit rule 3 plus the chat fallback.
- One matrix in pruner, few project lines: product churn (Cursor→Grok Build 2026-11-30, Antigravity workflows deprecated) makes a dated single owner cheaper than copies (grok-antigravity §5 last row; one fact one owner).

## Open conflicts settled

- **Cursor question tool: "none documented" (research-flows §2.2) vs `AskQuestion` (grok-antigravity §1.2).** Pick: `AskQuestion` exists but is Plan-mode and model-dependent; treat it as optional via rule 3. Both files are then right.
- **Cursor and Grok AW: one row or two.** One row: same app, same `.cursor/` tree. Grok TUI is its own row.
- **Batch size: decisions "≤4 per call" vs Codex's smaller cap.** Keep ≤4; the Codex fallback is chat, where the cap doesn't bind.
- **Use tool-managed worktrees where they exist?** No, for story phases (orchestration §3, C-76); Grok AW cleanup and Claude's default-branch base are the evidence.

## Assumed from blockers

None: not blocked.

## Disagrees with decisions.md

None. One caveat: decisions §How the skill runs names "Codex equivalent" as the question tool; in Codex Default mode it isn't available, so pruner falls back to chat there.

## Needs the user

1. Grok TUI and Antigravity: supported targets with fixture evals (pick), or best effort with no evals?
2. Matrix home: pruner `references/harness-matrix.md` with project lines only for detected tools (pick), or a full copy in each project?
3. Codex question rounds: chat fallback plus one Plan-mode hint (pick), or require Plan mode for setup?

## Falsifier

- A fixture run where a tool lists or invokes `/deliver` wrongly, runs it unasked (Antigravity), or a matrix cell proves false: fix the row; three wrong rows in one fine-tune cycle means the matrix costs more than rule 3 alone, drop it to a one-line tool list. Read by: eval pass/fail per row.
- Questions in chat fallback get more re-asks or "Other" answers than tool-rendered ones: tighten the fallback format. Read by: Collaboration measure, questions re-asked and sections confirmed vs bulk-accepted (README §How we know it works).
- A switched tool can't resume from Status without asking again (C-58): read by the same Collaboration measure.
