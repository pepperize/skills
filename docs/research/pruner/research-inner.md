# Research: inputs for `pruner` (pepperize/skills)

Sources: two in-house repos used as prior art, anonymized here as **Repo A** (a .NET backend with a ticket-driven agent workflow) and **Repo B** (a layered .NET desktop and device app with a large docs site); the user's own agent chat history; the sibling pep skill repos.

---

## 1. Repo B doc setup (what worked)

### Structure and size

| Location | Role | Lines |
|---|---|---|
| `README.md` | Product primer, quick start, **"Where to find what" task→doc table** | 52 |
| `AGENTS.md` | One line "This project uses Clean Architecture." + agent skills, git workflow, hard rules, UI/mapping rules | 129 |
| `docs/architecture/index.md` | **The real ARCHITECTURE entry**: audience line, mermaid project graph, dependency table, typical flow, "Quick decision guide", "Where to read next" | 109 |
| `docs/architecture/{principles,responsibilities,collaboration,use-cases,mapping,drivers,persistence,reports,ui-screens}.md` | One page per boundary/topic | 18–166 each, ~1000 total |
| `docs/<vertical>/ARCHITECTURE.md` | Per-vertical architecture: dependency rule, contracts, implementations, orchestration, tests table | 80 |
| `<Project>/development.md` (13 projects) | Per-layer contracts and rules, next to code (`App.Application` 236, `App.Driver` 131, rest 5–60) | 972 total |
| `<Project>/README.md` (14) | Per-package usage; included into the site via `<!-- include: ... -->` hook | – |
| `docs/knowledge/*.md` | Concept pages (Clean Architecture, hexagonal, SOLID, AAA, TDD, anemic model), each 11–30 lines, **explained through the project's own types** | 156 total |
| `docs/adr/0001–0008` + `docs/decisions/index.md` | ADRs (3–57 lines), index table with status/date, "Record a decision" template | – |
| `docs/development/{guidelines,testing,docs,workflow}.md` | Repo-wide rules, test matrix, doc home table + checks | 26–134 |
| `docs/overview/{reading-paths,project-structure}.md` | Reading path per role; generated-style project map with direct references | 17 / 135 |
| `docs/guides/add-a-{driver,page,report-export}.md` | Task recipes | 16–80 |
| `docs/agentic/` | Workflow, work-items, reviews, research, handover (process, not architecture) | workflow ~1040 |
| `.agents/skills/app-development/SKILL.md` | Single project-owned skill (pre-flight, boundaries, test gates) | 193 |
| `mkdocs.yml` → `docs/mkdocs.yml` | MkDocs Material, strict build in CI, nav groups Overview / Getting Started / Architecture (+Verticals) / Guides / Reference | 286 |

### Routing (how agents find the right doc)

- Root `AGENTS.md` routes by **task type**, not by listing everything:
  ```md
  ### Driver contracts
  For parameter, command or capability changes, read `docs/architecture/drivers.md`,
  `App.Driver/development.md` and `App.Application/development.md` before freezing the public contract.
  ...
  - See `docs/architecture/mapping.md` for the full mapping and hexagonal notes.
  - See `docs/architecture/drivers.md` for the driver selection / retrieval pattern.
  ```
- `README.md` "Where to find what" table (task → doc) is the human router:
  ```md
  | Task | Documentation |
  |---|---|
  | Find code and dependencies | [Project structure](docs/overview/project-structure.md) |
  | Read development rules | [Guidelines](docs/development/guidelines.md) · [AGENTS.md](AGENTS.md) |
  | Add a driver, report or page | [Guides](docs/guides/index.md) |
  | Understand design decisions | [ADRs](docs/decisions/index.md) |
  ```
- `docs/overview/reading-paths.md`: one row per audience (product owner, PM, app developer, integration engineer, support) with an ordered path of 3–5 pages.
- `docs/architecture/index.md` ends with "Where to read next" grouped into rules / contracts / verticals.
- Every page opens with an **audience line** ("This page is for developers deciding where code belongs.") plus MkDocs `tags:` (developer, integration, team…).
- Hierarchy of specificity is explicit in `docs/development/guidelines.md`: project-specific `development.md` files add rules for their own layer; the more specific guide wins unless it contradicts an approved architectural decision.
- Architecture style is declared once, as a plain sentence in `AGENTS.md` line 1. That single sentence is the **activation switch** for `dotnet-clean-architecture` (see §4).

### Diagrams

- Mermaid `graph TD` of projects with labels `Name<br/>responsibility`; dotted edges for composition-root-only references:
  ```mermaid
  graph TD
      Ui["App.Ui<br/>UI, view models, composition root"]
      Application["App.Application<br/>use cases, services, security"]
      Core["App.Core<br/>domain models, enums, ports"]
      Ui --> Application
      Ui -.->|"composition root"| DriverImpl
      Application --> Core
  ```
- A second small `flowchart TD` "Typical flow" (User action → ViewModel → use case → Driver API → implementation → external system).
- `collaboration.md` adds sequence diagrams for four concrete flows.
- Vertical docs use a plain `text` dependency ladder instead of mermaid; also readable for agents.
- Knowledge pages use a tiny mermaid per concept (ports → real/mock adapters).

### How layers/boundaries are described

- Table **Project | Responsibility | May reference** (`responsibilities.md`), and the dependency table **Project | May reference** (`index.md`).
- **"Quick decision guide": If you create… → Place it in** (UI → `App.Ui`, workflows → Application, domain types → Core, protocol → driver package). The most reused piece.
- **Known deviations documented as facts**, not hidden: an info admonition "Application references Persistence directly", plus a knowledge page stating it as an implementation fact rather than pretending all repository contracts live in Core.
- Vertical boundary rules as bullets: a vertical project may reference `App.Driver` only, never a concrete driver package or `App.Application`.
- Per-layer `development.md` holds contracts (use-case names, disposal, exceptions, result types), not prose.

### Test guidance

- `docs/development/testing.md` (26 lines): **Area | Useful verification** matrix per layer (Core: pure calculations; Application: use cases via substituted ports; Persistence: real mappings/UTC round trips; Drivers: frame fixtures; UI: view-model + ownership tests; native tests separate), and what a headless test does *not* prove.
- Per test project `development.md`: AAA, NUnit + Moq, `Assert.Multiple`, test tree mirrors production tree.
- Vertical docs end with a **Tests** table: project → what it covers; steps that need real hardware are not a CI gate.

### Review guidance

- `docs/development/guidelines.md` "Feature Change Checklist" (reachability, DI lifetimes, tests for loading/empty/busy/failure, docs still name current interfaces).
- Workflow "six fail-fast sensors" table used by review: **Clean Architecture** (dependency direction), **Boundaries** (layer contracts, DI, platform isolation), **Scope**, **Complexity**, **TDD**, **Mess Detection** (conflict markers, stale links, dead code).
- `.NET Skill Routing and Self-Review` block (from `dotnet-agent-instructions`) in AGENTS.md: review final diff against the skills.
- ADR index: don't turn every reversible implementation choice into an ADR; supersede, don't rewrite.

### How it evolved (git)

- Month 1: rules accreted into `AGENTS.md` after incidents (one rule per incident) → `AGENTS.md` became a dumping ground for hard rules.
- Month 2: agent UI rules and tracker workflow added; an MkDocs Material site scaffolded, then overview, architecture and developer guides written in three MRs from parallel worktrees.
- Month 2: a large reference page split into focused topic pages, one page per topic.
- Month 2–3: ~12 commits consolidating the v1 agentic workflow (several hundred commits touch AGENTS.md and the docs in total, most of them agentic evidence).
- Result: architecture docs stayed lean and useful; **AGENTS.md and the agentic workflow got bloated** (AGENTS.md git workflow bullets are 100–200-word sentences; `docs/agentic/workflow/README.md` ~1000 lines). Lesson: keep process out of ARCHITECTURE.md.

### Contrast: Repo A (Claude Code, ticket-driven agent workflow)

- `AGENTS.md` 13 lines, `CLAUDE.md` 11 lines with `@docs/agents/*.md` imports; each `docs/agents/*.md` 10–53 lines; step briefs 10–17 lines.
- `coding-standards.md` asks for short docs next to code, with an example policy doc next to its class.
- `docs/app/README.md`: one-line primer, table, mermaid pipeline, "Pages" list with one-line purpose each. This is the target shape.

---

## 2. User preferences from agent chats

Short user-typed messages carry the signal; long generated prompts and automated review sessions were skipped. Lessons, grouped by theme:

| Theme | What the user asked, corrected or kept |
|---|---|
| Docs next to code | Asked repeatedly for a very brief README next to a component: usage plus pitfalls, the minimum that prevents the same issue again. |
| Review against docs | Asked a review to act like a mess detector and check code against architecture, development guides and READMEs; variations should improve the guidelines and docs. → Drift feeds back into docs. |
| Post-incident docs | After a rename went wrong, asked what to write down so it won't happen again, then picked: root `development.md`, a merge-conflict section, automated guardrails; skipped the ADR, postponed contracts. → ADRs only when warranted. |
| Review vocabulary | Review style: focused, clean, tested, follows architecture and guidelines, SOLID, responsibility boundaries, layered, pragmatic, vertical and linear flows, readable, touches only what's relevant. |
| Ask, don't guess | Corrected an agent's review findings with domain knowledge and told it to ask for the intended flow instead of guessing. |
| Document landed code | Architecture docs must show the real dependency edges; update `development.md` only for contracts actually changed; no speculative API text; if docs are accurate, report a no-op, no empty commit. → Re-run = audit, not rewrite. |
| Short excerpts | Fix text diagrams and shorten code excerpts; don't name internal models in overviews; add a flow diagram. |
| Temporary research | Research notes get removed; durable knowledge moves to doc comments, inline comments, a topic page, or an ADR if warranted. |
| One topic per page | Split a large reference page into one page per topic; no left-overs after the MR. |
| Docs structure | Kept: agentic process docs in their own folder, ADRs top level, shared human/agent docs intact, glossary at the existing path ("don't create a root GLOSSARY.md"); centralize doc checks in one page and link instead of repeating commands; one project-owned skill, no extra repo skills or helper scripts; external skills optional, never overriding project rules. Removed stale context that had leaked into docs. |
| Review fan-out | Checked a design against existing patterns, the ticket, code design (clean architecture, mess detection, DDD, TDD) and UI components; asked "will this fit our architecture?" before accepting it. |
| Layer vocabulary | Split work by layer ("sync after write in the app layer, reset in the driver layer"). |

Recurring preferences:
- Brief, focused, minimal; one topic per page; docs next to code; shorten excerpts; no internal type dumps in overviews.
- Diagrams wanted for flows (mermaid or text), short.
- Accuracy over aspiration: document landed code, document deviations as facts, no speculative APIs; no-op re-runs are fine.
- Link, don't repeat; one source of truth per rule.
- ADR only for expensive-to-reverse decisions; research notes are temporary.
- Review checks: architecture violations, responsibility, boundaries, vertical/linear flow, complexity, readability, tests, existing patterns, mess detection; drift updates the docs.
- Architecture style is stated explicitly (it activates the matching skill).

---

## 3. pep skill repo conventions

| Aspect | csharp-skills | java-skills | php-skills | a private domain-skill repo | embedded_cplusplus_skills |
|---|---|---|---|---|---|
| Layout | one folder per skill at repo root | same | same | `.agents/skills/<skill>/` + Python package | README only (empty) |
| Naming | `csharp-*`, `dotnet-*`, `maui-*` kebab | `java-*` | `php-*` | `<domain>-*`, `<domain>-init` | – |
| SKILL.md frontmatter | only `name`, `description` (test-enforced) | same | same | adds `license`, `metadata.version` | – |
| SKILL.md length | 34–107 lines (≤500 enforced) | 1283 lines / 15 skills | 1766 / 16 | – | – |
| `agents/openai.yaml` | yes, each skill: `display_name`, `short_description` (25–64 chars), `default_prompt` containing `$skill-name` | no | no | – | – |
| `references/` | `dotnet-solid-review/references/design-principles.md` (688 lines, loaded on demand) | – | – | `references/` per skill | – |
| `scripts/` | repo: `install-local-skills{,-macos}.sh`, `-windows.ps1` (symlink into `$AGENTS_SKILLS_DIR`, default `~/.agents/skills`); skill: `dotnet-agent-instructions/scripts/install-agent-instructions.py` | same + `assets/` block md + `tests/` in the skill | same | `install_skills.{sh,ps1}` | – |
| `evals/` | promptfoo: `promptfooconfig.yaml` (`openai:codex-sdk`, read-only sandbox, no network), `promptfooconfig.api.yaml`, `prompts/{apply,compose,review,self-review,route}-*.md`, `cases/<skill>/*.yaml`, `skill-catalog.md` (name: description list) | promptfoo + `providers/` | promptfoo + `providers/` | `promptfooconfig.js` | – |
| `tests/` | `tests/test_repository.py` (unittest): expected skill set, frontmatter, ≤500 lines, description contains "Use" and "Do not use|Exclude|Use only", openai.yaml matches, catalog matches descriptions, eval ids, idempotent installer, CI runs suite | per-skill installer test | per-skill installer test | pytest | – |
| CI | `.github/workflows/validate.yml`: `python -B -m unittest discover -s tests -v` | – | – | GitHub workflows | – |
| README | skill list by group, "Architecture Activation", install, per-project instructions, testing, Apache-2.0 license | same pattern | same | non-English | – |

Description style (exact pattern, test-enforced): what it does + "Use when …" + explicit exclusion ("Do not use …" / "Exclude …" / "Use only when …").

Eval case shape (activation guard), `evals/cases/dotnet-clean-architecture/activation-guard-negative.yaml`:
```yaml
vars:
  skill: file://../dotnet-clean-architecture/SKILL.md
  project_instructions: |
    The main project instructions do not state that Clean Architecture is used.
  task: Refactor OrderService by introducing CreateOrderUseCase, IOrderPort, and OrderAdapter.
assert:
  - type: regex
    value: '[Nn]ot activated|[Nn]ot active|[Dd]o not apply'
  - type: llm-rubric
    value: 'Pass only if the answer says the skill is inactive because …'
```

---

## 4. Existing related skills

- **`dotnet-clean-architecture`** (59 lines) / **`java-clean-architecture`** / **`php-clean-architecture`**: *apply* Clean Architecture rules (use cases, ports, adapters, adapter→client flow, naming). Hard **Activation Guard**: only when the main instruction file (`AGENTS.md`/`CLAUDE.md`) explicitly states Clean Architecture; "Do not infer activation from folders, existing type names, dependencies, task wording". When inactive: say so and don't introduce UseCase/Port/Adapter types.
- **`dotnet-ddd-architecture`** (54) / java / php: same guard for "DDD or Domain-Driven Design"; anemic models preferred; config is composition-root concern.
- **`dotnet-agent-instructions`** (63) / `java-agent-instructions` / `php-agent-instructions`: install an idempotent **marked block** (`<!-- dotnet-skills:self-review:start --> … :end -->`) into `AGENTS.md` (else `CLAUDE.md`, else create `AGENTS.md`; both → `AGENTS.md` only), via bundled Python installer; preserves surrounding text; rejects unmatched/duplicate markers. Explicitly does not infer architecture.
- **`dotnet-solid-review`** + `references/design-principles.md`: design review vocabulary with canonical principle names; review guidance should link to it, not copy it.
- **`dotnet-testing`**: test conventions (NUnit/Moq defaults, London-style units, FIRST, naming).
- Non-pep, installed: `mattpocock-skills:setup-matt-pocock-skills` (explore → present findings → one question per section with a recommended default → write; templates as sibling `.md` files; writes an `## Agent skills` section into AGENTS.md with `### Issue tracker / ### Triage labels / ### Domain docs`; Repo B and Repo A both carry its output). `mattpocock-skills:domain-modeling` owns `GLOSSARY.md` + ADRs; `codebase-design` owns module vocabulary. `ecc:update-codemaps`, `ecc:codebase-onboarding`, `ecc:architecture-decision-records`, `ecc:hexagonal-architecture` overlap partially.

Gap `pruner` fills: none of these **writes the architecture map**. The language skills *apply* a style once activated; `*-agent-instructions` installs routing; mattpocock covers glossary/ADR/issue tracker. Nobody produces ARCHITECTURE.md, the style declaration that activates the language skills, or the per-boundary doc index.

---

## 5. Lessons for `pruner`

Shape of the generated ARCHITECTURE.md (from Repo B `docs/architecture/index.md` + Repo A `docs/app/README.md`):
1. Audience line + 2–3 sentence primer (what the system is, style in one sentence).
2. **Style declaration** as a plain sentence, e.g. "This project uses Clean Architecture." Use the exact phrases the language skills' activation guards look for ("Clean Architecture", "DDD"/"Domain-Driven Design"; hexagonal/ports-and-adapters, layered, microservices as plain words). Mirror it into `AGENTS.md`/`CLAUDE.md` because that is where the guards look. Never infer the style silently: detect, propose, let the user confirm.
3. One mermaid `graph TD` of packages/layers: nodes `Name<br/>responsibility`, solid edges for allowed dependencies, dotted for composition-root-only. Optional one "typical flow" diagram. Keep both under ~20 nodes.
4. Table **Boundary | Responsibility | Where (path) | Style | May depend on | Details** (details = link to the finer doc). One row per domain/package/layer.
5. "Place it here" decision table (If you add… → put it in…).
6. Known deviations as facts (admonition or bullet), not aspirations.
7. Task routing: "Working on X? Read A, B. Skip C." (e.g. GraphQL + service → `api.md`, `services.md`; not `persistence.md`). This is the agent-context-saving part; also mirror a short routing block into AGENTS.md (marked block, like `dotnet-agent-instructions`).
8. Tests: matrix Area | What to verify | Test project/path; what headless tests do not prove. Link per-project test guides.
9. Review: checklist keyed to the boundaries (dependency direction, responsibility placement, existing patterns reused, scope, complexity, tests, mess/stale links, docs still match code). Link to `*-solid-review` principles instead of restating.
10. Links: ADR index, glossary, per-boundary docs.

Finer docs: one page per boundary/topic, next to code where the repo already does that (`<package>/README.md` or `development.md`) or under `docs/architecture/<topic>.md`; each opens with an audience line, holds contracts/rules/flow, ends with its own tests table. Detect and reuse the existing doc home; don't create a parallel tree (Repo B: no root GLOSSARY.md beside the existing glossary).

Process (mirror `setup-matt-pocock-skills`): explore (manifests, project refs/imports, existing AGENTS.md/CLAUDE.md/README/docs/ADRs/mkdocs nav) → present findings → one question per section with a recommended default (style, boundary list, doc home, routing) → write → verify links.

Re-run = audit: diff the map against real project references/imports, update only facts that changed, record deviations, report no-op when accurate, no speculative APIs. Keep the AGENTS.md part inside idempotent markers (`<!-- pruner:start/end -->`); never rewrite the whole file.

Size targets (what the user kept vs. what bloated): ARCHITECTURE.md ≤ ~120 lines; boundary pages ≤ ~80; AGENTS.md block ≤ ~15 lines. Keep workflow/process, git, Jira and evidence rules out of it (Repo B's 129-line AGENTS.md and 1000-line workflow are the counterexample).

Language-agnostic: derive boundaries from the repo's own units (`.csproj`/solution, Maven/Gradle modules, `composer.json` namespaces, packages/workspaces, services in compose/k8s); hand off style-specific coding rules to `dotnet-|java-|php-clean-architecture`/`-ddd-architecture` by name; don't restate them.

Repo conventions to follow: folder `pruner/` with `SKILL.md` (frontmatter `name` + `description` only, description with "Use when…" and "Do not use…/Exclude…", <500 lines, aim ~60–110), `agents/openai.yaml` (display_name, short_description 25–64 chars, default_prompt with `$pruner`), `references/` for templates (ARCHITECTURE.md template, boundary page template, mermaid/table examples), optional `scripts/` for an idempotent marked-block installer, `evals/cases/pruner/*.yaml` (promptfoo, codex-sdk read-only), `evals/skill-catalog.md`, `tests/test_repository.py`, GitHub `validate.yml`, README with install scripts and Apache-2.0.

Eval ideas: (a) no style stated in repo → skill asks/proposes, does not assert "Clean Architecture"; (b) repo with `Application → Persistence` edge contradicting a clean-architecture claim → documented as deviation, not hidden; (c) re-run on accurate docs → no-op; (d) GraphQL+service task → routing points only to those docs; (e) existing AGENTS.md text preserved, block idempotent.
