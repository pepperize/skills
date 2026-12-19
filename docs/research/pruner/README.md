# pruner: research synthesis and proposed flow

Status: research done, flow proposed, not yet charted in wayfinder. Formerly `setup-architecture`; now a continuously run flow skill, see `proposals/pruner/fit.md`. Detail lives in the files next to this one:

| File | Holds |
|---|---|
| `decisions.md` | Decisions so far (binding) |
| `research-inner.md` | Prior art from two in-house repos (Repo A, Repo B), lessons from agent use, skill-repo conventions |
| `research-github.md` | Prior art: matklad/rust-analyzer, skill collections, agent-built repos, spec-driven tools |
| `research-web.md` | Vendor guidance, practitioner findings, the ICLR 2026 study on context files |
| `research-frameworks.md` | ISO 42010, ATAM (+ light variants), TOGAF: keep vs drop |
| `research-topics.md` | Topic catalog T0–T35, dependency order, layout, style kits, question presets |
| `research-testing-principles.md` | Testing strategy T24a–f, principles and code style T36–T40 |
| `research-gaps.md` | Blind gap analysis: agent contract, change over time, project types, process gaps |

## Goal

Read this first. Every research file, ticket, brief and review is judged against it. Binding version: `decisions.md` §Purpose.

pruner is an opinionated, language- and harness-agnostic meta skill. It discovers, establishes and continuously improves a project's tailored SDLC architecture, written into the project as three coordinated outputs:

| Output | What it is | Used when |
|---|---|---|
| Baseline | Thin, frozen: architecture, engineering principles, quality gates, working agreements, SDLC flows. Defines how the project works | Every change and every review cites it |
| `/deliver` | Tailored flow skill for ticket-driven work | A ticket is picked up |
| `/unticketed` | Tailored flow skill for hotfixes, ad-hoc, sidecar and very small tasks | Work without the tracker; PR is the record; runs through A2, stops at A3 (decisions.md, round 1) |

The baseline defines how the project works; the two skills operationalize it. Structural-fit review and continuous feedback (structural delta → fine-tune) keep all three aligned as the project evolves.

**Objective:** reduce the total cost of change over the software's lifetime (refining, building, reviewing, fixing, re-fixing, extending), while maintaining architectural integrity, delivery quality and efficient collaboration between humans and agents. Those three are constraints, not trade-offs: a line or step that cuts cost by weakening one of them is rejected.

**Means, not ends:** context engineering (thin pages, routing, `read_when`) is how the baseline cuts exploration cost; structural-fit review is how integrity holds; fine-tune is how the three outputs stay aligned. None of them is the goal on its own.

**Not the goal:** docs for their own sake, onboarding material, a one-off setup, enforcement tooling, a complete architecture description. pruner covers the top level and the important flows, not everything.

### How we know it works

Every claim about the goal stays a hypothesis until one of these measures reads it. Sources: research-cost §1.3–1.4 (DORA rework, review load), Gloaguen (steps, tokens), review-notes §5 (verdict precision).

| Objective | Measure | Read from |
|---|---|---|
| Cost of change | Exploration steps and doc tokens per task; review rounds and fix tries per change; human minutes per change | Evals with and without the baseline; hand-off files |
| Architectural integrity | Structural-fit verdict precision on labelled diffs; drift items per fine-tune; DV-n past their end date | Evals; fine-tune drift table |
| Delivery quality | Checks green before review; fix-of-fix commits and reverts; escaped defects named in post-mortems | `git log`, `Structural-delta:` trailers, post-mortems |
| Collaboration | Resume in another harness or by another person from files alone; questions re-asked; sections confirmed vs bulk-accepted | Evals; saved answers file |

### Research charter

Each research file, ticket and brief answers four questions. A finding that answers none goes to the fog list, not into the skill.

1. **Output:** which one does it serve: baseline, `/deliver`, `/unticketed`, or the feedback loop that keeps them aligned?
2. **Cost:** which cost of change does it lower, and when: before the change (refine, place), during (build, check, review) or after (fix, extend, fine-tune)?
3. **Constraint:** does it keep integrity, quality and collaboration, or trade one away?
4. **Falsifier:** what result would show it doesn't work, and which measure above reads it? Does it hold across languages and harnesses, or is it conditional?

### Research coverage per output

| Output | Research | Thin or missing |
|---|---|---|
| Baseline | `research-topics`, `research-testing-principles`, `research-frameworks`, `research-quality-gates`, `research-security`, `research-glossary`, `research-sociotech`, `research-ops`, `research-noise`, `topic-groups` | Over-built: 41 topics before one prototype (review-notes §3) |
| `/deliver` | `research-flows`, `research-orchestration`, `research-harness-grok-antigravity`, `research-agile`, `research-sdlc`, `research-inner` (Repo A) | Cross-harness resume unverified (orchestration §8) |
| `/unticketed` | `research-flows` §1, §5.2; `research-orchestration` §5 | When ad-hoc work must become a ticket: one rule, no evidence. Ticket: When unticketed work needs a ticket |
| Feedback loop | `research-frontier` (review), `claims-ledger` §Review loop, `research-quality-gates` (review recipe), `research-noise` (pruning), `research-cost` | Re-tailoring `/deliver` and `/unticketed` when the baseline changes: no research yet. Ticket: Keeping baseline and flow skills aligned. Baseline self-edit guard: none (review-notes §4) |
| Objective | `research-cost`, `research-web`, `research-github`, `research-gaps` | No measure of the baseline itself: no fixture repos, run counts or rework metric (research-cost §1.5, review-notes §4). Ticket: Measures for the objective |

Next research, as map tickets (`map-draft.md`): Keeping baseline and flow skills aligned · Measures for the objective (on the frontier) · When unticketed work needs a ticket.

### Shape

Markdown only, no tooling installed, no dependency on other skills. Every choice is a question with a preset as the recommended option. The baseline is the yardstick for a distributed review loop: any reviewer, human or one of many parallel agents, checks a change against it (AD-n, placement table, boundary pages, P-n) and returns a structural-fit verdict without re-deriving the architecture.

## What the studies say works (Gloaguen et al. ICLR 2026, Lulla et al. 2026)

- Write only what the code and README don't say: conventions, rules, rationale, traps, non-functional requirements. Overviews and directory listings didn't reduce exploration steps.
- Name exact commands and tools: agents follow explicit tool instructions reliably.
- Keep testing guidance out of the always-loaded file: removing it cut cost 16–21% with no accuracy loss. It lives on its own page.
- Human-confirmed beats generated: LLM-generated files cost +20–23% for no gain; developer-written did significantly better.
- A good AGENTS.md cut runtime 28.6% and output tokens 16.6% on small PRs (Lulla; correctness not checked).
- File and module pointers were never tested. Our routing is the hypothesis, so the evals measure exploration steps and tokens with and without the baseline.

## Key findings that shape it

1. **Generated context alone doesn't help agents.** LLM-written context files didn't raise success and cost ~20% more; human-written ones helped a little (arXiv 2602.11988). → The user confirms every section; topics are tiered so agents load little.
2. **Keep architecture out of CLAUDE.md/AGENTS.md.** Anthropic now lists it as advice to drop; `@import` doesn't save context. → Separate docs, reached by pointer and deep links in a marked block.
3. **Plain pointers are the only routing that works in both Claude and Codex.** Codex loads nested AGENTS.md only from root to start folder, once. → "Touching X → read Y" lines plus `read_when` frontmatter.
4. **Agent-built repos describe their style in project terms, never as a textbook label.** → Style kits are translated to real folders, names and allowed dependencies.
5. **Nobody does propose-then-apply re-runs, invariants with "checked by", per-boundary test and review guidance, or a reader test.** → That's this skill's edge.
6. **Highest-value agent content is the operating contract**: commands, guardrails, definition of done. → Core topics for every project type.
7. **The catalog is service-shaped.** → Project type is detected first, topics are tagged core / conditional / optional per type.

## Output layout (preset)

```text
ARCHITECTURE.md                     summary per role: developer, reviewer, architect, new joiner, agent  (≤80 lines)
docs/architecture/index.md          primer + bird's-eye view + one mermaid diagram + boundaries + where next (≤80)
docs/architecture/<topic>.md        one topic each: rules, structure, quality, testing, principles, … (≤80)
docs/architecture/boundaries/<b>.md one page per boundary that meets 2+ split criteria (≤80)
docs/adr/NNNN-*.md                  ADRs, MADR-style, superseded not edited (≤60)
docs/architecture/quality-gates.md  gate policy only: gates, lanes, ratchets; links commands (≤40)
docs/development/index.md           daily commands: build, lint, format, test, run, ci-watch, cleanup (≤40)
docs/development/setup.md           one-time setup; never routed from the block (≤40)
docs/development/branches.md        branch name, worktree path, cleanup after merge (≤30)
docs/development/<task>.md          only when a task needs >3 lines of detail (≤40)
docs/workflow/<flow>.md             only when no existing doc owns the flow (≤30)
AGENTS.md / CLAUDE.md               marked block: 1 pointer + ≤10 relative links (≤13 lines); other lines split into docs/ on a yes
```

Round 2 (decisions.md): commands moved to `docs/development/`, fat vendor files split by topic into `docs/` with relative links, a `ci` phase (watch, fix after CI, re-review) in both flows, and branch, worktree and cleanup rules.

Every page: frontmatter (`summary`, `read_when`, `applies_to`, `boundary`, `status`, `verified_against`), a "For:" role line, an "Up:" link. Stable IDs: `B-x` boundaries, `AD-n` invariants (Statement / Rationale / Implications / Checked by), `DV-n` deviations, `P-n` principles.

## Topic tiers

- **Core, every project type:** doc inventory, purpose and quality goals, style, boundaries and codemap, dependency rules (AD-n), layout and placement, commands, agent guardrails, testing strategy and definition of done, principles, ADRs, routing and agent wiring, maintenance. Secure-coding defaults are core whenever an edge or datastore is detected (proposed, research-security §3).
- **Conditional, by detected type:** DDD contexts and glossary, data and lifecycle/privacy, integrations and contracts, release and compatibility (libraries, CLIs, mobile, APIs), delivery and rollout, runtime flows, observability, trust boundaries and threat model, compliance scope, migration as-is/to-be, accessibility, generated/vendored code map, parallel-work hazards.
- **Workflow pointers:** research, review, commit/push/PR, labels (`area:<boundary>`), post-mortem, specs. Link an existing owner doc; otherwise write a short `docs/workflow/` page from the preset.
- **Out:** tool and CI setup, runbooks, generated API docs, linter-enforced style, end-user docs, roadmap, secrets, enterprise architecture.

## Proposed flow

```mermaid
flowchart TD
  A[Start] --> B{Existing docs?}
  B -- none --> S[Setup mode]
  B -- skill markers --> F[Fine-tune mode]
  B -- foreign docs --> M[Adopt: inventory, map, link]
  M --> S
  S --> R1[Project researcher subagent:<br/>type, build units, boundaries,<br/>tests, commands, conventions]
  F --> R1
  R1 --> R2[Outer researcher subagent:<br/>style kits and practice for<br/>this type and stack]
  R2 --> T[Propose topic set<br/>core / conditional / optional]
  T --> Q[Question rounds in dependency order<br/>preset first, low-stakes batched]
  Q --> D[Show draft section]
  D -- adjust --> Q
  D --> W[Write pages, markers, AGENTS.md block]
  W --> V[Verify: paths, links, budgets,<br/>diagram vs table, reader test]
  V -- fails --> Q
  V --> O[Report: written, skipped, fog, not read]
```

Steps:

1. **Detect mode.** No architecture docs → setup. Skill markers present → fine-tune. Other docs (single arc42 file, wiki, mkdocs) → adopt: inventory, propose keep / link / move per doc, never rewrite unasked. A saved answers file lets a run resume or target one topic.
2. **Project research (subagent).** Project type, build units, reference graph, boundary candidates with evidence, test projects and frameworks, commands, existing standards, hot spots, generated code. Huge repos: sample within a budget and list what wasn't read. In fine-tune it also produces the drift table: doc says / repo shows / proposed fix.
3. **Outer research (subagent, light).** Only for what the skill's built-in style kits don't cover: the stack's idioms, the project type's practice. Cited, short.
4. **Propose the topic set.** One multi-select question: core topics pre-checked, conditional ones by detected type. Fine-tune can also prune topics.
5. **Question rounds, in dependency order.** Purpose → quality goals → style → boundaries → rules → placement → domain topics → deviations → testing → principles → ADRs and workflow → routing. One structured question per topic, preset first with its evidence, 1–3 alternatives, "Other". Questions the repo already answers become a confirmation; low-stakes ones are batched (up to 4 per call). A changed upstream answer re-opens everything below it.
6. **Draft, then write.** Show each section before writing. Write pages with frontmatter, budgets, generated-section markers, stable IDs, and the AGENTS.md/CLAUDE.md marked block.
7. **Verify.** Mechanical checks (paths exist, links resolve, budgets hold, sampled imports follow the rules, diagram matches the table, marker block intact) and a reader test: a fresh subagent with only the docs answers "where do I add X / may A depend on B / where do tests for Y go / what does a reviewer check for Z". Failures loop back to the matching topic.
8. **Report.** What was written, what was skipped, the "not yet documented" fog, what wasn't read.

### Fine-tune mode as a mini-ATAM

Inputs: existing docs, the code, the last `review-log.md` entry, post-mortems and ADRs since then. Rounds: confirm drivers and quality goals → re-rate scenarios → walk the drift table → findings with file evidence → group risks into themes. Only drifted topics are asked again, with "Keep as is". Output: a dated `review-log.md` entry (drift, risks / non-risks, tradeoff points, themes) plus edits applied only on the user's yes. "No change" is a valid result.

### Loops

- **Inner loop:** question → draft → adjust, per topic.
- **Verify loop:** reader test or mechanical check fails → back to that topic.
- **Outer loop:** re-run fine-tune after structural PRs, ADRs or post-mortems. A post-mortem's structural fix becomes an ADR, a newly found trap a line on the boundary page.

## Skill packaging (skill-repo conventions)

```text
pruner/
  SKILL.md                     flow, modes, rules (≤500 lines; frontmatter name + description with "Use when… / Do not use…")
  agents/openai.yaml           short_description, default_prompt with $pruner
  references/topics.md         catalog: per topic detect / ask / write / drift / greenfield / budget
  references/question-presets.md
  references/style-kits.md     layered, clean/onion, hexagonal, DDD, modular monolith, microservices, vertical slice, event-driven, MVVM/MVC
  references/testing-principles.md
  references/fine-tune.md      drift table, mini-ATAM rounds, review-log format
  references/templates/        ARCHITECTURE.md, index.md, topic page, boundary page, ADR, workflow page, AGENTS.md block
evals/cases/pruner-*  promptfoo cases (see below)
```

Eval ideas: greenfield with no code; existing repo with no style stated; contradicting dependency edge; no-op re-run; narrow routing (GraphQL + service task loads no DB page); existing human text preserved; existing standards doc linked, not duplicated; library-type repo gets no runtime topics.

## Open decisions for wayfinder

Tracked in [`map-draft.md`](map-draft.md), the source of truth: one ticket per open decision, with wiring and frontier.

Open security questions (research-security §13, each also on its map ticket):

1. T19a secure-coding defaults core whenever an edge or datastore is detected, or conditional with a stronger preset? (Core and conditional topics per project type)
2. May a project grep count as a `mechanical` "Checked by" when no analyzer exists, or is that installing tooling? (Command contract and quality gates)
3. Unknown-field rejection strict by default, or tolerant where public contracts exist? (Secure-coding defaults preset)
4. Critical holes found at setup: dated DV-n, or always a `security-fix` ticket? (Secure-coding defaults preset)

## Research round 2

| File | Gist |
|---|---|
| `claims-ledger.md` | Every adopted element with source, strongest critic, evidence, verdict (core preset / preset / opt-in / reject); demotions, eval hooks, admission gate |
| `research-noise.md` | Bloat evidence, just-enough topic brief, tuning dials (depth, budgets, pruning), per-flow loading profiles |
| `research-sdlc.md` | SDLC phases diffed against the baseline: owns / points to / ignores; ranked gaps; first autonomy-ladder sketch |
| `research-agile.md` | DoR, DoD, acceptance criteria, refinement and sizing for agents; A0–A3 ladder with facts F1–F9; supersedes research-sdlc where they differ |
| `research-quality-gates.md` | Quality-gates table (check, command, CI job, lane, ratchet), command contract per flow step, vertical-flow review recipe |
| `research-frontier.md` | Frontier-lab and vendor guidance on context, routing, multi-agent review and fine-tune |
| `research-security.md` | Secure-coding defaults: SQL/ORM escape hatches, ingress validation at the border, crypto choices, bounded queries; T19a core when edge or datastore; claims SEC-1–SEC-14 |
| `research-flows.md` | Flow pool and cross-harness flow skills |
| `research-orchestration.md` | Orchestrator model: who owns a running flow, HITL vs AFK phases |
| `research-ops.md` | Operations contract: monitoring, rollback, post-mortem |
| `research-glossary.md` | Two pages: domain GLOSSARY.md + engineering `docs/architecture/terms.md`; core 12 terms; a "change type honest" review check; claims G-1–G-6 |
| `research-cost.md` | Cost of change; a 25-topic Pareto core set for the first run (about 8–10 question rounds); caps: 3 fix tries per check, 2 review rounds; claims CC-1–CC-8 |
| `research-sociotech.md` | Conway and ownership: owner column per boundary, agents never owners, read-only divergence report D1–D6, tiers by team size; claims S-1–S-13 |
| `research-harness-grok-antigravity.md` | Grok Build (renamed Cursor) and Antigravity rows for the capability matrix. Grok's Agents Window cleanup deletes `git worktree add` worktrees, a risk for hand-off files; Antigravity reads `.agents/skills` but has no manual-only flag; only `.agents/handoff/` may be git-ignored |

## Consolidation and review

| File | Holds |
|---|---|
| `map-draft.md` | Wayfinder map draft, 48 tickets, wiring checked (no dangling titles, no cycles, frontier matches) |
| `claims-ledger.md` | 119 claims with unique IDs (C-1–C-78, G-1–6, CC-1–8, S-1–13), critics, admission gate, demotions, eval hooks, ID history |
| `topic-groups.md` | 10 topic groups, phase matrix, question order, layout |
| `review-notes.md` | Independent review of the research: purpose, v1 cut, gaps, map shape, open questions. Its cuts and merges are not applied |
| `followers/` | Follower notes kept as received (`notes-1-no-access.md`, `notes-2-own-pass.md`, `notes-3-reassessment.md`) and `lead-review.md`, which checks each against the research. Not binding |
| `review-notes-2.md` | Second independent pass, same questions; mostly overlaps `review-notes.md`, `decisions.md` wins where they differ |
| `proposals/` | External proposals kept as received, each with a `fit.md`: sdlc-architect, pruner (open questions in `pruner/fit.md` §7, `pruner/challenge.md`; governance vision in `pruner/governance.md`, fit in `pruner/governance-fit.md`, decided 2026-12-14) |
| `briefs/validate-open.md` | Self-contained prompt for other agents to challenge the design |

Open conflicts: seven near-duplicate claim pairs remain as "Open conflict: …" lines for their tickets to settle (CC-6/C-70, C-50/C-18, S-7/C-36, C-73/C-76/C-59, C-68/C-45, CC-7/C-43, G-1/C-1). Settled conflicts are in `decisions.md`; their tickets say "Decided".

## Prior art: taken over and still to adopt

Taken over:

| Source | Taken |
|---|---|
| matklad / rust-analyzer | Codemap + invariants + cross-cutting shape; only stable facts; inline invariant markers per boundary; name code symbols, link only docs |
| mattpocock `setup-*`, superpowers brainstorming | Research first, one decision per question, recommendation first, approval before writing |
| mattpocock wayfinder | Index, not store: one fact, one home; "Not yet documented" fog list |
| Anthropic doc-coauthoring | Reader test with a fresh subagent |
| ECC codebase-onboarding / module-governance | "I want to… → look at…" table; a boundary page only when it adds a local rule |
| agentic-development ad-architecture / ad-drift | Mode from file state; drift as "doc says X, code says Y" |
| harmonize-docs, birdview | Split criteria for boundary pages; stable IDs so re-runs compare |
| BMAD | AD-n with binds / prevents / rule |
| OpenClaw, CodexBar, beads | `summary` / `read_when` frontmatter; "touching X → read first" rows |
| AGENTS.md spec, Codex/Claude loading | Pointer + deep links in a marked block, no `@import` |
| arc42, C4, MADR | Section menu, container-level diagram, ADR format |
| Boundary tools | Detected as evidence, linked as "Checked by", never installed |

Still to adopt (goodies):

1. **No incident, no rule; deletion test** (OpenClaw): a rule earns its line only if it prevents a real mistake and removing it would change agent behaviour. The main guard against bloat.
2. **Owns / Does NOT own** per boundary (FastRender): two lines that settle most placement questions and most structural-fit verdicts.
3. **Structural delta per PR** (OpenSpec ADDED / MODIFIED / REMOVED): each PR states "structural delta: none", or names the AD-n, boundary or placement row it touches. Distributed reviewers check the claim against the baseline, and a non-empty delta triggers a fine-tune.
4. **"Obey every rule literally, still fits?"** (BMAD review): a review check that two boundaries following all rules still integrate.
5. **Record a rejected proposal as an ADR** (mattpocock improve-codebase-architecture): fine-tune doesn't re-suggest what the team already declined.
6. **Hot-spot scoping** (`git log` frequency): which boundaries get pages and what a re-run looks at first.
7. **Change threshold on re-run** (ECC update-codemaps): above ~30% changed lines, show the whole diff and ask once more.
8. **Trace one request** (ECC onboarding): the project researcher follows one real flow end to end to find boundaries by evidence, not folder names.
9. **One source for agent files** (beads): CLAUDE.md is a symlink to, or a one-line import of, AGENTS.md, so the marked block lives once.
10. **Load modes as frontmatter** (Kiro always / fileMatch / manual / auto, Copilot `applyTo`): `applies_to` globs let harnesses that support path rules load a page automatically.
11. **llms.txt link-with-note format** for "where next" lists: `[page](path): one-line note`.
12. **Token budget per task** as a design target: a simple PR should load the AGENTS.md block plus one or two pages, about 2k tokens of docs at most. Evals measure it.
