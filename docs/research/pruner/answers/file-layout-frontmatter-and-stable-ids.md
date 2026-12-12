# File layout, frontmatter and stable IDs
Status: proposed answer, not decided.

## Answer

**1. File set.** Flat doc home (default `docs/architecture/`). A non-core file exists only when its topic's depth is `page`; otherwise it is a catalog line or a pointer. No page is ever over its budget: over budget → split, cut or move to a topic brief (no "cap 120").

| File | Holds | Budget | Written |
|---|---|---|---|
| `AGENTS.md` block `agents` | pointer, commands, routing rows | ≤13 lines | core (shape: AGENTS.md block ticket) |
| `ARCHITECTURE.md` (root) | per-role summary | ≤40 | core |
| `<home>/index.md` | primer, one diagram, boundaries table (ID, Where, Status, Owner, Ops tier, Details), fog footer | ≤80 | core |
| `<home>/catalog.md` | one line per page from frontmatter; precedence footer | ≤40 | core, skill-owned, rebuilt |
| `<home>/rules.md` | dependency matrix, global AD-n (≤10), `#deviations` DV-n (≤8; past 8 → `debt.md` ≤60) | ≤60 | core |
| `<home>/structure.md` | placement table, build units, protected paths, generated map | ≤60 | core |
| `<home>/quality-gates.md` | commands, gates, lanes | ≤40 | core |
| `<home>/review.md` | ≤8 checks + recipe | ≤30 | core |
| `<home>/boundaries/<slug>.md` | boundary page (split rule §5) | ≤80 | per rule |
| `<home>/topics/<slug>.md` | topic brief | ≤40 | big topics only |
| `principles.md`, `testing.md`, `workflow-agreements.md`, `cross-cutting.md`, `operations.md`, `quality.md`, `flows.md` | their topic | 80, 80, 80, 30, 40, 40, 25 | only at depth `page` and no owner doc (else catalog line to the owner) |
| `docs/adr/NNNN-kebab-title.md` + `docs/adr/README.md` | ADRs + index (`No · Title · Status · Supersedes`) | ≤60 each; 1 line/ADR | first ADR creates the folder |
| `GLOSSARY.md` (or detected) | terms | 1 line/term | conditional |
| `<home>/review-log.md`, `<home>/.pruner.yml` | verdict log; saved answers, depth per topic, ID counters | – | never loaded, no frontmatter |

Every section a flow profile loads by anchor is ≤25 lines.

**2. Frontmatter.** Five keys, fixed order, YAML, nothing else. Applies to every page in the home, `ARCHITECTURE.md` and owner docs the skill writes. Not on ADRs, `catalog.md` (frontmatter `summary` only), `review-log.md`, `.pruner.yml`.

| Key | Tier | Value | Rule |
|---|---|---|---|
| `summary` | core | one line, ≤120 chars | what the page decides; no "This page…" |
| `read_when` | core | one line | task trigger: "changing X, adding Y, a Z check fails" |
| `applies_to` | preset | list of repo-relative globs (`**` allowed) | omitted = whole repo; copyable into `.claude/rules` `paths`, Cursor `globs`, Kiro `fileMatchPattern` |
| `boundary` | preset | `B-<slug>` or `all` | `all` on topic pages |
| `verified_against` | preset | short commit SHA | set only when setup or fine-tune confirms the page; drift = `git log <sha>.. -- <applies_to>` |

Dropped: `status` (boundary lifecycle is the `Status` column of the boundaries table, because table-only boundaries need it too; pages are human-confirmed, so no page draft state), `depth` (only `page` topics have a file, so it lives in `.pruner.yml`), `owner` and ops tier (table columns, one fact one owner), `do_not_edit` (protected paths are a list in `structure.md`; ownership per Owned pages answer), `id`/`title` (file name and H1). Below the frontmatter: `# Title`, then `For: <roles> · Up: [<parent>](<path>)`.

**3. IDs.**

| ID | Format | Home | Anchor / citation |
|---|---|---|---|
| Boundary | `B-<kebab-slug>`, slug = page file name | boundaries table | heading anchor `#b-<slug>` in `index.md`; cite `B-billing` |
| Invariant | `AD-<n>` | `rules.md`, boundary pages, topic briefs | cite `AD-12` (+ file when not `rules.md`) |
| Deviation | `DV-<n>` | `rules.md#deviations` / `debt.md` | cite `DV-3` |
| Principle | `P-<n>` | `principles.md` or routed standards doc | cite `P-6` |
| DoD / ops rows | `D-<n>`, `O-<n>` | owned by their tickets; same rules | – |
| ADR | `ADR-<NNNN>` (4 digits = file number) | `docs/adr/` | cite `ADR-0004` |

Rules: one counter per prefix per repo, highest-ever number kept in `.pruner.yml` so numbers are never reused; never renumbered; a retired ID is deleted from its page (git keeps history), not tombstoned. Rows are found by grep on the ID, not by per-row anchors (table rows get no portable anchor). A boundary rename keeps its ID; a split or merge retires the old ID and mints new ones, listed in `Structural-delta:`. IDs, keys, file names, anchors and template headings are always English.

**4. When a decision earns an ADR.** Write one when the change (a) adds, cuts, merges or moves a boundary, (b) adds, changes or retires an AD-n, or (c) is a one-way door outside those: style, persistence or messaging tech, a public contract, data ownership. Not for P-n, DV-n (their row carries the reason), tool picks or anything a revert undoes. Template: keep the repo's existing format; else MADR naming with four sections: Status · Context · Decision · Consequences. Superseded, never edited: only the Status line changes ("Superseded by ADR-0014").

**5. Boundary page split rule.** A boundary gets a page when both hold:
- it has ≥3 non-inferable lines, at least one a local AD-n or a found trap; and
- one of: it is in the hot-spot set (boundaries holding ~80% of the last 12 months' commits), it is its own deployable or entry point, or it owns state or an external integration.
Otherwise it is a table row. Fine-tune proposes merge-back when a page fails the rule or no routing row or review check cites it. Pages are never split into sub-pages; past 80 lines, split the boundary in the table or move one topic to a brief.

**6. Topic brief template (≤40 lines).** Research-noise §2 shape, with `depth:` removed and `boundary` added:
`frontmatter (summary, read_when, applies_to, boundary)` → `# Topic` + `For/Up` → 2 lines problem and scope + "Not in scope:" → one diagram ≤12 nodes + "Rules below win over the diagram." → `## Core specs` (AD-n for invariants, plain `WHEN … THEN …. Checked by: <test>` bullets otherwise) → `## NFRs` (only where not set elsewhere, measurable) → `## Traps` → `## Not here` (fact: link to owner). No alternatives (ADR), no tasks (tracker).

**7. Doc language.** Preset: the language most existing docs and README use; English when there are none. Asked once (round 1) only when the detected language isn't English. One language per page. Always English: frontmatter keys, IDs, file names, anchors, template section headings (profiles load by them), commands, code identifiers. Glossary terms use the spelling the code uses, with a local-language alias where the team speaks another one.

## Why

- **Output / cost:** serves the baseline and every flow profile; lowers exploration cost before and during a change (the catalog routes on `summary`/`read_when`, profiles load ≤25-line anchored sections) and fine-tune cost after it (`verified_against` + `applies_to` give drift with one `git log`). **Constraint:** IDs make review findings citable (integrity); fixed keys and English anchors keep resume across harnesses and people (collaboration).
- Frontmatter keys: C-20 (core `summary`/`read_when`, rest preset); research-frontier §Baseline lists `description`, `paths`, `owner`, `status`, `verified_against`, `enforced_by`: mapped to `summary`, `applies_to`, table Owner, table Status, kept, and the per-row "Checked by" column. Harnesses each read their own key: Claude Code rules read only `paths` and ignore other fields (https://code.claude.com/docs/en/memory); Cursor uses `description`/`globs`/`alwaysApply` (https://docs.grok.com/build/agents-window/rules, redirected from cursor.com); Kiro uses `inclusion`/`fileMatchPattern`/`description` (https://kiro.dev/docs/steering/). So our keys are tool-neutral and `applies_to` is a glob list any of them can copy; the skill installs none (decisions.md markdown only).
- `depth` out of frontmatter: research-noise §3.1 defines `off`/`pointer`/`one-liner`, which have no file; Entry file answer already renders one-liners from saved answers into `catalog.md`.
- Status, owner, ops tier as table columns: decisions.md §Socio-technical ("owner column in the boundaries table"); core-topics answer §4 sets ops tier per boundary including table-only ones; challenge.md §6 warns against state churn in human pages.
- Budgets: topic-groups §5 and Entry file answer (ARCHITECTURE ≤40, catalog ≤40); testing ≤80 per research-testing-principles §6; quality-gates ≤40 per Command contract answer; anchored ≤25-line sections per topic-groups §5 per-task budget (≤2k tokens). C-15 falsifier reads overruns, so no soft cap.
- IDs: C-21, One rule list answer (two namespaces, one counter per prefix, never reused); T5 uses slug IDs (`B-billing`), readable in citations; evidence-gate answer already cites `ADR-0004`.
- ADR rule: CC-7 one-way doors; Bezos 2015 letter, Type 1 vs Type 2 decisions (https://www.sec.gov/Archives/edgar/data/1018724/000119312516530910/d168744dex991.htm); decisions.md "ADR before code when a change alters a rule or boundary"; challenge.md §5 (ADR inflation). MADR naming `NNNN-title-with-dashes.md`, status "superseded by ADR-0123" (https://adr.github.io/madr/); Nygard's short form (https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions); C-10.
- Split rule: T5 criteria, C-17, research-cost §5.2 (Pareto hot spots, ≥3 lines and hot spot or trap).
- Language: research-gaps §3 "Non-English teams" (English keys and identifiers, mixed-language pages hurt search).
- Paper fill on one real repo (Repo A, 12 months, 3.6k commits): hot spots Frontend 5.9k file-changes, Client 3.8k, BLL 2.8k (Payment provider clients 442, GameScanner 215), Database 642, Backoffice 609; 15 `Games.*` engines ≤50 each. Result: ~9 table rows, 1 boundary page (Payments: local AD-n already written in its standards doc: throw on unknown outcome, `tx.Id` reference), GameScanner = pointer to its existing co-located README, Games engines = one row. Standards and testing docs exist under `docs/agents/` → `principles.md` and `testing.md` not created (catalog lines to the owners); root `GLOSSARY.md` adopted; `docs/adr/` is named in AGENTS.md but missing, so the first ADR creates it. Every page stayed under budget on paper; the file set held. Not yet filled with real lines: that is the prototype run.

## Open conflicts settled

- **`boundary` folded into `applies_to`?** No. Globs change on every move; the ID doesn't, and catalog order and review citations join on it. `all` on topic pages.
- **Key sets differ (frontier vs C-20 vs decisions "owner boundary"):** C-20 names, minus `status` and `depth`; owner is a table column.
- **Layout: research-topics §5 (flat `<boundary>.md`, index = catalog, `debt.md`) vs topic-groups §5 / README (`boundaries/`, DV-n in `rules.md`):** topic-groups wins, with `catalog.md` from the Entry file answer; `debt.md` only past 8 DV-n.
- **Two blocker answers place the catalog differently** (Owned pages: `catalog` marker block in `index.md`; Entry file: own `catalog.md`): `catalog.md`, the ticket that owns the question; no `catalog` block needed.
- **Budgets with "cap 120" vs hard 80:** hard 80. **testing.md ≤40 vs ≤80:** ≤80.
- **ADR format Nygard (T25) vs MADR (C-10, README):** MADR file naming and status wording, Nygard's four short sections; an existing format wins.
- **ADR trigger: one-way doors (CC-7) vs "alters a rule or boundary" (decisions.md):** both, as §4 (a)–(c).
- **`depth:` in frontmatter (noise §3.1) vs saved answers:** saved answers only.

## Assumed from blockers

- Entry file and page catalog home: root `ARCHITECTURE.md` ≤40; `catalog.md` skill-owned, built from frontmatter; precedence in its footer.
- Owned pages or marked blocks: baseline pages free to edit, no markers; markers only in foreign files; no `do_not_edit` key.
- One rule list or P-n beside AD-n: separate AD-n and P-n, one counter each, never reused; behaviour specs are plain bullets with a test, AD-n otherwise.

## Disagrees with decisions.md

- decisions.md "Each doc page gets frontmatter": ADRs, `review-log.md` and `.pruner.yml` get none; ADRs keep MADR's own optional `status`/`date` if the repo uses them. ADRs are loaded by citation, never routed, so routing keys there are dead weight.

## Needs the user

1. `verified_against` in page frontmatter (pick) or in `.pruner.yml` beside the manifest hashes?
2. ADRs exempt from pruner frontmatter (pick) or given `summary`/`read_when` like every page?
3. Hard page budgets with no cap (pick) or keep "≤80, cap 120"?
4. Boundary IDs as slugs `B-billing` (pick) or numbers `B-3`?

## Falsifier

- Agents pick the same pages with `summary`/`read_when` stripped (C-20; reader test and eval: steps to first relevant file, doc tokens per task).
- Fine-tune never finds drift through `verified_against` + `applies_to` that a full re-read would find (drift items per fine-tune).
- Re-runs can't match old to new rules, or reviewers don't cite IDs (C-21; verdict precision, `Structural-delta:` trailers).
- Boundary pages no routing row or check cites, or pages over budget after confirm (C-17, C-15; fine-tune drift table).
- Re-litigated decisions are mostly ones with no ADR under §4 (CC-7; post-mortems, review rounds).
- In a non-English fixture repo, the reader test routes worse than in English (collaboration measure); then translate fewer parts or keep pages English.
