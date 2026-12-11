# pruner: testing strategy and engineering principles

Input: `decisions.md` (binding), `research-topics.md` (format, T24, §6 style kits, §10 presets). This file extends T24 into sub-topics T24a–T24f and adds the new topics T36–T40 (engineering principles and code style; `decisions.md` reverses the §8 "owned by language skills" row). Format matches research-topics §3: Why / Tier / Detect / Ask / Write / Fine-tune / Greenfield / Budget. URLs marked (fetched) were read in this pass; the others are established references not re-fetched here, so check them before quoting.

## 0. Results in brief

- **Two pages, not one.** `docs/architecture/testing.md` (T24 + T24a–f, ≤80 lines) and `docs/architecture/principles.md` (T36–T40, ≤80 lines). The code-style part (T40) moves to `docs/architecture/code-style.md` only when it passes 25 lines, which is rare because formatting goes to the formatter. Run commands, local setup and runner quirks stay in the existing test guide (e.g. `docs/agents/testing.md`); the skill links it and never copies it.
- **Existing standards docs win.** If the repo already has a coding-standards or testing doc (Repo A: `docs/agents/coding-standards.md`, `docs/agents/testing.md`), the preset is "link it and add only the missing items". The skill never writes a second copy of a rule.
- **Every principle is a choice, not a law.** Each question has an evidence-picked preset and a fair opposing preset. Example: "polymorphism over switch" and "linear methods, no strategy classes" are both first-class answers; the skill measures which one the code follows and recommends that.
- **Phrasing rule for agents.** Principles are written as `Do / Don't / Example in project terms` rows, one rule per row, with a "why" clause of ≤10 words. No essays, no MUST/NEVER shouting, no generic SOLID lectures. Anthropic's Claude Code memory guidance asks for specific, concise instructions (https://code.claude.com/docs/en/memory).
- **Shape follows the deployment unit.** Pyramid for a rich domain core (clean, hexagonal, DDD). Trophy for UI and thin-domain web apps, and for vertical slice. Honeycomb for microservices and for modules of a modular monolith tested through their API. The ice-cream cone is only ever named as a deviation (DV-n).
- **Schools map to managed vs unmanaged dependencies.** The preset is classicist ("sociable") tests: real collaborators in-process, real managed dependencies (your own DB) in integration tests, and doubles only at unmanaged edges (payment provider, email, broker) (Khorikov). Mockist (London/GOOS) is the alternative where the code already uses role interfaces and outside-in TDD.

## 1. Sources

| Source | Used for |
|---|---|
| Fowler / Vocke, The Practical Test Pyramid (fetched) https://martinfowler.com/articles/practical-test-pyramid.html | Pyramid layers, "push tests down", ice-cream cone as anti-pattern, AAA = given-when-then, agree on terms per team |
| Fowler, TestPyramid bliki https://martinfowler.com/bliki/TestPyramid.html; Cohn, *Succeeding with Agile* (2009) | Origin of the pyramid (unit, service, UI) |
| Kent C. Dodds, The Testing Trophy and Testing Classifications (fetched) https://kentcdodds.com/blog/the-testing-trophy-and-testing-classifications | Trophy: static, unit, integration, e2e; "Write tests. Not too many. Mostly integration."; confidence as ROI |
| Spotify Engineering, Testing of Microservices (2018) (fetched) https://engineering.atspotify.com/2018/01/testing-of-microservices | Honeycomb: mostly integration tests, few implementation-detail tests, ideally no "integrated" tests (tests that pass or fail on another system's correctness) |
| Fowler, Mocks Aren't Stubs (fetched) https://martinfowler.com/articles/mocksArentStubs.html | Dummy/fake/stub/spy/mock (Meszaros), state vs behaviour verification, classical vs mockist; Fowler is a classicist |
| Fowler, UnitTest bliki https://martinfowler.com/bliki/UnitTest.html | Solitary vs sociable unit tests |
| Khorikov, *Unit Testing Principles, Practices, and Patterns* (Manning 2020) https://www.manning.com/books/unit-testing; When to Mock https://enterprisecraftsmanship.com/posts/when-to-mock/; Unit Testing Dependencies https://enterprisecraftsmanship.com/posts/unit-testing-dependencies/ (search results) | Unit = unit of behaviour (classicist); managed vs unmanaged out-of-process dependencies; mock only unmanaged ones, and only at the system edge; observable behaviour vs implementation details |
| Freeman & Pryce, *Growing Object-Oriented Software, Guided by Tests* http://www.growing-object-oriented-software.com/ | London/mockist school, outside-in TDD, "mock roles, not objects", "only mock types you own" |
| Winters, Manshreck, Wright, *Software Engineering at Google*, ch. 11 (fetched) https://abseil.io/resources/swe-book/html/ch11.html | Size (small: one process, no I/O or sleep; medium: one machine, localhost; large: many machines) vs scope (narrow/medium/large); ~80/15/5 mix; flakiness hurts past ~1%; coverage only shows a line ran; prefer real dependencies over doubles |
| Fowler, TestCoverage https://martinfowler.com/bliki/TestCoverage.html (fetched) | Coverage finds untested code; a target breeds bad tests; suspicious of 100% |
| Fowler, Eradicating Non-Determinism in Tests https://martinfowler.com/articles/nonDeterminism.html | Quarantine flaky tests, fix causes (isolation, async waits, time, remote services) |
| Fowler, GivenWhenThen https://martinfowler.com/bliki/GivenWhenThen.html; Osherove, naming standards https://osherove.com/blog/2005/4/3/naming-standards-for-unit-tests.html | BDD phrasing; `Method_State_Expected` naming |
| Kent Beck, Test Desiderata https://testdesiderata.com/ | Properties to trade off (isolated, deterministic, fast, behavioural, structure-insensitive, readable…) |
| Testcontainers (fetched) https://testcontainers.com/ | Throwaway Docker dependencies for integration tests, many languages |
| Pact https://docs.pact.io/ | Consumer-driven contract tests |
| Stryker https://stryker-mutator.io/, PIT https://pitest.org/ | Mutation testing (optional mention only) |
| Seemann, Composition Root (fetched) https://blog.ploeh.dk/2011/07/28/CompositionRoot/ | Compose the object graph in one place near the entry point; classes only take constructor dependencies |
| Microsoft, DI service lifetimes https://learn.microsoft.com/dotnet/core/extensions/dependency-injection | Transient/scoped/singleton as a concept; captive dependency |
| Gamma et al., *Design Patterns* (1994) | "Favor object composition over class inheritance"; Strategy pattern |
| Martin, SOLID (e.g. https://blog.cleancoder.com/uncle-bob/2020/10/18/Solid-Relevance.html) | SRP, OCP, LSP, ISP, DIP |
| Hunt & Thomas, *The Pragmatic Programmer* (DRY); Sandi Metz, The Wrong Abstraction https://sandimetz.com/blog/2016/1/20/the-wrong-abstraction; Dodds, AHA Programming (fetched) https://kentcdodds.com/blog/aha-programming | DRY vs WET vs AHA, "prefer duplication over the wrong abstraction" |
| Fowler, Yagni https://martinfowler.com/bliki/Yagni.html; TellDontAsk https://martinfowler.com/bliki/TellDontAsk.html | YAGNI; tell-don't-ask |
| Lieberherr & Holland, Law of Demeter (1989) https://www.ccs.neu.edu/home/lieber/LoD.html | Talk only to immediate collaborators |
| Ousterhout, *A Philosophy of Software Design* (fetched index) https://web.stanford.edu/~ouster/cgi-bin/book.php; Parnas 1972 https://dl.acm.org/doi/10.1145/361598.361623 | Deep modules, information hiding, "classitis" (many shallow classes) as a cost |
| Bernhardt, Functional Core, Imperative Shell https://www.destroyallsoftware.com/screencasts/catalog/functional-core-imperative-shell | Pure decisions inside, I/O at the shell; makes classicist unit tests cheap |
| Wlaschin, Railway Oriented Programming https://fsharpforfunandprofit.com/rop/ | Result types for expected failures |
| Fowler, *Refactoring* catalog: Replace Conditional with Polymorphism https://refactoring.com/catalog/replaceConditionalWithPolymorphism.html; Replace Nested Conditional with Guard Clauses https://refactoring.com/catalog/replaceNestedConditionalWithGuardClauses.html | The two sides of the "switch vs polymorphism" choice; guard clauses |
| EditorConfig https://editorconfig.org/ | Formatter/lint config as the owner of formatting rules |
| User's own repo: Repo A `docs/agents/coding-standards.md`, `docs/agents/testing.md` | Real opposing preset (linear methods, no strategy classes); test guide that owns commands; known local failures |

## 2. Synthesis: testing

### 2.1 Strategy shapes and when they fit

| Shape | Proportions | Fits | Watch for |
|---|---|---|---|
| Pyramid (Cohn; Fowler/Vocke) | Many fast unit, some integration/service, few UI/e2e | Rich domain core: clean, hexagonal, onion, DDD aggregates, libraries, algorithmic code | Unit tests bound to internals (mockist overuse) make refactors expensive |
| Trophy (Dodds) | Static base (types, lint), few unit, **most integration**, few e2e | Web/UI apps, thin-domain CRUD, vertical slice (one test per slice through its request), TypeScript/JS front ends | "Integration" must stay fast: in-memory or containerised, not shared envs |
| Honeycomb (Spotify) | Few implementation-detail tests, **most integration tests of the service through its contracts**, ideally zero integrated tests | Microservices; also each module of a modular monolith tested through its module API | Needs contract tests (consumer-driven or schema) to replace cross-service e2e |
| Ice-cream cone (anti-pattern) | Mostly manual/UI/e2e, few unit | Never a preset; record as DV-n with a plan | Slow, flaky, late feedback |

Rule of thumb for the skill: the shape is chosen **per deployment unit or boundary**, not per repo. A modular monolith with a rich billing domain and a CRUD admin area can be pyramid in `Billing` and trophy in `Admin`. The matrix (T24) makes that visible.

Google's split of **size** (resources a test may use) and **scope** (how much code it checks) resolves the "what is an integration test" naming fight: the skill writes both columns instead of arguing about names (Fowler/Vocke advise agreeing on terms per team).

### 2.2 Schools and test doubles

| | Classicist / Detroit / Chicago | Mockist / London |
|---|---|---|
| Unit | A unit of behaviour, possibly several classes (sociable) | One class; all collaborators doubled (solitary) |
| Verification | State and return values | Interactions (calls expected) |
| Doubles | Only where the real thing is awkward: slow, non-deterministic, out-of-process and unmanaged | Every collaborator with interesting behaviour |
| Strength | Refactor-friendly, tests describe behaviour | Drives interface discovery outside-in (GOOS), pinpoints failures |
| Risk | Larger blast radius of a failure | Tests coupled to implementation; refactor breaks many tests (Fowler's concern) |
| Sources | Beck, Fowler, Khorikov | Freeman & Pryce (GOOS) |

Khorikov's middle line, the preset: **in-process collaborators real; managed out-of-process dependencies (your own database, your own file store) real in integration tests; unmanaged ones (third-party APIs, payment providers, email, a broker other systems read) replaced by mocks/fakes at the outermost edge**. GOOS adds "only mock types you own": wrap the vendor SDK in your own port, double the port.

Doubles vocabulary (Meszaros via Fowler): dummy (unused filler), stub (canned answers), spy (stub that records), mock (pre-set expectations, behaviour verification), fake (working shortcut, e.g. in-memory repository). Preset: **prefer fakes for your own ports, mocks only to assert an outgoing call to an unmanaged system is made** (e.g. "the refund request was sent once").

### 2.3 Test style

- **Arrange-Act-Assert** (preset for unit and integration): three blocks, one Act line. Given-When-Then is the same structure in BDD words (Fowler); use it when the team writes specs with product (Gherkin, SpecFlow/Reqnroll, Cucumber, behave) or for aggregate tests in DDD (given events, when command, then events).
- **One behaviour per test.** Several asserts are fine when they describe one outcome (e.g. status + amount); split when a test checks two behaviours. Prefer a single assertion on a whole object/record over a dozen field asserts if the framework supports it.
- **Naming**: three common conventions, the skill keeps the dominant one.
  - `Method_State_Expected` (Osherove): `Payout_InsufficientBalance_ReturnsRejected`. Good for API-heavy units; couples to method names.
  - Sentence names (Khorikov, BDD): `Payout_is_rejected_when_balance_is_too_low` or `it("rejects a payout when…")`. Describes behaviour, survives renames.
  - `Given_When_Then`: `GivenPendingPayout_WhenWebhookDeclines_ThenReverses`. Fits BDD/DDD aggregate tests.
- **No logic in tests** (no loops/ifs computing the expected value); parameterised tests for tables of cases.
- **Test data**: builders or object mothers with defaults; each test sets only what it is about. Fixtures shared per class or collection for expensive setup (DB, container); never shared mutable state across tests.

### 2.4 Speed tiers and lanes

| Tier | Google size | Typical kinds | May touch | Lane |
|---|---|---|---|---|
| Fast | small | unit, functional/core tests, pure-domain, view-model | memory only; no I/O, no sleep, no clock (inject time) | local loop (watch/on save), every commit, pre-push |
| Medium | medium | integration (adapter + real DB), layer/module tests through the module API, component tests of one service, contract tests | localhost: DB in a container (Testcontainers), local broker, WireMock-style stub servers | pre-push (affected only) and every CI run |
| Slow | large | e2e through UI/API on a deployed env, cross-service flows, load, smoke | real deployed environment, real third-party sandboxes | CI on main/merge, nightly, pre-release |

Supporting rules the skill can propose (all as text, no tooling):
- **Affected-only locally**: run fast tests always, medium tests for touched projects (`--filter`), slow ones in CI. Repo A already states this per role in `docs/agents/testing.md`.
- **Flaky tests**: quarantine with a tag/category and a ticket, fix or delete within an agreed time; never "retry until green" as policy (Google ch. 11; Fowler non-determinism). Known environment-only failures are listed, not hidden (Repo A "Known local failures").
- **Isolation**: each test owns its data (unique ids or transaction rollback or DB per run); integration projects that share a fixed DB name must not run in parallel (Repo A rule).
- **Testcontainers** preset for managed dependencies when Docker is available; alternatives: a DB the project script creates (detected), in-memory provider (only if it behaves like prod; flag SQLite-for-Postgres as a risk).
- **Contract tests** (Pact, schema checks) at service or public-API boundaries instead of cross-service e2e.

### 2.5 TDD, coverage, mutation

- **TDD stance** options: test-first for logic and bug fixes (preset when detected habit or the repo's workflow says "test first", as Repo A's implement step does); test-with (tests in the same change, order free); outside-in (GOOS, mockist). The doc states the stance in one line; it is a workflow rule, so the agent-workflow doc can own it and the page links it.
- **Coverage stance**: preset "every behaviour change comes with a test that fails without it; coverage is a finder of gaps, not a target" (Fowler TestCoverage; Google ch. 11). Alternative: keep an existing CI threshold (detected) and say it is a floor, not the goal.
- **Mutation testing**: optional one-liner only if a tool is already configured (Stryker, PIT, mutmut, cargo-mutants). The skill installs nothing.

### 2.6 How style kits change testing (extends §6 "Test focus")

| Style | Shape | Unit = | Doubles at | Medium tests | Few large tests |
|---|---|---|---|---|---|
| Layered | pyramid (relaxed) or trophy if CRUD | service method with fake repository | repositories, external clients | repository against real DB | through controller/API |
| Clean / onion | pyramid | use case + domain (sociable) | output ports (fakes) | each adapter against the real thing | one per primary flow via outer ring |
| Hexagonal | pyramid | core through a driving port | driven ports (fakes) | each driven adapter contract-tested against real tech | one through a primary adapter |
| DDD modifier | pyramid core | aggregate behaviour (given/when/then on state and events) | repositories (fake per aggregate) | repository mapping, context integration via contract tests | per context flow |
| Modular monolith | honeycomb per module | module behaviour via module API | other modules' contracts (fake), unmanaged externals | module tests with real DB schema of that module; one host wiring/smoke test | few cross-module flows |
| Microservices | honeycomb | service component | other services (stub servers), externals | service with its own DB in a container; consumer-driven contracts | ≤ a handful cross-service smoke |
| Vertical slice | trophy | slice through its request/handler | external APIs only | one integration test per slice with real DB | per critical journey |
| Event-driven modifier | adds | handler/consumer | broker (in-memory) for unit | producer schema tests, consumer idempotency with real broker container, outbox test | one flow per saga |
| MVVM/MVC (UI) | trophy | view model headless | services/API client | component tests | few UI tests on device/browser; state what headless tests don't prove |

### 2.7 Reviewer checks for tests (feed T28, ≤6 chosen)

1. A behaviour change has a test that fails without it; bug fixes start with a reproducing test.
2. The test sits in the matrix location for the touched boundary and touches only what its row allows.
3. Doubles only at the rows' allowed edges; no mocks of the system's own DB or own in-process classes (classicist preset) / no real collaborators in solitary units (mockist preset).
4. Names follow the chosen convention and describe behaviour; one behaviour per test; AAA visible.
5. No sleeps, real clocks, random seeds or order dependence; no shared mutable fixtures.
6. No tests on private/internal details or asserting log text unless logging is the behaviour.
7. Flaky or skipped tests carry a tag + ticket; none newly skipped without one.
8. Slow tests are tagged/categorised so lanes can select them.

### 2.8 Detect signals

| Signal | Where | Tells |
|---|---|---|
| Test project/folder names | `*.Tests`, `*.UnitTests`, `*.IntegrationTests`, `*.E2E`, `tests/unit|integration|e2e`, `__tests__`, `*_test.go`, `src/test/java` vs `src/integrationTest`, `spec/`, `test_*.py` | Tiers present, matrix locations |
| Frameworks | xUnit/NUnit/MSTest, JUnit/TestNG/Kotest, Jest/Vitest/Mocha, pytest/unittest, Go testing/testify, RSpec/Minitest, cargo test, PHPUnit/Pest | Naming/assert idioms |
| Mocking libs | Moq/NSubstitute/FakeItEasy, Mockito/MockK, jest.mock/sinon, unittest.mock/pytest-mock, gomock/mockery | School: count mock setups per test vs fakes (`Fake*`, `InMemory*`) |
| Interaction asserts | `Verify(`, `Received(`, `verify(`, `toHaveBeenCalled` density | Mockist lean |
| BDD tools | `.feature` files, SpecFlow/Reqnroll, Cucumber, behave, Gherkin; `Given_`/`When_` names; `describe/it` | Given-when-then style |
| Naming habit | sample 50 test names: underscores in three parts vs sentences | Naming convention preset |
| AAA markers | `// Arrange` `// Act` `// Assert` comments | AAA explicit |
| Real dependencies | Testcontainers, docker-compose.test, WireMock/MockServer/nock/msw, DB create/drop in fixtures, `WebApplicationFactory`, `@SpringBootTest` | Medium tier, managed deps real |
| Contract tests | Pact files/broker, schema tests, OpenAPI diff | Honeycomb/microservices |
| E2E tools | Playwright, Cypress, Selenium, Appium, Detox, k6/Gatling (load) | Large tier |
| Categories/traits | `[Trait("Category",…)]`, `[Category]`, JUnit `@Tag`, pytest markers, Jest projects, Go build tags `//go:build integration` | Lane selection, quarantine |
| CI stages | jobs named unit/integration/e2e/nightly, path filters, schedules, retries (`--retry`, `rerunFailingTestsCount`) | Lanes, flaky policy |
| Coverage/mutation | coverlet, JaCoCo, nyc/c8/istanbul, coverage.py, thresholds; Stryker, PIT, mutmut | Coverage stance |
| Existing guides | `docs/**/testing.md`, CONTRIBUTING test section, AGENTS.md test rules | Owner to link (W) |
| Proportion | count test cases per tier (rough: by project/folder) | Actual shape; cone = DV |

## 3. Synthesis: engineering principles and code style

### 3.1 Principle menu (what each means in one line, with the opposing pull)

| Principle | One line | Opposing pull / failure mode |
|---|---|---|
| Constructor injection + composition root (Seemann) | Classes ask for collaborators in the constructor; one place wires them | Service locator, `new` of infrastructure inside logic; over-injection (10+ ctor params = class does too much) |
| Service lifetimes (concept) | Singleton / scoped (per request/unit of work) / transient; a longer-lived object never holds a shorter-lived one (captive dependency) | Language specifics belong to language skills; the doc states only the project's rule |
| Composition over inheritance (GoF) | Reuse by holding collaborators, not by base classes | Deep base-class chains (>2) for code reuse |
| SOLID (Martin) | SRP, OCP, LSP, ISP, DIP | Applied as a checklist it breeds interfaces with one implementation and many tiny classes ("classitis", Ousterhout) |
| DRY vs WET vs AHA | DRY: one owner per piece of knowledge; WET: write twice before abstracting; AHA: avoid hasty abstractions, "prefer duplication over the wrong abstraction" (Metz) | Shared helpers coupling unrelated features |
| KISS / YAGNI | Simplest thing that works; don't build for imagined needs (Fowler) | Speculative generality, plug-in points with one plug |
| Tell, don't ask | Put behaviour with the data it needs | Getter chains and logic in callers (anemic) — but see T11 rich vs anemic choice |
| Law of Demeter | Talk to immediate collaborators, not `a.B.C.Do()` | Train wrecks; fluent builders are an accepted exception |
| Immutability | Values and DTOs immutable; mutate only inside an aggregate/entity method | ORM/serializer constraints; state it per kind of type |
| Explicit error handling | Exceptions for unexpected/infra failures; result types for expected business outcomes (Wlaschin) — or exceptions throughout with a global handler | Mixed styles in one layer; swallowed catches. Coordinates with T17 |
| Pure core / imperative shell (Bernhardt) | Decisions in pure functions; I/O at the edges | Logic interleaved with I/O; also the cheapest way to make classicist tests fast |
| Deep modules, information hiding (Ousterhout, Parnas) | Small interface, much behaviour behind it; hide decisions likely to change | Shallow pass-through layers and wrappers |
| Cohesion / coupling | Things that change together live together; depend on stable things | Splitting by technical kind instead of change reason |

### 3.2 Logic shape: the contested choice

The user's repos show both poles, so the skill offers them as symmetric presets and picks from evidence.

| Preset | Rule | Fits | Evidence for it |
|---|---|---|---|
| **A. Linear and together** (Repo A's standards doc: linear methods with step comments; no strategy classes, tiny helpers or extra types) | One method per stage, guard clauses and early returns, `switch` on a closed set is fine, extract only when a second caller exists or the method passes ~60 lines | Integration-heavy code (provider clients, jobs, webhooks), small teams, code read more by reviewers than extended by plug-ins, codebases where variants are few and stable | Long linear methods with step comments, few interfaces with one impl, switch on enums in services, explicit standards doc |
| **B. Polymorphism for variation** | A new variant is a new class behind an interface (strategy/handler/registry); no growing `switch` on type or kind; small single-purpose classes | Many variants that grow (pricing rules, payment methods added monthly, plug-ins), open extension by other teams, OCP matters | Interfaces with 3+ implementations, DI registrations by key, handler/pipeline patterns, low switch density |
| C. Functional core | Pure functions + data, pattern matching over closed unions, pipelines | FP languages, TS/F#/Kotlin/Rust with discriminated unions, data transformations | Records/unions, `match`, few classes with state |

Tie-breaker heuristic the skill states in the recommendation: *closed and stable set of cases → switch/pattern match in one place (A or C); open set that grows → polymorphism (B).* Fowler's refactoring catalog has both directions, so neither is "the clean one". Guard clauses / early return are in all three presets.

Shared rules regardless of preset: guard clauses for preconditions; no flag arguments that switch a method's whole behaviour; one level of abstraction per method; extract when it gives a name to a domain step, not to shorten.

### 3.3 Code style

- **Formatting belongs to the formatter** (`.editorconfig`, Prettier, Black/Ruff, gofmt, rustfmt, ktlint, dotnet format, Spotless). The doc writes one line: "Formatting: whatever `<tool/config>` says; don't hand-format." The skill never restates indentation or brace rules.
- **Naming**: only rules the linter can't check and that have majority usage: domain terms from the glossary, suffix conventions (T8 owns placement suffixes), booleans as `is/has/can`, no abbreviations except listed ones, async suffix if the language habit has it.
- **Comments density**: options "step comments in longer methods" (Repo A), "comments only for why, never what", "public API docs only". Preset = measured habit.
- **Size heuristics** (soft, as review prompts not limits): function fits on one screen (~40–60 lines) unless linear-with-steps preset; file ≤ ~400 lines; ≤4 parameters; nesting ≤3 (guard clauses). Stated as "flag in review when…", not as rules.
- **Readability rules**: no clever one-liners over clear statements; name magic values; keep related code adjacent; match surrounding code; no drive-by refactors in a feature change (Repo A).

### 3.4 How to phrase principles so agents follow them

1. One rule per row, imperative, ≤20 words, followed by a ≤10-word reason. Reasons help models generalise correctly; essays dilute.
2. A **Do / Don't** pair with a **tiny example in project terms** (real type names, real folders). An agent copies examples more reliably than it applies abstractions.
3. Point at one exemplar file per rule set ("Example: `src/Billing/RefundLimitPolicy.cs`"), as Repo A does with its own exemplar. Name symbols; link only docs (matklad).
4. Say the scope: `applies_to` in frontmatter and "in provider clients" in the row; global rules stay ≤10.
5. No MUST/NEVER/CRITICAL in capitals; current models over-apply shouted rules. Use plain "Don't". Keep hard limits for the few true invariants (they go to T6 as AD-n).
6. State the opposing preset was considered when it is a common default ("Prefer a `switch` here over strategy classes"), so the agent doesn't "improve" toward the textbook pattern.
7. No generic definitions (SOLID explained) and nothing a formatter or linter enforces.
8. Make it reviewable: each principle row has an ID (`P-n`) so review findings cite it, like AD-n.

## 4. Catalog entries

Numbering: T24 stays the matrix; T24a–T24f are its sub-topics, each one question round. T36–T40 are new. Dependency order (§4 of research-topics): T24a–f follow T24 (after T23); T36–T40 follow T8 (they need the style and placement) and come before T28 (review checks draw from them). T39 (errors) shares its question with T17; the skill asks once and writes the rule in both places only as a link.

### T24 Testing matrix per boundary (refined)
- **Why**: humans: what kind of test proves what, per boundary. Agents: where a new test goes and what it may touch.
- **Tier**: R (routing row) + page `testing.md` (matrix) + W (commands in the test guide).
- **Detect**: §2.8 table; map each test project to a boundary (T5) by reference graph or name.
- **Ask**: 1) "Confirm test kinds, location and limits per boundary?" → kit test focus (§2.6) mapped to real projects; mismatches shown.
- **Write**: columns now carry size and lane so the agent can choose and run correctly.
  ```md
  ## Matrix
  | Boundary | Kind | Size | Location | May touch | Doubles at | Proves | Lane |
  |---|---|---|---|---|---|---|---|
  | B-billing domain | unit | small | `Billing.Tests` | memory | provider clients (fake) | balance rules, state transitions | always |
  | B-billing clients | integration | medium | `Billing.IntegrationTests/Providers` | own Postgres (fresh DB) | provider HTTP (stub server) | mapping, webhooks, retries | affected |
  | B-api | e2e | large | `web/e2e` | deployed test env | none | login → checkout journey | CI main |
  Commands and local setup: [testing guide](../agents/testing.md).
  ```
- **Fine-tune**: test project not in the matrix; a medium test inside a small project (DB/HTTP in a unit project); boundary with no row; row's "May touch" violated (sample tests for container/DB usage).
- **Greenfield**: from the chosen kits, locations `(planned)`.
- **Budget**: ≤12 lines.

### T24a Strategy shape
- **Why**: humans: shared expectation about where most tests live. Agents: picks the default kind for a new test ("integration first" vs "unit first").
- **Tier**: page `testing.md` (1–3 lines); one gist line in ARCHITECTURE.md developer summary.
- **Detect**: test case counts per tier and per boundary (§2.8 "Proportion"); style (T4) and deployment unit (T4b); front-end share; contract tests present.
- **Ask**: 1) "Which test shape should new code follow?" → per boundary from §2.6: pyramid for domain-rich rings, trophy for UI/thin-domain/vertical slice, honeycomb for services/modules. If measured shape is a cone, recommend the target shape plus a DV entry.
- **Write**:
  ```md
  ## Shape
  Pyramid in Billing and Ordering domains (rules are unit-tested); honeycomb for the API host: most tests go through HTTP with a real DB. E2E only for the 3 money journeys.
  ```
- **Fine-tune**: measured proportion moved toward a cone (e2e count growing faster than unit/integration); stated shape contradicts the matrix.
- **Greenfield**: from style + deployment axes; default pyramid for clean/hexagonal/DDD, trophy for vertical slice/UI apps, honeycomb for microservices.
- **Budget**: ≤4 lines.

### T24b School and test doubles
- **Why**: humans: ends the "mock everything vs mock nothing" debate per PR. Agents: the most common bad test an agent writes is a mock-heavy test of its own implementation; this row prevents it.
- **Tier**: page `testing.md`.
- **Detect**: mocking libs; ratio of mock setups/verifies per test; `Fake*`/`InMemory*` classes; real DB in tests; interfaces with exactly one prod impl created only for tests.
- **Ask**: 1) "What may tests replace with doubles?" → preset classicist/Khorikov unless mock-verify density is high and the code uses role interfaces consistently (then mockist).
- **Write**:
  ```md
  ## Doubles
  | Do | Don't |
  |---|---|
  | Use real in-process classes; a unit is one behaviour | Mock a class from this repo to test another one |
  | Use the real Postgres in integration tests (fresh DB per run) | Mock repositories or the DbContext |
  | Fake unmanaged systems at our port: `IGatewayApi` → `FakeGatewayApi` | Mock the vendor SDK types directly |
  | Assert outgoing calls only to unmanaged systems ("refund sent once") | Verify internal calls or call order |
  ```
- **Fine-tune**: new mocks of own classes or the DB in a classicist repo; new vendor types mocked directly; interface added with one impl only for mocking.
- **Greenfield**: classicist preset; mockist only if the user plans outside-in TDD.
- **Budget**: ≤8 lines.

### T24c Test style and naming
- **Why**: humans: tests read like specs. Agents: copy one consistent pattern instead of mixing three.
- **Tier**: page `testing.md`.
- **Detect**: sample 50 test names (pattern share); `// Arrange|Act|Assert` markers; BDD tools and `.feature` files; parameterised-test usage; builders/object mothers; assertion libs (FluentAssertions, AssertJ, Shouldly, chai).
- **Ask**: 1) "How should tests be structured and named?" → majority pattern if ≥60% share; else AAA + `Method_State_Expected` for .NET/Java, sentence names for JS/Python/Ruby (framework idiom).
- **Write**:
  ```md
  ## Style
  - AAA with blank lines between blocks; one Act. Example: `RefundLimitPolicyTests`.
  - Name: `Method_State_Expected`, e.g. `CalculateRefundable_CreditApplied_ExcludesCredit`.
  - One behaviour per test; several asserts are fine if they describe that one outcome.
  - Build inputs with `TestData.Customer()` builders; set only what the test is about.
  ```
- **Fine-tune**: naming adherence below ~70% in new tests; second assertion library appearing; logic (loops/ifs) in tests.
- **Greenfield**: framework idiom; Given-When-Then only if the user writes specs with product.
- **Budget**: ≤6 lines.

### T24d Speed tiers and run lanes
- **Why**: humans: fast feedback without skipping slow checks. Agents: what to run before claiming "done" and what never to run in parallel.
- **Tier**: page `testing.md` (table) + W (exact commands in the test guide).
- **Detect**: CI stages, schedules, path filters; test categories/traits/markers/build tags; pre-push hooks; docs listing per-role runs; shared fixed-name test DBs.
- **Ask**: 1) "What runs locally, before push, in CI and nightly?" → detected CI stages mapped to small/medium/large; preset: small always, medium for affected projects locally and all in CI, large on main/nightly.
- **Write**:
  ```md
  ## Lanes
  | Tier | Kinds | Local loop | Before push | CI | Nightly |
  |---|---|---|---|---|---|
  | small | unit | always | all | all | – |
  | medium | integration (real DB) | changed classes (`--filter`) | affected projects | all, one project at a time | – |
  | large | e2e | – | – | main | full |
  Integration projects that share a test DB never run in parallel.
  ```
- **Fine-tune**: a CI stage not in the table; a category used in code but no lane; lane rule contradicting the test guide (guide wins, page links).
- **Greenfield**: preset table, commands "(planned)".
- **Budget**: ≤8 lines.

### T24e Flaky tests, test data and environments
- **Why**: humans: trust in red builds. Agents: stops "rerun until green" and tests that depend on each other or on local secrets.
- **Tier**: page `testing.md` (bullets); O when nothing is detected.
- **Detect**: skip/ignore attributes with or without ticket refs; retry flags in CI; quarantine categories; Testcontainers/compose files; seed/fixture folders; tests needing cloud credentials; "known failures" lists.
- **Ask**: 1) "How are flaky tests and test data handled?" → preset: quarantine tag + ticket, fix or delete; each test owns its data; containers for managed deps. Alternatives from detection.
- **Write**:
  ```md
  ## Flaky tests and data
  - Flaky: tag `Category=Quarantine` + ticket; fix or delete; no CI retries as policy.
  - Each test creates its own data via builders; no order dependence; inject the clock.
  - Managed deps run real (Postgres via Testcontainers); unmanaged ones are stubbed.
  - Known local failures: `ImageUploadTests` (need cloud credentials). Not a blocker.
  ```
- **Fine-tune**: skips without ticket; retries added to CI; a known-failure entry whose test now passes or is gone.
- **Greenfield**: preset bullets.
- **Budget**: ≤6 lines.

### T24f TDD and coverage stance
- **Why**: humans: one answer to "do we test first, and do we chase a number?". Agents: whether to write the failing test before the code; not to add assertion-free tests for coverage.
- **Tier**: page `testing.md` (2 lines); links the workflow doc if it owns TDD.
- **Detect**: workflow/step docs saying "test first"; commit history (test commits before impl, "red"/"green"); coverage tool + thresholds in CI; mutation tool configs.
- **Ask**: 1) "Test-first, and how is coverage used?" → preset: test-first for logic and bug fixes; coverage finds gaps, no target. Keep detected thresholds as a floor.
- **Write**:
  ```md
  ## TDD and coverage
  - Test first for business rules and bug fixes: the new test fails before the change.
  - Coverage shows gaps; it is not a goal. No tests without assertions.
  ```
  Mutation testing: one line only if a tool is configured ("Stryker runs nightly on Billing").
- **Fine-tune**: threshold changed in CI; workflow doc stance differs from page.
- **Greenfield**: preset.
- **Budget**: ≤3 lines.

### T36 Dependency wiring and composition
- **Why**: humans: one way objects are built and shared. Agents: stops `new HttpClient()` inside logic, service locators, and lifetime bugs.
- **Tier**: page `principles.md`.
- **Detect**: DI containers (Microsoft.Extensions.DependencyInjection, Autofac, Spring, Guice, Dagger/Hilt, Koin, NestJS, InversifyJS, tsyringe, FastAPI `Depends`, dependency-injector, Wire/Fx in Go); registration files (`Program.cs`, `Startup`, `*Module`, `@Configuration`); `GetService`/`ServiceLocator`/`Resolve(` in non-root code; `new` of infrastructure types in services; base class depth (classes inheriting non-framework bases >2 levels); constructor parameter counts.
- **Ask**: 1) "How are dependencies wired?" → preset: constructor injection, one composition root per deployable, lifetimes by rule; alternatives: manual wiring in main (small apps, Go, scripts), framework module conventions (Spring/Nest).
- **Write**:
  ```md
  ## Wiring
  | ID | Do | Don't | Example |
  |---|---|---|---|
  | P-1 | Take collaborators in the constructor | Resolve from the container inside a method | `GatewayClient(IHttpClientFactory, ILogger<GatewayClient>)` |
  | P-2 | Register in the host's composition root | Register in a library's static ctor | `Program.cs` → `AddPaymentClients()` |
  | P-3 | Reuse by composition | Inherit a base class to share helpers | hold `SignatureVerifier`, not `: BaseClient` |
  Lifetimes: singleton for stateless clients, scoped for anything holding a DB session; a singleton never holds a scoped service.
  ```
- **Fine-tune**: service-locator calls outside the root; new deep base classes; ctor with >7 parameters (split candidate, review prompt).
- **Greenfield**: preset in the chosen language's container; one root per deployable.
- **Budget**: ≤10 lines.

### T37 Design principles (the shortlist)
- **Why**: humans: shared taste in three to six lines. Agents: decides between "extract an abstraction" and "repeat once" the way the team would.
- **Tier**: page `principles.md`.
- **Detect**: interfaces with one implementation (count); shared "Helpers/Utils/Common" size; duplication hot spots (similar files across providers); existing standards docs; recurring review comments (`gh pr view --comments`, read-only) on abstraction or duplication.
- **Ask**: 1) "Which design principles should guide new code?" → pick 3–6 from §3.1 matching evidence. Preset "AHA + YAGNI + deep modules": duplicate until the third use, no interface without a second implementation or a test seam at an unmanaged edge, hide decisions behind small interfaces. Alternatives: "SOLID-first" (many variants, plug-in architecture, OCP valued), "DRY-strict" (shared libraries, many consumers of one rule).
- **Write**:
  ```md
  ## Principles
  | ID | Do | Don't |
  |---|---|---|
  | P-4 | Copy a provider's mapping once; extract on the third copy | Add a `ProviderHelper` for two callers |
  | P-5 | Add an interface at an unmanaged edge or for a 2nd implementation | Add `IFooService` with one impl "for testing" |
  | P-6 | Keep one owner per business rule (`RefundLimitPolicy`) | Re-implement the balance rule in a controller |
  ```
- **Fine-tune**: helper/common folders growing fast; new single-impl interfaces; same rule implemented twice (grep for duplicated constants or messages).
- **Greenfield**: preset; mention SOLID only as the alternative for plug-in heavy designs.
- **Budget**: ≤8 lines.

### T38 Logic shape and preferred patterns
- **Why**: humans: the most argued review topic, settled once. Agents: stops "refactoring toward patterns" the team rejected (or leaving growing switches the team forbids).
- **Tier**: page `principles.md`; the one-line answer also goes to ARCHITECTURE.md developer summary.
- **Detect**: `switch`/`match`/`if-else if` chains on a type/kind field (density per file); interfaces with ≥3 implementations selected by key; strategy/handler/registry types; method length distribution; step comments (`// Check`, `// 1.`) inside long methods; tiny classes (<20 lines) count; standards docs saying either way (Repo A: "No strategy classes").
- **Ask**: 1) "How should variant behaviour and long logic be shaped?" → §3.2 presets A / B / C, recommended from evidence; explicit text in an existing standards doc decides it outright (kept, not asked).
- **Write** (preset A shown; B mirrors it):
  ```md
  ## Logic shape
  Linear and together: one readable method per stage, step comments, guard clauses.
  | ID | Do | Don't |
  |---|---|---|
  | P-7 | `switch (method.Provider)` in one place for a closed set | A `IStatusMapper` strategy per provider |
  | P-8 | Return early on invalid input: `if (amount <= 0) return Refused();` | Nest the happy path three levels deep |
  | P-9 | Extract a method when it names a domain step | Split into 5-line private helpers to shorten |
  Example: `RefundLimitPolicy.MaxRefundable`.
  ```
  Preset B row instead: `New provider = new IPaymentGateway implementation | Add a case to a switch in BillingService`.
- **Fine-tune**: switch density rising in a B repo (or new single-use strategy classes in an A repo); methods past the stated soft limit; the exemplar file renamed or gone.
- **Greenfield**: ask with tie-breaker text (closed set → A/C; open, growing set → B); default A for small teams and integration-heavy code, B when the user names plug-in style growth.
- **Budget**: ≤10 lines.

### T39 Errors, state and immutability
- **Why**: humans: one failure model and one mutation model. Agents: whether to throw, return a result, or swallow; whether to mutate.
- **Tier**: page `principles.md` (do/don't rows); the cross-layer table stays in T17 (cross-cutting). Asked once for both.
- **Detect**: Result/Either/OneOf/`Result<T,E>` types; custom exception hierarchies; global exception handlers/middleware; empty or log-only catches; `record`/`readonly`/`val`/`final`/`frozen` dataclass/`as const` usage; setters on domain types.
- **Ask**: 1) "How do errors and mutation work in new code?" → dominant habit. Presets: "results for expected outcomes, exceptions for unknown (infra) failures, immutable values" (default); alternatives "exceptions everywhere + global handler" (framework-heavy CRUD), "results everywhere" (FP-leaning, Go/Rust idiom: errors as values).
- **Write**:
  ```md
  ## Errors and state
  | ID | Do | Don't |
  |---|---|---|
  | P-10 | Return `Refused(reason)` for expected provider declines | Throw for a declined payment |
  | P-11 | Throw on 5xx/429/timeouts so the job runner retries | Catch and log, then continue |
  | P-12 | Use records for DTOs and value objects | Add public setters to change state outside its owner |
  ```
- **Fine-tune**: new catch-all handlers; a second result type; mutable DTOs appearing.
- **Greenfield**: preset in the language idiom.
- **Budget**: ≤7 lines.

### T40 Code style and readability
- **Why**: humans: diffs reviewed on substance, not formatting. Agents: match the surrounding code; don't restyle files.
- **Tier**: page `principles.md` section (or `code-style.md` if >25 lines).
- **Detect**: `.editorconfig`, Prettier/ESLint/Biome, Ruff/Black/flake8, gofmt/golangci-lint, rustfmt/clippy, ktlint/detekt, Checkstyle/Spotless, StyleCop/Roslyn analyzers, RuboCop, PHP-CS-Fixer; pre-commit hooks; naming majority (prefixes `_field`, `I` for interfaces, `Async` suffix); comment density per file; function/file length distribution; existing coding-standards docs.
- **Ask**: 1) "Which code style rules go beyond the formatter?" → preset: "formatter owns formatting; match surrounding code; comment why, step comments in long methods (if measured); soft size prompts". Alternatives: "Formatter + linter only, no doc rules" (strong lint config), "Link existing standards doc" (detected; kept without asking when it covers the topic).
- **Write**:
  ```md
  ## Code style
  - Formatting: `.editorconfig` + `dotnet format`. Don't hand-format or reformat untouched lines.
  - Names: glossary terms (Customer, Payout, GatewayPayload); `Async` suffix on async methods.
  - Comments: short step comments in long methods; otherwise only "why".
  - Review prompt, not a rule: method >60 lines without steps, >4 params, nesting >3.
  - Match surrounding naming and comment density; no drive-by refactors.
  ```
- **Fine-tune**: a formatter config changed or added; doc rule now enforced by lint (delete the doc rule); adherence below ~70% on a naming rule.
- **Greenfield**: name the formatter the language community defaults to (as a choice, not an install) and the preset bullets.
- **Budget**: ≤8 lines.

## 5. Question presets (append to research-topics §10)

| # | Question (≤100 chars) | Preset (option 1, Recommended) | Alternatives (when they fit) |
|---|---|---|---|
| T24 | Confirm test kind, location and limits per boundary? | Kit test focus mapped to real projects, with size and lane columns | Add rows for untested boundaries as `(planned)` · Link existing test guide only (it has a matrix) |
| T24a | Which test shape should new code follow? | Per boundary: pyramid for domain cores, honeycomb for services/API hosts | Pyramid everywhere (library, rich domain) · Trophy (UI/CRUD/vertical slice) · Honeycomb everywhere (microservices) |
| T24b | What may tests replace with doubles? | Classicist: real in-process and own DB; fake only unmanaged systems at our ports | Mockist/London: double every collaborator (outside-in TDD, role interfaces) · Fakes only, no mocking library |
| T24c | How should tests be structured and named? | Detected majority; else AAA + framework idiom names | Given-When-Then + BDD names (specs with product, DDD aggregates) · `Method_State_Expected` · Sentence names |
| T24d | What runs locally, before push, in CI and nightly? | Small always; medium for affected locally, all in CI; large on main/nightly | Everything in CI only (fast suite) · Keep detected CI stages as is |
| T24e | How are flaky tests and test data handled? | Quarantine tag + ticket; each test owns data; real managed deps in containers | CI retry with ticket (temporary) · Shared seeded DB per project (detected) · Skip (no integration tests) |
| T24f | Test-first, and how is coverage used? | Test-first for rules and bug fixes; coverage finds gaps, no target | Tests in the same change, order free · Keep detected threshold as a floor · Mention configured mutation tool |
| T36 | How are dependencies wired? | Constructor injection, one composition root per deployable, lifetime rule | Manual wiring in main (small app, Go) · Framework module conventions (Spring/Nest/Angular) |
| T37 | Which design principles should guide new code? | AHA + YAGNI + deep modules: duplicate until the 3rd use, no 1-impl interfaces | SOLID-first (plug-in heavy, many variants) · DRY-strict (shared rule libraries) · Link existing standards doc |
| T38 | How should variant behaviour and long logic be shaped? | Detected; e.g. linear methods with step comments, switch on closed sets | Polymorphism: new variant = new class behind an interface · Functional core: pure functions + pattern matching |
| T39 | How do errors and mutation work in new code? | Results for expected outcomes, exceptions for unknown failures, immutable values | Exceptions + global handler (framework CRUD) · Errors as values everywhere (Go/Rust/FP) |
| T40 | Which code style rules go beyond the formatter? | Formatter owns format; match surrounding code; comment why; soft size prompts | Formatter + linter only, no doc rules · Link existing standards doc · Strict limits (function/file size) |

When an existing doc already states the answer (Repo A's coding-standards answers T37, T38, T40 and part of T39), the skill reports "kept: docs/agents/coding-standards.md" and asks only for gaps. Fine-tune adds "Keep as is" as an option, as elsewhere.

## 6. File layout and role summaries

### Placement

```text
docs/architecture/
  testing.md      T24 matrix, T24a shape, T24b doubles, T24c style, T24d lanes, T24e flaky/data, T24f TDD/coverage   ≤80 (cap 120)
  principles.md   T36 wiring, T37 principles, T38 logic shape, T39 errors/state, T40 code style; P-n IDs           ≤80 (cap 120)
  code-style.md   only if T40 > 25 lines (rare)                                                                     ≤40
docs/agents/testing.md (or existing guide)   commands, local runtime quirks, known failures: linked, not copied
```

Raises `testing.md` from ≤40 to ≤80 in research-topics §5; adds `principles.md` to the layout and the topic → file map (`T36–T40 | developer + reviewer rows | principles.md`). §8's row "Style-specific coding rules … owned by language skills" changes to: "Language idioms and framework specifics (async rules, DI container APIs) stay with language skills; the project's chosen principles, logic shape and test strategy are written (T24a–f, T36–T40)."

If the repo already has a standards doc (Repo A `docs/agents/coding-standards.md`), preset is **route**: `principles.md` is not created; the index gets a catalog line to the existing doc, missing items are proposed as additions to that doc (with the user's yes), and the AGENTS.md block deep-links it. Same for an existing test guide that already has a matrix.

Frontmatter examples:
```md
---
summary: Test shape, matrix per boundary, doubles, style, lanes, flaky and coverage rules.
read_when: writing, moving or reviewing tests
applies_to: ["**/*Tests*/**", "**/*.test.*", "**/test/**"]
boundary: all
---
# Testing
For: developers writing tests, reviewers. Up: [ARCHITECTURE.md](../../ARCHITECTURE.md#developer)
```
```md
---
summary: Wiring, design principles, logic shape, errors and code style as P-n do/don't rows.
read_when: writing or reviewing any production code
applies_to: ["src/**"]
boundary: all
---
# Principles
For: developers, reviewers, agents writing code. Up: [ARCHITECTURE.md](../../ARCHITECTURE.md#developer)
```

### ARCHITECTURE.md role summaries (per decisions.md layout)

Each role row gets one line of substance plus links, so the gist is in the root and the rules on the pages:

```md
## Developer
Style: Clean Architecture modular monolith. Code: linear methods, switch on closed sets, no strategy classes (P-7).
Tests: unit for rules, real DB for integration, fake only providers ([testing](docs/architecture/testing.md#matrix)).
Read: [principles](docs/architecture/principles.md) · [rules](docs/architecture/rules.md#placement)

## Reviewer
Check AD-n, P-n and the test matrix rows for each touched boundary: [review](docs/architecture/review.md).

## New joiner
Read index.md, then one boundary page, then testing.md#style and principles.md#logic-shape.

## Agent
Before writing code: principles.md. Before writing tests: testing.md#matrix and #doubles. Run commands: docs/agents/testing.md.
```

AGENTS.md deep links (T27) gain two hot rows:
```md
- Writing tests → docs/architecture/testing.md#matrix
- Writing or reviewing code → docs/architecture/principles.md
```

### Review checks (T28) derived from these topics

Add to the ≤8 checks: "Tests match the matrix row and the doubles rule (T24b)"; "New code follows P-n rows; deviations are DV entries, not silent". The §2.7 list is the menu; the skill picks ≤3 test checks by what review comments show is missed.

### Reader test additions (research-topics §7)

The fresh subagent must also answer: "Where does a test for a new provider webhook go, and may it hit the database?", "May I mock `BillingService` in a test of `GatewayClient`?", "A fourth payment method needs different status mapping: new class or a switch case?", "Should a declined payment throw?".

## 7. Open points

- Whether P-n IDs share one namespace with AD-n (invariants) or stay separate. Recommendation: separate. AD-n are hard rules with "Checked by", P-n are defaults a reviewer may waive with a reason.
- Whether the TDD stance belongs to the workflow doc (step briefs) rather than `testing.md`. Recommendation: the workflow doc owns the procedure, `testing.md` owns the one-line stance and links it.
- Per-boundary overrides (pyramid here, honeycomb there; preset A in clients, B in pricing) go on the boundary page as a "Differs from defaults" line, not as new rows on `principles.md`.
