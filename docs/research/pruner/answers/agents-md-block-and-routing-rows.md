# AGENTS.md block and routing rows
Status: proposed answer, not decided.

## Answer

1. **Home: root `AGENTS.md`, one `agents` block, never a second copy.** It's the only file every target harness reads (Codex, Cursor/Grok, OpenCode, Antigravity, and Claude Code ≥ v2.1.277).

   | Repo state | Block goes | CLAUDE.md |
   |---|---|---|
   | AGENTS.md exists | AGENTS.md | if CLAUDE.md exists and neither imports nor symlinks AGENTS.md: add a `claude` block holding the single line `@AGENTS.md` (asked) |
   | Only CLAUDE.md | create AGENTS.md with the block (preset) · block in CLAUDE.md (Claude-only team) · Other | preset: `claude` block `@AGENTS.md` |
   | Neither | create AGENTS.md | create a 1-line `CLAUDE.md` = `@AGENTS.md` only when Claude Code is detected (`.claude/`) or named |
   | CLAUDE.md already `@AGENTS.md` or symlink | AGENTS.md | nothing |

   - Import, not symlink. The symlink still works where it already exists (left as is).
   - Root only. Nested AGENTS.md files and per-tool loaders belong to "Thin loaders" (opt-in). The block never lives below the root.
2. **Budget: ≤13 lines between the markers and ≤1,600 bytes.** Markers don't count. 1,600 bytes is about 400 tokens and 5% of the Codex cap. Over budget means rows are cut from the bottom, never the fixed lines.
3. **Shape: 5 fixed lines plus ≤8 rows, in this order.** Template (`<…>` filled at setup):

   ```md
   <!-- pruner:start agents -->
   This project uses <Clean Architecture | Hexagonal Architecture | layered architecture> [with Domain-Driven Design (DDD)] as a <modular monolith | …>.
   Run: dev `<task>` · test `<task>` · review `<task>` · fix: rerun the failing check by its name ([commands](docs/development/index.md)).
   Never edit: `<glob>`, `<glob>`. Stop and ask before: <≤2 items> ([list](docs/architecture/structure.md#do-not-edit)).
   Find pages in [catalog](docs/architecture/catalog.md); a flow phase loads only its row in [flows](docs/architecture/flows.md). Don't scan `docs/`.
   - Reviewing a diff → [review](docs/architecture/review.md)
   - Touching <trigger> → [<b>](docs/architecture/boundaries/<b>.md#<anchor>)
   - … (≤7 more rows; this row and the review row share the 8)
   Ticket work: `deliver` skill with the key; ad-hoc work: `unticketed`.
   <!-- pruner:end agents -->
   ```

   | Line | Rule | Owner of the content |
   |---|---|---|
   | Style | Only after the user confirms T4. Exact activation phrases: "Clean Architecture", "Domain-Driven Design (DDD)", "Hexagonal Architecture"/"ports and adapters", "layered", "microservices". If style isn't confirmed, the line is left out (it never says "unknown") | Style-kit depth (T4) |
   | Run | One line, 4 step names, exact task names. ≤3 commands chained with `&&` when there's no aggregate task | Command contract and quality gates |
   | Guardrails | ≤1 line. Points to the full list. Left out when G10.2 is empty | Core and conditional topics (G10.2) |
   | Pointer | Fallback router: the catalog, plus `flows.md` for phases. Never `index.md` or `ARCHITECTURE.md` | Entry file; Flow loading profiles |
   | Review row | Fixed, because review happens outside the flows too (`/code-review`, any agent) | Structural-fit review contract |
   | Routing rows | ≤7, rules below | this ticket |
   | Flow skills | Tool-neutral skill names, no `/` or `$` syntax. Left out when no flow skill is deployed | Cross-harness skill packaging |

4. **Routing row rules.**
   - Form: `- Touching <trigger> → [<label>](<path>#<anchor>)`. Trigger first, one trigger per row. The trigger is a domain word or path prefix the task or diff will contain.
   - Target: an L2 page at `depth: page`, with a stable anchor (boundary ID or section name). Never an ADR, code, the catalog, a `one-liner` topic, or a page outside the doc home unless it's an adopted owner doc.
   - Paths are relative markdown links from the file holding the block (decisions.md round 2), never `@path`. A bare `@path` makes Claude import the file into every turn; a link is clickable for humans and opened by the agent only when the task needs it. Link labels stay one word to keep the byte cap.
   - No rows for what `flows.md` already routes by phase: testing, PR, verify, operate. Testing stays out of L0 (Gloaguen).
   - Selection: candidates are boundary pages plus topic pages with an `applies_to` glob. Rank by the number of commits in the last 180 days touching that glob (`git log --since=180.days --name-only`). Take the top ones that fit. All others are reached through the catalog. Rows are confirmed in one bulk screen (round 10).
5. **Deep links vs plain pointer (mode).**

   | Mode | When (setup facts) | Block |
   |---|---|---|
   | Deep links (preset) | ≥3 pages at `depth: page` that have an `applies_to` glob | 5 fixed lines + rows |
   | Pointer only | <3 such pages, greenfield, or boundaries flagged as moving | 5 fixed lines, no rows except review |

   - Fine-tune switches the mode only from facts (the page count changes) or from eval results (Falsifier). It never switches on taste.
6. **Codex routing.** Codex builds the chain once per run, root to cwd. The root AGENTS.md is always in it, from any cwd inside the repo. A nested AGENTS.md is loaded only if it's on the cwd path, so it's never the route. The block's rows and pointer are the portable on-demand route for every harness. Subagents and Explore/Plan agents that skip instruction files get the same pages through the `flows.md` brief, not through the block.
7. **Fine-tune drift items for the block:** over budget; a row target or anchor is missing; a row target is over its page budget; the style line differs from T4; a Run task no longer exists in the runner file; a top-ranked hot glob has no row while the bottom row's glob has had no commits in 180 days (swap proposed); CLAUDE.md lost its import; a hand edit (kept as an override, per Owned pages rule 4).

## Why

- **Claude Code now reads AGENTS.md itself.** If any `CLAUDE.md` or `CLAUDE.local.md` sits at or above the cwd, it reads those instead, and imports skip code spans. So a developer's private `CLAUDE.local.md` silently drops the block, unless a CLAUDE.md imports AGENTS.md. Hence the `@AGENTS.md` line. Import beats symlink: Windows checks the symlink out as a plain text file, and the Edit tool refuses to write through a link. https://code.claude.com/docs/en/memory (§AGENTS.md, §Share one file). Grok reads both the AGENTS.md and CLAUDE.md families, so a symlink there would load the block twice. An import line costs one literal line (research-harness-grok-antigravity §1). Antigravity reads no CLAUDE.md and no AGENTS.md below the workspace, which is why the block stays in root (same file, lines 83 and 105–106).
- **Codex:** builds the chain once at startup from root to cwd, one file per directory, and stops at 32 KiB. https://learn.chatgpt.com/docs/agent-configuration/agents-md; research-github §3.
- **Budget.** C-18 (core): 1 pointer + ≤10 links, ≤13 lines. research-inner §5: ≤~15 lines held, a 129-line AGENTS.md was the counterexample. The 20–40-line idea (research-frontier "Routing") is rejected: Gloaguen found more always-loaded text costs +20–23% for no gain (decisions.md §Study lessons). The byte cap guards long lines: a line count alone lets a 13-line block reach 3 KB. Depth dial answer: block ≤13, chain warning at 16 KiB.
- **Commands in L0.** Agents follow named tools reliably (Gloaguen, uv 1.6x). research-noise §3.8 makes commands L0. research-quality-gates §12 counts them against the block.
- **Pointer to catalog, not index:** the Entry file answer moved the catalog into `catalog.md`, so agents never load `index.md`. Flow loading profiles answer: one `flows.md` route, boundary rows kept.
- **Rows are a hypothesis:** C-19 is untested. Neither study tested file pointers (decisions.md). Hence the mode rule from facts, the bulk confirm, and the eval arm below. Ranking by recent commits follows research-topics T26's "detect: hot spots, co-change", turned into one command.
- **Style line:** research-inner §4–§5 says language-skill activation guards read only the main instruction file and need the exact phrase. Style-kit depth answer keeps the exact sentence.

Charter: the block serves the baseline and both flows. It lowers exploration cost before and during a change, and fix cost through the exact Run line. It keeps integrity through the guardrails and review row, and collaboration through one file across harnesses.

## Open conflicts settled

- **C-50 (four command lines) vs C-18 (≤13 lines):** one `Run:` line naming all four steps. This keeps C-50's content (exact commands per step) and C-18's budget. It's the same pick as the Command contract answer §5. The freed 3 lines go to the guardrail and flow-skill lines.
- **Block size, ≤13 (C-18) vs ≤15 (research-inner) vs 20–40 (research-frontier):** ≤13 lines + ≤1,600 bytes (see Why).
- **Rows point at flow profiles (Question wording) vs at pages (flows answer):** rows point at pages. Profiles are keyed by phase, rows by path or task word, and one pointer line reaches all profiles. Routing both ways would double the route.
- **CLAUDE.md as symlink (topic-groups §5, C-22) vs import:** import. Existing symlinks are left in place.

## Assumed from blockers

- Entry file and page catalog home: `docs/architecture/catalog.md` is the L1 router; `ARCHITECTURE.md`/`index.md` are not agent-loaded.
- File layout, frontmatter and stable IDs: pages have `applies_to` globs, stable heading anchors and `depth`; layout as topic-groups §5.
- Thin loaders per tool or one AGENTS.md block: one root block is the preset; loaders (nested AGENTS.md, `.claude/rules`) are opt-in and point at the same pages.
- Flow loading profiles: `flows.md` exists with Plan…Operate rows; the block carries one route to it.
- Command contract and quality gates: one `Run:` line with task names; `quality-gates.md` owns the command text.
- Cross-harness skill packaging and switching: flows ship as `.agents/skills/deliver` and `unticketed`, manual-only, invoked per harness syntax.

## Disagrees with decisions.md

None in substance. One wording refinement: decisions.md says the block points at "the architecture index". After the Entry file answer, the fallback pointer targets `catalog.md`, not `index.md`. decisions.md should say "catalog" when that answer is accepted.

## Needs the user

1. Create a 1-line `CLAUDE.md` (`@AGENTS.md`) when Claude Code is detected and no CLAUDE.md exists? **Pick: yes.** It guards against `CLAUDE.local.md` and older sessions, for one line. Alternative: rely on native AGENTS.md reading.
2. Byte cap of 1,600 on top of 13 lines? **Pick: yes.** Alternative: lines only.
3. Rank rows by commits in the last 180 days per `applies_to` glob? **Pick: yes.** Alternative: the user orders them by hand.
4. Flow-skill line in the block? **Pick: yes, when flows are deployed.** Alternative: rely on harness skill listing, which manual-only skills may not surface to the agent.
5. Guardrail line in L0, or only in `structure.md`? **Pick: L0, one line.** No-touch rules matter before any page is read.

## Falsifier

- **Rows:** eval arms `block-pointer` (5 fixed lines) vs `block+rows`, on the same fixtures with 3 runs each (Measuring exploration cost answer). If steps before the first relevant file and doc tokens aren't lower with rows, then C-19 fails and the preset flips to pointer only. Measure: cost of change.
- **Run line:** case "fix a failing lint / review in boundary B", with vs without the line. If full-suite runs, wrong commands or added suppressions don't drop, C-50 fails and the line moves to `quality-gates.md`. Measures: cost of change, checks green before review.
- **Block at all:** `none` vs `block`. No drop in steps or tokens means C-18 fails.
- **CLAUDE.md import:** a Claude session on a fixture with a `CLAUDE.local.md` must show the block under memory files. If it doesn't, the import rule fails. Measure: collaboration (resume across harnesses).
- **Codex:** a Codex run from a sub-package cwd must reach the boundary page through a row. If it reads a nested file or scans instead, §6 is wrong.
