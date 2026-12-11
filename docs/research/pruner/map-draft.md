# Map draft: pruner skill

Draft of a wayfinder map (`wayfinder:map`). Nothing filed yet: no issues, branches or commits. Tickets below become child issues; "Blocked by" becomes native blocking when filed.

## Destination

A spec for the `pruner` skill in this repo, precise enough to write SKILL.md, references, templates and evals with no decision left open. Goal and objective: README §Goal (binding: decisions.md §Purpose); every ticket answers its research charter. The skill is a language- and harness-agnostic meta skill that discovers, establishes and continuously improves a project's SDLC architecture, to reduce the total cost of change while keeping integrity, quality and human–agent collaboration. It writes a frozen baseline (rules, locations, flows, quality gates) that routes agents instead of letting them scan, a structural-fit checklist that any reviewing agent checks a change against, and the working agreements the baseline feeds (DoR, DoD, autonomy ladder), recorded, never configured. The baseline also records the operational contract of deployed boundaries, a glossary (domain terms and preset engineering terms) and boundary ownership, linked, never configured. With it come project-local flow skills (e.g. `/deliver`, `/unticketed`) proposed from a common pool, each phase loading only its flow profile, in a harness and an unharnessed variant that work across Claude Code, Codex, Cursor, OpenCode and the tools sharing their conventions (Grok Build, Antigravity); the flow skills are a deliverable of this repo too.

## Notes

- Domain: agent context engineering, architecture docs (arc42, C4, ADR, 42010, ATAM-light), agile working agreements, operations (SRE, incident practice), socio-technical fit, skill packaging. Sources: the research files next to this map (`README.md`, `research-*.md`, `topic-groups.md`); `decisions.md` is binding.
- `claims-ledger.md` holds the starting verdict per element (core preset / preset / opt-in / reject) and the admission gate every written line passes. Claim IDs are unique (C-1–C-78, G-1–G-6, CC-1–CC-8, S-1–S-13, SEC-1–SEC-14). Where a ticket's Context names a claim, its verdict is the default answer to confirm.
- Skills per ticket: `grilling` + `domain-modeling` for HITL tickets, `prototype` for prototype tickets, `research` for research tickets, `writing-for-agents` whenever template or SKILL.md wording is drafted.
- Flow-skill tickets lean on `research-flows.md`, `research-orchestration.md`, `research-harness-grok-antigravity.md` and on Repo A's orchestration doc and step briefs as prior art.
- "Open conflict:" lines in a Question name research files that disagree; the ticket settles them, the map doesn't.
- Research notes and drafts for this map live in `docs/research/pruner/`; wayfinder research tickets add their findings there instead of on throwaway branches.
- Plan, don't do: tickets produce decisions, not SKILL.md text. Writing the skill starts after the map clears.
- Standing conventions: markdown output only; the user confirms every section; terse; one fact one owner; budgets per file; follow the csharp-skills conventions of the language skill packs (`name` + `description` frontmatter with "Use when… / Do not use…", SKILL.md ≤500 lines, `agents/openai.yaml`, promptfoo cases under `evals/cases/`, unittest repo tests). Refer to tickets by title.
- Evidence rule from the studies (Gloaguen ICLR 2026, Lulla 2026): write only what code and README don't say; routing pointers are an untested hypothesis, so evals measure it. Cost is total cost of change over the lifetime (decisions.md), so evals also measure rework.

## Decisions so far

Settled before charting, all from `decisions.md` (no tickets):

- decisions.md: two modes, setup (new or existing project, greenfield included) and fine-tune (re-run on an existing setup).
- decisions.md: the skill assembles and tailors a style into the project's own docs; it doesn't copy, ship or depend on other skills.
- decisions.md: markdown only; no enforcement tooling, CI or generators installed; existing enforcement may be linked.
- decisions.md: every page carries agent frontmatter (summary, read_when, applies_to, boundary) and a human role line.
- decisions.md: preferred home `docs/architecture/`, configurable for existing doc hosts.
- decisions.md: layout corrected: `index.md` = primer + bird's-eye view; `ARCHITECTURE.md` = summary per role; topic and boundary pages hold specifics.
- decisions.md: AGENTS.md/CLAUDE.md points at the index or deep-links topics; both allowed, the skill proposes one.
- decisions.md: opinionated presets (doc home, frontmatter, mermaid, ADRs in `docs/adr`, deep-link routing, post-mortem feedback) are option 1 in every question.
- decisions.md: labels are opt-in (`area:<boundary>`, intake and merge labels); proposed only when the user opts in.
- decisions.md: one topic per question round through the host's structured question tool, preset first, alternatives, "Other".
- decisions.md: inner research subagent on the project runs first, outer research on style and practice second, then question rounds.
- decisions.md: testing strategy is a full topic (shape, school, style, speed tiers, per-boundary matrix).
- decisions.md: engineering principles and code style are in scope with overridable presets.
- decisions.md: goal is to discover, establish and keep improving a project's SDLC architecture as three aligned outputs (baseline, `/deliver`, `/unticketed`), to reduce the total cost of change while keeping integrity, quality and human–agent collaboration; covers top level and important flows only.
- decisions.md: the baseline is the yardstick for a distributed review loop; the structural-fit checklist is a core output.
- decisions.md: study lessons adopted: no overviews or listings, exact commands, testing out of always-loaded files, human-confirmed over generated, measure exploration steps and tokens.
- decisions.md: research folders are temporary, one per topic under `docs/research/<topic>/`; content moves into the skill, an ADR or a topic page, then the folder goes.
- decisions.md: spec-driven work stays light: one fitting visual, core specs, NFRs only where the architecture doesn't cover them; heavier spec workflows only on opt-in.
- decisions.md: agile working agreements (DoR, DoD per boundary and change type, acceptance criteria, refinement, autonomy ladder) are flow topics; the skill records them, never configures merge settings.
- decisions.md: static analysis and CI/CD are a baseline topic: existing checks recorded (command, local vs CI, threshold, speed, flow step), the same commands locally and in CI; nothing installed.
- decisions.md: any agent can review along the vertical flow of a change (entry point → layers → data), diff-focused, against the baseline and the static checks.
- decisions.md: the skill also ships project-local flow skills (`/deliver`: worktree → research → refine → plan → implement → check → review → verify → deliver; `/unticketed` for ad-hoc work); they start fast and each phase loads only its flow profile.
- decisions.md: flows are proposed from a common pool, each in a harness variant (subagents, worktrees, hooks, question tools) and an unharnessed variant (plain markdown steps), across Claude Code, Codex, Cursor and OpenCode, including switching harness on one repo.
- decisions.md: the flow skills are a deliverable of this repo, not only generated project docs; prior art Repo A orchestration.md and steps/*.md.

## Tickets

Frontier (unblocked), in order: Core and conditional topics per project type · Entry file and page catalog home · Owned pages or marked blocks · One rule list or P-n beside AD-n · Style-kit depth · Harness capability matrix · Measuring exploration cost in skill evals · Measures for the objective · Agent access to production signals.

The research tickets are AFK and can run in parallel with the HITL ones. Blocked tickets follow in wiring order.

### Core and conditional topics per project type
`wayfinder:grilling`

## Question

Which topics are core for every project type, which are conditional on which detected type (service, library, CLI, frontend, mobile, IaC, data/ML, monorepo, legacy, regulated), and which T-numbers merge so the user sees few rounds? Includes the N/N-1 compatibility AD-n class (services with migrations or messages), guardrail rows checked by an existing harness deny rule, the ops tier each type implies (none / release / deployed; mobile and firmware get release rows instead of SLOs) and the team-size tier (solo skips ownership). Does the first run write only the 25-topic Pareto set with the rest at `depth: off`, or the full tiered set? Decided (decisions.md): T29 Ownership is conditional, asked only when CODEOWNERS or a catalog shows ≥2 teams; solo skips it; the D1–D6 divergence report waits until after v1.

Decided (decisions.md): natural grain is the setup preset: as-is shape plus a direction per boundary; gaps to wanted rules become dated DV-n, never forced; the as-is/to-be topic is therefore core, not conditional.

Open (research-security §13 Q1): T19a secure-coding defaults core whenever an edge or datastore is detected (SEC-1), or conditional with a stronger preset?

Context: README "Topic tiers"; research-gaps §1–§2; research-topics §2–§3, §8; research-testing-principles §4 (T24a–f, T36–T40); claims-ledger C-3, C-13, C-11 and C-9 (quality goals and principles demoted to preset), C-1, C-62, C-72, CC-1, S-11; research-sdlc §1 per-phase table, §3 gaps 8–9; research-quality-gates §12 (the command contract moves to "Command contract and quality gates" and stays core); research-ops §8 (tiers per type), §16; research-cost §4 (20% core set), §10; research-sociotech §6; topic-groups §1–§2 (dedupe, tiers per topic), §6; decisions.md agile, static-analysis, operations and socio-technical bullets; research-security §3: T19 splits into T19a secure-coding defaults, core when an edge or datastore is detected (SEC-1), and T19b trust-boundary table + threat-model link, conditional.
Blocked by: none.

### Entry file and page catalog home
`wayfinder:grilling`

## Question

Does `ARCHITECTURE.md` stay at the repo root or move into `docs/architecture/` (or the detected doc host), and after the layout correction, where does the page catalog (one "link: summary, read when" line per page, built from frontmatter) live: `index.md`, a section of `ARCHITECTURE.md`, or its own file? Which rows does the per-role summary carry (T26b), and does the index footer carry the precedence line (code > ADR > page, T35)?

Context: decisions.md layout bullets (corrected reading); research-topics §5 still says index = catalog; research-github §1 (matklad root file); claims-ledger C-16 (ARCHITECTURE.md kept, binding, but out of agent routing); topic-groups §2 G0–G1, §5 (catalog home open), §6 (T26b and T35 precedence without a ticket).
Blocked by: none.

### Owned pages or marked blocks
`wayfinder:grilling`

## Question

Does the skill own whole pages (re-runs may rewrite them, humans edit elsewhere) or write marked blocks inside human-owned pages, and what is the marker syntax and the rule for text edited inside a block?

Context: research-gaps §3 "Multiple contributors"; research-inner §4 (`dotnet-agent-instructions` marker rules: idempotent, reject unmatched or duplicate markers).
Blocked by: none.

### One rule list or P-n beside AD-n
`wayfinder:grilling`

## Question

Are principles `P-n` (defaults a reviewer may waive with a reason) a separate namespace from invariants `AD-n` (hard rules with "Checked by"), or one rule list with a strength field? Do behaviour specs in a topic brief get IDs, or stay plain bullets beside AD-n structural rules?

Context: research-testing-principles §7 (recommends separate) and §3.4; research-topics T6, T23 (DV-n); research-noise §2 note (topic brief reuses AD-n, no new namespace); claims-ledger C-4, C-9 (P-n preset: over-application risk), C-21.
Blocked by: none.

### Style-kit depth
`wayfinder:prototype`

## Question

How much per-style knowledge ships in `references/style-kits.md` (rings, rules, terms, invariants, test focus, review checks, placement rows) versus fetched by outer research, judged on one kit written at two depths?

Context: research-topics §6 (kit shape, four axes); research-web §8.3 (tailor, don't tutor); research-inner §5 (activation phrases language skills look for); claims-ledger C-5.
Blocked by: none.

### Harness capability matrix
`wayfinder:research`

## Question

For Claude Code, Codex, Cursor and Grok Build (Agents Window and TUI as separate rows), OpenCode and Google Antigravity (current), with fixed columns (skill location, invocation, manual-only flag, subagents, worktree: who makes it, base branch, cleanup; question tool in main session and subagent; hooks; background runs; resume by ID; instructions file names, nesting, ignored files; size caps): what replaces Claude's `AskUserQuestion` (options, multi-select, "Other", batch size; Codex `request_user_input` gated to Plan mode, OpenCode `question`, Gemini `ask_user`, Cursor none documented), where and in what format do project-local skills and commands live, and which support subagents, worktrees and hooks? What do other skills do when a capability is missing? Open checks: Grok TUI reading `.agents/skills`, subagent worktree base branch in Grok AW and Antigravity, Antigravity skill args and access to git-ignored files.

Context: research-topics §10 header (AskUserQuestion limits); research-web §2.2; research-github §2 (mattpocock `setup-*`, superpowers brainstorming patterns); research-frontier "Routing"; research-flows.md §2.2, §3.2, §8 ("Codex structured question equivalent" folds in here); research-harness-grok-antigravity.md §1–§3, §7; research-orchestration §7 (resume by ID per tool).
Blocked by: none.

### Measuring exploration cost in skill evals
`wayfinder:research`

## Question

Can the language skill packs' promptfoo setup (`openai:codex-sdk`, read-only sandbox) and a Claude provider report tool-call counts, files read, doc tokens per flow, pages read outside a flow profile (leak rate), rework (fix-loop count, review rounds, post-merge edits to the same files) and, for phase-split runs, cache read and write tokens and orchestrator context size per case, so an eval can compare the same task with and without the baseline docs on a fixture repo?

Context: research-inner §3 (skill-repo evals shape); csharp-skills `evals/README.md`, `evals/promptfooconfig.yaml`; research-web §3.1 (Gloaguen steps metric, Lulla tokens/runtime); research-noise §4 "How to measure"; research-cost §10 (rework metrics); research-orchestration §1.1, §10 (input-equivalent tokens; ≥3 runs each, Bai et al. 2026); research-security §12: fixtures E1–E8 add the metric "insecure rate" next to steps and tokens.
Blocked by: none.

### Measures for the objective
`wayfinder:research`

## Question

Next to cost (Measuring exploration cost in skill evals), how do evals and fine-tune read the other parts of the objective: integrity (structural-fit verdict precision on labelled diffs, drift items per fine-tune, DV-n past their end date), quality (checks green before review, fix-of-fix commits, reverts, escaped defects named in post-mortems) and collaboration (resume in another harness or by another person from files alone, questions re-asked, sections confirmed vs bulk-accepted, human minutes per change)? Which fixture repos, run counts and variance make a with/without comparison falsifiable, and which measures need months of `git log` instead of an eval?

Context: README §Goal "How we know it works"; decisions.md §Purpose (objective and constraints); research-cost §1.3–1.5 (DORA rework rate, review load, "nothing measures the baseline"), §6; review-notes §4 (evals: no fixtures, run counts, correctness metric), §5 (verdict precision); claims-ledger C-35, C-58; briefs/validate-open Q8.
Blocked by: none.

### Agent access to production signals
`wayfinder:research`

## Question

Per common stack (Prometheus/Grafana, Datadog, Sentry, CloudWatch, Azure Monitor, GCP, Kubernetes, Argo CD), which CLI or MCP server gives agents read-only queries, how is read-only enforced (flags such as `--disable-write`, roles, harness deny rules), and what do Claude Code, Codex, Cursor and OpenCode need to run them?

Context: research-ops.md §6.2–§6.3 (Grafana MCP, Azure SRE Agent run modes, AWS DevOps Agent, risks), §16; claims-ledger C-64; Harness capability matrix.
Blocked by: none.

### Evidence gate for presets
`wayfinder:grilling`

## Question

Which admission tests does every written line pass (non-inferable; deletion test; per-task budget; checkable), how do they surface in setup (`Why:` evidence tag, keeping preset-only rules flagged, dedupe against README and code), and which verdict (core preset, preset, opt-in, reject) does each claim get, including the gap topics not yet run (release/compat, delivery, data lifecycle, compliance, supply chain) and the ops (C-62–C-72; readiness rows need evidence like any rule), cost (CC-1–CC-8) and socio-technical (S-1–S-13) claims?

Context: claims-ledger.md (admission gate, demotions, all sections) and research-quality-gates §11 (C-48–C-54); research-noise §1 (Chroma distractors, SDD measurements), §3.4–§3.5; research-sdlc §3 gap 5; research-web §3, §6; research-frontier "Disagreements"; research-gaps "too many topics"; research-ops §15–§16 (SRE launch checklist: each item justified by a past failure); research-cost §9; research-sociotech §9; topic-groups §6 (gap topics G4.1–G4.4). Fine-tune demotion belongs to "Rule escalation and retirement on fine-tune" and "Page pruning and collapse on fine-tune".
Blocked by: Core and conditional topics per project type.

### Workflow pointers or pages
`wayfinder:grilling`

## Question

For the process docs flow skills don't cover (commit/push/PR conventions, labels, specs): does the skill only link an existing owner doc (preset) or, on opt-in, write a ≤30-line `docs/workflow/<flow>.md`, and for which? Flows themselves become skills, not `docs/workflow/` pages; existing owner docs (e.g. Repo A's git-and-PRs and issue-tracker docs) stay what flows cite. For specs, confirm the light preset (topic brief for big topics; change brief in PR or tracker, deleted on merge, opt-in; existing SDD folder linked, opt-in).

Context: decisions.md workflow and light-spec bullets (labels settled as opt-in, see Decisions so far); claims-ledger C-25, C-27; research-noise §2 (topic and change brief), §3.10, §5; research-topics T12, T30–T34; research-gaps §4 (argues route only); research-web §4.1; research-flows §8. Research and review flows moved to "Flow pool and phase catalog"; post-mortem moved to "Incident and post-mortem flows".
Blocked by: Core and conditional topics per project type; Flow pool and phase catalog.

### Question-round mechanics
`wayfinder:prototype`

## Question

How does a round run: what counts as low-stakes and gets batched (how many per call), when a repo-answered question becomes a confirmation, how bulk-accept of presets works, how a changed upstream answer re-opens dependents, where the batched tuning round, the agile rounds, the batched cost round (fix cap, review rounds, blocking rule, spike timebox, ADR threshold, tidying) and the ownership questions (with the boundaries round; none when solo) sit, and what the fallback looks like without a structured tool? Judged on a mocked run over one repo. Decided (decisions.md): the first run takes about 8–10 rounds, with ≤4 low-stakes topics batched per call; facts the repo already answers are confirmed in bulk; the rest start at `depth: off`. The ticket still picks the core set.

Context: research-topics §4 (dependency order), §10 (presets); research-testing-principles §5; research-gaps §3 "Cost control"; README flow step 5; claims-ledger C-29 (core), C-30 (preset); research-noise §3 intro (one batched tuning round after the topic set; fine-tune re-asks only flagged items); research-agile §6, §9 (ten agile topics in ≤3 rounds, enforcement pointer repo-answered); research-quality-gates §9 (gate sub-topics); topic-groups §4 (round order, bulk-confirm); research-cost §7; research-sociotech §7; research-ops §11 (ops batching).
Blocked by: Harness capability matrix; Core and conditional topics per project type.

### File layout, frontmatter and stable IDs
`wayfinder:prototype`

## Question

What is the final file set (incl. a ≤40-line topic-brief template), per-file budgets, frontmatter keys (`summary`, `read_when` core; `applies_to`, `status`, `verified_against`, `do_not_edit`, `depth` preset; `boundary` folded into `applies_to`?), ID formats (B-, AD-, DV-, P-), when a decision earns an ADR (one-way doors only?), the boundary-page split rule, and the doc language rule for non-English teams? Judged on template pages filled for one real repo.

Context: README "Output layout"; research-topics §5, T5, T6, T23; research-testing-principles §6; research-gaps §3 "Non-English teams"; claims-ledger C-7, C-10, C-12 (diagram preset), C-15, C-17, C-20 (frontmatter split), C-21, CC-7; research-noise §2 (topic brief), §3.1 (`depth` key); topic-groups §5 (flat layout, page per group, budgets); research-cost §5.2.
Blocked by: Entry file and page catalog home; Owned pages or marked blocks; One rule list or P-n beside AD-n.

### Command contract and quality gates
`wayfinder:grilling`

## Question

What does the quality-gates table record (check, local command, CI job, lane, threshold or ratchet, speed, flow steps, AD-n checked), where does it live (own page or the commands page), which command per flow step (dev, test, fix, review) agents run, how does the runner task name serve as the "Checked by" ID, and how are missing checks, CI/local mismatches and ratchet growth reported without installing or configuring anything?

Decided (decisions.md): every recorded check is labelled `mechanical` (project command, exit code, same locally and in CI) or `judgment` (reviewer against cited IDs).

Open (research-security §13 Q2): may setup record a project grep as a `mechanical` "Checked by" when no analyzer exists, or does that count as installing tooling and go to the fog list instead (SEC-8)?

Context: research-quality-gates §1–§5, §7–§10; decisions.md static-analysis bullet; claims-ledger C-2, C-4, C-44, C-48–C-54 (table and flow lines core preset; task-name IDs, lanes and gap fog lines preset); research-testing-principles §2.4, T24d (test lanes); research-gaps #1; topic-groups §1 (one lane vocabulary); research-security §6: security analyzers detected and linked as `mechanical`, never installed; whether a project grep counts as "Checked by" (SEC-8).
Blocked by: Core and conditional topics per project type; File layout, frontmatter and stable IDs.

### Adopting existing docs
`wayfinder:grilling`

## Question

How does mode detection tell none / skill-marked / foreign docs apart, and for foreign docs (arc42 file, wiki, mkdocs, adr-tools) what is proposed per doc (keep, link, move, merge) and what is never touched unasked?

Context: README flow step 1; research-gaps §3 "Adoption", "Conflicting existing docs", "Migrating from another layout"; research-topics T0; claims-ledger C-31 (core).
Blocked by: Entry file and page catalog home; Owned pages or marked blocks.

### Glossary pages and engineering term presets
`wayfinder:grilling`

## Question

Which engineering terms make the core 12 and which packs (design, DDD, delivery, ops, testing, flow) turn on by detection; is the split two pages (`GLOSSARY.md` + `docs/architecture/terms.md`) with one row format (`Term | Definition | Aliases | Avoid / not | Source`); when is a domain glossary proposed (≥5 ambiguous terms, T9 re-tiered now that decisions.md says the skill proposes one); how do overrides replace rows and persist; who owns test terms, `terms.md` or `testing.md`; and which term-drift signals and thresholds does fine-tune scan (avoid-terms, double meanings, mislabelled commits)? Open conflict: G-1 admits textbook terms where usage is contested (research-glossary §9) vs C-1 non-inferable only, models already know them (claims-ledger C-1, Gloaguen).

Context: research-glossary.md §3–§7, §9–§10 (G-1–G-3, G-5, G-6; "Change-type honesty check and term drift" split: term drift here, the check in "Structural-fit review contract"); decisions.md glossary bullet; research-topics T9; topic-groups G4; mattpocock `domain-modeling/GLOSSARY-FORMAT.md` (no general terms) and `codebase-design` (boundary as avoid-word for seam); research-testing-principles §2.2; research-inner Repo B glossary path rule; claims-ledger admission gate, C-31, C-34; research-security §8: security term pack, on when T19a applies; "trust boundary" never bare "boundary" (SEC-12).
Blocked by: Core and conditional topics per project type; Evidence gate for presets; File layout, frontmatter and stable IDs; Adopting existing docs.

### Testing and principles presets
`wayfinder:grilling`

## Question

Which testing (T24a–f) and principles (T36–T40) presets are option 1, how are they overridden per boundary ("Differs from defaults"), how do test lanes become quality-gates rows with one lane vocabulary, does the tidying rule ship (tidy only touched code in a separate commit; refactor-only PRs ticketed), and when does an existing standards doc mean route instead of write?

Context: research-testing-principles §2–§7; decisions.md testing and principles bullets (Repo A override: no strategy classes); claims-ledger C-8 (one routed page, few rounds), C-9 (principles preset, not core), CC-8; research-quality-gates §12; research-cost §3; research-glossary §10 (test terms reused).
Blocked by: Core and conditional topics per project type; One rule list or P-n beside AD-n; Style-kit depth; Evidence gate for presets; Command contract and quality gates; Glossary pages and engineering term presets.

### Secure-coding defaults preset
`wayfinder:grilling`

## Question

Which ≤6 rows does setup write when an edge or datastore is detected (SQL escape hatches and dynamic identifiers, ingress validation at the border with typed DTOs and unknown fields, authz per object, resource limits, crypto and secrets, agent rows), what does each detect and ask, when do rows move from `cross-cutting.md`/`principles.md` to their own `security.md`, and do existing holes found at setup become dated DV-n or always a `security-fix` ticket? Each row names the project's own safe helper, allowed raw-call folders, limit numbers or check command; generic OWASP wording fails the admission gate (SEC-2).

Open (research-security §13 Q3, Q4): unknown-field rejection strict by default, or tolerant where public contracts exist (G4.2)? Critical holes found at setup: dated DV-n, or always a `security-fix` ticket (SEC-13)?

Context: research-security §3–§9, §13; claims-ledger SEC-1–SEC-14; research-gaps #10, #11; research-topics T19; decisions.md natural-grain bullet (DV-n) and "objective gates" bullet (mechanical vs judgment).
Blocked by: Core and conditional topics per project type; One rule list or P-n beside AD-n; Command contract and quality gates.

### Greenfield path
`wayfinder:grilling`

## Question

With no code, how does the skill recommend a style and boundaries, mark them `(planned)` (gate rows from the language preset included), seed ADR 0001, and which topics it skips until code exists?

Context: research-topics §9 seed 11, T4/T5/T27 "Greenfield" lines; research-web §8.4 step 1; decisions.md greenfield bullet; research-quality-gates §9 greenfield; research-noise §3.4 (no incidents yet: preset-only rules flagged); research-ops §11 greenfield (contract rows planned, SLOs "none"); research-sociotech §6 greenfield (owner `(planned)`, no divergence report); the start rung belongs to "Autonomy ladder and auto-merge eligibility".
Blocked by: Core and conditional topics per project type; Style-kit depth; Command contract and quality gates.

### Depth dial and docs budgets
`wayfinder:grilling`

## Question

Which depth levels exist per topic (`off` / `pointer` / `one-liner` / `page`) and what is the preset per topic tier, does depth follow churn (pages for boundaries holding ~80% of commits, traps and protected boundaries override), what per-task doc budget is preset (≤2k tokens for a simple PR) with which alternatives, which docs stopping rules apply, and what does the setup load report show?

Context: research-noise §3.1, §3.2, §3.8 (L0–L3 disclosure), §5; claims-ledger C-24, CC-2, admission test 3; research-cost §5.2, §10; topic-groups §5 per-task budget table; research-frontier size caps (Codex 32 KiB, Antigravity 20k). Fine-tune moves between levels in "Page pruning and collapse on fine-tune".
Blocked by: File layout, frontmatter and stable IDs; Evidence gate for presets.

### Flow loading profiles
`wayfinder:grilling`

## Question

Does the skill write per-flow loading profiles (plan, implement, test, review, PR, observe, incident: load / may load / never, plus a "Run" column of check commands and a "Phase" column flow steps name), where do they live (`index.md` section or `flows.md`), and how do step briefs and routing rows quote them? Observe and incident profiles load the touched boundary's operational contract only; never dashboards, runbook bodies or logs beyond the named queries.

Context: research-noise §3.9, §4 (profile presets, brief format, static and dynamic measures), §1 (Chroma distractors); research-quality-gates §12 ("Run" column; tool docs and configs never in a profile); research-frontier "Routing" (Explore/Plan subagents skip CLAUDE.md, briefs must name pages); research-flows §8 (profiles exist before flows); research-ops §16; topic-groups §3 (group × phase matrix), §5 (per-task budget).
Blocked by: Entry file and page catalog home; File layout, frontmatter and stable IDs; Depth dial and docs budgets; Command contract and quality gates.

### Saved answers and resume
`wayfinder:grilling`

## Question

Where do the user's answers live (index frontmatter or `docs/architecture/.pruner.yml`), what is stored per topic (answer, depth, budgets, profiles, preset overrides, rejected prune or merge suggestions), and how does a run resume, target one topic, or replay answers on fine-tune?

Context: README flow step 1; research-gaps §3 "Partial runs"; claims-ledger C-34 (preset), G-5 (overrides persist); research-noise §6.
Blocked by: Entry file and page catalog home; Owned pages or marked blocks; Question-round mechanics.

### Baseline freeze and drift contract
`wayfinder:grilling`

## Question

What exactly is frozen (IDs, rules, placement rows, routing rows, flows, ops contract sections, owner column and interaction lines, the baseline-file list), how does a frozen item legally change (ADR, DV entry, fine-tune re-ask; a PR that edits baseline files is human-only, a non-empty structural delta, and judged against the base branch), what counts as drift (quality-gate, ops and divergence signals included) and how is it shown, and do mini-ATAM rounds survive as opt-in?

Decided (decisions.md): fine-tune starts from the non-`none` `Structural-delta:` trailers since its last run (no queue file), takes an optional cadence asked at setup, and proposes edits on a branch, never in place.

Context: README "Fine-tune mode as a mini-ATAM"; research-topics §7; research-frameworks §7; research-web §8.5; research-gaps §3 "Versioning with code", "Fine-tune mode"; claims-ledger C-41 (drift table core), C-42 (mini-ATAM opt-in), C-46 (gardening via `verified_against`, preset), C-47 (auto-proposing hook rejected); research-sdlc §3 gap 2 (baseline integrity, OWASP LLM01); research-agile §5 F4; research-quality-gates §10; research-ops §13, §16; research-sociotech §5, §10.
Blocked by: Owned pages or marked blocks; File layout, frontmatter and stable IDs; Saved answers and resume; Command contract and quality gates.

### Thin loaders per tool or one AGENTS.md block
`wayfinder:grilling`

## Question

Does the skill write only the marked AGENTS.md/CLAUDE.md block, or also, on opt-in, thin path-scoped loaders per tool (`.claude/rules/*.md` with `paths:`, nested AGENTS.md, Copilot `applyTo` files, Kiro steering) that all point at the same pages? Which tools get one, and is a loader still "markdown only"? The flow-skill directory shims (`.claude/skills` symlinks, `.opencode/commands`) are a second kind of loader; decide both together.

Context: research-frontier "Routing" and size caps (Codex 32 KiB, `@import` loads everything); README goodies 9–10; claims-ledger C-22 (one source, preset), C-23 (loaders opt-in); research-flows §3.3, §8.
Blocked by: Entry file and page catalog home; Owned pages or marked blocks.

### Ownership and socio-technical fit
`wayfinder:grilling`

## Question

Which team-size tier applies (solo skip, one team, multi-team, enterprise) and how is it detected; what does the baseline own (owner per boundary, interaction line per cross-team edge in Team Topologies or DDD vocabulary, stewardship rule for agent-written code, agent scope by boundary not layer, accepted mismatches as DV-n) and what does it only link (CODEOWNERS, catalog, team pages, on-call); and which questions batch into how many rounds? Decided (decisions.md): the owner lives in an owner column of the boundaries table; the ops contract keeps only the on-call link (changes research-ops §12.1).

Context: decisions.md socio-technical bullet; research-sociotech.md §1–§3, §6–§8, §10; claims-ledger S-1, S-2, S-3, S-9, S-11; topic-groups T29, T10 context map; research-ops owner and "Owner gone"; Conway 1968; Team Topologies 2nd ed. 2025; Skelton 2025/2026; Colfer & Baldwin 2016.
Blocked by: Core and conditional topics per project type; File layout, frontmatter and stable IDs.

### Operational contract per boundary
`wayfinder:grilling`

## Question

Which boundaries get an ops tier (none / release / deployed) and how is it detected; what does the contract per deployed boundary hold (SLI names, SLO only if agreed, owner and on-call link, rollback path and blockers, flag rule, readiness rows, exact read-only query per signal, links), where does it live (boundary page section or `operations.md`), and what is linked, never copied (SLO doc, dashboards, alerts, runbooks, pipelines, flag registry, status page)?

Context: decisions.md operations bullet; research-ops.md §1, §3, §7, §8, §11, §12.1, §16; research-sdlc §1 ops and deployment rows, gap 8 (N/N-1); claims-ledger C-62, C-63, C-72; topic-groups G9; SRE SLO chapter, PRR; Atlassian ownership. Owner placement is settled in "Ownership and socio-technical fit".
Blocked by: Core and conditional topics per project type; File layout, frontmatter and stable IDs; Ownership and socio-technical fit.

### AGENTS.md block and routing rows
`wayfinder:grilling`

## Question

What goes in the marked block (style sentence with the exact activation phrases, pointer line, per-flow command lines, ≤10 "touching X → read Y" rows that point at flow profiles, review pointer, flow-skill pointer) within its line budget, which file gets it (AGENTS.md, CLAUDE.md, both from one source), when deep links beat the plain pointer, and what routes agents in Codex given its nested-file loading? Open conflict: C-50 puts four per-flow command lines in the block (claims-ledger C-50) vs the block budget of 1 pointer + ≤10 links, ≤13 lines (C-18, topic-groups §5).

Context: research-topics T26, T27; research-github §3 (Codex and Claude loading semantics); research-inner §4–§5 (language-skill marker installer, activation phrases); decisions.md routing bullet; claims-ledger C-18 (core), C-19 (untested, evals decide), C-22, C-50; research-noise §3.8 (block = L0, nothing a page owns); research-quality-gates §12; topic-groups G10, §5.
Blocked by: Entry file and page catalog home; File layout, frontmatter and stable IDs; Thin loaders per tool or one AGENTS.md block; Flow loading profiles; Command contract and quality gates; Cross-harness skill packaging and switching.

### Structural-fit review contract
`wayfinder:prototype`

## Question

Which ≤8 checks make the checklist (candidates: AD-n, placement, boundary Owns / Does NOT own, P-n, DV, docs-still-match, tests deleted or weakened, new dependency, suppression or threshold loosened, gating job removed or CI diverging from local, change type honest for refactor and tidy PRs (which assertion, snapshot, schema, migration and contract edits break "behaviour-preserving"), deployed boundary touched → evidence block present, SLO-critical watch named, rollback still valid, cross-team boundary touched → owner team reviewer present and interaction line respected), which findings may block (only those citing an ID, gate, DoD row or reproducible bug; non-blocking never triggers a round), and what verdict comes back (fits / deviation / needs rule change, verified structural delta, cited IDs and failing check names, file evidence, autonomy rung)? Judged on a mocked review of one real diff.

Decided (decisions.md): a judgment finding blocks only with a cited ID plus file evidence, else advisory; often-overturned judgment checks are reworded or cut on fine-tune; evals measure judgment precision on labelled diffs.

Context: decisions.md distributed review bullet; README §Goal; claims-ledger C-6, C-35 (core), C-37 (one-line delta preset, pre-coding fit contract opt-in), C-38 (obey-literally check opt-in), C-40 (trigger / safe counterexample / unrelated change), C-51, G-4, CC-4; research-sdlc §3 gaps 6–7; research-agile §5 (F1, F2, F7); research-quality-gates §12; research-topics T28; research-testing-principles §2.7, §6; research-inner §1 "Review guidance"; research-glossary §7–§8, §10; research-ops §16; research-sociotech §10; research-cost §10; research-security §7: security review lines fold into the AD-n and suppression checks, no new slot (SEC-10).
Blocked by: One rule list or P-n beside AD-n; File layout, frontmatter and stable IDs; Baseline freeze and drift contract; Command contract and quality gates; Glossary pages and engineering term presets; Operational contract per boundary.

### Review verdict record and evidence harvest
`wayfinder:grilling`

## Question

Where does a structural-fit verdict persist so fine-tune can count it without tooling (PR comment with cited IDs, a `Structural-delta:` commit trailer, a `review-log.md` line), and how does fine-tune harvest it (`gh`, `git log`) into cited / violated / waived counts per ID, clean merges, observe outcomes and reverts per change class?

Context: claims-ledger admission test 2 (fine-tune "never cited"), C-44, C-70; research-sdlc §3 gap 4; research-noise §3.6; research-agile §9; research-ops §16; git trailers https://git-scm.com/docs/git-interpret-trailers.
Blocked by: Structural-fit review contract.

### Definition of Done and Ready per boundary
`wayfinder:grilling`

## Question

What does the baseline own of DoR (gate into `ready-for-agent` only: boundary and its owning team when it differs from the requester's, structural delta, change type, AC → named check, one-boundary split, one reviewable PR) and of DoD (team DoD linked; D-n rows with evidence and check task names; rows per change type, incl. `new-deployable`, `ops-config`, `security-fix`, `revert`; O1–O8 ops rows for deployed boundaries; vulnerability fix SLA per severity linked or recorded; per-boundary rows only where a trap exists), where do they live (`workflow-agreements.md`, testing page or boundary pages), which agent WIP number and shared-resource list it records, may fix-of-fix and revert signals propose DoD rows, and when does an existing team DoD/DoR mean route instead of write?

Context: decisions.md agile and static-analysis bullets; research-agile §1, §2, §7 templates, §9 (supersedes research-sdlc §4); research-sdlc §2; claims-ledger C-2, C-71, admission test 4; research-quality-gates §12; research-gaps #3; research-ops §9.1, §16; research-sociotech §10; research-cost §10; Scrum Guide 2020 (no DoR); Cohn stage-gate critique; research-security §7: DoD rows D-S1–D-S5; D-S5 ties `security-fix` to C-71 and SSDF RV.3 (SEC-9).
Blocked by: Core and conditional topics per project type; Testing and principles presets; File layout, frontmatter and stable IDs; Command contract and quality gates; Operational contract per boundary.

### Autonomy ladder and auto-merge eligibility
`wayfinder:grilling`

## Question

Which rungs does the preset ladder have (A0–A3), which baseline facts decide a change's rung (F1–F12: F3 includes another team's boundary, F4 extends to the ops contract (A3) and deploy, flag and prod-env config (≥A2), F10 SLO-critical never A0, F11 irreversible ≥A2, F12 budget freeze holds non-fixes), what is the one-line eligibility rule (A0 also needs all gating checks green and no ratchet growth), which intake, merge and `area:<boundary>` labels exist when labels are opted in, and who may apply each (anyone lowers autonomy, only a non-author raises it; the owner team stewards agent code, the requester never approves), what is the greenfield start rung, what rung does a revert get, and how is host enforcement cited as "Checked by", with mismatches reported as drift, never configured? Open conflict: a revert lowers its change class one rung until a clean merge (claims-ledger CC-6, research-cost §10) vs change-fail per class lowers a rung only as a fine-tune proposal (C-70, research-ops §16).

Decided (decisions.md): A0–A3 with the F-facts is the only change scale; the proposals' size tiers (and all their wording) are dropped.

Context: decisions.md agile bullet; research-agile §3–§5, §7 ladder, §8 risks, §9 (supersedes research-sdlc §4; a separate AI reviewer may approve under a base-branch policy, the author never); research-sdlc §2; research-quality-gates §12; claims-ledger C-26, C-37, C-66, CC-6, S-3, S-4; research-ops §9.2, §16; research-sociotech §10; research-frontier "Bounded autonomy with explicit gates". How the deliver phase applies the rung belongs to "Flow skill ↔ baseline flow profiles"; research-security §11: auth, crypto-wrapper and validator paths offered as protected paths (F3), no new F-fact.
Blocked by: Definition of Done and Ready per boundary; Structural-fit review contract; Baseline freeze and drift contract; Command contract and quality gates; Operational contract per boundary; Ownership and socio-technical fit.

### Flow pool and phase catalog
`wayfinder:grilling`

## Question

Which flows are in the pool (deliver, unticketed, fix-defect, spike, refine, review-only, dependency-bump, docs-only, release, epic, hotfix, plus observe, incident and post-mortem from "Incident and post-mortem flows" and "Ship-and-observe evidence and observe phase"), which three are the preset, what are each flow's phases (Repo A's analyze split into research, AFK, and plan, HITL), inputs, hand-off artefacts, human gates, default rung and "runs in" (orchestrator / subagent / session), which stopping rule and cap gates each phase (fix ≤3 per check, review ≤2, re-plan after the second fix-of-fix), does the ladder rung set the phase mask instead of a size classifier, and which flows setup proposes per project? Hotfix gets the release-branch rule and O4/O7; security-fix is a change type, not a flow.

Context: decisions.md flow-skill bullets; research-flows.md §1, §4, §8; Repo A's orchestration doc (roles, phases, gates, hand-offs, escalation) and step briefs; research-frontier "Consensus" 6 (plan → implement → independent review → verify); research-agile §2 (refine loop), §3–§7 (rungs, who-may-apply); research-orchestration §5, §10 (rung → phase mask); research-ops §9.3, §16; research-cost §5.1; topic-groups G8; ECC orch-pipeline; claims-ledger C-60, CC-3.
Blocked by: Definition of Done and Ready per boundary; Autonomy ladder and auto-merge eligibility; Flow loading profiles.

### Orchestrator ownership and phase execution
`wayfinder:grilling`

## Question

Which session owns a running flow (one session, orchestrator + phase subagents, session per phase, tracker-bound), which phases run inline (HITL: refine, plan, approvals, escalations) and which as subagents (research, implement, review, verify), does one writer get resumed across fix rounds, when is a phase fresh, is there one writer per story scoped to one boundary with no standing per-boundary agents, how does the rung shrink the phase set, and what is the ≤25-line orchestrator contract (owns, never, state file, start, resume)? Open conflict: phase subagents run in the story worktree, never an isolation worktree (C-59) vs a flow-owned worktree the orchestrator moves into (C-76) vs inline HITL with AFK subagents in the same worktree (C-73); one rule or three (research-flows §7, research-orchestration §9).

Context: research-orchestration.md §2, §5, §6 (preset b′, decision table, contract), §10; research-flows §1.2, §2; Repo A orchestration.md (story orchestrator, step chats, subagent fallback); Cognition 2025-06-12 and 2026-04-22; Claude subagent and prompt-caching docs; claims-ledger C-73, C-74, C-77, C-78, S-7; research-sociotech §10.
Blocked by: Flow pool and phase catalog; Autonomy ladder and auto-merge eligibility.

### Harness and unharnessed flow variants
`wayfinder:prototype`

## Question

Per phase of a pooled flow, what does the harness variant use (subagents, worktrees, hooks, structured questions, background runs, tracker CLI) and what do the plain markdown steps of the unharnessed variant say (every phase inline, each hand-off file written before the next phase, same-session review logged), so both reach the same gates and hand-off files? What goes in the one shared `harness.md` per repo (incl. Grok Build and Antigravity lines) and where does it live, which phases run as fresh agents by preset, how do subagents raise questions (open-question protocol: write, stop, orchestrator asks, records, resumes), and are per-tool agent shims, Claude `context: fork` skills and agent teams opt-in only? Judged on `/deliver` written both ways for one ticket.

Context: decisions.md flow-skill bullets; Repo A orchestration.md (subagent fallback when a chat can't start chats), steps/*.md; research-frontier "Consensus" 10 (one worktree per writer); research-flows.md §2, §8; research-orchestration §4, §7, §10 (agent teams ≈7× tokens, experimental); research-harness-grok-antigravity.md §4, §7; claims-ledger C-56, C-59, C-75.
Blocked by: Flow pool and phase catalog; Harness capability matrix; Orchestrator ownership and phase execution.

### Cross-harness skill packaging and switching
`wayfinder:prototype`

## Question

Do flow skills ship as their own skills in this repo, as templates pruner writes into the repo, or both? Does `.agents/skills/<flow>/` as the single source with `.claude/skills` symlinks (or pointer shims) and optional `.opencode/commands` shims list and invoke the flows once each, without auto-invocation, in Claude Code, Codex, Cursor/Grok Build (Agents Window and TUI), OpenCode and Antigravity? Can a ticket started in one tool resume in another from the Status block, branch, ticket key and `.agents/handoff/<KEY>/` alone (`.worktreeinclude` with `.agents/handoff/`, agent IDs in Status are hints void after a switch, `plan.md` beats tool plan artifacts), and does a story worktree with git-ignored hand-off files survive tool-managed cleanup (Grok AW reclaims worktrees; Codex managed worktrees start detached from the chosen branch; Cursor shares the checkout unless isolation is requested)? Judged on a fixture repo run in each tool.

Context: decisions.md flow-skill bullets (deliverable of this repo; switching harness on one repo); decisions.md "doesn't copy, ship or depend on other skills" (reconcile); research-flows.md §3, §8; research-orchestration §3, §10; research-harness-grok-antigravity.md §4–§5, §7; Agent Skills spec; claims-ledger C-22, C-23, C-57, C-58, C-61, C-76, C-78.
Blocked by: Harness capability matrix; Flow pool and phase catalog; Harness and unharnessed flow variants; Thin loaders per tool or one AGENTS.md block.

### Reviewer fan-out and vertical-flow recipe
`wayfinder:grilling`

## Question

How does the review phase run, in both flow variants: the vertical-flow recipe any agent follows on the diff (entry point → layers → data, check output first), one reviewer or the fan-out (one read-only reviewer per check or boundary via `applies_to`, verifier pass, single writer, ≤2 rounds), what each reviewer loads (review profile only, baseline from the base branch, never the author), and how parallel verdicts merge? Open conflict: one read-only reviewer per check or boundary (C-36) vs no standing agent per boundary, one writer per story (S-7, research-sociotech §9).

Context: decisions.md vertical-flow review bullet; research-quality-gates §6 (≤15-line recipe), C-52 (core); claims-ledger C-36 (fan-out preset, not core: Bugbot moved to one agentic reviewer), S-7; research-frontier "Structural-fit review loop", "Disagreements"; research-noise §4 review profile; research-agile §9; topic-groups §5 (review near the per-task cap, split by boundary); Repo A steps/review.md.
Blocked by: Structural-fit review contract; Flow loading profiles; Harness and unharnessed flow variants.

### Where review checks live per harness
`wayfinder:grilling`

## Question

Where does the structural-fit checklist live so each review harness picks it up: a linked `review.md` only, or also REVIEW.md, a Codex "Code Review Rules" section, BUGBOT.md, or an inlined Copilot instructions file (Copilot's reviewer doesn't follow links)? Which is preset, how is duplication kept to one source, and which harnesses read review files from the PR head, weakening baseline integrity?

Context: research-frontier "Review is multi-agent and verified", "Review rules are scoped by directory", "Disagreements" (branch provenance); Amp `.agents/checks`; claims-ledger C-39 (linked preset, Copilot inline opt-in); research-sdlc §4.
Blocked by: Structural-fit review contract; Thin loaders per tool or one AGENTS.md block; Reviewer fan-out and vertical-flow recipe.

### Ship-and-observe evidence and observe phase
`wayfinder:prototype`

## Question

Which fields does the evidence block carry (research-ops §12.3), who fills which in plan, verify, deliver and observe, how are before/after or canary-vs-control compared (window, normalisation, "inconclusive"), where is the block kept (PR body, ticket, hand-off file), and does observe run inside `/deliver` or as a re-entrant `/observe <PR>`? Judged on one mocked change in a deployed boundary, both flow variants.

Context: research-ops.md §6, §9.1 (O1, O2, O4, O5, O7), §9.3, §12.3, §16; SRE canarying; claims-ledger C-65, C-67.
Blocked by: Operational contract per boundary; Flow pool and phase catalog; Harness and unharnessed flow variants; Agent access to production signals.

### Incident and post-mortem flows
`wayfinder:grilling`

## Question

Do `/post-mortem` and `/incident` (opt-in) join the pool; what does each load, do and never do (read-only, no alert or flag writes, revert PR only, never declares resolved); which PIR template ships (research-ops §12.2) with its "Baseline feedback" section (the flow proposes, never edits the baseline); which post-mortem home and trigger list are linked; and how do security incidents (restricted) differ? Decided (decisions.md): post-mortem feedback into the baseline (ADR or boundary line, C-45) is a preset for every project; the `/post-mortem` flow skill and its PIR template (C-68) are opt-in, deployed services included.

Context: decisions.md operations bullet and preset list; research-ops.md §1 (postmortem culture, workbook), §2 (Atlassian), §4 (SP 800-61r3, SSDF RV.3), §9.3, §10, §12.2, §16; research-flows §1.2; claims-ledger C-45, C-68, C-69. Takes post-mortem over from "Workflow pointers or pages".
Blocked by: Flow pool and phase catalog; Operational contract per boundary; Harness and unharnessed flow variants.

### Flow skill ↔ baseline flow profiles
`wayfinder:grilling`

## Question

How does each phase of a flow skill bind to the baseline: which loading profile (Plan, Implement, Test, Review, PR, Observe) and per-flow command line (`dev`, `test`, `fix`, `review`) it uses and how its brief names pages, which baseline anchors a flow may cite (`flows.md`, `quality-gates.md`, `workflow-agreements.md` DoR/DoD/ladder, `review.md`, the boundary's operations section), how refine applies DoR, review the fit contract, verify the DoD evidence, observe the contract and O-rows, and deliver the autonomy rung (merge, PR or hand to a human)? What are the line budgets (deliver ≤60, unticketed ≤40, harness ≤30), and how do verify and fine-tune detect a flow citing a missing page, anchor or command?

Decided (decisions.md): `deliver` and `unticketed` write the structural delta into the PR and a `Structural-delta:` commit trailer; a non-`none` delta ends the handoff with "run pruner fine-tune after merge".

Context: decisions.md flow-skill bullets ("each phase loading only its flow profile"); research-flows.md §1.2 phase table, §4 generation rules, §5 examples, §8; research-noise §3.9, §4 (profiles, brief format); research-agile §5, §7; research-quality-gates §5, §6, §12; research-ops §16; Repo A orchestration.md phase table and gates; claims-ledger C-24, C-50, C-55.
Blocked by: Flow pool and phase catalog; Harness and unharnessed flow variants; Flow loading profiles; Command contract and quality gates; Structural-fit review contract; Definition of Done and Ready per boundary; Autonomy ladder and auto-merge eligibility; Ship-and-observe evidence and observe phase; Orchestrator ownership and phase execution.

### Fine-tune git signals and divergence report
`wayfinder:prototype`

## Question

Which read-only signals does fine-tune take from git and existing files (cost: hot spots per boundary, two-week rework, fix-of-fix, reverts, review rounds, repeat and waived findings, ratchet growth, docs carry; ownership divergence D1–D6: CODEOWNERS vs boundaries, co-change over imports, review routing, bus factor, owner review load), with which windows and thresholds; how does each map to one proposal (depth up or down, trap line, AD-n, DoD row, rung change, collapse, DV-n); how are signals made robust to repos without conventional commit prefixes and agent commits attributed (bot authors, trailers, PR requester); what runs without `read:org`; how does fine-tune bring deferred Pareto-set topics back in; and how do rows reach the drift table with no per-person data in committed files? Judged on two real repos (one team, multi-team), with token and time cost.

Context: research-cost.md §1, §4, §6, §9–§10 (CC-1, CC-2, CC-5, CC-6; "Cost signals and Pareto core" merged here); research-sociotech.md §4, §5, §10 (S-5, S-6, S-8, S-10, S-12; "Read-only ownership divergence report" merged here); research-noise §3.6–§3.7; research-quality-gates §10; research-agile §3.3; claims-ledger C-32, C-41, C-43, C-44; decisions.md cost, socio-technical and markdown-only bullets; Cataldo 2008, Mauerer 2021, Tornhill 2024, CodeScene thresholds; GitHub CODEOWNERS docs.
Blocked by: Core and conditional topics per project type; Baseline freeze and drift contract; Review verdict record and evidence harvest; Autonomy ladder and auto-merge eligibility; Ownership and socio-technical fit.

### Rule escalation and retirement on fine-tune
`wayfinder:grilling`

## Question

Without installing tooling, on what evidence does fine-tune propose that a rule climbs (prose → review check → existing lint or test, the last rung a quality-gates row), drops back to "unchecked", is rewritten, demoted or deleted, that a change class moves up to A0 or back down (change-fail per class), and how do post-mortem outcomes (PIR feedback not landed = drift), accepted ownership mismatches (DV-n with end date) and declined proposals land (ADR, boundary trap line)? What does the report say? Open conflict: a declined proposal is recorded as an ADR so it isn't re-proposed (C-43) vs ADRs only for one-way doors (CC-7, research-cost §9).

Context: research-frontier "Fine-tune"; README goodies 1 and 5; claims-ledger C-32, C-43, C-44 (propose only), C-45 (post-mortem feedback preset), C-70, CC-7, S-13; research-noise §3.4, §3.6 (thresholds: violated ≥2, waived ≥2, uncited 2 runs); research-agile §9 (A0 after N clean merges, recorded as ADR); research-quality-gates §12; research-ops §10, §16; research-sociotech §10; research-cost §10; decisions.md markdown-only bullet.
Blocked by: Baseline freeze and drift contract; Structural-fit review contract; Review verdict record and evidence harvest; Autonomy ladder and auto-merge eligibility; Command contract and quality gates; Incident and post-mortem flows; Fine-tune git signals and divergence report.

### Page pruning and collapse on fine-tune
`wayfinder:grilling`

## Question

When does fine-tune propose merging two pages, deleting a page or topic, moving a topic one depth level down or up (cold boundaries included), or collapsing an unrouted, uncited page into one index line, and how are rejected suggestions remembered so they aren't re-proposed?

Context: research-noise §3.1 (fine-tune), §3.3, §3.7; claims-ledger C-17, C-43, CC-2; research-cost §6, §10 (cold-boundary signal); README flow step 4 (fine-tune prunes topics).
Blocked by: Baseline freeze and drift contract; Depth dial and docs budgets; Flow loading profiles; Review verdict record and evidence harvest; Fine-tune git signals and divergence report.

### Verify step and reader test
`wayfinder:grilling`

## Question

Which mechanical checks run before the report (paths, links, budgets, sampled imports, diagram vs table, marker block, profile sums vs budget, every routed page in a profile, every command, CI job and "Checked by" resolving, every flow within budget with cited paths and anchors resolving, flow `name` matching its folder, symlinks resolving, ops contract links well-formed and every query naming an existing CLI or MCP), which reader-test questions a fresh docs-only subagent must answer (one per flow included, e.g. "which file tells you the current phase of ticket X?", "what do you watch after shipping a change in B, and how do you roll it back?"), and what failure loops back to which topic?

Context: README flow step 7; research-topics §7; research-testing-principles §6 "Reader test additions"; research-gaps §3 "Evaluating the result"; claims-ledger C-14 (fog list preset), C-33 (core); research-noise §4; research-quality-gates §12; research-flows §8; research-ops §16.
Blocked by: File layout, frontmatter and stable IDs; AGENTS.md block and routing rows; Structural-fit review contract; Flow loading profiles; Command contract and quality gates; Operational contract per boundary; Flow skill ↔ baseline flow profiles.

### Keeping baseline and flow skills aligned
`wayfinder:grilling`

## Question

When a fine-tune or an ADR changes the baseline, which lines of the deployed `/deliver` and `/unticketed` change with it (cited pages, anchors, commands, DoD rows, rungs), who re-tailors them (the same fine-tune, a separate pruner step, or the flow's next run), and how does fine-tune detect a stale flow (cited page, anchor or command that no longer resolves; a rule the flow restates)? Is a baseline change done before its flows are re-tailored? Also covers adding or retiring pooled flows.

Decided (decisions.md §Purpose): alignment is part of the goal; a baseline change that touches what a flow cites is not done until the flow is re-tailored.

Context: README §Goal, §Research coverage per output; review-notes §4 (flow-skill upkeep, baseline self-edit guard); research-flows §4 generation rules, §6 risks; claims-ledger C-55, C-58; decisions.md re-run trigger (`Structural-delta:` trailers).
Blocked by: Flow skill ↔ baseline flow profiles; Cross-harness skill packaging and switching; Baseline freeze and drift contract.

### When unticketed work needs a ticket
`wayfinder:grilling`

## Question

Which facts make `/unticketed` stop with "needs a ticket" (structural delta beyond a placement row, protected boundary, new dependency, rung above A1, size, spans sessions or tools), what does it leave behind for the ticket (goal, plan, hand-off), and what evidence supports the threshold: does a too-low threshold push ad-hoc work into ticket ceremony, and a too-high one let structural changes skip refine and review?

Context: README §Research coverage per output; research-flows §1 (`unticketed` row), §5.2; research-orchestration §5; research-agile F-facts and A0–A3; claims-ledger C-60; Evals with and without the baseline ("unticketed stopping with needs a ticket").
Blocked by: Flow pool and phase catalog; Autonomy ladder and auto-merge eligibility.

### Evals with and without the baseline
`wayfinder:grilling`

## Question

Which eval cases ship (behaviour cases; cost cases incl. a second change in a fresh session on the same feature, for lifetime cost; flow-skill cases where a phase loads only its profile, in both variants, deliver per tool, tool switch after plan and resume, forced restart, unticketed stopping with "needs a ticket", `skills-ref validate` on generated flows; phase-split cases comparing one session, orchestrator + subagents and session per phase; ops case shipping into an SLO-critical boundary with no write calls to observability tools; cross-team case with owner review requested and rung ≥A2), on which fixture repos, with which metrics and pass thresholds (exploration steps, doc tokens per flow, leak rate, rework; phase split ≤1.2× one-session tokens with more blocking findings and zero guessed decisions) with and without the baseline, and what result would falsify the routing hypothesis?

Context: README "Eval ideas" and study section; research-topics §9 seed 13; research-inner §5 eval ideas; skill-repo `evals/cases/` shape; claims-ledger "Eval hooks" (one comparison per claim), C-24, C-77; research-noise §6 (pointer vs page, profile on/off, heavy spec vs topic brief); research-quality-gates §12 (fix a failing lint); research-flows §8; research-orchestration §10 ("Phase-split cost and quality eval" folded in here); research-ops §16; research-sociotech §10; research-cost §10.
Blocked by: Measuring exploration cost in skill evals; Measures for the objective; When unticketed work needs a ticket; AGENTS.md block and routing rows; Structural-fit review contract; Reviewer fan-out and vertical-flow recipe; Depth dial and docs budgets; Flow loading profiles; Command contract and quality gates; Flow skill ↔ baseline flow profiles; Orchestrator ownership and phase execution; Secure-coding defaults preset.

### SKILL.md and references split
`wayfinder:prototype`

## Question

What stays in SKILL.md (flow, modes, rules) and what moves to `references/` (topics, question presets incl. tuning and cost questions, style kits, testing-principles, glossary presets, fine-tune incl. prune, collapse and git-signal rules, templates incl. topic brief, ops contract, PIR and evidence block, flow pool with `references/flows/<flow>.md` and `references/flows/harness.md`), so SKILL.md stays well under 500 lines and each reference loads only when its step needs it? Judged on an outline with line estimates.

Context: README "Skill packaging"; research-inner §3 (skill-repo sizes, test-enforced limits); csharp-skills `dotnet-solid-review/references/`; research-noise §6; research-flows §8; research-ops §16; research-glossary §10. Packaging of the flow skills themselves belongs to "Cross-harness skill packaging and switching".
Blocked by: Evidence gate for presets; Workflow pointers or pages; Question-round mechanics; Command contract and quality gates; Testing and principles presets; Greenfield path; Adopting existing docs; Depth dial and docs budgets; Flow loading profiles; Baseline freeze and drift contract; Structural-fit review contract; Reviewer fan-out and vertical-flow recipe; Where review checks live per harness; Autonomy ladder and auto-merge eligibility; Rule escalation and retirement on fine-tune; Page pruning and collapse on fine-tune; Verify step and reader test; Cross-harness skill packaging and switching; Flow skill ↔ baseline flow profiles; Glossary pages and engineering term presets; Ownership and socio-technical fit; Operational contract per boundary; Ship-and-observe evidence and observe phase; Incident and post-mortem flows; Orchestrator ownership and phase execution; Fine-tune git signals and divergence report; Secure-coding defaults preset; Keeping baseline and flow skills aligned.

## Wiring

Full Blocked-by set per ticket. No cycles; every title above appears once.

- Core and conditional topics per project type ← none
- Entry file and page catalog home ← none
- Owned pages or marked blocks ← none
- One rule list or P-n beside AD-n ← none
- Style-kit depth ← none
- Harness capability matrix ← none
- Measuring exploration cost in skill evals ← none
- Measures for the objective ← none
- Agent access to production signals ← none
- Evidence gate for presets ← Core and conditional topics per project type
- Workflow pointers or pages ← Core and conditional topics per project type; Flow pool and phase catalog
- Question-round mechanics ← Harness capability matrix; Core and conditional topics per project type
- File layout, frontmatter and stable IDs ← Entry file and page catalog home; Owned pages or marked blocks; One rule list or P-n beside AD-n
- Command contract and quality gates ← Core and conditional topics per project type; File layout, frontmatter and stable IDs
- Adopting existing docs ← Entry file and page catalog home; Owned pages or marked blocks
- Glossary pages and engineering term presets ← Core and conditional topics per project type; Evidence gate for presets; File layout, frontmatter and stable IDs; Adopting existing docs
- Testing and principles presets ← Core and conditional topics per project type; One rule list or P-n beside AD-n; Style-kit depth; Evidence gate for presets; Command contract and quality gates; Glossary pages and engineering term presets
- Secure-coding defaults preset ← Core and conditional topics per project type; One rule list or P-n beside AD-n; Command contract and quality gates
- Greenfield path ← Core and conditional topics per project type; Style-kit depth; Command contract and quality gates
- Depth dial and docs budgets ← File layout, frontmatter and stable IDs; Evidence gate for presets
- Flow loading profiles ← Entry file and page catalog home; File layout, frontmatter and stable IDs; Depth dial and docs budgets; Command contract and quality gates
- Saved answers and resume ← Entry file and page catalog home; Owned pages or marked blocks; Question-round mechanics
- Baseline freeze and drift contract ← Owned pages or marked blocks; File layout, frontmatter and stable IDs; Saved answers and resume; Command contract and quality gates
- Thin loaders per tool or one AGENTS.md block ← Entry file and page catalog home; Owned pages or marked blocks
- Ownership and socio-technical fit ← Core and conditional topics per project type; File layout, frontmatter and stable IDs
- Operational contract per boundary ← Core and conditional topics per project type; File layout, frontmatter and stable IDs; Ownership and socio-technical fit
- AGENTS.md block and routing rows ← Entry file and page catalog home; File layout, frontmatter and stable IDs; Thin loaders per tool or one AGENTS.md block; Flow loading profiles; Command contract and quality gates; Cross-harness skill packaging and switching
- Structural-fit review contract ← One rule list or P-n beside AD-n; File layout, frontmatter and stable IDs; Baseline freeze and drift contract; Command contract and quality gates; Glossary pages and engineering term presets; Operational contract per boundary
- Review verdict record and evidence harvest ← Structural-fit review contract
- Definition of Done and Ready per boundary ← Core and conditional topics per project type; Testing and principles presets; File layout, frontmatter and stable IDs; Command contract and quality gates; Operational contract per boundary
- Autonomy ladder and auto-merge eligibility ← Definition of Done and Ready per boundary; Structural-fit review contract; Baseline freeze and drift contract; Command contract and quality gates; Operational contract per boundary; Ownership and socio-technical fit
- Flow pool and phase catalog ← Definition of Done and Ready per boundary; Autonomy ladder and auto-merge eligibility; Flow loading profiles
- Orchestrator ownership and phase execution ← Flow pool and phase catalog; Autonomy ladder and auto-merge eligibility
- Harness and unharnessed flow variants ← Flow pool and phase catalog; Harness capability matrix; Orchestrator ownership and phase execution
- Cross-harness skill packaging and switching ← Harness capability matrix; Flow pool and phase catalog; Harness and unharnessed flow variants; Thin loaders per tool or one AGENTS.md block
- Reviewer fan-out and vertical-flow recipe ← Structural-fit review contract; Flow loading profiles; Harness and unharnessed flow variants
- Where review checks live per harness ← Structural-fit review contract; Thin loaders per tool or one AGENTS.md block; Reviewer fan-out and vertical-flow recipe
- Ship-and-observe evidence and observe phase ← Operational contract per boundary; Flow pool and phase catalog; Harness and unharnessed flow variants; Agent access to production signals
- Incident and post-mortem flows ← Flow pool and phase catalog; Operational contract per boundary; Harness and unharnessed flow variants
- Flow skill ↔ baseline flow profiles ← Flow pool and phase catalog; Harness and unharnessed flow variants; Flow loading profiles; Command contract and quality gates; Structural-fit review contract; Definition of Done and Ready per boundary; Autonomy ladder and auto-merge eligibility; Ship-and-observe evidence and observe phase; Orchestrator ownership and phase execution
- Fine-tune git signals and divergence report ← Core and conditional topics per project type; Baseline freeze and drift contract; Review verdict record and evidence harvest; Autonomy ladder and auto-merge eligibility; Ownership and socio-technical fit
- Rule escalation and retirement on fine-tune ← Baseline freeze and drift contract; Structural-fit review contract; Review verdict record and evidence harvest; Autonomy ladder and auto-merge eligibility; Command contract and quality gates; Incident and post-mortem flows; Fine-tune git signals and divergence report
- Page pruning and collapse on fine-tune ← Baseline freeze and drift contract; Depth dial and docs budgets; Flow loading profiles; Review verdict record and evidence harvest; Fine-tune git signals and divergence report
- Verify step and reader test ← File layout, frontmatter and stable IDs; AGENTS.md block and routing rows; Structural-fit review contract; Flow loading profiles; Command contract and quality gates; Operational contract per boundary; Flow skill ↔ baseline flow profiles
- Keeping baseline and flow skills aligned ← Flow skill ↔ baseline flow profiles; Cross-harness skill packaging and switching; Baseline freeze and drift contract
- When unticketed work needs a ticket ← Flow pool and phase catalog; Autonomy ladder and auto-merge eligibility
- Evals with and without the baseline ← Measuring exploration cost in skill evals; Measures for the objective; When unticketed work needs a ticket; AGENTS.md block and routing rows; Structural-fit review contract; Reviewer fan-out and vertical-flow recipe; Depth dial and docs budgets; Flow loading profiles; Command contract and quality gates; Flow skill ↔ baseline flow profiles; Orchestrator ownership and phase execution; Secure-coding defaults preset
- SKILL.md and references split ← Evidence gate for presets; Workflow pointers or pages; Question-round mechanics; Command contract and quality gates; Testing and principles presets; Greenfield path; Adopting existing docs; Depth dial and docs budgets; Flow loading profiles; Baseline freeze and drift contract; Structural-fit review contract; Reviewer fan-out and vertical-flow recipe; Where review checks live per harness; Autonomy ladder and auto-merge eligibility; Rule escalation and retirement on fine-tune; Page pruning and collapse on fine-tune; Verify step and reader test; Cross-harness skill packaging and switching; Flow skill ↔ baseline flow profiles; Glossary pages and engineering term presets; Ownership and socio-technical fit; Operational contract per boundary; Ship-and-observe evidence and observe phase; Incident and post-mortem flows; Orchestrator ownership and phase execution; Fine-tune git signals and divergence report; Secure-coding defaults preset; Keeping baseline and flow skills aligned

## Not yet specified

- Conditional topic bodies per type (library, CLI, mobile, IaC, data/ML, embedded, game), topics whose question, preset and template no ticket owns yet (T1, T2, T3, T7, T9–T11, T13–T22; topic-groups §6) and the gap topics (release/compat, delivery, data lifecycle, compliance, supply chain; G4.1–G4.4): detect / ask / write rows wait on Core and conditional topics per project type and Evidence gate for presets. Ops "where to look when a flow breaks" is now Operational contract per boundary.
- Inner and outer researcher briefs (inputs, outputs, token budget, sampling for huge repos, "not read" list, trace-one-request and git-log hot spots per boundary per claims-ledger C-28 and CC-2, team-size detection per S-11, "in code / in README / nowhere" tagging, gate detect signals per ecosystem): need the topic set, Style-kit depth, Command contract and quality gates and the eval cost numbers first.
- Monorepo and polyglot shape (per-package pages, affected-only commands, index budget): waits on File layout, frontmatter and stable IDs and Command contract and quality gates.
- Baseline pages as trusted agent input beyond "read from base" (prompt-injection surface, OWASP LLM01): unclear until Baseline freeze and drift contract and Where review checks live per harness settle.
- Usage evidence on fine-tune (optional ablation run, session transcripts showing which pages were read): shape depends on Measuring exploration cost in skill evals and Page pruning and collapse on fine-tune.
- Repo harness in this repo (which csharp-skills tests, eval configs and install scripts are copied): the repo holds only research today; needed before evals run.
- "Boundary" vs "module" as the skill's own word (research-glossary §11): only if users push back; waits on Glossary pages and engineering term presets.

## Out of scope

- Writing SKILL.md, references and templates: the destination is the spec; building starts after the map clears.
- Installing enforcement (ArchUnit, dependency-cruiser, import-linter, analyzers, hooks), CI or doc-site generators: decisions.md, markdown only.
- Configuring auto-merge, branch protection, rulesets, required checks, merge queues, boards or labels: decisions.md agile bullet; the skill records the agreement and links host settings.
- Tool rule lists, formatting rules, CI pipeline internals, caching config: the tool configs own them; the gates table links them.
- Stop or post-review hook that auto-proposes baseline edits: installs tooling (claims-ledger C-47, reject).
- Per-change spec stacks (spec + plan + tasks + contracts per change): decisions.md light-spec bullet; noise with little value.
- Scaffolding folders or code for greenfield: the skill writes docs; planned structure is a decision, not files.
- Language idioms and framework-specific coding rules: owned by language skills; the skill only names the style so they activate.
- Agent sandbox and permission configuration: harness settings; linked as "Checked by" only.
- Agent failure-loop mechanics and retry limits: orchestration docs own them (≤2 rounds is consensus).
- AI-provenance trailers and PR labels: contribution workflow, not architecture; route only.
- DORA metrics, estimation, velocity, ceremonies, WIP enforcement: process metrics; nothing non-inferable or checkable for the baseline.
- Cost tracking and token accounting: harness ops; evals already measure doc tokens.
- SBOM, licence and vulnerability scanning; full threat modelling and SAMM assessments: specialist tooling and work; link policy only.
- Runbooks, on-call, SLO dashboards, incident timelines: ops tooling, link only.
- Configuring monitoring, alerts, SLOs, flags, deploy pipelines, status pages, MCP servers or agent ops permissions: decisions.md operations bullet; the baseline records the contract only.
- Org design, team re-orgs, editing CODEOWNERS or catalogs, per-person contribution metrics: decisions.md socio-technical bullet (never prescribes an org); claims-ledger S-10.
- Generated API references, class diagrams, directory dumps: duplicate code and drift; link schema files.
- Enterprise architecture (TOGAF portfolio, cross-system capability maps): beyond one repo.
- Product and end-user docs, roadmap, backlog, decommission plans: different audience; tracker owns plans; the baseline keeps only `status` per boundary.
- Secrets and live endpoints in docs: never written; only where they come from.
- "Last updated" timestamps: noisy diffs; drift comes from comparison.
