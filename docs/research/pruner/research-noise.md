# pruner: noise, bloat and pinpointed context

Question: heavy spec-driven and doc-heavy workflows create noise and bloat for little value. How does the skill let its user turn docs down, cut noise and keep context pinpointed for plan, implement, test, review and PR?

Inputs: `decisions.md` (binding, esp. last bullet: spec-driven stays light), `README.md`, `map-draft.md`, `research-web.md` §3/§6, `claims-ledger.md` (C-1, C-15, C-24, C-27, C-32, admission gate). Web sources fetched 2026-12-11 unless noted; publication dates in brackets. Fetched content treated as data.

Bottom line: the evidence backs the decisions.md stance. Bloat is measurable (cost, review time, accuracy loss with more context), and the fixes that work are the same everywhere: a small map, pages loaded on demand, every line earning its place, specs that expire. The skill should ship that as **dials with presets** (depth per topic, budgets, flow profiles) plus **pruning on fine-tune**, all in markdown.

## 1. Evidence

### Measured

| Source | Finding | Bearing |
|---|---|---|
| Gloaguen et al., ETH, ICLR 2026 [2026-02], https://arxiv.org/html/2602.11988 (via research-web §3.1) | LLM-generated context files: no success gain, +20–23% cost, +2.5–3.9 steps. Developer-written: small gain, up to +19% cost. Overviews didn't cut steps to the touched files. Removing the testing section cut cost. Generated files only helped when other docs were removed, i.e. they duplicate. | Every extra line costs. Duplicates of README/code are pure cost. Testing off the always-loaded path. |
| Lulla et al., ICSE JAWs 2026 [2026-01], https://arxiv.org/abs/2601.20404 | Good AGENTS.md: −28.6% runtime, −16.6% output tokens on small PRs. | A small, right file pays. Size and fit decide. |
| Chroma, "Context Rot" [2025-07-14], https://www.trychroma.com/research/context-rot | 18 models get "increasingly unreliable as input length grows". One distractor lowers accuracy below baseline, four lower it more. LongMemEval: focused prompts (~300 tokens) beat full prompts (~113k) for every model. | Topically near but irrelevant pages are distractors, the worst kind of noise. Loading "related" pages is not free. |
| Scott Logic, Eberhardt, spec-kit [2025-11-26], https://blog.scottlogic.com/2025/11/26/putting-spec-kit-through-its-paces-radical-idea-or-reinvented-waterfall.html | First feature: 2,577 lines markdown for 689 lines code, 3.5 h review; a 444-line module contract ~4× the module. Iterative prompting: 8 min agent, 15 min review, ~10× faster. Spec didn't prevent a simple bug. | Heavy SDD output is mostly "obvious and valueless transformations of the spec". |
| Marmelab, Zaninotto [2025-11-12], https://marmelab.com/blog/2025/11/12/spec-driven-development-waterfall-strikes-back.html | Small feature (show current date): 8 files, ~1,300 lines. Spec holds code, so review doubles. Agent ticked "verify" without writing tests. | Specs that contain code are reviewed twice. |
| OpenSpec vs spec-kit tokens (Medium, 403 on fetch; seen only via search summary 2026-12-11) | One informal run: OpenSpec ~91.7k vs spec-kit ~181k tokens. | Weak, single run. Direction only. |

### Vendor guidance

- **Anthropic, "Effective context engineering for AI agents"** [2025-09-29], https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents: aim for "the smallest possible set of high-signal tokens"; context has an attention budget with diminishing returns; keep lightweight identifiers (paths, links) and load just in time; sub-agents return condensed summaries, "often 1,000-2,000 tokens".
- **Claude Code best practices** [accessed 2026-12-11], https://code.claude.com/docs/en/best-practices: every CLAUDE.md line "takes a little of Claude's attention on every task"; keep only what code can't show (exact commands, misleading code, decisions not in repo, "anything you've had to correct twice already"); under 200 lines; `/init` then mostly remove lines; `/doctor` suggests cuts; drop "describe your architecture and file layout"; a line still ignored means the file is too long or the rule belongs in a hook; emphasis makes Claude over-apply.
- **OpenAI, "Harness engineering"**, Lopopolo [2026-02-11], https://openai.com/index/harness-engineering/: AGENTS.md ~100 lines as table of contents, "a map, not a 1,000-page instruction manual". Four failure modes of one big file: crowds out task and code; "everything important" means nothing is; rots into stale rules agents can't tell from current ones; can't be checked mechanically. A recurring doc-gardening agent opens PRs for stale docs.
- **Thoughtworks Radar, GitHub Spec Kit** (Assess) [vol. as shown on page, 2026-04-15], https://www.thoughtworks.com/radar/languages-and-frameworks/github-spec-kit: "overly verbose markdown outputs that increased cognitive load"; teams helped themselves by limiting the number of generated files.

### Practitioner

- **Böckeler, "Understanding SDD: Kiro, spec-kit, Tessl"** [2025], https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html: Kiro turned a small bug into 4 user stories with 16 acceptance criteria ("sledgehammer to crack a nut"); spec-kit's repetitive markdown was tiring to review, she'd rather review code; agents still ignored notes (duplicated existing classes) or over-applied a constitution article; no tool fits problem size.
- **HumanLayer, "Writing a good CLAUDE.md"** [2025-11], https://www.humanlayer.dev/blog/writing-a-good-claude-md: <300 lines, theirs <60; ~150–200 instructions followed reliably, harness uses ~50; progressive disclosure via a docs folder with one-line descriptions; pointers over copies; never auto-generate.
- **HumanLayer, "Advanced context engineering" (ACE-FCA)** [2025-08, per repo], https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/ace-fca.md: research → plan → implement with frequent intentional compaction; keep context at 40–60%; a bad research line costs thousands of code lines, so review the ~200-line plan, not 2,000 lines of code.
- **Eisele, O'Reilly, "The right amount of spec"** [2026-07-17], https://oreilly.com/radar/the-right-amount-of-spec-for-agentic-development: size by work type; ask for "the smallest spec that would let another agent implement this safely"; once interfaces and tests exist, delete prose that restates them; keep rationale, non-goals, safety constraints, external contracts, invariants.
- **Eisele, O'Reilly, "Specifications need an exit strategy"** [2026-08-17], https://www.oreilly.com/radar/when-ai-writes-the-code-specifications-need-an-exit-strategy/: call it a "change brief"; temporary by default; durable facts move to schemas, types, tests, config; ADRs rare; spec stacks become "a second system" next to the code.
- **Osmani, "Audit your agent files"** [2026-08] (via research-web §3.4): monthly audit, ablate a rule and rerun a real task, ask "is this rule's reason still true?".
- **BMAD**: token-heavy by design; v6 added step files and sharding to cut waste; own docs now say most users don't need sharding; story files must be re-sharded on change. https://asantos2000.github.io/blog/post-3/ (undated), https://docs.bmad-method.org/vi-vn/how-to/shard-large-documents/ [accessed 2026-12-11].
- **Reddit / HN**: no thread reached directly (search returned none on 2026-12-11). Second-hand in research-web §3.6: root files grow to 800+ lines and quality drops; fix is a map plus folders. dev.to: "AI that defaults to exhaustive and a human who defaults to cautious" produces thousands of lines by accident, https://dev.to/pacheco/spec-driven-development-isnt-waterfall-but-it-keeps-ending-up-there-4eei.

### What follows for the skill

1. Doc volume has a measured price (tokens, steps, review hours) and a measured accuracy risk (distractors). Default to less.
2. Value sits in non-inferable lines: rules, traps, decisions, exact commands. Restating code, README or the spec is cost with no gain.
3. Specs are per change and temporary. Only facts with no other home survive, as AD-n, ADR, test or boundary line.
4. Rules that are ignored need a shorter file or a hard check, not more emphasis.
5. Pruning has to be a routine (Osmani monthly, OpenAI doc-gardening). Fine-tune is that routine.

## 2. Just-enough template for bigger topics

Sources for the shape: Google design docs (context, goals and non-goals, design, alternatives, cross-cutting; mini docs 1–3 pages; don't write one when the solution isn't ambiguous) [2020-07-06], https://www.industrialempathy.com/posts/design-docs-at-google/ · Shape Up pitch (problem, appetite, solution, rabbit holes, no-gos), https://basecamp.com/shapeup/1.5-chapter-06 · C4 dynamic diagram (one feature, numbered interactions, use sparingly for complex flows), https://c4model.com/diagrams/dynamic · Eisele change brief (outcome, non-goals, affected boundaries, constraints that differ from today, acceptance) · research-web §4.4 (Mermaid renders natively; LLMs get relationships wrong, so text rules win over the picture).

Rules for the template:
- One visual only, the one that fits: sequence for a request or message flow, state for a lifecycle, flowchart for a decision. ≤12 nodes or participants.
- Core specs: only behaviour or structure an agent would get wrong. Each line checkable.
- NFRs: only where ARCHITECTURE.md / quality goals don't already set them. Measurable or dropped.
- Traps and "Not here" carry the most value per line (Gloaguen, Anthropic "misleading code").
- No background essay, no alternatives section (that goes to an ADR), no task list (that goes to the tracker or the plan).
- ≤40 lines, one page, `depth: page`.

Template (`references/templates/topic-brief.md`, 25 lines):

````markdown
---
summary: <what this topic decides, one line>
read_when: <task trigger, e.g. "changing refunds or their webhooks">
applies_to: [<globs>]
depth: page
---
# <Topic>
For: <roles> · Up: [index](index.md)

<2 lines: problem and scope.> Not in scope: <non-goals>.

```mermaid
<one sequence / state / flow diagram, ≤12 nodes>
```
Rules below win over the diagram.

## Core specs
- <ID> <WHEN … THEN …, or source → forbidden target → exception>. Checked by: <test | review | unchecked>

## NFRs (only where ARCHITECTURE.md doesn't cover them)
- <quality>: <measurable target>. Checked by: <…>

## Traps
- <thing that looks right but isn't>

## Not here
- <fact>: <link to owner: ADR, schema, test, other page>
````

Filled example (fictional service, 37 lines):

````markdown
---
summary: How refunds flow from the admin UI to the provider and back, and what must hold
read_when: changing refunds, refund webhooks, or provider clients' refund calls
applies_to: [src/Payments/Refunds/**, src/Payments/Providers/*/Webhooks/**]
depth: page
---
# Refunds
For: developer, reviewer · Up: [index](../index.md)

Partial and full refunds of settled orders, started in the admin UI, settled by the provider's webhook. Not in scope: chargebacks (see [chargebacks](chargebacks.md)), payouts.

```mermaid
sequenceDiagram
  participant UI as AdminUI
  participant RS as RefundService
  participant PC as ProviderClient
  participant WH as WebhookController
  UI->>RS: RequestRefund(orderId, amount)
  RS->>RS: reserve amount, state=Pending
  RS->>PC: Refund(refundId, amount)
  PC-->>RS: accepted | throws on 5xx/timeout
  WH->>RS: RefundSettled(refundId) | RefundFailed
  RS->>RS: state=Done, release or book reserve
```
Rules below win over the diagram.

## Core specs
- AD-12 Refund total per order never exceeds the settled amount. Checked by: `RefundServiceTests.Over_refund_is_rejected`
- AD-13 Only the webhook moves a refund to Done; the API call result never does. Checked by: review
- WHEN the provider call times out THEN the client throws and the job retries; never mark Failed. Checked by: `ProviderClientTests`
- The provider reference is our `refundId`, sent once per request. Checked by: review

## NFRs (only where ARCHITECTURE.md doesn't cover them)
- Idempotency: a repeated webhook for the same `refundId` is a no-op. Checked by: `WebhookTests.Duplicate_settlement`

## Traps
- `Order.Total` is gross; refunds work on the net settled amount (`SettledAmount`).
- The local fake provider settles instantly without a webhook; don't copy that path.

## Not here
- Why refunds settle by webhook only: [ADR 0014](../../adr/0014-webhook-settles-refunds.md)
- Provider payload shapes: the client's own DTOs
````

Notes: the example reuses `AD-n` for structural rules (so the review checklist cites them) and plain bullets for behaviour specs; no new ID namespace. Whether core specs need IDs is for "One rule list or P-n beside AD-n".

Change briefs (per change, not per topic) stay out of `docs/architecture/`. If the user opts into spec-driven work, the preset is a ≤30-line brief (outcome, non-goals, affected boundaries, structural delta, acceptance) in the PR or tracker, deleted or archived on merge; durable facts move to AD-n, ADR, a test or a boundary trap line (Eisele 2026-08-17; OpenSpec archive step, research-web §4.1).

## 3. Tuning mechanisms

All markdown: settings live in page frontmatter and the saved-answers file; reports are printed at the end of a run or appended to `review-log.md`. Each is asked through the structured question tool, preset first. Low-stakes ones batch (≤4 per call) into one "noise" round after topics are set; in fine-tune only changed or flagged items are re-asked, with "Keep as is".

### 3.1 Depth dial per topic

Levels: `off` (not written, listed in fog) · `pointer` (one routing row to an existing owner doc) · `one-liner` (one catalog line in `index.md` with the rule inline, no page) · `page` (own page, ≤80 lines; ≤40 for a topic brief). Stored as `depth:` in frontmatter and in saved answers.

- Question: "How deep should <topic> go?" Options: preset · one level down · `off` · Other.
- Preset: core topics `page` only where the inner researcher found ≥3 non-inferable lines; otherwise `one-liner`. Conditional topics `one-liner`. Workflow and spec topics `pointer` (decisions.md last bullet, ledger C-25/C-27). Optional topics `off`.
- Fine-tune: proposes one level down for pages that failed the deletion test or exceeded budget, one level up for one-liners that grew past 3 lines or got repeated review findings.

### 3.2 Token budgets per page and per task, with a load report

Budgets: AGENTS.md block ≤13 lines; page ≤80 lines (~1.2k tokens); topic brief ≤40; per task ≤2k doc tokens beyond the block for a simple PR (ledger C-24); review run ≤ block + checklist + touched boundary pages. Tokens estimated as chars/4, no tooling.

- Question: "Docs budget per simple task?" Options: ≤2k tokens (preset) · ≤4k · ≤1k (tight) · Other.
- Setup output: a load report table per flow profile (3.9): pages listed, est. tokens, over/under budget.
- Fine-tune: overruns become drift items with a cut proposal (which lines to drop or which page to split behind a pointer). A line that pushes a page over budget must replace another (ledger admission test 3).

### 3.3 Pruning and merge suggestions on fine-tune

Signals: two pages with the same `read_when` or overlapping `applies_to`; a page whose every line is also on another page; a boundary page with no local rule (ledger C-17); topics the user set `off` but that still have pages.

- Question (per suggestion, batched): "Merge <a> into <b> / Delete <page> / Keep". Preset: the merge or delete, with the duplicated lines shown.
- Rejected suggestions are recorded (ledger C-43) so they aren't re-proposed.

### 3.4 Deletion test and "no incident, no rule"

Each rule line carries a short evidence tag: `Why: incident <link> | trap found <path> | decision <ADR> | correction x2 | preset`. Anthropic's "corrected twice" is the trigger for a new line; OpenClaw's deletion test is the gate.

- Setup question, once: "Keep preset-only rules that have no evidence in this repo?" Options: keep, flagged `Why: preset`, review on next fine-tune (preset) · drop them now · keep unflagged · Other. (Greenfield has no incidents; flagging is the honest middle.)
- Fine-tune: `Why: preset` lines never cited by a reviewer, post-mortem or user since last run are offered for deletion. Optional ablation (Osmani): "Run one real task without <section>?", default no; cost stated.

### 3.5 Dedupe against README and code

The inner researcher tags each candidate fact "in code / in README / in other doc / nowhere". Only "nowhere" becomes a line; "in other doc" becomes a pointer.

- Question: "Found N lines that README/CONTRIBUTING/code already say. Replace with links?" Options: link (preset) · keep copy · Other. Shown with the matching lines side by side.
- Fine-tune: re-runs the tag. Lines now visible in code (new lint, clear folder, typed contract) are proposed for deletion, with "Checked by" moved to that lint or test.

### 3.6 Ignored-rule signal from review

Markdown-only sources: `review-log.md` entries, structural-fit verdicts that cite IDs, PR review comments the user points at, post-mortems. Counts per ID: cited, violated, waived.

- Setup question: "Record review verdicts by rule ID in review-log.md?" Options: yes, one line per verdict (preset) · no · Other.
- Fine-tune rules: violated ≥2 times → rewrite shorter or climb the ladder (prose → review check → existing lint, ledger C-44); waived ≥2 times → demote to principle or delete; never cited for 2 runs → deletion candidate. Emphasis words are never the fix (Anthropic).

### 3.7 Collapse rarely-read pages into the index

A page is "rarely read" when no routing row, flow profile or review check points at it and no review cited its IDs since last run. Optional evidence: the user's session transcripts or eval runs show no Read of it.

- Question: "<page> isn't routed or cited. Collapse to one index line?" Options: collapse to `one-liner` (preset) · keep page · delete · Other.
- The collapsed line keeps the page's one or two strongest rules inline and a link to the ADR or code that owns the rest.

### 3.8 Progressive disclosure levels

L0 AGENTS.md block (always loaded: pointer, ≤10 routing rows, commands) → L1 `index.md` catalog lines (`summary`, `read_when`) → L2 topic or boundary page → L3 ADR, schema, test, code. A level holds only what the level below can't say in a link. Matches Anthropic just-in-time loading and skills' three tiers (research-frontier).

- Question: none by default (structural). Exposed only as "Put commands in the always-loaded block?" yes (preset) · on a page.
- Fine-tune: lines found at the wrong level are moved (e.g. testing detail in L0 → L2; Gloaguen).

### 3.9 Per-flow loading profiles

A small table (in `index.md` or `docs/architecture/flows.md`, ≤20 lines) that says, per flow and boundary, which pages to load and which never. Briefs and routing rows quote it. Section 4 gives the presets.

- Question: "Use flow loading profiles?" Options: yes, presets from section 4 (preset) · routing rows only · Other. Then per boundary with a page: "For a PR in <B>, load: <pages>. Never: <pages>." Preset filled, confirm.
- Fine-tune: profiles that name deleted pages, or whose sum exceeds the budget, are drift items.

### 3.10 Spec size switch

- Question: "Spec-driven work?" Options: none, use the topic brief for big topics (preset) · change brief per PR, deleted on merge · link an existing SDD tool's folder (OpenSpec/spec-kit/Kiro) · Other.
- Fine-tune: flags spec files that restate architecture pages or code, and archived change folders still routed to agents.

## 4. Flow loading profiles

Principle: a step loads the block, its role's checklist, and only the pages of the boundary it touches. Explore/Plan subagents don't load CLAUDE.md (research-frontier), so the brief must name pages. Sub-agents return 1–2k-token summaries (Anthropic).

| Flow | Load | May load (if the task says so) | Never |
|---|---|---|---|
| Plan | block; `index.md` catalog lines; touched boundary page(s) Owns / Does NOT own + AD-n; topic brief if one exists | ADR the change would cross; quality goals for NFR-heavy changes | testing page, principles, workflow pages, other boundaries' pages, ARCHITECTURE.md per-role summary |
| Implement | block (commands); plan file; touched boundary page; principles rows the plan names | topic brief section by anchor | index, ADR bodies (cite IDs), testing page beyond the boundary's test row |
| Test | block (commands, single-test command); testing page section for the touched boundary (matrix row, speed tier) | known local failures | architecture pages, ADRs, principles |
| Review (structural fit) | `review.md` checklist; AD-n / placement rows cited by the diff's paths via `applies_to`; touched boundary pages | ADR named in the PR's structural delta | testing page (unless the diff is tests), workflow, other boundaries, plan file details |
| PR | workflow/PR page or CONTRIBUTING pointer; the plan's structural delta line | label list | everything else |

How a brief names them (one line each, deep links, IDs not copies):

```text
Read: docs/architecture/boundaries/payments.md (Owns, AD-12, AD-13), docs/architecture/refunds.md#core-specs
Don't read: docs/architecture/testing.md, other boundary pages
Return: ≤1.5k tokens; cite IDs, don't quote pages
```

How to measure that a flow loads only that:
- **Static (setup verify, markdown-only):** sum est. tokens of each profile's listed pages; fail over budget; every listed path exists; every routed page appears in some profile (else collapse candidate).
- **Reader test:** the docs-only subagent gets a task per flow and must name the pages it would load; compare with the profile.
- **Dynamic (evals, "Measuring exploration cost in skill evals"):** from transcripts, count Read calls under `docs/`, doc tokens loaded, pages read outside the profile (leak rate), steps before first relevant source file. Compare no docs / block only / block + profiles. Pass: simple PR ≤2k doc tokens, leak rate ≤1 page, steps not worse than no docs.
- **Optional on fine-tune:** if the user points at session transcripts, the same counts, reported, never stored beyond `review-log.md`.

## 5. Anti-patterns the skill must not produce

- Overviews, directory trees, tech-stack restatements, framework tutorials (Gloaguen; Anthropic "drop architecture and file layout").
- Copies of README, CONTRIBUTING, manifests, schemas or code; code snippets in specs (Marmelab: review doubles).
- A spec, plan or contract longer than the code it describes (Scott Logic 444-line contract).
- Fixed ceremony per change: user stories and acceptance-criteria lists for small fixes (Böckeler 4 stories / 16 criteria).
- Multiple files per change by default (spec + plan + tasks + research + contracts); one brief, opt-in.
- Change specs that stay routed after merge; a second system next to the code (Eisele).
- NFR sections that repeat the architecture's quality goals or say "fast, secure, scalable" with no target.
- Diagrams that restate the table, have >12 nodes, unlabeled edges, or disagree with the rules.
- Emphasis words (MUST, IMPORTANT, ALL CAPS) to fix ignored rules (Anthropic).
- `@import` of pages into CLAUDE.md, or any always-loaded page beyond the block.
- Testing guidance in the always-loaded block (Gloaguen).
- Rules without evidence or "Checked by"; rules added after one incident and never re-checked.
- Generic advice ("write clean code", "follow SOLID") with no repo-specific row.
- "Related pages" lists that invite loading distractors (Chroma); route by `read_when`, not by topic similarity.
- Timestamps, changelogs and history inside pages; history lives in git and ADRs.
- Boundary pages with no local rule; topic pages with fewer than 3 non-inferable lines (use `one-liner`).

## 6. Proposed map tickets or changes

Changes to existing tickets in `map-draft.md`:

- **Evidence gate for presets**: add the `Why:` evidence tag and the "keep preset-only rules flagged" question (3.4); add Chroma's distractor finding and the SDD measurements (section 1) as evidence for demoting spec work to `pointer`.
- **File layout, frontmatter and stable IDs**: add `depth:` (off / pointer / one-liner / page) to frontmatter; add the topic-brief template (≤40 lines) beside topic and boundary pages; decide whether core specs reuse AD-n (proposal: yes for structural rules, plain bullets for behaviour).
- **Workflow pointers or pages**: specs flow = preset `pointer`; opt-in change brief ≤30 lines in PR or tracker, deleted on merge; durable facts move to AD-n, ADR, test or trap line. Resolves "Spec-driven text modelling (T12)" in "Not yet specified".
- **Question-round mechanics**: add one batched "noise" round (depth per topic, docs budget, flow profiles, review logging, spec size) after the topic set; fine-tune re-asks only flagged items.
- **Saved answers and resume**: store depth per topic, budgets, flow profiles, rejected prune/merge suggestions.
- **AGENTS.md block and routing rows**: routing rows point at flow profiles; block holds commands (L0) and nothing a page owns.
- **Structural-fit review contract**: reviewer loads by the review profile only; verdicts cite IDs so 3.6 can count them; `review-log.md` one line per verdict.
- **Rule escalation and retirement on fine-tune**: absorb 3.3 (prune/merge), 3.6 (ignored-rule thresholds: violated ≥2, waived ≥2, uncited 2 runs), 3.7 (collapse into index).
- **Verify step and reader test**: add static profile check (paths, sums vs budget, every page routed) and a reader-test question per flow ("which pages would you load for a PR in B?").
- **Measuring exploration cost in skill evals**: add doc tokens per flow and leak rate (pages read outside profile) to the metrics.
- **Evals with and without the baseline**: add cases: `pointer` vs `page` depth for one topic; profile on vs off for a small PR; heavy spec (spec-kit-like folder) vs topic brief on the same task, measuring tokens, steps and review lines.
- **SKILL.md and references split**: `references/templates/topic-brief.md`; tuning questions in `references/question-presets.md`; prune and collapse rules in `references/fine-tune.md`.

New ticket proposed:

### Noise dials and flow profiles
`wayfinder:grilling`

## Question

Which tuning mechanisms ship as presets (depth dial, budgets with load report, evidence tag, dedupe, ignored-rule counts, collapse, flow profiles, spec size switch), with which thresholds, and where do profiles live (`index.md` section or `flows.md`)?

Context: research-noise.md §3–§4; claims-ledger admission gate, C-24, C-27, C-32, C-44.
Blocked by: File layout, frontmatter and stable IDs; Evidence gate for presets.
