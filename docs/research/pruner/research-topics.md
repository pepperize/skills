# pruner: topic catalog

Input: `decisions.md` (binding), `research-inner.md`, `research-github.md`. `research-web.md` did not exist yet when this was written; reconcile once it lands. Outside URLs below come from established references and were not re-fetched in this pass; check them before quoting.

## 0. Reading this document

- **Preset layout** (decided, §5): root `ARCHITECTURE.md` = small overview (primer, style line, diagram, boundaries table, routing). `docs/architecture/index.md` = catalog of every topic and boundary page, one "link: summary, read when" line each. Topics tiered `R` below that aren't overview content (quality goals, constraints, rules, placement, cross-cutting, testing, review, deviations) land on **topic pages** listed in the index and keep a one-line gist or a routing row in ARCHITECTURE.md. §5 has the exact topic → file map; it overrides the per-topic tier where they differ.
- **Every page** carries agent frontmatter and a human role line (template in §5). Each topic's question, preset and alternatives are in §10.
- **Tier**: `R` root (always loaded via ARCHITECTURE.md or its topic page, a few lines) · `B` boundary page (loaded on demand) · `W` workflow pointer (ARCHITECTURE.md links out; another doc owns it) · `O` optional (only when the project has it). Mixed tiers are written as `R+B` (gist in root, details on a page).
- **Ask** lines use the form `question → how the recommendation is formed`. The skill asks one topic at a time and leads with its recommendation (the mattpocock `setup-*` and superpowers `brainstorming` pattern). It never asks anything the repo already answers.
- **Budget** is lines of markdown, tables included. `ARCHITECTURE.md` ≤80 lines (hard cap 120); `docs/architecture/index.md` ≤40 lines; the AGENTS.md block ≤13 lines. Reference points: Claude Code memory guidance targets <200 lines per CLAUDE.md (Claude Code memory guidance targets <200 lines per CLAUDE.md, https://code.claude.com/docs/en/memory; Codex stops the AGENTS.md chain at 32 KiB, see research-github §3).
- **Stable IDs**: boundaries (`B-ordering`), invariants (`AD-3`) and deviations (`DV-2`) get IDs so a fine-tune run can match old content to new findings. This adapts BMAD's `AD-n` and birdview's stable module IDs.

## 1. Grounding: frameworks to catalog

| Framework | What it contributes | Catalog topics it maps to |
|---|---|---|
| arc42, 12 sections (https://arc42.org/overview, https://docs.arc42.org) | 1 intro & goals, 2 constraints, 3 context & scope, 4 solution strategy, 5 building blocks, 6 runtime, 7 deployment, 8 cross-cutting concepts, 9 decisions, 10 quality, 11 risks & debt, 12 glossary | T1–T5, T7, T12–T21, T23, T25 |
| C4 (https://c4model.com) | Levels: context, container, component, code. Notation-independent | T1 (context), T5 (container), boundary pages (component). Never the code level: it goes stale. |
| ISO/IEC/IEEE 42010 (https://www.iso.org/standard/74393.html) | Stakeholders → concerns → viewpoints → views, plus correspondences and rationale | T26 (reading paths per stakeholder), T25 (rationale = ADRs), T6 (correspondence = dependency rules) |
| SEI Views & Beyond, ATAM, quality attribute scenarios (Bass/Clements/Kazman, *Software Architecture in Practice*, https://www.sei.cmu.edu/library/software-architecture-in-practice-fourth-edition/) | Module, component-and-connector and allocation views; scenarios (source, stimulus, environment, artifact, response, measure); utility tree; sensitivity points and risks | Module view = T5; C&C view = T13; allocation = T20, T8, T29; scenarios = T2; ATAM risks = T23 |
| iSAQB CPSA-F curriculum (https://www.isaqb.org/certifications/cpsa-certifications/cpsa-foundation-level/, https://github.com/isaqb-org/curriculum-foundation) | Requirements and constraints, design principles (coupling, cohesion, information hiding, separation of concerns), patterns, cross-cutting concepts, documentation, qualitative evaluation | T2, T3, T4, T6, T17–T21, T24 |
| ISO/IEC 25010 quality model (https://iso25000.com/index.php/en/iso-25000-standards/iso-25010) | Characteristics: functional suitability, performance efficiency, compatibility, usability, reliability, security, maintainability, portability (2023 edition adds safety) | T2 vocabulary |
| AWS Well-Architected, 6 pillars (https://docs.aws.amazon.com/wellarchitected/latest/framework/the-pillars-of-the-framework.html) | Operational excellence, security, reliability, performance efficiency, cost optimization, sustainability | T2 menu; T17–T21; T20 |
| Azure Well-Architected, 5 pillars (https://learn.microsoft.com/azure/well-architected/pillars) | Reliability, security, cost optimization, operational excellence, performance efficiency | same |
| Google Cloud Well-Architected Framework (https://cloud.google.com/architecture/framework) | Same pillar family plus system design guidance; ADR guidance (https://cloud.google.com/architecture/architecture-decision-records) | same; T25 |
| ADR practice: Nygard (https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions), MADR (https://adr.github.io/madr/), AWS Prescriptive Guidance (https://docs.aws.amazon.com/prescriptive-guidance/latest/architectural-decision-records/welcome.html) | Format, lifecycle, supersede instead of rewrite | T25 |
| matklad ARCHITECTURE.md (https://matklad.github.io/2021/02/06/ARCHITECTURE.md.html) | Bird's-eye view, codemap, invariants (especially absences), boundaries, cross-cutting; name symbols, don't link code | Root shape |
| Agent routing (https://agents.md, Claude memory docs, Codex AGENTS.md docs; research-github §3) | Nearest file wins; Codex loads only the cwd chain; Claude loads subfolder CLAUDE.md on demand; `@` imports cost context | T26, T27 |
| Google SRE postmortems (https://sre.google/sre-book/postmortem-culture/) | Blameless, action items with owners | T32 |
| Conventional Commits (https://www.conventionalcommits.org) | Commit grammar | T30 |
| Fitness functions (Ford/Parsons/Kua, *Building Evolutionary Architectures*) | Each invariant states how it is checked | T6 "Checked by" column (link only; installs nothing) |

The pillar frameworks enter as **a menu for quality goals and cross-cutting concerns**. They don't become sections of their own: a repo doc that lists every pillar is bloat.

## 2. Catalog overview

Merged from the seed list and the candidates. "Seed" marks items from the original seed list.

| # | Topic | Tier | Seed | arc42 / source |
|---|---|---|---|---|
| T0 | Doc inventory and doc home | (skill step) | | living-docs-governance |
| T1 | Purpose, context and scope | R | | §1, §3; C4 L1 |
| T2 | Quality goals | R | | §1.2, §10; ISO 25010; WAF |
| T3 | Constraints | R | | §2 |
| T4 | Architecture style and solution strategy | R | | §4 |
| T5 | Boundaries and codemap (layers, modules, sub-projects) | R+B | layers, sub-projects/modules, boundaries | §5; C4 L2–3 |
| T6 | Dependency rules and invariants | R | boundaries | matklad; BMAD AD-n |
| T7 | Repository layout and build units | R | project structure | §5, §7 |
| T8 | Code placement and naming | R | | Repo B quick decision guide |
| T9 | Glossary / ubiquitous language | W or O | | §12; DDD |
| T10 | Bounded contexts and context map | O (B) | | DDD |
| T11 | Domain model | B | | §5, §8 |
| T12 | Spec-driven modelling and diagrams | R (1 line) + O | spec-driven modelling | C4; spec-kit; OpenSpec |
| T13 | Runtime flows | B | | §6 |
| T14 | Data and persistence | B | | §8 |
| T15 | Integration and external systems | B | | §3, §8 |
| T16 | API and event contracts | B | | §3, §8 |
| T17 | Errors and resilience | B (concept) | | §8; reliability pillar |
| T18 | Observability and logging | B (concept) | | §8; operational excellence |
| T19 | Security and auth | B (concept) | | §8; security pillar |
| T20 | Configuration, secrets and environments / deployment | B | | §7, §8 |
| T21 | Performance, caching and concurrency | O (concept) | | §8; performance pillar |
| T22 | i18n / l10n | O (concept) | | §8 |
| T23 | Deviations, risks and tech debt | R+O | | §11; ATAM |
| T24 | Testing strategy per boundary | R+W | testing | CPSA-F; SEI testability |
| T25 | ADRs | W (folder) | ADR | §9 |
| T26 | Task routing and reading paths | R | | 42010 stakeholders; agent routing |
| T27 | Agent entry wiring (AGENTS.md / CLAUDE.md block) | R (outside the file) | | agents.md; Claude/Codex docs |
| T28 | Review checklist | R+W | reviewing | derived from T6 |
| T29 | Ownership | O | | allocation view |
| T30 | Commit and push | W | commit/push | Conventional Commits |
| T31 | Pull requests, tracker and labels | W | PR, PR/Jira/kanban labelling | |
| T32 | Post-mortem / retro | W | post-mortem | SRE |
| T33 | Research and spikes | W | research | |
| T34 | Dev setup and onboarding | W | | README |
| T35 | Docs maintenance and drift | R (2 lines) | | ECC governance |

Dropped or merged: "project structure" + "build and dependencies" → T7. "Known deviations" + "risks/tech debt" → T23 (one list with a type column). "Onboarding/reading paths" + "agent routing" → T26. "Naming" → T8. "Async jobs/messaging" → T13 + T15. "Feature flags" → T20. "Multi-tenancy" → T14 + T19. "Compliance" → T3 + T19. "Cost/sustainability" → T2 menu only. "UI architecture" is handled as a boundary in T5 with the MVVM/MVC kit (§6).

## 3. Topics

### T0 Doc inventory and doc home (skill step, writes nothing itself)
- **Why**: humans: no parallel doc tree. Agents: one owner per fact, so nothing to reconcile.
- **Detect**: `ARCHITECTURE.md` anywhere, `docs/**`, `mkdocs.yml`/`docusaurus.config.*`/`.vitepress`, `AGENTS.md`/`CLAUDE.md` (nested too), `.claude/rules/`, `.kiro/steering/`, `memory/constitution.md` (spec-kit), `openspec/`, `docs/adr`, `doc/adr`, `.adr-dir`, `docs/decisions`, `GLOSSARY.md`/`CONTEXT.md`/`docs/reference/glossary.md`, per-package `README.md`/`development.md`, `CODEOWNERS`, `CONTRIBUTING.md`, `.github/pull_request_template.md`.
- **Ask**: 1) "Where should architecture docs live?" → if `docs/` has a nav or architecture folder, reuse it; if packages already carry `README.md`/`development.md`, co-locate boundary pages there; else `ARCHITECTURE.md` at the root plus `docs/architecture/`. 2) "These existing docs own topic X; link them instead of writing new ones?" → yes by default.
- **Write**: nothing; produces the owner map used by every later topic.
- **Fine-tune**: a new doc appeared that duplicates a fact; a linked owner was moved or deleted.
- **Greenfield**: root `ARCHITECTURE.md` + `docs/architecture/` + `docs/adr/`.
- **Budget**: 0.

### T1 Purpose, context and scope
- **Why**: humans: a 30-second primer. Agents: tells what the system is *not*, so they stop inventing features.
- **Tier**: R.
- **Detect**: README intro, package descriptions in manifests, external hosts in config (`*.env.example`, `appsettings*.json`, `application.yml`), HTTP clients/SDKs in dependencies, docker-compose services, API specs.
- **Ask**: 1) "One sentence: what does the system do, and for whom?" → draft from the README. 2) "Which external systems and actors does it talk to?" → list the detected SDKs, hosts and queues.
- **Write**:
  ```md
  ---
  summary: System map, style, boundaries, dependency rules and routing.
  read_when: before adding, moving or reviewing code
  applies_to: ["**"]
  ---
  # Architecture
  For: developers, reviewers, architects, new joiners. Start here, then follow "Working on…".
  Shop backend: takes orders from the web and mobile apps, bills them through Stripe, ships via DHL.
  Out of scope: the storefront UI (separate repo), warehouse management.
  ```mermaid
  flowchart LR
    Web & Mobile --> API[Shop API] --> Stripe & DHL
  ```
  ```
- **Fine-tune**: a new external SDK or host that isn't in the context diagram; the README primer and the root disagree.
- **Greenfield**: from the user's pitch; the context diagram lists the planned actors with a `(planned)` marker.
- **Budget**: 4 lines + one diagram ≤10 nodes.

### T2 Quality goals
- **Why**: humans: explains why the design looks this way. Agents: a tie-breaker in trade-offs ("prefer the auditable over the fast").
- **Tier**: R (top 3–5); details as SEI scenarios only when the project has a measurable target.
- **Detect**: SLOs/SLAs in docs, timeouts/retries/rate limits in config, load tests (k6, Gatling, JMeter), security scanners, compliance words (PCI, GDPR, HIPAA, ISO 27001) in docs.
- **Ask**: 1) "Rank the top 3 quality goals" → offer the ISO 25010 / WAF menu, pre-ranked from evidence (payment SDK → security, reliability; heavy caching → performance; many tests → maintainability).
- **Write**: table `Priority | Goal | What it means here`.
  ```md
  | 1 | Correctness of money | A transaction is never booked twice; retries are idempotent |
  | 2 | Auditability | Every balance change has a ledger row |
  | 3 | Modifiability | A new payment provider touches one module |
  ```
- **Fine-tune**: a goal with no trace in invariants (T6) or tests (T24); a new compliance driver.
- **Greenfield**: ask directly; it is the first decision after purpose.
- **Budget**: ≤7 lines.

### T3 Constraints
- **Why**: humans: what is not up for debate. Agents: stops them proposing an alternative stack or runtime.
- **Tier**: R.
- **Detect**: runtime pins (`global.json`, `.nvmrc`, `.tool-versions`, `rust-toolchain`, `pom.xml` java version), target frameworks, hosting hints (Dockerfile base, IaC), license, regulatory words.
- **Ask**: 1) "Anything fixed by organization, regulation or platform?" → list detected pins and hosting as candidates.
- **Write**: bullets `Constraint — reason`. Example: `Node 20 LTS — production hosts not yet upgraded`; `Postgres only — ops supports nothing else`.
- **Fine-tune**: a pin changed in the manifest but not in the doc.
- **Greenfield**: ask; record language/runtime/hosting choices here and as ADR 0001.
- **Budget**: ≤6 lines.

### T4 Architecture style and solution strategy
- **Why**: humans: one name tells most of the shape. Agents: the plain sentence activates style-specific language skills (the `*-clean-architecture`/`*-ddd-architecture` activation guards look for it in AGENTS.md/CLAUDE.md, research-inner §4).
- **Tier**: R.
- **Detect** (evidence per candidate, never silent inference): folder names (`domain`, `application`, `infrastructure`, `ports`, `adapters`, `features/*`, `modules/*`, `services/*`), project reference direction, interfaces defined in the core and implemented outward, a composition root, one deployable vs many (compose/k8s/Helm), message brokers, existing statements in AGENTS.md/README/ADRs, architecture-test configs (ArchUnit, NetArchTest, import-linter, deptrac, dependency-cruiser, Nx tags, go-arch-lint) read as evidence.
- **Ask**: 1) "Which style should this repo follow?" → show 1–3 candidates with evidence for and against each; recommend the closest match to the actual references, not the folder names. Combine on 4 axes (see §6): base structure (layered/clean/hexagonal/vertical slice) × unit of deployment (single/modular monolith/microservices) × domain approach (DDD or not) × integration (sync/event-driven). 2) "Where does the code deviate today, and is that accepted?" → list edges that break the candidate's dependency rule; deviations go to T23.
- **Write**:
  ```md
  ## Style
  This project uses Clean Architecture as a modular monolith with DDD tactical patterns.
  Strategy: one module per bounded context; the domain holds no framework types; the outside talks to modules only through their application layer.
  ```
- **Fine-tune**: the stated style and the measured dependency direction disagree; a new deployable appeared (monolith → services); the AGENTS.md style sentence and the root disagree.
- **Greenfield**: recommend from T1–T3 (small team, one deployable, unclear domain → layered or vertical slice monolith; rich rules → clean/hexagonal + DDD; independent teams/scaling → modular monolith first, services only with a stated driver). Record as ADR 0001.
- **Budget**: ≤5 lines.

### T5 Boundaries and codemap
- **Why**: humans: the "where is the thing that does X" map. Agents: the router to the right page; the unit for scoping context.
- **Tier**: R (table) + B (one page per boundary that passes the split rule).
- **Detect**: build units (`.sln`/`.csproj`, Maven/Gradle modules, `package.json` workspaces, `pnpm-workspace.yaml`, `nx.json`, `turbo.json`, `go.mod`/`go.work`, Cargo workspace, `pyproject` packages, `composer.json` autoload namespaces), top-level source folders, deployables, project/package references and sampled imports, git hot spots (`git log --name-only` frequency) to pick which boundaries need pages.
- **Ask**: 1) "Is this the boundary list?" → detected units grouped by style ring/layer and by domain; merge trivially small units. 2) "Which boundaries get their own page?" → those meeting 2+ split criteria: own entry point or deployable; owns state or integrations; own invariants; >~15 lines of stable detail; frequently changed (hot spot).
- **Write**: root table, then the boundary page template.
  ```md
  | ID | Boundary | Where | Ring/layer | Responsibility | Details |
  |---|---|---|---|---|---|
  | B-ordering | Ordering | `src/Ordering` | module | Carts, orders, order state | [ordering.md](docs/architecture/ordering.md) |
  | B-billing | Billing | `src/Billing` | module | Invoices, payment providers | [billing.md](docs/architecture/billing.md) |
  | B-shared | Shared kernel | `src/Shared` | domain | Money, ids | – |
  ```
  Boundary page: frontmatter (§5: `summary`, `read_when`, `applies_to`, `boundary`, `owner`); role line; then `Up: ../../ARCHITECTURE.md#b-billing` · Owns / Does not own · Public interface (names, not links) · Internal shape (rings) · Local invariants (AD-n) · Main flow (≤1 diagram) · Tests (T24 row) · Open questions.
- **Fine-tune**: a build unit missing from the table; a table row whose path is gone; a page over budget or one that no longer meets the split criteria; a hot spot without a page.
- **Greenfield**: derive from the domain capabilities the user lists; propose 2–3 folder trees for the chosen style (spec-kit "Structure Decision"), user picks, record paths as `(planned)`.
- **Budget**: root ≤1 row per boundary, ≤15 rows (group beyond that); page ≤80 lines.

### T6 Dependency rules and invariants
- **Why**: humans: the rules that can't be seen in code (especially absences). Agents: the checklist a diff is judged against; IDs make review findings citable.
- **Tier**: R (global rules); boundary-local ones on the boundary page.
- **Detect**: reference graph between build units, import samples per ring, architecture-test configs (rules read as evidence and linked as "Checked by"), recurring review comments and fix commits (`git log --grep="boundary|layer|depend"`), rules already in AGENTS.md.
- **Ask**: 1) "Confirm the allowed-dependency matrix" → derived from the style kit and the measured graph; mismatches are listed as either a rule change or a deviation. 2) "Any absence rules (X never knows Y)?" → propose from the style kit (domain never imports infrastructure, modules never share tables).
- **Write**: matrix `From \ To` with ✓/✗, plus invariant records.
  ```md
  | ID | Binds | Rule | Prevents | Checked by |
  |---|---|---|---|---|
  | AD-1 | all modules | The domain references no framework or I/O package | Untestable domain | `tests/ArchTests.cs` |
  | AD-2 | B-billing | Billing reads orders only through `IOrderQueries` | Shared-table coupling | review |
  ```
- **Fine-tune**: a measured edge breaks a rule with no DV entry; a "Checked by" path that no longer exists; a rule nobody references in reviews or tests for a long time (deletion candidate).
- **Greenfield**: write the style kit's rules in project terms; all "Checked by: review".
- **Budget**: matrix ≤10 lines, ≤10 global invariants (≤15 lines).

### T7 Repository layout and build units
- **Why**: humans: orientation in the tree. Agents: which manifest builds what; where not to look (generated, vendored).
- **Tier**: R.
- **Detect**: top-level folders, solution/workspace files, generated/vendored folders (`generated/`, `vendor/`, `node_modules`, `bin/obj`), dependency policy files (Renovate/Dependabot, central package management `Directory.Packages.props`, `libs.versions.toml`).
- **Ask**: 1) "Anything agents should never edit (generated, vendored, migrations on main)?" → list detected generated and vendored paths.
- **Write**: a ≤8-line `text` tree with one-line purpose per folder, plus `Do not edit:` bullets.
  ```text
  src/        production modules (one per boundary)
  tests/      test projects mirroring src/
  Database/   migrations; edit only ones not on main
  tools/      scripts, not shipped
  ```
- **Fine-tune**: a new top-level folder; a listed folder gone.
- **Greenfield**: the picked tree from T5.
- **Budget**: ≤10 lines.

### T8 Code placement and naming
- **Why**: humans: the most-reused section (Repo B's "quick decision guide"). Agents: removes the most common wrong guess, where a new type goes.
- **Tier**: R.
- **Detect**: dominant suffixes and folder conventions (`*UseCase`, `*Handler`, `*Repository`, `*Port`, `*Adapter`, `*Controller`, `*Service`), test naming, file-per-type habits, existing guides (`docs/guides/add-a-*.md`).
- **Ask**: 1) "Confirm the placement table" → one row per common artefact, derived from style kit + observed suffixes. 2) "Any naming rule worth stating?" → only those with clear majority usage; skip what a linter enforces.
- **Write**: `If you add… | Put it in… | Named like…`.
  ```md
  | A new payment provider | `src/Billing/Infrastructure/Providers/<Name>` | `<Name>PaymentClient` |
  | A business rule on orders | `src/Ordering/Domain` | method on `Order` |
  | An HTTP endpoint | `src/Api/<Module>` | `<Verb><Noun>Endpoint` |
  ```
- **Fine-tune**: new artefacts placed outside the table's paths (sample recent commits); a naming rule with low adherence.
- **Greenfield**: from the style kit, in the picked tree.
- **Budget**: ≤12 lines.

### T9 Glossary / ubiquitous language
- **Why**: humans: shared words across product and code. Agents: stops synonyms and invented type names.
- **Tier**: W if a glossary exists (link it); O otherwise (offer `GLOSSARY.md` only when DDD is chosen or the domain has non-obvious terms).
- **Detect**: glossary files (T0), frequent domain nouns in type names, terms in the issue tracker.
- **Ask**: 1) "Start a glossary with these 5–10 terms?" → the most frequent domain nouns that are ambiguous or project-specific.
- **Write**: `Term | Meaning | Not to be confused with`. Root: one pointer line.
- **Fine-tune**: a code type name that contradicts a glossary term; a glossary term with no code occurrence.
- **Greenfield**: seed from the user's pitch; optional.
- **Budget**: root 1 line; glossary 1 line per term.

### T10 Bounded contexts and context map
- **Why**: humans: who owns which model and how contexts translate. Agents: where a term changes meaning; which translation layer to use.
- **Tier**: O (only DDD, modular monolith or microservices); root gets the map, details on boundary pages.
- **Detect**: same noun modelled differently in two modules, anti-corruption/translator classes, per-module DbContexts/schemas, integration events between modules.
- **Ask**: 1) "Are these the contexts, and are they 1:1 with boundaries?" → recommend 1:1 unless evidence shows two contexts in one unit. 2) "Relationship per pair?" → propose from code: shared kernel, customer/supplier, conformist, ACL, published language.
- **Write**: mermaid `flowchart LR` with edge labels (`ACL`, `OHS/PL`), or table `Upstream | Downstream | Relationship | Translation lives in`.
- **Fine-tune**: a direct cross-context reference that bypasses the stated translation.
- **Greenfield**: from capabilities; start with fewer, larger contexts.
- **Budget**: root ≤10 lines.

### T11 Domain model
- **Why**: humans: the core concepts and their rules. Agents: which aggregate guards which invariant; where the state lives.
- **Tier**: B (inside the boundary page, or `<boundary>-model.md` if large).
- **Detect**: entities/aggregates/value objects, enums of states, state machines, validation in constructors.
- **Ask**: 1) "Rich or anemic model?" → match the code's dominant habit; the user's preference wins (the existing DDD skill packs prefer anemic). 2) "Which state transitions matter?" → detected status enums.
- **Write**: `Concept | Kind | Guards`; optional state diagram.
  ```md
  | Order | aggregate root | total ≥ 0; lines only while Draft |
  | Money | value object | currency fixed |
  ```
  ```mermaid
  stateDiagram-v2
    Draft --> Placed --> Paid --> Shipped
    Placed --> Cancelled
  ```
- **Fine-tune**: a new state value not in the diagram; a guard that moved out of the aggregate.
- **Greenfield**: sketch the 3–5 core concepts; mark `(planned)`.
- **Budget**: ≤30 lines per boundary.

### T12 Spec-driven modelling and diagrams
- **Why**: humans: one notation, one level per doc. Agents: text models are diffable and readable; a spec folder per boundary gives a boundary → spec → test chain.
- **Tier**: R (one convention line) + O (spec folder pointer, when the repo has specs).
- **Detect**: `*.puml`, `*.plantuml`, mermaid blocks in `*.md`, `workspace.dsl` (Structurizr), `openspec/`, `specs/NNN-*` + `memory/constitution.md` (spec-kit), `.kiro/specs/`, `*.feature` (Gherkin), OpenAPI/AsyncAPI files.
- **Ask**: 1) "Diagram notation?" → whatever exists; else Mermaid (renders on GitHub/GitLab; no tooling), `text` ladders for simple chains. PlantUML only if already used. 2) "Do specs live per boundary?" → if a spec tool exists, map its capability folders to boundary IDs.
- **Write**: one root line: `Diagrams: Mermaid, C4 context/container in this file, component level on boundary pages, no class-level diagrams. Specs: openspec/specs/<capability> = boundary.` Boundary pages get a `Spec:` line.
- **Fine-tune**: a diagram node that names a missing boundary; diagrams over ~20 nodes; specs without a matching boundary.
- **Greenfield**: Mermaid; propose a spec folder only if the user plans spec-driven work.
- **Budget**: root 2 lines; each diagram ≤20 nodes.
- **Open**: write or route? Recommendation: write only the convention line; the spec workflow belongs to the spec tool.

### T13 Runtime flows
- **Why**: humans: how a request or job actually moves. Agents: which boundaries a feature crosses, so they load only those pages.
- **Tier**: B (1–3 key flows per boundary); root holds at most one "typical flow".
- **Detect**: entry points (controllers, handlers, CLI commands, consumers, scheduled jobs: Hangfire/Quartz/cron/Celery/Sidekiq), trace one request end to end (ECC onboarding).
- **Ask**: 1) "Which 1–3 flows matter most?" → highest-traffic or highest-risk entry points (payments, auth, imports); hot spots break ties.
- **Write**: mermaid `sequenceDiagram` ≤8 participants, or a `text` chain: `POST /orders → PlaceOrderEndpoint → PlaceOrder use case → Order → OrderRepository → Postgres`.
- **Fine-tune**: a participant renamed or removed; a new async hop (queue) in the code.
- **Greenfield**: one flow for the main use case, `(planned)`.
- **Budget**: ≤20 lines per flow, ≤3 flows per page.

### T14 Data and persistence
- **Why**: humans: who owns which data and how schema changes ship. Agents: which store to touch, migration rules, transaction scope.
- **Tier**: B (`persistence.md` or per boundary); root: one line on ownership.
- **Detect**: ORMs (EF, NHibernate, Hibernate/JPA, Prisma, SQLAlchemy, ActiveRecord, Doctrine), migration tools (Flyway, Liquibase, FluentMigrator, EF migrations, Alembic), connection strings, schemas per module, caches, object stores, tenancy columns.
- **Ask**: 1) "Who owns each table/schema?" → map by module namespace. 2) "Migration rules?" → from history (edit-in-place before merge vs. always new).
- **Write**: `Store | Owner boundary | Accessed via | Notes`, then `Migrations:` and `Transactions:` bullets.
  ```md
  | Postgres `orders.*` | B-ordering | `OrderRepository` | soft delete |
  | Redis | B-catalog | `CatalogCache` | 5 min TTL, not a source of truth |
  ```
- **Fine-tune**: a boundary querying another's tables; a new store.
- **Greenfield**: one store per boundary schema, recommended; ADR if shared.
- **Budget**: ≤40 lines.

### T15 Integration and external systems
- **Why**: humans: inventory of third parties and their failure modes. Agents: where adapters live and how they must behave (timeouts, retries, idempotency).
- **Tier**: B (`integrations.md`, or per boundary when one boundary owns them).
- **Detect**: SDK dependencies, HTTP client registrations, webhook controllers, queue/topic names (Kafka, RabbitMQ, SQS, Service Bus), outbox tables, retry policies (Polly, resilience4j, tenacity).
- **Ask**: 1) "Per integration: sync or async, and what happens when it's down?" → infer from the retry/timeout config; flag ones with none.
- **Write**: `System | Direction | Protocol | Adapter | On failure`.
  ```md
  | Stripe | out + webhook in | REST | `StripePaymentClient` | throw → job retry; webhook idempotent on event id |
  ```
- **Fine-tune**: a new SDK or host without a row; a row whose adapter is gone.
- **Greenfield**: planned integrations with the chosen adapter location.
- **Budget**: ≤1 row per system, ≤40 lines.

### T16 API and event contracts
- **Why**: humans: what consumers rely on. Agents: which changes break compatibility and need versioning.
- **Tier**: B; O for libraries without a public API.
- **Detect**: OpenAPI/Swagger, GraphQL schema, `.proto`, AsyncAPI, public package exports, event classes, versioned routes (`/v1`).
- **Ask**: 1) "Which contracts are public, and what is the compatibility rule?" → public = external consumers detected; recommend additive-only changes plus versioning for breaks.
- **Write**: `Contract | Kind | Source of truth | Consumers | Compatibility rule`. Link the schema file; never copy it.
- **Fine-tune**: schema file moved; a contract with no row.
- **Greenfield**: contract-first if there are multiple consumers; else code-first.
- **Budget**: ≤25 lines.

### T17–T22 Cross-cutting concepts (arc42 §8)

Each concern gets a "concept page" only when the project has non-trivial rules for it; otherwise a single row in the root's cross-cutting table. The table is the root part.

Root shape (≤10 lines):
```md
## Cross-cutting
| Concern | Rule in one line | Details |
|---|---|---|
| Errors | Domain returns results; adapters throw on transient failures so jobs retry | [errors.md](docs/architecture/errors.md) |
| Logging | Structured, correlation id on every entry, no PII | – |
| Auth | JWT at the API edge; modules trust the caller identity | [security.md](...) |
```

| # | Concern | Why (humans / agents) | Detect | Ask (→ recommendation) | Page shape | Drift | Greenfield | Budget |
|---|---|---|---|---|---|---|---|---|
| T17 | Errors and resilience | Consistent failure handling / which errors to throw, wrap or return | exception base classes, Result types, global handlers, retry/circuit-breaker config, job retry settings | "Exceptions or results, and where are they translated?" → dominant habit in the code | `Error kind | Raised in | Handled in | User sees` + retry rules | new handler style; swallowed catches | results in the domain, exceptions at edges | ≤40 |
| T18 | Observability and logging | Debuggability in prod / log format, what never to log | logging libs, OpenTelemetry, metrics, log message prefixes, correlation ids | "Log structure and forbidden fields?" → observed format; PII rule always proposed | `Signal | Tool | Convention` + "Never log" list | new logger; PII in logs | structured logs + correlation id | ≤30 |
| T19 | Security and auth | Trust boundaries / where authn/authz happens, secrets handling, input validation | auth middleware, policies/roles, `[Authorize]`, CORS, CSP, crypto use, compliance words | "Where is authorization decided?" → edge vs. use case, by observed attributes | `Trust boundary | Check | Lives in`; threat model only linked | endpoint without policy; new role | edge authn, use-case authz | ≤40 |
| T20 | Config, secrets, environments, deployment (arc42 §7) | What runs where / which config key belongs to which module, secret source, which env is safe | Dockerfile, compose, Helm/k8s, Terraform/Bicep/CDK, CI deploy jobs, `appsettings.*`, `.env.example`, feature-flag SDKs, vault/KMS refs | "List environments and promotion path" → from CI and config files; "where do secrets come from?" → detected vault, else env vars | deployment diagram (C4 container ↔ node) + `Env | Purpose | Data | Who deploys` + config ownership bullets | new env/config file; secret in repo | one env file per env, secrets from env | ≤50 |
| T21 | Performance, caching, concurrency | Known hot paths / where caching and parallelism are allowed | caches, async/background workers, locks, batch sizes, load tests | "Any latency/throughput targets?" → only if T2 lists performance | `Hot path | Target | Technique` | cache without invalidation rule | none until measured | ≤25 |
| T22 | i18n / l10n | Consistent text and formats / where strings and formats live | resource files (`.resx`, `i18n/`, `locales/`), ICU, date/currency formatting | "Which locales; who formats?" → detected locales | 3–5 bullets | hard-coded user strings | skip unless planned | ≤15 |

### T23 Deviations, risks and tech debt
- **Why**: humans: honest picture, no surprises. Agents: stops them "fixing" an accepted deviation or copying a bad pattern.
- **Tier**: R (open items, one line each) + O (`debt.md` only past ~8 items).
- **Detect**: dependency edges that break T6, TODO/FIXME/HACK density per boundary, obsolete attributes, legacy folders, ADRs with status "deprecated", user statements.
- **Ask**: 1) "Accept, fix later or fix now?" per measured deviation → accept if widespread and stable, else "fix later" with a ticket.
- **Write**: `ID | Type (deviation/risk/debt) | Fact | Accepted because / plan`.
  ```md
  | DV-1 | deviation | Application references Persistence directly | accepted, ADR 0004 |
  | DV-2 | debt | Billing still reads `orders` table | ticket SHOP-123 |
  ```
  Write deviations as facts, not aspirations (Repo B lesson).
- **Fine-tune**: a deviation that is fixed (remove it); a new violation (add a row or a rule change); a risk with a ticket that is closed.
- **Greenfield**: risks only (unknown domain, new tech).
- **Budget**: root ≤8 rows.

### T24 Testing strategy per boundary
- **Why**: humans: what kind of test proves what. Agents: where to put a test and what it may touch; prevents mocking what should be real and vice versa.
- **Tier**: R (matrix) + W (commands, local setup and runner quirks live in the test guide, e.g. `docs/agents/testing.md`).
- **Detect**: test projects/folders and their names (`*.Tests`, `*_test.go`, `__tests__`, `spec/`), frameworks, testcontainers/DB fixtures, e2e tools (Playwright, Cypress), coverage config, CI test jobs, known flaky or local-only tests.
- **Ask**: 1) "Confirm test focus per boundary" → from the style kit's test focus (§6) mapped onto the real test projects. 2) "Which tests may touch a real DB or network?" → observed fixtures.
- **Write**: `Boundary/ring | Test kind | Location | May touch | Proves`.
  ```md
  | Domain | unit | `tests/Ordering.Domain.Tests` | nothing | rules, state transitions |
  | Application | unit, fake ports | `tests/Ordering.Application.Tests` | in-memory fakes | use-case outcomes |
  | Infrastructure | integration | `tests/Ordering.Integration.Tests` | real Postgres | mappings, queries |
  Run commands: see [testing](docs/agents/testing.md).
  ```
- **Fine-tune**: a test project not in the matrix; integration tests inside a unit project; a boundary with no tests.
- **Greenfield**: matrix from the style kit with `(planned)` locations.
- **Budget**: root ≤10 lines.
- **Open**: write or route? Recommendation: the skill writes the matrix (it derives from boundaries); commands stay with the workflow doc. If no test guide exists, offer a ≤30-line stub only when the user agrees.

### T25 ADRs
- **Why**: humans: why things are as they are. Agents: stops them re-litigating a settled decision.
- **Tier**: W (folder + index); root links the index and lists ADRs that set the style/boundaries.
- **Detect**: `docs/adr`, `doc/adr`, `.adr-dir`, `docs/decisions`, MADR/Nygard headers, log4brains config, numbering.
- **Ask**: 1) "Keep the existing ADR format and folder?" → yes if present; else Nygard short form in `docs/adr/`. 2) "Record the style decision as ADR 0001?" → yes for greenfield and when the style changes; no for documenting a long-standing fact.
- **Write**: ADR template `# NNNN Title` · Status · Context · Decision · Consequences (≤60 lines); index `No | Title | Status | Supersedes`. Rule line: ADR only for hard-to-reverse decisions with real trade-offs; supersede, never rewrite.
- **Fine-tune**: index out of sync with files; an accepted ADR contradicted by the root; a superseded ADR still linked as current.
- **Greenfield**: ADR 0001 style + layout, 0002 persistence if chosen.
- **Budget**: root ≤3 lines; ADR ≤60 lines.

### T26 Task routing and reading paths
- **Why**: humans: a short reading path per role (42010 stakeholders and concerns). Agents: the context-saving core: load only the pages a task needs.
- **Tier**: R. `ARCHITECTURE.md` holds "Working on…" (task routing, ≤10 rows); reading paths per role live in `docs/architecture/reading-paths.md` (or the index's last section when ≤4 roles); the catalog in `docs/architecture/index.md` is the complete fallback router; hot deep-link rows are mirrored into the AGENTS.md block (T27).
- **Detect**: existing routing tables (README "Where to find what", AGENTS.md "read X before Y"), roles from CODEOWNERS/teams, which docs are touched together in git history, mkdocs `tags`.
- **Ask**: 1) "Confirm the routing table" → one row per boundary page and per frequent task type (from hot spots and ticket types). 2) "Which roles get a reading path?" → preset: developer, reviewer, architect, new joiner; add PO/ops/support only if docs for them exist.
- **Write**: two tables. Task routing: trigger word first, one trigger per row (writing-for-agents), deep links with anchors. Reading paths: one row per role, 3–5 pages in order (Repo B `reading-paths.md` shape).
  ```md
  ## Working on…
  | Touching | Read first | Skip |
  |---|---|---|
  | Payment providers | billing.md#public-interface, integrations.md#stripe | ordering.md |
  | Schema or migrations | persistence.md#migrations | – |
  | Tests, review, PRs | testing.md · review.md · workflow/prs.md | – |

  ## Reading paths
  | Role | Read in order |
  |---|---|
  | Developer | ARCHITECTURE.md → rules.md#placement → boundary page → testing.md |
  | Reviewer | ARCHITECTURE.md → rules.md#dependency-rules → review.md → touched boundary pages |
  | Architect | ARCHITECTURE.md → quality.md → adr/README.md → debt.md |
  | New joiner | README quick start → ARCHITECTURE.md → index.md → one boundary page → glossary |
  ```
- **Two routing modes from AGENTS.md/CLAUDE.md** (both allowed; T27 writes one):

  | Mode | Shape | Use when |
  |---|---|---|
  | Deep links (preset) | `Touching payments → docs/architecture/billing.md#public-interface` rows, ≤10 | ≥3 boundary pages, clear hot spots, tasks map to paths; saves the hop through the index |
  | Overview pointer | one line: `Before adding, moving or reviewing code, read ARCHITECTURE.md` | ≤3 pages, or AGENTS.md shared by many tools and must stay tiny, or boundaries still moving (greenfield) |

  Rules: deep links point to stable heading anchors (boundary IDs, section names), never to code; `ARCHITECTURE.md` + the index stay the full router, AGENTS.md carries only the hot rows; a deep link whose anchor disappears is drift. The preset is the combined form: overview pointer line + ≤10 deep-link rows.
- **Fine-tune**: a row pointing to a missing doc; a boundary page that no row reaches (orphan); a frequently co-changed area without a row.
- **Greenfield**: rows per planned boundary; workflow rows pointing to planned docs only if they exist.
- **Budget**: ≤15 rows.

### T27 Agent entry wiring
- **Why**: humans: one place says "read ARCHITECTURE.md". Agents: without a pointer from AGENTS.md/CLAUDE.md the root doc is never loaded; with an `@` import it is loaded every turn.
- **Tier**: R-adjacent (writes into AGENTS.md/CLAUDE.md, inside markers).
- **Detect**: AGENTS.md, CLAUDE.md, whether CLAUDE.md imports AGENTS.md or the reverse, symlinks, nested files, `.claude/rules`, existing marked blocks.
- **Ask**: 1) "Add the pointer block to AGENTS.md (and make CLAUDE.md point at it)?" → AGENTS.md if it exists, else CLAUDE.md, else create AGENTS.md; never two copies. 2) "Deep links or overview pointer?" → T26 mode rule.
- **Write**: idempotent block, no `@` import of the index (an import loads it every turn):
  ```md
  <!-- pruner:start -->
  This project uses Clean Architecture as a modular monolith with DDD.
  Before adding, moving or reviewing code, read ARCHITECTURE.md; all pages: docs/architecture/index.md.
  - Touching payment providers → docs/architecture/billing.md#public-interface
  - Touching schema or migrations → docs/architecture/persistence.md#migrations
  - Writing tests → docs/architecture/testing.md#matrix
  - Reviewing a diff → docs/architecture/review.md
  <!-- pruner:end -->
  ```
- **Fine-tune**: the style sentence differs from T4; a deep-link anchor gone; block duplicated or edited outside the markers (report, don't overwrite).
- **Greenfield**: create AGENTS.md with the block in overview-pointer mode; switch to deep links once pages exist.
- **Budget**: ≤3 lines + ≤10 deep-link rows (≤13 total).

### T28 Review checklist
- **Why**: humans: consistent reviews. Agents: a reviewer subagent checks a diff against IDs instead of taste.
- **Tier**: R (≤8 checks derived from T6/T8/T23) + W (review process, reviewers, bots and loop limits live in the workflow doc).
- **Detect**: PR templates, existing checklists (Repo B's "six sensors", Repo A `coding-standards.md`), review bot configs, recurring review comments in PR history (`gh pr view --comments` on recent PRs, read only).
- **Ask**: 1) "Confirm the architecture checks" → one check per invariant group + placement + deviations + docs-still-match. 2) "Where does the review process live?" → existing doc, else link only.
- **Write**:
  ```md
  ## Review checks
  - Dependency direction follows AD-1…AD-n; new edges are rules or DV entries.
  - New code sits where the placement table says.
  - No new use of a DV-listed pattern.
  - Tests match the matrix for each touched boundary.
  - Docs this change makes wrong are updated in the same PR.
  ```
- **Fine-tune**: a check that refers to a removed ID; review comments recurring on something not in the list (candidate check or invariant).
- **Greenfield**: generated from the style kit's review checks.
- **Budget**: ≤8 lines root.

### T29 Ownership
- **Why**: humans: who decides about a boundary. Agents: whom to ask or tag; which boundaries need extra care.
- **Tier**: O (a column in the T5 table or a CODEOWNERS link).
- **Detect**: `CODEOWNERS`, `OWNERS` files, team names in docs, git authorship concentration per folder.
- **Ask**: 1) "Add an owner column?" → only if CODEOWNERS exists or several teams commit; else skip.
- **Write**: `Owner` column in T5; link CODEOWNERS as the source of truth.
- **Fine-tune**: column disagrees with CODEOWNERS.
- **Greenfield**: skip.
- **Budget**: 0–1 line.

### T30–T34 Workflow pointers

Recommendation for the open write-vs-route decision, updated for the opinionated presets: **route first, write only short stubs.** If an owner doc exists, the skill links it (routing row + catalog line) and writes nothing. If none exists, the preset writes a ≤30-line page in `docs/workflow/` for the preset workflow topics (labels, post-mortem feedback, commit/PR, research, review process), each with frontmatter and the architecture hook it needs (boundary labels = boundary IDs; post-mortem outcomes → AD-n/DV-n/ADR). Alternative "route only" lists missing owners under "Not yet documented". T24 matrix and T28 checks are always written (they derive from the architecture). Reason for keeping stubs short: the Repo B lesson (workflow docs bloated AGENTS.md and grew to ~1000 lines) and one owner per fact.

| # | Topic | Why (humans / agents) | Detect | Ask (→ recommendation) | Root line | Drift | Greenfield | Budget |
|---|---|---|---|---|---|---|---|---|
| T30 | Commit and push | Readable history / commit grammar, branch names, what not to push | `commitlint.config.*`, `.gitmessage`, husky/lefthook hooks, `git log` subject patterns, branch names | "Which doc owns commit rules?" → existing doc; else report missing, offer nothing | `Commits and branches: see <doc>` | pointer target gone | list as not yet documented | 1 line |
| T31 | PRs, tracker and labels (PR/Jira/kanban) | Traceable work / PR shape, ticket keys, which labels mean what | `.github/pull_request_template.md`, `.github/labels.yml`, label names via `gh label list`, Jira keys in commit subjects, `docs/agents/issue-tracker.md`, triage label docs | "Which doc owns PR and label rules?" → existing; mention a boundary label per boundary ID only if labels already follow areas | `PRs and labels: see <doc>` | labels referencing removed boundaries | same | 1–2 lines |
| T32 | Post-mortem / retro | Learning sticks / an incident becomes a rule, check or ADR, not a story | `docs/postmortems`, `docs/incidents`, retro skills, fix commits that also touched docs | "Where do post-mortems go?" → existing folder; architecture-relevant outcomes land as AD-n, DV-n or ADR | `Incident outcomes become an AD rule, DV entry or ADR; reports live in <doc>` | post-mortem actions with no matching AD/ADR | one line, no folder | 1 line |
| T33 | Research and spikes | Findings aren't lost / research notes are temporary; durable facts graduate | `docs/research`, `.claude/handoff`, spike branches | "Where do research notes go and when are they deleted?" → existing; rule: graduate into ADR, boundary page or code comment, then delete (existing rule, research-inner §2) | `Research notes are temporary: see <doc>` | stale research docs older than their merged ticket | same | 1 line |
| T34 | Dev setup and onboarding | First build works / how to build and run | README quick start, `CONTRIBUTING.md`, `Makefile`/`justfile`/`Taskfile`, devcontainer | none; link the existing doc | `Setup: README#quick-start` | link broken | link README | 1 line |

### T35 Docs maintenance and drift
- **Why**: humans: know when docs are trustworthy. Agents: know which doc wins on conflict, and that a change must update the doc it breaks.
- **Tier**: R (2 lines).
- **Detect**: doc checks (markdown link check, mkdocs `strict`), doc owners, last-touched dates vs. code churn per boundary.
- **Ask**: 1) "Precedence on conflict?" → recommend: code > accepted ADR > boundary/topic page > ARCHITECTURE.md gist; a more specific page wins unless it contradicts an accepted ADR (Repo B guideline wording).
- **Write**: `Each fact has one owner; others link. Budgets: ARCHITECTURE.md ≤80 lines, index ≤40, pages ≤80. Re-run pruner to fine-tune.` Plus a "Not yet documented" list (fog) at the end of the root.
- **Fine-tune**: the root over budget; fog items now documented; pages whose boundary has high churn but no doc change.
- **Greenfield**: same lines.
- **Budget**: ≤3 lines + fog ≤5 lines.

## 4. Dependency order (what must be decided first)

```text
T0 doc inventory / doc home
 └ T1 purpose & context ── T2 quality goals ── T3 constraints
    └ T4 style (+ greenfield ADR 0001)
       └ T5 boundaries & codemap ── T7 repo layout
          └ T6 dependency rules & invariants
             ├ T8 placement & naming
             ├ T9 glossary → T10 contexts → T11 domain model   (DDD only for T10)
             ├ T13 flows, T14 data, T15 integrations, T16 contracts
             ├ T17–T22 cross-cutting
             └ T23 deviations/risks   (needs T6 to measure against)
                └ T24 testing matrix ── T28 review checks   (both derived from T5/T6/T8/T23)
                   └ T25 ADR links, T12 diagram/spec convention, T29 ownership
                      └ T30–T34 workflow pointers
                         └ T26 routing table (needs every page to exist)
                            └ T27 agent wiring ── T35 maintenance + fog
                               └ reader test (fresh subagent, read-only)
```

Rules: style before boundaries (the style names the rings); boundaries before rules; rules before deviations, tests and review; routing and wiring last, because they point at pages that must exist. In fine-tune mode the same order applies to the drift list: a style change invalidates everything below it, so the skill asks that first and re-derives.

## 5. Output file layout

Preset (decided): `ARCHITECTURE.md` = overview; `docs/architecture/index.md` = catalog; topic and boundary pages beside it. Configurable: the T0 doc home can move `docs/architecture/` (e.g. into an existing mkdocs tree, where the index doubles as the nav section page) or co-locate boundary pages as `<boundary-path>/ARCHITECTURE.md` or the repo's existing `development.md`.

```text
ARCHITECTURE.md                      overview: primer, style, diagram, boundaries, routing      ≤80 (cap 120)
AGENTS.md  <!-- pruner --> style line + pointer + ≤10 deep links                    ≤13
docs/architecture/
  index.md                           catalog: one "link: summary. Read when …" line per page     ≤40
  quality.md                         T2 quality goals, T3 constraints, T4 strategy rationale     ≤40
  structure.md                       T7 layout and build units                                   ≤30
  rules.md                           T6 dependency matrix + AD-n, T8 placement and naming         ≤60
  cross-cutting.md                   T17–T22 table (+ <concern>.md only when non-trivial)        ≤30 (+≤50 each)
  testing.md                         T24 matrix (commands linked, not copied)                    ≤40
  review.md                          T28 checks                                                  ≤30
  debt.md                            T23 deviations, risks, debt                                 ≤60
  context-map.md                     T10 (DDD only), T9 link                                     ≤40
  persistence.md · integrations.md · contracts.md · deployment.md   T14 T15 T16 T20 (optional)    ≤60 each
  diagrams.md                        T12 notation + spec mapping (optional; else 1 line in index) ≤20
  reading-paths.md                   T26 role paths (fold into index when ≤4 roles)              ≤20
  <boundary>.md                      T5 page: owns, interface, shape, local AD-n, T11, T13, tests ≤80 (cap 120)
docs/adr/README.md + NNNN-title.md   T25                                                         1 line/ADR; ≤60 each
GLOSSARY.md (or detected path)       T9                                                          1 line/term
docs/workflow/*.md (or existing owner, e.g. docs/agents/) T30–T34, only if no owner exists       ≤30 each
```

ARCHITECTURE.md section order (≤80 lines): frontmatter + role line → primer + context/container diagram (T1, T5 diagram) → style line + 2-line strategy (T4) → boundaries table (T5, ≤15 rows, Details column links pages) → 3 top dependency rules as one-liners linking `rules.md` (T6 gist) → "Working on…" routing (T26, ≤10 rows) → "More: docs/architecture/index.md · decisions: docs/adr/" (T25, T35) → not yet documented (fog, ≤5).

Catalog line shape (`index.md`), generated from each page's frontmatter so the two never disagree:
```md
- [Billing](billing.md): payment providers, invoices, webhooks. Read when touching `src/Billing/**` or a provider.
- [Rules](rules.md): dependency matrix, AD-1…AD-9, placement table. Read when adding a type or a reference.
```

Page frontmatter + role line (every page, including ARCHITECTURE.md and the index):
```md
---
summary: Payment providers, invoices and provider webhooks.
read_when: touching payments, a provider client, or billing webhooks
applies_to: ["src/Billing/**", "tests/Billing*/**"]
boundary: B-billing          # or "cross-cutting" / "all"
owner: payments-team         # optional, from CODEOWNERS
---
# Billing
For: developers and reviewers changing billing. Up: [ARCHITECTURE.md](../../ARCHITECTURE.md#b-billing)
```
`applies_to` doubles as input for path-scoped rule loaders (Claude `.claude/rules` `paths:`, Kiro `fileMatch`) without the skill installing them. Other conventions: stable heading anchors equal to boundary IDs and section names (deep-link targets); name code symbols, link only docs; no dates or changelogs.

Topic → file map (overrides the per-topic tiers in §3 where they differ):

| Topic | ARCHITECTURE.md | Page |
|---|---|---|
| T1 purpose, context | primer + diagram | – |
| T2, T3 quality, constraints | – (link in index) | quality.md |
| T4 style | style line + strategy | quality.md (rationale), ADR 0001 |
| T5 boundaries | table + container diagram | `<boundary>.md` |
| T6, T8 rules, placement | 3 one-liners | rules.md |
| T7 layout | – | structure.md |
| T9–T11 language, contexts, model | – | GLOSSARY.md, context-map.md, `<boundary>.md` |
| T12 diagrams/specs | – | diagrams.md or one index line |
| T13–T16, T20 flows, data, integration, contracts, deployment | – | boundary pages or topic pages |
| T17–T22 cross-cutting | – | cross-cutting.md (+ concern pages) |
| T23 deviations | fog/one routing row | debt.md |
| T24, T28 testing, review | routing rows | testing.md, review.md |
| T25 ADRs | one link line | docs/adr/ |
| T26 routing | "Working on…" | reading-paths.md |
| T27 wiring | – | AGENTS.md block |
| T29 ownership | owner column (opt.) | CODEOWNERS link |
| T30–T34 workflow | routing rows | existing owner or docs/workflow/ |
| T35 maintenance | 1 line + fog | index.md footer |

## 6. Style kits (carried inside the skill)

Styles combine on four axes; the skill writes one sentence naming the combination, then merges the kits' rules. Base structure: layered | clean/onion | hexagonal | vertical slice. Unit of deployment: single | modular monolith | microservices. Domain approach: DDD tactical/strategic or none. Integration: sync | event-driven. MVVM/MVC applies to the UI boundary only.

### Layered (n-tier)
- Rings: presentation → application/service → domain/business → data access (→ database).
- Rule: each layer depends only on the layer below; strict (adjacent only) or relaxed (any lower). Ask which.
- Terms: controller, service, repository, DTO, entity.
- Invariants: no SQL above data access; no HTTP types below presentation; no upward calls.
- Typical deviation: services passing ORM entities to the UI.
- Test focus: services with fake repositories; repository integration tests on a real DB; thin controller tests.
- Review: new upward reference; business logic in controllers; repositories that grow business rules.
- Placement rows: endpoint, service method, query, entity, mapping.
- Fits: CRUD-heavy, small teams. Watch for: anemic sprawl in services.

### Clean Architecture (and onion)
- Source: https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html
- Rings: entities/domain → use cases/application → interface adapters → frameworks & drivers; composition root outermost.
- Rule: source dependencies point inward only; inner rings define ports (interfaces), outer rings implement them.
- Terms: entity, use case (interactor), port (input/output), adapter, presenter, gateway, composition root.
- Invariants: domain has no framework/I/O references; use cases don't know HTTP/DB types; only the composition root wires implementations.
- Typical deviation: application referencing persistence directly (Repo B DV).
- Test focus: domain pure unit; use cases with fake ports; adapters integration-tested against the real thing; few end-to-end tests through the outer ring.
- Review: inward-only edges; one use case per user intent; no framework attributes in the domain; DTO mapping at the adapter edge.
- Activation sentence: "This project uses Clean Architecture." (matches the language skill packs' `*-clean-architecture` guards).

### Hexagonal (ports and adapters)
- Source: https://alistair.cockburn.us/hexagonal-architecture/
- Rings: application core (domain + application services) | ports (driving/inbound, driven/outbound) | adapters (primary: HTTP, CLI, consumers; secondary: DB, SDKs, queues).
- Rule: adapters depend on ports; the core depends on nothing outside itself; ports are named by the core's need, not the technology.
- Terms: driving/driven port, primary/secondary adapter, configurator.
- Invariants: every external technology sits behind a port; one adapter per technology per port; no adapter-to-adapter calls.
- Test focus: core through driving ports with fake driven adapters; each driven adapter contract-tested; E2E through one primary adapter.
- Review: new technology without a port; port named after a vendor; logic in adapters.
- Note: "one adapter = hypothetical seam, two = real" (mattpocock codebase-design); allow direct use when there's no second adapter and the user agrees.

### DDD (modifier; combine with clean/hexagonal/layered)
- Strategic: bounded contexts, context map (T10), ubiquitous language (T9), subdomains (core/supporting/generic).
- Tactical: aggregate (consistency boundary, one root), entity, value object, domain event, domain service, repository per aggregate, factory.
- Rule: one transaction changes one aggregate; cross-aggregate effects go via ids and events; cross-context only through a translation (ACL, published language).
- Invariants: aggregates guard their own rules; no shared mutable model across contexts; terms in code match the glossary.
- Test focus: aggregate behaviour unit tests (given/when/then on state and events); context integration via contract tests.
- Review: new term not in the glossary; references to another aggregate by object; repositories for non-roots; leaked context model.
- Ask: rich vs anemic model (user preference wins; the existing DDD skill packs prefer anemic).
- Activation sentence: "…with Domain-Driven Design (DDD)."

### Modular monolith
- Units: modules = bounded contexts or capabilities, one deployable, each with its own internal style (often clean or layered).
- Rule: modules talk only through a public module API (facade, contracts package) or in-process events; no reference to another module's internals; no shared tables.
- Terms: module, module API/contracts, internal, integration event, shared kernel (small).
- Invariants: no cycles between modules; each table owned by one module; the shared kernel holds only value types.
- Test focus: module tests through the module API; one wiring/smoke test of the host; architecture rules as a list in T6.
- Review: new cross-module reference outside contracts; shared kernel growth; cross-module joins.
- Evolution: the module boundary is the future service boundary; record extraction criteria as an ADR, not a plan.

### Microservices
- Units: independently deployable services, each owning its data; per-service internal style.
- Rule: no shared database; communication via versioned APIs or events; a service owns its contract.
- Terms: service, API gateway, contract, consumer, saga/process manager, outbox, idempotency key.
- Invariants: backward-compatible contract changes; idempotent consumers; timeouts + retries on every remote call; trace id propagation.
- Test focus: service-level component tests; consumer-driven contract tests; few cross-service E2E.
- Review: synchronous call chains >2 deep; breaking contract change without a version; shared libraries carrying domain logic.
- Root differences: T5 rows are services with repo/folder, owner and contract link; T20 deployment is mandatory.

### Vertical slice
- Source: https://www.jimmybogard.com/vertical-slice-architecture/
- Units: one folder per feature/use case containing endpoint, handler, validation, data access.
- Rule: slices don't call each other; shared code only once a third slice needs it; the domain model is optional and shared deliberately.
- Terms: feature, slice, request/handler, pipeline behaviour.
- Invariants: a change to one feature touches one slice folder; no "service" layer across slices.
- Test focus: one integration-style test per slice through its request; unit tests only for extracted domain logic.
- Review: cross-slice calls; premature shared abstractions; slices growing past one request.

### Event-driven (modifier)
- Elements: producers, brokers/topics, consumers, event schemas, outbox.
- Rule: events are facts in past tense, owned by the producer; consumers tolerate duplicates and reordering.
- Invariants: publish via outbox in the same transaction; schema changes additive; every consumer idempotent.
- Test focus: producer schema tests; consumer idempotency tests; one flow test per saga.
- Review: commands disguised as events; missing dead-letter handling; event payloads leaking internal models.

### MVVM / MVC (UI boundary only)
- Rule: view → view model/controller → application; views hold no logic; view models don't touch platform UI types (MVVM).
- Test focus: view-model tests headless; a few UI tests on the device/browser (and state what headless tests don't prove, as Repo B does).
- Review: logic in code-behind/templates; view models calling infrastructure directly.

## 7. Fine-tune mode: drift list shape

The skill re-runs T0 detection, compares it with the doc, and shows one list; the user picks the items to apply; the skill edits only those sections and keeps hand-written prose. A no-op report is valid.

```md
| # | Section | Doc says | Repo shows | Proposal |
|---|---|---|---|---|
| 1 | T5 codemap | – | new module `src/Shipping` | add row B-shipping |
| 2 | T6 AD-2 | Billing reads orders via IOrderQueries | `BillingRepository` joins `orders` | add DV-3, or fix code (ticket) |
| 3 | T26 routing | row → `payments.md` | file renamed `billing.md` | fix link |
```

Mechanical checks (no tooling installed, run by the skill): named paths exist; every build unit has a T5 row; link targets resolve; sampled imports follow T6; budgets hold; marker block intact; ADR index matches files. Judgement checks: style still fits; split rule per boundary; fog items now answerable. Finish with a reader test: a fresh subagent, given only ARCHITECTURE.md and the links it follows from there, answers "where do I add X?", "may A depend on B?", "where do tests for Y go and what may they touch?", "what must a reviewer check when Z changes?".

## 8. Deliberately out of scope

| Topic | Reason |
|---|---|
| Installing or configuring enforcement (ArchUnit, NetArchTest, import-linter, dependency-cruiser, deptrac, Nx tags) | Decision: markdown only. Existing configs are read as evidence and linked in "Checked by". |
| CI pipelines, doc-site generators, link-check jobs | Same; drift checks run inside the skill. |
| Scaffolding folders or code for greenfield | Writes docs only; the tree is a `(planned)` decision, not files. |
| Style-specific coding rules (how to write a use case, DI lifetimes, language idioms) | Owned by language skills (`*-clean-architecture`, `*-ddd-architecture`, `*-testing`); the root names the style so they activate. No dependency on them. |
| Workflow content (step orchestration, commit grammar, PR template, label taxonomy, retro procedure, research process) | One owner per fact; avoids Repo B's bloat. The skill only routes (T30–T34). |
| Glossary curation and ADR authoring beyond the style/layout ADR | Owned by domain-modeling style skills or the team; the skill links and seeds at most. |
| Full threat modelling (STRIDE), compliance audits | Specialist work; T19 links an existing threat model. |
| Ops runbooks, on-call, SLO dashboards, capacity and cost modelling | Operational docs, not architecture entry points; T20 links them. |
| Generated API reference, class diagrams, C4 code level | Goes stale and duplicates code or schema files; link schema files instead. |
| Enterprise architecture (TOGAF, portfolio, capability maps across systems) | Beyond one repo. |
| Product docs, user manuals, executive summaries | Different audience; at most a T26 reading-path link. |
| Directory inventories / codemap dumps (Repomix, CODEMAP.md trees) | Opposite of progressive disclosure; research input at most. |
| Release management and versioning policy | Workflow doc, unless it is a public API rule (then T16). |
| Generated timestamps, "last updated" stamps | Noisy diffs; drift comes from comparison, not dates. |

## 9. Ticket seeds (wayfinder)

1. SKILL.md flow: modes, T0 inventory, question loop, dependency order (§4).
2. ARCHITECTURE.md overview template, index catalog, page frontmatter + role line, budgets (§5).
3. Boundary page template + split rule (T5).
4. Invariant/deviation record format with IDs (T6, T23).
5. Style kit references, one file per style (§6), loaded only for the chosen style.
6. Cross-cutting table + concept page template (T17–T22).
7. Testing matrix + review checks derivation (T24, T28).
8. Routing table + AGENTS.md marker block (T26, T27).
9. Workflow pointer rules and the write-vs-route decision (T30–T34; open in decisions.md).
10. Fine-tune drift list + mechanical checks + reader test (§7).
11. Greenfield path: style recommendation heuristics, `(planned)` markers, ADR 0001.
12. Question presets per topic for AskUserQuestion / Codex (§10).
13. Evals: no style stated → asks; deviation shown not hidden; accurate docs → no-op; routing precision; marker idempotence.

## 10. Question presets (one question round per topic)

Asked through the host's structured question tool (Claude `AskUserQuestion`: 2–4 options, "Other" is added by the tool; Codex: its equivalent). Option 1 is always the preset, labelled "(Recommended)", and the skill swaps in a detected value when the repo already answers it (e.g. an existing ADR folder). Alternatives are listed only when they fit; the skill drops any that the evidence rules out. Questions the repo settles are skipped and reported as "kept: …". Questions are ≤100 chars.

| # | Question | Preset (option 1) | Alternatives (when they fit) |
|---|---|---|---|
| T0 | Where should the architecture docs live? | `ARCHITECTURE.md` overview + `docs/architecture/` (index + pages) | Inside the existing doc site (mkdocs/docusaurus tree present) · Boundary pages next to code (packages already carry README/development.md) · Single `ARCHITECTURE.md` only (tiny repo, ≤2 boundaries) |
| T1 | Is this the system's purpose and its external actors? | Draft from README + detected SDKs/hosts | Narrower scope, list what's out (monorepo with several products) · Rewrite in your words (README stale) |
| T2 | Which quality goals rank top 3? | Evidence-ranked 3 from the ISO 25010 / WAF menu | Different top 3 (pick from menu) · Skip quality goals (library, prototype) |
| T3 | Are these the fixed constraints? | Detected runtime pins, hosting, compliance words | Add organizational/regulatory ones · None worth stating (greenfield, free choice) |
| T4 | Which architecture style should this repo follow? | Closest match to measured dependency direction, e.g. Clean Architecture | Second candidate with evidence (e.g. hexagonal) · Layered (CRUD-heavy, small team) · Vertical slice (feature-centric, thin domain) |
| T4b | How is it deployed and modularized? | Detected: single deployable or modular monolith | Microservices (many deployables found) · Modular monolith now, extraction criteria in ADR |
| T4c | Use DDD terms and patterns? | Yes if aggregates/contexts are visible, else No | Strategic only (contexts + glossary, no tactical patterns) · Tactical only |
| T5 | Is this the boundary list? | Detected build units grouped by ring/domain | Merge small units into one boundary · Split by domain instead of by layer |
| T5b | Which boundaries get their own page? | Those meeting 2+ split criteria + hot spots | All boundaries (≤6 total) · None yet, table only (greenfield/tiny) |
| T6 | Confirm the allowed-dependency matrix? | Style kit rules in project terms, mismatches as DV entries | Relax to measured reality (change rules, no DVs) · Strict layering (adjacent only) |
| T7 | Which paths must agents never edit? | Detected generated/vendored/merged-migration paths | None · Add paths (you name them) |
| T8 | Confirm the "if you add X, put it in Y" table? | Style kit rows mapped to observed folders and suffixes | Placement only, no naming column (naming already linted) · Add rows for frequent tasks |
| T9 | Start or link a glossary? | Link existing; else seed `GLOSSARY.md` when DDD is on | Glossary section on boundary pages (few terms) · No glossary |
| T10 | Are these the bounded contexts and their relationships? | 1:1 with boundaries, relationships read from code | Fewer, larger contexts (unclear domain) · Skip context map (single context) |
| T11 | Rich or anemic domain model? | Match the code's dominant habit | Rich aggregates guarding invariants · Anemic entities + services (default of the existing DDD skill packs) |
| T12 | Which notation for diagrams and models? | Mermaid; C4 context/container in overview, component on pages | PlantUML (already used) · Plain text ladders (no renderer, agent-first) · Structurizr DSL link (workspace.dsl exists) |
| T12b | Do specs map to boundaries? | Map existing spec folders (OpenSpec/spec-kit/Kiro) to boundary IDs | No spec tool: skip · Start `specs/<boundary>/` (user plans spec-driven work) |
| T13 | Which runtime flows should be drawn? | Top 1–3 risky or hot entry points as sequence diagrams | Text chains only (simple flows) · None yet |
| T14 | Who owns which data store, and how do migrations ship? | Owner per schema by namespace; migration rule from history | Shared database, documented as DV · One page per store (several stores) |
| T15 | How should integrations behave when the other side fails? | Per-system row from detected retry/timeout config | Uniform rule for all (throw → retry, idempotent webhooks) · Skip (no externals) |
| T16 | Which contracts are public, and what is the compatibility rule? | Detected schemas; additive-only, version on breaks | Consumer-driven contracts (many consumers) · Internal only, skip |
| T17 | How are errors handled across layers? | Dominant habit (e.g. results in domain, exceptions at edges) | Exceptions everywhere + global handler · Result types everywhere |
| T18 | What are the logging and observability rules? | Observed format + "never log PII/secrets" | OpenTelemetry traces + metrics (OTel present) · One line only |
| T19 | Where are authentication and authorization decided? | Authn at the edge, authz in use cases (or as detected) | All at the edge (simple roles) · Link existing threat model/security doc |
| T20 | Which environments exist, and where do secrets come from? | Detected envs from CI/config; secrets from detected vault, else env vars | Deployment page with C4 deployment diagram (several runtimes) · Skip (library) |
| T21 | Any performance or caching rules worth stating? | Only if T2 ranks performance; else skip | Hot-path table with targets · Caching rules only |
| T22 | Is i18n relevant? | Skip unless resource files detected | Detected locales + formatting rule |
| T23 | How should each measured deviation be recorded? | Accept as DV entry (widespread, stable) or "fix later" with ticket | Fix now (small, isolated) · Change the rule instead |
| T24 | Confirm test focus per boundary? | Style kit test focus mapped to real test projects | Add "may touch" limits (real DB/network) per row · Link existing test guide only |
| T25 | Where and how are decisions recorded? | ADRs in `docs/adr/`, Nygard short form, ADR 0001 for the style | Keep existing format/folder (detected) · MADR (options/drivers wanted) · No ADRs, decisions list in index |
| T26 | How should agents be routed to the pages? | Deep links from AGENTS.md (≤10) + overview pointer | Overview pointer only (≤3 pages, tiny AGENTS.md) · Index catalog pointer only |
| T26b | Which roles get a reading path? | Developer, reviewer, architect, new joiner | Add product/ops/support (their docs exist) · Developer + reviewer only |
| T27 | Where should the agent pointer block go? | Marked block in AGENTS.md; CLAUDE.md points to AGENTS.md | CLAUDE.md only (Claude-only repo) · Both files, same block (tools read one each) |
| T28 | Confirm the architecture review checks? | One check per invariant group + placement + DV + docs-match | Add style kit review checks · Link existing checklist, add only missing items |
| T29 | Show owners per boundary? | Skip unless CODEOWNERS or several teams | Owner column from CODEOWNERS · Owner in page frontmatter only |
| T30 | Who owns commit and branch rules? | Link existing; else stub `docs/workflow/commits.md` (Conventional Commits) | Route only, list as not yet documented · Keep in AGENTS.md (existing habit) |
| T31 | Which label set for PRs and the tracker? | Type + area (= boundary IDs) + status labels; link tracker doc | Keep existing label set (detected) · Area labels only · No labels |
| T31b | Who owns PR rules? | Link existing; else stub `docs/workflow/prs.md` | Route only · PR template only |
| T32 | How do post-mortems feed back? | Outcome becomes AD-n, DV-n or ADR; reports in `docs/postmortems/` | Existing incident folder · Retro notes only, no folder |
| T33 | Where do research notes go and when do they go away? | `docs/research/`, temporary; graduate to ADR/page/code comment, then delete | Keep in tracker tickets · Existing hand-off folder |
| T34 | Where does setup/onboarding live? | Link README quick start | Link CONTRIBUTING.md · Not yet documented |
| T35 | Which doc wins when two disagree? | Code > accepted ADR > page > overview gist; budgets stated in index | Docs win (spec-first repo) · No precedence line |

Fine-tune mode asks the same questions only for topics on the drift list, with "Keep as is" as an extra option next to the proposed fix.
