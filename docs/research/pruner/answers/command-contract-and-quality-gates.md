# Command contract and quality gates
Status: proposed answer, not decided.

## Answer

**1. Two homes (decisions.md round 2).** Commands live in `docs/development/`, gate policy in `docs/architecture/quality-gates.md` (≤40 lines: `## Gates`, `## Lanes`, then the report lines; frontmatter `summary`, `read_when: a check fails; before review; adding a check`, `applies_to: **`). quality-gates.md restates no command: its first line links `../development/index.md`. If an owner doc already holds the commands (CONTRIBUTING, a testing guide with local toolchain quirks), `development/index.md` links it with one line and restates nothing.

**2. `docs/development/`** (from gaps #1):
- `index.md` (≤40): table `Task · Command · When · Speed`, one row per daily command: build/compile, lint, format, test, single test (exact filter syntax), run, `ci-watch` (host CLI, e.g. `gh pr checks --watch`), `cleanup` (merged worktrees and branches, rules in `branches.md`). Each Command cell is exact. No prose beyond one `For:` line and links to `setup.md` and `branches.md`.
- `setup.md` (≤40): one-time steps: toolchain pins, install, env var names, first build, known local failures. Never routed from the block or `flows.md`; `index.md` and a failing-command note reach it.
- `<task>.md` (≤40): only when a task needs >3 lines of detail. Linked from its row.

**3. `## Gates` table: rows are mechanical only.** The table header line says `All rows mechanical: exit code, same task locally and in CI.` Judgment checks live in `review.md` with their own label (Structural-fit review contract). The table records only what config doesn't already say; tool configs are linked from one `Configs:` line above the table.

| Column | Holds | Source | Empty when |
|---|---|---|---|
| Check | runner task name = the check's ID | Makefile / justfile / package.json / … | never |
| Local | link to the task's row in `../development/index.md` (the command lives there once) | runner file | `CI only` (allowed, see 6) |
| CI job | workflow job name | CI file | `local only` → Mismatch line |
| Lane | edit · pre-commit · pre-push · PR · nightly (one vocabulary, also used by `testing.md`) | hooks, CI triggers | never |
| Gate | `gating` (blocks merge) or `advisory` | host required checks (read only) | never |
| Threshold / ratchet | number with its config file, or the ratchet file | tool config, baseline file | `pass/fail` |
| Speed | median seconds + scope (`changed`, `affected`, `whole`) | CI run durations (read only), else `—` | unknown |
| Steps | dev · test · fix · review | asked | never |
| Checks | AD-n / P-n it proves | asked | `–` |

Below the table, one line: `Gating: <task>, <task>…`. This line is what A0 eligibility and DoD rows cite (Autonomy ladder; DoD tickets).

**4. `## Lanes`** (≤6 lines): the five lanes with preset budgets edit ≤5 s, pre-commit ≤10 s, pre-push ≤3 min, PR ≤10 min wall clock, nightly unbounded. Test tiers small/medium/large map onto these lanes in `testing.md`, which cites gate rows by task name and doesn't restate them.

**5. Commands per flow step: one line in the AGENTS.md block.**
`Run: dev <task> · test <task> · review <task> · fix: rerun the failing check by its name`
- dev = fast set: format + compile/lint on changed or affected code.
- test = small tier always, medium for touched projects.
- review = the PR-lane gating set, diff- or affected-scoped. The `/deliver` check phase runs this same command.
- fix = only the failing task, never the full suite.
- When the runner has no aggregate task, the line chains ≤3 existing commands with `&&`. A missing aggregate task can go to fog; the skill never adds one.
- One block line, not four, so the ≤13-line block keeps room for routing rows. It ends with a relative link to `docs/development/index.md`; setup and `cleanup` never appear in the block.

**6. The runner task name is the "Checked by" ID.**
- `Checked by: <Check cell verbatim>`, e.g. `Checked by: arch`.
- Rules inside an aggregate task: `build (CA2100)`.
- CI-only checks use the CI job name. GitHub requires job names unique across workflows for required checks, so the job name is stable enough.
- Judgment rows: `Checked by: review` plus the `review.md` check number.
- No new ID namespace (C-49).
- Verify resolves each cited ID to a Check cell, and each Check cell to a task in the runner file or a job in a CI file.
- An unresolved ID drops its AD-n to `unchecked`. That is a drift item, not a silent fix (C-44).

**7. Reports. The skill installs and configures nothing.** Three line types sit under the table. Fine-tune regenerates them from the drift signals (research-quality-gates §10):

| Line | Written when | Shape | Who acts |
|---|---|---|---|
| `Mismatch:` | CI calls the raw tool with other flags, scope or threshold than the local task; a gating local task never runs in CI; a documented command doesn't exist | `Mismatch: lint, CI .github/workflows/ci.yml:42 runs eslint --max-warnings 50, task runs 0` | user edits CI; fine-tune removes the line when they agree |
| `Missing:` (fog) | only when a found trap shows the need (C-54); names the gap, never a tool | `Missing: dead-code check; 3 unused handlers found in Billing/` | user; line expires at `depth: off` if never acted on |
| `Ratchet:` | a baseline/suppression file or threshold exists | `Ratchet: phpstan-baseline.neon, 212 entries at last run, may only shrink` | growth inside a PR = structural delta + fit check (C-51); fine-tune lists growth with commits (`git log -p`) |

Loosening a threshold, growing a ratchet file, adding a suppression, or removing a gating job counts as a structural delta. It is cited by the check's ID in the `Structural-delta:` trailer.

**8. Greenfield:** rows marked `(planned)` from the language preset (research-quality-gates §7), Local = `(planned)`. The first fine-tune after code lands turns them into detected rows or deletes them.

**9. Setup questions:** inventory, command contract, gating and lanes are confirmed on one bulk screen, because they are repo-answered. Only the ratchet stance and the flow mapping are asked (research-quality-gates §9 presets kept as is).

## Why

- **Exact commands are the one measured win.** Gloaguen et al.: `uv` instruction followed 1.6x vs <0.01 (README §studies; C-2). AGENTS.md lists build and test commands as a core section and says agents "attempt to execute relevant programmatic checks" when they're listed (https://agents.md/). Charter: serves baseline and `/deliver`/`/unticketed`; lowers cost during the change (no guessing, no full-suite runs).
- **Only non-inferable columns.** This settles the Gloaguen critic on C-48 (answers/evidence-gate-for-presets.md, conflict 5): CI config is linked, not copied. Gate, Steps and Checks can't be read from config. Speed and Lane can only be assembled from several files.
- **One page, not two:** one fact, one owner (topic-groups §1 dedupe merges gaps #1, C-2, C-48 and T34 into G5). Budget per topic-groups §5 (`quality-gates.md` ≤40). The check phase loads ~0.65k tokens.
- **Same task locally and in CI** is the decided contract (decisions.md static-analysis bullet). Prior art: GitHub's `script/cibuild` calls the same `script/test` (https://github.blog/engineering/engineering-principles/scripts-to-rule-them-all/); Nx affected runs the same targets locally and in CI (https://nx.dev/docs/features/ci-features/affected).
- **Job names as IDs:** GitHub warns that duplicate job names across workflows make required-check results ambiguous (https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches).
- **Ratchets are tool-native:** PHPStan reports unmatched baseline entries (https://phpstan.org/user-guide/baseline); ESLint fails on unused suppressions (https://eslint.org/docs/latest/use/suppressions); Sonar gates on new code (https://docs.sonarsource.com/sonarqube-server/latest/core-concepts/clean-as-you-code/introduction/). The baseline only records which ratchet exists. Agent trap: cheapest-green suppressions (research-quality-gates §4; research-sdlc test weakening). Constraint kept: quality.
- **One block line:** block budget ≤13 lines (C-18, C-50). review-notes §v1 lists `dev/test/review` commands; fix is a rule, not a command.

## Open conflicts settled

**research-security §13 Q2 / SEC-8: may a project grep be a `mechanical` "Checked by"?** Pick: **no, unless it already is a runner task that CI calls.**
- The decided definition of mechanical needs an exit code and the same run locally and in CI. A grep written into markdown has neither.
- Writing it as a task or CI step would be installing tooling (C-47 reject; decisions.md markdown only).
- The grep may appear as a reviewer's search hint on a `judgment` row: `Checked by: review; search git grep -n "FromSqlRaw" -- ':!Reporting/'`. That costs one line and keeps review cheap.
- It goes to fog only when a found trap shows the need (C-54).
- The rule ladder (C-44) may later *propose* that the team add it as a task. The user adds it.
- This matches research-security §6's last line.

**Four lines (research-quality-gates §5, C-50) vs `dev/test/review` (review-notes):** one line with three commands plus the fix rule (5 above).

**Own page vs commands page:** own page, holding the commands section (1–2 above).

**Lane vocabulary (T24d vs quality-gates §3):** the five quality-gates lanes. `testing.md` maps its tiers onto them (topic-groups §1).

## Assumed from blockers

- **Core and conditional topics per project type:** G5.1 gates table, G5.4 gating line and G10.1 per-flow commands are core for every type. They are confirmed on a bulk screen (answers/core-and-conditional-topics-per-project-type.md §2, §8). Monorepos get affected-only commands per package (G2.3).
- **File layout, frontmatter and stable IDs:** flat `docs/architecture/quality-gates.md`, ≤40 lines. Frontmatter is `summary` and `read_when` core, `applies_to` preset. The ID families B-, AD-, DV-, P- are unchanged, and no new ID family is added for checks.

## Disagrees with decisions.md

- **"Mechanical = same locally and in CI."** Read literally, this excludes CI-only checks with an exit code (CodeQL, history secret scans). The answer still labels them `mechanical` with Local = `CI only`. Such a check is still a deterministic blocker, and calling it `judgment` would break CC-4 blocking. Fix step: read the CI log by job name. If the strict reading is kept, CI-only rows become `judgment` and can't block.

## Needs the user

1. Is a CI-only check `mechanical`? **Pick: yes, Local = `CI only`** (see the disagreement above).
2. Speed column: measure from CI history, or leave it out? **Pick: keep it, read-only from CI durations, `—` when unknown.** Without it, lane budgets can't produce drift.
3. CI/local mismatch: `Mismatch:` line or a dated DV-n? **Pick: `Mismatch:` line.** DV-n is for code breaking an AD-n. A pipeline gap is not an architecture deviation.
4. Lane budgets: preset numbers or record actuals only? **Pick: preset numbers (C-53), used only as drift thresholds, never enforced.**

## Falsifier

- **C-48 table / C-50 line.** Eval "fix a failing lint" and "get to review", with vs without the page and line. If wrong-task or full-suite runs, suppressions added and tokens/steps don't drop, the table goes. Measures: cost of change (steps, tokens); delivery quality (checks green before review).
- **C-49 IDs.** If more than ~20% of `Checked by` IDs are unresolved at a fine-tune, task names are too unstable. Measure: integrity, drift items per fine-tune.
- **Report lines.** If `Mismatch:`/`Missing:` lines survive three fine-tunes without action, they're noise: cut to `depth: off`. Measure: drift trend.
- **Ratchet as delta.** If the fit check fires mostly on legitimate shrinkage (C-51), narrow it to growth only. Measure: verdict precision on labelled diffs.
- **Grep pick.** If labelled diffs show reviewers miss grep-findable violations at the same rate with and without the search hint, drop the hint. Measure: verdict precision.
- **Language and harness independence:** holds wherever a runner or CI file exists. Repos with neither get `(planned)` rows only (conditional).
