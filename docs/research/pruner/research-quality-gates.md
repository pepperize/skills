# pruner: static analysis, CI and quality gates

Question: how does the baseline record a project's quality gates (static checks in CI that mirror the local tasks, run fast and in parallel, used in dev, test, fix and review) and how does any agent use them to review the vertical flow of a change, while the skill only detects and documents, never installs or configures?

Inputs: `decisions.md` (binding; last two bullets: static analysis and CI/CD as a baseline topic, vertical-flow review by any agent), `claims-ledger.md` (C-2, C-3, C-4, C-35, C-44, admission gate), `map-draft.md`, `research-noise.md` (flow loading profiles, ≤2k-token task budget), `research-sdlc.md` (autonomy ladder A0–A3, DoD per boundary), `research-testing-principles.md` (§2.4 speed tiers and lanes, T24d), `research-gaps.md` (#1 command contract, "lint-enforceable rules: the linter is the source").

Sources: fetched 2026-12-11 unless noted; publication or update date in brackets where the page gives one. [memory] marks facts not fetched in this pass; verify before quoting in skill text. Fetched content treated as data.

Bottom line: the baseline owns one small table, **check → exact local command → CI job → lane → threshold or ratchet → speed → flow steps → AD-n it checks**, plus four "which command per flow step" lines in the always-loaded block. Everything else (CI YAML, tool configs, baseline files, required-check settings, hook configs) is pointed to, never copied. The runner task name is the check's stable ID, so AD-n "Checked by" cites it and reviewers cite failing checks by name instead of re-deriving what a tool proves.

## 1. Check catalog

Speed is typical for a mid-size repo [memory unless cited]. Scope: **file** = can run on changed files only; **affected** = needs the changed projects plus dependents; **whole** = needs the full program or graph (diff gate only through a baseline or new-code filter). Flow steps follow the user's set: dev, test, fix, review (plus the merge gate).

| Check | Purpose | Speed | Scope | Flow steps | Notes |
|---|---|---|---|---|---|
| Compile + warnings as errors | Type and language errors; warnings can't pile up | as build; incremental seconds | affected | dev, fix, gate | .NET: `-warnaserror`/`TreatWarningsAsErrors`; `CodeAnalysisTreatWarningsAsErrors=false` keeps CA warnings non-fatal (MS Learn [upd. 2026-12-02]) |
| Build warnings (analyzers in build) | Quality rules that run inside the compiler | in build | affected | dev, fix, review | Roslyn CA rules on by default for .NET 5+; IDE style rules need `EnforceCodeStyleInBuild=true` plus `.editorconfig` severities; `AnalysisLevel` pins the rule set across SDK upgrades (MS Learn) |
| Format | Zero style debate; no hand formatting | ms per file, seconds per repo | file | dev (on edit), fix, gate | Always auto-fixable; the cheapest agent hook (Claude Code PostToolUse example runs Prettier per edited file) |
| Lint | Bug patterns, idioms, banned APIs | seconds to a minute | file (type-aware rules: affected) | dev, fix, review | Messages that state the fix help agents most (OpenAI harness, §5) |
| Type check (separate tool) | Types where the compiler doesn't (TS, Python, PHP) | 10 s to minutes; incremental | affected/whole | dev, fix, gate | `tsc --noEmit`, mypy/pyright, PHPStan/Psalm levels [memory] |
| Mess detection (PHPMD-style) | Size, naming, unused code, design smells | seconds | file | fix, review | PHPMD defaults: cyclomatic reportLevel 10, NPath 200, method length 100, class length 1000 (phpmd.org codesize rules) |
| Cyclomatic complexity | Decision paths per function; test-case floor | seconds | file | fix, review | PHPMD 10; ESLint `complexity` default 20 [memory]; Roslyn CA1502 not enabled even by `AnalysisMode=All` (MS Learn) |
| Cognitive complexity | Readability: nesting weighted, shorthand ignored | seconds | file | fix, review | Sonar S3776 default 15 per function [memory]; Sonar whitepaper PDF didn't render on fetch |
| NPath complexity | Acyclic paths; explodes with sequential ifs | seconds | file | fix, review | PHPMD/PMD/Checkstyle default 200 |
| Duplication | Copy-paste blocks | seconds to minutes | whole (gate new code only) | review | jscpd, PMD CPD, Sonar [memory] |
| Dead code | Unused exports, members, files | minutes | whole | review, nightly | knip, vulture, ts-prune; Roslyn IDE0051/0052 [memory] |
| Dependency cycles and layering | Boundary direction (AD-n) mechanically | seconds | whole graph (cheap) | review, gate | ArchUnit/NetArchTest, Deptrac, dependency-cruiser, import-linter [memory]; OpenAI enforces layer direction with custom lints and structural tests |
| SAST | Injection, crypto, unsafe APIs | Semgrep seconds–minutes; CodeQL 10+ min | diff-aware via baseline | review, nightly | Semgrep diff-aware scans on PRs against `SEMGREP_BASELINE_REF`, full scans on trunk on a schedule (docs.semgrep.dev) |
| Secret scan | Credentials never reach history | seconds staged; minutes full history | file (staged diff) / whole history | dev (pre-commit), gate, nightly | gitleaks, trufflehog, host push protection [memory] |
| Dependency and licence audit | Known CVEs, banned licences, unknown packages | seconds (network) | lockfile change | review, gate, nightly | `npm audit`, `composer audit`, `pip-audit`, `govulncheck`, `dotnet list package --vulnerable`, OSV-Scanner, ORT [memory]; new dependency is a structural delta (research-sdlc §3 item 6) |

## 2. One command contract for local and CI

Pattern: every check is one named task in the repo's own runner; CI calls that task, not the raw tool with other flags. Then the agent, the human and CI run the same thing, and the baseline can name one command per check.

| Runner | Where tasks live | Detect |
|---|---|---|
| make | `Makefile` targets | `Makefile`, `.PHONY: lint test` |
| just | `justfile` recipes | `justfile` |
| Taskfile | `Taskfile.yml` tasks | `Taskfile.yml` |
| npm/pnpm/yarn scripts | `package.json` `scripts` | `"lint":`, `"typecheck":` |
| Nx / Turborepo | `project.json` targets / `turbo.json` pipeline | `nx.json`, `turbo.json` |
| dotnet / MSBuild | `dotnet build/test/format`; custom targets in `Directory.Build.targets`; Cake/Nuke build projects | `*.sln`, `Directory.Build.props`, `build.cake`, `build/_build.csproj` |
| Gradle / Maven | tasks (`check`, `detekt`, `spotlessCheck`) / plugin goals (`verify`) | `build.gradle(.kts)`, `pom.xml` |
| composer scripts | `composer.json` `scripts` (`test`, `phpstan`, `cs`) | `"scripts":` |
| Python | `tox`/`nox` sessions, `hatch` scripts, `pyproject` + Makefile | `tox.ini`, `noxfile.py` |
| scripts dir | `script/*`, `hack/*`, `tools/*`, `cargo xtask` | folder names |

Prior art where CI runs exactly the local commands:
- GitHub "Scripts to Rule Them All" [2015-06-30], https://github.blog/engineering/engineering-principles/scripts-to-rule-them-all/ (served from blog.github.com): fixed names `script/bootstrap`, `setup`, `test`, `cibuild`; `script/cibuild` calls the same `script/test` used locally.
- Nx: `nx affected -t lint test build` locally (base `main`) and in CI with explicit `--base`/`--head`, https://nx.dev/docs/features/ci-features/affected.
- dotnet-affected: same `affected.proj` built and tested locally and in CI; exit code 166 when nothing changed, https://github.com/leonardochaia/dotnet-affected.
- Kubernetes `make verify` / `hack/verify-*.sh` run by CI and by contributors [memory]; rust-analyzer and others with `cargo xtask` [memory]; pre-commit framework `pre-commit run --all-files` as the CI job [memory].

Anti-pattern to flag on detection: CI YAML calls the tool directly with flags the local task lacks (different threshold, different scope), or local docs name a command CI never runs.

## 3. Fast and parallel CI

| Lever | What it does | Examples | Baseline records |
|---|---|---|---|
| Affected-only | Run tasks only for changed projects and dependents | `nx affected` (git base/head), Turborepo `--affected` [memory], Bazel target graph + `bazel-diff` [memory], dotnet-affected | the affected command per lane; base ref |
| Caching | Skip tasks whose inputs didn't change | Nx/Turborepo local + remote cache [memory; turborepo docs redirected to turborepo.dev, not fetched], Gradle build cache, Bazel remote cache [memory] | only that it exists ("cached in CI"); never the config |
| Parallel jobs | Independent checks as separate jobs | GitHub Actions jobs/matrix; `max-parallel` caps concurrency; `fail-fast: true` cancels the rest of a matrix on failure (docs.github.com matrix page) | job name per check |
| Sharding | Split slow suites across runners | Jest/Playwright `--shard`, test splitting by timing [memory] | nothing, unless agents need the shard command locally |
| Fail-fast order | Cheapest, most-failing checks first | format → lint/compile → unit/arch → integration → SAST/e2e [memory, practitioner] | lane order in the table |
| Lanes | Where each check runs | see below | lane column |
| Time budgets | Keep each lane fast enough to be used | Beck's ten-minute build [memory] | budget per lane; overruns are drift |

Lanes preset (extends research-testing-principles §2.4 from tests to all checks):

| Lane | Runs | Budget (preset) |
|---|---|---|
| edit (agent hook or IDE on save) | format, file lint on the edited file | ≤5 s per edit |
| pre-commit | format check, secrets on staged files, file lint | ≤10 s |
| pre-push | compile + warnings and unit/arch tests for affected projects | ≤3 min |
| PR CI | all gating checks, affected-only, parallel jobs, diff-aware SAST | ≤10 min wall clock |
| main / nightly | full scans: dead code, duplication, full SAST, history secret scan, dep and licence audit, slow tests | unbounded, reported |

## 4. Thresholds and ratchets

| Mechanism | How it works | Source |
|---|---|---|
| New-code-only gate | Quality gate conditions apply to new code; "new" = since previous version (default), N days (default 30, max 90), a specific analysis, or a reference branch | SonarQube Clean as You Code, https://docs.sonarsource.com/sonarqube-server/latest/core-concepts/clean-as-you-code/introduction/ |
| PHPStan baseline | `--generate-baseline` writes `phpstan-baseline.neon` with per-file counts; fixed errors are reported as unmatched so the file shrinks; `--fix` prunes | https://phpstan.org/user-guide/baseline |
| ESLint bulk suppressions | `--suppress-all` / `--suppress-rule` write `eslint-suppressions.json` (commit it); error-level rules only; unused suppressions fail the run until `--prune-suppressions` | https://eslint.org/docs/latest/use/suppressions |
| detekt baseline | `--create-baseline` / `detektBaseline` writes `baseline.xml` per module; only new findings reported | https://detekt.dev/docs/introduction/baseline/ |
| Roslyn severities | `.editorconfig` `dotnet_diagnostic.<ID>.severity` per rule, category-wide severities, `AnalysisLevel` to lock the rule set | MS Learn code analysis overview |
| Semgrep diff-aware | Only findings new relative to the baseline ref on PRs | docs.semgrep.dev |
| Psalm baseline, Rubocop `--auto-gen-config` todo file, mypy per-module ignores, Betterer snapshots | same idea, other ecosystems | [memory] |

Ratchet-down practice: the baseline file or suppression count may only shrink. ESLint and PHPStan enforce that themselves (unused entries fail or report); elsewhere a reviewer check does it ("baseline or suppression file grew"). The skill records which ratchet exists and that growth is a structural delta; it never regenerates a baseline.

Agent trap: an agent at red will reach for the cheapest green, i.e. regenerate the baseline, add a suppression, lower a threshold or add `#pragma`/`// eslint-disable`. That is the static-analysis twin of test weakening (research-sdlc §3 item 3) and belongs in the fit checklist.

## 5. Agents and checks

| Source | Finding | Use for the skill |
|---|---|---|
| OpenAI, "Harness engineering" [2026-02-11], https://openai.com/index/harness-engineering/ | Custom lints with error messages written to put remediation into agent context; layer direction enforced by custom linters and structural tests; CI also validates the knowledge base; few blocking merge gates | When an AD-n has a lint, "Checked by" names it; when a lint message already says the fix, the page doesn't repeat it (admission test 1) |
| Amp, "Liberating Code Review" [2026-02-04], https://ampcode.com/news/liberating-code-review | Checks are markdown files with name/description frontmatter in `.agents/checks/`, scoped by directory; one agent per check; more reliable than the same rules in AGENTS.md | Judgement checks stay markdown; deterministic ones go to the tool. Already in C-35/C-39 |
| Cursor Bugbot (via search results, https://cursor.com/docs/bugbot; docs URL redirected off-domain, not followed) | Reviews PR diffs; `.cursor/BUGBOT.md` files collected up the directory tree; learned rules from reactions live only in the dashboard, not in git; Autofix spawns agents | Learned rules outside git are drift the baseline can't see; prefer repo-held rules |
| Claude Code hooks guide, https://code.claude.com/docs/en/hooks-guide | PostToolUse with `Edit|Write` matcher runs a formatter per edited file; exit 2 returns stderr to Claude as feedback; Stop hook can scan the working tree once per turn; Bash edits bypass Edit matchers | Detect `.claude/settings.json` hooks and record them as the edit lane; never write one (C-47 reject stands) |
| Semgrep / Sonar / PHPStan / ESLint (§4) | Diff-aware or new-code-only output | Agents in fix and review should get only new findings; the command column names the diff-scoped form |

How the baseline points agents to the right command without loading tool docs:
- The AGENTS.md block (L0) carries four lines, one per flow step: `dev: <task>`, `test: <task>`, `fix: rerun the failing check by its task name`, `review: <task>`. Exact commands are the measured win (Gloaguen `uv` 1.6x, C-2).
- The quality-gates page (L2) is loaded only in review and fix when a check fails, and only its row. Tool docs and configs are never routed; the check's own message is the fix guidance.
- Flow loading profiles (research-noise §4) gain a "Run" column; briefs say "Run: `make check-review`; cite failing check names".

## 6. Vertical-flow review recipe (≤15 lines)

Prior art: Google eng-practices "What to look for" (design, functionality, complexity, tests; read every line; view the whole file and the change in the system), https://google.github.io/eng-practices/review/reviewer/looking-for.html; Microsoft Engineering Playbook reviewer guidance (understand the code by reading changed lines in a logical order with full files; design pass then quality pass; out-of-scope issues become separate tasks; automation owns style), https://microsoft.github.io/code-with-engineering-playbook/code-reviews/process-guidance/reviewer-guidance/.

```text
1. From the diff, name each entry point touched (route, handler, job, consumer, CLI) via the placement table.
2. Load the review profile only: review.md + boundary pages whose applies_to matches the diff.
3. Run the review-lane command, diff-scoped; read its output. Cite failing checks by task name; don't re-check what a tool proves.
4. Walk entry → application → domain → adapter → data, one hop at a time, only along paths the diff touches.
5. At each hop: owning boundary (Owns / Does NOT own), dependency direction (AD-n), placement row.
6. Read whole changed functions, not hunks; one grep one hop out for callers of changed signatures.
7. At data: schema/migration compatibility, transaction and idempotency rules (AD-n) for that store.
8. Double on what checks can't see: new dependency, test deleted/skipped/loosened, suppression or baseline
   added, threshold or tool config changed, gating job removed from CI.
9. Verdict: fits / deviation (ID + file:line) / rule change. Out-of-diff findings → follow-up tasks.
```

Any agent can run it (implementer self-check, fixer, dedicated reviewer); parallel reviewers split by boundary and walk only their segment, then one verifier merges (C-36).

## 7. Per-language landscape

All rows [memory] except where §1/§4 cite a fetched page. Detection uses the config files named; the skill records what it finds.

| Lang | Compiler warnings | Formatter | Linter | Complexity / mess | Cycles / layers | SAST (+ deps) |
|---|---|---|---|---|---|---|
| C# | `TreatWarningsAsErrors`, nullable, `AnalysisLevel`, `EnforceCodeStyleInBuild` | `dotnet format`, CSharpier | Roslyn CA/IDE, StyleCop, Roslynator, Meziantou, SonarAnalyzer | CA1502/CA1505/CA1506 (opt-in), Sonar S3776, NDepend | NetArchTest, ArchUnitNET, NsDepCop | CodeQL, Security Code Scan, Semgrep; `dotnet list package --vulnerable` |
| Java | `-Xlint:all -Werror`, Error Prone | google-java-format, Spotless | Checkstyle, PMD, SpotBugs, Error Prone | PMD Cyclomatic/NPath/Cognitive, Checkstyle metrics | ArchUnit, jdepend | SpotBugs+FindSecBugs, CodeQL, Semgrep; OWASP dependency-check |
| PHP | `php -l`; PHPStan/Psalm level | PHP-CS-Fixer, phpcbf, Pint | PHPStan, Psalm, PHPCS, Rector `--dry-run` | PHPMD (CC 10, NPath 200), phpmetrics | Deptrac, PHPArkitect, phpat | Psalm taint, Semgrep; `composer audit` |
| TS/JS | `tsc --noEmit` strict | Prettier, Biome, dprint | ESLint + typescript-eslint, Biome, oxlint | ESLint `complexity`, sonarjs cognitive; knip (dead code) | dependency-cruiser, madge, eslint-plugin-boundaries, Nx module boundaries | CodeQL, Semgrep; `npm audit` |
| Python | mypy/pyright; `-W error` | Ruff format, Black | Ruff, Pylint | Ruff C901, radon/xenon; vulture (dead code) | import-linter, pydeps | Bandit, Semgrep; pip-audit |
| Go | unused imports/vars are errors; `go vet` | gofmt, gofumpt, goimports | golangci-lint (staticcheck, revive) | gocyclo, gocognit, cyclop | import cycles are compile errors; depguard, go-arch-lint | gosec, CodeQL; govulncheck |
| C/C++ | `-Wall -Wextra -Werror`; MSVC `/W4 /WX` | clang-format | clang-tidy, cppcheck | lizard, clang-tidy cognitive complexity | include-what-you-use, CMake graph (custom layer checks) | CodeQL, Coverity, flawfinder; sanitizers (dynamic) |

Cross-language: duplication jscpd / PMD CPD / Sonar; secrets gitleaks / trufflehog / host push protection; deps and licences OSV-Scanner, Trivy, ORT, Dependabot/Renovate; hooks pre-commit, Lefthook, Husky, lint-staged [memory].

## 8. Baseline ownership

The baseline **owns** (non-inferable, checkable): which checks exist and gate merge, the one local command each, its lane and speed, the threshold or ratchet in effect and that growth is a delta, which flow step uses it, and which AD-n it checks. It **points to** (one link each, never copied): CI workflow files, tool configs (`.editorconfig`, `phpstan.neon`, ESLint/Ruff/detekt configs), baseline and suppression files, the Sonar quality gate, branch protection or rulesets (required checks), hook configs (`.pre-commit-config.yaml`, `lefthook.yml`, `.claude/settings.json`). It **ignores**: rule lists, formatting rules, pipeline internals, caching config.

Template (page `docs/architecture/quality-gates.md`, or a section of the commands page; the task name is the ID AD-n "Checked by" cites):

```markdown
## Quality gates
Configs: [CI](../../.github/workflows/ci.yml) · [analyzers](../../.editorconfig) · [required checks](<host settings link>)
| Check | Local command | CI job | Lane | Threshold / ratchet | Speed | Flow steps | Checks |
|---|---|---|---|---|---|---|---|
| format | `make format-check` | `ci/format` | edit, pre-commit, PR | zero diff | 3 s, changed files | dev, fix | – |
| build | `make build` | `ci/build` | pre-push, PR | warnings = errors (Directory.Build.props) | 90 s, affected | dev, fix | – |
| analyzers | in `make build` | `ci/build` | PR | `.editorconfig` severities; AnalysisLevel 8 | in build | dev, review | P-2 |
| complexity | `make complexity` | `ci/quality` | PR | cognitive ≤15 new code; baseline may only shrink | 20 s, changed files | fix, review | – |
| arch | `make arch` | `ci/test-unit` | pre-push, PR | zero violations | 15 s | review | AD-1, AD-4 |
| unit | `make test-unit` | `ci/test-unit` | pre-push, PR | all pass | 60 s | test, fix | AD-12 |
| secrets | `make secrets` | `ci/secrets` | pre-commit, PR | zero; `.gitleaksignore` reviewed | 2 s staged | dev | AD-9 |
| sast | CI only | `ci/codeql` | PR, nightly | no new high | 12 min | review | – |
| audit | `make audit` | `ci/audit` | PR (lockfile), nightly | no new high CVE; licence allowlist | 10 s | review | – |
Gating: format, build, arch, unit, secrets. Advisory: complexity, sast, audit.
Per flow (also in the AGENTS.md block): dev `make check-fast` · test `make test-unit` · fix rerun the failing task · review `make check-review`
Missing (fog): dead code, duplication.
```

## 9. Presets, alternatives and questions

| Sub-topic | Question (≤100 chars) | Preset | Alternatives |
|---|---|---|---|
| Inventory | Confirm the detected checks, commands and CI jobs in this table? | Detected rows, one per check | Drop rows · Add a check the scan missed · Other |
| Command contract | Which command should agents run per check: the runner task or the raw tool? | Runner task CI also calls | Raw tool command · CI-only, no local command · Other |
| Gating | Which checks block merge, and which only advise? | Required CI checks gate; the rest advisory | All gate · Only build and tests gate · Other |
| Lanes | Which lane runs each check: edit, pre-commit, pre-push, PR CI or nightly? | By speed per §3 lanes table, as detected | Everything in PR CI · Keep detected stages as is · Other |
| Scope | Locally and in PR CI, run checks on changed or affected code only? | Affected/diff locally and on PRs; full on main and nightly | Always full · Diff only, no nightly · Other |
| Ratchet | How are existing violations handled? | Record detected baseline or new-code gate; growth = structural delta | Zero tolerance · No gate on legacy · Other |
| Flow mapping | Which check must an agent run before claiming done in each flow step? | dev fast set, test unit, fix the failing check, review the review set | One `check` task for all steps · Other |
| Budgets | Time budget per lane? | edit ≤5 s, pre-commit ≤10 s, pre-push ≤3 min, PR ≤10 min | Looser (pre-push ≤10 min) · Record actuals only · Other |
| Agent hooks | Record existing agent hooks that run checks as the edit lane? | Link if detected, else "none" | Skip agent hooks · Other |
| Gaps | Record missing catalog checks as fog items, without proposing tools? | Fog line only where a found trap shows the need | List all missing · Ignore gaps · Other |
| Review recipe | Should every reviewing agent follow the vertical-flow recipe on the diff? | Yes, in `review.md` | Dedicated reviewer only · Other |

Detect signals per ecosystem (inner researcher; read-only, no tool runs required beyond `--version`/`--help` if the user allows):

| Ecosystem | Signals |
|---|---|
| .NET | `Directory.Build.props/targets` (`TreatWarningsAsErrors`, `AnalysisLevel`, `EnforceCodeStyleInBuild`, analyzer `PackageReference`s), `.editorconfig` `dotnet_diagnostic.*`, `.globalconfig`, `dotnet-tools.json` (dotnet-format, csharpier, dotnet-affected), arch test projects referencing NetArchTest/ArchUnitNET |
| JVM | Gradle plugins (spotless, detekt, ktlint, checkstyle, pmd, spotbugs, errorprone), `detekt-baseline.xml`, Maven `<plugins>`, ArchUnit test deps |
| PHP | `composer.json` scripts and require-dev (phpstan, psalm, phpmd, php-cs-fixer, deptrac, rector), `phpstan.neon(.dist)`, `phpstan-baseline.neon`, `psalm-baseline.xml`, `phpmd.xml`, `deptrac.yaml` |
| JS/TS | `package.json` scripts, `eslint.config.*`, `eslint-suppressions.json`, `.prettierrc`, `biome.json`, `tsconfig` strict flags, `.dependency-cruiser.*`, `knip.json`, `nx.json`, `turbo.json`, `.husky/`, lint-staged |
| Python | `pyproject.toml` `[tool.ruff/mypy/pylint/importlinter]`, `setup.cfg`, `tox.ini`, `noxfile.py`, `.importlinter`, mypy `ignore_errors` overrides |
| Go | `.golangci.yml`, `Makefile` lint targets, `tools.go`, `govulncheck` in CI |
| C/C++ | `CMakeLists.txt` warning flags, `.clang-format`, `.clang-tidy`, cppcheck suppressions, compile_commands.json |
| Any | CI files (`.github/workflows`, `.gitlab-ci.yml`, `azure-pipelines.yml`, `Jenkinsfile`, `.circleci`), job names and `needs`, path filters, schedules, matrix and `fail-fast`; `.pre-commit-config.yaml`, `lefthook.yml`; `sonar-project.properties`; `.gitleaks.toml`; Dependabot/Renovate config; `.claude/settings.json` hooks; `.agents/checks/`, `.cursor/BUGBOT.md`, `REVIEW.md`; `CODEOWNERS`; read-only `gh run list` for job durations if permitted |

Greenfield: no detection; ask the Command contract and Lanes questions with the language preset from §7 as `(planned)` rows; the skill still installs nothing.

## 10. Fine-tune drift signals

| Signal | Doc says / code shows | Proposed fix |
|---|---|---|
| CI job not in table | new job in workflow | add row (ask gating vs advisory) |
| Row with no CI job or runner task | job or target removed | delete row; AD-n citing it → "unchecked" (ladder C-44) |
| CI command ≠ local command | YAML calls raw tool with other flags or threshold | flag as DV-n; propose CI call the task (user fixes) |
| Threshold changed in config | page says 15, config says 25 | update row; a loosened threshold counts as a structural delta |
| Ratchet grew | baseline/suppression file larger than at last run (`git log -p` count) | report; growth since last run listed with commits |
| Lane over budget | median CI or hook duration > lane budget | move check to a later lane or flag "affected-only missing" |
| Required checks drift | host required checks (read-only) ≠ "Gating" line | update the line; never change host settings |
| New tool config | e.g. `deptrac.yaml` appears | add row; AD-n now checkable → propose "Checked by" |
| Rule now lint-enforced | AD-n or P-n line restates a lint rule | delete the prose (admission test 1), keep "Checked by" |
| Flow line stale | AGENTS.md per-flow command not in runner | fix the block line |
| Hook drift | `.claude/settings.json` or pre-commit hooks changed | update edit/pre-commit lane rows |

## 11. Proposed claims (ledger format)

| ID | Claim | Source(s) | Strongest critic | Evidence | Verdict | Falsified if | Map ticket |
|---|---|---|---|---|---|---|---|
| C-48 | Quality-gates table: check, local command, CI job, lane, threshold/ratchet, speed, flow steps, AD-n | decisions.md; Gloaguen exact commands; Scripts to Rule Them All | Gloaguen: CI config is inferable, the table duplicates it | measured (commands) / practitioner | core preset | Agents run wrong or full checks as often with the table as without | Command contract and quality gates |
| C-49 | Runner task name is the check ID that AD-n "Checked by" cites; no new ID namespace | decisions.md stable IDs | Task names get renamed; IDs rot | untested | preset | Fine-tune finds most "Checked by" names broken after renames | Command contract and quality gates |
| C-50 | Four per-flow command lines in the AGENTS.md block | C-2; research-noise L0 | Block budget ≤13 lines | measured (indirect) | core preset | Agents in fix/review run the same commands with and without the lines | AGENTS.md block and routing rows |
| C-51 | Ratchet growth, suppressions, loosened thresholds = structural delta and a fit check | ESLint/PHPStan ratchets; research-sdlc test weakening | Noise: every legacy fix touches the baseline file | vendor guidance | preset | Check fires mostly on legit baseline shrinkage | Structural-fit review contract |
| C-52 | Vertical-flow review recipe for any reviewing agent, diff-scoped, check output first | decisions.md; Google eng-practices; MS playbook | Bugbot/Anthropic: agentic reviewers find something anyway | practitioner | core preset | Recipe reviewers' verdicts agree no better than free-form ones | Structural-fit review contract |
| C-53 | Lanes with time budgets per check | research-testing-principles §2.4; Beck ten-minute build [memory] | Budgets are team taste; no measured agent effect | practitioner | preset | Budgets never trigger a drift item or a lane move | Command contract and quality gates |
| C-54 | Missing checks go to the fog list only when a found trap shows the need | admission test 2; decisions.md no install | Users expect a recommendation | practitioner | preset | Fog items never get acted on across runs | Command contract and quality gates |

All pass the admission gate: non-inferable (which job gates, which command agents run, ratchet rule), prevents a mistake (wrong/full runs, cheap-green suppressions), cheap (block 4 lines; page row loaded only on failure), checkable (every cell is a path, task or job name).

## 12. Map tickets

New ticket (merges the command-contract part of C-2 out of "Core and conditional topics per project type", which keeps only the topic tier decision):

### Command contract and quality gates
`wayfinder:grilling`

## Question

What does the quality-gates table record (check, local command, CI job, lane, threshold or ratchet, speed, flow steps, AD-n checked), where does it live (own page or the commands page), which four per-flow command lines go in the AGENTS.md block, how does the runner task name serve as the "Checked by" ID, and how are missing checks, CI/local mismatches and ratchet growth reported without installing or configuring anything?

Context: research-quality-gates.md §1–§5, §8–§10; decisions.md static analysis and CI/CD bullet; claims-ledger C-2, C-4, C-44, C-48–C-54; research-testing-principles §2.4 and T24d (test lanes); research-gaps #1.
Blocked by: Core and conditional topics per project type; File layout, frontmatter and stable IDs.

Additions to existing tickets:
- **Core and conditional topics per project type**: the command contract leaves this ticket for "Command contract and quality gates"; keep it core for every project type.
- **Testing and principles presets**: T24d lanes become rows of the quality-gates table (tests are checks); one lane vocabulary across both pages.
- **Structural-fit review contract**: add the vertical-flow recipe (§6) to `review.md`; add checks "suppression, baseline or threshold loosened" and "gating job removed or CI command diverges from local"; verdicts cite failing checks by task name.
- **AGENTS.md block and routing rows**: four per-flow command lines (dev, test, fix, review) count against the block budget.
- **Noise dials and flow profiles** (research-noise): add a "Run" column to the profiles; tool docs and configs never in any profile.
- **Autonomy ladder and auto-merge eligibility** (research-sdlc): A0 needs all "Gating" checks green and no ratchet growth.
- **Definition of Done and Ready per boundary** (research-sdlc): DoD rows cite check task names, not prose.
- **Rule escalation and retirement on fine-tune**: the ladder's last rung is a row in the quality-gates table; an AD-n whose check disappears drops back to "unchecked".
- **Baseline freeze and drift contract**: §10 signals join the drift table; host required checks are read, never written.
- **Verify step and reader test**: mechanical checks: every command exists in the runner file, every CI job name exists in a workflow, every AD-n "Checked by" resolves; reader-test question "which command do you run before review in boundary B?".
- **Evals with and without the baseline**: case "fix a failing lint": with vs without the table, measure wrong or full-suite runs and suppressions added.
- **Greenfield path**: `(planned)` gate rows from the language preset (§7), no tooling installed.

Wiring: Command contract and quality gates ← Core and conditional topics per project type; File layout, frontmatter and stable IDs. Structural-fit review contract, AGENTS.md block and routing rows, Verify step and reader test, Autonomy ladder and auto-merge eligibility also ← Command contract and quality gates. SKILL.md and references split also ← Command contract and quality gates.
