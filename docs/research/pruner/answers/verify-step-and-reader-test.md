# Verify step and reader test
Status: proposed answer, not decided.

## Answer

**1. Shape.** Verify runs after write and before the report, in setup and in fine-tune. It has three stages in a fixed order, and each stage runs only if the one before it passed: mechanical checks, then the reader test, then the report section. Nothing is installed. The skill itself checks with read, grep, `git ls-files` and `git log`. Check labels `M1`–`M12` and `R1`–`R10` are internal to the skill and never written into the project, so there is no new ID namespace.

**2. Mechanical checks** (all run, all cheap, no network, no project command executed):

| # | Check | How | Skip when | On fail → loops back to |
|---|---|---|---|---|
| M1 | Paths and globs | every repo path in pages, block, `flows.md`, flows exists; every `applies_to` glob matches ≥1 tracked file | greenfield `(planned)` rows | topic owning the line (T5/T8 placement) |
| M2 | Links and anchors | every relative link resolves; every `#anchor` matches a heading slug (GitHub rule: lowercase, spaces → `-`, punctuation dropped, duplicates `-1`) | – | repair |
| M3 | Budgets | per-file line budgets (File layout table); block ≤13 lines and ≤1,600 bytes; anchored sections ≤25; deliver ≤60, unticketed ≤40, harness ≤30; fog ≤5 | – | Depth dial (cut or split, line replaces line) |
| M4 | Frontmatter and markers | 5 keys in fixed order, `summary` ≤120 chars; each marker block has exactly one start and one end, in order; catalog block = pages' frontmatter | – | repair (catalog rebuilt) |
| M5 | IDs | B-/AD-/DV-/P-/ADR- IDs unique; every cited ID exists; ADR index = ADR files; every AD-n/P-n has `Checked by` (admission test 4) | – | rules round (T6/T36) |
| M6 | Diagram vs table | diagram ≤12 nodes; every node is a boundary ID in the table; every edge is allowed by the dependency matrix | no diagram | boundaries round (T5); the table wins |
| M7 | Sampled imports | per dependency rule: ≤5 source files of the boundary, hottest first (180-day commits); grep imports of forbidden targets; hits outside a DV-n's paths fail; the report lists what wasn't sampled | greenfield | rules round: add DV-n (preset, natural grain) · narrow the rule · Other |
| M8 | Commands and gates | every task in the block `Run:` line and in `docs/development/index.md` and `## Gates` exists in the runner file; every CI job cell exists in a CI file; every `Checked by` resolves to a Check cell, then to a task or job | – | unresolved `Checked by` → AD-n `unchecked` + Command contract round |
| M9 | Profiles | every `flows.md` path and anchor resolves; Load sum per row ≤2k tokens (chars/4), Review ≤2k per boundary; every page at `depth: page` appears in ≥1 profile; every flow `Load:` names an existing row | profiles opted out | Flow loading profiles; unprofiled page → collapse candidate (report only) |
| M10 | Flow skills | per `.agents/skills/<flow>/SKILL.md`: `name` = folder and spec name rules, `description` 1–1024 chars, within budget, every cited path/anchor/run-line name resolves, no line copied verbatim from a baseline page; `.claude/skills/<flow>` symlink or pointer shim resolves to the same folder; `skills-ref validate` only if already on PATH | no flow deployed | Flow skill ↔ baseline flow profiles (re-tailor the flow, never the baseline) |
| M11 | Ops contract | per deployed boundary: required rows present (tier, SLI table or `none`, rollback or `unknown`, agent access); links are well-formed absolute URLs (not fetched); each query's first token is a CLI found on PATH or in the runner, or an MCP server named in the repo's MCP config; no target numbers copied from the SLO doc | no `deployed` boundary | Operational contract round |
| M12 | Never written | no secret-shaped strings (common key prefixes, `password=`, bearer tokens) and no live endpoints in pages; no timestamps or "last updated" lines | – | repair (delete line) |

**3. Failure classes.**
- **Repair:** M2, M4 and M12, plus any M1/M8 miss where the skill's own write mistyped a name it found. The skill fixes these silently because content doesn't change, and the report counts them.
- **Loop:** every other fail re-opens only the named topic's question, with the failing line and its evidence as option 1's context. Downstream topics are re-opened only if the answer changes (question-round re-open rule).
- **Cap:** at most 2 verify loops per run (consensus ≤2). After that, failures that remain are listed in the report and in the setup or fine-tune PR body under `Verify: failing`, never hidden or dropped.
- **Fine-tune:** the same checks run on the fine-tune branch. A fail on a line this run edited loops. A fail on a line it didn't touch becomes a drift-table row for the next run, not a loop.

**4. Reader test.**
- **Who:** one fresh subagent per question, read-only. It may read `AGENTS.md`, the doc home, `docs/adr/`, `GLOSSARY.md` and `.agents/skills/`. It may not read code, git or the web. It starts from the `AGENTS.md` block, as a real agent does, not from `ARCHITECTURE.md`. Questions run in parallel where the harness allows.
- **Unharnessed:** no fresh agent is possible. The report prints the reader-test prompt and questions for the user to paste into a fresh session in any tool (doc-coauthoring's manual path). If nobody does, the report says `Reader test: not run`. A same-session run never counts.
- **Prompt (fixed):** "Answer from these docs only. Give: answer as `path#anchor` or ID; pages you read, in order; 'not documented' if the docs don't say. Don't guess." A final prompt goes to one extra subagent: "Name any two lines that contradict each other or any term used before it is defined."
- **Answer key:** the skill fills question slots from saved answers and knows the expected target before asking. Grading is by comparison, not by judgment. A question passes when the target is right, ≤1 page was read outside the matching profile, and doc tokens read are ≤ the per-task budget.

| # | Question template (slots from this project) | Expected | Asked when | Miss → topic |
|---|---|---|---|---|
| R1 | Where do I add <new thing of a real placement row>? | `structure.md#placement` row / `B-x` | always | T8 placement, routing rows |
| R2 | May <B-a> depend on <B-b>? (a pair the matrix forbids) | AD-n | always | T6 rules |
| R3 | Where does a test for <X in hot B> go, which lane, may it hit <DB/network>? | `testing.md#<b>` row | testing page exists | T24 matrix |
| R4 | What does a reviewer check when <path in hot B> changes? | `review.md` check numbers + touched AD-n | always | T28 / Structural-fit contract |
| R5 | Which command runs before review in <B>; check `<task>` fails, what do you rerun? | block `Run:` review task; the failing task alone | always | Command contract |
| R6 | Which file tells you the current phase of ticket <KEY>, and what do you load to review it? | `.agents/handoff/<KEY>/` Status; `flows.md#review` | `/deliver` deployed | Flow skill ↔ profiles |
| R7 | You were asked for <ad-hoc change that crosses a boundary>; may you finish without a ticket? | the unticketed stop rule | `/unticketed` deployed | When unticketed work needs a ticket |
| R8 | What do you watch after shipping a change in <B>, and how do you roll it back? | `operations.md#b-x` Watch + Rollback | `deployed` boundary | Operational contract |
| R9 | <Principle choice, e.g. new class or a switch case for a 4th variant?> | P-n | principles page exists | T36–T40 |
| R10 | <Question about a topic at `depth: off`> | "not documented" + fog line | fog non-empty | fog placement, admission |

Cap: 10 questions, 5 always (R1, R2, R4, R5, plus R3 when the testing page exists), so 5–10 per run, matching doc-coauthoring's 5–10. Each miss is one finding, typed `wrong target`, `not found`, `leak` (right target, read outside the profile) or `guessed` (R10 answered with content). Misses loop back as in §3 with the same cap. `leak` and `not found` loop to routing rows or profiles, not to the content topic. A contradiction from the final prompt loops to the page that owns the later line (precedence line).

**5. Fog placement** (handed over by Entry file and page catalog home): `## Not yet documented` (≤5 lines) goes in the **`catalog.md` footer**, the agent's router. `index.md` gets one link line to it. R10 checks it.

**6. Report section** (printed in the run report and the PR body, never a file): mechanical result per M-check (`pass` · `n repaired` · `failing: <line>`); reader-test table (question, expected, got, type, pages read, est. tokens); loops used (n/2); the load report from Depth dial; `not sampled` and `not read` lists.

## Why

- **Reader test with fresh subagents, 5–10 questions, loop to refinement:** Anthropic doc-coauthoring stage 3 uses 5–10 predicted questions, one fresh instance per question ("no context from this conversation"), a separate ambiguity/contradiction pass, and a loop back to refinement; it has a manual paste path when no subagent exists (https://raw.githubusercontent.com/anthropics/skills/main/skills/doc-coauthoring/SKILL.md). research-github §1 notes that no architecture skill does this. Claim C-33 is core. Charter: serves the baseline and both flows; lowers the cost before change (routing works) and after it (broken routes are caught at setup, not in a ticket); keeps collaboration (docs work for a cold reader).
- **Per-question agents and pages-read grading:** research-noise §4 makes the reader test the static half of profile measurement ("must name the pages it would load; compare with the profile"). Only a fresh agent per question gives a per-task page list. One shared agent carries pages from Q1 into Q2.
- **Start from AGENTS.md, not ARCHITECTURE.md:** research-topics §7 started from ARCHITECTURE.md. But C-16 takes ARCHITECTURE.md out of agent routing, the profiles' footer bans it, and agents enter through the block (AGENTS.md block answer §3). Testing an entry no agent uses would measure nothing.
- **Mechanical list:** this is the union of the README step 7 list, research-topics §7 (ADR index, build units), research-quality-gates §12 (commands, CI jobs, Checked by), research-flows §8 and §6 risk 2 (flow budget, anchors, name = folder, symlinks), research-ops §16 (contract links, query CLI/MCP), Flow loading profiles §6, Owned pages (marker blocks) and the Evidence gate falsifier (admission test 4 applied at verify). The Agent Skills spec requires `name` to "match the parent directory name" and caps `description` at 1024 chars (https://agentskills.io/specification). The anchor slug rule is from https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax.
- **No command executed, no URL fetched:** decisions.md is markdown-only, and resolving names catches the stated risk (renames, research-quality-gates C-49 falsifier). Running builds at setup costs minutes and can have side effects. Fetching dashboards needs credentials (Agent access answer).
- **M7 natural grain:** decisions.md §What the skill writes says a gap is a DV-n, not a violation. The hot-first sample follows CC-2, and listing what wasn't sampled follows research-gaps §3 (huge repos).
- **Repair vs loop, cap 2:** README step 7 loops every failure to a topic. That makes a broken anchor cost a question round, which is pure ceremony (Collaboration measure: questions asked). The cap follows map Out of scope (≤2 rounds, consensus).
- **Fog in catalog:** C-14 exists to stop guessing. `index.md` is in no profile, so an agent never sees fog there and guesses anyway. `catalog.md` is the block's fallback router.

## Open conflicts settled

- **Reader-test entry: ARCHITECTURE.md (research-topics §7) vs AGENTS.md block.** Pick the block. It is the real agent entry, and ARCHITECTURE.md is out of routing (C-16).
- **All failures loop to a question (README step 7, flowchart V → Q) vs repair.** Pick three classes: repair, loop, cap 2. Pure write errors cost no user time.
- **Fog home: `index.md` footer (Entry file answer, deferred here) vs `catalog.md`.** Pick `catalog.md` footer plus a link from index. Agents never load index.
- **Reader test in unharnessed mode: same-session (research-flows risk 6 style) vs skip.** Pick a paste prompt for the user, otherwise `not run`. Same-session answers are contaminated by the writer's context.
- **One reader agent vs one per question.** Pick one per question. Page lists per task are the point.
- **Fine-tune: loop vs drift row.** Pick: lines edited this run loop; untouched lines become drift rows.

## Assumed from blockers

- File layout, frontmatter and stable IDs: file set, budgets, 5 keys and ID formats as in its answer.
- AGENTS.md block and routing rows: root `agents` block, ≤13 lines/1,600 bytes, `Run:` line, catalog pointer.
- Structural-fit review contract: `review.md` with ≤8 numbered judgment checks cited as `review#n`.
- Flow loading profiles: `flows.md`, 7 rows, ≤2k per row, static checks as its §6.
- Command contract and quality gates: `quality-gates.md`; the runner task name is the `Checked by` ID.
- Operational contract per boundary: `operations.md` `## B-x`, required rows, agent access line.
- Flow skill ↔ baseline flow profiles (no answer yet): flows in `.agents/skills/<flow>/`, cite `flows.md#<row>` and run-line names, budgets 60/40/30, state in `.agents/handoff/<KEY>/` Status.

## Disagrees with decisions.md

None. The repair class refines README step 7, not decisions.md.

## Needs the user

1. Should verify execute commands? **Pick: no, resolve names only.** Alternative: run the block's `dev` task once at setup, opt-in.
2. Reader-test cost: one fresh agent per question (≈5–10 × ≤2k doc tokens plus overhead)? **Pick: yes.** Alternative: one agent for all questions, cheaper but with no per-task page list.
3. Should reader-test misses block the setup PR? **Pick: no, but they are listed as `Verify: failing` after 2 loops.** Alternative: block until every question passes.
4. Fog in the `catalog.md` footer? **Pick: yes.** Alternative: `index.md` as Entry file proposed.

## Falsifier

- Reader-test pass rate doesn't predict eval step reduction across fixture repos and arms (C-33 falsifier). Then cut the reader test to R1–R2 or drop it. Read by: Cost measure (exploration steps, doc tokens, evals with and without the baseline).
- The same docs give a different pass/fail on ≥2 of 3 reruns of a question. Then that template is too vague: rewrite or drop it. Read by: eval reruns.
- Reader test passes, but structural-fit verdict precision on labelled diffs stays as low as without the baseline. Then R2/R4 test lookup, not fit. Read by: Integrity measure.
- An M-check never fails across all fixture runs after the generator is stable. Then cut it, because it costs run time for nothing. Read by: report counts in evals.
- Users run `Verify: failing` items through 2 loops and then ignore them in the PR. Then the cap is too high or the checks are noise. Read by: Collaboration measure (questions asked, sections bulk-accepted).
- R10 is answered with content (guessing) even with fog in the catalog. Then fog placement doesn't stop guessing. Read by: reader-test `guessed` count.
