# Testing and principles presets

Status: proposed answer, not decided.

## Answer

**1. Depth.** Two pages, `testing.md` (≤60 lines) and `principles.md` (≤60 lines, ≤10 global P-n). They are routed and never always-loaded (C-8). What is asked and what comes from facts:

| Topic | First run | Option 1 (preset) | Alternatives |
|---|---|---|---|
| T24 matrix row per boundary | core, round "Gates and tests" | Style-card Tests row mapped to real test projects | `(planned)` rows for untested boundaries · link an existing guide that has a matrix |
| T24a shape | asked, high-stakes | Per boundary from the card: pyramid for domain cores, trophy for UI/CRUD/vertical slice, honeycomb for services and module APIs | One shape everywhere · keep measured shape |
| T24b school and doubles | asked, high-stakes | Classicist: real in-process classes and own DB; fake unmanaged systems at our own port; mock only to assert an outgoing call | Mockist (outside-in, role interfaces) · fakes only |
| T24c style and naming | fact if one pattern has ≥60% of 50 sampled names, else `depth: off` | Detected majority | Framework idiom · Given-When-Then |
| T24d lanes | not on `testing.md`: rows of the quality-gates table (rule 3) | – | – |
| T24e flaky and data | fact when skips, CI retries or a shared test DB are found, else off | Quarantine tag + ticket, fix or delete; each test owns its data; no retry-until-green | Temporary CI retry with ticket |
| T24f TDD and coverage | not on `testing.md`: `/deliver` implement phase owns "test first for rules and bug fixes"; a detected coverage threshold is the gate row's threshold | – | Tests in the same change, order free |
| T38 logic shape | asked, round "Principles" | Measured: A linear (switch on closed set, step comments) · B polymorphism · C functional core. Greenfield: A unless the user names an open, growing set of variants | the other two |
| T39 errors and state | asked only if detection is mixed, else fact | Results for expected outcomes, exceptions for unknown failures, immutable values (language idiom: errors as values in Go/Rust) | Exceptions + global handler |
| T36 wiring | bulk screen | Constructor injection, one composition root per deployable, lifetime rule | Manual wiring in main · framework module conventions |
| T37 design shortlist | bulk screen | AHA + YAGNI: extract on the third copy; no interface without a second implementation or an unmanaged edge | SOLID-first · DRY-strict |
| T40 code style | bulk screen | One line: formatter `<config>` owns formatting; match surrounding code | Link standards doc |
| Tidying (CC-8) | bulk, round "Tuning" | Ships as one P-n (rule 4) | Separate PR · never in feature work |

Soft size limits (method/file/params) are dropped from T40: complexity is a quality-gates threshold or nothing.

Every preset row with no repo evidence is written `Why: preset` (evidence gate). Rows are `ID | Do | Don't | Why`, in project names, one exemplar file per section, no definitions (terms live in `terms.md`).

**2. Overrides per boundary.** Defaults live once on the topic page; a boundary that differs gets one line on its boundary page, never a new row on the topic page:

`Differs from defaults: shape honeycomb (tests via module API) · P-7 not here, pricing uses new class per rule (open set). Why: <kind> <ref>`

- ≤3 items per boundary. More than 3 means a different style: narrow the P-n `applies_to` instead.
- The matrix row already is per boundary; only T24a, T24b and P-n get override items.
- A measured cone (mostly e2e) is not a DV-n (DV-n is AD-n only). It is the boundary's as-is with a direction: `as-is: cone · direction: pyramid`.

**3. Lanes become quality-gates rows. One vocabulary:** lane = `edit · pre-commit · pre-push · PR · main · nightly`; scope = `changed · affected · full` in the Speed column; size = `small · medium · large` (Google) only on `testing.md`.

| Matrix column (testing.md) | Gates table column |
|---|---|
| Boundary, Kind, Size, Location, May touch, Doubles at, Proves, **Check** (task name) | Check, Local command, CI job, Lane, Threshold, Speed, Flow steps, Checks |

- One gates row per runnable suite (`test-unit`, `test-int`, `test-e2e`), not per tier. The matrix `Check` cell is that task name; the lane is written only in the gates table.
- "Never run two integration projects at once" is a G5.6 parallel-work hazard line on the commands page, not on `testing.md`.
- Commands and runner quirks stay in the existing test guide, linked.

**4. Tidying ships, as a P-n.**

| ID | Do | Don't | Why |
|---|---|---|---|
| P-n | Tidy only code this change touches, in its own commit | Mix renames or moves into the behaviour commit | review sees structure and behaviour apart |

- Small fixes use the waiver trailer `Waives: P-n (one-line fix)`; ≥3 waivers per fine-tune → narrow or drop (one-rule answer).
- "Refactor-only work needs a ticket" is not a P-n: it is a stop rule in `/unticketed` (ticket "When unticketed work needs a ticket").
- A standards doc that bans drive-by refactors (Repo A) is compatible: the row is kept as written there.

**5. Route instead of write.** Per topic, not per page:

1. A repo doc that states the answer for a topic (T24a–c, T36–T40) → `kept: <doc>#<anchor>`; nothing written for it.
2. The doc covers ≥3 of T36–T40 (or the matrix for T24) → route the whole page: no `principles.md`/`testing.md`; catalog line + routing row point at the doc; gaps are proposed as additions to that doc, one confirm.
3. Fewer → write the page with the gaps only, linking the doc for the rest.
4. Doc and code disagree → asked, code is the preset for "what is".
5. Citations: P-n IDs are added inline to the routed doc only with the user's yes (preset yes); else reviewers cite the heading anchor and the finding is advisory (CC-4 needs an ID to block).

## Why

- Testing off the always-loaded file cut cost ~21% with no accuracy loss (Gloaguen, https://arxiv.org/html/2602.11988; measures-for-the-objective). Hence routed pages; the page budget drops from research-testing-principles §6's ≤80 because lanes and TDD leave it.
- Pareto: T24a–f, T36–T40 extras start `depth: off` (core-and-conditional answer §3; research-cost §3 "promote matrix only; T24a–f stay preset"). Only shape and school are high-stakes (question-round-mechanics stakes table); T24c/e are repo facts or nothing.
- Classicist preset: Khorikov managed vs unmanaged (https://enterprisecraftsmanship.com/posts/when-to-mock/); Google prefers real dependencies (https://abseil.io/resources/swe-book/html/ch11.html). Research-testing-principles §2.2.
- T38 has no fixed winner: Fowler's catalog has both directions (https://refactoring.com/catalog/replaceConditionalWithPolymorphism.html); Repo A rules out strategy classes (decisions.md). So option 1 is the measured shape.
- One lane vocabulary: research-quality-gates §12 ("tests are checks"); its lane list is the superset; testing-principles §2.4 lanes map onto it.
- Tidying: Beck separates structure and behaviour changes (research-cost §2). A controlled experiment found decomposed changes gave fewer false-positive review findings, same defects found (di Biase et al. 2019, https://arxiv.org/abs/1805.10978); tangled changes hurt review (Barnett et al. 2015, https://www.microsoft.com/en-us/research/publication/helping-developers-help-themselves-automatic-decomposition-of-code-review-changesets/).
- Over-application of P-n (C-9 critic): plain "Don't", no caps, because shouted rules overtrigger (https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices); waiver counts catch it.
- Route: C-31 (link, never rewrite unasked); research-testing-principles §5–§6 ("kept: <standards doc>").

Charter: output = baseline (`testing.md`, `principles.md`, gates rows) and `/deliver` implement and review. Cost = during (right test kind and place, right suite run) and review (cited P-n, fewer false findings). Constraints kept: quality (classicist, test first in the flow), integrity (P-n citable), collaboration (overrides visible per boundary).

## Open conflicts settled

- **Principles round: core answer round 7 vs question-round-mechanics (none).** Pick: one call, T38 asked, T39 asked only if mixed, T36/T37/T40/tidying as a bulk screen. With a routed standards doc the call is facts only. Most argued review topic, one call.
- **Ice-cream cone as DV-n (testing-principles §2.1) vs DV-n AD-n only (one-rule answer).** Pick: as-is + direction on the boundary page.
- **Lane words (testing-principles §2.4 vs quality-gates §8).** Pick: gates vocabulary; lanes only in the gates table.
- **Test row owner (topics §6 vs testing-principles §2.6).** Pick: style card owns it (style-kit-depth answer).
- **T24f owner.** Pick: `/deliver` implement phase; `testing.md` writes nothing.
- **testing.md budget ≤40 (topics §5) vs ≤80 (testing-principles §6).** Pick: ≤60.
- **CC-8 critic "separate commits slow small fixes".** Pick: P-n with waiver, not AD-n.

## Assumed from blockers

- Core and conditional topics: T24 row core; T24a–f, T36–T40 extras at `depth: off` unless asked here (its answer).
- One rule list: P-n separate from AD-n; `Differs from defaults` line; `Waives:` trailer (its answer).
- Style-kit depth: card Tests row seeds T24/T24a (its answer).
- Evidence gate: `Why: <kind>` tags; preset-only rows flagged (its answer).
- Command contract and quality gates: gates table as in research-quality-gates §8; task name = check ID.
- Glossary: `terms.md` owns unit/integration test, test double, managed/unmanaged, tidying; `testing.md` uses them, never redefines.

## Disagrees with decisions.md

- decisions.md lists test style and speed tiers inside the testing topic. Here style is a fact or `depth: off`, and speed tiers live in the gates table. Still recorded; only the page and the first-run depth differ.

## Needs the user

1. T24c–e only from repo facts, else `depth: off`? Pick: yes.
2. Tidying as a waivable P-n (not flow-only, not AD-n)? Pick: P-n.
3. Add P-n IDs inline to an existing standards doc, with a yes? Pick: yes.
4. Drop soft size limits from T40? Pick: yes.

## Falsifier

- `testing.md` loaded on non-test tasks, or test tasks pass equally without it (C-8) → exploration steps and doc tokens, with vs without.
- Eval agents rewrite unrelated code toward P-n rows, or a P-n gets ≥3 waivers per run (C-9) → structural-fit precision on labelled diffs; waiver count from `git log`.
- Split vs mixed tidy commits show no change in review rounds or false findings (CC-8) → review rounds per change, hand-off files.
- Agents run the wrong suite or put tests in the wrong project with the matrix + gates rows loaded → wrong/full runs and misplaced tests in evals; reader test "where does a webhook test go, may it hit the DB?".
- Routed standards doc: reviewers' P-n citations resolve no better than with a written `principles.md` → verdict precision.
