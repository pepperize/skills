# Greenfield path

Status: proposed answer, not decided.

## Answer

**1. Greenfield is a property of each row, not a mode.** Setup has two modes, and greenfield stays inside setup (decisions.md). The inner researcher reports greenfield when it finds no build unit that holds source code (README, licence and an untouched template scaffold don't count). In that case the detect steps become questions. Every cell that points at something not there yet carries `(planned)`. The flag is per cell, so after a partial build the baseline holds both planned and real rows. No mode switch or state file is needed.

**2. `(planned)` rule (one rule, every page).**
- **Where it goes:** only on a cell whose referent doesn't exist yet: a path, command, CI job, test location, store, dashboard or owner link. Boundary rows use the boundary `status` value `planned`. Rules (AD-n, P-n, placement, DoD) carry no marker: they apply from the first commit.
- **What it means to agents:** "create here", not "look here". A planned path is never searched. A planned gate is never run.
- **Checks:** a planned check counts as `judgment` (`Checked by: review`, research-topics T6 greenfield). It becomes `mechanical` when its command exists and exits 0 or 1.
- **How it goes away:** a change that creates a planned path names that boundary's ID in its `Structural-delta:`. That trailer already triggers fine-tune, so no new trigger is needed (decided).

**3. Greenfield round plan** (replaces the first-run plan in "Question-round mechanics" when there is no code; ≤4 questions per call, same order rules):

| # | Round | Questions | Kind |
|---|---|---|---|
| 1 | Home and pitch | doc home (preset `docs/architecture/` + `docs/adr/`), T1 purpose + non-goals from the user's pitch, T3 stack pins (language, runtime, hosting) | bulk for home; T1, T3 asked |
| 2 | Drivers | team tier (solo / one / multi), domain shape (CRUD / rich rules / unclear), deploy driver (one deployable / named reason for more), planned surfaces (HTTP API, UI, queue, store, published package; multi-select) | asked, one call |
| 3 | Style | T4 + T4b + T4c, preset from the table in 4 | asked |
| 4 | Boundaries and tree | T5 boundaries from capabilities; tree from 2–3 options | asked |
| 5 | Rules and placement | T6, T8 from the style card's seeds, in the picked tree | asked |
| 6 | Gates and tests | gate rows (see 6), T24 row, T24a shape | asked |
| 7 | Review | T28 from the card's review seeds, G6.1, G6.2 | asked |
| 8 | Agreements | AC → check, DoD rows, ladder (start rung: see blockers) | asked |
| 9 | Tuning | one bulk screen, as in brownfield | bulk |
| 10 | Flows and routing | `/deliver` + `/unticketed` variants, T27 block in overview-pointer mode | asked |

Round 2 answers feed the conditional topics in place of detection. Each planned surface turns its conditional row on, written as direction: T19a rows for an HTTP API, a webhook or a store; G4.2 for a published package; the G4.6 + T22 question for UI. A surface nobody named stays `off`.

**4. Style preset from the drivers** (research-topics T4 greenfield line, style-card "Fits / watch"):

| Drivers (round 2) | Preset (option 1) | Alternatives |
|---|---|---|
| CRUD, solo or one team, one deployable | Layered monolith | Vertical slice |
| Unclear domain, feature-centric | Vertical slice monolith | Layered |
| Rich rules | Clean Architecture monolith + DDD tactical | Hexagonal (many external adapters) |
| Multi-team or named scaling driver | Modular monolith, with extraction criteria in ADR 0001 | Microservices, only with a named driver |
| Queue or broker among the planned surfaces | + event-driven modifier | none |
| UI surface | + MVVM/MVC for the UI boundary only | none |

Microservices are never option 1 in greenfield (Fowler, Monolith First).

**5. Boundaries and tree.**
- **Boundaries:** 2–5, taken from the capabilities the user lists. Prefer fewer, larger ones (T10 greenfield). Each row's Where cell is `(planned)`.
- **Tree:** propose 2–3 folder trees for the chosen style. The user picks one, and only the picked tree's paths are written (spec-kit "Structure Decision").
- **Pages:** T5b preset "None yet, table only". Pages split only once a hot spot shows up on fine-tune.
- **No scaffolding:** nothing is created on disk.

**6. Gate rows from the language preset** (research-quality-gates §7, §9):
- **Rows:** four, each `(planned)`: build/typecheck with warnings as errors, format, lint, unit tests. The tool is the community default for the T3 stack, named as a choice and never installed.
- **Task names:** the runner task name is fixed now (e.g. `make test-unit`, `npm run lint`). It is the stable "Checked by" ID once the command exists.
- **Thresholds:** preset **zero on all code, no ratchet**. There are no legacy violations to baseline, so a ratchet would only make room for new ones.
- **Lanes and budgets:** the §9 presets.
- **Fog lines:** arch, complexity, SAST, secrets and audit go to the fog list. A planned surface that implies risk (HTTP API, store) puts `secrets` and `audit` on the fog list as named candidates. They are not rows.

**7. ADR 0001.**
- **Content:** Nygard form, Status `Accepted`, ≤60 lines. Title: "Style, deployment unit and layout".
  - **Context:** the round 2 drivers and the T3 stack pins, as forces.
  - **Decision:** the style sentence, the deployment unit with extraction criteria if modular, and the picked tree.
  - **Consequences:** includes "rows marked (planned) are checked at the first fine-tune after code lands".
- **ADR 0002:** only if the user picked a persistence choice with a real trade-off (T25 greenfield). The stack gets its own ADR only if the user weighed alternatives in round 1.

**8. Evidence tags** ("Evidence gate for presets"):
- Rules that come from the style decision (T6 dependency rule, T8 placement) get `Why: decision ADR-0001`. The other rule lines get `Why: preset`.
- The "keep preset-only rules?" question is **not asked**. Every line would be preset-only, so "drop them now" would empty the baseline.
- Fine-tune doesn't offer uncited `Why: preset` lines for deletion until the first fine-tune after code lands has run.

**9. Skipped until code exists** (written as noted, not asked):

| Topic | Greenfield write |
|---|---|
| G2.2 as-is | none; direction per boundary only (decided) |
| T23 DV-n | none; risks only (unknown domain, new tech), ≤3 lines |
| T5b pages, hot spots | table only |
| T7 never-edit paths, G2.1 generated map | off, unless the tree plans a codegen folder |
| T13 runtime flows | off; the T1 context diagram lists planned actors |
| T9–T11 | glossary seed from the pitch only if DDD is on; ≤5 terms |
| Gate actuals, durations, ratchets | none (see 6) |
| T26 routing | one row per planned boundary, overview-pointer mode; deep links once pages exist (T27 greenfield) |
| Ops (G9) | tier from the intended type; contract rows `(planned)`; SLO "none"; evidence block "SLO-critical only" (research-ops §11) |
| T29 ownership | owner column from the answer, `(planned)`; no divergence report (research-sociotech §6) |
| Readiness rows | none (evidence only) |

**10. First fine-tune after code lands** (decided: it records the as-is). Run it per planned cell:
- **Path exists:** drop the marker.
- **Path differs:** one question: update the row (preset), or record a DV-n.
- **Command now runs:** replace the planned gate row with the detected row.
- **Boundary with code:** record its as-is and ask T23.

The setup report (not the baseline) ends with one line: "First change: a walking skeleton through the picked tree, making the build, format, lint and unit rows runnable."

## Why

- **Per-cell marker, not a mode:** decisions.md allows two modes only. YAGNI says to write nothing for code that doesn't exist and to mark it `(planned)` (research-cost §YAGNI, https://martinfowler.com/bliki/Yagni.html). A per-cell marker lowers the cost of a partial build: no mode change, no rewrite.
- **Inputs:** research-web §8.4 step 1 asks for the primer and quality goals instead of detection. Round 2 asks only the drivers the T4 heuristic reads, so T2 stays off (it is outside the core set in "Core and conditional topics per project type").
- **Style table:** research-topics T4 greenfield line and the style-card "Fits / watch" field, which exists only for this ticket (answers/style-kit-depth.md). Monolith first: "you shouldn't start a new project with microservices" (https://martinfowler.com/bliki/MonolithFirst.html).
- **Tree pick:** spec-kit's plan template offers layout options. The chosen one records real paths, and the unused options are deleted (https://github.com/github/spec-kit/blob/main/templates/plan-template.md; research-github §Brand-new projects).
- **ADR form:** Title, Context, Decision, Status, Consequences; superseded, never rewritten (https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions; research-topics T25).
- **Planned gates and judgment checks:** research-quality-gates §9 ("`(planned)` rows, installs nothing") plus the decided mechanical/judgment split. A command that doesn't exist has no exit code.
- **Walking skeleton:** a thin, connected, working architecture as the first slice (Cockburn, https://alistaircockburn.com/Bio; research-gaps "Lifecycle: Greenfield"). It turns planned gates into mechanical ones the soonest. It goes in the report only, so the baseline stays thin.
- **Flagging:** research-noise §3.4 calls flagging "the honest middle" when there are no incidents yet. Claims-ledger C-32 notes the greenfield tension.
- **Charter:**
  - **Output:** baseline, plus `/deliver` check steps that know a planned row isn't run.
  - **Cost:** lower before the change (the place is decided) and after it (one fine-tune resolves the markers).
  - **Constraint:** integrity holds because AD-n apply from the first commit. Quality holds because zero-tolerance gates go mechanical at the skeleton.

## Open conflicts settled

The ticket names no "Open conflict:" line. Three conflicts within the research are settled here:
- **ADR 0001 content:** T3 says it holds the stack, T25 says style + layout. Pick: style, deployment unit and layout, with the stack pins in Context. The stack rarely changes on its own, and one ADR keeps the root ≤3 lines.
- **Ask T2 quality goals in greenfield** (research-web §8.4), or keep it off (core set)? Pick: off. The four round 2 drivers are what the style table reads. The ranked quality goals change no preset.
- **Ask the noise §3.4 flag question?** Pick: not in greenfield (see Answer 8).

## Assumed from blockers

- **Core and conditional topics per project type:** core set and merged rounds as in its answer. Conditional rows turn on from detection, which greenfield replaces with the planned surfaces from round 2.
- **Style-kit depth:** one ≤12-line card per kit, including "Fits / watch". Seeds are always mapped to real (here planned) paths, never written verbatim.
- **Command contract and quality gates:** the runner task name is the "Checked by" ID. The table columns are as in research-quality-gates §8. A project grep isn't installed tooling (that ticket's open question doesn't change this answer).
- **Autonomy ladder** (owns the start rung): all A1 until fine-tune shows N clean merges per class (research-agile #15).

## Disagrees with decisions.md

None.

## Needs the user

1. **ADR 0001 = style + deployment unit + layout, stack in Context?** Pick: yes. Alternative: a separate ADR 0002 for the stack.
2. **Greenfield gate threshold zero on all code, no ratchet?** Pick: yes. Alternative: the brownfield preset "new-code gate".
3. **Walking-skeleton line in the setup report?** Pick: yes, report only, never a baseline line or a ticket.
4. **Keep microservices out of option 1 in greenfield?** Pick: yes; offered only with a named driver.

## Falsifier

All of these come from the greenfield setup eval (measures-for-the-objective: greenfield fixture, M-C2, M-I5). Run it on an empty repo with a pitch: setup, then the walking skeleton with `/deliver`, then fine-tune.
- **Planned tree too speculative:** the first fine-tune rewrites more than 50% of the planned cells instead of dropping the marker (read as M-I5 drift items plus changed rows). Cut greenfield down to style + boundaries + gates and leave T8 placement off.
- **Agents search planned paths:** more exploration steps than the no-baseline arm on the skeleton task (cost measure). The `(planned)` meaning isn't landing.
- **Questions repeat:** M-C2 is above 0 on a no-op fine-tune right after setup.
- **Checks don't go mechanical:** a planned gate row is still `judgment` after the skeleton merges (read from the gates table plus `git log`). The report line isn't enough.
