# Adopting existing docs
Status: proposed answer, not decided.

## Answer

1. **Two modes, no third.** Adopting is a step inside `setup`, not a mode. Before the topic rounds, setup runs T0 (doc inventory), and that step proposes one action for each foreign doc. Fine-tune runs the same step on foreign docs that are new since its last run.
2. **Detection.** Read these signals in order; the first hit decides.

   | # | Signal | State | Run |
   |---|---|---|---|
   | 1 | Saved answers file (`<doc home>/.pruner.yml`, path owned by Saved answers and resume) | skill-marked | fine-tune |
   | 2 | A `<!-- pruner:start <name> -->` block in any file (AGENTS.md, CLAUDE.md, nested too) | skill-marked, state lost | fine-tune; rebuild answers from pages, ask once to confirm them |
   | 3 | `<doc home>/catalog.md` whose footer carries the exact precedence line | skill-marked, state lost | same as 2 |
   | 4 | Any T0 detect hit (research-topics T0 list) beyond README, manifests and LICENSE | foreign | setup + adopt step |
   | 5 | None | none | setup (greenfield if there is no code either) |

   - Signal 1 present but no baseline pages: ask "set up again / stop". Never fine-tune against missing pages.
   - Broken markers (Owned pages or marked blocks rule 2): write nothing to that file and report it. Detection still counts it as skill-marked.
3. **The four actions.** Each foreign doc gets exactly one.

   | Action | What happens to the foreign file | What pruner writes | When proposed |
   |---|---|---|---|
   | keep | Nothing. It isn't routed | An inventory entry in saved answers only, so the doc isn't asked about again | Out of scope: user docs, CONTRIBUTING, generated API refs, changelogs |
   | link (default) | Nothing | No page for the topics it owns. A catalog line built from its saved-answers entry (`path`, `topics`, `summary`, `read_when`). Topic pages and the block point at it | Any in-repo doc that owns a baseline topic |
   | move | `git mv` into the doc home, content unchanged; add frontmatter only after a yes. A one-line stub stays at the old path: `Moved to <path>.` | Becomes a baseline page (co-owned, line patches) | Doc sits outside the chosen home and the user wants one home |
   | merge | Reduced to a stub with the mapping table (old section → new page) | Its sections go into baseline pages, following the mapping table | Opt-in only, never the preset |

4. **Preset per doc kind.** Option 1 comes first; the rest are alternatives.

   | Found | Preset | Alternatives | Notes |
   |---|---|---|---|
   | `ARCHITECTURE.md` (any path) | link | adopt in place as the entry file (it becomes a baseline page) · merge | No second `ARCHITECTURE.md` (Entry file answer) |
   | arc42 single file | link | merge via the arc42 map below | Never split it unasked |
   | mkdocs / Docusaurus / VitePress site | doc home moves inside `docs_dir`; existing pages linked | separate `docs/architecture/` outside the site | Nav file (`mkdocs.yml` etc.) is foreign: pruner lists the nav lines to add and edits the file only after a yes |
   | ADR folder (`doc/adr` + `.adr-dir`, `docs/adr` + `.log4brains.yml`, `docs/decisions` MADR) | this folder is the ADR home | move to `docs/adr` | New ADRs follow its numbering, filename and template |
   | Wiki (GitHub `.wiki.git`, Confluence) | link by URL; not read | user pastes the facts that matter, which then go into a page as confirmed | Facts that live only in a wiki go on the fog list |
   | Fat vendor file: AGENTS.md, CLAUDE.md, GEMINI.md, `.github/copilot-instructions.md`, `.cursorrules`, `.windsurfrules` (decisions.md round 2) | split by topic, asked per group: each group moves to its docs home and leaves one relative link (map in 5a) | report only (add the block, list duplicates) | Applied only on a yes, on the setup branch; a declined group is stored in saved answers and not asked again |
   | Package `README.md` / `development.md` | link as the boundary page owner | co-locate boundary pages there (T0 option) | |
   | `GLOSSARY.md` / `CONTEXT.md` | link, format kept | – | research-glossary §174 |
   | C4 / Structurizr, spec-kit, `openspec/` | link | – | `index.md` links the existing diagram and draws no new one |
   | CODEOWNERS, PR template, CI configs | link as facts ("Checked by", owner column) | – | Read-only sources |

5. **arc42 merge map**, used only when merge is picked: §1 goals → `index.md` + `quality.md` · §2 constraints → `quality.md` · §3 context → `index.md` · §4 strategy → `quality.md` · §5 building blocks → boundaries table + boundary pages · §6 runtime → flow/boundary pages · §7 deployment → `operations.md` (deployed tier) · §8 crosscutting → topic pages · §9 decisions → ADR folder, one file each · §10 quality requirements → `quality.md` · §11 risks/debt → `rules.md#dv` (DV-n) · §12 glossary → `GLOSSARY.md`. A section without a target stays in the stub and goes on the fog list.
5a. **Vendor-file split map** (decisions.md round 2). Setup groups the lines outside the block by topic; each group is one question (`move to <page> · keep · Other`), ≤4 per call.

   | Lines about | Move to | Left behind (relative to the vendor file) |
   |---|---|---|
   | build, lint, format, test, run commands | `docs/development/index.md` rows | `- Commands: [docs/development/index.md](docs/development/index.md)` |
   | install, toolchain, env, first run | `docs/development/setup.md` | none: reached from `index.md` |
   | branches, worktrees | `docs/development/branches.md` | none: flows cite it |
   | testing style, tiers, where tests go | `docs/architecture/testing.md` | none: Test profile loads it (Gloaguen: testing out of L0) |
   | layers, boundaries, dependency rules, placement | the matching topic or boundary page | a routing row in the block, if it ranks |
   | commit and PR conventions | CONTRIBUTING (or `docs/CONTRIBUTING.md`) | none |
   | traps, "never do X" with no page | stays, if it passes the admission gate | – |
   | restated README or code facts | deleted from the group, after the yes | – |

   - Links are relative to the file that holds them (`.claude/CLAUDE.md` → `../docs/…`), never `@path`: the agent opens a page only when its task needs it.
   - A moved line keeps its words; only a duplicate of an existing page line is dropped. The move lands as one commit per vendor file on the setup branch.
   - After the split, the vendor file holds the block, kept lines and links. Over 13 lines outside the block is a report line, never a forced cut.

6. **Never touched unasked:**
   - text outside a `pruner:start` block;
   - existing ADRs: number, filename, status, body, order;
   - nav and site configs;
   - wiki and other external pages (never fetched, never edited);
   - generated docs;
   - foreign frontmatter;
   - any delete. move and merge leave a stub and never delete.
7. **Conflicts found while taking the inventory.** Each conflict becomes one drift-style row: `doc says | other doc / code shows | proposal`.
   - doc vs code: by default the code is "what is", recorded as-is. The doc's target becomes a direction or a dated DV-n (natural grain).
   - doc vs doc: ask which one wins. An accepted ADR wins by default (the precedence line). The losing doc stays untouched; the report names it.
8. **Shape of the round.** The inventory is part of the G0 round (core answer, round 1): one row per doc, as `path | kind | owns topics | conflicts | proposal`. Rows whose proposal is link or keep are confirmed in bulk. Each move or merge row is its own question. With ≤4 per call, a repo with 20 docs is still 1–2 calls. The answers go to saved answers under `adopted:`. Fine-tune re-asks a doc only when it is new, moved or deleted (T0 fine-tune).

## Why

- **Two modes**: decisions.md §Name/Modes is binding (`setup` for a new or existing project). README flow step 1 and C-31 call "adopt" a mode, but what they describe is a branch on file state, and a step covers it without a third entry point. Charter: baseline output; cost before the change; no constraint lost.
- **Link as the default**: research-gaps §3 says "default to linking … never rewrite unasked". C-31's falsifier is that an adopt run rewrites or duplicates a human doc; link can't trip that. Gloaguen: human-written context beats generated (+20–23% cost for generated), so rewriting a human doc into a pruner page throws away the better kind. decisions.md natural grain: no rip-and-replace. One fact, one owner (T0 "Why").
- **The catalog entry comes from saved answers, not foreign frontmatter**: the Entry file answer builds `catalog.md` from frontmatter and includes "owner docs outside the home that carry frontmatter". Adding frontmatter to a foreign doc would be an edit nobody asked for, so the summary lives in pruner's own state file instead.
- **Detection signals**: the Owned pages answer made the `agents`/`catalog` blocks the signal. The Entry file answer then moved the catalog into its own unmarked `catalog.md`, so the `catalog` block no longer exists. The saved answers file is the one artifact only pruner writes. The block and the catalog footer line serve as backups when it has been lost (a deleted dotfile, a fresh clone of a stripped repo). All signals are plain files that any harness can read.
- **ADR folders stay where they are**: adr-tools defaults to `doc/adr` and records any other directory in `.adr-dir` (https://github.com/npryce/adr-tools/blob/master/src/adr-init). MADR uses `docs/decisions` and `NNNN-title.md` (https://adr.github.io/madr/). log4brains reads `.log4brains.yml`, typically `docs/adr`, with date-prefixed names (https://github.com/thomvaill/log4brains). Moving or renumbering breaks the tool and every "Supersedes NNNN" link. research-gaps §3: "preserve ADR numbering and history".
- **mkdocs nav is listed, not edited**: pages in `docs_dir` but not in `nav` still build, with an info-level "not included in nav" message (https://www.mkdocs.org/user-guide/configuration/). New pages are therefore reachable without touching the config, and the edit stays a yes/no.
- **Wikis are linked by URL only**: a GitHub wiki is its own clone (`<repo>.wiki.git`, https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages). It doesn't version with the code and isn't in the agent's checkout, so pruner can't freeze or verify it. Fog is the honest place for it (C-14).
- **arc42 map**: the 12 sections (https://docs.arc42.org/home/) map onto the existing page set without a new page kind. research-web §8.1 already adopts arc42 section words.
- **Fat CLAUDE.md**: Anthropic advises keeping the memory file short, with architecture outside it (README key finding 2, https://code.claude.com/docs/en/memory). Reporting alone left the always-loaded chain fat, so round 2 moves lines per group on a yes: the user stays in charge of each move (review-notes "adopting a fat CLAUDE.md"; decisions.md round 2).
- **Stubs, not deletes**: research-gaps §3 says to keep redirects or stubs so links don't break. A stub is plain markdown; a redirect would need an mkdocs plugin, which is tooling (decisions.md).

## Open conflicts settled

- **Three modes (README step 1, C-31, topic-groups G0.1) vs two (decisions.md).** Pick: two. Adopt is a setup step, and C-31's verdict (core) stands as a step.
- **Verbs: README "keep / link / move" vs research-gaps "keep / link / move / merge".** Pick: all four, with merge opt-in only. Merge is the action C-31's falsifier warns about, but arc42 users may want it.
- **Detection signal: Owned pages answer (`catalog` block in `index.md`) vs Entry file answer (`catalog.md` with no markers).** Pick: the saved answers file first, any `pruner:start` block second, the catalog footer line third. The `catalog` block name falls away.
- **T0 "co-locate boundary pages in existing `development.md`" vs "default to linking".** Pick: link is the preset, and co-locating stays a T0 doc-home option. Co-locating writes into a foreign file.
- **decisions.md preset "ADRs in `docs/adr`" vs an existing ADR folder.** Pick: the existing folder wins when one exists. See Disagrees.

## Assumed from blockers

- Entry file and page catalog home: `catalog.md` is its own file in the doc home, fully owned by pruner, rebuilt each run, and ends with the precedence line. An existing `ARCHITECTURE.md` is adopted in place.
- Owned pages or marked blocks: named `pruner:start <name>` blocks exist only in foreign files. Baseline pages carry no markers and are changed only by line patches on a branch.

## Disagrees with decisions.md

- decisions.md lists "ADRs in `docs/adr`" among the presets that are option 1 in every question. When an ADR folder already exists, this answer makes "keep that folder" option 1 and moves `docs/adr` to option 2. Reason: decisions.md also says not to rip and replace, and to keep the home configurable for existing doc hosts. Moving would break the ADR tools and the supersede links. The user should confirm that this exception holds.

## Needs the user

1. Is adopt a step in setup or a third mode? **Pick: a step.** The alternative is a third mode name.
2. With an existing ADR folder, which is option 1? **Pick: keep that folder.** The alternative is to move it to `docs/adr`.
3. Is merge offered at all? **Pick: yes, opt-in only, never the preset.** The alternative is no merge at all: link or move only.
4. Where does a foreign doc's catalog entry come from? **Pick: the saved-answers `adopted:` entry.** The alternative is adding frontmatter to the foreign doc after a yes.
5. What happens to wikis? **Pick: link by URL and put their facts on the fog list.** The alternative is to have the user paste the key facts during the round.

## Falsifier

- Adopt eval: fixture repos with an arc42 file, an mkdocs site, adr-tools under `doc/adr`, and a fat CLAUDE.md. Run setup and accept every preset. The answer fails if any byte of a foreign file changes outside a block other than an accepted split group, if a moved line's words change, if any ADR is renamed or renumbered, if any fact ends up in two files, or if a new ADR uses the wrong numbering. Read by: integrity (drift items in the next fine-tune) and C-31's falsifier.
- Detection eval: seeded states (none, answers file only, block only, both plus a new foreign doc, deleted dotfile). The answer fails on any wrong mode, or on a fine-tune run against missing pages. Read by: collaboration (questions re-asked).
- Link cost: on adopted fixtures, plan-phase agents spend more doc tokens or exploration steps reaching linked foreign docs than they would on pruner pages. Unbounded arc42 files are the likely case. Then the preset moves to "move" or to "merge for files over the page budget". Read by: cost of change (exploration steps, doc tokens per task).
- Bulk-accept: users override the link preset on most rows. Read by: sections confirmed vs bulk-accepted.
