# pruner: research synthesis and proposed flow

Status: research done, flow proposed, not yet charted in wayfinder. Renamed from `setup-architecture` to `pruner` (2026-12-11); now a continuously run flow skill, see `proposals/pruner/fit.md`. Detail lives in the files next to this one:

| File | Holds |
|---|---|
| `decisions.md` | User decisions so far (binding) |
| `research-inner.md` | Prior art from two in-house repos (Repo A, Repo B), agent chats, pep skill-repo conventions |
| `research-github.md` | Prior art: matklad/rust-analyzer, skill collections, agent-built repos, spec-driven tools |
| `research-web.md` | Vendor guidance, practitioner findings, the ICLR 2026 study on context files |
| `research-frameworks.md` | ISO 42010, ATAM (+ light variants), TOGAF: keep vs drop |
| `research-topics.md` | Topic catalog T0–T35, dependency order, layout, style kits, question presets |
| `research-testing-principles.md` | Testing strategy T24a–f, principles and code style T36–T40 |
| `research-gaps.md` | Blind gap analysis: agent contract, change over time, project types, process gaps |

## What the skill is

An opinionated, language-agnostic meta skill for thin, focused context engineering. It assembles and tailors an architecture (style, boundaries, rules, testing, principles) into the project's own markdown docs, for a new or an existing project, and re-runs to fine-tune them. Markdown only, no tooling installed, no dependency on other skills. Every choice is a question with the user's preset as the recommended option.

Its result is a **discovery that sets a baseline and freezes topics**: rules, locations and flows. Agents get pointed to the right page and folder instead of scanning the codebase, which makes their work cheaper. It covers the top level and the important flows, not everything.

The frozen baseline is also the yardstick for a **distributed review loop**. Any reviewer, human or one of many parallel review agents, checks a new change against it (AD-n rules, placement table, boundary pages, P-n principles) and returns a structural-fit verdict without re-deriving the architecture. The structural-fit checklist is a core output.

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
docs/workflow/<flow>.md             only when no existing doc owns the flow (≤30)
AGENTS.md / CLAUDE.md               marked block: 1 pointer + ≤10 deep links (≤13 lines)
```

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

## Skill packaging (pep conventions)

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
