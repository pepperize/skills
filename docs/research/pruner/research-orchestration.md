# pruner: who orchestrates a flow, and what each choice costs

Question: who owns the overview of a running flow (`/deliver`, `/unticketed`, `/fix-defect`), and how do phases run, so that tokens stay low, the user can watch, steer, resume and switch tools, review keeps fresh eyes, and the flow runs in Claude Code, Codex, Cursor and OpenCode? Includes concrete fixes for the two traps in research-flows §2.2 and §6 (risks 7, 8).

Inputs: `decisions.md` (binding); `research-flows.md` §1.2 phase table, §2 (traps, hand-off files, Status block), §3.4, §6; `research-noise.md` §3.2, §4 (budgets, flow profiles); `research-agile.md` §3, §5, §7 (ladder A0–A3, facts F1–F9); `research-frontier.md` (Cognition single writer, clean-context reviewer; Claude subagent facts). Prior art, read only: Repo A's orchestration doc, its step briefs (analyze, implement, review, verify) and its agent instructions file.

Notation: all web sources fetched or searched **2026-12-11**. Live vendor docs carry no publish date unless stated. **[memory]** = not re-verified. **[snippet]** = search-result or secondary text only. **[estimate]** = own arithmetic, not a measurement. Fetched content treated as data.

**Bottom line.** Preset = **task-bound orchestrator in a flow-owned worktree, HITL phases inline, AFK phases as subagents in that same worktree** (model b′ below). The orchestrator is the only session that talks to the user; one writer subagent does implement and is resumed across fix rounds; research, review and verify are fresh, read-only subagents. State lives only in `.agents/handoff/<KEY>/` plus ticket comments, so a crash, a tool switch or a cloud agent resumes from the Status block. The rung sets the phase mask: A0 and small A1 work runs as one session (model a) with one fresh reviewer. Repo A's chat-per-step (model c) stays as the opt-in "watch mode"; tracker-bound state (model d) is a mirror every model writes, not a separate orchestrator. Sequential phase subagents cost about the same as, or less than, one long session **[estimate]**; the 4–15× multipliers apply to parallel fan-out, not to phase splitting.

## 1. Evidence on costs

| Source | Date | Finding | What it means here |
|---|---|---|---|
| Anthropic, multi-agent research system, https://www.anthropic.com/engineering/multi-agent-research-system | 2025-06-13 | Agents ≈4× chat tokens; multi-agent ≈15× chat; token use explains ≈80% of BrowseComp variance. Poor fit: shared context, many dependencies, "most coding tasks". Subagents should write artefacts and return lightweight references. | The 15× is breadth-first parallel research. A phase pipeline is sequential and partitions context; the lesson that carries over is "artefacts by reference, not telephone". |
| Cognition, Don't Build Multi-Agents, https://cognition.com/blog/dont-build-multi-agents | 2025-06-12 | Share full context; actions carry implicit decisions; default is a single-threaded linear agent; Claude Code subagents answer questions, they don't write. | One writer per story. Plan decisions must reach the writer in full (plan.md Decisions, or a fork). |
| Cognition, Multi-Agents: What's Actually Working, https://cognition.com/blog/multi-agents-working | 2026-04-22 | Works: clean-context reviewer that sees only the diff; writes stay single-threaded; coder filters findings with fuller context. Fails: parallel writers; managers without codebase context over-prescribe; "agents assume they share state with their children". Devin Review ≈2 bugs/PR, ≈58% severe. No token figures. | Review and verify fresh; implement keeps one writer across rounds; the orchestrator must not over-prescribe (it hands over plan.md, not step-by-step code). Children report back through files, never implied state. |
| Claude Code subagents, https://code.claude.com/docs/en/sub-agents | live | Fresh context per subagent (except forks); `AskUserQuestion` removed from every subagent "even when listed in the tools field"; permission prompts still pass through; `isolation: worktree` branches "from your default branch rather than the parent session's HEAD"; subagents start in the main conversation's cwd, no `cwd` field, `cd` doesn't persist; resumable via `SendMessage` with full history; nest up to 3 levels; default background. | Trap 1 and 2 confirmed. The orchestrator itself must sit in the story worktree; resume-by-ID lets a paused subagent continue after the user answers. |
| Claude Code prompt caching, https://code.claude.com/docs/en/prompt-caching | live | A subagent's first request doesn't read the parent cache (own prefix, own warm-up), default 5-min TTL even on a subscription; the main conversation gets 1 h on a subscription. A **fork** inherits the parent prefix and reads its cache. Cache is effectively per machine **and directory**; sequential sessions share a prefix only if the startup git-status snapshot matches. Compaction rewrites the conversation layer; `/clear` is free. Model or effort switches mid-session recompute everything. | Fresh phase agents pay one prefix write each (small). A separate session per phase never reuses the previous one's cache (commits change the snapshot). HITL pauses longer than the TTL make the next orchestrator turn a full re-read: keep the orchestrator context small. |
| Claude API prompt caching, https://platform.claude.com/docs/en/build-with-claude/prompt-caching | live | Writes 1.25× (5 m) / 2× (1 h); reads 0.1× (0.05× Opus 5.5 / Sonnet 5.5); cache is org-scoped, not session-scoped; tools → system → messages invalidation order. | Long sessions re-read their whole history every turn at the read rate: cost grows with turns × context, i.e. roughly quadratically with session length. |
| Claude Code costs, https://code.claude.com/docs/en/costs | live | ≈$13 per dev per active day; agent teams ≈7× a standard session in plan mode; "delegate verbose operations to subagents"; "clear between tasks"; long-context and cache misses are the main reasons usage climbs. | Agent teams are too costly as a preset. Verbose check output belongs in the writer subagent or a trimmed run. |
| Claude Code skills, https://code.claude.com/docs/en/skills | live | `context: fork` + `agent:` runs a skill as a fresh subagent (not a conversation fork), background by default; `disable-model-invocation: true` also blocks preloading into subagents. | A phase skill can be its own subagent in Claude without per-tool agent files; not portable, so optional. |
| Codex subagents, https://learn.chatgpt.com/docs/agent-configuration/subagents | live | Spawned on request or "when applicable project or skill instructions request it"; inherit the parent's sandbox and approvals; "consume more tokens than comparable single-agent runs"; `max_concurrent_threads_per_session`; user can switch into a subagent thread (`/subagents`, app, IDE) and steer it. Cwd/worktree sharing and question rights not documented. | A skill sentence is enough to make Codex spawn phases. Watchability is better than Claude's. Cwd behaviour needs the prototype. |
| Codex worktrees, https://learn.chatgpt.com/docs/environments/git-worktrees | live | App-managed worktrees start from the **chosen** branch's HEAD in **detached HEAD**; ignored files don't move on Handoff unless listed in `.worktreeinclude` (doesn't apply to CLI-made worktrees); 15 kept, deleted on archive after a snapshot. | Correction to research-flows trap 1: Codex doesn't force the default branch, but detached HEAD and dropped ignored files still break the story. `.worktreeinclude` with `.agents/handoff/` is a cheap mitigation. |
| Codex `request_user_input` | community, [snippet] https://community.openai.com/t/feature-request-allow-request-user-input-in-default-mode/1395392 | Plan mode only; a Default-mode flag exists but is reported as not working in some clients. | Unchanged from research-flows: chat fallback by default. |
| Cursor / "Grok Build" subagents, https://docs.grok.com/build/agents-window/subagents.md (cursor.com 308-redirects) | live | Clean context; **share the parent's checkout by default**; isolated worktree or cloud VM per subagent on request (own branch, merged when the parent merges); `readonly: true`; resume by agent ID; only main agent and its direct subagents can spawn; parallel subagents "multiply token use substantially". Background Agents renamed Cloud Agents [snippet, https://cursor.com/docs/release-notes/cloud-agents]. | Default sharing is the wanted behaviour; never request isolation for story phases. Question tool for subagents undocumented. |
| OpenCode agents, https://opencode.ai/docs/agents/ | live | Subagents run "with fresh context in their own child sessions", always in the background, report when idle; launch control via `subagent` permission. Cwd and question tool in children not documented. | Same shape as Claude; child sessions are separate sessions, so watchability is likely good [memory: navigable in the TUI]. |
| Amp Handoff, https://tessl.io/blog/amp-retires-compaction-for-a-cleaner-handoff-in-the-coding-agent-context-race | 2025-11-14 | Amp replaced compaction with `/handoff`: a new thread with a drafted goal and selected files, user reviews what carries over; "you should basically never use compaction"; Codex compaction linked to declining accuracy over long sessions. | Phase boundaries are natural handoff points; a fresh context with a reviewed hand-off beats compaction inside one long session. |
| Salim et al., Tokenomics, https://arxiv.org/abs/2601.14470 | 2026-01-20 | ChatDev + GPT-5, 30 tasks: iterative code review ≈59.4% of tokens; input ≈53.9%; cost sits in refinement and verification, not first generation. | The only measured per-phase split found. Review loops, not plan or implement, are where budgets break: cap rounds (≤2) and keep reviewer context to diff + profile. |
| Bai et al., How Do AI Agents Spend Your Money?, https://arxiv.org/abs/2604.22750 | 2026-04-30 | Input tokens dominate; same task varies ≈2× between runs; more tokens ≠ more accuracy; harness choice changes consumption several-fold. | Differences between models b′, c and d (§2.2) are within run-to-run noise. Choose on quality and manageability; avoid only the structural multipliers (parallel fan-out, unbounded loops, long single sessions). |

No vendor publishes per-phase numbers for a plan → implement → review → verify pipeline. Anecdotal blog splits ("plan small, implement large, review small") contradict the one measurement above and are not used.

### 1.1 Token model [estimate]

Input-equivalent cost ≈ Σ over turns (context at that turn × read rate) + new tokens × write rate. A standard A1 ticket, assumed working sets: prefix P = 25k (system, tools, always-loaded block); research +40k over 15 turns; refine+plan +15k / 10 turns; implement +120k / 60 turns; check +20k / 8; review +40k / 20; verify +25k / 15. Read rate 0.1×.

| Model | Cached reads | Input-equivalent | Notes |
|---|---|---|---|
| (a) one session | ≈20M (context climbs to ≈285k; review and verify re-read implement's history every turn) | ≈2.4M | Likely compacts mid-implement: one more full read plus summary loss |
| (b′) orchestrator + sequential subagents | ≈10M (orchestrator ≈1.4M, research 0.7M, implement+check 6.7M, review 0.9M, verify 0.6M) | ≈1.5M | +4 prefix writes (≈125k); review/verify re-read files they need (counted) |
| (c) session per phase | as b′ + orchestrator reads each diff and hand-off | ≈1.6–1.7M | No cache reuse across sessions (git snapshot differs) |
| (d) tracker-rehydrated phases | as c + ticket comments per phase | ≈1.7M | Every phase cold |
| b′ + 4 parallel reviewers | +3 × review | ≈1.8M | Fan-out is where multipliers appear |

Reading: splitting phases roughly linearises cost; the difference between b′, c and d is small next to the ≈2× run variance (Bai). One long session is the expensive choice for full-phase tickets, and the cheapest for small ones (no prefix rewrites, no hand-off reads). Validate with the eval ticket in §8.

## 2. Who owns the overview

### 2.1 The candidates

- **(a) One long session** runs every phase. Continuity is perfect; context rot and self-review are the cost. Review in the same context is "author reviews itself" (research-flows risk 6).
- **(b) Orchestrator starts every phase, HITL ones included, as subagents.** Broken by trap 2: refine, grilling and plan approval can't ask the user from a subagent in Claude, Codex (Default mode) or, as far as documented, Cursor and OpenCode.
- **(b′) Orchestrator with HITL inline, AFK phases as subagents** (preset). One task-bound session owns the worktree, Status, user questions, gates and the check run; research/implement/review/verify are subagents in the same worktree.
- **(c) Orchestrator starts each phase as its own session** (Repo A). Each step chat is a top-level session, so it *can* ask the user (trap 2 disappears) and the user can open and steer it. Costs: starting sessions needs a launcher the tool may lack (Repo A relies on the Claude desktop app's session start; CLIs only have headless `claude -p` / `codex exec` / `opencode run` [memory], which can't ask either). Repo A already documents the fallback to general-purpose subagents, which brings trap 2 back.
- **(d) Tracker-bound orchestrator.** No long-lived orchestrator: state is the ticket (labels + comments) plus hand-off files; any session (local, cloud, another tool, another person) picks the next phase from it. Best for async, cloud agents and epics; worst for live steering; tracker latency and noise per phase.

### 2.2 Decision table

| | Tokens | Manageability (watch / steer / resume / switch tool) | Quality (context rot vs fresh eyes) | Portability (Claude, Codex, Cursor, OpenCode) |
|---|---|---|---|---|
| (a) one session | Cheapest for A0/small A1; most expensive for full tickets (quadratic re-reads, compaction) | Watch and steer: best. Resume: only from files if the flow writes them. Switch: at any point if Status is kept | Rot grows through implement; review is self-review | Works everywhere, no harness needed |
| (b) all phases as subagents | ≈ b′ | Questions deadlock or get guessed | Good | Fails trap 2 in all four |
| **(b′) HITL inline + AFK subagents** | ≈0.6× of (a) on full tickets [estimate]; small, bounded orchestrator | Watch: orchestrator yes, subagents partly (Claude task list; Codex and OpenCode can open child threads; Cursor resume ID). Steer: via orchestrator; resume subagent by ID. Crash resume and tool switch: from Status at phase boundaries | Fresh research/review/verify; one writer with continuity across fix rounds; orchestrator stays small so HITL turns stay sharp | All four have subagents; needs "phase subagents share the orchestrator's cwd" (Claude, Cursor documented; Codex, OpenCode to prototype) |
| (c) session per phase | ≈ b′ + 5–10% [estimate]; each session has the 1 h main-conversation TTL on a Claude subscription, so idle steering is cheaper | Watch and steer: best (each phase is a full chat; user answers questions there). Needs a session launcher or the user starts each chat | Same as b′; no continuity for the writer unless the user reopens its chat | Launcher only in some apps; headless CLIs lose the question tool. Plain-markdown fallback: the user runs `/deliver` again and it continues at Status |
| (d) tracker-bound | ≈ c + ticket reads | Watch: on the ticket, coarse. Steer: comments/labels. Resume and switch: best (any tool, machine, person, cloud) | Every phase fresh, including implement (loses continuity) | Needs a tracker CLI per tool; cloud agents read the ticket natively |

**Verdict.** b′ as the preset for ticketed flows; (a) for A0 and small A1, and for `unticketed`; (c) opt-in "watch mode" where the tool can start sessions; (d) not an orchestrator but a durability layer: every model mirrors plan, verify and escalations to the ticket (already in research-flows §2.3), so an epic or a cloud run can rehydrate.

### 2.3 What Repo A teaches

Keeps: per-step briefs ≤17 lines; "a step's chat message is not proof; the files and the diff are"; review doesn't read `implement.md` first; review → implement ≤2 loops; the orchestrator runs checks itself; side findings → sub-tasks; the explicit warning that `worker` runs from `main` and can't see the branch or the hand-off folder.
Changes: (1) analyze merges research and plan in a chat that may not be able to ask; split it so plan stays with whoever talks to the user. (2) Step chats need a launcher; make sessions-per-phase an option, subagents the default. (3) The implement step starts fresh every fix round; keep one writer and resume it. (4) Repo A's hand-off folder → `.agents/handoff/`, mirrored to the ticket. (5) The orchestrator "reads the diff before starting the next step": keep that to `git diff --stat` plus the hand-off file; the reviewer reads the full diff.

## 3. Trap 1: worktree isolation from the wrong base, ignored state dropped

1. **Flow-owned worktree, fixed path.** The orchestrator runs `git worktree add <path> -b <branch> <base>` itself (base from `git-and-prs.md`, the epic branch for an epic story), path `../<repo>-worktrees/<branch>` (preset) or `.worktrees/<branch>` (git-ignored). Reuse if it exists. Path, branch and base go into Status.
2. **The orchestrator moves into it before any phase.** Subagents inherit the orchestrator's cwd (Claude documented; Cursor "share the parent's checkout"); so the orchestrator session must run there: start the tool in that folder, or move the session (Claude `/cd`, referenced in the caching docs; Codex `--cd` [memory]). If the tool can't move, the orchestrator tells the user the one command to reopen there and stops (Status: worktree).
3. **Every phase prompt names the absolute worktree path** and says "run git as `git -C <path>` and use absolute paths" (Claude: `cd` doesn't persist between Bash calls). First action of every phase: `git -C <path> rev-parse --abbrev-ref HEAD` must print the story branch, else stop with an Open question.
4. **No tool-managed isolation for writing phases.** Never Claude `isolation: worktree`, Codex app-managed worktrees or Handoff, Cursor isolated subagents or Cloud Agents for the story's own phases. Allowed only for throwaway work that writes nothing back (a spike, a parallel read-only probe), and for `epic`, where the flow itself creates one worktree per story.
5. **State survives anyway.** Hand-off files stay git-ignored and are never committed forever (Repo B lesson). Three mirrors, in order: (a) ticket comments for plan, verify and every escalation (preset, already in research-flows); (b) `.worktreeinclude` line `.agents/handoff/` so Codex-managed copies carry it (cheap, harmless elsewhere); (c) opt-in for ticketless cross-machine work: commit hand-off files as one `chore(handoff): wip` commit that the deliver step drops before push (`git rebase` removing that commit; refused if pushed). (c) rewrites history and can leak notes into a PR if the drop fails, so it is not a preset.

## 4. Trap 2: subagents can't ask the user

1. **HITL phases never leave the orchestrator.** Refine (DoR gaps), grilling, plan approval at rung ≥ A2, review-loop escalation, deliver at A3, and any answer to an Open question run in the orchestrator, which holds the structured question tool (Claude `AskUserQuestion`, OpenCode `question`, Codex `request_user_input` in Plan mode, else numbered chat options with the preset first).
2. **AFK phases go to subagents:** research, implement, check-in-writer, review, verify. Their briefs say "you can't ask the user".
3. **Open question protocol.** A subagent that hits a decision it may not make: writes into its hand-off file and the Status block `Open question: <one question> · options: a) … b) … · pick: a · blocks: <phase>`, ends with that same line as its final message, and stops. It never guesses, waits or loops. It batches every question it has into one stop.
4. **Orchestrator loop.** On a final message or Status containing `Open question:`, the orchestrator asks the user (one question, options, its pick first), writes the answer under `Decisions` in `plan.md`, clears the line, then **resumes the same subagent** with the answer (Claude `SendMessage` to the agent ID, Cursor resume by ID, Codex steer the thread; OpenCode child session [memory]). Where resume isn't available, it respawns the phase with the plan's Decisions; the hand-off file holds the partial work.
5. **Unattended runs** (cloud agent, headless CLI, nobody to ask): the orchestrator also can't ask; it writes the question as a ticket comment, sets `human:refine` (or the team's label), and stops. The next run resumes from Status after a human answers on the ticket.

## 5. Fresh context or continuity, per phase

| Phase | Runs in | Context | Why |
|---|---|---|---|
| worktree | orchestrator | n/a | Owns path and Status |
| research | fresh read-only subagent (Explore-type) | ticket, Plan profile; returns ≤1.5k tokens, notes into plan draft | Reading is verbose; only the summary matters (Anthropic "references, not telephone") |
| refine, plan | orchestrator | research summary + user dialogue | HITL; decisions made here must reach the writer, so `plan.md` gets a Decisions section |
| implement | **one writer subagent**, resumed across fix rounds | plan.md (incl. Decisions), Implement + Test profiles | Single writer (Cognition); continuity across rounds lets the coder filter review findings with fuller context. Claude opt-in: a **fork** instead of a fresh agent carries the plan conversation and reads the parent's cache, at the cost of carrying research noise |
| check | writer runs it; orchestrator re-runs the gate command with trimmed output | Test profile | Verbose output stays in the writer; the gate result is proof the orchestrator saw itself (Repo A: orchestrator runs checks) |
| review | **fresh** subagent each round 1; round 2 may resume the same reviewer to check its own findings | diff from base, ticket, plan; not `implement.md` | Fresh eyes (Cognition, Anthropic "someone who didn't write the code"); review is the token sink (Salim 59%), so cap at 2 rounds and diff-scoped profile. Parallel reviewers per check or boundary only at A2 |
| verify | fresh read-only subagent | AC list, DoD rows, test output, `git diff --stat` | Evidence gathering independent of the author |
| deliver | orchestrator | PR profile | Labels, ticket state, rung decisions, never self-approve |

**The rung shrinks the phase set** (research-agile §5, research-flows C-60):

| Rung / size | Phases | Agents |
|---|---|---|
| A0 (docs-only, lockfile, test-only) | scope → edit → check → review → deliver | One session (a); review may be same-session, logged; A0 needs an independent reviewer per research-flows risk 6, so one fresh reviewer when the tool has subagents |
| A1 small (delta none, one boundary, plan ≤10 lines) | plan block → implement → check → review (+verify folded in: reviewer maps AC → evidence) → deliver | One session + one fresh reviewer |
| A1 standard | full | b′: research, writer, reviewer, verifier |
| A2 | full + refine HITL + plan gate; optional reviewer fan-out | b′ |
| A3 | worktree → research → plan → stop | Orchestrator + research only; a human takes over |
| `unticketed` | as A1 small; escalates to "needs a ticket" | One session + optional fresh reviewer |

## 6. The orchestrator contract (≤25 lines)

```markdown
# Orchestrator (one per story; the only session that talks to the user)
Owns: the worktree (path, branch, base), `.agents/handoff/<KEY>/plan.md` Status block, every user question,
  every gate (DoR, plan ok at A2+, review loop ≤2, rung at deliver), the check gate run, ticket comments and labels.
Never: writes product code or tests; reads full diffs (only `git diff --stat` and hand-off files); starts a phase
  outside the worktree; uses tool-managed isolation worktrees for story phases; approves or merges its own PR;
  starts two writers on one worktree; lets a subagent ask the user.
State file: `plan.md` top lines:
  Status: <phase> (round n) · branch <b> · base <base> · worktree <abs path> · rung <A0–A3> · last tool <tool>
  Agents: writer <id or none> · reviewer <id or none>
  Open question: <none | question · options · pick · blocks>
  Decisions: one line per user answer (date, question, answer)
Start: create or reuse the worktree, move the session into it, write Status, mirror plan to the ticket.
Phases: HITL (refine, plan, escalations, A3 deliver) inline. AFK (research, implement, review, verify) as
  subagents in the same cwd, prompt = the phase step text + abs worktree path + "you can't ask the user;
  on a decision write Open question and stop". No subagents in this tool: run the phase inline, write its
  hand-off file first, and log "same-session" in review.md / verify.md. How per tool: `docs/agents/harness.md`.
After each phase: read its hand-off file and `git diff --stat`; update Status; on Open question ask, record
  under Decisions, resume the same agent by ID (respawn if the tool can't).
Resume (crash, new day, other tool): read Status; check branch and worktree exist; trust files and commits, not
  chat; re-ask any Open question; restart the current phase from its hand-off file (agent IDs from another
  tool or session are void: respawn).
Unattended: questions go to the ticket with the refine label; stop.
```

## 7. Per-tool mapping

| Need | Claude Code | Codex | Cursor ("Grok Build" docs) | OpenCode |
|---|---|---|---|---|
| Orchestrator sits in the story worktree | Start `claude` there, or `/cd <path>` (caching docs) | CLI `codex --cd <path>` [memory]; app: open the folder as the project, not a managed worktree | Open the worktree folder; subagents share it by default | Run `opencode` in the folder |
| AFK phase as subagent, same cwd | Agent tool, general-purpose / Explore; never `isolation` | Ask in skill text ("spawn a subagent for review"); built-in explorer/worker/default; cwd sharing **to prototype** | Task call; never request isolated worktree/VM | `subagent` tool; child session; cwd **to prototype** |
| Fresh read-only reviewer | Explore (skips CLAUDE.md: brief names pages) or general-purpose with "don't edit" | explorer [memory: read-only] | `readonly: true` | Explore / a subagent with edit denied |
| Resume the writer across rounds | `SendMessage` to agent ID (full history, warm cache) | Steer the open subagent thread; user can switch in with `/subagents` | Resume by agent ID | Child session continue [memory] |
| Ask the user (orchestrator only) | `AskUserQuestion` | `request_user_input` in Plan mode; else numbered chat options | Chat options (no documented tool for subagents; main-agent tool [memory]) | `question` tool [snippet] |
| Subagent hits a decision | Open-question line, stop | same | same | same |
| Optional phase-as-skill | `context: fork` + `agent:` | Skill text asks for a subagent | n/a | `.opencode/commands` with `subagent: true` (research-flows §3.2) |
| Session per phase (watch mode, c) | Desktop app session start; CLI `claude -p` is headless (no questions) [memory] | App threads; `codex exec` headless [memory] | Agents window [memory]; CLI headless [memory] | `opencode run` headless [memory] |
| Avoid for story phases | `isolation: worktree` (default branch), `--worktree` sessions [memory] | App-managed worktrees (detached HEAD), Handoff without `.worktreeinclude`, cloud tasks on another branch | Isolated subagents, Cloud Agents unless pointed at the story branch | none documented |
| Cost levers | Subagent `model:` (Haiku/Sonnet for research), keep orchestrator small, no agent teams (≈7×) | `max_concurrent_threads_per_session` | Subagent model; avoid parallel fan-out | Subagent `model`, `steps` cap |

## 8. Risks

| # | Risk | Mitigation |
|---|---|---|
| 1 | Codex/OpenCode subagents don't share the orchestrator's cwd | Prototype first (§9); fallback: phases inline with hand-off files written first (unharnessed variant) |
| 2 | Orchestrator grows into a second long session (rot, quadratic cost) | Contract forbids full diffs and code; returns ≤1.5k tokens; orchestrator context budget (e.g. ≤60k) checked in evals |
| 3 | Writer loses the "why" from grilling | `plan.md` Decisions section, one line per answer; Claude fork as opt-in |
| 4 | Resume IDs are tool- and session-bound | Status records them as hints only; resume rule says respawn after a tool switch or restart |
| 5 | Subagent guesses instead of stopping | Brief line + review check "decisions not in plan.md Decisions" as a Blocking finding |
| 6 | Long HITL pauses expire the cache (5 min on API, subagents always 5 min by default) | Keep orchestrator small so a cold turn is cheap; Claude `promptCacheTtl: 1h` mentioned, not set (markdown only) |
| 7 | Reviewer fan-out multiplies cost | Only at A2 or when the user asks; one per check or boundary, read-only, diff-scoped |
| 8 | Unbounded review loops (review is ≈59% of tokens in the one measured pipeline) | ≤2 rounds then escalate (Repo A, consensus) |
| 9 | Opt-in committed hand-off leaks into the PR | Deliver step verifies the wip commit is gone before push; not a preset |
| 10 | Watch mode (c) depends on app-only launchers | It is opt-in; plain fallback = user re-runs `/deliver <KEY>`, which continues at Status |
| 11 | Two tools on one worktree at once | `last tool` in Status; a second tool only reads until the first is done |
| 12 | Token estimate wrong | Treated as hypothesis; eval in §9 measures a, b′, c on the same ticket |

## 9. Proposed claims (ledger format; merged into claims-ledger.md as C-73–C-78, was C-70–C-75)

| ID | Claim | Source(s) | Strongest critic | Evidence | Verdict | Falsified if | Map ticket |
|---|---|---|---|---|---|---|---|
| C-73 | Ticketed flows: orchestrator inline for HITL, AFK phases as subagents in the same worktree | Claude subagent docs; Cognition 2025/2026; Repo A | Session-per-phase is easier to watch | vendor + Repo A practice | core preset | Users can't steer subagent phases well enough, or resume fails | Orchestrator ownership and phase execution |
| C-74 | One writer, resumed across fix rounds; review and verify fresh each round | Cognition 2026 | Fresh writer avoids anchoring on its own mistakes | practitioner | preset | Resumed writers repeat rejected fixes more than fresh ones | Orchestrator ownership and phase execution |
| C-75 | Open-question protocol: subagent writes, stops; orchestrator asks, records, resumes | Claude AskUserQuestion removal; Codex Plan-mode gate | Subagents stop too often | untested | core preset | Questions are guessed or deadlock in evals | Harness and unharnessed flow variants |
| C-76 | Flow-owned worktree, orchestrator moves in; no tool-managed isolation for story phases | Claude isolation docs; Codex worktree docs; Cursor subagent docs | Parallel safety | vendor guidance | core preset | A phase runs on the wrong branch or loses hand-off state | Cross-harness skill packaging and switching |
| C-77 | Phase splitting is token-neutral or cheaper than one session on full tickets; fan-out is the multiplier | §1.1 estimate; Bai; Salim; Anthropic 15× | Prefix rewrites and rediscovery eat the savings | untested | preset | Eval shows b′ > 1.2× of (a) on the standard ticket | Evals with and without the baseline |
| C-78 | Tracker mirror, not a tracker-bound orchestrator | research-flows §2.3; Codex ignored files | Cloud-first teams want (d) | practitioner | preset | Cloud or cross-machine resume fails from ticket + Status | Cross-harness skill packaging and switching |

## 10. Proposed map changes (map-draft format)

New ticket:

### Orchestrator ownership and phase execution
`wayfinder:grilling`

## Question

Which session owns a running flow (one session, orchestrator + phase subagents, session per phase, tracker-bound), which phases run inline (HITL: refine, plan, approvals, escalations) and which as subagents (research, implement, review, verify), does one writer get resumed across fix rounds, when is a phase fresh, how does the rung shrink the phase set, and what is the ≤25-line orchestrator contract (owns, never, state file, start, resume)?

Context: research-orchestration.md §2, §5, §6 (preset b′, decision table, contract); research-flows §1.2, §2; Repo A's orchestration doc (story orchestrator, step chats, subagent fallback); Cognition 2025-06-12 and 2026-04-22; Claude subagent and prompt-caching docs; claims C-73, C-74, C-77, C-78.
Blocked by: Flow pool and phase catalog; Autonomy ladder and auto-merge eligibility.

New ticket:

### Phase-split cost and quality eval
`wayfinder:prototype`

## Question

On one fixture ticket per tool, how do one session (a), orchestrator + subagents (b′) and session per phase (c) compare on input-equivalent tokens (cache reads and writes), orchestrator context size, review findings caught, Open questions guessed vs raised, and resume after a forced restart or tool switch? Pass: b′ ≤1.2× of (a) tokens with more Blocking findings caught than same-session review, zero guessed decisions.

Context: research-orchestration.md §1.1 (estimate to falsify), §8; Bai et al. 2026 (≈2× run variance: use ≥3 runs each); Salim et al. 2026; claims C-75, C-77.
Blocked by: Orchestrator ownership and phase execution; Measuring exploration cost in skill evals.

Additions to existing tickets:
- **Flow pool and phase catalog**: per flow, add a column "runs in" (orchestrator / subagent / session) and the rung → phase-mask table (§5); split Repo A's analyze into research (AFK) and plan (HITL); `check` keeps a gate run by the orchestrator.
- **Harness and unharnessed flow variants**: add the Open-question protocol (§4) and the resume-by-ID row per tool (§7); the unharnessed variant runs every phase inline, writing each hand-off file before the next phase, with same-session review logged; Claude `context: fork` skills and forks as opt-ins, never presets; agent teams rejected as preset (≈7× tokens, experimental).
- **Cross-harness skill packaging and switching**: correct trap 1 (Codex managed worktrees start from the chosen branch, detached HEAD; Cursor shares the checkout unless isolation is requested); add `.worktreeinclude` with `.agents/handoff/`; add "the orchestrator moves into the worktree" per tool; agent IDs in Status are hints, void after a switch; prototype whether Codex and OpenCode subagents share the orchestrator's cwd.
- **Evals with and without the baseline**: add the forced-restart and tool-switch resume cases from the new eval ticket.

Wiring: Orchestrator ownership and phase execution ← Flow pool and phase catalog; Autonomy ladder and auto-merge eligibility. Phase-split cost and quality eval ← Orchestrator ownership and phase execution; Measuring exploration cost in skill evals. Harness and unharnessed flow variants also ← Orchestrator ownership and phase execution. Flow skill ↔ baseline flow profiles and SKILL.md and references split also ← Orchestrator ownership and phase execution.
