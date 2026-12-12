# Entry file and page catalog home
Status: proposed answer, not decided.

## Answer

1. **`ARCHITECTURE.md` stays at the repo root** (preset, option 1). Options in the T0 round:
   - root `ARCHITECTURE.md` (preset);
   - an existing `ARCHITECTURE.md` or architecture page elsewhere (e.g. `docs/architecture.md`, `docs/dev/architecture.md`): adopted in place, no second file (Adopting existing docs);
   - inside the doc host (`<doc home>/ARCHITECTURE.md`) only when the doc site must render it and can't reach the root (mkdocs `docs_dir`);
   - Other.
2. **The page catalog gets its own file, `<doc home>/catalog.md`** (default `docs/architecture/catalog.md`), not `index.md` and not `ARCHITECTURE.md`.
   - The skill owns the whole file and rebuilds it from page frontmatter on every run. Nobody edits it by hand: humans edit frontmatter. Because the skill owns the whole file, it needs no markers.
   - Line shape (llms.txt link-list form): `- [Title](path): <summary> Read when <read_when>.`
   - Order: boundary pages first, then topic pages in group order (G1→G10), then owner docs outside the home that carry frontmatter (`docs/adr/README.md`, `GLOSSARY.md`, workflow owner docs).
   - A `depth: one-liner` topic is a catalog line with its rule inline and no link target page (research-noise §3).
   - Left out: `ARCHITECTURE.md`, `index.md`, `review-log.md`, `.pruner.yml`. None of them is loaded by agents.
   - Budget: ≤40 lines including the footer. If the catalog goes over, that is a budget overrun, and Depth dial and docs budgets handles it (collapse or per-package catalogs), not this ticket.
   - `index.md` ends with one link line to it: `All pages: [catalog](catalog.md)`.
3. **Reading roles are split:**

   | Reader | Path | Files |
   |---|---|---|
   | Agent | L0 AGENTS.md block → L1 `catalog.md` → L2 page → L3 ADR/code | never `ARCHITECTURE.md`, never `index.md` |
   | Human | `ARCHITECTURE.md` → `index.md` → pages | catalog optional |

   The block's pointer line names `catalog.md` as the fallback router. The plan profile loads `catalog.md`, not "index.md catalog lines".
4. **T26b rows in `ARCHITECTURE.md`.** Order: frontmatter + role line, then one sentence on what the system is with a link to `index.md`, then the table below, then a "More" line (`index.md` · `catalog.md` · `docs/adr/`). Budget ≤40 lines (down from 80: no primer, no diagram, no boundaries table, since those live in `index.md`).

   | Role | Needs to know (≤2 lines, non-inferable) | Read in order (3–5 links) |
   |---|---|---|
   | Developer | placement and the AD-n that bite most often | block commands → `structure.md` → boundary page → `testing.md` |
   | Reviewer | the structural-fit verdict and what blocks | `review.md` → `rules.md` → touched boundary pages |
   | Architect | style, direction per boundary, open DV-n | `index.md` → `quality.md` → `rules.md#dv` → `docs/adr/` |
   | New joiner | what the system is, the one diagram | README quick start → `index.md` → one boundary page → `GLOSSARY.md` |
   | Agent | "Agents start at the AGENTS.md block; this file is not loaded" | – |
   | Ops (deployed tier only) | where the operational contract lives | `operations.md` → boundary `#operations` |

   Rows are preset and confirmed in one round. Add a PO or support row only when docs for that role exist (research-topics T26). No "Working on…" routing in this file: routing rows live in the block (C-19, C-16).
5. **The precedence line (T35) is in the catalog footer, not the index footer.** It is core and applies to every project. Exact two lines:
   > On conflict: code shows what is; an accepted ADR beats any page; a more specific page beats a general one unless it contradicts an accepted ADR; `ARCHITECTURE.md` and `index.md` never win.
   > A mismatch is drift: fix the page or record a DV-n. Budgets: ARCHITECTURE.md ≤40, index ≤80, catalog ≤40, pages ≤80.

   The fog list (C-14) goes in the `index.md` footer, because humans resolve it. That placement is still the call of Verify step and reader test.

## Why

- **The root file is where humans look.** matklad's convention puts `ARCHITECTURE.md` at the root next to README (https://matklad.github.io/2021/02/06/ARCHITECTURE.md.html). Root files in tauri and oxc, docs/ in esbuild, typst, jj and helix (research-github §1). Agents never load it on their own: Codex reads AGENTS.md (research-web §2.2, https://agents.md/), and Claude Code loads only CLAUDE.md/AGENTS.md at launch, with subdirectory files on demand (https://code.claude.com/docs/en/memory). So where the file sits costs agents nothing, and the root is cheapest for humans. Charter: output baseline; cost before the change (finding it); keeps collaboration.
- **The catalog moves out of `index.md` because agents read files, not anchors.**
  - topic-groups §5 budgets plan at ~1.3k tokens with "catalog lines". But `index.md` also holds the primer, the diagram and the boundaries table (≤80 lines, ~1.2k tokens). Loading it to reach the catalog pays for an overview, which Gloaguen found gives no step reduction (C-1, C-16, research-web §1 resolution).
  - A separate ≤40-line catalog (~0.6k) keeps plan under the 2k per-task cap (C-24). It also makes the "never: ARCHITECTURE.md per-role summary" row in research-noise §4 hold for the index too.
  - Charter: output baseline + `/deliver` plan phase; cost during the change (tokens, steps); keeps integrity, since the router is complete.
- **One owner, rebuildable.** research-gaps §3 asks for the catalog to be generated from frontmatter so merge conflicts can be rebuilt. Inside human-edited `index.md`, it would need a marked block (Owned pages or marked blocks). As its own file, the skill owns all of it and needs no markers. That is the smallest shape.
- **Prior art for a separate catalog file.** llms.txt defines exactly this: a separate Markdown file of `- [name](url): notes` links, placed at any subpath, with the most specific file winning (https://llmstxt.org/). Claude Code's own docs point agents at their llms.txt index "to discover all available pages before exploring" (https://code.claude.com/docs/en/memory, page header). Repo B's `index.md` mixed primer and "Where to read next" and came to 109 lines (research-inner §1), which shows how the combined form grows.
- **T26b rows are a reading path, not a summary.** Overviews don't help agents (Gloaguen), so this file is for humans only (C-16). The row shape is Repo B's `reading-paths.md` (research-inner §1) plus one "needs to know" cell, which carries the per-role summary decisions.md asks for. The agent row tells humans that this file isn't agent context.
- **Precedence goes where agents read.** Instruction precedence on conflict is a gap every tool leaves open (research-gaps §2 #2). Claude Code says contradicting instructions get picked "arbitrarily" (https://code.claude.com/docs/en/memory). An index footer would be human-only and so useless here. The catalog is loaded in plan, so the line is seen once per change. The wording follows Repo B's "more specific wins unless it contradicts an approved decision" (research-inner §1). "Code shows what is" plus DV-n keeps the natural-grain rule (decisions.md).

## Open conflicts settled

- **research-topics §5 says "index = catalog", but decisions.md says "index = primer + bird's-eye view".** Pick: decisions.md for `index.md`, and the catalog goes to `catalog.md`. Why: putting it in either existing file forces agents through an overview or a marked block. research-topics §5's file map is stale on this point.
- **topic-groups §5 (catalog home open) vs research-noise §3.9 (profiles "in `index.md` or `flows.md`").** Pick: catalog in `catalog.md`, profiles in `flows.md`. No agent-loaded content goes in `index.md`.
- **research-topics §5 puts routing and the precedence gist in `ARCHITECTURE.md`; C-16 keeps it out of agent routing.** Pick: C-16. `ARCHITECTURE.md` carries no routing rows. Precedence goes in the catalog footer.
- **T35 "index footer" (topic-groups G0) vs this answer.** Pick: catalog footer for precedence and budgets, index footer for fog. Why: the same reasons as above.
- **research-web §3 (ARCHITECTURE.md ≤150 lines with everything) vs decisions.md layout.** Pick: decisions.md. That target came before the layout correction.

## Assumed from blockers

None. The ticket has no blockers. Downstream tickets have to pick this up: Flow loading profiles (plan loads `catalog.md`), AGENTS.md block and routing rows (the pointer names `catalog.md`), File layout, frontmatter and stable IDs (catalog built from `summary` + `read_when`), and Depth dial and docs budgets (new budgets: ARCHITECTURE.md ≤40, catalog ≤40).

## Disagrees with decisions.md

None. decisions.md fixes what `index.md` and `ARCHITECTURE.md` hold, and leaves the catalog unplaced. One gap to record: decisions.md lists "agent" among the `ARCHITECTURE.md` roles, while C-16 keeps the file out of agent routing. This answer keeps the agent row as one human-facing line ("agents start at the block"). It loads nothing.

## Needs the user

1. Is the catalog its own file? **Pick: yes, `docs/architecture/catalog.md`**. The alternatives are an `index.md#catalog` section inside a marked block, or a section of `ARCHITECTURE.md`.
2. Is the file name `catalog.md`? **Pick: yes.** The alternatives are `pages.md`, or `llms.txt` in the doc home (a known format, but it isn't Markdown-named and mkdocs won't render it).
3. Does `ARCHITECTURE.md` drop to ≤40 lines with the six-row role table? **Pick: yes.** The alternative is to keep the ≤80 line budget and add a boundary gist (that duplicates `index.md`).
4. Does precedence go in the catalog footer? **Pick: yes.** The alternative is one line in the AGENTS.md block: always loaded, it costs a block line in every session.
5. Is the root the preset home for `ARCHITECTURE.md`? **Pick: yes.** An existing file is adopted where it already is.

## Falsifier

- **Separate catalog.** On fixture repos, plan-phase agents given `catalog.md` show no fewer doc tokens or exploration steps than agents loading `index.md` with the catalog section inside. Or they open `index.md` anyway. Read from: evals with and without the baseline (exploration steps, doc tokens per task, files read).
- **Catalog as router.** Agents with the catalog stripped pick the same pages (C-20 falsifier). Then the catalog drops to `depth: off`, and the block rows alone route.
- **Precedence line.** In labelled-diff evals where a page conflicts with an ADR, verdict precision is the same with and without the line. Read from: structural-fit verdict precision.
- **Root `ARCHITECTURE.md`.** Sections are bulk-accepted and never confirmed, or the file is never opened in human hand-offs. Read from: sections confirmed vs bulk-accepted (collaboration measure). Then fold the role table into `index.md`.
- Holds across languages and harnesses: no harness auto-loads either file (Codex, Claude Code, Copilot, Kiro, research-web §2).
