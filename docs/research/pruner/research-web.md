# Research: web sources for the `pruner` skill

Scope: authoritative frameworks, agent-vendor guidance, practitioner reality (2025-2026), workflows and spec-driven modelling. Every finding is judged by what it means for the skill's flow, questions and templates.
Date of research: 2026-12-11. Items marked **[bg]** are from background knowledge and were not re-fetched in this session; everything else was read from the cited URL (some via search summaries, marked **[summary]**).

Design constraints from the user (applied throughout):
- The skill is the assembler and customizer. It writes a tailored style description (clean, hexagonal, DDD, layered...) straight into the repo's ARCHITECTURE.md. It does not copy, ship or depend on other style skills.
- Output is markdown only, readable by humans, built for agent context management. No dependency-checker setup, no CI, no generators. Fitness functions and arch-test tools appear at most as a link when the repo already has them.

---

## 1. Authoritative frameworks

### 1.1 iSAQB CPSA-F (curriculum 2025.1)
- Mandatory since 2025-04-01. Foundation covers: clarifying requirements and quality goals, designing structures (decomposition, coupling/cohesion, cross-cutting concepts), communicating/documenting architecture, and qualitative analysis (LG 4-1 quality models, LG 4-2 clarify quality requirements, LG 4-3 qualitative analysis). Documentation reviews and improving documentation from review results sit in the Advanced ADOC module (LG 5-6, 5-7). [summary]
  https://public.isaqb.org/curriculum-foundation/curriculum-foundation-en.html , https://www.isaqb.org/new-cpsa%E2%80%91f-curriculum-version-2025-1-published , https://public.isaqb.org/curriculum-adoc/curriculum-adoc-en.pdf
- Vocabulary certified architects expect **[bg]**: building block, black box / white box, interface, cross-cutting concept, architecture decision, quality goal/scenario, stakeholder, constraint, risk, technical debt. iSAQB teaches arc42 as the default documentation template.
- Reusable checklist: (1) top 3-5 quality goals ranked, (2) constraints, (3) context and external interfaces, (4) building-block decomposition with responsibilities, (5) cross-cutting concepts, (6) decisions with rationale, (7) risks/debt, (8) qualitative review against scenarios.
- Skill impact: adopt "building block", "quality goal", "cross-cutting concept", "constraint" as section words. ADOC's "review roles" maps directly to fine-tune mode (audit as a doc review, not a rewrite).

### 1.2 arc42 (Starke/Hruschka)
- 12 sections: Introduction and Goals; Constraints; Context and Scope; Solution Strategy; Building Block View; Runtime View; Deployment View; Crosscutting Concepts; Architecture Decisions; Quality Requirements; Risks and Technical Debt; Glossary. "Lean" usage: travel light; quality goals are the one thing always worth documenting. https://docs.arc42.org/home/
- Reusable template: arc42 section numbers are a recognisable skeleton. A lean subset maps almost 1:1 onto the target ARCHITECTURE.md: §1 goals/quality goals -> primer; §3 context -> diagram; §4 solution strategy -> style line; §5 building blocks -> boundaries table; §8 crosscutting -> cross-cutting section; §9 decisions -> link to ADR folder; §10 quality scenarios -> test guidance; §11 risks -> "known traps"; §12 glossary -> link to GLOSSARY.md.
- Skill impact: offer an optional "arc42 mapping" comment or footer line (e.g. `<!-- arc42: §1,3,4,5,8 -->`) so certified readers recognise coverage without extra prose.

### 1.3 C4 model (Simon Brown)
- Levels: system context, container, component, code; supplementary: system landscape, dynamic, deployment. "System context and container diagrams are sufficient for most software development teams"; only draw levels that add value. https://c4model.com/diagrams
- Notation checklist (https://c4model.com/diagrams/notation): title stating type and scope; key/legend; every element has explicit type, short responsibility, and technology (containers/components); every relationship unidirectional and labelled with specific intent (not "Uses"); container-to-container lines labelled with protocol; diagram stands alone.
- Skill impact: root diagram = one mermaid flowchart at C4 container level (or context for multi-system). Component level goes into per-boundary docs only if needed. Use the notation checklist as the diagram lint in both modes (done by reading, no tooling).

### 1.4 ISO/IEC/IEEE 42010:2022 **[bg]** (fetch of iso-architecture.org failed)
- Conceptual model: an architecture description (AD) identifies stakeholders and their concerns; viewpoints frame concerns and define model kinds; views address concerns via models; correspondences relate elements across views; architecture decisions and rationale are first-class. 2022 edition adds architecture description frameworks and aspects.
- Reusable checklist: who reads this (stakeholders: human devs, reviewers, coding agents, ops), what they worry about (concerns), which view answers it.
- Skill impact: the routing table ("working on X: read A, B; skip C") is literally a stakeholder-concern-to-view map with the coding agent as a stakeholder. Use the words "concern" and "view" sparingly; one sentence in the template can say "each boundary doc is a view for the concerns of someone changing that boundary".

### 1.5 SEI/CMU: Views and Beyond, quality attribute scenarios, ATAM
- Views and Beyond (Clements et al.): notation-independent; three viewtypes (module, component-and-connector, allocation) **[bg]**; documentation "beyond views" = rationale, mapping between views, glossary, roadmap ("how the documentation is organised" = documentation roadmap), interface docs. Seven rules for sound documentation **[bg]**: write from the reader's point of view, avoid unnecessary repetition, avoid ambiguity (explain notation), use a standard organisation, record rationale, keep it current but not too current, review for fitness of purpose. https://www.sei.cmu.edu/library/documenting-software-architectures-views-and-beyond-second-edition/
- Quality attribute scenario: six parts, source, stimulus, artifact, environment, response, response measure. The response measure makes the requirement testable. https://people.ece.ubc.ca/matei/EECE417/BASS/ch04lev1sec3.html , https://quality.arc42.org/articles/specify-quality-requirements
- ATAM **[bg]**: business drivers -> utility tree (quality attribute -> refinement -> scenario, ranked by importance and difficulty H/M/L) -> analyse approaches -> sensitivity points, trade-off points, risks, non-risks.
- Skill impact: (a) "Documentation roadmap" = the routing table. (b) "Keep it current but not too current" = matklad's "only stable facts" rule. (c) Fine-tune mode's audit report can use ATAM vocabulary: risks, non-risks, sensitivity/trade-off points. (d) Test guidance per boundary can state 1-3 quality scenarios in a compressed one-line form: "When <stimulus> in <env>, <artifact> <response> within <measure>".

### 1.6 TOGAF (briefly) **[bg]**
- ADM phases, four architecture domains (business, data, application, technology), building blocks (architecture building blocks vs solution building blocks), viewpoints/views, architecture repository, architecture principles (name, statement, rationale, implications).
- Skill impact: low for a repo-level doc. Borrow only the principle format (statement / rationale / implications) for the style line and invariants. https://www.opengroup.org/togaf

### 1.7 AWS
- Well-Architected review process: lightweight (hours not days), blame-free, a conversation not an audit; continuous self-review by the building team; repeat at milestones and compare. https://docs.aws.amazon.com/wellarchitected/latest/framework/the-review-process.html , https://docs.aws.amazon.com/wellarchitected/latest/userguide/people-and-culture.html
- Six pillars (operational excellence, security, reliability, performance efficiency, cost optimization, sustainability) **[bg]**. Generative AI Lens (Apr 2025, updated Nov 2025) applies the six pillars over the GenAI lifecycle; a separate Agentic AI Lens (docs dated Jun 2026) also organised around the six pillars. https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/generative-ai-lens.html , https://docs.aws.amazon.com/wellarchitected/latest/agentic-ai-lens/agentic-ai-lens.md
- Prescriptive Guidance ADR process: Proposed -> Accepted / Rejected (with reason) -> Superseded; accepted ADRs are immutable; minimum fields context, decision, consequences; scope = structure, NFRs, dependencies (coupling), interfaces, construction techniques; reviewers cite the ADR when a code change violates it. https://docs.aws.amazon.com/prescriptive-guidance/latest/architectural-decision-records/adr-process.html
- Prescriptive Guidance hexagonal + DDD: hexagonal architecture is the technical enabler inside one bounded context; domain first, TDD-friendly; commands and handlers to apply SRP/OCP. https://docs.aws.amazon.com/prescriptive-guidance/latest/hexagonal-architectures/introduction.html
- Skill impact: reviewer guidance = "cite the ADR or the invariant that a change breaks". Fine-tune mode framed as a WA-style blame-free review: hours not days, produce an improvement list, not a score.

### 1.8 Google Cloud
- Architecture Framework: five pillars (operational excellence, security/privacy/compliance, reliability, cost optimization, performance optimization) plus a system-design pillar **[bg]**; AI/ML perspective maps onto the pillars. https://docs.cloud.google.com/architecture/framework/perspectives/ai-ml
- ADR guidance: write one when there is no existing basis for a decision or when choosing between options; include authors, context, functional and non-functional requirements, affected critical user journeys, options, decision and reasons, timestamp and history; store as markdown next to the code. https://docs.cloud.google.com/architecture/architecture-decision-records
- Skill impact: ADR template field "affected CUJs" is a good hook to link decisions to boundaries.

### 1.9 Azure
- Well-Architected: five pillars (reliability, security, cost optimization, operational excellence, performance efficiency); per-workload prioritisation of pillars; review questionnaire; maturity model. https://learn.microsoft.com/en-us/azure/well-architected/what-is-well-architected-framework
- ADR: append-only log; never edit accepted records, supersede and link; fields problem/context, options, outcome with trade-offs, **confidence level**, status; start at workload onset, reconstruct retroactively for brownfield; keep records pithy, not design guides. https://learn.microsoft.com/en-us/azure/well-architected/architect-role/architecture-decision-record
- Architecture styles: "an architecture style places constraints on the design, including the set of elements and the allowed relationships"; table of style -> dependency management -> domain type; "focus on why you select a style, not how"; "sometimes better to relax a constraint than chase purity"; choose per subdomain/bounded context. https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/
- Skill impact: this is the best authority for the style line: a style is a named set of constraints on elements and relationships. The template should state the style as its constraints, plus any deliberately relaxed constraint. Brownfield retroactive ADRs = fine-tune mode output.

### 1.10 matklad, ARCHITECTURE.md (2021), the de facto source for the filename
- For ~10k-200k LOC projects; keep it short; only stable facts; revisit a couple of times a year, not per change; bird's-eye problem overview; codemap answering "where is the thing that does X" and "what does this thing do"; **name files/modules/types but don't link them** (links rot, use symbol search); call out invariants, especially absences ("X does not depend on Y"); mark layer and system boundaries; cross-cutting concerns after the codemap. https://matklad.github.io/2021/02/06/ARCHITECTURE.md.html
- Skill impact: the root file structure should follow matklad: overview -> codemap/boundaries -> invariants -> cross-cutting. Absence-invariants are the plain-text form of dependency rules.

---

## 2. Agentic vendor and course guidance

### 2.1 Anthropic
- **Claude Code best practices** (current docs): keep CLAUDE.md short; hold only what Claude can't work out from code: how to confirm work (exact commands), places where code is misleading (legacy pattern not to copy, a dir that looks unused), decisions not in the repo, anything corrected twice. Hard rules belong in hooks/deny rules, not emphasis. "Stop doing" table explicitly lists **"Describe your architecture and file layout in CLAUDE.md — Claude reads the repo itself. Only write down what isn't in there."** Path-scoped rules (`.claude/rules/` with `paths:`) and skills for partial-scope content. https://code.claude.com/docs/en/best-practices
- **Memory docs**: target under 200 lines per CLAUDE.md; imports (`@path`, max depth 4) organise but don't reduce context cost; subdirectory CLAUDE.md files load on demand when Claude touches that dir; AGENTS.md read when no CLAUDE.md exists (or both, by setting); `/doctor prompt-audit` finds outdated, contradictory instructions and references to non-existent files. https://code.claude.com/docs/en/memory
- **Effective context engineering** (Sep 2025): right altitude (neither brittle if-else nor vague); smallest set of high-signal tokens; start minimal, add on observed failure; canonical examples over edge-case lists; hybrid loading (stable essentials upfront, just-in-time via paths/globs); lightweight identifiers (file paths) as handles; informative names and folder structure; context rot. https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- **Agent Skills progressive disclosure**: level 1 name+description always loaded; level 2 SKILL.md body when relevant; level 3+ linked files opened on need; keep mutually exclusive contexts in separate files; description quality decides triggering; build skills from observed failures. https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills
- **Building effective agents**: simplest thing first; show planning steps; prompt chaining with gates; routing; evaluator-optimizer when criteria are clear; human checkpoints and stop conditions. https://www.anthropic.com/engineering/building-effective-agents
- **Certification**: Claude Certified Architect – Foundations (CCA-F); domains per third-party guides: agentic architecture & orchestration 27%, Claude Code configuration & workflows 20% (CLAUDE.md hierarchy, path-specific rules, skills, commands, hooks, plan mode, CI), prompt engineering & structured output 20%, context management & reliability ~15%, tool design & MCP. [summary, not official] https://www.educative.io/blog/claude-certified-architect-certification-guide , https://dev.to/ajbuilds/cca-001-study-guide-how-to-pass-the-claude-certified-architect-exam-in-2026-h7p
- **Courses**: DeepLearning.AI x Anthropic "Claude Code: A Highly Agentic Coding Assistant" (Aug 2025); DeepLearning.AI x JetBrains "Spec-Driven Development with Coding Agents" (2026, agent-agnostic). https://www.deeplearning.ai/short-courses/claude-code-a-highly-agentic-coding-assistant , https://www.deeplearning.ai/short-courses/spec-driven-development-with-coding-agents/
- Canonical structure? No. Anthropic defines size budgets and loading mechanics, plus an example skeleton (Commands / Conventions / Gotchas), not a required schema.

### 2.2 OpenAI Codex / AGENTS.md
- Discovery: global `~/.codex` then each dir from repo root to cwd; at most one file per dir (`AGENTS.override.md` > `AGENTS.md` > fallback names); concatenated root->cwd, closer wins; `project_doc_max_bytes` default **32 KiB** total; recommended layering: global = personal agreements, root = setup and checks, nested = team/service rules; a `## Code Review Rules` section in the nearest AGENTS.md, formatting/lint left to CI. https://learn.chatgpt.com/docs/agent-configuration/agents-md
- agents.md standard: plain markdown, no required fields; suggested sections overview, build/test commands, code style, testing, security, PR/commit guidelines; nearest file wins; 60k+ repos; stewarded by the Agentic AI Foundation (Linux Foundation). https://agents.md/
- Skill impact: Codex reads AGENTS.md, not ARCHITECTURE.md. The skill must add a one-line pointer from AGENTS.md/CLAUDE.md to ARCHITECTURE.md (and in Claude Code, not an `@import`, since that loads it every session). The 32 KiB cap is a hard budget for root + nested files combined.

### 2.3 Google
- Gemini CLI: GEMINI.md hierarchy (global, project + ancestors, subdirectories), concatenated; `@file.md` imports; `/memory show|refresh|add`; filename configurable (can be set to AGENTS.md). https://geminicli.com/docs/cli/gemini-md/
- Agent whitepapers (Kaggle/Google 2024-2025) **[bg]**: define agent = model + tools + orchestration; not relevant to doc shape beyond "tools need clear descriptions".

### 2.4 GitHub Copilot / Microsoft
- `.github/copilot-instructions.md` (repo-wide), `.github/instructions/*.instructions.md` with `applyTo` globs and `excludeAgent: code-review|cloud-agent`; AGENTS.md nearest-wins, or a root CLAUDE.md/GEMINI.md; recommended content: summary, validated build/test/lint commands in order, key file locations, CI checks, "trust these instructions, search only if incomplete"; keep to ~2 pages, not task-specific. https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions
- GH-300 Copilot certification covers custom instructions vs prompt files; domain weights disputed across sources. https://learn.microsoft.com/credentials/certifications/resources/study-guides/gh-300
- Skill impact: `excludeAgent: code-review` shows vendors treat **reviewer guidance as a separate loadable unit**. Mirrors our "reviewer guidance" section per boundary.

### 2.5 AWS Kiro and Amazon Q
- Kiro steering: foundation files `product.md`, `tech.md`, `structure.md`; inclusion modes `always`, `fileMatch`, `manual`, `auto` (by description); `#[[file:path]]` references; AGENTS.md always included; best practice: one domain per file, clear names, explain reasoning, review like code. https://kiro.dev/docs/steering/
- Kiro specs: per feature `requirements.md` (user stories + EARS acceptance criteria "WHEN ... THE SYSTEM SHALL ..."), `design.md` (architecture, sequence diagrams), `tasks.md` (trackable tasks); phase-gated with human review; requirements-first or design-first. https://kiro.dev/docs/specs/
- Amazon Q Developer: `.amazonq/rules/*.md`, auto-included in project chat. https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/context-project-rules.html
- Skill impact: Kiro's product/tech/structure split is the closest vendor-canonical structure; ARCHITECTURE.md covers "structure" plus boundary rules. Kiro's four inclusion modes are the vocabulary for our routing: always (root), fileMatch (boundary docs via path), manual, auto (description-triggered).

### 2.6 Which define a canonical structure?
- **Kiro**: yes, closest (product/tech/structure + spec triplet). **spec-kit/OpenSpec**: yes for specs (see §4). **agents.md**: suggested sections, explicitly no schema. **Copilot**: recommended content list. **Anthropic, Codex, Gemini**: mechanics and budgets, no schema. **matklad/arc42/C4**: the only architecture-specific structures.

---

## 3. Practitioner findings (2025-2026)

### 3.1 Studies on context files
- **Gloaguen et al., "Evaluating AGENTS.md" (ETH Zurich, arXiv 2602.11988, ICLR 2026)**: LLM-generated context files: ~-0.5% (SWE-bench Lite) and -2% (their benchmark) success, not significant; +20-23% cost; +2.5-3.9 steps. Developer-written: +2.4% (n.s. alone, but significantly better than LLM-generated), up to +19% cost. **Codebase overviews did not reduce steps to reach the files the fix touched**. Agents do follow explicit tool instructions (e.g. `uv`). Removing the testing section cut cost. LLM-generated files helped (+2.7%) only when other docs were removed, i.e. they mostly duplicate existing docs. Recommendation: human-written, minimal, non-inferable content only. https://arxiv.org/html/2602.11988
- **Lulla et al., "On the Impact of AGENTS.md Files on the Efficiency of AI Coding Agents" (arXiv 2601.20404, ICSE JAWs 2026)**: with AGENTS.md, median runtime -28.6% and output tokens -16.6% at comparable completion (figures via summary). https://arxiv.org/abs/2601.20404
- **Galster et al., "Configuring Agentic AI Coding Tools" (arXiv 2602.14690)**: 2,923 repos; context files dominate and are often the only mechanism; CLAUDE.md 45.4%, AGENTS.md 40.6%; skills shallowly adopted (85.5% have no resources). https://arxiv.org/html/2602.14690v3
- **Polandra et al., "Role of Agentic Instruction Categories" (arXiv 2610.21421, Oct 2026)**: five categories (overview, function descriptions, implementation details, testing, reconstruction steps); effects vary by model and library; instruction count alone doesn't predict tokens. https://arxiv.org/abs/2610.21421
- Practitioner reading (InfoQ, HN, Reddit): value is in domain knowledge and rationale the model can't infer ("we use this weird pattern because of legacy constraint Y"); writing it forces tacit knowledge out, which helps humans too. https://infoq.com/news/2026/03/agents-context-file-value-review/

### 3.2 HumanLayer, "Writing a good CLAUDE.md" (Nov 2025)
- Under 300 lines, theirs under 60; frontier models follow ~150-200 instructions, the harness already uses ~50; WHY/WHAT/HOW; only universally applicable content (Claude Code wraps it in "may or may not be relevant"); progressive disclosure via an `agent_docs/` folder listed with one-line descriptions; pointers (`file:line`) over copied snippets; don't use the LLM as a linter; don't auto-generate with `/init`. https://www.humanlayer.dev/blog/writing-a-good-claude-md

### 3.3 Birgitta Böckeler / martinfowler.com
- "Context Engineering for Coding Agents" (Feb 2026): instructions vs guidance; who decides to load: LLM (skills, uncertain), human (commands), harness (hooks, deterministic); path-scoped rules keep root small; build context gradually, review periodically as models improve; "illusion of control", think in probabilities; no unit tests for context, evaluate through use. https://martinfowler.com/articles/exploring-gen-ai/context-engineering-coding-agents.html
- "Understanding SDD: Kiro, spec-kit, Tessl": spec-first vs spec-anchored vs spec-as-source; **memory bank** (steering, rules, architecture overview; applies to all sessions) vs **spec** (one change); critique: fixed workflows oversize small changes (a small bug became 4 user stories / 16 criteria), verbose repetitive markdown is tiring to review, agents still ignore or over-apply spec content. https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html

### 3.4 Addy Osmani
- "How to write a good spec for AI agents" (Jan 2026): just enough detail on structure, style, testing and boundaries; agent drafts full spec from a short brief; plan read-only; split big tasks. https://addyosmani.com/blog/good-spec/
- "Audit your agent files" (Aug 2026): run an audit ~monthly; keep under 200 lines; cut long examples, duplicates of README/manifests, one-off rules added after errors, generic advice, summaries of existing code, subtle design judgment; keep check commands, expensive ops, untouchables, generated files, unusual conventions; ask "is this rule's reason still true?"; move hard constraints to tests/hooks; ablation: snapshot, remove, run a real task without, keep or restore. https://addyosmani.com/blog/audit-your-agent-files/

### 3.5 Simon Willison
- No dedicated 2026 post on AGENTS.md found; his 2025 take that skills may matter more than MCP rests on token economics (only metadata loaded). [summary] https://simonwillison.net/tags/coding-agents/

### 3.6 Reddit / HN / blogs (mostly second-hand)
- Recurring story: root file grows to 800+ lines, agent quality drops; fix = move to folders/docs, root becomes a map. Rough targets: root 50-150 lines, nested 30-80. Placement test: needed on most tasks -> root; needed for most files in a dir -> nested; workflow -> skill. [summary] https://engineered.at/articles/stop-bloating-your-claude-md-progressive-disclosure-for-ai-coding-tools , https://dev.to/demandt/a-two-layer-documentation-pattern-for-ai-coding-agents-4k32
- Architecture drift: agents optimise for the task in front of them; soft prose is ignored, hard constraints hold; legacy needs a baseline (ArchUnit FreezingArchRule). [summary] https://virtuslab.github.io/visdom-testing/reference/layers/architecture-testing/ , https://dev.to/vibecodiq/architecture-drift-in-ai-generated-codebases-how-clean-layers-dissolve-one-prompt-at-a-time-58ih
- HN split on the ETH study: one camp says the value is in unmeasured dimensions (domain knowledge, mature closed-source repos). https://dev.to/umesh_malik/agentsmd-files-dont-work-the-way-you-think-a-138-repo-study-proves-it-2k1g

### 3.7 Fitness functions / architecture tests (link-only per user constraint)
- ArchUnit / ArchUnitNET / NetArchTest (.NET), import-linter (Python), dependency-cruiser / eslint-plugin-boundaries (JS/TS), go-cleanarch. These turn "X must not depend on Y" into failing tests. [summary] Sources above.
- Skill use: detect if the repo already has one and link it next to the rule ("enforced by `ArchitectureTests.cs`"). Never set one up. Phrase each dependency rule so it *could* be one (source, forbidden target, exception).

---

## 4. Workflows and spec-driven modelling

### 4.1 Documenting research / review / commit-PR / labelling / post-mortem flows for agents
| Source | What they recommend | Init | Fine-tune |
|---|---|---|---|
| Anthropic best practices | Repeatable procedures go in skills (lazy-loaded), not CLAUDE.md; enforce must-happen steps with hooks; fresh-context reviewer session | Route each workflow to its own doc/skill; root gets one line per workflow | Flag workflow prose living in root; flag "always/never" lines that should be hooks (report only, don't install) |
| Codex | `## Code Review Rules` in nearest AGENTS.md; formatting to CI | Reviewer guidance per boundary near the code | Check review rules sit with their boundary |
| Copilot | `excludeAgent: code-review` splits review instructions from coding instructions | Separate "reviewer guidance" block per boundary | Same |
| agents.md | Commit/PR guidelines are a standard section | Workflow docs: commit/PR conventions | Detect divergence from git log |
| Kiro | Phase-gated requirements -> design -> tasks with human review | Offer workflow doc with gates | — |
| spec-kit | constitution -> specify -> plan -> tasks -> implement; constitution = always-on principles https://github.com/github/spec-kit | Constitution ≈ ARCHITECTURE.md invariants: don't duplicate, link | Detect a constitution and reconcile, not overwrite |
| OpenSpec | `openspec/specs/` (live truth) + `openspec/changes/<name>/` (proposal, delta specs, design, tasks) -> archive merges deltas; SHALL requirements with WHEN/THEN scenarios; brownfield-first https://github.com/Fission-AI/OpenSpec | If chosen, link specs folder per boundary | Archive step = the moment to re-check ARCHITECTURE.md |
| BMAD | Architect agent produces architecture.md, sharded by H2 into `docs/architecture/`; brownfield `document-project` first; dev agent always loads coding-standards, tech-stack, source-tree **[summary + bg]** https://app.unpkg.com/bmad-method@4.35.0/files/bmad-core/tasks/shard-doc.md | Sharding-by-boundary = our per-boundary docs | — |
| Reddit/HN | SDD overhead on small changes; reviewers tire of verbose specs (Böckeler) | Make spec-driven opt-in per change size | Flag specs that restate ARCHITECTURE.md |

### 4.2 Blameless post-mortems and the feedback loop
- Google SRE: triggers defined beforehand (user-visible downtime over threshold, data loss, on-call intervention/rollback, long resolution, monitoring failure); blameless = assume good intent, fix systems not people; required: impact, mitigation, root causes, follow-up actions; senior review; "an unreviewed postmortem might as well never have existed"; shared repository. https://sre.google/sre-book/postmortem-culture/
- Atlassian: blameless postmortems for sev 2+; fields filled before the meeting; timeline, proximate vs root cause, five whys, impact, lessons, actions with owners. [summary] https://www.atlassian.com/incident-management/handbook/postmortems , https://www.atlassian.com/incident-management/postmortem/blameless
- Feedback into architecture docs: a post-mortem action that changes a structural rule becomes an ADR (or supersedes one, per AWS/Azure immutability); a newly discovered trap becomes one "known trap" line in the affected boundary doc; a missing test becomes test guidance for that boundary.
- Skill impact: Init: route "post-mortems: `docs/postmortems/`, template link" and state the feedback rule in one line ("structural fix -> ADR; trap -> boundary doc"). Fine-tune: scan post-mortems newer than the last audit for actions that never reached an ADR or boundary doc.

### 4.3 Label taxonomies for agent-driven kanban
- Common minimal state vocabulary: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix` (Repo A's `docs/agents/triage-labels.md` already uses a five-role set). Labels as workflow state ("LabelOps"); state labels map to board columns; periodic audits to fight label sprawl; real write boundary = permissions, not labels. https://github.github.com/gh-aw/patterns/label-ops/ , https://github.github.com/gh-aw/gallery/ai-issue-triage/ , https://bradygaster.github.io/squad/docs/concepts/github-workflow
- Useful second axis for this skill: an `area:<boundary>` label per boundary in the ARCHITECTURE.md table, so an issue's label routes the agent to the right boundary doc.
- Skill impact: Init: propose state labels + `area:` labels derived from the boundary table; write to the workflow doc. Fine-tune: check `area:` labels still match the table.

### 4.4 Text modelling formats agents read and write reliably
- No head-to-head study of Mermaid vs PlantUML vs Structurizr DSL found. Evidence: MermaidSeqBench (NeurIPS 2025 workshop) shows real gaps in Mermaid sequence diagram generation; R2ABench (PlantUML references) finds models produce syntactically valid architecture diagrams but get **relationships** wrong; LLM UML class diagrams from requirements are structurally coherent. https://arxiv.org/html/2511.14967v1 , https://arxiv.org/html/2604.06683v1
- Practical ranking for this skill **[bg + inference]**: Mermaid flowchart renders natively on GitHub/GitLab and in most IDE previews, so humans see it without tooling; agents read it as plain edges. PlantUML and Structurizr DSL need a renderer, so they fail the "markdown only, no tooling" constraint for the root, but are fine as an existing spec source the skill links to. Plain text edge lists (`A -> B: reason`) are the most robust for agents.
- Rules: keep root diagram ≤ ~15 nodes; node ids = boundary names from the table; label every edge with intent (C4); duplicate the allowed-dependency facts in the table (the table is the source of truth, the diagram is a picture of it), because relationship accuracy is the known LLM weakness.
- Init: ask which format the team already uses; default Mermaid; if C4/Structurizr exists, link it and draw only a Mermaid container view. Fine-tune: check every diagram node is a table row and vice versa; every edge is an allowed dependency.

---

## 5. Consensus rules

1. **Root file is a map, not an atlas** (matklad, HumanLayer, Anthropic, Reddit). Root/always-loaded budget: Anthropic <200 lines per file; HumanLayer <300, ideally <60; Copilot ~2 pages; Codex 32 KiB total.
2. **Only write what the agent can't infer** (Anthropic, ETH study, Osmani, InfoQ): rationale, invariants, absences, misleading code, decisions, check commands. Overviews and file layouts alone don't speed agents up.
3. **Progressive disclosure / routing** (Anthropic skills, HumanLayer agent_docs, Kiro inclusion modes, Copilot applyTo, nested AGENTS.md): per-boundary docs loaded only when the task touches them; root lists them with one-line "when to read".
4. **Name, don't paste**: symbol names and paths over copied code (matklad says don't even link; Anthropic says paths are the handle). Compromise: plain backticked paths, no markdown links needed, no `@imports` in the always-loaded file.
5. **Stable facts only; revisit on a cadence** (matklad: couple of times a year; Osmani: monthly audit; Anthropic: periodic prompt audit; AWS WA: at milestones).
6. **Hard rules need enforcement outside prose** (Anthropic, Osmani, practitioners). Within our markdown-only constraint: state rules in enforceable form and link existing enforcement.
7. **Decisions are immutable, superseded, linked** (AWS, Azure, Google). ADR minimum: context, options, decision, consequences, status; Azure adds confidence.
8. **Human-written beats generated** (ETH study, HumanLayer, Böckeler): the skill must propose and get confirmation, not dump a generated file.
9. **Style = constraints on elements and relationships** (Azure, iSAQB). State the style as its rules, not as a tutorial.
10. **Reviews are blameless conversations, not audits/scores** (AWS WA, Google SRE).

## 6. Contested points

- **Do architecture overviews help agents at all?** ETH: no measurable step reduction; Anthropic best practices: drop architecture/file layout from CLAUDE.md. Counter: Lulla et al. found runtime/token savings; practitioners value rationale and domain knowledge; humans need the overview. Resolution for the skill: keep the overview tiny (primer ≤ 5 lines), put weight on non-inferable content (invariants, boundary rules, traps), and keep ARCHITECTURE.md *out* of the always-loaded file (pointer only).
- **Link vs name**: matklad says no links (rot); Anthropic/Kiro use path references as load handles. Use backticked paths; fine-tune mode verifies they exist.
- **Length numbers**: 60 vs 150 vs 200 vs 300 lines. Pick a budget per file type (see §8), not one number.
- **Spec-driven development**: vendors (Kiro, spec-kit, OpenSpec) push it; Böckeler finds it oversized for small changes and tiring to review. Make it opt-in and sized.
- **Generated starting point**: Anthropic says `/init` then delete; HumanLayer says never auto-generate. The skill's propose-confirm loop is the middle path.
- **Which file is the entry point**: AGENTS.md/CLAUDE.md are what tools load; ARCHITECTURE.md is what humans look for. Must be connected by one pointer line.
- **Emphasis words** (MUST/IMPORTANT): Anthropic now says plain wording, emphasis causes over-application.

## 7. Anti-patterns

- Root file > 200 lines, or architecture tutorial text (what is hexagonal) instead of this repo's rules.
- `@import` of ARCHITECTURE.md from CLAUDE.md (loads everything every session).
- Restating the README, package manifest, folder tree, or framework docs.
- Copied code snippets; long examples; generic advice ("write clean code").
- Rules added after one incident and never re-checked; contradictory rules across root/nested files.
- Diagram and table disagreeing; unlabeled or "uses" edges; diagrams > ~15 nodes in root.
- Dependency rules phrased vaguely ("keep layers clean") instead of source -> forbidden target -> exception.
- Editing accepted ADRs in place.
- Full SDD ceremony for small changes; spec files that restate ARCHITECTURE.md.
- Label sprawl; labels with no documented meaning.
- One-shot generated ARCHITECTURE.md with no human confirmation.
- Blame language in post-mortems; post-mortem actions that never reach an ADR or boundary doc.

---

## 8. Implications for `pruner`

### 8.1 Vocabulary to adopt (recognisable, no bloat)
- Section words: **Quality goals** (arc42 §1/§10, iSAQB), **Context** (arc42 §3, C4), **Building blocks** or **Boundaries** (arc42 §5; use "boundary" in the table, mention "building block" once), **Invariants** (matklad), **Cross-cutting concepts** (arc42 §8), **Decisions** -> ADR folder (arc42 §9), **Risks and technical debt** (arc42 §11), **Glossary** -> link.
- Diagram: "C4 container view" in the diagram title.
- Quality scenarios in one-line six-part form; ATAM words (risk, trade-off, sensitivity point) only in the audit report.
- Optional footer: `arc42 coverage: 1,3,4,5,8,9,11` so certified architects see the mapping without reading extra sections.

### 8.2 Doc shape and budgets (markdown only)
- `AGENTS.md`/`CLAUDE.md`: one pointer line: "Architecture and where to read for a task: `ARCHITECTURE.md`". No import.
- `ARCHITECTURE.md` (root): target ≤ 150 lines, hard cap 200. Order: primer (≤5 lines: problem, users, quality goals ranked) -> style line (style name + its 3-6 constraints + any relaxed constraint) -> Mermaid C4 container view (≤15 nodes) -> boundaries table -> invariants (absences) -> routing table ("working on X: read A, B; skip C") -> cross-cutting concepts (one line each, link) -> test guidance summary -> reviewer guidance summary -> workflows routing (research, review, commit/PR, labels, post-mortems) -> decisions/glossary links.
- Boundaries table columns: Boundary | Responsibility (one line) | Location (paths/globs) | May depend on | Must not depend on | Doc.
- Per-boundary doc (`docs/architecture/<boundary>.md`, ≤ 80 lines): purpose, public surface (names, not code), allowed deps with exceptions, invariants, known traps, test guidance (which test kind, where, 1-3 quality scenarios), reviewer checklist (3-7 items, each citing an invariant/ADR), links to existing enforcement if any.
- Keep total always-loaded + typically-routed content within Codex's 32 KiB.

### 8.3 Minimal per-style knowledge the skill must carry (tailor, don't tutor)
For each style the skill holds a compact card: constraints, dependency rule, typical invariants, test focus, review checks. The skill writes only the tailored constraints into ARCHITECTURE.md, mapped to real paths.
- **Layered / N-tier** (Azure): layers call only downward; presentation -> application/business -> data. Invariants: no UI/framework types below presentation; no data-access from presentation. Tests: unit for business, integration for data. Review: new cross-layer calls, skipped layers.
- **Clean / Onion** **[bg]**: rings entities -> use cases -> interface adapters -> frameworks/drivers; dependency rule: source dependencies point inward only; inner rings know no outer names; data crossing boundaries as simple DTOs. Tests: use cases with fakes, no framework; adapters by integration. Review: inner-ring imports of outer packages, framework annotations in domain.
- **Hexagonal / ports and adapters** (AWS PG): domain core + ports (driving/inbound, driven/outbound interfaces owned by the core) + adapters; dependencies point to the core; one hexagon per bounded context. Tests: core via ports with in-memory adapters; adapter contract tests. Review: adapter logic leaking into core, core depending on adapter types, ports shaped like the vendor API.
- **DDD tactical/strategic** (AWS PG, Evans **[bg]**): bounded contexts with ubiquitous language (GLOSSARY.md); context map relationships (customer/supplier, ACL, shared kernel, published language); aggregates as consistency boundaries, reference other aggregates by id, one aggregate per transaction, invariants enforced inside the aggregate root; domain events across contexts. Tests: aggregate invariants as unit tests; cross-context via contracts/events. Review: term drift vs glossary, cross-aggregate transactions, reaching into another context's internals.
- **Modular monolith / vertical slices** **[bg]**: modules own data; talk via public API or events; no shared tables. Review: cross-module internal imports, shared DB access.
- **Microservices / event-driven** (Azure): service owns data, no shared DB, independent deploy; producers don't know consumers; idempotent consumers, ordering and eventual consistency stated. Tests: contract tests, idempotency. Review: synchronous chains, shared schemas.
- Tailoring flow: detect style signals from paths/namespaces/project refs -> propose a style + constraint list mapped to actual folders -> user confirms or relaxes constraints (Azure: relaxing is legitimate, record why as an ADR) -> write rules with real paths.

### 8.4 Initial-setup mode (interactive: research -> propose -> choose -> loop)
1. **Research (read-only)**: read README, manifests, solution/project refs, folder tree, existing AGENTS/CLAUDE/GEMINI/copilot/Kiro/spec-kit/OpenSpec files, ADRs, glossary, post-mortems, label set, existing arch tests. Greenfield: ask for primer + quality goals instead.
2. **Propose primer + top quality goals** (arc42 §1). Ask user to rank 3-5 quality goals. One question at a time with a recommended pick.
3. **Propose style** as constraints mapped to real paths (§8.3). User picks style and which constraints to relax.
4. **Propose boundary table** (from code structure, not invented); user merges/renames; each name becomes an `area:` label candidate and a diagram node.
5. **Propose invariants**: dependency rules as "source must not depend on target, except ...". Mark which are already enforced (link test file) vs doc-only.
6. **Draw Mermaid C4 container view** from the table; run the C4 notation checklist by reading.
7. **Routing table**: for each common task type, read/skip list. Ask which tasks agents actually do here.
8. **Test + reviewer guidance per boundary**: test kind, location, command; 3-7 review checks citing invariants/ADRs.
9. **Workflows routing**: research, review, commit/PR, labels, post-mortems; link existing docs, offer a short doc for missing ones; spec-driven opt-in (choose: none / Kiro-like triplet / spec-kit / OpenSpec / plain text) and modelling format (Mermaid default; PlantUML/Structurizr linked if present).
10. **Write** root + boundary docs, add the pointer line to AGENTS.md/CLAUDE.md, report line counts vs budget. Offer retroactive ADRs for decisions surfaced during the interview (Azure brownfield advice).
- Gates (Building effective agents): show the proposal before writing; stop after N rounds; never auto-generate the full doc without confirmation (ETH/HumanLayer).

### 8.5 Fine-tune mode (audit -> report -> user picks -> apply)
Framed as a blame-free WA-style review / iSAQB ADOC doc review: findings, not scores.
1. **Budget check**: line counts per file vs targets; flag always-loaded content that agents can read from code (Anthropic, Osmani).
2. **Drift checks (by reading, no tooling)**: every backticked path exists; every table row has a location that exists; new top-level folders/projects not in the table; diagram nodes == table rows; edges ⊆ allowed dependencies; sample imports/project references that violate a stated rule (report as risk; suggest ADR or code fix).
3. **Rule quality**: vague rules rewritten to source -> target -> exception; rules whose reason is no longer true (ask user); contradictions between root, nested AGENTS/CLAUDE files, rules dirs, spec constitution; MUST/IMPORTANT emphasis removed.
4. **Decision log**: ADRs edited in place; superseded links missing; decisions found in code/post-mortems without an ADR.
5. **Post-mortems since last audit**: actions that changed structure without an ADR; traps not yet in a boundary doc.
6. **Labels**: `area:` labels vs boundary table.
7. **Spec artefacts**: specs/constitutions restating ARCHITECTURE.md -> replace with link.
8. **Report** grouped as risks / non-risks / proposed edits; user chooses; apply only chosen edits; record audit date in the doc footer (enables "since last audit" next time). Suggested cadence line in the doc: re-run at milestones or roughly quarterly (matklad: twice a year; Osmani: monthly).

### 8.6 Wording rules for generated text
- Plain imperative, no emphasis caps; one fact per line; names in backticks; no code blocks except Mermaid; no tutorials of the style, only this repo's constraints; every "must not" has a reason or an ADR link; keep stable facts only.
