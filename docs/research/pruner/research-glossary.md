# pruner: glossary research

Input: decisions.md glossary bullet (binding), claims-ledger (admission gate), research-topics T9, topic-groups G4, research-testing-principles §2.2 and §3.1, mattpocock `domain-modeling` and `codebase-design`. Fetched pages were read on 2026-12-11. `[memory]` marks facts not checked against the source in this session (mostly book wording and page numbers).

## 0. Results in brief

- **Two pages, one row format.** The domain glossary (`GLOSSARY.md` or the detected path) holds project terms from discovery. The engineering terms page (`docs/architecture/terms.md`) holds preset definitions the team confirmed. Both use `Term | Definition | Aliases | Avoid / not | Source`. They stay separate because they have different owners, loading profiles and sources, and because mattpocock `domain-modeling` keeps general programming terms out of `GLOSSARY.md` on purpose (§1.2).
- **Admission gate for engineering terms.** A model already knows the textbook definition, so restating it is inferable and costs tokens. A preset term is admitted only where the literature disagrees or common usage is wrong, and where the misuse changes a flow decision: commit type, review verdict, test placement or debt record. The opinion is the content.
- **Preset library of 40 terms in 7 packs.** 12 are core: refactoring, tidying, observable behaviour, legacy code, characterization test, seam, technical debt, unit test, integration test, test double, managed/unmanaged dependency, boundary. The design, DDD, delivery, ops, testing and flow packs are opt-in; style and type detection turns some of them on by default. A project page has at most 25 rows, ≤60 lines and ≤1.5k tokens, and is never always-loaded.
- **Overrides are first-class.** A team definition replaces the preset row, `Source` says what it overrides, and the saved answers keep the skill from proposing the preset again.
- **Flows use it.** Refine and plan use domain terms. The commit type has to match the term (`refactor:` means refactoring). Review gets one check, "change type honest", that proves a refactor or tidy PR changes no observable behaviour. Fine-tune counts avoid-terms and inconsistent usage in code, docs, PRs and tickets.
- **Two map tickets proposed** (§9): "Glossary pages and engineering term presets" and "Change-type honesty check and term drift".

## 1. Inputs and constraints

### 1.1 From this folder

- decisions.md: the skill proposes a glossary. Each term has synonyms or aliases, antonyms and terms to avoid, and an opinionated engineering definition from widely adopted literature. Domain terms come from discovery; engineering terms come from a preset the user confirms or overrides.
- research-topics T9: tier W if a glossary exists, otherwise O (DDD or non-obvious domain). Row format `Term | Meaning | Not to be confused with`. Budget is one line per term. Fine-tune signals are a code name that contradicts a term, and a term with no occurrence in code.
- topic-groups G4: T9 is conditional; pointer `GLOSSARY.md`; phases may load it at implement and review.
- research-testing-principles §2.2: Meszaros double kinds, Khorikov managed/unmanaged, and classicist as the preset school. The glossary must not contradict `testing.md`; one owner per fact.
- research-inner (Repo B): no root GLOSSARY.md; the glossary stays at its existing docs path. Use the detected path; never create a parallel file.
- Admission gate (claims-ledger): non-inferable, prevents a real mistake, cheap, checkable.

### 1.2 mattpocock formats (installed plugin)

- `engineering/domain-modeling/GLOSSARY-FORMAT.md`: `# {Context}` with a one-sentence description, then `## Language` and per term `**Term**:` with a 1–2 sentence definition and `_Avoid_: a, b`. Rules: be opinionated (pick one word, list the others under Avoid); define what it IS, not what it does; **only terms specific to this context, no general programming concepts**; group under subheadings. Multi-context repos use `GLOSSARY-MAP.md` with contexts and their relationships. Files are created lazily. `GLOSSARY.md` holds no implementation details.
- `engineering/codebase-design/SKILL.md`: an engineering vocabulary in the same `_Avoid_` style (module, interface, implementation, depth, seam, adapter, leverage, locality). It says seam should avoid "boundary", which it calls overloaded with DDD's bounded context.
- Consequences: (a) engineering terms can't go into a mattpocock `GLOSSARY.md` without breaking its own rule, so use two pages. (b) "Boundary" means three things across our sources: the skill's B-x boundary pages, Evans' bounded context, and the Feathers/codebase-design seam. The skill has to define it once (core row 12). (c) When a mattpocock glossary exists, adopt it in its own format (claims-ledger C-31) and only add a pointer.

## 2. Sources

| Source | Edition / date | Used for |
|---|---|---|
| Feathers, *Working Effectively with Legacy Code* | Prentice Hall, 2004 (only edition) | legacy code, seam, characterization test, sprout/wrap [memory: exact wording] |
| Fowler, *Refactoring* | 2nd ed., Addison-Wesley, 2018 (1st 1999) | refactoring, code smells (ch. 3 with Beck) |
| Fowler, DefinitionOfRefactoring https://martinfowler.com/bliki/DefinitionOfRefactoring.html | 2004-09-01, fetched | noun and verb definitions, "without changing its observable behavior" |
| Fowler, CodeSmell https://martinfowler.com/bliki/CodeSmell.html | 2006-02-09, fetched | "surface indication that usually corresponds to a deeper problem"; not always a problem; Beck coined it |
| Fowler, TechnicalDebt https://martinfowler.com/bliki/TechnicalDebt.html | 2019-05-21 (orig. 2003), fetched | cruft, interest, principal; origin hedged to Cunningham OOPSLA 1992 |
| Fowler, TechnicalDebtQuadrant https://martinfowler.com/bliki/TechnicalDebtQuadrant.html | 2009-10-14, fetched | prudent/reckless × deliberate/inadvertent; mess = reckless debt (vs Uncle Bob: a mess is not debt) |
| Cunningham, "The WyCash Portfolio Management System", OOPSLA '92 experience report | 1992 | origin of the debt metaphor [memory: wording; c2 page didn't render] |
| Fowler, TestDouble https://martinfowler.com/bliki/TestDouble.html | 2006-01-17, fetched | dummy, fake, stub, spy, mock |
| Meszaros, *xUnit Test Patterns* | Addison-Wesley, 2007 | test double taxonomy, SUT [memory: page refs] |
| Khorikov, *Unit Testing Principles, Practices, and Patterns* | Manning, 2020 | unit = unit of behaviour, observable behaviour vs implementation detail [memory: wording] |
| Khorikov, When to Mock https://enterprisecraftsmanship.com/posts/when-to-mock/ | 2020-04-15, fetched | managed vs unmanaged; mock only unmanaged |
| Beck, *Tidy First?* | O'Reilly, 2023 | tidying, separating structure and behaviour changes [memory: wording] |
| Beck, *Extreme Programming Explained* | 2nd ed. with Andres, Addison-Wesley, 2004 (1st 1999) | spike, simple design, YAGNI origin [memory] |
| Beck, *Test-Driven Development: By Example* | Addison-Wesley, 2002 | red-green-refactor [memory] |
| Fowler, BeckDesignRules https://martinfowler.com/bliki/BeckDesignRules.html | 2015-03-02, fetched | four rules: passes tests, reveals intention, no duplication, fewest elements |
| Fowler, Yagni https://martinfowler.com/bliki/Yagni.html | 2015-05-26, fetched | only for presumptive features; "does not apply to effort to make the software easier to modify" |
| Fowler, DesignStaminaHypothesis https://martinfowler.com/bliki/DesignStaminaHypothesis.html | 2007-06-20, fetched | design payoff line comes within weeks |
| Gamma, Helm, Johnson, Vlissides, *Design Patterns* | Addison-Wesley, 1994 | pattern = name, problem, solution, consequences; intent [memory: wording] |
| Evans, *Domain-Driven Design* | Addison-Wesley, 2003 | ubiquitous language, bounded context, aggregate, entity, value object [memory] |
| Evans, *DDD Reference* | 2015 | domain event added to the pattern language [memory] |
| Vernon, *Implementing Domain-Driven Design* | Addison-Wesley, 2013 | aggregate design rules (small, reference by id, one per transaction) [memory] |
| Fowler, BoundedContext https://martinfowler.com/bliki/BoundedContext.html | 2014-01-15, fetched | context = own consistent model and language |
| Martin, *Clean Architecture* | Prentice Hall, 2017 | SRP as "one actor", dependency rule [memory: wording] |
| Ousterhout, *A Philosophy of Software Design* | 2nd ed., Yaknyam, 2021 (1st 2018) | complexity, deep module, information leakage [memory: wording] |
| Parnas, "On the Criteria to Be Used in Decomposing Systems into Modules", CACM 15(12) | 1972 | information hiding |
| Hunt, Thomas, *The Pragmatic Programmer* | 20th anniv. (2nd) ed., Addison-Wesley, 2019 (1st 1999) | DRY = knowledge, orthogonality, tracer bullets, broken windows [memory: wording] |
| Metz, The Wrong Abstraction https://sandimetz.com/blog/2016/1/20/the-wrong-abstraction | 2016-01-20, fetched | "the fastest way forward is back"; inline, then re-extract |
| Humble, Farley, *Continuous Delivery* | Addison-Wesley, 2010 | deployment pipeline, continuous delivery |
| Fowler, ContinuousIntegration https://martinfowler.com/articles/continuousIntegration.html | rev. 2024-01-18, fetched | mainline at least daily; CI and long feature branches are mutually exclusive |
| Fowler, ContinuousDelivery https://martinfowler.com/bliki/ContinuousDelivery.html | 2013-05-30 (upd. 2014-08-12), fetched | delivery = releasable any time; deployment = every passing change goes live |
| Fowler, DeploymentPipeline https://martinfowler.com/bliki/DeploymentPipeline.html | 2013-05-30, fetched | staged build, fast stages first |
| Hodgson, Feature Toggles https://martinfowler.com/articles/feature-toggles.html | 2017-10-09 (first 2016-01-19), fetched | release, experiment, ops and permission toggles; release toggles live days to weeks |
| Fowler, StranglerFigApplication https://martinfowler.com/bliki/StranglerFigApplication.html | 2024-08-22 rewrite (orig. 2004 [memory]), fetched | gradual replacement alongside the old system |
| Forsgren, Humble, Kim, *Accelerate* | IT Revolution, 2018 | four key metrics |
| DORA metrics guide https://dora.dev/guides/dora-metrics/ | upd. 2026-01-05, fetched | five metrics now (adds deployment rework rate); don't use as targets or compare teams |
| Beyer et al., *Site Reliability Engineering* | O'Reilly, 2016; *The Site Reliability Workbook*, 2018 | SLI/SLO/SLA, error budget, postmortem culture |
| SRE book ch. 4 https://sre.google/sre-book/service-level-objectives/ | fetched | SLI, SLO, SLA one-liners |
| SRE book ch. 5 https://sre.google/sre-book/eliminating-toil/ | fetched | toil traits; overhead and lasting-value grunt work are not toil |
| Winters, Manshreck, Wright, *Software Engineering at Google* | O'Reilly, 2020 | Hyrum's law, test sizes, flakiness |
| Semantic Versioning 2.0.0 https://semver.org | 2013 [memory: date] | breaking change = incompatible public API change → major |
| Conventional Commits 1.0.0 https://www.conventionalcommits.org | 2019 [memory] | `refactor:` type: neither fixes a bug nor adds a feature (Angular convention) [memory] |
| Freeman, Pryce, *Growing Object-Oriented Software, Guided by Tests* | Addison-Wesley, 2009 | "only mock types you own" [memory] |

## 3. Engineering term library

Columns: one-line opinionated definition · source · common misuse · aliases (synonyms we accept as pointers to the term) · avoid / not (*avoid* = words not to use for this concept; *not* = a different concept people confuse with it, the antonym role) · the mistake it prevents for an agent or reviewer.

### 3.1 Core pack (12, preset on)

| Term | Definition | Source | Common misuse | Aliases | Avoid / not | Prevents |
|---|---|---|---|---|---|---|
| Refactoring | A change to internal structure, made in small behaviour-preserving steps, that leaves observable behaviour unchanged and keeps tests green throughout. | Fowler 2018; bliki 2004 | Any cleanup, rewrite or redesign, including ones that change behaviour or break the build for days | restructuring (in small steps) | avoid: cleanup, rework · not: rewrite, redesign, behaviour change, bug fix | A `refactor:` PR that quietly changes behaviour gets a light review and auto-merge eligibility it doesn't deserve |
| Tidying | A tiny refactoring (guard clause, rename, extract helper) that goes in its own commit or PR, before or after the behaviour change, never mixed in. | Beck 2023 | Drive-by edits inside a feature diff | tidy, tidy first | avoid: drive-by fix · not: refactoring project, feature work | Mixed diffs where a reviewer can't tell structural from behavioural lines; violates "no drive-by refactors" standards |
| Observable behaviour | What a client of the code (caller, user, other system, unmanaged dependency) can see: outputs, side effects on unmanaged dependencies, public contracts, errors. Everything else is implementation detail. | Khorikov 2020; Fowler 2004 | Treating internal calls or private method shapes as behaviour, or ignoring contract changes (schemas, error codes) | external behaviour, public behaviour | avoid: "logic" · not: implementation detail, internal structure | Tests asserting implementation details; refactors that change a response schema and call it "no behaviour change" |
| Legacy code | Code without tests, so it can't be changed safely. Age and technology don't matter. | Feathers 2004 [memory: preface wording] | "Old code", "code I didn't write", "the previous framework" | untested code | avoid: old code, cruft (as a synonym) · not: deprecated code, technical debt | An agent edits untested code directly instead of adding a characterization test or seam first; "legacy" labels used to excuse skipping tests |
| Characterization test | A test that pins what the code actually does now (bugs included) so it can be changed safely. It doesn't assert what the code should do. | Feathers 2004 | Writing "correct" expectations, which fail, and then "fixing" the code in the same change | pinning test, golden master | avoid: regression test (for this) · not: specification test, acceptance test | Behaviour changes hidden inside a "safety net" step; bug fixes smuggled into refactors |
| Seam | A place where behaviour can be changed without editing at that place (constructor parameter, interface, config, link point). | Feathers 2004; mattpocock codebase-design | Any interface, or "boundary" | test seam, enabling point (the switch) | avoid: hook, boundary (for this) · not: bounded context, module boundary | Agents adding a test-only interface everywhere instead of using an existing seam; mocking concrete classes they can't swap |
| Technical debt | Deficiencies in internal quality that make future change cost more (interest) until fixed (principal). Record it with its interest and where it is paid. Prudent/deliberate debt is a choice; a mess is reckless debt. | Cunningham 1992; Fowler 2019, quadrant 2009 | Any code someone dislikes; a backlog label with no cost stated; an excuse for sloppy work | cruft, debt | avoid: legacy (as a synonym), "tech stuff" · not: bug, missing feature, deviation (accepted, DV-n) | Agents "paying down" debt in unrelated PRs; DV-n deviations copied as patterns; debt tickets with no interest that never get prioritised |
| Unit test | A fast, in-process test of one unit of **behaviour** (possibly several classes) with no out-of-process dependencies, isolated from other tests. Not "one class". | Khorikov 2020 (classicist); Google "small" test (SWE@Google 2020) | Calling any test in a `UnitTests` project a unit test, including ones that hit a database; one test class per production class by rule | small test | avoid: class test · not: integration test, solitary test (mockist variant) | Tests placed in the wrong lane (slow DB tests in the fast suite); mock-everything tests that break on every refactor |
| Integration test | A test that runs the code together with at least one out-of-process dependency the project manages (own DB, own file store), with unmanaged ones doubled at the edge. | Khorikov 2020; Fowler Practical Test Pyramid | Any test larger than a unit, including end-to-end and tests against shared third-party sandboxes | medium test, component test (when service-scoped) | avoid: system test (vague) · not: end-to-end test, contract test, integrated test (Spotify) | Real calls to third-party sandboxes in CI; the wrong suite run in the implement step |
| Test double | Any stand-in for a real dependency in a test, one of five kinds: dummy (unused), stub (canned answers), spy (stub that records), mock (expectations verified), fake (working shortcut, e.g. in-memory repo). | Meszaros 2007; Fowler 2006 | Calling every double a "mock"; mocking libraries used for fakes and stubs | double | avoid: mock (as the generic word) · not: test fixture, test data | Interaction assertions (mocks) where a state check or fake fits, giving brittle tests; reviewers can't tell what a `MockRepo` verifies |
| Managed / unmanaged dependency | Managed: an out-of-process dependency only your app touches (your DB); use it for real in integration tests. Unmanaged: one others observe (payment provider, SMTP, shared bus); double it, and mock only to verify the outgoing call. | Khorikov 2020; When to Mock 2020 | Mocking your own database or repository; calling a real payment sandbox from tests | own vs external dependency | avoid: "external" alone (ambiguous) · not: in-process collaborator | Mocks of managed dependencies hide real query and mapping bugs; real unmanaged calls make tests flaky |
| Boundary | A unit of ownership in this baseline (B-x, one boundary page): what it owns, what it doesn't, its interface and local rules. With DDD on, a boundary normally matches one bounded context; it is never a seam. | pruner (this skill) | Used for layer, seam, network edge and bounded context at the same time | module, component (as the team names it) | avoid: area (unless it's the label), domain (for code units) · not: seam, layer, bounded context (unless declared equal) | Reviewers judging placement against different "boundaries"; clash with mattpocock codebase-design, where boundary is an avoid-word for seam |

### 3.2 Design pack (8, opt-in; preset on when principles page T37 is written)

| Term | Definition | Source | Common misuse | Aliases | Avoid / not | Prevents |
|---|---|---|---|---|---|---|
| Code smell | A sniffable surface hint that usually, not always, points to a deeper problem. It is a prompt to look, not a defect. | Fowler 2006; Fowler/Beck 2018 ch. 3 | Blocking review findings for "long method" alone | smell | avoid: violation · not: bug, rule breach | Reviewers blocking on smells; agents "fixing" smells outside the diff |
| YAGNI | Don't build a capability for a presumed future need. It doesn't apply to work that makes code easier to change. | Beck 2004; Fowler 2015 | Used against refactoring, tests or seams | – | avoid: "keep it simple" (vaguer) · not: no design, skipping refactoring | Plug-in points with one plug; also the opposite: rejecting a needed tidy as "YAGNI" |
| DRY | Every piece of knowledge has one authoritative representation. It is about knowledge, not identical-looking code. | Hunt, Thomas 2019 | Merging look-alike code that changes for different reasons | single source of truth | avoid: "no copy-paste" · not: WET/AHA (rule of three), wrong abstraction | Shared helpers coupling unrelated features |
| Wrong abstraction | A shared abstraction that callers bend with flags and conditionals. Inline it back into the callers, then re-extract. "Prefer duplication over the wrong abstraction." | Metz 2016 | Adding one more parameter to keep it shared | hasty abstraction (AHA) | not: DRY, design pattern | Agents extending a bad abstraction because it exists |
| Deep module | A module that hides a lot of behaviour behind a small interface. Complexity is whatever makes the system hard to understand or change; deep modules and information hiding reduce it. | Ousterhout 2021 | "Small classes are good" (classitis); pass-through layers called abstraction | – | avoid: "clean" (vague) · not: shallow module, wrapper | Many tiny pass-through classes and interfaces with one implementation |
| Information hiding | Decompose by the design decisions likely to change; each module hides one such decision. Information leakage is the same decision known in two places. | Parnas 1972; Ousterhout 2021 | Equated with `private` fields or getters/setters | encapsulation (narrower) | avoid: "layering" (as a synonym) · not: access modifiers | Splits by technical step (read/parse/save) that leak one format across modules |
| Single responsibility (SRP) | A module answers to one actor, so it has one source of change requests. It doesn't mean "does one thing". | Martin 2017 | Splitting every class to one method | – | avoid: "does one thing" · not: function cohesion | Splintering code into many tiny classes during "SOLID cleanups" |
| Design pattern | A named, reusable solution to a recurring problem in a context, with intent and consequences. The name communicates intent; a class suffix doesn't make a pattern. | Gamma et al. 1994 | `FooStrategy`/`FooFactory` names with no varying behaviour; patterns added preemptively | pattern | avoid: "best practice" · not: architecture style, idiom | Pattern-for-pattern's-sake classes that conflict with team standards (e.g. Repo A "no strategy classes") |

### 3.3 DDD pack (6, opt-in; preset on when style = DDD, T4c)

| Term | Definition | Source | Common misuse | Aliases | Avoid / not | Prevents |
|---|---|---|---|---|---|---|
| Ubiquitous language | The one vocabulary shared by domain experts and code within a bounded context. Code names use it word for word. | Evans 2003 | A glossary document no code follows | domain language | avoid: "business terms" · not: global company vocabulary | Synonym type names (Client/Customer/Customer) for one concept |
| Bounded context | The explicit boundary inside which one model and its language are consistent. The same word may mean something else outside it. | Evans 2003; Fowler 2014 | Equated with a microservice, a folder or a team by default | context | avoid: domain, module (as synonyms) · not: subdomain (problem space) | A shared model forced across contexts; terms leaking without translation |
| Aggregate | A cluster of objects changed as one consistency unit through its root. Keep it small, reference other aggregates by id, and change one per transaction. | Evans 2003; Vernon 2013 | Any object graph loaded together; an ORM navigation tree | – | avoid: "model" · not: entity, table | Cross-aggregate object references and multi-aggregate transactions |
| Entity | An object defined by identity that continues across changes of its attributes. | Evans 2003 | Every ORM-mapped class | – | avoid: "table class" · not: value object, DTO | Equality bugs; mutable "entities" for value concepts |
| Value object | An immutable object defined only by its attributes, with no identity (Money, DateRange). | Evans 2003 | Mutable DTOs; primitives instead (primitive obsession) | value | avoid: DTO · not: entity | Invariants re-checked at every call site |
| Domain event | A record of something that happened in the domain, named in past tense in the ubiquitous language. | Evans 2015 [memory]; Vernon 2013 | Commands named as events (`SendEmail`); technical events (`RowUpdated`) | event | avoid: message, notification (as a synonym) · not: command, integration event (cross-context contract) | Events that tell the receiver what to do, coupling producer to consumer |

### 3.4 Delivery pack (7, opt-in; preset on for deployed services)

| Term | Definition | Source | Common misuse | Aliases | Avoid / not | Prevents |
|---|---|---|---|---|---|---|
| Continuous integration | Everyone merges to mainline at least daily, and each merge is verified by an automated build with tests. A CI server alone isn't CI. | Fowler 2024 rev. | "We have CI" = a build server running on long-lived feature branches | trunk-based development (close) | avoid: "the CI" for the server (say pipeline) · not: build server, feature branching | Week-long agent branches presented as "CI green" |
| Continuous delivery / deployment | Delivery: every change is kept releasable, and deploying is a business decision. Deployment: every change that passes goes live automatically. | Humble, Farley 2010; Fowler 2013/2014 | Used as synonyms | CD (ambiguous: say which) | not: each other | Autonomy-ladder rules that assume auto-deploy where only delivery exists |
| Deployment pipeline | The staged automated path from commit to production, with fast checks first and slower ones later. Each stage raises confidence. | Humble, Farley 2010; Fowler 2013 | Any YAML file | pipeline | avoid: "the CI" · not: build script | Gate rows (quality-gates.md) that don't say which stage runs what |
| Feature toggle | A runtime switch that changes behaviour without a code change. Name the kind: release (days to weeks, then remove), experiment, ops (kill switch), permission (long-lived). | Hodgson 2017 | Every config flag; release toggles left forever | feature flag | avoid: config setting · not: branch, permission system (unless that kind) | Dead toggles; toggles used where a branch by abstraction or seam fits; rollback plans that rely on a toggle that doesn't exist |
| Strangler fig | Replace a system gradually: build the new parts alongside it, route behaviour over piece by piece, retire the old. | Fowler 2004/2024 | "Big-bang rewrite in a new repo" called strangler | incremental replacement | not: rewrite | Plans that freeze the old system until the new one is "done" |
| Breaking change | An incompatible change to anything consumers rely on: public API, schema, message, CLI flag, documented and (Hyrum's law) observed behaviour. Under semver it needs a major version. | semver 2.0.0; Winters et al. 2020 | Only counting compile-level signature changes | incompatible change | not: refactoring (which by definition has none) | Refactors that change error codes or ordering consumers rely on |
| DORA metrics | Delivery measures: change lead time, deployment frequency, failed deployment recovery time, change fail rate, deployment rework rate. Track trends; never set them as targets or compare teams. | Forsgren et al. 2018; dora.dev 2026 | Team KPIs and targets | four keys (older set) | avoid: velocity · not: productivity score | Agents or flows optimising for deploy count; the baseline records them only as links (map: out of scope) |

### 3.5 Ops pack (4, opt-in; preset on when the ops tier ≠ none)

| Term | Definition | Source | Common misuse | Aliases | Avoid / not | Prevents |
|---|---|---|---|---|---|---|
| SLI / SLO | SLI: a precisely defined measure of one aspect of service level. SLO: the target value or range for an SLI. (SLA: a contract with consequences.) | Beyer et al. 2016 ch. 4 | Uptime % with no measurement point; SLO used for SLA | indicator / objective | not: SLA, KPI, alert threshold | "Monitoring" evidence in DoD that names no measurable signal |
| Error budget | 1 − SLO over a window: the unreliability you may spend on change. When it's spent, reliability work comes first. | Beyer et al. 2016 | A count of incidents | budget | not: SLA penalty | Releasing risky changes while the budget is exhausted |
| Toil | Manual, repetitive, automatable, tactical production work with no lasting value that grows with the service. Meetings (overhead) and grungy work with lasting value are not toil. | Beyer et al. 2016 ch. 5 | "Work I don't like" | – | not: overhead, engineering work | Automation tickets justified by dislike, not by toil traits |
| Postmortem | A blameless written review of an incident: impact, timeline, contributing causes, owned action items. | Beyer et al. 2016; Workbook 2018 | Blame report; a single "root cause" | post-incident review (PIR), retro (narrower) | avoid: root cause (singular), "who broke it" · not: incident ticket | Action items that never reach an ADR or boundary line (C-45) |

### 3.6 Testing extras (1) and flow pack (2), opt-in

| Term | Definition | Source | Common misuse | Aliases | Avoid / not | Prevents |
|---|---|---|---|---|---|---|
| Flaky test | A test that passes and fails on the same code. Quarantine it with an owner and fix the cause (time, order, async, shared state, remote calls). | Fowler 2011; Winters et al. 2020 | Retried until green; "known failure" with no owner | non-deterministic test | not: known local failure (environmental, documented), failing test | Agents re-running until green and calling it verified |
| Spike | A time-boxed throwaway experiment that answers one question. The output is the answer, and the code is deleted. | Beck 2004 | Spike code merged as the feature | prototype (throwaway) | not: tracer bullet, MVP | Spike branches merged without tests |
| Tracer bullet | A thin end-to-end slice of real, kept, production-quality code through all layers, used to find the path early. | Hunt, Thomas 2019 | Called a prototype and thrown away, or a prototype kept as one | walking skeleton (close) | not: spike, prototype | Choosing the wrong flow (spike vs deliver) for a ticket |

Library total: 12 + 8 + 6 + 7 + 4 + 1 + 2 = **40**. Left out because a model knows them and teams rarely disagree, so they fail the non-inferable test: KISS, Law of Demeter, tell-don't-ask, composition over inheritance (owned by `principles.md` T36–T37 if chosen), Conway's law, broken windows, orthogonality, SUT, regression, idempotency. Each can be added via "Other".

## 4. Glossary page format and the two-page split

### 4.1 Row format (both pages)

```md
---
summary: Engineering terms as this team uses them; definitions override general usage.
read_when: classifying a change (refactor, tidy, fix, feat), reviewing tests or doubles, naming debt or legacy work
---
# Engineering terms
Role: reviewer, developer, agent. Domain words live in [GLOSSARY.md](../../GLOSSARY.md).

| Term | Definition | Aliases | Avoid / not | Source |
|---|---|---|---|---|
| Refactoring | Behaviour-preserving structural change in small steps; tests stay green and unchanged. | restructuring | avoid: cleanup · not: rewrite, behaviour change | Fowler 2018 |
| Legacy code | Code in `Web.Legacy/`, frozen until strangled. Untested code elsewhere is "untested". | old app | not: untested code | team, overrides Feathers 2004 |
```

- One row per term; the definition is ≤30 words; Aliases are words that point here; `Avoid / not` holds `avoid:` (don't use for this) and `not:` (a different concept). Anchors come from the term (`#refactoring`) so review checks can cite `terms.md#refactoring`.
- The misuse and "prevents" columns of §3 stay in the skill's reference file. They justify the preset during the question round but are not written to the project (admission gate: cheap).
- Domain `GLOSSARY.md` uses the same columns, with `Source` = where discovery found it (`src/Billing/Payout.cs`, a ticket key, or "product owner"). If a mattpocock-format glossary exists, keep its `**Term**: … _Avoid_:` format and don't convert it (adopt, C-31).

### 4.2 One page or two

| Option | For | Against |
|---|---|---|
| **Two pages (preset)**: `GLOSSARY.md` (domain, detected path) + `docs/architecture/terms.md` (engineering) | Compatible with mattpocock `domain-modeling` (no general terms in GLOSSARY.md); different load profiles: domain at refine/plan/implement, engineering at commit/review; different owners (product vs engineering) | Two lookups; a term like "boundary" must pick a page (engineering) |
| One page, two sections | One link, one file to keep in sync | Breaks the mattpocock rule; a domain-only reader loads engineering rows; harder to adopt existing glossaries |
| Engineering rows inline on `testing.md` / `principles.md` | No new page | The change-type terms (refactor, tidy) have no home; reviewers can't cite one anchor |

Multi-context repos follow `GLOSSARY-MAP.md` (mattpocock); `terms.md` stays single, since engineering terms don't change per context. A context that overrides one (rare) puts a row on its boundary page under "Differs from defaults".

### 4.3 Size budget

- Library in the skill reference: ≤40 entries, about 7 columns each, loaded only in the glossary question round.
- `terms.md`: core 12 + ≤13 opt-in = **≤25 rows, ≤60 lines, ≤1.5k tokens**. Over budget, a new row has to replace one (admission gate 3). Never in the AGENTS.md block, never always-loaded; the review and commit steps load it via routing.
- `GLOSSARY.md`: setup seeds 5–10 terms, ≤30 per context, 1 row per term (T9 budget).
- AGENTS.md block: one routing row, e.g. "Naming a type or ticket → GLOSSARY.md; classifying a change → docs/architecture/terms.md".

## 5. Question round

The glossary round slots into G4 (topic-groups §4 row 5), after style (T4c decides the DDD pack) and before G5 testing, so `testing.md` reuses the confirmed test terms.

| # | Question (≤100 chars) | Preset (option 1) | Alternatives |
|---|---|---|---|
| Q1 | "Use the 12 core engineering terms plus the packs your stack turned on?" | Core 12 + auto packs (Design if T37 written, DDD if style = DDD, Delivery if deployed service, Ops if ops tier ≠ none) | Core 12 only · Pick packs · Link the team's existing definitions (adopt) · No engineering terms · Other |
| Q2 | "Does your team define any of these terms differently? Pick to override." | None (multi-select over the chosen rows; B bulk-confirm screen) | Pick terms → one follow-up per term: "Your definition of X?" with "keep preset" and "drop term" · Other |
| Q3 | "Start GLOSSARY.md with these N domain terms found in code and tickets?" | Yes, at the detected path (or `GLOSSARY.md`), 5–10 ambiguous or project-specific nouns with found synonyms as Avoid | Glossary section on boundary pages (few terms) · Link existing glossary · No domain glossary · Other |
| Q4 | "Keep domain terms in GLOSSARY.md and engineering terms in docs/architecture/terms.md?" | Two pages | One page, two sections · Engineering rows on testing/principles pages · Other |

Q4 is repo-answered (bulk-confirm) when a glossary already exists. Q3's candidates come from the inner researcher: frequent nouns in type names, ticket titles and docs that occur with ≥2 spellings or synonyms (`Client`/`Customer`/`Customer`), or that differ between boundaries. Each candidate comes with its found aliases, so the user picks the canonical word, as mattpocock's "be opinionated" rule asks.

Greenfield: Q1 the same; Q3 seeds from the pitch, optional.

## 6. Overrides

- **Replace, don't annotate.** The team's definition becomes the row. `Source` = `team, overrides <preset source>` (e.g. "team, overrides Feathers 2004"). The preset text isn't kept on the page.
- **Keep the freed word usable.** If the override takes a word away from its literature meaning, add the literature concept under its own name (example above: "legacy" = the old app, so untested code becomes "untested code").
- **ADR only when a gate changes.** If an override changes a flow decision (e.g. "refactor may update snapshot files", "unit tests may use the in-memory DB"), the skill proposes a short ADR, since it is hard to reverse and surprising (domain-modeling ADR test). Otherwise the row is enough.
- **Saved answers.** `.pruner.yml` records `glossary.overrides: [legacy-code, unit-test]` and `glossary.dropped: [...]`, so fine-tune never proposes the preset again (claims-ledger C-34, C-43). Fine-tune may raise an override only when usage contradicts the team's own definition (§7).
- **Precedence.** Project page > style kit > preset library. A boundary's "Differs from defaults" row > `terms.md`.
- **Conflict with standards docs.** If a standards doc already defines the term (e.g. Repo A `testing.md`), the row links it (`Source: docs/agents/testing.md`) instead of restating it; one owner per fact.

## 7. Fine-tune drift signals

Each signal produces a drift row (doc says / usage shows / proposed fix), propose-then-apply (C-41). Thresholds: ≥3 hits since the last run, or any hit in a merged PR's title or commit type. Sample the last 50 merged PRs and 200 commits on big repos.

| Signal | Where | Detect (cheap) | Proposed fix |
|---|---|---|---|
| `refactor:`/`tidy` change that altered behaviour | commits, PRs | commit type `refactor` whose diff edits or deletes test assertions, snapshots, golden files, API or message schemas, or migrations | Point the review check at it; if frequent, raise "change type honest" from review-only to DoD (C-44 ladder) |
| Avoid-term in domain code | type, file and table names | `rg -w` for each `avoid:` word in identifiers (`Client` when the glossary says Customer) | Rename ticket (side finding → sub-task), or make the word an alias, or override |
| Term with two meanings | across boundaries, docs | same noun, different fields/invariants in two boundaries; docs define it twice | Qualify per context (`GLOSSARY-MAP.md`) or split terms |
| Domain term unused | glossary vs code, tickets | 0 hits in code and the last N tickets | Drop or mark "planned" |
| New frequent term | tickets, PR titles | noun in ≥3 recent ticket titles, not in the glossary | Propose a glossary row (Q3 shape) |
| "mock" for any double | test code names | `Mock*` classes that are fakes (have state, no expectations) | Rename per double kind, or override "mock" if the team insists |
| "unit test" hits a DB/network | test projects | unit project references DB driver, HTTP client, Testcontainers | Move tests or fix the lane name; consistency with `testing.md` |
| "legacy" for tested code | folder names, tickets, ADRs | `Legacy`/`legacy` path or label where coverage exists | Rename to the real concept (deprecated, v1, old app) or override |
| "tech debt" with no interest | tickets, DV-n rows | debt items with no cost, owner or location | Rewrite as DV-n with interest, or close |
| Override contradicted by own usage | PRs, code | team definition says X; ≥3 recent uses mean Y | Ask: update override or fix usage |
| Avoid-term in docs or AC | baseline pages, ticket AC | `avoid:` words in `docs/` and recent AC | Edit the doc line; flag the AC wording at refine |

"No change" is a valid outcome. Lines never cited by a reviewer or drift row across two runs are offered for deletion (admission gate 2).

## 8. How flow phases use it

| Phase | Uses | Rule |
|---|---|---|
| Refine | `GLOSSARY.md` | AC and ticket text use domain terms; an avoid-term or unknown noun gets "did you mean <term>?" or a proposed new row (domain-modeling "challenge against the glossary") |
| Plan | both | New types are named with glossary terms; the change type is classified with `terms.md` (refactoring / tidying / fix / feature / breaking change); a refactor plan lists the characterization tests or seams needed if code is legacy |
| Implement | `terms.md` rows for refactoring, tidying, test double, managed/unmanaged | Tidyings in separate commits; the commit type matches the term; doubles named by kind; managed deps real in integration tests |
| Check | – | For `refactor`/`tidy`: the same test set passes before and after (run on base and head) |
| Review | `terms.md#refactoring`, `#observable-behaviour`, `GLOSSARY.md` | Check **"Change type honest"** (one of the ≤8, C-35): for a refactor or tidy PR, (a) no existing assertion, expected value, snapshot or golden file changed or removed (moves and renames OK); (b) no public contract changed: API/message schema, migration, error code, config default, CLI flag (breaking change row); (c) new tests are characterization tests only. Verdict on failure: "mislabelled change: split into tidy + behaviour PR, or relabel fix/feat". Fold in "new domain term not in glossary / avoid-term in new names" as a non-blocking note. Trigger/safe/unrelated triple (C-40): trigger = `refactor:` PR that edits an assertion; safe = `refactor:` PR that only extracts methods; unrelated = `feat:` PR |
| Verify | `GLOSSARY.md` | Evidence quotes AC in domain terms |
| Deliver | `terms.md` | PR title type equals the classified change type; autonomy ladder: "refactor + honest check passed + structural delta none" is a candidate for the auto-merge tier |
| Post-mortem | ops pack | Blameless; contributing causes, not one root cause; a new trap becomes a boundary line |

Loading profile: `terms.md` loads at plan (classification), review and deliver; `GLOSSARY.md` at refine, plan and implement. Neither is loaded for tasks that touch no naming and no change classification, which keeps the ≤2k budget (C-24).

## 9. Claims (for the ledger)

IDs `G-1…` avoid the former C-55–C-65 clash noted in topic-groups; merged into claims-ledger.md under the same IDs.

| ID | Claim | Source(s) | Strongest critic | Evidence | Verdict | Falsified if |
|---|---|---|---|---|---|---|
| G-1 | Engineering terms page with preset definitions, admitted only where usage is contested and a flow decision depends on it | decisions.md; Fowler/Feathers/Khorikov | Gloaguen: models know textbook terms, so restating is inferable; mattpocock: no general terms in a glossary | our experience | preset (core 12) | Eval agents classify change types and doubles as well without `terms.md` |
| G-2 | Two pages, one row format | mattpocock GLOSSARY-FORMAT; Repo B path rule | One link is simpler | practitioner | preset | Users merge pages on most runs |
| G-3 | Domain glossary proposed when discovery finds ≥5 ambiguous terms (upgrades T9 from opt-in) | decisions.md; Evans; T9 | research-topics T9: only for DDD/non-obvious domains | practitioner | preset (conditional on discovery) | Seeded terms show no code-name convergence across two fine-tunes |
| G-4 | "Change type honest" review check for refactor/tidy PRs | Fowler refactoring def.; Beck Tidy First?; Conventional Commits | Anthropic: reviewers asked to find problems find something; assertion edits during legit moves cause false positives | untested | core preset (one of ≤8 checks) | False-positive rate on real refactor PRs above a set rate, or no mislabelled PR caught in a quarter |
| G-5 | Overrides replace rows and persist in saved answers | decisions.md "presets overridable"; C-34, C-43 | none found | our experience (Repo A standards) | core preset | Fine-tune re-proposes overridden presets |
| G-6 | Term drift scan (avoid-terms, double meanings, mislabelled commits) on fine-tune | T9 fine-tune; domain-modeling "cross-reference with code" | matklad: revisit rarely; noise | practitioner | preset | Most drift rows are dismissed by the user |

Eval hook: same refactor and feature diffs, reviewers with and without `terms.md`; metrics: mislabelled-change detection, false positives, doc tokens loaded.

## 10. Proposed map tickets

### Glossary pages and engineering term presets
`wayfinder:grilling`

## Question

Which engineering terms make the core 12 and which packs turn on by detection; is the split two pages (`GLOSSARY.md` + `docs/architecture/terms.md`) with one row format (`Term | Definition | Aliases | Avoid / not | Source`); how do overrides replace rows and persist; how is T9 re-tiered now that decisions.md says the skill proposes a glossary; and who owns test terms, `terms.md` or `testing.md`?

Context: research-glossary.md §3–§6, §9 (G-1–G-3, G-5); decisions.md glossary bullet; research-topics T9; topic-groups G4; mattpocock `domain-modeling/GLOSSARY-FORMAT.md` (no general terms) and `codebase-design` (boundary as avoid-word for seam); research-testing-principles §2.2; research-inner Repo B glossary path rule; claims-ledger admission gate, C-31, C-34.
Blocked by: Core and conditional topics per project type; Evidence gate for presets; File layout, frontmatter and stable IDs; Adopting existing docs.

### Change-type honesty check and term drift
`wayfinder:grilling`

## Question

What exactly makes a refactor or tidy PR "behaviour-preserving" for the review check (which assertion, snapshot, schema, migration and contract edits count; moves and renames allowed), what is its trigger/safe/unrelated triple, does it gate the autonomy ladder, and which term-drift signals and thresholds does fine-tune scan across code, docs, PRs and tickets?

Context: research-glossary.md §7–§8, §9 (G-4, G-6); claims-ledger C-35, C-40, C-41, C-44; decisions.md review-loop and autonomy-ladder bullets; Fowler DefinitionOfRefactoring (2004); Beck *Tidy First?* (2023); Conventional Commits `refactor` type.
Blocked by: Glossary pages and engineering term presets; Structural-fit review contract; Baseline freeze and drift contract; Autonomy ladder and auto-merge eligibility.

Wiring additions: "Testing and principles presets" ← Glossary pages and engineering term presets (test terms reused). "SKILL.md and references split" ← both tickets (adds `references/glossary-presets.md`). "Rule escalation and retirement on fine-tune" ← Change-type honesty check and term drift.

## 11. Open points

- Whether the core 12 really pass the deletion test is untested; G-1's eval decides whether `terms.md` stays preset or drops to opt-in.
- "Boundary" is the skill's own word; if users push back, the skill could adopt "module" (codebase-design) and keep B-x as the ID only.
- Non-English teams (research-gaps): domain terms may be bilingual (`Term (nl)` alias); engineering terms stay English.
- Book wording marked [memory] (Feathers preface, Khorikov, Beck 2023, Evans, Martin, Ousterhout, Hunt/Thomas, Conventional Commits `refactor` description) should be checked against the books before quoting them in the skill.
