# Open validation prompt for other agents

Paste as is into an agent with different capabilities (deep web research, a different coding harness, code execution). Self-contained: it needs no repo access. Ask for the result as one markdown file, `research-validate-<agent>.md`.

---

You're invited to challenge a design, not to confirm it. We're building **pruner**, an open-source, language- and harness-agnostic agent skill. It discovers, establishes and continuously improves a project's tailored SDLC architecture, as three coordinated outputs in the project: a thin, frozen baseline (architecture, engineering principles, quality gates, working agreements, SDLC flows), a tailored `/deliver` skill for ticket-driven work and a tailored `/unticketed` skill for ad-hoc work. The baseline defines how the project works; the skills operationalize it; structural-fit review and continuous feedback keep the three aligned.

**The objective** is to reduce the total cost of change over the software's lifetime (refining, building, reviewing, fixing, re-fixing, extending), while keeping architectural integrity, delivery quality and efficient collaboration between humans and agents. Judge every part of the design by that objective, not by how complete or elegant it is.

Its stance: humans and coding agents grow the architecture together, the way gardeners tend a bonsai:
- **Wiring and pruning over blueprints:** light guide wires and shears instead of walls.
- **Shared roots, many gardeners:** check the roots before cutting, leave a note for the next gardener.
- **Respect the natural grain:** small, reversible steps, no rip-and-replace.

What it does today, as a design (nothing is built yet):
- **Setup interview.** A first run interviews the user (one topic per question, a researched preset first, alternatives, "Other"). It writes a thin markdown baseline into the repo's `docs/`:
  - boundaries, with what each owns and doesn't own;
  - placement rules ("to add X, touch Y");
  - dependency invariants (AD-n, each "checked by" an existing command or a review check);
  - exact build, test and lint commands;
  - a per-boundary testing matrix, ADRs, and a short glossary.

  Markdown only: nothing is installed and no CI is configured.
- **Routing.** A small block in AGENTS.md/CLAUDE.md routes agents ("touching X → read page Y") instead of letting them scan the codebase. Target: about 2k tokens of docs per simple task.
- **Structural-fit review.** Any reviewer, human or agent, checks a diff against the baseline and returns a verdict: fits / deviation / needs rule change, citing the rule IDs.
- **Re-runs prune.** They show drift (doc says X, code says Y), and they delete rules that never prevented a mistake.
- **Sibling flow skills.** `deliver` (ticketed: research → plan → implement → check → review → verify → deliver) and `unticketed` run the per-task loop. pruner installs them into the project. They must work across Claude Code, Codex, Cursor/Grok Build, OpenCode and Antigravity, including switching harness mid-task. State lives in hand-off files plus the ticket.
- **Autonomy ladder.** Facts about a change (structural delta, new dependency, protected path, …) put it on one rung, A0–A3. The rung decides the gates and who may merge.
- **Two kinds of check.** Every check is either `mechanical` (a project command with an exit code, run the same way locally and in CI; failures block) or `judgment` (a reviewer reading the diff against cited rule IDs). A judgment finding blocks only with a cited ID plus file evidence.
- **Trigger for re-runs.** Flows write a `Structural-delta:` commit trailer. A re-run starts from the non-`none` trailers since its last run.

Our evidence base is thin in places. We lean on Gloaguen et al. (ICLR 2026, arXiv 2602.11988): LLM-generated context files cost +20–23% for no gain; developer-written ones helped a little; overviews didn't shorten exploration. We also lean on Lulla et al. (2026): a good AGENTS.md gave −28.6% runtime and −16.6% output tokens on small PRs.

**First, say what you can do:** web research, run a given harness, execute code, read papers in full. Then pick the questions below where your capabilities give the strongest evidence. Skip the rest, or add your own.

1. **The studies.** Read Gloaguen and Lulla in full. Do they support these numbers we cite?
   - "removing testing guidance cut cost 16–21% with no accuracy loss";
   - "explicit tool instructions: uv used 1.6x vs <0.01";
   - "developer-written beat generated, p=0.038".

   What do they actually say about file and module pointers, and about a generated draft that a human then confirms? Any newer or contradicting studies?
2. **Routing.** Is there any evidence, or a cheap experiment you can run, that "touching X → read Y" pointers cut exploration steps or tokens without hurting correctness? How would you design the with/without eval so it can falsify the idea?
3. **Review by LLM.** How precise are LLM reviewers at judging architectural fit against written rules? One agentic reviewer vs several parallel ones (Cursor Bugbot reportedly moved from 8 voting passes to one agent)? What false-positive rate makes teams start ignoring a gate, and is our mechanical/judgment split the right line?
4. **Harness facts** (run them if you are one of these tools; cite docs and dates otherwise). Per tool:
   - where project skills load from (`.agents/skills`, `.claude/skills`, …);
   - how to make a skill manual-only;
   - whether subagents can ask the user questions;
   - how worktrees are created and cleaned up (and whether cleanup deletes git-ignored hand-off files);
   - how AGENTS.md/CLAUDE.md and nested files load, and the size caps;
   - whether a task started in one tool can resume in another from files alone.
5. **Guide wires as fitness functions.** Does *Building Evolutionary Architectures* (Ford, Parsons, Kua), with fitness functions, give a better frame than our ad-hoc gates? What about Tidy First, strangler fig, or architecture decision records at scale? Where does the bonsai metaphor mislead?
6. **Risk tiers and autonomy.** What do teams actually do to let agent PRs auto-merge? What evidence exists on change-fail rates by change type? Is one scale (rung = gates + merge rights) enough, or do change size and merge authority need separate scales?
7. **Docs that stay alive.** Evidence on doc rot. Does any team or tool prune architecture docs on a schedule, delete rules that are never cited, or detect drift without enforcement tooling? What makes many gardeners (concurrent PRs, parallel agents) collide on shared docs, and what avoids it?
8. **Measuring the objective.** How would you measure total cost of change for one repo with and without pruner: exploration tokens, review rounds, rework (DORA deployment rework rate), human minutes? Which of these can a small eval read, and which need months of `git log`? What keeps a baseline change and the two flow skills that cite it aligned?
9. **Blind spots.** What would make pruner fail or be ignored in practice? What is missing that a project needs on day one? What would you cut?

**Rules for your answer:**
- Cite the source and its date for every claim.
- Mark what you ran yourself [ran], read in full [read], saw only as a snippet [snippet], or recall from memory [memory].
- Disagree freely. A refuted assumption is worth more than a confirmed one.
- Give a confidence level (high/med/low) per finding, and for anything you recommend, what result would prove it wrong.
- Keep it under 250 lines. End with your top 5 changes to the design, ranked.
