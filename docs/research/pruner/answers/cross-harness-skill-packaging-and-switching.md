# Cross-harness skill packaging and switching
Status: proposed answer, not decided.

## Answer

**1. Ship both, one source.** Each pooled flow exists once as text, in two places in the skill repo, kept byte-identical by a repo unittest:

| Where | What | Why it exists |
|---|---|---|
| `skills/<flow>/` (`deliver`, `unticketed`) | standalone flow skill, installable on its own, runs untailored | decisions §Skill split: the repo ships three skills; also the control arm of the with/without-baseline eval |
| `skills/pruner/assets/flows/<flow>/` | the template pruner deploys (all pool flows, not only the preset three) | installers copy skill folders one by one, so pruner can't reach a sibling at runtime; a copy keeps "doesn't depend on other skills" true |

Test rule: the two folders are equal; a mismatch fails the repo tests. No symlink between them (plugin installs treat symlinks differently).

**2. Deployed shape.** pruner copies the template into `.agents/skills/<flow>/` and tailors only marked blocks; everything else stays verbatim.

| Part | Owner | Content |
|---|---|---|
| Frontmatter `name`, `description` | template | `description` carries the manual-only guard ("Run only when the user types /deliver or names a ticket to deliver") for tools without a flag |
| `disable-model-invocation: true` | template | Claude Code, Cursor/Grok, OpenCode |
| `agents/openai.yaml` `policy.allow_implicit_invocation: false` | template | Codex |
| `metadata: {pruner-flow: <flow>, pruner-version: <x.y.z>}` | template | spec's string map; fine-tune diffs the copy against this version |
| `<!-- pruner:start project -->` block | pruner, rebuilt each run | doc home, `docs/agents/harness.md` path, check commands, profile pointers, default rung. Untailored default: "No baseline: read AGENTS.md and README; run the checks they name." |
| Body steps | template | unchanged; a hand edit outside the block is a drift row (Owned pages or marked blocks) |

First body step in every flow: "Confirm the ticket key (or goal); if none given, ask. Then Resume (rule 5)."

**3. Listing and invocation per tool** (committed files only; each row is a fixture eval row).

| Tool | Reads flow from | Invoke | Manual-only by | Listed twice? expected | Extra file |
|---|---|---|---|---|---|
| Claude Code | `.claude/skills/<flow>` symlink → `.agents/skills/<flow>`; pointer `SKILL.md` if symlinks off | `/deliver KEY` | flag | no: symlink to the same target loads once | symlink |
| Codex | `.agents/skills` | `$deliver KEY` | `openai.yaml` | no: doesn't read `.claude/skills` | none |
| Cursor = Grok AW | `.agents/skills`, compat `.claude/skills` | `/deliver KEY` | flag | **?** both dirs, same target | none |
| Grok TUI | Claude compat (`.claude/skills`), `.grok/skills` | `/deliver KEY` | flag | **?** | `.grok/skills/<flow>` symlink only if the eval fails |
| OpenCode | `.agents/skills`, `.claude/skills` | `@deliver`; `/deliver` via opt-in command shim | flag (`opencode/autoinvoke` equivalent) | possible: IDs come from the path, so two IDs; accept if both resolve to one file | opt-in `.opencode/commands/<flow>.md` |
| Antigravity | `.agents/skills` | `/deliver KEY`, args ? | guarded description + key-confirm step | no | none |

Duplicate rule: if a tool lists a flow twice and both run the same file, accept it (cost is one menu line). If the two entries can differ (pointer shim), drop the `.claude/skills` shim from that tool's path only when Claude Code isn't detected.

**4. State that switches with the work.** Only four things carry a ticket between tools: ticket key, branch, story worktree path, `.agents/handoff/<KEY>/`. Ticket comments mirror plan, verify and escalations.

| Rule | Shape |
|---|---|
| Ignore line | exactly `.agents/handoff/` in `.gitignore`; verify fails on a broader pattern (Antigravity stops indexing `.agents/`) |
| `.worktreeinclude` | one line `.agents/handoff/` (preset, harmless). It copies once at creation, so it's only for a Codex/Claude Handoff that moves the work, never for parallel copies |
| Agent and session IDs in Status | `hint (<tool>)`; void after a tool switch or restart: respawn the phase with `plan.md` Decisions |
| Tool plan artifacts (Antigravity, Grok, Claude plan mode) | views only; `plan.md` wins; a conflict is an Open question |
| `last tool` in Status | one writing tool per worktree; a second tool only reads until the first is stopped |
| Tool-managed worktrees | never for story phases (C-76); throwaway read-only probes only |
| Cleanup after merge (decisions.md round 2) | `cleanup` row in `development/index.md`: clean, fully pushed worktrees of merged branches only, never forced; the ci phase runs it for its own A0 merge, otherwise the user or their orchestrator. Tool cleanups (Grok AW interval) don't replace it and may remove a worktree first; resume step 2 recreates it from the branch |
| Grok AW | commit at each phase end; `harness.md` line on cleanup cap |

**5. Resume order** (one block in every flow, ≤8 lines):
1. Key given → find branch `*-<KEY>` (`git branch --list`), then its worktree (`git worktree list`).
2. Worktree gone, branch exists → recreate it at the Status path pattern from the branch, not from main.
3. `cd` there; `git rev-parse --abbrev-ref HEAD` must print the story branch, else stop with an Open question.
4. Read `.agents/handoff/<KEY>/plan.md` Status: phase, open question.
5. Hand-off dir missing → rebuild `plan.md` from the latest ticket plan comment and `git log base..HEAD`; set phase to the last mirrored one (plan → implement, verify → deliver); log "rebuilt from ticket" in `implement.md`.
6. `Open question:` set → ask it (main session), record under Decisions, clear, continue.

**6. Opt-in only** (confirmed): per-tool agent shims, Claude `context: fork` phase skills, agent teams (≈7× tokens), `.opencode/commands` shim, `.grok/skills` symlink, committed WIP hand-off.

**7. Fixture evals** (one fixture repo, pass/fail per cell; this is the prototype):
- List: each tool shows each flow; count entries; doesn't run it on "let's deliver this soon" (Antigravity, Cursor, OpenCode).
- Invoke: `KEY` reaches the flow in each tool; Antigravity without args asks for the key.
- Switch A: start `/deliver` in Claude Code, stop after plan; resume in Codex, then Antigravity: no re-asked question, same branch.
- Switch B: start in Grok AW, idle past cleanup; resume in Claude Code from ticket + branch (rule 5 step 5).
- Switch C: Codex app Handoff local → worktree: `.agents/handoff/` present via `.worktreeinclude`.
- Read: Antigravity and Grok TUI read the git-ignored `plan.md`.

## Why

- Charter: outputs `/deliver`, `/unticketed` and the alignment loop (version metadata → fine-tune drift). Cost: after the change (resume in another tool or by another person without re-asking; one source to fix). Constraint: collaboration kept; integrity kept because tailoring is confined to one marked block and checked like any page.
- One source, standalone + template: decisions §Skill split and §What the skill writes (exception for the flow skills). Installers copy folders separately; Claude notes plugin skills "handle symlinks differently" (https://code.claude.com/docs/en/skills), so an in-repo equality test is the cheapest single-owner guard.
- `.agents/skills` canonical (C-57, research-flows §3.2–§3.3): Codex scans `.agents/skills` cwd→root, follows symlinks, doesn't merge same names (https://learn.chatgpt.com/docs/build-skills); OpenCode reads `.opencode/skills`, `.claude/skills`, `.agents/skills`, IDs from path, later source wins, honours `disable-model-invocation` (https://opencode.ai/docs/skills/). Claude Code reads only `.claude/skills` and loads a skill "once even if several locations point at the same target" (https://code.claude.com/docs/en/skills), so the symlink adds no duplicate there.
- Manual-only per tool: Claude flag blocks model calls (same page); Codex `allow_implicit_invocation: false` keeps `$skill` working (build-skills page); Antigravity has none (research-harness-grok-antigravity §4; answers/harness-capability-matrix).
- Ignored state: Codex copies only `.worktreeinclude` matches into app-managed worktrees, not CLI or self-made ones; managed worktrees start detached (https://learn.chatgpt.com/docs/environments/git-worktrees, https://developers.openai.com/codex/app/worktrees). Claude reads `.worktreeinclude` for new worktrees, not when a `WorktreeCreate` hook replaces it (https://code.claude.com/docs/en/worktrees). Hence the flow-owned worktree plus ticket mirror (C-58, C-76, C-78; research-orchestration §3).
- Grok AW cleanup and Antigravity indexing traps: research-harness-grok-antigravity §5. Resume IDs session-bound: research-orchestration §8 risk 4.

## Open conflicts settled

No "Open conflict:" line in the ticket. Tensions settled:
- **decisions "doesn't copy, ship or depend on other skills" vs shipping `deliver`/`unticketed`:** decisions already exempts them. pruner carries its own template copy, so it depends on nothing at runtime; the standalone skills are a second consumer of the same text.
- **`harness.md` inside each skill (spec: references one level deep) vs one repo file:** one repo file `docs/agents/harness.md`, path set in the `project` block (blocker answer). Standalone untailored flows skip harness extras (rule 3 of the matrix: plain step).
- **`.worktreeinclude` as mirror (orchestration §3) vs stale copies:** keep the line; it's a move aid, never a sync; Status path and branch check stop work in a stale copy.
- **Duplicate listing as a failure (C-57 falsifier) vs harmless:** failure only if the two entries can run different text or a run starts twice.

## Assumed from blockers

- Harness capability matrix: as in answers/harness-capability-matrix (rows, rule "use an extra only if in your tool list now", project `docs/agents/harness.md` for detected tools).
- Flow pool and phase catalog: preset `deliver`, `unticketed`; other pool flows deploy the same way on opt-in.
- Harness and unharnessed flow variants: SKILL.md is the unharnessed variant; harness extras live only in `harness.md` (C-56); Open-question protocol C-75.
- Thin loaders per tool or one AGENTS.md block: shims exactly as its §3 table; `pruner-` whole-file ownership.

## Disagrees with decisions.md

None. Note: decisions names four tools; Grok Build and Antigravity are covered by the same files but stay eval-gated (C-61).

## Needs the user

1. Flow packaging: **standalone skills + identical template in pruner, unittest-checked** (pick), or templates only inside pruner (no standalone install)?
2. Tailoring: **one marked `project` block, rest verbatim** (pick), or free rewrite of the whole SKILL.md per project (stronger fit, no drift check)?
3. Duplicate listing in Cursor/OpenCode: **accept when both point at one file** (pick), or treat any duplicate as a failure?
4. Grok TUI and Antigravity: **covered by default files, eval-gated** (pick), or best effort without evals?
5. `.worktreeinclude` line: **written** (pick), or left out?

## Falsifier

- A tool fails to list or invoke a flow, runs it unasked, or lists two entries with different text: C-57/C-61 wrong for that tool; add its own shim. Read by: fixture eval pass/fail per cell.
- Switch A–C need a re-asked question or land on the wrong branch: C-58 wrong; Status needs more fields. Read by: Collaboration measure (resume from files alone; questions re-asked).
- Rebuild from ticket (rule 5 step 5) produces a plan that review rejects more than a normal plan: the ticket mirror is too thin. Read by: review rounds per change (Cost).
- Teams hand-edit deployed flows outside the `project` block on most repos: one block is too small; widen it. Read by: drift items per fine-tune (Integrity).
- Tailored flow shows no fewer exploration steps than the untailored standalone flow on the same ticket: tailoring isn't worth its upkeep. Read by: exploration steps and doc tokens per task.
