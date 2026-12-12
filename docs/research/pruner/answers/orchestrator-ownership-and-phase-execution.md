# Orchestrator ownership and phase execution
Status: proposed answer, not decided.

## Answer

**1. Who owns a running flow** (preset = research-orchestration model b′; others by rung or opt-in):

| Case | Owner | Agents |
|---|---|---|
| `deliver`, `fix-defect` at A1 standard and A2 | one orchestrator session per story, in the story worktree | fresh research; one writer; fresh reviewer per round; fresh verifier |
| A1 small (delta `none`, one boundary, plan ≤10 lines), A0, `unticketed` | one session does every phase | one fresh reviewer where the tool has subagents; else same-session review, logged |
| A3 | orchestrator | research only; stops after plan, a human takes over |
| `epic` | epic orchestrator; each story runs the row above in its own flow-made worktree | ≤2 stories at once, no shared integration-test project (Repo A) |
| Session per phase ("watch mode") | opt-in, offered only when `harness.md` names a session launcher | same phases; user re-runs `/deliver <KEY>` to continue at Status |
| Tracker | never an owner; every model mirrors plan, verify and escalations to the ticket (C-78) | n/a |

**2. Where each phase runs:**

| Phase | Runs in | Fresh or continued | Input |
|---|---|---|---|
| worktree, refine, plan, escalations, deliver | orchestrator (inline, HITL) | continued | research summary, user answers |
| research | read-only subagent | fresh | ticket, Plan profile; returns ≤1.5k tokens |
| implement + check | one writer subagent | continued across fix rounds | `plan.md` incl. Decisions, Implement + Test profiles |
| check gate | orchestrator re-runs the gate command, trimmed output | n/a | Test profile |
| review | subagent, read-only | fresh every round; round 2 gets round 1's `review.md` + new diff | diff from base, ticket, plan; never `implement.md` |
| verify | subagent, read-only | fresh | AC list, DoD rows, test output, `git diff --stat` |

**3. Fresh vs continued, one rule:** a phase that judges (research, review, verify) is always fresh and gets only files. The orchestrator and the writer continue. The writer is respawned fresh only when (a) its agent ID is void (restart, other tool, other person), (b) the flow re-plans (after the second fix-of-fix, CC-3), or (c) its context passes the writer budget (eval-set, start ≤150k).

**4. One writer, one boundary:** one writer per story, never two writers on one worktree. A story touches one boundary; a two-boundary story is split at refine (DoR). If it can't be split, it keeps one writer and its rung is ≥A2. No standing agent per boundary (S-7). Parallel agents are read-only reviewers only, at A2 or on request (owned by Reviewer fan-out and vertical-flow recipe).

**5. Rung → agents** (phase mask itself is owned by Flow pool and phase catalog, C-60): research always runs except A0 and `unticketed`; the rung is fixed at plan. Before plan the orchestrator assumes A1. A rung raise after research adds the plan gate; a lower rung needs a non-author (Autonomy ladder rule).

**6. Worktree, one rule** (settles C-59 / C-73 / C-76): *the flow makes one worktree per story with `git worktree add` from the base in Status; the orchestrator sits in it; every phase, inline or subagent, runs in it. Tool-managed isolation (Claude `isolation: worktree`, Codex app worktrees, Cursor isolated subagents, cloud agents) only for work that writes nothing back.* Where a tool's subagents aren't confirmed to share the orchestrator's cwd (Codex, OpenCode, Antigravity: `?` in the harness matrix), the phase runs inline as its plain step until the fixture row passes. `unticketed` and A0 may branch in place when the tree is clean.

**7. Orchestrator contract** (goes into the `deliver` skill; ≤25 lines):

```markdown
# Orchestrator (one per story; the only session that talks to the user)
Owns: the worktree (path, branch, base), `.agents/handoff/<KEY>/plan.md` Status block, every user question,
  every gate (DoR, plan ok at A2+, fix ≤3 per check, review ≤2, rung at deliver), the check gate run,
  ticket comments and labels, the `Structural-delta:` line in the hand-off.
Never: writes product code or tests; reads full diffs (only `git diff --stat` and hand-off files); runs a phase
  outside the worktree; uses tool-managed worktrees for story phases; starts two writers; lets a subagent ask
  the user; approves or merges its own PR.
State: `plan.md` top lines
  Status: <phase> (round n) · branch <b> · base <base> · worktree <abs path> · rung <A0–A3> · last tool <tool>
  Agents: writer <id|none> · reviewer <id|none>   (hints only; void after restart or tool switch)
  Open question: <none | question · options · pick · blocks>
  Decisions: one line per user answer (date, question, answer)
Start: create or reuse the worktree, move the session into it (or print the one command to reopen there and
  stop), write Status, mirror the plan to the ticket.
Phases: HITL (refine, plan, escalations, A3 deliver) inline. AFK (research, implement, review, verify) as
  subagents in this cwd; prompt = step text + abs worktree path + "you can't ask the user: write Open question
  and stop". Tool without subagents: run the phase inline, write its hand-off file first, log "same-session".
After each phase: read its hand-off file and `git diff --stat`; update Status; on Open question ask, record
  under Decisions, resume the same agent (respawn if the ID is void). Keep own context ≤60k: above it, write
  Status and tell the user to re-run `/deliver <KEY>`.
Resume: read Status; check branch and worktree; trust files and commits, not chat; re-ask an open question;
  restart the current phase from its hand-off file.
Unattended: questions go to the ticket with the refine label; stop.
```

## Why

- **HITL inline, AFK as subagents:** subagents can't ask the user. Claude removes `AskUserQuestion` from every subagent "even if you list it" (https://code.claude.com/docs/en/sub-agents, fetched 2026-12-11). Codex surfaces only approvals from subagent threads and documents no question path (https://learn.chatgpt.com/docs/agent-configuration/subagents, fetched 2026-12-11). So plan and refine stay with the session that holds the question tool (research-orchestration §4; research-flows §2.2 trap 2). Charter: serves `/deliver`; lowers cost during (no guessed decisions → less rework); keeps collaboration.
- **Same worktree:** Claude subagents "start in the main conversation's current working directory", while `isolation: worktree` branches "from your default branch rather than the parent session's HEAD" (same page). Repo A's `worker` lesson is the same failure (research-orchestration §2.3). Codex documents sandbox inheritance but not cwd, so that stays an eval row (harness-capability-matrix answer §6).
- **One writer, fresh judges:** Cognition: writes single-threaded, a clean-context reviewer that sees only the diff works, parallel writers fail (https://cognition.com/blog/multi-agents-working, 2026-04-22; https://cognition.com/blog/dont-build-multi-agents, 2025-06-12). Claude resumes a subagent "with full conversation history" via `SendMessage` (sub-agents page), so the writer keeps its context across fix rounds.
- **Review round 2 fresh, not resumed** (deviates from research-orchestration §5's "may resume"): a resumed reviewer anchors on its own findings and can't be resumed after a tool switch anyway. Fresh-with-`review.md` works in every harness and keeps C-74 as written.
- **Cost:** sequential phase subagents are estimated at ≈0.6× one long session on full tickets; fan-out is the multiplier (research-orchestration §1.1 [estimate]; Anthropic ≈15× for parallel research, https://www.anthropic.com/engineering/multi-agent-research-system). Review is ≈59% of tokens in the one measured pipeline (Salim, https://arxiv.org/abs/2601.14470), hence the ≤2 cap and diff-scoped reviewer. One session for A0/small A1 avoids prefix rewrites where the phases are short (§1.1). Run variance ≈2× (Bai, https://arxiv.org/abs/2604.22750), so b′ vs (c) vs (d) is chosen on manageability, not tokens.
- **Orchestrator ≤60k:** long sessions re-read their history every turn, and HITL pauses past the cache TTL make the next turn a full re-read (https://code.claude.com/docs/en/prompt-caching; research-orchestration §8 risk 2, 6).
- **One boundary per story, no per-boundary agents:** S-7; research-sociotech §10; Team Topologies scoped context. Splitting at refine is cheaper than a writer holding two boundaries' rules.

## Open conflicts settled

- **C-59 vs C-76 vs C-73: one rule, not three.** They don't contradict; they are three clauses of one rule (Answer §6): flow-made worktree (C-76), orchestrator in it, all phases in it (C-59, C-73). This ticket owns the rule; Cross-harness skill packaging and switching owns only the per-tool "move in" mechanics; Harness and unharnessed flow variants cites it. The ledger keeps C-73 as the claim and folds C-59 and C-76 in as clauses, with the falsifiers of all three kept (wrong branch, lost hand-off state, contaminated review, unsteerable phases).
- **research-flows §7 vs research-orchestration §9 on claim count:** one rule (above). Three separate rules would put one fact in three owners.

## Assumed from blockers

- Flow pool and phase catalog: preset flows `deliver`, `unticketed`, `fix-defect`; Repo A's analyze split into research (AFK) and plan (HITL); caps fix ≤3 per check, review ≤2, re-plan after the second fix-of-fix (CC-3); the rung sets the phase mask (C-60).
- Autonomy ladder and auto-merge eligibility: A0–A3 from F-facts, fixed at plan; anyone lowers autonomy, only a non-author raises it; A3 stops for a human.

## Disagrees with decisions.md

None. One note: decisions.md lists `/deliver` phases starting with `worktree`; at A0 and A1 small this answer allows branching in place (`unticketed` too), which narrows, not overrides, that list.

## Needs the user

1. Review round 2: fresh reviewer with round 1's `review.md` (pick), or resume the same reviewer?
2. Watch mode (session per phase): offer only where `harness.md` names a launcher (pick), or always offer?
3. Orchestrator budget ≤60k with "re-run `/deliver`" above it (pick), or eval threshold only, no rule in the contract?
4. Two-boundary story that can't be split: one writer at ≥A2 (pick), or always split into two stories?

## Falsifier

- b′ costs >1.2× one session on the standard A1 ticket over ≥3 runs (C-77; `input_tokens`, `cache_read/write` in the cost eval config).
- Resume after a kill at phase N, in another harness, re-asks a confirmed answer or guesses a decision (M-C1; C-58).
- Subagent phases guess decisions instead of writing `Open question:` (eval count of decisions absent from `plan.md` Decisions; C-75).
- Fresh reviewer catches no more Blocking findings than same-session review on labelled diffs (M-I2).
- Resumed writers repeat rejected fixes more often than fresh ones (C-74; review rounds and fix tries per change, M-Q2).
- Orchestrator context passes 60k on the standard ticket (`orch_context_max`, Claude only).
- A phase runs on the wrong branch or misses hand-off files (fixture rows per tool; C-76).
- Users steer subagent phases worse than session-per-phase (M-C4 human touches; C-73).
