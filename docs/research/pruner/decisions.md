# pruner: decisions

Binding for this research. Later entries refine earlier ones; where one replaces another, only the current state is kept. Status as of 2026-12-11, round 1 included ([`answers/round-1/round-1.md`](answers/round-1/round-1.md): views and the answers behind each decision marked "round 1").

## Name, stance, skill split

- **Name:** `pruner` (formerly `setup-architecture`; answers sdlc-architect fit §5 Q5). The name carries the stance: prune docs and code continuously.
- **Continuously run:** pruner is a flow skill run again and again, not a one-off setup. Architecture is tended often by humans and agents; gates are light and fast, never a brake on routine commits; `docs/` is the shared home; everything is Git-first and idempotent.
- **Bonsai principles** (influence, not vocabulary):
  - **Wiring and pruning over blueprints:** continuous shaping; gates are light (ADRs, boundary checks, agent context).
  - **Shared roots, many gardeners:** everyone checks the current shape before a change and leaves clear notes, small ADRs and crisp handoffs, so the next person knows why.
  - **Respect the natural grain:** small, reversible, incremental adjustments, no rip-and-replace migrations; the architecture matures as domain understanding deepens.
  The research is the foundation pruner carries.
- **Metaphor only, not the proposals' wording.** No proposal vocabulary enters skills, generated docs, rule IDs, modes, labels or flows: no seed / tend, no Trim / Shape / Re-wire, no "guide wire", "shears", "soil" or "roots" as terms. Rules stay in plain words with the existing IDs (B-x, AD-n, DV-n, P-n, D-n, R-n, F-facts, A0–A3; D-n and R-n added in round 1, see §Checks). The metaphor appears once, as SKILL.md's opening stance, and as one admission question: "does this line guide the next change, or does it slow routine work?" Kept from the proposals, in plain words: an ADR before code when a change alters a rule or boundary; the handoff line merged into the existing Status block; a checkable list of protected paths.
- **Skill split:** the skill repo ships three skills: `pruner`, `deliver`, `unticketed`. pruner deploys `deliver` and `unticketed` into the downstream repo. No `tend` mode inside pruner: the per-task loop lives in `deliver` and `unticketed`, which carry the proposal's tend parts (route, classify, ADR before code, handoff line). Supersedes fit.md §3's "tend = slice" option.
- **Modes:** `setup` (new or existing project) and `fine-tune` (re-run on an existing setup). The proposal's `seed` / `prune` names are not adopted.

## Purpose

- **Goal:** pruner is an opinionated, language- and harness-agnostic meta skill that discovers, establishes and continuously improves a project's tailored SDLC architecture. It delivers three coordinated project-local outputs:
  - a thin, frozen **baseline**: architecture, engineering principles, quality gates, working agreements and SDLC flows;
  - a tailored **`/deliver`** skill for ticket-driven work;
  - a tailored **`/unticketed`** skill for hotfixes, ad-hoc, sidecar and very small tasks, done without touching the tracker (Jira, kanban). The PR is the work record (round 1).

  The baseline defines how the project works; the skills operationalize it. Structural-fit review and continuous feedback keep all three aligned as the project evolves.
- **Objective:** reduce the total cost of change throughout the software lifecycle, while maintaining architectural integrity, delivery quality and efficient collaboration between humans and agents. The three are constraints: nothing is adopted that cuts cost by weakening one of them.
- **Means, not ends:** context engineering (thin pages, routing agents to the right page instead of scanning) is how the baseline cuts cost; it isn't the goal. pruner covers the top level and the important flows, not everything.
- **No reader ranks first** (settles review-notes §1): every element is judged by its effect on the total cost of change, whoever reads it. The structural-fit verdict is the part checkable today; agent routing stays a hypothesis the evals test.
- **Alignment is part of the goal:** a baseline change that touches what `/deliver` or `/unticketed` cite is not done until the flows are re-tailored. How is still open (README §Research coverage).
- The baseline is the yardstick for a distributed review loop. Any reviewer, human or one of many parallel review agents, judges whether a new change fits the structure by checking it against the frozen baseline: AD-n rules, the placement table, boundary pages, P-n principles. That gives a "structural fit" verdict without re-deriving the architecture. The skill writes that review contract (structural-fit checklist) as a core output.
- Cost is total cost of change over the lifetime, not development hours: the hours spent refactoring, adjusting, reviewing, fixing, re-fixing and adding features later. Principles like Pareto (80% is often enough) apply. The baseline should lower the cost before development (right-sized refinement, clear placement) and after it (fewer rework loops, cheap review, safe change).

## What the skill writes

- The meta-skill is the assembler and customizer. It writes a tailored style (clean architecture, DDD, hexagonal…) straight into the project's docs as the starting point, fitted to the actual project or the new one.
- It doesn't copy or depend on other skills (e.g. the existing `*-clean-architecture` / `*-ddd-architecture` language skill packs). The style knowledge lives in the meta-skill; the output lives in the project. Exception: the `deliver` and `unticketed` flow skills it deploys (see skill split).
- Greenfield is in scope: the skill proposes a style and boundaries for a project that has no code yet.
- **Natural grain is the setup preset.** For an existing codebase, setup records the **as-is** shape (boundaries, placement and rules as the code follows them today) plus a **direction** per boundary where the team wants it to grow. It never records a target that forces rip-and-replace. Where today's code breaks a rule the team wants, the gap becomes a dated deviation (DV-n, owner, end date or "until next touch"), not a violation, and changes move it forward in small, reversible steps. Greenfield has no as-is: setup records only the direction, and the first fine-tune after code lands records the as-is.
- **Security is the exception to natural grain** (round 1): natural grain never implies accepting a security risk.
  - Exposed credentials: rotated first. That is a human step; an unattended run parks.
  - Exposed holes: a restricted security-fix ticket, kept out of the baseline (a non-sensitive reference may stay). The ticket runs the normal flow.
  - Insecure patterns with no exposure: a security DV-n with owner, end date and a risk-acceptance line; never "until next touch".
  - Discovery reports, it never fixes.
- Output is markdown only: readable by humans, built for good agent context management (short root, routed per-boundary pages). One exception (round 1): `<doc home>/.pruner.yml`, committed skill state (saved answers, last fine-tune, cadence). Only the pruner run reads and writes it; flow skills and delivery agents never route or load it. It holds no rules, prompts or secrets; the markdown baseline stays the contract, and a mismatch between the two is proposed as a fix, never settled silently. No heavy tooling is enforced: no dependency-cruiser/ArchUnit setup, no CI, no generators. Existing enforcement in a repo may be mentioned or linked, nothing more.
- Each routable doc page gets frontmatter for agents (ADRs keep their own MADR fields and are found by citation or the ADR index; `.pruner.yml` is state, not a page; round 1) (e.g. summary, read_when / applies-to paths, owner boundary) and a role/audience line for humans (reading paths per role: dev, reviewer, architect, new joiner…).
- **Layout:**
  - Home: `docs/architecture/` (index + topic/boundary pages), as in Repo B; configurable to fit existing doc hosts (mkdocs etc.).
  - `docs/architecture/index.md`: quick primer and bird's-eye view (what the system is, the one diagram, main boundaries, where to go next).
  - `ARCHITECTURE.md`: high-level summary per role (developer, reviewer, architect, new joiner, agent): what each needs to know and which topics to read.
  - Topic and boundary pages: the specifics, one topic each, with frontmatter.
- AGENTS.md/CLAUDE.md either points at the architecture index, or deep-links specific topics ("touching X → docs/architecture/x.md#section"). Both are allowed; the skill proposes one.
- The skill is opinionated. Default presets: `docs/architecture/` home, frontmatter + role lines, mermaid diagrams, ADRs in `docs/adr`, deep-link routing from AGENTS.md, post-mortem feedback, markdown only.

## How the skill runs

- It starts with a researcher subagent on the project itself (inner research) that discovers domains, boundaries and candidate topics. Outer research on style and practice follows, and only then do the per-topic question rounds start.
- Per topic, the skill asks the user through the host's structured question tool (Claude AskUserQuestion / Codex equivalent). The preset is the first, recommended option, alongside the researched alternatives; the user can pick "Other".
- **Question rounds:** the first run takes about 8–10 rounds, ≤4 low-stakes topics batched per call; "one topic per round" means one topic per question, not one per call. Repo-answered facts are confirmed in bulk; the rest start at `depth: off`.
- **Checks:** every check the baseline records is labelled `mechanical` (a project command with an exit code) or `judgment` (a reviewer reading the diff against cited IDs).
  - Mechanical checks run the same way locally and in CI. Exception (round 1): a check that can't reasonably run locally (CodeQL, full-history secret scan) may be CI-only when its quality-gates row says why and where its evidence is. A check reports `passed`, `failed`, `pending` or `not run`; a local pass never stands in for CI. Mechanical failures block.
  - **Blocking authority comes from frozen rules** (round 1): a judgment finding blocks only when it cites a rule (AD-n, B-x, P-n, D-n, R-n) plus file evidence (CC-4); otherwise it is advisory. `review#n` (a finding in `review.md`) names a finding and carries it forward; it never authorizes a block on its own.
  - R-n (Definition of Ready rows) block entering implement; D-n (Definition of Done rows, ops and security rows included, no `O-n`) block deliver.
  - Judgment checks whose verdicts keep being overturned get reworded or cut on fine-tune.
- **One change scale:** A0–A3 with the F-facts is the only change scale (who may merge); the proposals' size tiers are dropped.
- **Re-run trigger:** `deliver` and `unticketed` write the structural delta into the PR and as a `Structural-delta:` commit trailer (`none` or the IDs touched). When the delta isn't `none`, their handoff ends with "run pruner fine-tune after merge". Fine-tune starts by listing every non-`none` trailer since its last run (`git log`), so nothing needs a queue file. An optional cadence (e.g. monthly) is asked at setup. Fine-tune proposes edits on a branch; it never edits the baseline in place.
- **`/unticketed` and the scale** (round 1): it continues through A2 with the PR as the record (scope, plan, acceptance criteria, structural delta); the owner approves at merge. Hotfixes run here. A3 stops and goes to `/deliver`.
- **Unattended runs park, never wait** (round 1): a gate that needs a human parks the work (label, hand-off note, stop); no waiting, no polling. `/deliver` ends at "PR open, CI pending" and branch protection waits for CI. Unattended `/unticketed` stops at A2 and leaves its note in the PR or hand-off, never in the tracker. Setup is always attended; fine-tune may run unattended because it only proposes on a branch.

## Topics in scope

- **Workflow flows:** research, review, commit/push/PR, PR/tracker/kanban labels, post-mortem. Write-vs-route split: to confirm in the flow proposal.
- **Spec-driven text modelling** (PlantUML/mermaid/text), kept light. Heavy spec workflows (spec-kit/OpenSpec/BMAD-style) create noise with little value. For a bigger topic the preset is: one simple model, flow or sequence diagram (or another fitting visual), the core specs, and non-functional requirements only where the architecture doesn't already cover them. Nothing more unless the user opts in.
- **Testing strategy** is a full topic: strategy shape (pyramid / trophy / honeycomb…), school (classicist/Detroit vs mockist/London), test style (AAA vs given-when-then), speed tiers (fast: unit/functional; slow: integration, layer, module, e2e), plus the per-boundary matrix.
- **Engineering principles and code style** (reverses research-topics §8, which handed them to language skills): DI, composition over inheritance, SOLID, preferred patterns (e.g. strategy vs if/switch cascades), error handling, immutability, naming, readability. Asked per project with a preset; e.g. Repo A's standards explicitly rule out strategy classes, so presets must be overridable.
- **Agile working agreements** as flow topics: Definition of Ready, Definition of Done (per boundary and per change type), acceptance criteria, refinement, and the autonomy ladder they unlock. Examples: which changes may auto-merge once green, and which need a human (`human:refine`, `human:review`, `ready-for-agent`…). The architecture baseline feeds them (structural delta "none" + DoD met → auto-merge eligible); the skill records the agreement, it doesn't configure merge settings.
- **Static analysis and CI/CD** as a baseline topic: CI mirrors the local tasks (compile and its warnings, build and its warnings, format, mess detection, cyclomatic complexity, NPath, …). The same commands run fast and in parallel locally and in CI, and they're used across the flow: dev, test, fix, review. The baseline records the existing checks (command, local vs CI, threshold, speed, which flow step uses them); it doesn't install or configure them.
- **Review** isn't only a dedicated reviewer's job: any agent can follow the vertical flow of the change (entry point → layers → data) and double-check against the baseline and the static checks, focused on the diff.
- **Flow skills.** Weight is on dev, structure and behaviour. With the architecture, the skill also ships project-local flow skills, e.g. `/deliver` (ticketed: worktree → research → refine → plan → implement → check → review → verify → deliver) and `/unticketed` (ad-hoc work without a ticket). They start fast and run in phases, each phase loading only its flow profile from the baseline.
  - pruner asks and proposes these flows from a common pool of flows. Each flow has a harness variant (uses subagents, worktrees, hooks, question tools where available) and an unharnessed variant (plain markdown steps any agent can follow). The flows must work across Claude Code, Codex, Cursor, OpenCode, Grok Build and Antigravity, including switching between them on the same repo. Harnesses change how a step runs, never what the gates mean. Each tool is marked intended, verified or benchmarked; it is listed as verified only after its compatibility evals pass (round 1).
  - These flow skills are a deliverable of the skill repo, not only of the generated project docs. Prior art: Repo A's orchestration doc and step briefs (analyze → implement → check → review → verify → deliver).
- **Operations:** software is delivered, but also maintained, supplied and run. A task can carry its operational evidence: measurable monitoring, faults and metrics before and after shipment, and how to roll back. Research covers DevOps, SecOps/DevSecOps, GitOps, Google SRE (SLOs, error budgets, postmortems, production readiness) and Atlassian's incident and post-mortem practice. The baseline records the operational contract; it never configures monitoring or deploy tooling.
- **Post-mortem:** feedback into the baseline (ADR or boundary line) is a preset for every project; the `/post-mortem` flow skill and its PIR template are opt-in, deployed services included.
- **Labels are opt-in** (settles the conflict between the earlier preset list and the claims ledger). The skill proposes a label set only when the user opts in. This covers `area:<boundary>`, the intake labels and the merge labels.
- **Glossary:** each term with its synonyms/aliases, the antonyms and terms to avoid, plus opinionated engineering definitions taken from widely adopted literature, e.g. legacy code = code without tests (Feathers), refactoring = behaviour-preserving change in small steps (Fowler), design pattern, technical debt, test double kinds, seam, and so on. The project domain terms come from discovery; the engineering terms come from a preset set the user confirms or overrides.
- **Socio-technical fit:** Conway's law and the divergence between org, team and architecture (who owns which boundary, team cognitive load, communication paths vs dependency paths). The baseline records ownership and flags misalignment, never prescribes an org.
  - Owner fact: an owner column in the boundaries table; the ops contract keeps only the on-call link.
  - T29 Ownership: conditional, asked only when CODEOWNERS or a catalog shows ≥2 teams, or, when neither exists, the user picks "several teams" on a round-1 bulk row (round 1); solo skips it; unknown boundary owners stay marked unknown; the divergence report waits until after v1.

## Evals and release gates

Round 1. pruner is standalone: no project repo backs its evals.

- **Where evals run:** small synthetic cases in the skill's `evals/cases/` gate a release. Measures read in the projects pruner is applied to (trailers, review verdicts, fix-of-fix commits) only move a claim's verdict in the ledger.
- **Hard gates block a release:** ≤2k tokens of pruner-controlled docs per phase window (always-loaded block included), ≤1 page loaded outside its phase, no quality or security drop, judgment precision ≥0.8, 0 missed planted critical violations. Numbers live in a release checklist. The quality rubric is still open.
- **Effect sizes** (tokens, runtime, exploration steps) only move claim verdicts; they never block.
- **Labelling review diffs:** agents label. A `human:` label overrides the agent's label; every override counts as a disagreement and goes to fine-tune as an unclear rule.
- **Cost evals:** Codex and the Claude Agent SDK, with model, settings and versions recorded and paired runs. Flow compatibility runs on every supported tool. Effectiveness is claimed only for the harnesses measured; the limit is noted in the claims ledger.

## Study lessons adopted (Gloaguen et al. ICLR 2026, Lulla et al. 2026)

- Write only what the code and README don't already say: conventions, rules, rationale, traps, non-functional requirements. No overviews, directory listings or restated docs; overviews didn't reduce exploration steps (Gloaguen Fig. 4).
- Name exact commands and tools; agents follow explicit tool instructions reliably (uv 1.6x vs <0.01).
- Keep testing guidance out of the always-loaded file; removing it cut cost 16–21% with no accuracy loss. Testing lives on its own page, loaded on demand.
- Human-confirmed beats generated: LLM-generated files cost +20–23% for no gain; developer-written did better (p=0.038). Hence propose-and-confirm for every section.
- Measure, don't assume: Lulla found −28.6% runtime and −16.6% output tokens with a good AGENTS.md on small PRs (correctness not checked). The skill's evals should measure exploration steps and tokens with and without the baseline.
- Explicit file and module pointers were not tested by either study. Our routing ("touching X → read Y") is the hypothesis to evaluate.

## Dogfooding in the skill repo

- The skill repo dogfoods a partial setup: docs home only. Unticketed research and its drafts live together in one folder per topic, `docs/research/<topic>/` (this folder). No AGENTS.md or ARCHITECTURE.md yet. Research folders are temporary: their content moves into the skill, an ADR or a topic page, then the folder is deleted.
