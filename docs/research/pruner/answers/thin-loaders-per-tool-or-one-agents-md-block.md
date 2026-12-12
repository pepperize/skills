# Thin loaders per tool or one AGENTS.md block
Status: proposed answer, not decided.

## Answer

**1. Preset: one block, one source.** pruner writes only the `agents` block in root `AGENTS.md` (created if missing). No per-tool loaders unless opted in.

| Repo state | What pruner writes for Claude Code |
|---|---|
| No `CLAUDE.md`/`.claude/CLAUDE.md` | Nothing. Claude Code reads `AGENTS.md` natively when no `CLAUDE.md` exists |
| `CLAUDE.md` exists, already imports or symlinks `AGENTS.md` | Nothing |
| `CLAUDE.md` exists, no import | One line `@AGENTS.md` in a 1-line `agents-import` block of `CLAUDE.md` (option 1); symlink `CLAUDE.md -> AGENTS.md` (option 2, only if `CLAUDE.md` is empty of other text) |
| Block found in both files | Broken-marker rule (Owned pages or marked blocks rule 2): write nothing, ask which copy wins |

The block never uses `@imports` for pages: links only.

**2. Opt-in: path loaders, one kind per detected tool.** Offered as one question in the routing round only when (a) a tool's own dir exists in the repo (`.claude/`, `.cursor/`, `.github/instructions/` or Copilot in use, `.kiro/`, `.agents/rules/`), **and** (b) the repo has more boundaries with `applies_to` globs than the block's ≤10 routing rows can name, or is a monorepo. Otherwise not asked (`depth: off`).

| Tool | Loader file | Scope key | Written |
|---|---|---|---|
| Claude Code | `.claude/rules/pruner-<boundary>.md` | `paths:` | on opt-in |
| Cursor / Grok Build | `.cursor/rules/pruner-<boundary>.mdc` | `globs:`, `alwaysApply: false` | on opt-in |
| Copilot | `.github/instructions/pruner-<boundary>.instructions.md` | `applyTo:`, `excludeAgent: "code-review"` | on opt-in |
| Kiro | `.kiro/steering/pruner-<boundary>.md` | `inclusion: fileMatch`, `fileMatchPattern:` | on opt-in |
| Antigravity | `.agents/rules/pruner-<boundary>.md` | `trigger: glob`, `globs:` | on opt-in |
| Codex, OpenCode, Amp | none | – | never: no glob rules (Codex), or reads `.claude/rules` already (Amp) |
| Nested `AGENTS.md` per directory | none | – | never written as a loader; an existing one is a foreign file, left alone |

Rules for loaders:
- One loader per boundary page with non-empty `applies_to`; none for topic pages.
- Body is exactly one line, generated from the page's frontmatter: ``Touching <boundary>: read `<doc home>/<page>.md` first.`` Frontmatter is the tool's scope key filled from `applies_to`. Nothing else: no rule, no summary, no copy of page text.
- `pruner-` prefix = whole file owned by pruner, no markers, rebuilt from frontmatter each run (same model as `catalog.md`). A hand edit is a drift row whose default is "move the edit to the page's `applies_to`". A deleted loader = declined, asked once, stored in saved answers.
- Stale glob (matches no file) or a loader whose page is gone: drift row, verify fails mechanically.
- Still markdown only: plain `.md`/`.mdc` files with frontmatter, read by the tool itself; nothing installed, nothing executed.

**3. Skill-dir shims (second loader kind), decided together.**

| Shim | Status | Shape |
|---|---|---|
| `.agents/skills/<flow>/` | canonical source, always | full flow skill |
| `.claude/skills/<flow>` | preset when Claude Code is detected | symlink to `../../.agents/skills/<flow>`; if `core.symlinks=false` or Windows is detected: 5-line pointer `SKILL.md`, same `name`/`description`, body "Read and follow `.agents/skills/<flow>/SKILL.md`." |
| `.opencode/commands/<flow>.md` | opt-in, only when OpenCode is detected and the user wants `/deliver` | 3-line shim: "Load skill `<flow>`; follow it for $ARGUMENTS" |
| `.cursor/skills`, `.codex/skills`, `.grok/skills` | never | those tools read `.agents/skills` (or `.claude/skills`) |

Same ownership rules as path loaders: pruner owns the whole shim, rebuilt, deleted = declined. Whether tools list a flow twice (Cursor, OpenCode read both dirs) is for the Cross-harness skill packaging and switching prototype to show; this answer only fixes which shims exist.

**4. Budget.** Loaders and shims add 0 lines to the always-loaded file. Each path loader ≤6 lines incl. frontmatter; total loaders count toward nothing always-loaded.

## Why

- **One block already reaches every tool.** AGENTS.md is read by Codex, Cursor, Gemini CLI, Copilot, Amp, Jules, Junie, Kiro and Antigravity (https://openai.com/index/agentic-ai-foundation/, research-frontier). Claude Code now reads `AGENTS.md` itself when no `CLAUDE.md` exists, and with a `CLAUDE.md` only through an import or symlink (https://code.claude.com/docs/en/memory#agents-md). So the C-22 shim is needed only in the third table row. Charter: output baseline; cost during the change (one file to load, one to keep); keeps collaboration (every tool sees the same text).
- **Loaders are opt-in (C-23).** Every vendor has path scoping (research-frontier "What converges" 2), so the frontier proposes adapters per tool (research-frontier "Routing"). Against it: duplicated context costs without gain (Gloaguen, decisions.md study lessons), routing pointers are an untested hypothesis (C-19), and each loader is one more file to drift. A one-line pointer duplicates only the routing row, never page content, so "one fact one owner" holds. Charter: cost before the change (right page found without scanning) in big repos only; falsifiable per harness.
- **Why only when rows overflow.** With ≤10 boundaries the block's rows already name every page; a loader would repeat that row in the tool's context for no new information. The loader earns its place only where the block can't name every boundary (monorepos, research-gaps "Monorepo"), which is the case that also threatens Codex's 32 KiB cap and Antigravity's 20k-token budget (research-frontier Codex; research-harness-grok-antigravity §1).
- **Why per tool these files.** Claude: `.claude/rules/*.md` with `paths:` load only when Claude works with matching files; `paths` is the only field read (https://code.claude.com/docs/en/memory#path-specific-rules). Copilot: `*.instructions.md` with `applyTo`, `excludeAgent` stops one surface (https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions). Copilot code review ignores external links (research-frontier "Links vs inlining"), so a pointer there is useless: excluded rather than inlined. Cursor `.mdc` `globs` (research-harness-grok-antigravity §1). Kiro `fileMatch` (https://kiro.dev/docs/steering/). Antigravity `trigger: glob`; rules without valid frontmatter are silently dropped, hence the generated, fixed frontmatter (research-harness-grok-antigravity §1).
- **Why no nested AGENTS.md as loader.** Codex concatenates root → cwd at start (research-frontier Codex guide), so a nested file reaches Codex only when it starts in that directory, not when it touches a file there; Antigravity doesn't load below the workspace folder (research-harness-grok-antigravity §1). Nested AGENTS.md files are owned by their directory's team (https://code.claude.com/docs/en/large-codebases); writing them would put pruner text into many foreign files.
- **Why `@imports` stay out.** Imports expand at load, up to 4 hops, and don't save context (research-frontier Claude memory; research-github §2).
- **Shims.** `.agents/skills` is read natively by Codex, Cursor, OpenCode, Gemini, Antigravity; only Claude Code needs `.claude/skills` (research-flows §3.2–§3.3; answers/harness-capability-matrix). OpenCode runs `/deliver` only through a command file (https://opencode.ai/docs/commands/).

## Open conflicts settled

No "Open conflict:" line in this ticket. Tensions in the sources, settled:
- **research-frontier "generate tool-native loaders" (preset) vs claims-ledger C-23 (opt-in):** opt-in, and only offered when rows overflow. Why: no evidence they cut steps; evidence that duplicated context costs.
- **research-topics (frontmatter conventions, "`applies_to` doubles as loader input without the skill installing them") vs writing loaders:** pruner writes them on opt-in; they are markdown the tool reads, not installed tooling (decisions.md markdown only holds).
- **research-flows §3.3 "`CLAUDE.md -> AGENTS.md` symlink, or `@AGENTS.md`" as default:** conditional now; with no `CLAUDE.md`, write nothing (Claude Code reads AGENTS.md natively since v2.1.277).
- **Blocker answers disagree on catalog home** (Owned pages: `index.md` `catalog` block; Entry file: separate `catalog.md`): follows Entry file; loaders use the same whole-file-owned model.

## Assumed from blockers

- Entry file and page catalog home: catalog is `<doc home>/catalog.md`, whole file owned by pruner, rebuilt from frontmatter; agents route L0 block → catalog → page.
- Owned pages or marked blocks: named blocks `<!-- pruner:start agents -->`; broken or duplicate blocks are refused; deleted = declined; hand edits become drift rows.

## Disagrees with decisions.md

None. decisions.md "markdown only" is read as "no tooling installed"; loader files are markdown read by the tool. If the user reads it stricter (no files in tool dirs), loaders and the OpenCode shim drop and only the Claude `.claude/skills` shim stays, since `deliver` can't be invoked in Claude Code without it.

## Needs the user

1. Path loaders: **opt-in, offered only on row overflow or monorepo** (pick), or opt-in always offered, or rejected?
2. No `CLAUDE.md` in the repo: **write nothing, rely on native AGENTS.md reading** (pick), or always add `CLAUDE.md` with `@AGENTS.md` for older Claude Code versions?
3. Copilot loader: **`excludeAgent: "code-review"`, pointer only** (pick), or inline a 3-line rule gist for code review (breaks one fact one owner)?
4. Claude Code shim: **symlink, pointer `SKILL.md` when symlinks are off** (pick), or always the pointer file?
5. Is a file in a tool dir (`.claude/rules`, `.cursor/rules`) still "markdown only"? **Yes** (pick).

## Falsifier

- Eval per harness with loaders (Claude Code, Cursor, Copilot agent): fixture monorepo with >10 boundaries, task touching one; block only vs block + loader. Wrong if loader-on shows no drop in exploration steps or doc tokens, or no rise in correct-page-first reads. Read by: exploration steps and doc tokens per task (Cost of change). Then loaders go to `reject` for that tool.
- Fixture repo with ≤10 boundaries: if loaders cut steps there too, the overflow condition is wrong; offer them always.
- Fine-tune drift: loaders with stale globs or hand edits per fine-tune ≥1 on most repos → maintenance outweighs gain. Read by: drift items per fine-tune (integrity).
- Claude Code without `CLAUDE.md`: if the block isn't in context at session start (older version, subagent), the "write nothing" row is wrong; add the import. Read by: resume and switch evals (Collaboration).
- Open, becomes an eval row: do `.claude/rules` `paths:` loaders reach Explore/Plan subagents, which skip CLAUDE.md (research-frontier Subagents)?
