# pruner: independent gap analysis

## Pass 1: independent inventory

Written blind (no catalog read). Sources: own knowledge plus arc42 (https://arc42.org/overview), C4 (https://c4model.com), Diátaxis (https://diataxis.fr), 12-factor (https://12factor.net), OWASP ASVS (https://owasp.org/www-project-application-security-verification-standard/) and SAMM (https://owaspsamm.org), Google SRE book (https://sre.google/sre-book/table-of-contents/), Team Topologies (https://teamtopologies.com/key-concepts), DORA/Accelerate (https://dora.dev), AGENTS.md (https://agents.md), Gloaguen et al. 2026 "Evaluating AGENTS.md" (https://arxiv.org/html/2602.11988): context files gave no success gain and +20% cost; unnecessary requirements hurt, so keep agent docs minimal.

### Product and domain
- Purpose, users, problem; what the system is not (non-goals)
- System context: actors, external systems, trust boundaries (C4 L1, arc42 §3)
- Glossary / ubiquitous language; bounded contexts and context map
- Core business rules and invariants; key workflows / state machines
- Quality goals ranked (the 3-5 that drive design), quality scenarios
- Constraints: technical, organisational, legal, budget, deadlines
- Stakeholders and what each needs from the docs

### Structure and code
- Architecture style and why (layered, hexagonal, modular monolith, services, event-driven, plugin)
- Container / component view; module map with one line per module
- Dependency rules (who may import whom), enforced how (arch tests, lint)
- Where things go: "to add an X, touch Y" recipes
- Cross-cutting concepts: errors, logging, config, DI, i18n, time/zones, money/decimals, IDs
- Code generation, vendored code, generated files not to edit
- Public API surface vs internals
- Tech stack and versions; toolchain pinning
- Engineering principles, code style (being added separately)

### Data
- Data model / ERD of the core entities; ownership per store
- Storage choices and why; consistency model, transactions, idempotency
- Schema migration process, backward compatibility, expand/contract
- Data lifecycle: retention, archival, deletion, backups, restore tested
- Caching and invalidation; derived data, search indices, read models
- PII classification, data residency, encryption at rest
- Analytics / reporting flows; data contracts with downstream consumers
- Seed / fixture / test data

### Integration
- Inbound API contracts (REST/GraphQL/gRPC/events), versioning, deprecation
- Outbound dependencies: third parties, SLAs, rate limits, failure modes, sandbox vs live
- Messaging: topics, schemas, ordering, delivery guarantees, retries, DLQ
- Webhooks in and out, signature verification
- Auth between services; contract tests
- Anti-corruption layers; integration catalog (one row per partner)

### Runtime and ops
- Deployment view: environments, topology, regions, infra diagram
- Configuration and secrets management (12-factor III)
- Scaling model, statelessness, background jobs, schedulers
- Observability: logs, metrics, traces, dashboards, correlation IDs
- SLOs/SLIs, error budgets, alerting, on-call, runbooks, incident process
- Resilience: timeouts, retries, circuit breakers, degradation, DR, RPO/RTO
- Capacity, performance budgets, cost (FinOps)
- Feature flags and kill switches

### Security and compliance
- Threat model, trust boundaries, attack surface
- AuthN/AuthZ model, roles/permissions, tenancy isolation
- Secrets handling, key rotation
- Input validation, output encoding, crypto standards
- Supply chain: dependency policy, SBOM, signing, licence policy
- Audit logging; compliance regimes (GDPR, PCI DSS, SOC 2, HIPAA, sector licences, ISO 27001) and which code is in scope
- Vulnerability disclosure, security contacts
- ASVS level target, SAMM maturity

### Quality
- Quality attribute scenarios (performance, availability, maintainability, usability, accessibility, i18n)
- Fitness functions (Building Evolutionary Architectures): automated checks guarding the attributes
- Known technical debt and risks register
- Performance budgets; accessibility standard (WCAG level)

### Testing
- Test pyramid / strategy, test types per layer, where each lives
- How to run each kind, speed, required infra
- Test data, environments, flaky test policy, coverage expectations
- Contract, e2e, load, security tests; manual QA steps

### Delivery and process
- Branching, commits, PRs, review rules, merge targets
- CI/CD pipeline stages, gates, release process, versioning (semver), changelog
- Rollout: canary, blue/green, flags; rollback procedure
- DORA metrics; definition of done
- Issue tracker, ticket workflow, labels
- Dependency update policy

### Team and ownership
- Ownership map (CODEOWNERS), team types and interaction modes (Team Topologies)
- Who to ask, escalation, decision rights
- Onboarding path by role (dev, QA, ops, PM, security, new hire)
- Cognitive load boundaries

### Documentation itself
- Doc map / index; reading order per role; per-topic loading for agents
- Diátaxis split: tutorial, how-to, reference, explanation
- ADRs: format, status, supersession, index
- Doc ownership, freshness (last-reviewed), staleness detection
- Docs-as-code: lint, link check, diagrams-as-code (Mermaid/PlantUML/Structurizr), review in PRs
- Single source of truth: link rather than copy; generated reference (OpenAPI, schema docs)
- Language, terminology, tone

### Agent-specific
- Small root entry file (AGENTS.md/CLAUDE.md), pointers to topic files loaded on demand; context budget per file
- Exact commands: setup, build, run, test (single test), lint, format, typecheck, with expected duration
- Local / sandbox setup: required services, env vars, seeds, offline/mocked deps, known local failures
- Tool permissions: allowed/forbidden commands, network, destructive ops
- No-touch zones: generated code, migrations on main, vendored code, secrets, infra prod, lockfiles, public APIs
- Self-verification: definition of done for an agent change, which checks prove it
- Hand-off conventions, workflow for multi-step agent work
- Known traps / gotchas; "don't do X, do Y" from past mistakes
- Where to record decisions; when to stop and ask (escalation)
- Concurrency hazards (shared DBs, ports) when multiple agents run
- Instruction precedence when docs conflict; data vs instruction (prompt injection from repo content)
- Evaluation of the docs' effect on agents (do they help, cost)

### Project types
- Library/SDK: public API, compatibility/semver, supported platforms, deprecation, examples, packaging
- CLI: command tree, flags, exit codes, config files precedence, stdout/stderr contract, shell completion
- Mobile: app architecture, offline/sync, store release, review rules, min OS, push, permissions, crash reporting, forced upgrade
- Desktop: packaging, auto-update, code signing, OS integration, multi-platform builds
- Embedded/firmware: hardware targets, memory/timing budgets, RTOS, HAL, bootloader, OTA, flashing, HIL tests, safety standards (IEC 61508, ISO 26262)
- Game: engine, game loop, asset pipeline, frame budget, platform cert, save data, netcode
- Data/ML pipeline: DAG/lineage, schedules, backfills, data quality checks, model registry, training reproducibility, feature store, eval, drift
- IaC: module structure, state, environments, drift, plan/apply process, blast radius, policy-as-code
- Frontend SPA: routing, state management, design system, bundle budget, browser support, a11y, SEO/SSR, API client generation
- Monorepo: package graph, build system (Nx/Bazel/Turbo), affected-only builds, per-package docs and ownership
- Polyglot: per-language toolchains, cross-language contracts
- Legacy: as-is vs to-be, known dragons, strangler plan, characterization tests
- Regulated: traceability requirements→code→tests, validation evidence, change control, audit trails

### Lifecycle
- Greenfield: decisions open, target architecture, walking skeleton
- Migration: current vs target state, phases, coexistence, cutover, rollback
- Sunset: deprecation timeline, data export/deletion, consumers to notify, what not to invest in

## Pass 2: diff against the catalog (T0-T35 + decisions.md)

Overall: the catalog is strong on structure (T4-T11) and weak on what changes over time (release, compatibility, lifecycle) and on the agent operating contract (commands, guardrails, verification). It is service-shaped: T13/T16/T17/T18/T20/T21 assume a deployed backend. 36 topics plus testing and principles is a lot; Gloaguen et al. (https://arxiv.org/html/2602.11988) found context files raise agent cost ~20% without raising success, and extra requirements hurt. The catalog needs a core/conditional split more than more topics.

### 1. Gaps, ranked by value

| # | Gap | Catalog today | Humans | Agents | Applies to | Home |
|---|---|---|---|---|---|---|
| 1 | **Command contract**: exact setup/build/run/test (incl. single test)/lint/format/typecheck, expected duration, known local failures, toolchain quirks | Implied in T34 (onboarding prose) | Fast start | Highest-value agent content per AGENTS.md practice (https://agents.md); without it agents guess and burn turns | All | Root agent file or one `commands` page, not buried in onboarding |
| 2 | **Agent guardrails**: no-touch zones (generated, vendored, merged migrations, lockfiles, prod infra, public API), forbidden commands, when to stop and ask, instruction precedence on conflict | Scattered: T6 invariants, T28 checklist | Reviewers know what agents may change | Prevents the costliest mistakes; cheap in tokens | All | Agent entry (T27) + per-boundary frontmatter (`do_not_edit`) |
| 3 | **Self-verification / definition of done**: which checks prove a change per boundary, what evidence to leave | Partly T24, T28 | Consistent DoD | Agents stop too early or run too much (full suites) | All | Testing page + T27 pointer |
| 4 | **Release, versioning and compatibility**: semver, public vs internal API, deprecation policy, changelog, supported platforms/runtimes, backward-compatible schema/API change (expand/contract) | Missing; T16 covers contracts, not their evolution | Consumers and reviewers | Agents break public API silently | Library/SDK, CLI, mobile, any API with external consumers | Architecture (policy) + CONTRIBUTING (mechanics) |
| 5 | **Delivery pipeline and rollout**: CI stages that gate merge, environments promotion, rollout (flags, canary), rollback, who deploys | T20 lumps deployment with config; CI/rollback missing | Ops, release managers | Know which CI checks will run and what blocks merge | Deployed systems, mobile (store), firmware (OTA) | Short page; describe existing, don't set up (fits "no CI enforcement") |
| 6 | **Data lifecycle and privacy**: PII classification, retention, deletion, residency, backups/restore, migration process | T14 generic; T19 auth-centric | DPO, auditors, ops | Agents log PII, add columns without migration rules | Anything storing user data; regulated | T14 split into model vs lifecycle, or a privacy section |
| 7 | **Compliance and regulated scope**: regimes (GDPR, PCI, SOC2, HIPAA, sector licences), which code is in scope, traceability, change control, audit logging | Missing (T3 constraints at most) | Auditors, security | Agents must know "this folder is PCI scope: extra rules" | Regulated, fintech, health | Conditional topic; link to compliance system of record |
| 8 | **Lifecycle state: as-is vs to-be**: migration target, strangler phases, coexistence rules, sunset/deprecated areas "don't invest here" | T23 risks/debt only | Architects, planners | Agents otherwise extend the legacy path or copy deprecated patterns | Legacy, migrations, sunsetting | Per-boundary `status: active/legacy/deprecated` in frontmatter + one migration page |
| 9 | **Cross-cutting concepts catch-all** (arc42 §8): time zones, money/decimals, IDs, idempotency, multi-tenancy, feature flags, background jobs/scheduling | Partly T17, T21, T22 | Consistency | Agents reinvent these per change | Most | One page with short entries; promote to own page only when large |
| 10 | **Threat model and trust boundaries** | Implied in T19 | Security reviewers | Know where input is untrusted, where signatures are checked | Anything networked | Section of T19 |
| 11 | **Supply chain / dependency policy**: adding deps, licence policy, pinning, update cadence | Missing | Legal, security | Agents add deps freely | All, esp. libraries, regulated | Short section; link to tooling (Renovate etc.) |
| 12 | **Generated and vendored code map**: what is generated, by which command, never hand-edit | Implied T7 | Avoid lost edits | Agents edit generated files routinely | Codegen-heavy, monorepos, SDKs, gRPC/OpenAPI | T7 + guardrails |
| 13 | **Multi-agent / parallel-work hazards**: shared DBs, fixed ports, singleton resources, worktree rules | Missing | Rare | Real failure mode (Repo A's testing.md documents exactly this) | Integration-tested systems | Testing page / agent entry |
| 14 | **SLOs, on-call, runbooks, incident** | T18 observability, T32 post-mortem | Ops | Low for coding agents, except "which alerts does this change touch" | Deployed services | Link out: runbooks belong in ops tooling |
| 15 | **Accessibility and UX architecture** (design system, a11y level) | Missing | Frontend, product | Agents skip a11y | Frontend, mobile, desktop, games | Conditional topic |
| 16 | **Stakeholders and doc audience** | T26 reading paths cover roles | Fine | n/a | All | Covered enough; no new topic |
| 17 | **Cost / capacity (FinOps)** | Missing | Ops, leadership | Low | Cloud-heavy | Mention in T2/T3 only |
| 18 | **Fitness functions** (checks that guard quality goals) | T2 has goals, no "how verified" | Goals become testable | Agents get a check, not prose | All | One line per goal in T2: "guarded by: X / not guarded". Fits markdown-only. |

Also weak:
- T2 quality goals without scenarios/verification turn into adjectives. Require "scenario + how checked".
- T19 "security and auth" is too broad for one page in serious projects; allow split (authn/z, secrets, threat model).
- Testing (being added) must cover "repo has no tests" and characterization tests for legacy.

### 2. Project-type gaps (catalog assumes a backend service)

- **Library/SDK**: no public API surface, semver, deprecation, supported runtimes matrix, examples-as-tests, packaging/publishing. T13 runtime flows, T18, T20 deployment mostly N/A. T10/T11 often overkill.
- **CLI**: missing command tree, flags/config precedence, exit codes, stdout/stderr/JSON output contract, shell completion, distribution (brew, binaries). T16 should accept "CLI contract".
- **Mobile**: missing offline/sync, app store release and review, min OS, forced upgrade / API version skew with old clients, permissions, push, crash reporting. T20 "environments" ≠ store channels.
- **Desktop**: packaging, signing, auto-update, OS integration, multi-OS builds.
- **Embedded/firmware**: missing hardware targets, memory/timing/power budgets, RTOS/HAL layering, bootloader/OTA, flashing, HIL tests, safety standards. T21 must allow hard real-time budgets; T18 logging is constrained; T34 dev setup involves hardware.
- **Game**: engine conventions, asset pipeline, frame budget, save-data versioning, netcode, platform cert. "Domain model" is ECS/scene graph.
- **Data/ML pipelines**: missing DAG/lineage, schedules, backfills, idempotent reruns, data quality checks, data contracts, model registry, reproducibility, eval and drift. T13 should be "pipeline flows"; T14 needs schema evolution of datasets.
- **IaC**: missing state management, environment/stack layout, plan/apply process, blast radius, drift, policy-as-code, module versioning. "Domain model"/T10/T11 N/A; T5 boundaries = stacks/modules.
- **Frontend SPA**: missing routing, state management, component/design system, bundle and performance budgets, browser support, SSR/SEO, API client generation, a11y.
- **Monorepo**: catalog has one ARCHITECTURE.md. Needs per-package docs with a root index, package dependency graph, affected-only build/test commands, per-package ownership and frontmatter `applies_to` globs. Risk: one index that blows the context budget.
- **Polyglot**: per-language toolchains and commands; cross-language contracts; principles/code-style must be per language, not one page.
- **Legacy**: as-is vs to-be (gap 8), "dragons" list, characterization tests.
- **Regulated**: traceability and change control (gap 7).

Fix: tag each topic `applies_to_types` and `tier: core | conditional | optional`; inner research detects project type and only proposes matching topics. Core for any type ≈ T0, T1, T4/T5, T6, T7/T8, commands, guardrails, testing, T25, T27, T35.

### 3. Process gaps in the skill

- **Adoption with existing docs**: needs an inventory + map step (T0 starts this): keep/link/move/merge per existing doc, never rewrite unasked; default to linking. Respect existing hosts (mkdocs, Docusaurus, Confluence links, wiki).
- **Multiple contributors**: generated sections vs human-owned sections must be marked, or re-runs clobber edits. Per-page `owner`; re-run produces a diff/proposal, not silent overwrite. Merge conflicts on index files: generate the catalog from frontmatter so it can be rebuilt.
- **Partial runs**: need resumable state (which topics done, answers given) and the ability to run one topic (`--topic security`). Store decisions in the docs or a small state file, not only chat.
- **Huge repos**: inner research must sample and bound itself (by top-level boundary, by owner, by change frequency from git log), and say what it didn't read. Page count and per-page size budgets (lines/tokens) should be explicit.
- **No tests**: testing topic must handle "none": document the gap, recommend a first safety net (characterization/smoke), and give agents a fallback verification (build + run + manual check), not pretend.
- **Conflicting existing docs**: detect contradictions (doc vs doc, doc vs code), show evidence, ask which wins; code is the default truth for "what is", docs/ADRs for "what should be". Record resolution as ADR or deviation (T23).
- **Non-English teams**: choose doc language explicitly; keep code identifiers, commands and frontmatter keys in English; glossary may need bilingual terms (domain words in local language). Agents handle either, but mixed-language pages hurt search.
- **Migrating from another layout** (arc42 single file, C4/Structurizr, wiki export, ADR tools like adr-tools/log4brains): mapping table old section → new page; keep redirects/stubs so links don't break; preserve ADR numbering and history.
- **Versioning with code**: docs live in the repo and change in the same PR (docs-as-code); frontmatter `last_reviewed` / `verified_against: <commit>`; drift check on re-run (T35) compares paths in `applies_to` against git changes since last review. Released libraries may need docs per major version.
- **Fine-tune mode specifically**: must detect drift and stale pages, prune topics no longer relevant, not only add. Should be able to remove.
- **Cost control**: one question round per topic × 36+ topics is too many for a user; batch low-stakes topics, accept presets in bulk, ask only where the inner research found ambiguity.
- **Evaluating the result**: no step checks that the docs help agents (e.g. a sample task with and without, or a readability check by a fresh subagent). Cheap version: fresh subagent answers 5 routing questions from the docs only.

### 4. Should explicitly stay out

- **Runbooks, on-call, incident procedures**: live in ops tooling; link only. Stale fast, not architecture.
- **Generated API reference (OpenAPI, typedoc, schema dumps)**: generate and link; copying guarantees drift and burns context.
- **Lint-enforceable style rules** (formatting, import order): the linter is the source; docs say "run X". Only judgement-level principles belong in docs (Gloaguen et al.: redundant instructions cost tokens without benefit).
- **End-user / product docs, tutorials for customers**: different audience; Diátaxis tutorials for users go elsewhere.
- **Roadmap, backlog, sprint plans**: belong in the tracker; docs reference only architecture-relevant target state.
- **Secrets, credentials, live endpoints**: never in docs; name where they come from.
- **Tool setup** (CI config, ArchUnit, dependency-cruiser, hooks): already excluded by decision; correct.
- **Per-class/function documentation**: belongs in code comments.
- **Team HR/process** (meeting cadence, rituals): not architecture; ownership map (T29) is enough.
- **Commit/PR/labels/post-mortem/research workflow (T30-T33)**: arguably out. They are contribution process, not architecture; they belong in CONTRIBUTING.md or `docs/agents/` and should be routed to, not written by, an architecture skill. Recommend: route, and write only if no home exists. Same for T28 review checklist (keep only the architecture-rule part).
- **T12 spec-driven modelling** as a topic: it is a method (diagram notation) not content; make it a skill-level convention (mermaid default), not a page.

Sources: https://arc42.org/overview, https://c4model.com, https://diataxis.fr, https://12factor.net, https://owasp.org/www-project-application-security-verification-standard/, https://owaspsamm.org, https://sre.google/sre-book/table-of-contents/, https://teamtopologies.com/key-concepts, https://dora.dev, https://agents.md, https://arxiv.org/html/2602.11988 (ICLR 2026: https://iclr.cc/virtual/2026/10021142).
