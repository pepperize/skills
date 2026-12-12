# Core and conditional topics per project type
Status: proposed answer, not decided.

## Answer

**1. Types are tags, not one pick.** The inner research tags the repo with every type it finds, with file evidence: `svc`, `lib`, `cli`, `fe`, `mob`, `fw`, `iac`, `data`, `mono`, `legacy`, `reg`. It also reads two facts per boundary: the **ops tier** and the **team tier**. A monorepo is `mono` plus a tag per package, and the tiers are set per boundary (package).

**2. Core set: every type, always asked.** This is the 25-topic Pareto set (research-cost §4, CC-1) plus the as-is/direction topic (decisions.md natural grain):
T1 purpose + non-goals · T4 style line · T5 boundaries Owns/Does NOT own · G2.2 as-is + direction per boundary (greenfield: direction only) · T8 placement · T6 AD-n · T23 DV-n · T25 ADRs · G5.1 gates table · G5.4 gating line · G10.1 per-flow commands · G10.2 guardrails · T24 matrix row · T28 checklist · G6.1 recipe · G6.2 delta line · G7.2 AC → check · G7.3 DoD rows · G7.7 sizing · G8.1 flow pool · G8.4 hand-off · T26 routing · T27 block · G0.5 admission gate · G0.7 budgets · G0.8 freeze and drift. G0.5, G0.7 and G0.8 are skill mechanics: they are written, not asked.

**3. Conditional rows.** Each row turns on only from a detected trigger, and its content comes from detection. Each one is one bulk-confirm line in the round named.

| Topic | On when (detect) | Types usually | Round |
|---|---|---|---|
| T19a secure-coding defaults, ≤6 rows, one per detected surface | HTTP/GraphQL/gRPC host, webhook, consumer, DB driver/ORM | svc, fe (BFF), data | 6 |
| T19a reduced set (deserialization, path, regex, subprocess) | those calls found, no edge | lib, cli | 6 |
| T19b trust-boundary table + threat-model link | >1 trust zone or existing threat model | svc, reg | 6 |
| G3.1 N/N-1 compatibility AD-n class | migrations folder, message schemas/consumers, or a mobile client of own API | svc, mob, data | 6 |
| T18 never-log + correlation id (as AD-n rows) | logger config in a deployed boundary | svc, data | 6 |
| G2.1 generated/vendored map | codegen config, `vendor/`, generated headers | mono, lib, svc | 5 |
| G4.2 release and compatibility policy | publish config (package manifest, release workflow), public API | lib, cli, mob | 9 |
| G4.1 data lifecycle/privacy, G4.3 compliance scope | PII fields, PCI/GDPR/HIPAA terms; `reg` tag | reg | 6 |
| T9–T11 glossary, contexts, model | DDD folders/terms, ≥2 meanings of one term | ddd | 4 |
| T13–T16 runtime, data, integrations, contracts | per detected surface (queues, stores, external SDKs, OpenAPI/proto/CLI parser) | svc, data, cli | 6 |
| G2.3 per-package pages, affected-only commands | workspace manifest (pnpm/Nx/Cargo/Go work/.sln with many) | mono | 4, 8 |
| G5.6 parallel-work hazards · G5.7 no-tests fallback | fixed-name test DB/ports · no test project | any | 8 |
| G4.6 accessibility · T22 i18n | UI framework · resource files | fe, mob | 9 |
| T29 ownership | CODEOWNERS or catalog with ≥2 teams (decided) | multi-team | 4 |

Everything else (T2, T3, T7, T36–T40 extras, T24a–f, T17, T21, G4.4–G4.9, G0.6–G0.12, the G9 extras, labels) starts at `depth: off` in the fog list, so fine-tune can raise it. The one exception is T3 constraints: they are pinned from the manifest and confirmed in bulk in round 2.

**4. Ops tier per boundary** (research-ops §8, C-62) gates all of G9 and the O-rows:

| Tier | Types | Writes at setup |
|---|---|---|
| none | internal tool, prototype, lib without a publish step | nothing (G9 `off`) |
| release | lib, cli, desktop | one line on the release page: semver/deprecation, rollback = yank + patch |
| release + server | mob | staged-rollout and halt rule, min version + forced upgrade, N/N-k API rule (C-72); no SLO rows |
| release + fleet | fw | OTA rings, A/B fallback, "never brick"; no SLO rows |
| deployed | svc, fe, data, iac | ≤20-line contract: owner link, rollback path, flag rule, SLO link or "none" (never invented) |

**5. Team tier** (research-sociotech §6, S-11):
- **Solo:** one human author in 12 months, agents excluded. Skip T29 entirely.
- **One team:** one owner line in `index.md`.
- **Multi-team / enterprise:** owner column; T29 is asked.
- The D1–D6 report is not in v1 (decided).

**6. Guardrail rows: what counts as "Checked by"** (sdlc gap 9, C-3):
- Each G10.2 row names its existing checker. A matching **path** deny rule (e.g. `Read(...)`/`Edit(...)` in `.claude/settings.json` or the harness equivalent) makes the row `mechanical`.
- A **command** deny rule, or no rule at all, leaves the row `judgment`.
- Setup never writes deny rules (markdown only). A missing rule for a no-touch path becomes one fog line.

**7. First run = Pareto, not the full tiered set:**
- Setup asks the core set plus the detected conditional rows. Everything else goes to `depth: off` in the fog list.
- The first question offers "full tiered setup" as the alternative.
- Fine-tune brings deferred topics back in when a cost signal fires ("Cost signals and Pareto core").

**8. Merged rounds (10 in total, ≤4 questions per call, B = one bulk-confirm screen):**

| # | Topics merged | B |
|---|---|---|
| 1 | T0 doc home, adopt, owned pages/blocks, T25 ADR folder | B |
| 2 | T1 + T3 pins (+ T2 only for svc/reg if asked) | T3 |
| 3 | T4 style, deploy unit, DDD modifier | never |
| 4 | T5 boundaries + as-is/direction + G2.3 + T29 / owner line + T9–T11 if ddd | – |
| 5 | T8 placement + T7 build units + G2.1 + G10.2 guardrails (one path list) | B |
| 6 | T6 AD-n + G3.1 + T19a/b + T18 + detected T13–T16, G4.1/G4.3 rows + T23 DV-n | B for detected rows |
| 7 | Principles: T38 logic shape + T39 errors asked; T36/T37/T40 bulk preset or "kept" from a standards doc | B part |
| 8 | G5.1 + G5.4 + G10.1 commands + T24 row + G5.6/G5.7 | B (repo-answered) |
| 9 | T28 + G6.1/G6.2 + G7.2/G7.3/G7.7 + ops tier rows + G4.2/G4.6 | B for tier detection |
| 10 | G8.1 flows + G8.4 + T26 routing + T27 block | B for block location |

## Why

- **Tagging over a single type:**
  - The catalog is service-shaped (research-gaps §2). Monorepos mix types (research-gaps §2 "Monorepo"; C-62 critic "tier detection may misfire on monorepos"). Tiers per boundary answer that critic.
  - Serves the baseline. It lowers read and docs cost before the change: a library gets no runtime pages (C-13).
- **Pareto core:**
  - The 25 carry the read/place/review/loop savings (research-cost §3–§4). The rest have no measured agent value (quality goals: C-11 demoted; ATAM: G0.12 opt-in).
  - Gloaguen: extra content raises cost; overviews don't cut steps (C-1). It also meets the 8–10 round budget (decisions.md §How the skill runs) instead of the 15–20 in topic-groups §4.
- **As-is/direction is core:** decisions.md natural grain. G2.2 moves from cond to core and adds no round, because it rides on round 4.
- **T19a core-when-edge-or-datastore:**
  - CWE Top 25 #1, #2 and #4 are all edge/data holes, and the AI-code studies show the gap (research-security §1, §3; SEC-1).
  - Rows exist only per detected surface, each naming a project path, so library repos stay clean (C-13). The deletion test kills vague rows.
- **N/N-1 class:**
  - Rolling deploys and old mobile clients break silently (research-sdlc §3 gap 8).
  - Expand/migrate/contract is the standard shape for schemas and for remote APIs whose clients can't all update at once. For external clients, migrate is the longest phase (Fowler, https://martinfowler.com/bliki/ParallelChange.html).
  - It is an AD-n class, not a topic, so it reuses the rules round.
- **Deny-rule checker:**
  - Anthropic: must-hold rules belong in deny rules or hooks (research-web; C-3 critic).
  - Claude Code checks deny first, and an allow rule can't carve an exception out of a deny rule. Bash rules match only the command text Claude writes and are "not a security boundary" (https://code.claude.com/docs/en/permissions). So path rules count as mechanical and command rules don't.
  - Linking an existing settings file keeps the markdown-only rule.
- **Ops tiers:**
  - research-ops §8 and C-62/C-72: app stores and OTA have no binary rollback. Play halts keep users on the version; Apple phases over 7 days (research-ops §8 URLs).
  - So SLO rows would be noise there, and release rows carry the escape cost.
- **Team tier:** research-sociotech §6 and S-11. Solo skips T29, which saves a round and docs carry.
- **Round merges:** each merged row shares one input (the same path list, the same AD-n list, the same repo-answered commands). That follows topic-groups §4's "one B screen per group" fix for C-30.

## Open conflicts settled

- **T19a core vs conditional with a stronger preset (research-security §13 Q1):**
  - **Pick: core when an edge or datastore is detected, rows gated per surface.**
  - A "conditional, networked" trigger covers nearly every service, so it is nominal. The real risk is vague content, which per-surface rows fix.
  - A stronger preset without a trigger would hit library repos.
  - Falsifier: SEC-1 eval (§12). Fixtures with the rows show no lower insecure rate than fixtures without.
- **Principles: README "core" vs C-9 "preset" vs Pareto (excluded):**
  - **Pick: asked in one round (T38, T39), others bulk preset.**
  - decisions.md says principles are "asked per project with a preset", and T38 settles the most argued review topic.
  - They are not written as core pages: `principles.md` at one-liner depth unless the user confirms more.
- **T29 opt-in (topic-groups) vs cond (sociotech):** cond, per decisions.md.
- **Post-mortem: flows (opt-in) vs ops (preset for deployed):** feedback line is preset for all (decided); the flow follows research-ops, as topic-groups §6 does.

## Assumed from blockers

None; the ticket is unblocked. Downstream tickets take these tiers as input: Depth dial and docs budgets, Question-round mechanics, Operational contract per boundary, and Cost signals and Pareto core.

## Disagrees with decisions.md

None. One note: the README topic tiers list "principles" and "maintenance" as core. This answer keeps principles asked but at preset depth, and treats maintenance (T35, G0.8) as skill mechanics, not a question. Both are consistent with decisions.md.

## Needs the user

1. **First run: Pareto core + detected conditionals (pick), or the full tiered set by default?** "Full" stays as option 2 on the first question.
2. **T19a: core when edge or datastore (pick), or conditional with a stronger preset?**
3. **Principles: asked in one round with T38/T39 open (pick), or all bulk preset?**
4. **Command-pattern deny rules: judgment (pick, per vendor docs), or mechanical?**

## Falsifier

- **Library/CLI fixtures receive runtime, ops or T19a edge rows** → C-13 and C-62 are wrong. Read in evals.
- **Fine-tune adds most deferred topics within two runs** → CC-1 is wrong: switch the default to the full set. Read from the fine-tune report.
- **Median setup takes more than ~10 rounds** with these merges → C-30 is wrong: merge further. Read from the saved answers file.
- **T19a fixtures show no drop in insecure-code rate** → demote T19a to conditional (SEC-1). Read in the §12 eval.
- **No-touch edits are as frequent with deny-linked guardrails as without** → C-3 is wrong. Read in the guardrail eval.
- **N/N-1 rows are never cited in reviews of migration/schema diffs** → G3.1 goes to `depth: off`. Read from verdict records.
