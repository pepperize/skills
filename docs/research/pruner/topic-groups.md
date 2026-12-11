# pruner: topic groups

Every topic the skill covers, deduped, grouped, tiered and tied to flow phases, pages and map tickets.

Inputs: `decisions.md` (binding; labels opt-in), `map-draft.md` (36 tickets), `claims-ledger.md` (verdicts, admission gate), `research-topics.md` (T0–T35, §4 order), `research-testing-principles.md` (T24a–f, T36–T40), `research-gaps.md`, `research-quality-gates.md`, `research-agile.md`, `research-sdlc.md`, `research-noise.md`, `research-flows.md`, `research-ops.md`.

Legend
- **Tier**: `core` always written · `preset` option 1, user may drop · `cond` preset only when the project type is detected · `opt-in` offered, **off by default** · `reject`. Verdicts follow the ledger; decisions.md wins where they differ.
- **Types**: all · svc (deployed service/API) · lib · cli · fe · mob · fw (firmware) · data · iac · mono (monorepo/polyglot) · legacy · reg (regulated) · ddd · multi-team. `green` notes greenfield behaviour.
- **Phases**: refine, plan, impl, test, check, review, PR, verify, operate (= observe, incident, post-mortem). Plain = load; `m:` = may load; none listed = never.
- **Ticket**: map-draft title. `(proposed)` = proposed in a research file, not in the map yet. `none` = no ticket.

## 1. Dedupe

Merged before grouping. Left column wins.

| Kept as | Merged in |
|---|---|
| Command contract and quality-gates table (G5) | gaps #1, ledger C-2 (command part), C-48, T34 commands |
| One lane vocabulary (G5) | T24d speed tiers, quality-gates §3 lanes |
| Per-flow command lines in the block (G10) | C-50, quality-gates §5, flows "Commands: dev/test/review lines" |
| DoD rows D-n + O-n per change type (G7) | gaps #3, C-2 (DoD part), research-sdlc §2, research-agile §7, research-ops O1–O8 |
| Structural-fit checklist (G6) | T28, C-35, test checks §2.7, C-51 suppression/ratchet, sdlc gaps 6–7 (new dependency, test weakening), ops "evidence block present" |
| Guardrails / do-not-edit (G10, rows in G2) | gaps #2, #12 (generated map), C-3, T7 "Do not edit" |
| Errors question (G3 T39) | T17 (asked once; G4 row links it) |
| Labels (G7, opt-in) | T31 label preset, C-26, research-agile §4, sdlc label taxonomy |
| Post-mortem (G9) | T32, C-45, flows `post-mortem`, ops §10 |
| Research notes (G8 T33) | flows `spike` |
| Spec size switch + topic brief (G4) | T12 spec part, C-27, noise §2, §3.10 |
| Boundary `status` key (G2) | gaps #8 lifecycle, sdlc maintenance/decommission rows |
| Quality goals with "guarded by" (G1 T2) | gaps #18 fitness functions, sdlc NFR row |
| Parallel-work hazards (G5 row, G7 WIP) | gaps #13, agile §2.4, testing T24d note |
| Flow loading profiles (G10) | noise §3.9/§4, flows phase "Loads" column, quality-gates "Run" column |
| Observability conventions (G9) | T18, sdlc ops row (never-log, correlation id) |
| Deployment and rollout (G9) | T20 deployment part, gaps #5, ops §3 rollback |

Conflicts settled: labels opt-in (decisions.md) over research-topics §10 T31 preset. Workflow pages opt-in (C-25) over research-topics T30–T34 stubs. Layout per decisions.md (index = primer, ARCHITECTURE.md = per-role summary) over research-topics §5 (index = catalog); catalog home stays open. `testing.md` ≤80 over ≤40. Quality goals and principles `preset`, not core (ledger demotions). Post-mortem moves from "Workflow pointers or pages" to the proposed "Incident and post-mortem flows" (research-ops §16).

## 2. Groups

Ten groups plus G0, the skill's own governance, which no flow phase loads.

### G0 Docs governance

| ID | Topic | Purpose | Tier | Types | Page | Phases | Ticket |
|---|---|---|---|---|---|---|---|
| T0 | Doc inventory and doc home | One owner per fact; reuse the existing doc host | core | all | none (owner map) | – | Entry file and page catalog home |
| G0.1 | Adopt foreign docs | Keep, link, move or merge; never rewrite unasked (C-31) | core | all with docs, legacy | none | – | Adopting existing docs |
| G0.2 | Owned pages vs marked blocks | Re-runs don't clobber human text | core | all | markers on every page | – | Owned pages or marked blocks |
| G0.3 | Topic tiers by project type | Propose only topics the detected type needs (C-13) | core | all | none | – | Core and conditional topics per project type |
| G0.4 | Frontmatter, IDs, doc language | `summary`/`read_when` core; `applies_to`/`status`/`verified_against`/`depth` preset; B-/AD-/DV-/P-/D-/O- IDs (C-20, C-21) | core + preset | all | every page | via catalog | File layout, frontmatter and stable IDs |
| G0.5 | Admission gate, `Why:` tag, dedupe | Every line non-inferable, prevents a mistake, cheap, checkable (C-1, C-32) | core | all | every page | – | Evidence gate for presets |
| G0.6 | Depth dial | off / pointer / one-liner / page per topic | preset | all | frontmatter `depth` | – | Depth dial and docs budgets |
| G0.7 | Budgets and load report | Page ≤80, brief ≤40, task ≤2k tokens (C-24) | core | all | index footer; setup report | – | Depth dial and docs budgets |
| T35 | Precedence, maintenance, fog | Code > ADR > page > gist; "Not yet documented" ≤5 (C-14 preset) | core (precedence); preset (fog) | all | index footer | – | Verify step and reader test (fog); none (precedence) |
| G0.8 | Baseline freeze and drift | Frozen IDs, rows, baseline-file list; drift table (C-41); baseline read from base branch; gardening (C-46) | core; preset (gardening) | all | fine-tune report | – | Baseline freeze and drift contract |
| G0.9 | Rule ladder and retirement | Prose → review check → existing lint; declined → ADR (C-43, C-44 propose only) | preset | all | fine-tune report, ADR | – | Rule escalation and retirement on fine-tune |
| G0.10 | Pruning and collapse | Merge, delete or collapse unrouted, uncited pages | preset | all | fine-tune report | – | Page pruning and collapse on fine-tune |
| G0.11 | Saved answers | Resume, one topic, replay on fine-tune (C-34) | preset | all | `.pruner.yml` | – | Saved answers and resume |
| G0.12 | Mini-ATAM rounds | Drivers, scenarios, risks in `review-log.md` (C-42) | opt-in (off) | svc, reg | `review-log.md` | – | Baseline freeze and drift contract |
| G0.13 | Auto-proposing stop hook | (C-47) | reject | – | – | – | – |

### G1 Orientation

| ID | Topic | Purpose | Tier | Types | Page | Phases | Ticket |
|---|---|---|---|---|---|---|---|
| T1 | Purpose, context, non-goals | Stops invented features; context diagram | core | all; green from pitch | `index.md` primer + diagram | m: plan | Core and conditional topics per project type (tier only) |
| T2 | Quality goals, "guarded by" | Tie-breaker; NFRs that bind structure (C-11) | preset | svc, reg; lib may skip | `quality.md` | m: plan, review | Core and conditional topics per project type (tier only) |
| T3 | Constraints | Stops alternative stacks and runtimes | preset | all | `quality.md` | m: plan | Core and conditional topics per project type (tier only) |
| T4 | Style and strategy (4 axes, T4b deploy unit, T4c DDD) | Style in project terms (C-5); activation sentence; ADR 0001 | core | all; green recommends | style line in block + `index.md`; rationale in `quality.md` | block only (G10) | Style-kit depth; Greenfield path |
| T26b | Role summaries and reading paths | What each role reads (C-16, out of agent routing) | preset | all | `ARCHITECTURE.md` | – | Entry file and page catalog home |

### G2 Structure

| ID | Topic | Purpose | Tier | Types | Page | Phases | Ticket |
|---|---|---|---|---|---|---|---|
| T5 | Boundaries, Owns / Does NOT own | Router and unit of scoping (C-6) | core | all (iac: stacks; mono: packages) | `index.md` table; `boundaries/<b>.md` | refine, plan, impl, review; m: verify, operate | File layout, frontmatter and stable IDs |
| T5b | Boundary page split rule | Page only on 2+ criteria or a local rule (C-17) | core | all | `boundaries/` | – | File layout, frontmatter and stable IDs |
| T8 | Placement and naming | "Add X → put it in Y" (C-7) | core | all | `structure.md#placement` | plan, impl, review | File layout, frontmatter and stable IDs |
| T7 | Build units, do-not-edit paths | What builds what; never-edit paths (no tree: C-1) | preset | all | `structure.md` | m: impl | Core and conditional topics per project type |
| G2.1 | Generated and vendored code map | Never hand-edit generated files (gaps #12) | cond | codegen, mono, lib | `structure.md#do-not-edit` | impl | Core and conditional topics per project type |
| G2.2 | Boundary status, as-is / to-be | Don't extend legacy or retiring areas (gaps #8) | cond | legacy, migration | frontmatter `status` | plan; m: impl | File layout, frontmatter and stable IDs |
| G2.3 | Monorepo and polyglot shape | Per-package pages, affected-only commands | cond | mono | `boundaries/<pkg>.md` | – | none |
| T29 | Ownership | Whom to ask; owner column → CODEOWNERS | opt-in (off) | multi-team | `index.md` column | m: review | Core and conditional topics per project type (tier only) |

### G3 Rules and decisions

| ID | Topic | Purpose | Tier | Types | Page | Phases | Ticket |
|---|---|---|---|---|---|---|---|
| T6 | Dependency rules, AD-n invariants | The yardstick a diff is judged against (C-4) | core | all; green "Checked by: review" | `rules.md`; local AD-n on boundary pages | plan, impl (cited), review; m: refine | One rule list or P-n beside AD-n |
| G3.1 | N/N-1 compatibility AD-n class | Expand/contract, message schemas, client skew | cond | svc with migrations or messages, mob | `rules.md` | plan, review | Core and conditional topics per project type |
| T23 | Deviations, risks, debt (DV-n) | Don't fix accepted deviations or copy bad ones | core; `debt.md` opt-in past 8 rows | all; green risks only | `rules.md#deviations` | review; m: plan | One rule list or P-n beside AD-n |
| T25 | ADRs | Stop re-litigating; supersede, never edit (C-10) | core | all | `docs/adr/` | m: plan, review | File layout, frontmatter and stable IDs |
| T36 | Wiring and composition (P-n) | One way objects are built and shared | preset (C-9) | all with DI | `principles.md#wiring` | impl, review | Testing and principles presets |
| T37 | Design principles shortlist | Extract vs repeat, as the team would | preset | all | `principles.md` | impl, review | Testing and principles presets |
| T38 | Logic shape (A linear / B polymorphic / C functional) | Settles the most argued review topic | preset | all | `principles.md#logic-shape` | impl, review | Testing and principles presets |
| T39 | Errors, state, immutability | Throw, return or swallow; mutate or not | preset | all | `principles.md#errors` | impl, review | Testing and principles presets |
| T40 | Code style beyond the formatter | Match surrounding code; formatter owns format | preset; `code-style.md` only >25 lines | all | `principles.md#code-style` | impl; m: review | Testing and principles presets |

### G4 Domain and behaviour

| ID | Topic | Purpose | Tier | Types | Page | Phases | Ticket |
|---|---|---|---|---|---|---|---|
| T9 | Glossary | Stops synonyms; link existing | cond | ddd, non-obvious domains | `GLOSSARY.md` pointer | m: impl, review | Core and conditional topics per project type (tier only) |
| T10 | Bounded contexts, context map | Where terms change meaning | cond | ddd, modular monolith, micro | `boundaries/` or `index.md` map | m: plan | same |
| T11 | Domain model, states | Which aggregate guards which rule | cond | rich domains | `boundaries/<b>.md` | m: plan, impl | same |
| T13 | Runtime flows | Which boundaries a feature crosses | cond | svc, data | `boundaries/<b>.md` | m: plan | same |
| T14 | Data and persistence | Store ownership, migration rule | cond | stateful | `boundaries/<b>.md` or `topics/persistence.md` | m: plan, impl, review | same |
| G4.1 | Data lifecycle and privacy | PII, retention, deletion (gaps #6) | cond | user data, reg | `topics/` brief | m: plan, review | Evidence gate for presets |
| T15 | Integrations, failure modes | Adapter behaviour when the other side fails | cond | externals | `topics/integrations.md` | m: plan, impl, operate | Core and conditional topics per project type (tier only) |
| T16 | API, event, CLI contracts | What consumers rely on | cond | svc, lib, cli | `topics/contracts.md` | m: plan, review | same |
| G4.2 | Release and compatibility policy | Semver, deprecation, supported versions (gaps #4) | cond | lib, cli, mob, public API | `topics/` brief | m: plan, review | Evidence gate for presets |
| T17 | Errors and resilience (cross-layer row) | Links T39; retry and idempotency rules | preset | all | `cross-cutting.md` | m: impl, review | Core and conditional topics per project type (tier only) |
| T19a | Secure-coding defaults | ≤6 rows per detected surface: SQL escape hatches and identifiers, ingress validation at the border, authz per object, limits, crypto/secrets, agent rows (research-security §3–§5) | core when edge or datastore | svc, fe, data; reduced set for lib, cli | `cross-cutting.md` + `principles.md`, own `security.md` when rows outgrow them | impl, review; m: plan | Secure-coding defaults preset |
| T19b | Trust boundaries, threat model | Trust-boundary table; threat model linked (gaps #10) | cond | >1 trust zone | `security.md` or `cross-cutting.md` | m: plan, review | Core and conditional topics per project type |
| G4.3 | Compliance scope | Regulated folders carry extra rules (gaps #7) | cond | reg | boundary frontmatter + `cross-cutting.md` | m: plan, review | Evidence gate for presets |
| G4.4 | Dependency policy | Who approves new deps; new dep = delta (gaps #11) | preset | all; lib, reg | `cross-cutting.md` | m: review | Evidence gate for presets |
| G4.5 | Cross-cutting catch-all | Time, money, IDs, idempotency, tenancy, jobs (gaps #9) | cond | per finding | `cross-cutting.md` | m: impl | Core and conditional topics per project type |
| T21 | Performance, caching | Hot paths with targets | opt-in (off unless T2 ranks it) | svc | `cross-cutting.md` | m: impl | same |
| T22 | i18n / l10n | Where strings and formats live | opt-in (off unless resources found) | fe, mob | `cross-cutting.md` | m: impl | same |
| G4.6 | Accessibility | Design system, WCAG level (gaps #15) | cond | fe, mob | `cross-cutting.md` | m: impl, review | same |
| T12 | Diagram notation | One Mermaid diagram; table wins (C-12) | preset | all | `index.md` line | – | File layout, frontmatter and stable IDs |
| G4.7 | Topic brief | ≤40 lines: visual, core specs, NFRs, traps (noise §2) | preset for big topics | all | `topics/<topic>.md` | m: plan, impl | File layout, frontmatter and stable IDs |
| G4.8 | Change brief per PR | ≤30 lines in PR or tracker, deleted on merge | opt-in (off) | all | PR / tracker | m: plan | Workflow pointers or pages |
| G4.9 | SDD tool folder link | OpenSpec / spec-kit / Kiro mapped to B-x (C-27) | opt-in (off) | repos with SDD | `index.md` pointer | m: plan | Workflow pointers or pages |

### G5 Quality gates and testing

| ID | Topic | Purpose | Tier | Types | Page | Phases | Ticket |
|---|---|---|---|---|---|---|---|
| G5.1 | Quality-gates table | Check → command → CI job → lane → threshold → speed → flow → AD-n (C-48) | core | all; green `(planned)` | `quality-gates.md` | check; m: plan, review, verify | Command contract and quality gates |
| G5.2 | Runner task name as check ID | "Checked by" cites task names (C-49) | preset | all | `quality-gates.md` | check, review | Command contract and quality gates |
| G5.3 | Lanes and time budgets | edit / pre-commit / pre-push / PR / nightly (C-53) | preset | all | `quality-gates.md#lanes` | check, test | Command contract and quality gates |
| G5.4 | Gating vs advisory, ratchets | Growth or loosening = structural delta (C-51) | core (gating line); preset (ratchet) | all | `quality-gates.md` | check, review | Command contract and quality gates |
| G5.5 | Missing checks as fog | Only with a found trap (C-54) | preset | all | `index.md` fog | – | Command contract and quality gates |
| T24 | Testing matrix per boundary | Where a test goes, what it may touch (C-8) | preset (own page, never L0) | all with tests | `testing.md#matrix` | test; m: impl (row only), verify | Testing and principles presets |
| T24a | Test shape | Pyramid / trophy / honeycomb per boundary | preset | all | `testing.md#shape` | test | Testing and principles presets |
| T24b | School and doubles | Classicist preset; fake only unmanaged edges | preset | all | `testing.md#doubles` | test; m: review | Testing and principles presets |
| T24c | Test style and naming | One pattern, majority detected | preset | all | `testing.md#style` | test | Testing and principles presets |
| T24e | Flaky tests, data, known failures | No "rerun until green" | preset; off if nothing found | integration-tested | `testing.md#flaky` | test, check | Testing and principles presets |
| T24f | TDD and coverage stance | Test first for rules and fixes; coverage no target | preset; mutation line opt-in (only if configured) | all | `testing.md#tdd` | test; m: impl | Testing and principles presets |
| G5.6 | Parallel-work hazards | Shared test DBs, fixed ports | cond | integration-tested | `testing.md#lanes` | check | Definition of Done and Ready per boundary |
| G5.7 | No-tests fallback | First safety net; build + run + manual check | cond | repos without tests | `testing.md` | test, check | Testing and principles presets |

### G6 Review and structural fit

| ID | Topic | Purpose | Tier | Types | Page | Phases | Ticket |
|---|---|---|---|---|---|---|---|
| T28 | Structural-fit checklist (≤8) | Distributed review yardstick, cites IDs (C-35) | core | all | `review.md` | review; m: verify | Structural-fit review contract |
| G6.1 | Vertical-flow recipe (≤15 lines) | Entry → layers → data on the diff (C-52) | core | all | `review.md#recipe` | review | Reviewer fan-out and vertical-flow recipe |
| G6.2 | Structural delta line | none / placement / AD-n / boundary (C-37) | preset | all | PR body | plan, PR; m: review | Structural-fit review contract |
| G6.3 | Pre-coding fit contract | (C-37) | opt-in (off) | all | `plan.md` | m: plan | Structural-fit review contract |
| G6.4 | Check triple test | Trigger / safe counterexample / unrelated (C-40) | preset | all | setup verify | – | Structural-fit review contract |
| G6.5 | Obey-literally check | (C-38) | opt-in (off) | cross-boundary | `review.md` | m: review | Structural-fit review contract |
| G6.6 | Fan-out, verifier, single writer, ≤2 rounds | (C-36) | preset | all | `review.md` | review | Reviewer fan-out and vertical-flow recipe |
| G6.7 | Review checks per harness | Linked `review.md` (C-39); Copilot inline opt-in | preset; opt-in (Copilot) | all | REVIEW.md, Codex rules, BUGBOT.md links | review | Where review checks live per harness |
| G6.8 | Verdict record | PR comment with IDs, trailer, `review-log.md` line (noise §3.6) | preset | all | `review-log.md` | – (written in review, read by fine-tune) | Review verdict record and evidence harvest |

### G7 Working agreements

| ID | Topic | Purpose | Tier | Types | Page | Phases | Ticket |
|---|---|---|---|---|---|---|---|
| G7.1 | DoR R1–R8 | Gate into `ready-for-agent` only | preset | all ticketed | `workflow-agreements.md#definition-of-ready` | refine, plan | Definition of Done and Ready per boundary |
| G7.2 | Acceptance criteria → named check | AC as test names, G/W/T only with a precondition | preset | all ticketed | same page | refine, plan, verify | Definition of Done and Ready per boundary |
| G7.3 | DoD D1–D5 + change-type rows | Evidence + Checked by per row (C-2) | core | all | `workflow-agreements.md#definition-of-done` | verify; m: plan | Definition of Done and Ready per boundary |
| G7.4 | Per-boundary DoD rows | Only where a trap exists | cond | boundaries with traps | boundary page | verify | Definition of Done and Ready per boundary |
| G7.5 | Ops DoD rows O1–O8, change types new-deployable, ops-config, security-fix, revert | Operational evidence per change | cond | svc, fe, data, iac | `workflow-agreements.md` | verify; m: plan | Definition of Done and Ready per boundary |
| G7.6 | Refinement and splitting | One boundary per story; structural slice first | preset | all ticketed | same page | refine | Definition of Done and Ready per boundary |
| G7.7 | Sizing and agent WIP | One reviewable PR; ≤N agent PRs per reviewer | preset; line threshold opt-in | all | same page | refine, plan | Definition of Done and Ready per boundary |
| G7.8 | Autonomy ladder A0–A3, F1–F12, eligibility line | Rung per change class; greenfield starts at A1 | preset | all | `workflow-agreements.md#ladder` | plan, PR; m: review, operate | Autonomy ladder and auto-merge eligibility |
| G7.9 | Protected boundaries, baseline-file list | F3, F4 | preset (protected); core (file list) | all | `workflow-agreements.md` | plan, PR | Autonomy ladder and auto-merge eligibility |
| G7.10 | Labels: intake, merge, `area:<boundary>`, who-may-apply | (C-26; decisions.md) | opt-in (off) | trackers | `workflow-agreements.md#labels` | m: refine, PR | Autonomy ladder and auto-merge eligibility |
| G7.11 | Enforcement pointer | Rulesets, approvals policy, CODEOWNERS as "Checked by" | preset (repo-answered) | all | `workflow-agreements.md` | – | Autonomy ladder and auto-merge eligibility |
| G7.12 | Vulnerability SLA, CVE flow | (ops C-71) | opt-in record; link preset | svc, lib, reg | `operations.md` | m: plan | Definition of Done and Ready per boundary |

### G8 Delivery flows

| ID | Topic | Purpose | Tier | Types | Page | Phases | Ticket |
|---|---|---|---|---|---|---|---|
| G8.1 | Preset pool: `deliver`, `unticketed`, `fix-defect` | Thin flows that cite pages, ≤60 lines (flows C-55) | preset; thinness core | all | `.agents/skills/<flow>/SKILL.md` | runs every phase (not counted in budget) | Flow pool and phase catalog |
| G8.2 | Opt-in pool: spike, refine, review-only, dependency-bump, docs-only, release (lib/cli/app), epic, hotfix | Extra flows | opt-in (off) | per flow | `.agents/skills/` | per flow | Flow pool and phase catalog |
| G8.3 | Phase catalog, gates, phase mask from rung | One vocabulary; rung sets phases (flows C-60) | preset | all | flow skills | all | Flow pool and phase catalog |
| G8.4 | Hand-off state and Status block | `.agents/handoff/<KEY>/`, git-ignored; resume anywhere (flows C-58) | core | all | hand-off files | all | Cross-harness skill packaging and switching |
| G8.5 | Harness extras, subagents in story worktree | One `harness.md` (flows C-56, C-59) | core | all | `docs/agents/harness.md` | all | Harness and unharnessed flow variants; Harness capability matrix |
| G8.6 | Packaging: `.agents/skills` + `.claude/skills` symlink | (flows C-57) | preset; per-tool agent shims and `.opencode/commands` opt-in | all | skill dirs | – | Cross-harness skill packaging and switching |
| G8.7 | Worktree, tracker, branch conventions | Repo-answered Q5–Q7 | preset | all | `docs/agents/git-and-prs.md`, `issue-tracker.md` (existing owners) | refine, PR; m: impl | Workflow pointers or pages |
| T30 | Commit and push rules | Pointer to owner doc | preset (pointer); page opt-in (C-25) | all | owner doc or `docs/workflow/` | m: impl, PR | Workflow pointers or pages |
| T31 | PRs and tracker | Pointer to owner doc | preset (pointer); page opt-in | all | same | PR | Workflow pointers or pages |
| T33 | Research notes | Temporary; graduate, then delete | preset (pointer) | all | same | m: refine | Workflow pointers or pages |
| T34 | Dev setup | Link README quick start | preset (pointer) | all | README link | – | Workflow pointers or pages |
| G8.8 | Flow ↔ profile binding | Phase → profile row → command line | core | all | `flows.md` | all | Flow skill ↔ baseline flow profiles |

### G9 Operations

Source: research-ops.md. Gated by the ops tier: `none` → whole group `off`; `release` → one-liner rows; `deployed` → contract per boundary.

| ID | Topic | Purpose | Tier | Types | Page | Phases | Ticket |
|---|---|---|---|---|---|---|---|
| G9.1 | Ops tier per boundary (none / release / deployed) | Gates all ops content (ops C-62) | core | all | boundary frontmatter | operate | Operational contract per boundary (proposed) |
| G9.2 | Operational contract (≤20 lines) | SLIs, SLO if agreed, owner, rollback path, flag rule, readiness, links (ops C-63) | preset | svc, fe, data, iac | boundary page `#operations`; `operations.md` without boundary pages | operate; m: plan, review | Operational contract per boundary (proposed) |
| G9.3 | Exact read-only query per signal | Agents query without guessing (ops C-64) | preset | deployed | contract | operate | Agent access to production signals (proposed) |
| T18 | Never-log list, correlation id (AD-n) | Observability conventions | cond | svc | `rules.md` / contract | impl, review | Core and conditional topics per project type (tier only) |
| T20 | Config, secrets source, environments, env switches | What runs where; sandbox flags | cond | svc, iac | contract / `operations.md` | m: plan, impl | Core and conditional topics per project type (tier only) |
| G9.4 | Release, rollout, rollback, GitOps env paths | Rollback path and blockers; staged rollout (gaps #5) | cond | svc, mob, fw, iac | contract | m: PR, operate | Operational contract per boundary (proposed) |
| G9.5 | Mobile and firmware release rows | Staged %, halt, min version, A/B fallback (ops C-72) | cond | mob, fw | contract | m: PR, operate | Core and conditional topics per project type |
| G9.6 | Ship-and-observe evidence block | Watch, baseline, rollout, check after, outcome (ops C-65) | preset (O1 deployed, O2 SLO-critical) | deployed | PR body | plan, verify, operate | Ship-and-observe evidence and observe phase (proposed) |
| G9.7 | Observe phase and `/observe` | Re-entrant, read-only, revert PR only (ops C-67) | preset | deployed | flow skill | operate | Ship-and-observe evidence and observe phase (proposed) |
| G9.8 | Post-mortem feedback, PIR template, `/post-mortem` | Outcome → ADR, trap line, check (C-45, ops C-68) | preset (deployed); link elsewhere | all | `operations.md` link; flow skill | operate | Incident and post-mortem flows (proposed) |
| G9.9 | `/incident` helper | Read-only investigation, drafts (ops C-69) | opt-in (off) | deployed | flow skill | operate | Incident and post-mortem flows (proposed) |
| G9.10 | SLO doc, error budget policy, runbooks, on-call | Link only; never invented or copied | preset (link) | deployed | contract links | m: operate | Operational contract per boundary (proposed) |

### G10 Agent contract and routing

| ID | Topic | Purpose | Tier | Types | Page | Phases | Ticket |
|---|---|---|---|---|---|---|---|
| T27 | Marked AGENTS.md block (≤13 lines, no `@import`) | The only always-loaded doc (C-18) | core | all | `AGENTS.md` | all | AGENTS.md block and routing rows |
| G10.1 | Per-flow command lines dev / test / fix / review | Exact commands (C-50) | core | all | block | all | AGENTS.md block and routing rows |
| T26 | Routing rows "touching X → read Y" (≤10) | Untested hypothesis, evals decide (C-19) | core | all | block | all | AGENTS.md block and routing rows |
| G10.2 | Guardrails: no-touch, stop-and-ask, "Checked by: deny rule" | (C-3) | core | all | block + `structure.md#do-not-edit` | all | Core and conditional topics per project type |
| G10.3 | Page catalog from frontmatter | Fallback router | core | all | `index.md#catalog` (home open) | m: plan | Entry file and page catalog home |
| G10.4 | Flow loading profiles + Run column | Each phase loads its row only | preset | all | `flows.md` | all (via brief) | Flow loading profiles |
| G10.5 | Progressive disclosure L0–L3 | Each level holds only what the next can't link | core | all | structural | – | Depth dial and docs budgets |
| G10.6 | One source: CLAUDE.md → AGENTS.md | (C-22) | preset | all | symlink or `@AGENTS.md` | – | AGENTS.md block and routing rows |
| G10.7 | Thin per-tool loaders | (C-23) | opt-in (off) | multi-tool | `.claude/rules`, nested AGENTS.md | – | Thin loaders per tool or one AGENTS.md block |

## 3. Group × phase matrix

`L` load · `m` may load (only if the task says so) · `–` never. The flow's own SKILL.md and hand-off files are the carrier, not counted.

| Group | refine | plan | impl | test | check | review | PR | verify | operate |
|---|---|---|---|---|---|---|---|---|---|
| G0 Docs governance | – | – | – | – | – | – | – | – | – |
| G1 Orientation | – | m (quality goals, NFR-heavy) | – | – | – | m (quality goal as tie-breaker) | – | – | – |
| G2 Structure | L (boundary table) | L (Owns / Does NOT own) | L (boundary page, placement) | – | – | L | – | m (Scope vs boundary) | m (owning boundary) |
| G3 Rules and decisions | m (delta guess) | L (AD-n) | L (cited AD-n, P-n rows the plan names) | – | – | L (AD-n, P-n, DV-n) | – | – | m (PIR feedback) |
| G4 Domain and behaviour | – | m (topic brief) | m (brief section, concern row) | – | – | m (concern row, ADR in delta) | – | – | m (integration failure modes) |
| G5 Quality and testing | – | m (Checks line) | m (boundary test row) | L | L | m (gate output; testing page only for test diffs) | – | m (named checks) | – |
| G6 Review and fit | – | m (delta format) | – | – | – | L | m (delta, verdict) | m (D4 fit verdict) | – |
| G7 Working agreements | L (DoR) | L (AC, rung) | – | – | – | m (F7 test edits) | L (rung → PR, labels) | L (DoD, O-rows) | m (revert rung) |
| G8 Delivery flows | m (tracker doc) | – | m (commit rules) | – | – | – | L (PR, git owner docs) | – | – |
| G9 Operations | – | m (SLIs, watch) | m (never-log, flag rule) | – | – | m (evidence block, rollback valid) | m (rollout line) | m (O1, O2, O4) | L (contract section) |
| G10 Agent contract | L (block) | L (block); m (catalog) | L (block) | L (block) | L (block) | L (block) | L (block) | L (block) | L (block) |

## 4. Question-round order

Follows research-topics §4: purpose → style → boundaries → rules → content → deviations → tests → review → workflow → routing → wiring → reader test. Additions slot in where their inputs exist: principles after placement, quality gates before testing, ops after gates (O-rows feed DoD), agreements after review (ladder needs the fit verdict), noise round after the topic set, flows after profiles, routing last. **B** = bulk-confirm: low stakes, preset detected from the repo, one confirm screen.

| # | Group: topics in order | Needs | Rounds | B |
|---|---|---|---|---|
| 1 | G0: T0 doc home, adopt foreign docs, owned pages vs blocks | – | 1 | B when docs or markers are detected |
| 2 | G1: T1 → T2 + T3 (batched) → T4, T4b, T4c | 1 | 2–3 | T3 pins only; never T4 |
| 3 | G2: T5 → T5b → T8 → T7 + G2.1 + G2.2 + T29 (batched) | T4 | 3 | B for the batched row |
| 4 | G3: T6 → G3.1 → T23 (deviations batched ≤4) → T36–T40 (T39 also answers T17) → T25 | T5, T8 | 3–4 | T25 when ADR folder exists; T36–T40 when a standards doc answers them ("kept") |
| 5 | G4: T9–T11 (ddd only) → detected cond. rows (≤4 per call) → T12, spec size switch | T6 | 2–3 | B for detected rows and notation |
| 6 | G5: gate inventory + command contract → gating, lanes, ratchet → T24 → T24a–f (≤2 calls) | T5, T6 | 3–4 | inventory and command contract (repo-answered); never T24a/b |
| 7 | G9: ops tier + home + evidence block → signals, owner, rollback per deployed boundary → flags, ladder effects, readiness → post-mortem, SLA | G5, T18/T20 facts | 0 (tier none) – 4 | tier detection; never SLO targets (link or "none") |
| 8 | G6: T28 checklist → G6.1–G6.8 (batched) | G3, G5, G9 | 2 | B for the batched round |
| 9 | G7: DoR + AC → DoD + sizing → ladder + protected + labels (opt-in) | G5, G6, G9 | 3 | enforcement pointer (repo-answered) |
| 10 | G0 noise round: depth, budget, profiles, review log, spec size, preset-only rules | topic set | 1–2 | B |
| 11 | G8: pool + tools + variants → home, state, worktree → tracker → fresh agents, gates; T30–T34 pointers | G7, profiles | 3–4 | home/state/worktree, tracker, T30–T34 |
| 12 | G10: T26 routing rows → T27 block location, one source → loaders (opt-in) | every page | 1–2 | block location (repo-answered) |
| 13 | G0: verify + reader test (no question; failures loop back) | all | 0 | – |

Estimate: 24–33 rounds raw, about 15–20 with bulk-confirm and ≤4 questions per call. C-30 is falsified at a median above ~15, so "Question-round mechanics" must cut further (e.g. one B screen per group instead of per sub-topic). Fine-tune asks the same order, drift items only, "Keep as is" added.

## 5. Output layout

Flat `docs/architecture/`, one page per group (two for G3 and G5), plus `boundaries/` and `topics/`. Group subfolders were rejected: one or two pages each, longer deep links, an extra index hop.

```text
AGENTS.md  <!-- pruner -->   G10  style line, pointer, 4 command lines, ≤10 routing rows      ≤13 lines
CLAUDE.md -> AGENTS.md                   G10  symlink or @AGENTS.md                                       1
ARCHITECTURE.md                          G1   summary per role; humans, not in agent routing              ≤80
docs/architecture/
  index.md                               G1   primer, one diagram, boundaries table; G10 catalog (open)   ≤80
  flows.md                               G10  loading profile per phase: load / may / never / Run         ≤25
  quality.md                             G1   quality goals, constraints, style rationale                 ≤40
  structure.md                           G2   placement, build units, do-not-edit, generated map          ≤60
  boundaries/<b>.md                      G2   Owns, interface, local AD-n (G3), model and flows (G4),
                                              test row (G5), DoD row (G7), #operations contract (G9)      ≤80 (cap 120)
  rules.md                               G3   dependency matrix, AD-n, compat class, DV-n                 ≤60
  principles.md                          G3   P-n rows T36–T40                                            ≤80
  cross-cutting.md                       G4   concern table (+ <concern>.md ≤50 when non-trivial)         ≤30
  topics/<topic>.md                      G4   topic briefs                                                ≤40
  quality-gates.md                       G5   gates table, lanes, gating line                             ≤40
  testing.md                             G5   matrix, shape, doubles, style, flaky, TDD                   ≤80
  review.md                              G6   ≤8 checks + ≤15-line recipe                                 ≤30
  workflow-agreements.md                 G7   DoR, AC, DoD (D-, O-rows), ladder, protected list, labels   ≤80
  operations.md                          G9   tiers, contract when no boundary pages, PIR and SLA links   ≤40
  review-log.md                          G6   one line per verdict; harvested, never loaded               grows
  .pruner.yml                G0   saved answers; never loaded                                 –
docs/adr/NNNN-*.md                       G3                                                               ≤60 each
GLOSSARY.md (or detected)                G4                                                               1 line/term
docs/agents/harness.md                   G8                                                               ≤30
docs/workflow/*.md                       G8   opt-in, only without an owner doc                           ≤30 each
.agents/skills/<flow>/SKILL.md           G8   + .claude/skills symlink                                    ≤60 (unticketed ≤40)
.agents/handoff/<KEY>/                   G8   git-ignored                                                 ≤40 per file
```

### Per-task budget (≤2k doc tokens beyond the block)

Estimate: chars/4, about 15 tokens per line, so an 80-line page is about 1.2k. Profiles load sections by anchor, not whole pages.

| Phase | Loads (from `flows.md`) | Est. tokens |
|---|---|---|
| refine | DoR section, boundaries table | ~0.65k |
| plan | catalog lines, boundary Owns + AD-n, cited `rules.md` rows, ladder | ~1.3k (+0.6k with a topic brief) |
| impl | boundary page, named P-n rows, placement row | ~1.6k |
| test | matrix row + lanes, gate row | ~0.45k |
| check | `quality-gates.md` | ~0.65k |
| review | `review.md`, cited AD/P rows, one boundary page | ~1.95k per boundary |
| PR | git/PR owner doc, rung line | ~0.5k |
| verify | DoD section, O-rows | ~0.55k |
| operate | boundary `#operations` section | ~0.4k |

What keeps it there:
- One fact, one owner. Pages link, never restate. The admission gate cuts inferable lines.
- Every profile row has a "never" column. No "related pages" lists (Chroma distractors).
- Testing, principles and ops stay off L0. The block holds commands and routing rows only.
- Anchored sections (≤25 lines) let a phase load one row group, not a page.
- Review is the only phase near the cap: one boundary per reviewer, so fan-out splits by boundary instead of loading several pages.
- The setup verify step sums each profile against the budget. Fine-tune turns overruns into drift (cut or split proposal).

## 6. Cross-check

### Topics without a map ticket

| Topic | Gap |
|---|---|
| G9 operations, all | Only proposed tickets (research-ops §16): Operational contract per boundary; Agent access to production signals; Ship-and-observe evidence and observe phase; Incident and post-mortem flows. Not in map-draft yet |
| T1, T2, T3, T7, T9–T11, T13–T22, T29 | "Core and conditional topics per project type" decides tier only. No ticket owns their question, preset and template (map "Not yet specified": conditional topic bodies) |
| G4.1, G4.2, G4.3, G4.4 (gap topics) | Only "Evidence gate for presets" runs them through the gate; no ticket writes their bodies |
| G2.3 monorepo and polyglot shape | None ("Not yet specified") |
| T35 precedence line | None. "Verify step and reader test" covers the fog list only |
| T26b role summaries content | "Entry file and page catalog home" places the file; nothing decides its rows |
| Inner and outer researcher briefs (C-28) | None ("Not yet specified"); ledger map ticket "none" |
| Flow-skill upkeep on fine-tune | None ("Not yet specified") |
| Baseline as trusted input beyond "read from base" | None ("Not yet specified") |

### Map tickets without a topic

| Ticket | Why |
|---|---|
| Measuring exploration cost in skill evals | Skill evaluation, not project content |
| Evals with and without the baseline | Same |
| SKILL.md and references split | Skill packaging |
| Question-round mechanics | Skill process; drives §4 of this file |
| Greenfield path | A mode across all groups, not a topic |
| Harness capability matrix | Research input to G8.5 and G8.6 |
| Verify step and reader test | Skill step; owns only T35 fog as content |

### Stale references found

- Ledger "Map ticket" column is behind the map: C-26 labels and C-45 post-mortem say "none"; the map now covers them ("Autonomy ladder and auto-merge eligibility", "Rule escalation and retirement on fine-tune"). C-27 says "none"; "Workflow pointers or pages" covers it.
- Claim ID clash resolved: research-flows keeps C-55–C-60; research-ops renumbered C-55–C-65 → C-62–C-72; research-orchestration C-70–C-75 → C-73–C-78. All merged into claims-ledger.md (see its ID history).
- research-flows proposes "Codex structured question equivalent"; the map has "Harness capability matrix" instead. research-noise proposes "Noise dials and flow profiles"; the map split it into "Depth dial and docs budgets" and "Flow loading profiles". Both settled in the map; the research files are stale.
- research-ops still says research-flows.md doesn't exist; the post-mortem flow appears in both (flows: opt-in; ops: preset for the deployed tier). This file follows ops.
