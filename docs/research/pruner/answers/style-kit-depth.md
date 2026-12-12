# Style-kit depth

Status: proposed answer, not decided.

## Answer

Ship one **card** per style in `references/style-kits.md`: the seeds the skill turns into project lines, no definitions. Outer research fetches only what a card can't know. The prototype below checks the card depth against a full depth and a name-only control.

**Card shape** (one field per line, ≤12 lines per style, no prose):

| Field | Holds | Feeds | Why it ships |
|---|---|---|---|
| Source | one primary URL | evidence gate | cited preset |
| Activation | exact style sentence ("This project uses Clean Architecture.") | T4 style line, AGENTS.md block | exact wording matters; language skills match the phrase if installed (no dependency) |
| Detect | evidence signals for and against (refs, interfaces owned by core, composition root, deployables) | inner research, T4 candidates | propose from references, not folder names |
| Rings | ring names in dependency order, names only | boundaries table `Ring/layer` column | needed to map units to rings |
| Rule | the dependency rule, one line, source → allowed target | T6 matrix | fixed wording keeps runs consistent |
| Invariant seeds | 2–4 absence rules, each with "Prevents" | AD-n proposals | ID-able, checkable by review |
| Placement seeds | artefact names only (use case, port, adapter, endpoint…) | T8 rows, mapped to real paths | rows only; paths come from the repo |
| Ask points | what the style leaves open (strict vs relaxed layering, rich vs anemic, port with one adapter) | question-round alternatives | the choices the user must make |
| Deviation seed | the typical break (application → persistence) | DV-n proposals | the most common drift |
| Tests | one row: shape, unit =, doubles at, medium, few large | T24 matrix | see "Test row owner" below |
| Review seeds | 2–3 checks, each tied to an invariant seed | T28 structural-fit checks | reviewer cites AD-n |
| Fits / watch | one line | Greenfield path recommendation | only greenfield needs it |

Not shipped: term definitions, style explanations, rationale paragraphs, diagrams, examples in code, framework idioms, links to language skills. Terms come from rings and placement names; the glossary ticket owns definitions.

**Write rule:** no card line reaches the project verbatim. Every seed is mapped to real paths and names and confirmed by the user (C-5), or dropped. Seeds the repo contradicts become a choice: change the rule, or record a DV-n.

**Kit set:** the 9 in research-topics §6: layered, clean/onion, hexagonal, vertical slice (base); modular monolith, microservices (deployment unit); DDD, event-driven (modifiers); MVVM/MVC (UI boundary only). The four axes of research-topics §6 stay; combining kits = one style sentence + merged seeds, duplicates dropped.

**File:** one `references/style-kits.md`, ToC at the top, one `###` per kit (~9 × 12 ≈ 110 lines, ~1.5k tokens). Not one file per style (research-topics §9 seed 5): a usual combo loads 2–3 kits anyway.

**Outer research fetches only:**
1. Stack idioms for the chosen style: framework folder conventions, the arch-test tool that exists for the stack (to link as "Checked by", never install).
2. A style with no card (web-queue-worker, pipes-and-filters, plugin, CQRS…): outer research fills the same card shape with a cited source; the user confirms; nothing is saved into the skill.
3. Nothing a card already holds.

**Prototype (the ticket's "one kit at two depths"):** Clean Architecture + DDD modifier on Repo A, three arms, 3 runs each:

| Arm | Kit content |
|---|---|
| D0 name only | Activation + Detect lines only; model fills the rest from its own knowledge |
| D1 card | the card above (~12 lines) |
| D2 full | research-topics §6 + research-web §8.3 + research-testing-principles §2.6 row + term definitions (~35 lines) |

Read per arm: rows accepted unedited vs edited vs rejected (T4, T6, T8, T24, T28); generated lines in rules/placement/testing pages; lines that restate textbook content (C-1 check); reader-test misplacements (C-5 falsifier); structural-fit verdict precision on 10 labelled diffs; run-to-run variance of the AD-n set.

**Decision rule:** pick D1 unless D2 cuts edits/rejects by ≥20% or reader-test misses by ≥2 of 10 without adding restated lines. Drop to D0 (review-notes "mapping only") if D0 matches D1 within noise on all reads.

## Why

- **decisions.md §What the skill writes:** "the style knowledge lives in the meta-skill"; no copying from or dependency on language skills. So zero kit (full delegation, research-inner §4–5, research-topics §8) is ruled out; review-notes §7 "Drop: mapping only" can only shrink the kit, not remove it.
- **Tailor, don't tutor** (research-web §8.3, §8.6): a compact card of constraints, rule, invariants, test focus and review checks; only tailored constraints reach the project. Gloaguen (https://arxiv.org/html/2602.11988, research-web §1): generated files that restate inferable content cost +20–23% for no gain. Textbook style text in a project page is exactly that, so the kit must not carry text that could leak.
- **The model already knows the styles.** Anthropic's skill guidance: "Only add context Claude doesn't already have" and match specificity to fragility; low freedom "when consistency is critical" (https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices). Definitions are known; what isn't stable without a card is the *same* seed set across runs, which evals and review IDs need. Hence seeds with fixed wording, no definitions.
- **Skill-side tokens are not the cost.** Reference files cost nothing until read (same Anthropic page, "Runtime environment"); ~1.5k tokens on demand is noise. The cost is output bloat and kit upkeep, both of which grow with depth. Files >100 lines get a ToC (same page).
- **Constraints, not labels** (C-5; README finding 4): Azure defines a style as "constraints on the design… the set of elements… and the allowed relationships" and says "Sometimes it's better to relax a constraint than to chase architectural purity" (https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/). That gives Rule, Invariant seeds and Ask points (relax = DV-n or rule change, natural-grain preset in decisions.md).
- **Every field has a consumer:** research-topics T4 (detect, activation), T5 (rings), T6 and §10 T6 preset ("style kit rules in project terms"), T8 ("derived from style kit"), T24 ("from the style kit's test focus"), T28 ("add style kit review checks"), greenfield lines in T6/T8/T24/T28. Fields with no consumer were cut: Terms (glossary owns them; research-glossary §6 precedence "project page > style kit" holds with names only).
- **Activation phrase:** research-inner §4–5, the language packs' guards match "Clean Architecture", "DDD"/"Domain-Driven Design". Writing the exact phrase costs one line and helps any installed skill, without depending on one.

Charter: output = baseline (T4/T6/T8/T24/T28 pages) and `/deliver` review via review seeds. Cost = before the change (fewer edits per question round, placement known) and during review (AD-n citable). Constraints = integrity (seeds become checkable AD-n), collaboration (every seed confirmed, nothing bulk-written). Holds across languages: cards name no language; stack idioms come from outer research.

## Open conflicts settled

- **Full kits (research-topics §6) vs card (research-web §8.3) vs drop (review-notes §2, §7; followers notes-2):** card. Full adds terms and prose the model knows and that leaks into output; drop breaks decisions.md and loses run-to-run consistency. The prototype's D0 arm tests the drop position directly.
- **Language skills own style rules (research-inner §5, topics §8) vs decisions.md:** decisions.md wins; the kit keeps only the activation phrase as a courtesy, no hand-off.
- **Test focus in two places (topics §6 "Test focus" vs testing-principles §2.6 table):** one owner. The card's Tests row (the §2.6 columns) owns it; testing-principles keeps style-neutral content and points to the card. The kit is already loaded when T24 is asked.
- **One file (README §Skill packaging) vs one file per style (topics §9):** one file with ToC.
- **DDD "anemic preferred" (topics §6, from the existing packs):** dropped as a preset source; rich vs anemic becomes an Ask point, preset = what the code shows.

## Assumed from blockers

None (Blocked by: none).

## Disagrees with decisions.md

None.

## Needs the user

1. Card depth now, prototype later, or run the prototype before writing any kit? Pick: card now; the D0/D1/D2 prototype runs with the first Repo A prototype (review-notes-2 item 7).
2. Test row lives in the card, testing-principles points to it? Pick: yes.
3. Keep all 9 kits, or ship only base + DDD + modular monolith and leave microservices, event-driven, MVVM/MVC to outer research? Pick: keep 9; each is ≤12 lines.
4. Kit wording ever written verbatim (e.g. greenfield with no paths)? Pick: no; greenfield maps seeds to the picked `(planned)` tree.

## Falsifier

- D0 matches D1 within run noise on accepted rows, reader test and verdict precision → the cards add nothing; cut to Activation + Detect + Ask points (review-notes was right). Measure: prototype evals, "sections confirmed vs bulk-accepted" (README §How we know it works).
- D2 beats D1 by the decision-rule margin → ship the full depth. Measure: same.
- Reader test misplaces code as often with the generated style page as with the style name only (C-5) → mapping, not depth, is the problem. Measure: reader test, structural-fit precision on labelled diffs.
- Fine-tune finds kit-seeded AD-n never cited in reviews or tests (T6 fine-tune "deletion candidate") more often than user-written ones → seeds are noise. Measure: fine-tune drift table, review verdicts.
