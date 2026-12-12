# Owned pages or marked blocks

Status: proposed answer, not decided.

## Answer

Neither pure model. Ownership is by file kind; markers go only where pruner writes into a file it doesn't own, or where a block is rebuilt from a source.

| File kind | Examples | Who edits | Markers | How pruner changes it |
|---|---|---|---|---|
| Baseline page | `docs/architecture/*.md`, `ARCHITECTURE.md`, `review.md` (the baseline-file list) | Humans and pruner, freely, line by line | None | Line-level patch on a branch, each edit tied to a drift row or a re-asked topic; never a whole-page rewrite |
| Derived block inside a baseline page | Page catalog in `index.md` (one line per page, built from frontmatter) | Nobody by hand; source is each page's frontmatter | `catalog` block | Rebuilt from frontmatter on every run |
| Foreign file | `AGENTS.md`, `CLAUDE.md`, a package `README.md`, an adopted mkdocs page | Humans; pruner only inside its block | `agents` (or `<topic>`) block | Block content replaced; text outside never touched |

Marker syntax (HTML comments, so rendered docs show nothing; one name per block):

```md
<!-- pruner:start agents -->
...
<!-- pruner:end agents -->
```

- Names: `agents` (AGENTS.md/CLAUDE.md pointer and routing rows), `catalog` (index.md). New names only for a new foreign-file block; lowercase kebab-case.
- No "do not edit" text line inside the block: it costs tokens on an always-loaded file and the rules below make it unneeded.
- No markers on baseline pages, no generated-section markers, no `do_not_edit` frontmatter key.

Rules for blocks (the same for every block):

1. **Find, don't place.** On re-run pruner finds a block by its markers anywhere in the file; a human may move it. First insert: end of file.
2. **Refuse broken markers.** Unmatched start/end, two blocks with the same name in one file, nested blocks, or the `agents` block in both AGENTS.md and CLAUDE.md (one must point at the other): write nothing to that file, report it as a drift row, ask which copy wins. Same rule as `dotnet-agent-instructions`.
3. **Outside the markers: never touched.** Other tools' blocks (`dotnet-skills:self-review`, doctoc, terraform-docs) are foreign text.
4. **Hand edits inside a block are answers, not noise.** Fine-tune compares the block to what it would write. A difference is a drift row "block edited by hand", shown with both versions:
   - `agents` block: default **keep the edit**; on keep, the edit is stored as an override in saved answers and never re-proposed (G-5).
   - `catalog` block: default **move the edit to its source** (the page's `summary`/`read_when`), then rebuild.
5. **Deleted block = declined.** If a block pruner wrote is gone, fine-tune asks once ("re-add / leave out"), stores the answer, and never re-adds silently (C-43).
6. **Idempotent.** A run with nothing changed yields no diff, markers included (C-41 "no change" valid).

Rules for baseline pages:

1. Any line may be edited by a human or a flow skill (the PR that edits a baseline file follows the freeze rules; see Assumed).
2. Fine-tune treats the page as it is now as the current state. It never regenerates a page from saved answers and diffs the result; it proposes minimal line edits, each citing a drift row.
3. Lines changed since the last fine-tune by any other commit (`git log -L`/`git blame` since the last fine-tune commit) are human-touched: an edit to one is listed separately in the PR body ("changes N lines edited since last run") so the reviewer sees it.
4. >30% of a page changed: show the full diff and ask before writing (C-41).

Mode detection signal (for "Adopting existing docs"): a `pruner:start catalog` block in the doc home's `index.md`, or a `pruner:start agents` block in AGENTS.md/CLAUDE.md → fine-tune. Neither, but docs exist → adopt. Neither, no docs → setup.

Verify step, mechanical: per file, each block name has exactly one start and one end, in order; the catalog block matches the pages' frontmatter.

## Why

- **Pages are co-owned by design.** decisions.md: "Shared roots, many gardeners", human-confirmed over generated (Gloaguen: developer-written beat LLM-generated, +20–23% cost for generated), the user confirms every section. Whole-page ownership in the Go sense (`// Code generated ... DO NOT EDIT.`, https://pkg.go.dev/cmd/go#hdr-Generate_Go_files_by_processing_source) fits regenerated output, and pruner's pages aren't regenerated. "Re-runs may rewrite them, humans edit elsewhere" would push humans out of the baseline and break the collaboration constraint.
- **Clobbering is already blocked by the flow.** decisions.md §How the skill runs: fine-tune "proposes edits on a branch; it never edits the baseline in place". With a reviewed diff, per-section markers on pages add tokens and noise and protect nothing more. research-gaps §3 "Multiple contributors" asks for marked sections *or* a diff/proposal instead of a silent overwrite; the branch rule gives the diff.
- **Markers are the proven pattern for blocks inside foreign files and derived blocks.** terraform-docs inject mode replaces only the text between `<!-- BEGIN_TF_DOCS -->`/`<!-- END_TF_DOCS -->` and appends when the markers are missing (https://github.com/terraform-docs/terraform-docs/blob/master/docs/user-guide/configuration/output.md); doctoc finds its block by START/END comments wherever it was moved and updates it in place (https://github.com/thlorenz/doctoc); Ansible `blockinfile` uses `# {mark} ANSIBLE MANAGED BLOCK` and warns that markers without the begin/end mark get the block inserted again on every run (https://docs.ansible.com/ansible/latest/collections/ansible/builtin/blockinfile_module.html). That's why both markers carry the same name and the start/end word.
- **Refusal on broken markers** copies `dotnet-agent-instructions` (research-inner §4; `install-agent-instructions.py` raises on unmatched or duplicate markers). Prior research already uses `<!-- pruner:start -->` for the AGENTS.md block (research-topics T27, research-inner §5, README "Output layout"); the name suffix is the one addition, needed because index.md and AGENTS.md each carry a block and detection must tell them apart.
- **Catalog as a derived block** follows research-gaps §3: "generate the catalog from frontmatter so it can be rebuilt" (merge conflicts on index files go away).
- **Hand edits kept as overrides** follow G-5 (overrides persist in saved answers) and C-43/S-13 (declined items not re-proposed); "report, don't overwrite" is already T27's fine-tune rule (research-topics T27).
- **Charter.** Output: baseline and the feedback loop. Cost: after the change (fine-tune review is a small line diff; nothing re-asked; no lost edits to redo). Constraints: collaboration kept (humans edit anywhere), integrity kept (every edit ties to a drift row). Token cost: ≤4 marker lines per repo, 2 of them in the always-loaded file. Holds across harnesses: plain HTML comments, no tooling (decisions.md: markdown only).

## Open conflicts settled

- **topic-groups G0.2 "markers on every page" vs research-gaps §3 "diff/proposal, not silent overwrite":** no markers on pages. The branch-and-diff rule already gives the protection; per-page markers cost tokens on every load and imply humans may not edit, which contradicts decisions.md "many gardeners".
- **README flow step 6 "generated-section markers" on pages:** dropped for the same reason; the only generated section is the catalog, and it gets the `catalog` block.
- **README flow step 1 "Skill markers present → fine-tune":** kept, made exact: the `catalog` or `agents` block is the signal.
- **research-topics T27 bare `<!-- pruner:start -->` vs named blocks:** named (`pruner:start agents`), so two blocks in one repo never collide and detection reads which one exists.
- **Python installer (`dotnet-agent-instructions`) vs markdown only:** the rules are copied, not the installer. The skill's agent applies them with its own edit tools; nothing is installed downstream (decisions.md). The skill repo may unit-test the rules on fixture files.

## Assumed from blockers

Blocked by: none. Assumed in passing from neighbouring tickets, not blockers:
- Entry file and page catalog home: the catalog lives in `index.md`. If it moves, the `catalog` block moves with it; rules unchanged.
- Baseline freeze and drift contract: a PR that edits baseline files is human-merged and carries a non-`none` structural delta; this answer only covers how pruner writes, not who may merge.
- Saved answers and resume: a saved answers file exists to hold block overrides and "declined" answers.

## Disagrees with decisions.md

None.

## Needs the user

1. Hand edit inside the `agents` block: **keep the edit and record it as an override** (pick), or pruner's text wins after asking?
2. Deleted block: **treat as declined, ask once** (pick), or re-add on the next fine-tune?
3. Marker names: **named blocks `pruner:start agents` / `pruner:start catalog`** (pick), or one bare `pruner:start` and the catalog unmarked?
4. Human-touched lines in a fine-tune PR: **listed separately in the PR body** (pick), or not called out (the diff is enough)?

## Falsifier

- Eval: fixture repo after setup, then seeded human edits (a page line, a line inside the `agents` block, text around the block, a moved block, a duplicated block), then fine-tune. Fails if any human text outside a block changes, any edit inside a block is dropped without a drift row, a moved block is duplicated, or a broken-marker file is written. Read by: Architectural integrity (drift items per fine-tune) and Collaboration (questions re-asked; sections confirmed vs bulk-accepted).
- No-op fine-tune on an unchanged repo produces any diff → idempotence fails (C-41 falsifier).
- Fine-tune PRs on real repos keep being rejected or hand-reverted because they touch human-edited page lines → page co-ownership without markers is wrong; fall back to marked blocks on pages. Read by: review rounds and fix tries per change (Cost of change).
