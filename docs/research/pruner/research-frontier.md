# Frontier-lab and vendor guidance: context, agent-friendly architecture, dev flows

Research for `pruner`. Accessed 2026-12-11. Gloaguen et al. (ICLR 2026) and Lulla et al. (2026) are left out on purpose.
"Date" is the publish date, or "undated (live docs)" with any last-updated stamp. Lines marked [secondary] come from press or search snippets only. Lines marked [memory] are older posts I did not fetch again.

## Sources

### Anthropic

**Claude Code: Best practices**: https://code.claude.com/docs/en/best-practices. Live docs, undated, current Opus 5.5 era.
- Write down only what Claude can't find by reading the repo, or would have to rediscover every session. Two-question test: could it find this by reading the code, and would it actually go and look? If both answers are yes, leave it out.
- CLAUDE.md should hold exact test, typecheck and lint commands, places where the code misleads (a legacy pattern not to copy, a directory that looks dead but isn't), decisions that aren't in the repo, and anything corrected twice.
- The "What you can stop doing" table lists **"Describe your architecture and file layout in CLAUDE.md"** as outdated advice: "Claude reads the repo itself." It also retires ALL-CAPS emphasis, subagents "to protect context", and "think harder".
- Split deterministic from non-deterministic: CLAUDE.md and skills are guidelines; anything that must always hold belongs in a hook, deny rule or CI. "If you keep adding emphasis to a CLAUDE.md line… it belongs in a hook." Keep the enforced set small ("if you're at forty, most are preferences").
- Give it a pass/fail check, and ask for evidence (command plus output). Review by "someone who didn't write the code": `/code-review` runs in a fresh subagent. Spec-review prompt pattern: "review the diff against SPEC.md… report gaps… **skip style**". "A reviewer asked to find problems will always find *something*."
- Parallel work: one worktree per session. `/batch` splits a mechanical change into 5–30 units, each in its own worktree and PR.
- For pruner: the strongest counter-signal. A layout or architecture summary in the always-loaded file is now officially discouraged. Keep only non-inferable rules, places where the code misleads, and pointers there. Everything else goes on on-demand pages.

**Claude Code: Memory**: https://code.claude.com/docs/en/memory. Live docs, undated.
- Aim for under 200 lines per CLAUDE.md. Contradictions make Claude pick one at random. `/doctor prompt-audit` flags stale, contradictory and old-model instructions, and paths to files that no longer exist.
- Subdirectory CLAUDE.md files load on demand when Claude touches a file there. `.claude/rules/*.md` with `paths:` globs load only for matching files. `@imports` go up to 4 hops deep and expand at load time (they don't save context).
- AGENTS.md is read natively, but only when there is no CLAUDE.md; otherwise import it from CLAUDE.md.
- For pruner: the marked block in AGENTS.md/CLAUDE.md must use links (backticked paths), not `@imports`, or the topic pages get loaded every session.

**Claude Code: Monorepos and large codebases**: https://code.claude.com/docs/en/large-codebases. Live docs, undated.
- Two levels: a root file for rules that apply everywhere, plus a per-directory CLAUDE.md for each package or subsystem (commands and local conventions), kept by that directory's owner.
- Cut reading: `Read` deny rules for generated, vendored and build output; LSP code-intelligence plugins instead of grep; `worktree.sparsePaths`; per-directory skills; an MCP code-search server if one already exists.
- Revisit after major model releases. A Stop hook can read the transcript and propose CLAUDE.md updates.
- Cross-package change: plan first. The plan file is re-injected after compaction.
- For pruner: per-area pages map onto per-directory CLAUDE.md or `paths:`-scoped rules. Don't invent a new loading mechanism.

**Claude blog: How Claude Code works in large codebases**: https://claude.com/blog/how-claude-code-works-in-large-codebases-best-practices-and-where-to-start. **2026-05-14**.
- Use agentic search on the live tree and skip index pipelines that go stale. Add a **lightweight map**: a root markdown file listing top-level folders with one-line descriptions, layered so subdirectory files add detail on demand.
- Root CLAUDE.md: "pointers and critical gotchas only". Subdirectory files: local conventions and test/build commands.
- A read-only subagent maps a subsystem into a file, then the main agent edits from it. Don't mix exploration and editing in one session.
- Name an owner (DX team or a DRI) for CLAUDE.md conventions. Review the setup every 3–6 months and after model releases.
- For pruner: this is the closest official match. A thin map plus on-demand depth, with a named owner and a review cadence.

**Claude Code: Code Review (managed)**: https://code.claude.com/docs/en/code-review and https://code.claude.com/docs/en/code-review-customize. Launch blog https://claude.com/blog/code-review dated **2026-03-09** (GA reported 2026-10-15 [secondary]).
- Four stages: find (several agents in parallel) → verify (filter false positives) → rank/dedupe by severity → post. Anthropic reports <1% of findings marked incorrect and substantive comments on 54% of PRs (up from 16%).
- Reads root CLAUDE.md plus the CLAUDE.md in each changed file's parent directories. **REVIEW.md** (root plus per-subdirectory) holds review-only rules: redefine "Important", cap nits, list paths and categories to skip ("anything CI already enforces"), "Always check" lists, and evidence requirements ("behavior claims need a file:line citation").
- REVIEW.md is read from the protected base branch, never from the PR. Up to 8 includes (root-level files or `.claude/skills/<x>/SKILL.md`), 150 KB total, 64 links.
- Local `/code-review`: a fresh background subagent with effort levels (low means fewer, higher-confidence findings) and `--fix`. It follows CLAUDE.md and the root and subdirectory REVIEW.md.
- For pruner: the structural-fit checklist should ship as a REVIEW.md include, or as a skill pulled in by REVIEW.md. That way the managed reviewers, `/code-review` and custom reviewers all read the same text.

**Claude Code: Subagents**: https://code.claude.com/docs/en/sub-agents. Live docs, undated.
- The built-in **Explore and Plan subagents skip CLAUDE.md**. Custom subagents load it unless `omitClaudeMd: true`. "Restate any rule from CLAUDE.md that the subagent must follow, in the delegation prompt."
- `isolation: worktree` branches from the default branch, not HEAD. Subagents can keep persistent `memory:`.
- For pruner: routing that lives only in CLAUDE.md doesn't reach Explore or Plan. Reviewer and step briefs must name the baseline pages explicitly.

**Effective context engineering for AI agents**: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents. **2025-09-29**.
- Aim for the smallest set of high-signal tokens. Load context just in time through lightweight references (paths, queries); folder names and file names are themselves signals.
- Hybrid model: CLAUDE.md loaded up front, everything else found with glob and grep. Prompts at the "right altitude": a few canonical examples, not lists of edge cases.
- For pruner: deep links are exactly the "lightweight references" this post describes.

**Harness design for long-running application development**: https://anthropic.com/engineering/harness-design-long-running-apps. **2026-03-24**.
- Planner → generator → **separate evaluator**, because agents overrate their own work. The evaluator is tuned to be skeptical and calibrated with few-shot score breakdowns.
- **Sprint contracts**: before coding, the generator proposes "done" and how to verify it, and the evaluator agrees first.
- Handoff through structured artifacts. Remove harness pieces as models improve: sprints were dropped with Opus 4.6 and per-sprint evaluation became one final QA pass. The planner stayed.
- For pruner: the structural-fit check is the evaluator's rubric. Agree on fit ("which baseline rules this change touches") before implementing.

**Effective harnesses for long-running agents**: https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents. **2025-11-26**.
- An initializer writes `init.sh`, a progress log and a JSON feature list (models alter JSON less than Markdown). Each session starts by reading progress and git log and running a smoke e2e test. Work one feature at a time. Verify in a browser before marking anything as passing.
- For pruner: frontmatter and other machine-readable status resist agent edits better than prose. Keep the frozen baseline's status in frontmatter.

**Agent Skills spec**: https://agentskills.io/specification. Undated, current.
- Three-tier progressive disclosure: name and description (~100 tokens) → body (<5k tokens, <500 lines) → `references/`, `scripts/`, `assets/` loaded only when needed. Keep references **one level deep**.
- For pruner: use the same three tiers. Marked block = metadata, ARCHITECTURE.md = body, `docs/architecture/*` = references, one hop from the summary.

**Older Anthropic posts** [memory]: Building effective agents (2024-12-19: simple composable patterns, evaluator-optimizer). Multi-agent research system (2025-06-13: parallel subagents help breadth-first reading, not tightly coupled coding). Writing effective tools for agents (2025-09-11: token-efficient, unambiguous tools).

### OpenAI

**Harness engineering: leveraging Codex in an agent-first world** (Ryan Lopopolo): https://openai.com/index/harness-engineering/. **2026-02-11**.
- AGENTS.md is about 100 lines, "**a map, not a manual**", a table of contents. A monolithic file failed: it crowded out the task, "everything important = nothing important", went stale and couldn't be checked.
- `docs/` is the system of record: `ARCHITECTURE.md` (domain map and package layering), `design-docs/` (indexed, **with verification status**), `exec-plans/` (active and completed, plus a tech-debt tracker), `product-specs/`, `references/` (LLM-friendly dependency docs), `generated/` (DB schema), and top-level DESIGN, FRONTEND, PLANS, QUALITY_SCORE, RELIABILITY and SECURITY files. "What the agent can't access in-context doesn't exist."
- Each domain has fixed layers with forward-only dependencies: Types → Config → Repo → Service → Runtime → UI. Cross-cutting concerns enter through one Providers interface. **Enforced by custom linters and structural tests**, whose error messages carry remediation steps. "Boundaries central, autonomy local." Rigidity is called "an early prerequisite".
- Prefer "boring", well-known dependencies; reimplementing a small helper can beat an opaque library. Review is mostly agent-to-agent: Codex self-reviews and requests other agent reviews locally and in the cloud until they're satisfied.
- Entropy control: "golden principles" plus recurring cleanup agents that grade quality and open small refactor PRs. A **doc-gardening agent** finds stale docs and opens fix-ups. Review feedback is turned into docs, and then into lints when docs aren't enough.
- Avoid: an encyclopedia AGENTS.md, knowledge stuck in Slack or people's heads, "try harder" fixes (add the missing capability instead).
- For pruner: the closest blueprint. Thin map → ARCHITECTURE.md → topic pages with status, rules that graduate into lints, and a gardening loop against drift.

**Codex: AGENTS.md guide**: https://learn.chatgpt.com/docs/agent-configuration/agents-md (was developers.openai.com/codex/guides/agents-md). Live docs, undated.
- Files are concatenated root → cwd; the closest file wins. `AGENTS.override.md` exists for temporary overrides. **32 KiB combined cap** (`project_doc_max_bytes`); files past the cap are dropped silently.
- Review rules: state the behavior to flag and the safe path. Leave formatting and lint to CI.
- For pruner: the marked block plus the nested AGENTS.md chain must stay well under 32 KiB. That's another reason to link rather than inline.

**Codex: Best practices**: https://learn.chatgpt.com/guides/best-practices. Live docs, undated.
- AGENTS.md covers layout, commands, conventions, do-nots and how to verify. Keep it short. Move planning, review and architecture detail into separate markdown files and reference them. Add a rule only after the same mistake happens again; ask Codex for a retrospective and update the file.
- Plan mode, an interview to build the spec, and PLANS.md for long work. `/review` against the base branch; a shared `code_review.md` referenced from AGENTS.md. Use worktrees for parallel tasks. Automate only workflows that already work by hand.
- For pruner: an explicit vendor endorsement of "architecture in a separate file, referenced from AGENTS.md".

**Custom Code Review rules for Codex**: https://developers.openai.com/blog/custom-code-review-rules-for-codex. Undated; search snippet points to **2026-07-20** [secondary].
- Use a `## Code Review Rules` section in the AGENTS.md closest to the code; root and nested scope keeps unrelated rules out of unrelated diffs. Each rule names the invariant plus the **safe alternative**, and describes outcomes rather than function names. Start with 2–3 consequential, non-obvious invariants. Test with one change that should trigger the rule, one safe counterexample and one unrelated change. Prune noisy rules.
- For pruner: write each checklist item as invariant + safe path + scope, and test it with the trigger/counterexample/unrelated triple.

**A practical approach to verifying code at scale**: https://openai.com/safety-alignment/scaling-code-verification/. **2025-12-01**.
- "Precision is more important for usability than recall"; style comments can have negative value. A reviewer with repo access and execution beats diff-only review. Verification is cheaper than generation. Recall is *lower* on agent-written code. 52.7% of comments lead to changes.
- For pruner: tune structural-fit reviewers for precision, giving them repo access to the baseline pages, not just the diff.

**Using PLANS.md / ExecPlans** (cookbook, ~2025-10-07 [secondary]): https://developers.openai.com/cookbook/articles/codex_exec_plans. **Run long-horizon tasks with Codex** (undated, GPT-5.3-Codex era): https://developers.openai.com/blog/run-long-horizon-tasks-with-codex.
- Use a spec, a milestone plan (each milestone with acceptance criteria and validation commands), a runbook and a status/decision log, and validate after every milestone. AGENTS.md says when to use PLANS.md.
- For pruner: plans should cite which baseline pages they touch, so review can check fit per milestone.

**Agentic AI Foundation**: https://openai.com/index/agentic-ai-foundation/. **2025-12-09**. AGENTS.md was donated to the Linux Foundation AAIF; 60k+ repos use it, and it's read by Codex, Cursor, Gemini CLI, Copilot, Amp, Jules, Junie, Kiro and Antigravity.

### Google

**Gemini CLI: GEMINI.md**: https://geminicli.com/docs/cli/gemini-md/. Last updated **2026-06-18**; the page says Gemini CLI was **replaced by Antigravity CLI on 2026-06-18**.
- Global, workspace and just-in-time files (scanned when a tool touches a path), joined into one context. `@file.md` imports. `context.fileName` can list AGENTS.md.

**Antigravity: Rules**: https://antigravity.google/docs/rules. Live docs, undated.
- `AGENTS.md`/`GEMINI.md` are always on. `.agents/rules/*.md` take `trigger:` frontmatter: `always_on`, `glob`, `model_decision` (only the path and description are injected; the body is read when relevant) or `manual`.
- **24 KB per file, a 20k-token budget** for always-on content; overflow is demoted to pointers. Subfolders *below* the workspace aren't loaded.
- "Rules for constraints and invariants; skills for multi-step workflows."
- For pruner: `model_decision` is description-routed loading, the same as our frontmatter description. Antigravity doesn't walk down into subdirectories, so the root block must list the area pages.

**Antigravity CLI: Best practices**: https://www.antigravity.google/docs/cli/best-practices. Live docs, undated.
- Give a local check and run it after every change. Explore → plan artifact → approve → execute. Background subagents for large sweeps.

**Google agentic coding loop guidance** [secondary, IT Brief, **2026-11-24**]: https://itbrief.com.au/story/google-sets-out-rules-for-reliable-agentic-coding-loops. Primary Google URL not found.
- Five work tiers. Specs, plans and executable tests come before autonomous loops. Verification gates use tools outside the model. **One targeted retry, then hand off to a human.** Gates block weakened or deleted tests. Budgets cap turns and cost. AGENTS.md and SKILL.md are the standard instruction files.

**Jules**: https://jules.google/docs/environment/. Live docs. Reads root AGENTS.md for plans and setup hints; complex environments get a setup script. "Keep AGENTS.md up to date."

**Whitepaper "Context Engineering: Sessions & Memory"** (Kaggle 5-day Agents Intensive, **2025-11**) [secondary]. Sessions vs memory, declarative vs procedural memory, context rot, provenance.

### GitHub Copilot

**Get the best results from Copilot coding agent**: https://docs.github.com/en/copilot/tutorials/coding-agent/get-the-best-results. Live docs, undated.
- Write issues as prompts with acceptance criteria and named files. Research and plan on a branch first. `.github/copilot-instructions.md` (AGENTS.md, CLAUDE.md and GEMINI.md also read) holds build, test and lint commands, **project structure** and conventions. `.github/instructions/*.instructions.md` take `applyTo` globs. Custom agents get restricted tools. `copilot-setup-steps.yml` preinstalls dependencies.

**Customize Copilot code review**: https://docs.github.com/en/copilot/tutorials/customize-code-review. Live docs, undated.
- Path-specific files, about 1,000 lines max per file. Start with 10–20 specific rules. Short imperative bullets under headings, with Avoid/Prefer code examples. **External links aren't followed: copy the content in.** No narrative paragraphs. `excludeAgent: "code-review"` hides a file from review. Instructions are read from the PR's head branch, unlike Claude's REVIEW.md.
- For pruner: Copilot's reviewer can't follow deep links, so the checklist has to be inlined into a `.github/instructions/*` file, or generated into one.

### Cursor

**Best practices for coding with agents** (Lee Robinson): https://cursor.com/blog/agent-best-practices. **2026-01-09**.
- Plan mode, with plans saved to `.cursor/plans/`. If output drifts, revert and fix the plan instead of patching.
- Rules: commands, patterns and **pointers to canonical example files instead of copying them**. No style guides (use a linter), no exhaustive command lists, no rare edge cases. Add a rule after the same mistake repeats.
- Let the agent find context itself; tag files only when you know they matter. TDD: commit failing tests, then implement without editing them. Parallel agents each run in a worktree; best-of-N across models.

**Building a better Bugbot** (Jon Kaplan): https://cursor.com/blog/building-bugbot. **2026-01-15**.
- First design: 8 parallel passes with shuffled diff order, majority vote, then a validator model. Later replaced by an agentic reviewer that pulls context dynamically. Success is measured by **resolution rate** (bugs actually fixed by merge), which went from 52% to over 70%.

**Bugbot learned rules**: https://cursor.com/blog/bugbot-learning. **2026-04-08**.
- Candidate rules come from reactions, replies and human-caught misses. They're promoted after enough signal and disabled after sustained negative signal. 44k learned rules across 110k repos.
- BUGBOT.md at the root plus nested `.cursor/BUGBOT.md` files, loaded for files in that directory (docs, [secondary]).
- For pruner: measure checklist items by resolution or acceptance rate, and retire items that keep getting downvoted.

### Cognition / Devin

**Multi-Agents: What's Actually Working** (Walden Yan): https://cognition.com/blog/multi-agents-working. **2026-04-22**.
- An update to "Don't Build Multi-Agents" (2025-06-12 [memory]). What works now: **multiple agents contributing intelligence while writes stay single-threaded**. Parallel-writer swarms still don't.
- **Clean-context reviewer** that sees only the diff, rediscovers what it needs and can question the spec. The coder filters the findings with its fuller context, which avoids loops and scope creep. Expect several review cycles.
- Smart-friend escalation (a weak model forks its context to a stronger one). Manager-child delegation tends to over-prescribe and assumes shared state.
- For pruner: running many parallel reviewers fits this, since they're read-only. Fixes go back to one writer, and the checklist must stand on its own for a reviewer with no shared context.

**Instructing Devin effectively**: https://docs.devin.ai/essential-guidelines/instructing-devin-effectively. Live docs, undated.
- Name files, modules and reference implementations. Split work into verifiable sub-tasks with a concrete check each. Devin tests in a browser before the PR, and Devin Review findings can be auto-fixed. Skills (SKILL.md) for procedures; Knowledge with specific triggers for conventions.

### Amazon Kiro

**Steering**: https://kiro.dev/docs/steering/. Updated **2026-10-21**.
- Foundation files `product.md`, `tech.md` and **`structure.md`** (layout, naming, imports, architecture), always included. Inclusion modes: `always`, `fileMatch`, `manual`, `auto` (description-matched). `#[[file:path]]` links. AGENTS.md is supported, including in subdirectories.
- One domain per file, "explain the reasoning, not just the rules", include examples, review steering like code.
- **Specs**: https://kiro.dev/docs/specs/. requirements.md (EARS) → design.md → tasks.md; property-based tests are derived from EARS requirements. Bugfix and design-first spec types were added in 2026 [secondary].
- For pruner: Kiro's `structure.md` is a vendor-endorsed always-on architecture summary. That makes it the main dissent from Anthropic's "don't describe layout".

### JetBrains Junie

**Guidelines**: https://junie.jetbrains.com/docs/guidelines-and-memory.html. Live docs, 2026.3 era.
- Junie moved to AGENTS.md: `.junie/AGENTS.md` (exclusive if present) → root AGENTS.md → legacy `.junie/guidelines.md`. A catalog of tech-specific starter guidelines lives at github.com/JetBrains/junie-guidelines. No notable 2026 architecture guidance found.

### Sourcegraph Amp

**Liberating Code Review**: https://ampcode.com/news/liberating-code-review. **2026-02-04**.
- `amp review` is a review agent that can be called from anywhere. **Checks** live in `.agents/checks/*.md` (frontmatter name and description, a criteria body, and a "report line, why, fix" format). They're scoped by directory, and the review tool **spawns one subagent per check**, which gives "a stronger guarantee that each check will actually be checked than if embedded in AGENTS.md".
- **AGENTS.md docs**: https://ampcode.com/docs/markdown/customize/agents-md. Modified **2026-12-05**. Subtree files load when a file there is read. `@`-mentioned files can carry `globs:` frontmatter so they load only when matching files are touched. Falls back to CLAUDE.md and reads `.claude/rules/`. Keep the top level general.
- For pruner: the closest existing design to "a structural-fit checklist with many parallel reviewers": one check per file, one reviewer per check, scoped by directory.

### Factory

**Agent Readiness**: https://docs.factory.com/agent-readiness/overview. Launch **2026-01-20** (https://factory.ai/news/agent-readiness).
- 9 pillars (style & validation, build, testing, documentation, dev environment, observability, security, task discovery, product) and 5 levels (Functional → Documented → Standardized → Optimized → Autonomous). AGENTS.md and "documentation freshness" are level-2 criteria. Agents open PRs to fix failing criteria.
- **Using linters to direct agents**: https://factory.com/using-linters-to-direct-agents. **2025-09-05**.
- AGENTS.md gives the "why" with examples, **mapped to rule IDs** that link to rule docs or ADRs. Linters give the "how" and the guarantee: architecture-boundary imports, file organization (predictable names, colocated tests), grep-ability (named exports, absolute aliases). Messages must be actionable. Migrations go warn → error → codemod.
- For pruner: give each baseline rule a stable ID, and tag it with how it's enforced (lint, test or review).

## Consensus

1. **Always-loaded file = short map plus non-inferable facts.** OpenAI's ~100-line map, Anthropic's <200 lines with "pointers and gotchas", Cursor ("point to canonical examples"), Codex ("move architecture into separate files and reference them"), Antigravity's 20k-token budget, Codex's 32 KiB cap.
2. **Depth loads on demand by path or description.** Subdirectory CLAUDE.md/AGENTS.md (Claude, Codex, Amp, Kiro, Gemini JIT), glob-scoped rules (`paths:`, `applyTo`, `fileMatch`, `glob`, `globs:`), and description-routed files (skills, Kiro `auto`, Antigravity `model_decision`). Every vendor now has this.
3. **Stop scanning by routing, not by summarizing.** Deny rules for generated and vendored code, LSP or code search, sparse worktrees, a thin folder map, and named files or reference implementations in the prompt (Devin, Copilot, Claude).
4. **Enforce mechanically whatever must always hold.** Lints and structural tests with remediation messages (OpenAI, Factory), hooks and deny rules (Anthropic). Prose is for judgment calls. Repeated violations get promoted: doc → lint.
5. **A pass/fail check is the most valuable instruction.** Exact commands, per-milestone validation, browser or e2e checks, and evidence instead of claims.
6. **Plan → implement → independent review → verify.** A plan file or spec with acceptance criteria, then a fresh-context reviewer separate from the writer (Anthropic, Cognition, OpenAI, Cursor).
7. **Review is multi-agent, verified and tuned for precision.** Parallel finders → verifier → dedupe and rank (Claude Code Review, Bugbot). Precision over recall (OpenAI). Skip style and anything CI already checks. Require file:line evidence.
8. **Review rules are scoped by directory and stated as invariant + safe path.** Nested REVIEW.md, BUGBOT.md, AGENTS.md "Code Review Rules", Amp `.agents/checks`, Copilot `applyTo`.
9. **Docs rot, so garden them.** Doc-gardening agents (OpenAI), prompt-audit (Anthropic), revisiting after model releases, retiring rules with negative signal (Bugbot), and an owner or DRI.
10. **Parallelism means isolation.** One worktree per writer. Parallel readers and reviewers are fine; parallel writers on shared decisions are not (Cognition).

## Disagreements

- **Architecture in the always-on file.** Anthropic's best practices (live, 2026) call "describe your architecture and file layout in CLAUDE.md" outdated. Its own large-codebase blog (2026-05) recommends a lightweight folder map. OpenAI keeps ARCHITECTURE.md as a *linked* doc. Kiro ships `structure.md` always-on, and Copilot asks for "project structure" in its instructions. The reconciling reading: layout facts that can be inferred → out; a non-inferable architecture *intent* (layers, allowed dependencies, where things must go) → a linked page plus enforcement.
- **Links vs inlining.** Claude, Codex, Amp and Kiro follow paths and imports. Copilot code review ignores external links ("copy the content in"). Claude Code Review only includes root-level files or skills in REVIEW.md, up to 8 includes.
- **Where review rules live.** A dedicated file (REVIEW.md, BUGBOT.md, Amp checks) vs a section in AGENTS.md (Codex) vs path instruction files (Copilot). Branch provenance differs: Claude reads from the protected base, Copilot from the PR head.
- **How much multi-agent.** OpenAI and Anthropic run many agent reviewers and self-merge loops. Cognition limits it to read-only contributors with single-threaded writes. Anthropic's 2026 docs warn that subagents cost tokens and only help with parallelism or fresh eyes, not with getting smarter answers.
- **Learned vs curated rules.** Bugbot promotes rules from feedback automatically. Anthropic, OpenAI and Codex want human-curated, minimal files ("add only after a repeat mistake").
- **Agent-written vs human-written context.** OpenAI's AGENTS.md was written by Codex and gardened by agents. Claude and Codex suggest `/init` and then mostly deleting. (Gloaguen's human-confirmed finding is not repeated here.)

## Changes since 2025

- **The context window stopped being the bottleneck; attention is.** Anthropic retired "manage context aggressively" and "subagents to protect context". The reason for short files is now *adherence and relevance*, not token count.
- **Architecture docs moved from the prompt to a linked system of record** (OpenAI's harness post, Feb 2026). "Map, not manual" became the shared phrase.
- **Managed multi-agent PR review became mainstream:** Claude Code Review (Mar 2026), Bugbot's agentic rewrite (Jan 2026) and learned rules (Apr 2026), Codex review on 100% of OpenAI PRs, Amp checks (Feb 2026), Devin Review with Auto-Fix.
- **A dedicated review-instruction layer appeared**, scoped by directory: REVIEW.md with includes and skills, Codex "Code Review Rules", Amp checks.
- **AGENTS.md became the cross-tool standard** (AAIF, Dec 2025). Claude Code reads it natively, Junie moved to it, and Gemini CLI → Antigravity kept it.
- **Harnesses got thinner as models got stronger.** Sprints and context resets were removed (Anthropic, Mar 2026). "Revisit after model releases" is now standard advice.
- **Bounded autonomy with explicit gates** (Google, Nov 2026): one retry then a human, tests protected from weakening, budgets.
- **Vendors now score readiness** (Factory, Jan 2026). AGENTS.md and documentation freshness are graded criteria.

## Implications for pruner

### Baseline (what to freeze)
- Freeze **intent that can't be inferred**: layer and dependency direction, module ownership and allowed entry points, where new code of each kind must go, cross-cutting interfaces, and "looks dead but isn't" or "legacy, don't copy" markers. **Don't** freeze a folder tree or anything a `ls`/grep reveals.
- Give each rule a **stable ID**, a one-line invariant, the **safe path**, a scope glob, and an `enforced_by:` tag (lint, test, hook or review). This follows Factory and Codex.
- Topic-page frontmatter: `id`, `title`, `description` (a keyword-led routing sentence), `paths` (globs), `owner`, `status` (draft / confirmed / deprecated), `verified_against` (commit or date), `enforced_by`. JSON or YAML status resists agent edits better than prose (Anthropic, Nov 2025). OpenAI's design docs carry a verification status too.
- ARCHITECTURE.md is the domain and layer map, ideally under 1 screen per role section, linking one hop to the topic pages (Skills spec: references one level deep).

### Routing (stop the scanning)
- The marked block in AGENTS.md/CLAUDE.md is a table of contents of plain backticked paths (not `@imports`, which load everything). It names the area → page → canonical example file. Keep it to about 20–40 lines so the whole chain stays far under Codex's 32 KiB and Antigravity's 20k tokens.
- Generate **tool-native scoped loaders** that point at the same pages instead of copying them: `.claude/rules/<topic>.md` with `paths:`, nested AGENTS.md per area, `.github/instructions/*.instructions.md` with `applyTo` (inlined for Copilot review), Kiro `fileMatch`, Antigravity `glob`/`model_decision`. One source, many adapters.
- **Explore and Plan subagents skip CLAUDE.md.** Every step or reviewer brief must name the baseline pages, or say "read ARCHITECTURE.md first".
- Recommend, without requiring: `Read` deny rules for generated and vendored code, an LSP plugin, and `worktree.sparsePaths` per area.

### Structural-fit review loop
- Ship the checklist as **one check per file** (an Amp-style `.agents/checks` shape) and include it in root REVIEW.md, up to 8 includes or via a skill. It also works as a Codex `## Code Review Rules` section and a Copilot path-instructions file. Each item: invariant, scope, safe path, "report file:line + rule ID + fix".
- Fan out **one read-only reviewer per check, or per touched area**, each with a clean context (the diff plus the relevant baseline pages only). Then a **verifier pass** drops false positives, followed by dedupe and severity ranking. **Fixes return to a single writer** (Cognition). Precision over recall; skip style and anything CI enforces.
- Run a **pre-implementation fit contract**: the plan lists the rule IDs it touches and how each will be verified, and the reviewer agrees before coding (Anthropic sprint contract).
- Bounded loop: review → fix at most 2 rounds, then escalate. This matches Google's "one retry" and the repo's existing orchestration.md.
- Test each checklist item with the Codex triple: one change that should trigger it, one safe counterexample, one unrelated change.

### Fine-tune (keep it honest over time)
- **Promote rules up the ladder** when they're violated repeatedly: prose → review check → lint or structural test, with remediation text in the error message (OpenAI, Factory). Demote or delete checks with low acceptance or resolution rates (Bugbot).
- **Gardening pass** on a cadence and after model releases: flag pages whose `verified_against` is older than the code under their `paths`, contradictions (like `/doctor prompt-audit`), and rules that now duplicate model defaults (Anthropic's "what you can stop doing").
- A Stop or post-review hook proposes baseline edits when a reviewer finds a recurring miss. A human confirms changes to the frozen baseline. Name an owner for the baseline.
- Track per check: findings, accepted or resolved, and false positives. Retire noisy checks and keep the always-loaded block minimal.
