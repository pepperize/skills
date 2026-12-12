# When unticketed work needs a ticket
Status: proposed answer, not decided.

## Answer

**1. One rule, reusing the ladder.** `/unticketed` runs work up to the A1 small shape. It stops with "needs a ticket" when **any** row below holds. No new fact IDs and no size table: rows 1–2 come from the ladder (F1–F12), rows 3–6 from the flow's own shape.

| # | Stop when | Read from | Why it is a ticket, not ad-hoc |
|---|---|---|---|
| 1 | Computed rung ≥ A2: F1 AD-n / boundary / rule change, F2 needs rule change, F3 protected or other team's boundary, F4 baseline, policy, ops-contract, deploy/flag/prod config, F8 new package, F9 regulated, F11 irreversible, F12 freeze on a non-fix | ladder in `workflow-agreements.md#ladder` | A2 means "a human refines first"; A3 is human-only |
| 2 | Class max rung for this boundary is below what the change needs (e.g. `B-payments: all ≥A2` override) | same | Same as row 1 |
| 3 | Scope is more than one boundary or more than one change type (e.g. behaviour + refactor) | plan block | Preset size rule: one boundary, one change type, one PR (research-agile §2.3) |
| 4 | Plan block doesn't fit in ≤10 lines | plan block | Leaves A1 small; A1 standard needs the full phases that `/deliver` runs |
| 5 | Any cap hit: 3 fix tries on one check, 2 review rounds, 2nd fix-of-fix; or a `bugfix` with no repro test after the implement cap | flow caps (Flow pool §3–4) | The goal is unclear; refinement is the missing step |
| 6 | Work must move to another person or machine (not just another session or tool on the same checkout) | user says so | Hand-off files are git-ignored; durable decisions need a ticket |

Not a stop: delta `none` or one placement row; F7 tests modified (A1 + review); a refactor-only change in one boundary with tests green before and after; docs-only outside baseline files; spanning sessions or tools on the same checkout (`plan.md` with Status, as research-flows §2.3).

**2. When it checks.** Three points; the rung may only rise (Flow pool rule 5).

| Point | Input | Typical rows |
|---|---|---|
| Scope | goal in chat + routing rows | 1 (protected, baseline file), 6 |
| Plan | Scope files, predicted delta, new packages | 1–4 |
| Review | diff from base, delta verified by the reviewer | 1 (delta grew, F8, F4), 5 |

**3. What the stop does.** One message, one question:
`Needs a ticket: <row> (<fact IDs>, e.g. F3 B-payments). Options: 1) file the ticket draft below (pick) · 2) continue here as A2 · 3) cut scope to <smaller goal>.`
- Option 2 only for rung A2 (never A3, never rows 5–6). It runs the A2 mask in the same chat: plan gate (the user approves the plan block), full review, verify folded into review, PR (never a direct commit), `Rung: A2 (<facts>) · no ticket` in the PR next to `Structural-delta:`. The boundary owner still approves at merge (ladder). Repos without a tracker reach A2 work only this way.
- Option 1: the flow prints the draft; it files it through the tracker CLI only on the user's yes (labels only if opted in: `human:refine`). No push, no PR.
- Option 3: re-scope once; a second stop on the same goal offers only 1 or 2.

**4. What it leaves behind** (all three, nothing else):

| Artefact | Where | Content |
|---|---|---|
| Ticket draft (≤20 lines) | chat, and the ticket body when filed | `Title: <type>: <goal>` · Goal (one line) · Stopped on (row + fact IDs) · Plan draft (Scope, Approach, AC → check, Structural delta, Rung) · Done so far (branch@sha, checks with result, or "nothing") · Open questions |
| Branch | local, unpushed unless the user asks | commits made so far; never on the default branch |
| `plan.md` | `.agents/handoff/<slug>/` (git-ignored) | same draft + Status `stopped: needs a ticket · branch … · rung A2` |

`/deliver <KEY>` then reuses them: research reads the ticket body (the draft) instead of starting cold; worktree reuses the named branch (renamed to the key pattern) and moves `<slug>/plan.md` to `<KEY>/plan.md`. One line in each flow, no new file.

**5. Wording in `/unticketed`** stays one step (Scope) plus one line at Plan and Review: "re-check the stop table". The table above lives once, in `workflow-agreements.md#ladder` next to the eligibility line (one fact, one owner); the flow cites it.

## Why

- **The ladder already measures size and risk.** F1–F12 decide who refines and who merges (Autonomy ladder answer); a separate ticket threshold would be a second change scale, which decisions.md §How the skill runs forbids ("A0–A3 with the F-facts is the only change scale"). Row 1 replaces research-flows §5.2's list (protected boundary, baseline file, new dependency, delta beyond placement row): each item is an F-fact that sets ≥A2. Charter: `/unticketed` and the ladder stay aligned through one table (lowers after-change cost: one place to re-tailor).
- **Unticketed = A1 small** in every local source: research-orchestration §5 ("as A1 small; escalates to needs a ticket"), Flow pool §5 mask, Orchestrator answer §1. Rows 3–4 just state where A1 small ends.
- **Size by reviewability, not lines.** Google: one self-contained change; ~100 lines often fine, 1000 usually too large; "It's usually best to do refactorings in a separate CL from feature changes or bug fixes" (https://google.github.io/eng-practices/review/developer/small-cls.html). Review, not authoring, is the agent bottleneck (Newman et al., research-agile §2.3; 45.1% of merged agent PRs needed revisions, Watanabe https://arxiv.org/abs/2509.14745). Line counts stay opt-in (research-agile §2.3).
- **Refactor-only is not a stop.** Beck splits tidyings into their own small PRs, usually first, and treats structure changes as reversible and low-risk (Tidy First? ch. 16, https://www.oreilly.com/library/view/tidy-first/9781098151232/ch16.html; https://newsletter.kentbeck.com/p/management-separate-tidying). Forcing a ticket on them is the too-low threshold the ticket warns about. A refactor that moves placement or rules is already caught by F1.
- **Caps → ticket:** a cap hit means the goal wasn't refined (CC-3; Flow pool §3). Re-running it ad-hoc repeats the rework the objective counts.
- **Spans people → ticket, spans sessions → file.** Hand-off files are git-ignored and durable decisions go to the ticket (research-flows §2.3); the same checkout resumes from `plan.md` (M-C1).
- **Option 2 keeps integrity without ceremony.** A2 needs a human refine and owner approval (ladder §1). In `/unticketed` a human is already in the chat, so the plan gate there is the refine; the merge gate is unchanged. This is the answer to "too low pushes ad-hoc work into ticket ceremony" for repos without a tracker or for one-off A2 fixes. A3 stays a hard stop (rule changes need an ADR first, decisions.md).
- **Evidence gap, stated:** no study measures a ticket threshold for agent work. The table is a hypothesis; the evals read it (Falsifier).

## Open conflicts settled

The ticket has no "Open conflict:" line. Tensions found:
- **Stop list: research-flows §5.2 (four items) vs the ticket (adds rung >A1, size, spans sessions or tools).** Pick: rung ≥A2 subsumes §5.2; size = rows 3–4; sessions/tools on one checkout don't stop, other people or machines do. Smallest set that covers both.
- **"Refactor-only work needs a ticket" (testing-and-principles answer, deferred here) vs Beck/Google.** Pick: not a stop. One boundary, tests untouched and green, delta `none` → A1 inside `/unticketed`. Mixing it with a behaviour change trips row 3.
- **Hard stop (README §Goal "stops with needs a ticket") vs continue in chat.** Pick: stop is the default and option 1; continue only at A2 with the plan gate. See Needs the user 1.

## Assumed from blockers

- Flow pool and phase catalog: `unticketed` preset, phases scope → branch → plan (chat) → implement → check → review → commit; caps fix ≤3, review ≤2, re-plan after 2nd fix-of-fix; rung sets the mask and only rises.
- Autonomy ladder and auto-merge eligibility: A0–A3 from F1–F12, highest fact wins, class max rung with per-boundary overrides, `Rung:` PR line when labels are off.

## Disagrees with decisions.md

None. README §Goal says `/unticketed` "stops with needs a ticket when it grows"; option 2 is a choice offered at that stop, not a way past it. If the user reads "stops" as "always ends the flow", drop option 2 (Needs the user 1).

## Needs the user

1. Allow "continue here as A2" after the stop? **Pick: yes, A2 only, plan gate + PR + owner review.** Alt: hard stop always (more ticket ceremony; tracker-less repos can't do A2 ad-hoc).
2. Plan ≤10 lines as the size proxy (row 4)? **Pick: yes.** Alt: no size row, rows 1 and 3 only.
3. File the ticket through the tracker CLI on yes? **Pick: yes, draft printed first.** Alt: print only, the user files it.
4. Refactor-only in one boundary allowed ad-hoc? **Pick: yes.** Alt: always a ticket (Repo A-style teams can override).

## Falsifier

- **Too high (misses):** the structural eval tasks run through `/unticketed` (2 per fixture, Measures answer) don't stop, or an `/unticketed` PR merges with a reviewer-found delta of AD-n/boundary and no A2 record. Any miss fails it. Read by: M-I4 delta agreement, `Rung:` and `Structural-delta:` lines in `git log`.
- **Too low (ceremony):** the routine in-boundary task and the unticketed task stop in >1 of 3 runs, or option 2 is chosen in most stops (the table stops work humans think is ad-hoc). Read by: M-C4 human touches per change, stop rows in hand-off Status.
- **Hand-off useless:** `/deliver` on a filed draft re-asks questions the draft answered or re-does research from scratch. Read by: M-C1, exploration steps per task.
- **Option 2 leaks:** A2-without-ticket PRs show more reverts or fix-of-fix than ticketed A2 PRs of the same class. Read by: M-Q3 over fine-tunes. Then drop option 2.
- Holds across languages and harnesses: the rows read the baseline and the diff only; no tool capability is needed.
