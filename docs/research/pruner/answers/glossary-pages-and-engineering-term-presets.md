# Glossary pages and engineering term presets
Status: proposed answer, not decided.

## Answer

**1. Admission rule for an engineering term row.** All three must hold, on top of the four admission tests:
- the term has ≥2 live definitions in the literature or in common use;
- the team's pick changes a flow decision: commit type, review verdict, test lane, debt record or merge tier;
- the row states the pick and what it implies (≤25 words). It does not restate the textbook.

Terms that models know and teams don't dispute stay in the skill's library and are offered through "Other". They are never preset rows.

**2. Pages.** Two glossary pages, one row format. Topic-owned terms sit on the page of the topic that owns them.

| Page | Holds | Loaded at | Budget |
|---|---|---|---|
| `GLOSSARY.md` (or the detected path) | Domain terms from discovery | refine, plan, implement | 5–10 seeded, ≤30 per context |
| `docs/architecture/terms.md` | Engineering terms used by change classification or by more than one page | plan, review, deliver | ≤20 rows, ≤1k tokens |
| `## Terms` table on a topic page (`testing.md`, principles, ops contract, secure-coding) | Terms only that topic's rules use | with that page | ≤6 rows |

- Row format everywhere: `Term | Definition | Aliases | Avoid / not | Source`.
- Anchors come from the term (`terms.md#refactoring`). They are the stable IDs that review checks cite.
- `terms.md` holds one link line per topic `## Terms` table. It never copies their rows.
- The library's misuse and "prevents" columns stay in `references/glossary-presets.md` and are only shown in the question round.

**3. Core preset: 11 rows, every project.**

| Page | Rows |
|---|---|
| `terms.md` (7) | Refactoring (tests and their assertions unchanged) · Tidying · Observable behaviour · Breaking change · Legacy code (= untested) · Technical debt (interest + where paid; not DV-n) · Boundary (B-x ownership unit; not seam, layer, trust boundary) |
| `testing.md` `## Terms` (4) | Unit test (unit of behaviour, no out-of-process dependency) · Integration test · Test double (5 kinds) · Managed / unmanaged dependency |

Tidying is written only if the tidying rule ships ("Testing and principles presets"). If it doesn't ship, the row is dropped and the core is 10.

**4. Packs, each switched on by detection. Each pack is one bulk-confirm line in the glossary round.**

| Pack | Rows | On when (detect) | Page |
|---|---|---|---|
| Legacy | characterization test, seam, strangler fig | `legacy` tag, or a boundary with no tests (G5.7) | `terms.md` |
| DDD | ubiquitous language, bounded context, aggregate, entity, value object, domain event | style = DDD (T4c) | `terms.md` |
| Delivery | continuous integration, continuous delivery/deployment, deployment pipeline, feature toggle | ops tier = deployed | `terms.md` |
| Ops | SLI/SLO, error budget, postmortem | ops tier = deployed and an SLO link exists | ops contract page |
| Design | code smell, YAGNI, DRY, wrong abstraction, deep module, information hiding, SRP, design pattern | principles page (T36–T40) written | principles page |
| Testing extra | flaky test | retry config, quarantine list or known-failures doc found | `testing.md` |
| Flow | spike, tracer bullet | a spike flow is picked from the pool | `terms.md` |
| Security | research-security §8 rows, only those whose surface is detected (≤6); "trust boundary", never bare "boundary" | T19a applies | secure-coding page |

Dropped from the library: DORA metrics (the baseline only links them) and toil (no flow decision uses it). Both stay reachable through "Other".

**5. When a domain glossary is proposed.** Discovery counts ambiguous terms. A term counts when it has ≥3 occurrences in identifiers, ticket titles or docs, and one of these holds:
- (a) one concept has ≥2 names (`Client`/`Customer`);
- (b) one name has different fields or invariants in ≥2 boundaries;
- (c) a ticket or AC noun has no matching identifier.

| Found | Proposed (option 1) |
|---|---|
| A glossary exists (any format, any path) | Link it and keep its format (mattpocock `**Term**: … _Avoid_:` included). Add only the routing row. Never create a parallel file |
| DDD style, or ≥3 ambiguous terms | Seed `GLOSSARY.md` with those terms. Found synonyms go under Avoid, and the user picks the canonical word |
| 1–2 ambiguous terms | One row on the affected boundary page, no glossary page |
| 0 | None. The "new frequent term" drift signal can raise it later |

T9 tier: **conditional**, set by this table. It replaces both "opt-in" and "≥5".

**6. Overrides.**
- **Replace the row.** `Source` reads `team, overrides <preset source>`. The preset text is not kept.
- **Keep the freed concept.** If the override takes a word away from its literature meaning, the literature concept gets its own row (e.g. "untested code").
- **ADR only when a gate moves.** Examples: "refactor may update snapshots", "unit tests may use the in-memory DB".
- **Precedence:** boundary page "Differs from defaults" > topic `## Terms` > `terms.md` > library.
- **Saved answers:** `glossary.packs`, `glossary.overrides`, `glossary.dropped`, `glossary.muted`. Fine-tune never proposes an overridden or dropped row again. It raises one only through drift signal 6.
- **Standards doc already defines it** (e.g. Repo A testing doc): the row's Source links that doc, and the definition is not restated.

**7. Fine-tune term drift.**
- **Scan window:** commits and PRs since the last fine-tune run (the same `git log` range as the `Structural-delta:` scan), capped at 200 commits / 50 PRs.
- **New usage only.** Existing names are as-is (natural grain) and are not flagged.
- **Each hit becomes a drift row:** doc says / usage shows / proposed fix. "No change" is a valid outcome.
- **Muting:** if a signal is dismissed twice for the same term, it goes to `glossary.muted`.

| # | Signal | Threshold | Fix proposed |
|---|---|---|---|
| 1 | `avoid:` word in new identifiers, PR titles, new baseline lines or AC | ≥3 hits, or any in a PR title | Rename sub-task · make it an alias · override |
| 2 | One term, two meanings (fields or invariants differ across boundaries, or two definitions in docs) | any | Qualify per context (`GLOSSARY-MAP.md`) or split the term |
| 3 | New frequent noun not in the glossary | ≥3 ticket or PR titles | New row (the §5 shape) |
| 4 | Glossary or term row never used | 0 hits in code and no reviewer citation over 2 runs | Drop (admission test 2) |
| 5 | Mislabelled change type: `refactor:` or tidy commits whose diff edits assertions, snapshots, schemas or migrations | ≥2 in the window | Point to the "change type honest" check, or raise it a rung (C-44) |
| 6 | Override contradicted by the team's own usage | ≥3 uses with the preset meaning | Ask: update the override or fix the usage |

Moved to their owners, not scanned here:
- "mock" used for any double, and unit tests that hit a DB → testing / quality-gates lane drift.
- Debt items with no interest → DV-n drift.
- The per-PR honesty check → "Structural-fit review contract".

## Why

- **The pick, not the definition, is what a model can't infer.** Gloaguen: context files help for "non-standard coding practices" and should carry only what the codebase doesn't already show (https://arxiv.org/html/2602.11988; research-noise §1). Fowler counts "24 different definitions of unit test" and says the team decides what a unit is (https://martinfowler.com/bliki/UnitTest.html). Conventional Commits does not define `refactor` at all; it only lists it from the Angular convention (https://www.conventionalcommits.org/en/v1.0.0/). So which meaning a team uses can't be read from code or from the spec.
- **Mixing refactoring with behaviour changes is where defects come from.** After refactorings, the bug-fix rate rises, traced to refactorings applied together with behaviour edits (Kim et al. ICSE 2011, https://web.cs.ucla.edu/~miryung/Publications/icse11-refactoringbug.pdf). Floss refactorings are more bug-prone (https://arxiv.org/abs/2505.08005). That makes Refactoring, Tidying, Observable behaviour and Breaking change core: they serve integrity and review cost on every project.
- **Test terms on `testing.md`** keep one owner per fact (research-testing-principles §2.2 already defines the double kinds and the classicist unit). They also keep one lane vocabulary next to the quality-gates rows (topic-groups §1), and load where the lane and double decisions are made (implement, check). `terms.md` stays off the implement path (C-24 ≤2k).
- **Seam and characterization test are moved out of core.** Their textbook meaning (Feathers) is not disputed, so they fail C-1 except on untested code. That is exactly when the Legacy pack turns on.
- **Two glossary pages.** mattpocock `GLOSSARY-FORMAT.md` bans general programming terms from `GLOSSARY.md` (research-glossary §1.2). Repo B keeps its glossary at its own path (research-inner §Docs structure). The two pages also have different owners and loading profiles (research-glossary §4.2, G-2).
- **The ≥3 threshold** sits between T9 ("DDD or non-obvious only", too narrow now that decisions.md says the skill proposes a glossary) and G-3's ≥5 (a guess). With 1–2 terms, a boundary-page row costs less than a new page (admission test 3). The core-topics answer already triggers T9 on "≥2 meanings of one term". This keeps that trigger and adds where the terms go.
- **Drift on new usage only** follows decisions.md natural grain: the as-is is recorded, not flagged. The window and caps keep fine-tune cheap (cost after the change). Muting answers G-6's critic (noise).
- **Charter:**
  - Output: the baseline (pages), `/deliver` (plan classifies the change, review cites anchors, deliver sets the PR type) and the feedback loop (drift).
  - Cost: lowers review and re-fix cost.
  - Constraints: keeps integrity (one boundary meaning) and collaboration (one vocabulary for humans and agents).

## Open conflicts settled

1. **G-1 (admit contested textbook terms) vs C-1 (non-inferable only).** C-1 is the test, and G-1 is narrowed to pass it. A row is admitted only if the definition is contested *and* the pick drives a flow decision, and the row carries the pick, not the textbook. The contest makes the team's choice non-inferable. Restated textbook text still fails C-1.
2. **T9 opt-in vs G-3 "≥5 ambiguous" vs core-topics "≥2 meanings".** Conditional, with the §5 table: link existing, seed at DDD or ≥3, a boundary row for 1–2.
3. **Test terms: `terms.md` (research-glossary §3.1) vs `testing.md`.** `testing.md` owns them. `terms.md` links them.
4. **Mislabelled commits: drift here or review check.** Per PR → review check. The trend over the window (signal 5) → here.

## Assumed from blockers

- **Core and conditional topics per project type:** type tags, the ops tier per boundary, and T9 conditional in round 4 (answers/core-and-conditional-topics-per-project-type.md).
- **Evidence gate for presets:** the four tests stand. Term rows are not rule-type lines, so they carry no `Why:` tag; `Source` plays that role. Rows never cited over 2 runs are offered for deletion.
- **File layout, frontmatter and stable IDs:** `summary` + `read_when` frontmatter. Term anchors (`#slug`) are the IDs; there are no T-n numbers.
- **Adopting existing docs:** an existing glossary or standards doc is linked in its own format, never converted or duplicated (C-31).

## Disagrees with decisions.md

None. Two notes:
- decisions.md names "seam" and "design pattern" as examples of preset engineering terms. They stay in the preset library but in packs (Legacy, Design), not in the core.
- The ledger should follow: G-1 becomes core 11 split across two pages, G-3 changes to ≥3 plus the boundary-row case, and research-glossary §3.1/§7 needs updating.

## Needs the user

1. Test terms owner: **`testing.md` `## Terms`** (pick), or `terms.md`?
2. Core: **11 rows; seam and characterization test in the Legacy pack** (pick), or research's 12?
3. Domain glossary threshold: **≥3 ambiguous terms, boundary row for 1–2** (pick), ≥5, or any?
4. Keep **"Boundary" as the skill's word, with B-x** (pick), or switch to "module" (codebase-design)?
5. Drift scan: **new usage since the last run only** (pick), or the whole repo?

## Falsifier

- **Eval (G-1 hook):** run the same refactor and feature diffs through plan and review, with and without `terms.md`. Equal change-type classification, mislabel detection and false positives → `terms.md` drops to opt-in. Measures: Integrity (verdict precision) and Cost (doc tokens).
- **Test terms:** if implement-step evals show agents loading `terms.md` anyway to name doubles or lanes, the split costs tokens → merge. Measure: Cost (doc tokens per task).
- **Domain glossary:** seeded terms show no convergence of new identifiers over 2 fine-tunes (signal 1 hits don't fall) → the threshold or the page doesn't pay. Measure: Integrity (drift items per fine-tune).
- **Drift:** more than half of the drift rows are dismissed over 2 runs → cut those signals. Packs bulk-accepted >90% unread → fold them into the core confirm. Measure: Collaboration (confirmed vs bulk-accepted).
