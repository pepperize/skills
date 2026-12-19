# pruner: claims ledger

Every element the skill would adopt into its flow or its output, with its source, its strongest critic, the evidence, a verdict and the signal that would falsify it. Inputs: `README.md`, `decisions.md` (binding), `map-draft.md`, `research-*.md` in this folder.

Evidence: **measured** (Gloaguen ICLR 2026, Lulla 2026) · **vendor guidance** · **practitioner** · **our experience** (Repo B, Repo A, decisions.md) · **untested**.
Verdict: **core preset** (always written) · **preset** (option 1, user may drop) · **opt-in** (offered, off by default) · **reject**.

## Output content

| ID | Claim | Source(s) | Strongest critic | Evidence | Verdict | Falsified if | Map ticket |
|---|---|---|---|---|---|---|---|
| C-1 | Write only non-inferable content: rules, rationale, traps, NFRs; no overviews or listings | Gloaguen; Anthropic best practices; Osmani audit; decisions.md | Kiro `structure.md` / Copilot: always-on project structure is vendor-endorsed | measured | core preset | Adding an overview/listing section lowers steps to first relevant file in eval | Core and conditional topics per project type |
| C-2 | Command contract plus definition of done: exact build, single-test, lint; known local failures | Gloaguen (`uv` 1.6x); Anthropic; gaps #1, #3 | none found | measured | core preset | Agents still run wrong or full suites with the commands page loaded | Core and conditional topics per project type |
| C-3 | Agent guardrails: no-touch zones, misleading code, when to stop and ask | gaps #2; Anthropic best practices | Anthropic: must-hold rules belong in hooks or deny rules, not prose | vendor guidance | core preset | No-touch file edits in eval are as frequent with guardrails as without | Core and conditional topics per project type |
| C-4 | AD-n invariants: Statement / Rationale / Implications / Checked by, source→forbidden target→exception | BMAD; TOGAF principle; Factory rule IDs; matklad absences | OpenAI harness: prose rules get ignored; encode as lints with remediation | practitioner | core preset | Violation rate of AD-n rules in eval tasks is the same with and without the page | One rule list or P-n beside AD-n |
| C-5 | Style stated in project terms: constraints mapped to real folders, not a textbook label | Agent-built repos (OpenClaw, FastRender, beads); Azure styles | none found | practitioner | core preset | Reader test misplaces code as often with style page as with style name only | Style-kit depth |
| C-6 | Boundaries with Owns / Does NOT own lines per boundary (goodie 2) | FastRender; ECC module-governance; matklad codemap | Gloaguen: codebase overviews did not reduce steps to touched files | practitioner | core preset | Parallel reviewers' placement verdicts agree no more with Owns lines than without | Structural-fit review contract |
| C-7 | Placement table: "to add X → touch Y" | ECC onboarding; gaps "where things go" | Anthropic: "Claude reads the repo itself"; drop file layout | untested | core preset | Steps before first relevant file not lower with the table | File layout, frontmatter and stable IDs |
| C-8 | Testing strategy on its own page (shape, school, style, tiers, matrix), never always-loaded | Gloaguen (removal −16–21% cost); decisions.md; T24a–f | Gap analysis: catalog already too many topics; six sub-topics inflate rounds | measured | preset | Testing page loaded on non-test tasks, or tasks pass equally without it | Testing and principles presets |
| C-9 | Principles P-n as Do/Don't/example rows, presets overridable | decisions.md; research-testing-principles §3.4 | HumanLayer: don't use the LLM as a linter; Anthropic: rules get over-applied | practitioner | preset | Eval agents "improve" code toward rows on unrelated changes (over-application) | Testing and principles presets |
| C-10 | ADRs MADR-style in `docs/adr/`, superseded never edited | AWS, Azure, Google ADR guidance; beads | none found | vendor guidance | core preset | Fine-tune finds ADRs edited in place or never cited by reviewers | File layout, frontmatter and stable IDs |
| C-11 | Ranked quality goals, each with scenario and "how checked" | arc42 §1/§10; ATAM utility tree; gaps #18 | Practitioners: ATAM utility trees are heavyweight ceremony for one repo | practitioner | preset | No reviewer verdict or reader-test answer ever cites a quality goal | Core and conditional topics per project type |
| C-12 | One mermaid C4 container diagram; the table is source of truth | C4; decisions.md; research-web §4.4 | R2ABench: LLMs draw relationships wrong; agent-built repos rarely use Mermaid | practitioner | preset | Fine-tune finds diagram/table mismatch on most re-runs | File layout, frontmatter and stable IDs |
| C-13 | Topics tiered core / conditional by detected project type | Gap analysis §2; README topic tiers | Gloaguen: extra requirements raise cost; gap: catalog service-shaped, too big | practitioner | core preset | Library/CLI repo receives runtime or deployment pages in eval | Core and conditional topics per project type |
| C-14 | "Not yet documented" fog list instead of guessing | mattpocock wayfinder | none found | practitioner | preset | Fog list grows across re-runs and is never resolved or read | Verify step and reader test |

## Output shape and routing

| ID | Claim | Source(s) | Strongest critic | Evidence | Verdict | Falsified if | Map ticket |
|---|---|---|---|---|---|---|---|
| C-15 | Preset layout: `docs/architecture/` topic and boundary pages ≤80 lines, ADRs ≤60 | decisions.md; OpenAI harness "map, not manual"; Skills spec tiers | Böckeler: verbose repetitive markdown is tiring to review | our experience | core preset | Users drop most pages, or pages routinely exceed budget after confirm | File layout, frontmatter and stable IDs |
| C-16 | `ARCHITECTURE.md` per-role summary; `index.md` primer, diagram, where next | decisions.md (binding layout) | Gloaguen + Anthropic: overviews don't cut steps; architecture out of CLAUDE.md | our experience | preset | Agents loading ARCHITECTURE.md spend more tokens with no step reduction | Entry file and page catalog home |
| C-17 | Boundary page only when it meets 2+ split criteria or adds a local rule | harmonize-docs; ECC module-governance | none found | practitioner | core preset | Boundary pages exist that no routing row or review check points to | File layout, frontmatter and stable IDs |
| C-18 | AGENTS.md/CLAUDE.md marked block: 1 pointer + ≤10 deep links, no `@import`, link-with-note format | Anthropic memory; Codex 32 KiB cap; llms.txt (goodie 11) | matklad: don't link, links rot; Explore/Plan subagents skip CLAUDE.md anyway | vendor guidance | core preset | Block absent vs present shows no difference in docs tokens or steps | AGENTS.md block and routing rows |
| C-19 | "Touching X → read Y" routing rows | beads; OpenClaw "read when relevant" | Gloaguen: file/module pointers never tested; overviews gave nothing | untested | core preset | Steps before first relevant file not lower with rows than without | AGENTS.md block and routing rows |
| C-20 | Frontmatter `summary`, `read_when`, `applies_to`, `status`, `verified_against` on every page | OpenClaw, CodexBar; Kiro inclusion; Anthropic (structured status resists edits) | Böckeler: illusion of control; harnesses may ignore fields | practitioner | core preset (`summary`, `read_when`); preset (rest) | Agents pick the same pages with frontmatter stripped | File layout, frontmatter and stable IDs |
| C-21 | Stable IDs B-x, AD-n, DV-n, P-n | BMAD; birdview; Factory | none found | practitioner | core preset | Re-runs cannot match old to new rules, or reviewers never cite IDs | One rule list or P-n beside AD-n |
| C-22 | One source for agent files: CLAUDE.md symlinks or imports AGENTS.md (goodie 9) | beads; Anthropic memory | none found | practitioner | preset | Block drifts between CLAUDE.md and AGENTS.md in fine-tune | AGENTS.md block and routing rows |
| C-23 | Thin per-tool loaders (`.claude/rules` `paths:`, nested AGENTS.md, `applyTo`, Kiro) (goodie 10) | research-frontier routing; every vendor has path scoping | Gloaguen: duplicated context costs without gain; decisions.md markdown-only | vendor guidance | opt-in | Loader on vs off shows no step or token drop in that harness | Thin loaders per tool or one AGENTS.md block |
| C-24 | Per-task docs budget: simple PR loads block + 1–2 pages, ≤2k tokens (goodie 12) | README goodie 12; Antigravity 20k cap; Codex 32 KiB | Gloaguen: even developer-written files cost up to +19% | untested | core preset | Measured docs tokens per simple task exceed 2k on fixture repos | Evals with and without the baseline |
| C-25 | Workflow page in `docs/workflow/` (≤30 lines) when no owner doc exists | README; decisions.md workflow bullet | Gap analysis: contribution process isn't architecture; route only | practitioner | opt-in (route = preset) | Written workflow pages duplicate CONTRIBUTING or are never routed to | Workflow pointers or pages |
| C-26 | `area:<boundary>` labels derived from the boundary table | CodexBar; LabelOps; decisions.md | research-web anti-patterns: label sprawl; gap: process, not architecture | practitioner | opt-in | Labels drift from boundary table, or issues don't route agents to pages | Autonomy ladder and auto-merge eligibility |
| C-27 | Spec-driven modelling (OpenSpec/Kiro/spec-kit) linked per boundary | decisions.md scope; OpenSpec; Kiro | Böckeler: SDD overkill for small changes; agents ignore or over-apply specs | practitioner | opt-in | Small changes take more steps or tokens with spec routing on | Workflow pointers or pages |

## Flow mechanics

| ID | Claim | Source(s) | Strongest critic | Evidence | Verdict | Falsified if | Map ticket |
|---|---|---|---|---|---|---|---|
| C-28 | Inner research subagent first (traces one request, git-log hot spots), outer second | decisions.md; ECC onboarding (goodie 8); goodie 6 | Anthropic 2026: subagents cost tokens; help only parallelism or fresh eyes | our experience | core preset | Boundaries from tracing equal folder-derived ones; outer research changes no answer | — |
| C-29 | Propose-confirm per topic: preset first, alternatives, "Other", draft before write | Gloaguen (human > generated, p=0.038); superpowers; mattpocock `setup-*` | HumanLayer: don't auto-generate; confirmed generated text isn't human-written | measured (indirect) | core preset | Confirmed docs cost like LLM-generated ones (+20%) with no success gain | Question-round mechanics |
| C-30 | Dependency-ordered rounds; repo-answered = confirmation; low-stakes batched ≤4 | research-topics §4; gaps "cost control" | Gap analysis: 36+ topics means too many rounds for a user | practitioner | preset | Median setup run exceeds ~15 question rounds, or users bulk-accept everything | Question-round mechanics |
| C-31 | Mode by file state: setup / fine-tune / adopt foreign docs (link, never rewrite unasked) | ad-architecture; gaps §3 adoption | none found | practitioner | core preset | Adopt run rewrites or duplicates an existing human doc | Adopting existing docs |
| C-32 | Admission gate per line: no incident, no rule; deletion test (goodie 1) | OpenClaw rules-for-rules; Codex/Cursor "after repeat mistake"; Osmani ablation | none found (tension: greenfield setup has no incidents yet) | vendor guidance | core preset | Lines that pass the gate show no behaviour change when ablated | Rule escalation and retirement on fine-tune |
| C-33 | Verify: mechanical checks plus docs-only reader-test subagent | Anthropic doc-coauthoring; gaps §3 evaluating | Böckeler: no unit tests for context; evaluate through use | practitioner | core preset | Reader-test pass rate doesn't predict eval step reduction | Verify step and reader test |
| C-34 | Saved answers file: resume, target one topic, replay on fine-tune | gaps §3 partial runs | none found | untested | preset | Re-runs re-ask settled questions anyway, or file drifts from docs | Saved answers and resume |

## Review loop

| ID | Claim | Source(s) | Strongest critic | Evidence | Verdict | Falsified if | Map ticket |
|---|---|---|---|---|---|---|---|
| C-35 | Structural-fit checklist ≤8 checks citing IDs; verdict fits / deviation / rule change | decisions.md; Codex review rules; Amp checks | Anthropic: a reviewer asked to find problems always finds something | vendor guidance | core preset | Parallel reviewers disagree on verdict for the same diff above a set rate | Structural-fit review contract |
| C-36 | One read-only reviewer per check/boundary, verifier pass, single writer, ≤2 rounds | Cognition; Claude Code Review; OpenAI precision>recall | Bugbot dropped 8 parallel passes for one agentic reviewer | vendor guidance | preset | Fan-out finds no more accepted findings than one reviewer, at higher cost | Reviewer fan-out and vertical-flow recipe |
| C-37 | PR states structural delta: none, or the AD-n / boundary / placement row (goodie 3) | OpenSpec deltas; Anthropic sprint contract | Böckeler: spec ceremony oversizes small changes | untested | preset (one line); pre-coding fit contract opt-in | Stated delta disagrees with reviewer-found delta on most PRs | Structural-fit review contract |
| C-38 | "Obey every rule literally, still fits?" check across two boundaries (goodie 4) | BMAD review rubric | none found | untested | opt-in | Check never fires on real diffs over a quarter | Structural-fit review contract |
| C-39 | Checklist in one `review.md`, included by REVIEW.md / Codex rules; Copilot copy inlined | research-frontier; Claude REVIEW.md includes | Copilot reviewer doesn't follow links; inlining duplicates (Gloaguen) | vendor guidance | preset (linked); opt-in (Copilot inline) | Harness reviewer verdicts ignore the linked checklist | Where review checks live per harness |
| C-40 | Each check tested with trigger / safe counterexample / unrelated change | Codex custom review rules | none found | vendor guidance | preset | Checks pass the triple but misfire on real PRs | Structural-fit review contract |

## Fine-tune

| ID | Claim | Source(s) | Strongest critic | Evidence | Verdict | Falsified if | Map ticket |
|---|---|---|---|---|---|---|---|
| C-41 | Drift table (doc says / code shows / fix), propose-then-apply, >30% change shows full diff, "no change" valid | ad-drift; ECC update-codemaps (goodie 7) | matklad: only stable facts; revisit a couple of times a year | practitioner | core preset | No-op re-run proposes edits, or applied edits overwrite human text | Baseline freeze and drift contract |
| C-42 | Mini-ATAM rounds: drivers, re-rated scenarios, risks/tradeoffs/themes in `review-log.md` | research-frameworks §7; Lightweight ATAM, PBAR | Practitioners: ATAM is heavyweight; industry avoids it | practitioner | opt-in | Users skip the rounds, or review-log themes never lead to an edit | Baseline freeze and drift contract |
| C-43 | Declined proposal recorded as ADR so fine-tune doesn't re-suggest it (goodie 5) | mattpocock improve-codebase-architecture | none found | practitioner | preset | Fine-tune re-proposes declined items despite the ADR | Rule escalation and retirement on fine-tune |
| C-44 | Rule ladder: repeated violation → review check → existing lint; retire noisy checks | OpenAI harness; Factory; Bugbot learned rules | decisions.md markdown-only: skill can't install lints, only propose | vendor guidance | preset (propose only) | Promoted rules show no violation drop; retired checks were the useful ones | Rule escalation and retirement on fine-tune |
| C-45 | Post-mortem feedback: structural fix → ADR, new trap → boundary line | Google SRE; mattpocock `retro`; research-web §4.2 | Gap analysis: post-mortems are process docs, route don't write | practitioner | preset | Post-mortem actions since last run never reach an ADR or boundary page | Incident and post-mortem flows |
| C-46 | Gardening on cadence and after model releases via `verified_against` staleness | Anthropic large-codebases blog; OpenAI doc-gardening | matklad: revisit rarely, not per change | vendor guidance | preset | Stale-flagged pages turn out unchanged in fact on most re-runs | Baseline freeze and drift contract |
| C-47 | Stop/post-review hook auto-proposes baseline edits | research-frontier fine-tune | decisions.md: markdown only; HumanLayer: curated, not auto-generated | vendor guidance | reject | n/a (would install tooling) | — |
| C-80 | Optional `Friction:` trailer line citing an ID or page; fine-tune acts at ≥2 per target | proposals/pruner/governance.md §4.4; CC-5; C-44 | Authors skip it, or it turns into a complaint log | untested | preset | Friction lines are rare across runs, or the proposals they drive are mostly declined | governance fit |

## Quality gates

Origin: From research-quality-gates.md §11.

| ID | Claim | Source(s) | Strongest critic | Evidence | Verdict | Falsified if | Map ticket |
|---|---|---|---|---|---|---|---|
| C-48 | Quality-gates table: check, local command, CI job, lane, threshold/ratchet, speed, flow steps, AD-n | decisions.md; Gloaguen exact commands; Scripts to Rule Them All | Gloaguen: CI config is inferable, the table duplicates it | measured (commands) / practitioner | core preset | Agents run wrong or full checks as often with the table as without | Command contract and quality gates |
| C-49 | Runner task name is the check ID that AD-n "Checked by" cites; no new ID namespace | decisions.md stable IDs | Task names get renamed; IDs rot | untested | preset | Fine-tune finds most "Checked by" names broken after renames | Command contract and quality gates |
| C-50 | Four per-flow command lines in the AGENTS.md block | C-2; research-noise L0 | Block budget ≤13 lines | measured (indirect) | core preset | Agents in fix/review run the same commands with and without the lines | AGENTS.md block and routing rows |
| C-51 | Ratchet growth, suppressions, loosened thresholds = structural delta and a fit check | ESLint/PHPStan ratchets; research-sdlc test weakening | Noise: every legacy fix touches the baseline file | vendor guidance | preset | Check fires mostly on legit baseline shrinkage | Structural-fit review contract |
| C-52 | Vertical-flow review recipe for any reviewing agent, diff-scoped, check output first | decisions.md; Google eng-practices; MS playbook | Bugbot/Anthropic: agentic reviewers find something anyway | practitioner | core preset | Recipe reviewers' verdicts agree no better than free-form ones | Reviewer fan-out and vertical-flow recipe |
| C-53 | Lanes with time budgets per check | research-testing-principles §2.4; Beck ten-minute build [memory] | Budgets are team taste; no measured agent effect | practitioner | preset | Budgets never trigger a drift item or a lane move | Command contract and quality gates |
| C-54 | Missing checks go to the fog list only when a found trap shows the need | admission test 2; decisions.md no install | Users expect a recommendation | practitioner | preset | Fog items never get acted on across runs | Command contract and quality gates |

## Flow skills and orchestration

Origin: From research-flows.md §7 (C-55–C-60), research-harness-grok-antigravity.md "Proposed claim" (C-61), research-orchestration.md §9 (C-73–C-78).

| ID | Claim | Source(s) | Strongest critic | Evidence | Verdict | Falsified if | Map ticket |
|---|---|---|---|---|---|---|---|
| C-55 | Flow skills cite baseline pages and per-flow command lines, ≤60 lines, no copied rules | decisions.md; Repo A steps; mattpocock `implement`; Repo B as counterexample | Agents skip linked pages and improvise | our experience | core preset | Runs with the flow load more doc tokens than profile budgets, or skip cited pages | Flow skill ↔ baseline flow profiles |
| C-56 | One tool-neutral SKILL.md per flow; harness extras in one shared reference | Superpowers tool mapping; Agent Skills spec | Per-tool tuned skills use each tool better | practitioner | core preset | Harnessed runs with the shared file do no better than plain runs | Harness and unharnessed flow variants |
| C-57 | Canonical `.agents/skills`, Claude via symlink or pointer shim | Codex, Cursor, OpenCode, Gemini docs; Claude skills docs | Duplicate listing; Windows symlinks | vendor guidance | preset | A target tool fails to list or invoke the flow, or lists it twice | Cross-harness skill packaging and switching |
| C-58 | State only in `.agents/handoff/<KEY>/` + ticket; Status block enables resume in any tool | Repo A hand-off; mattpocock handoff "reference, don't duplicate"; Codex worktree docs | Ignored files lost on managed worktrees | our experience | core preset | A switched tool can't resume from Status without re-asking | Cross-harness skill packaging and switching |
| C-59 | Phase subagents run in the story worktree, never an isolation worktree | Claude `isolation: worktree` from default branch; Repo A `worker` lesson | Parallel safety needs isolation | vendor guidance + our experience | core preset | Review in the story worktree is contaminated by concurrent writes | Harness and unharnessed flow variants |
| C-60 | Rung from the ladder sets the phase mask; no separate size classifier | ECC orch-pipeline; research-agile F1–F9 | Ladder facts unknown before research | untested | preset | Small tasks run full phases, or A2 tasks skip the plan gate | Flow pool and phase catalog |
| C-61 | `.agents/skills` + root `AGENTS.md` + `.claude/skills` symlinks also cover Grok Build and Antigravity with no extra pointer file | docs.grok.com skills; antigravity.google skills, rules | Grok TUI documents only `.grok/skills`; Antigravity has no manual-only flag | vendor guidance | preset | Grok TUI or Antigravity can't list or invoke `/deliver`, or Antigravity runs it unasked | Cross-harness skill packaging and switching |
| C-73 | Ticketed flows: orchestrator inline for HITL, AFK phases as subagents in the same worktree | Claude subagent docs; Cognition 2025/2026; Repo A | Session-per-phase is easier to watch | vendor + our experience | core preset | Users can't steer subagent phases well enough, or resume fails | Orchestrator ownership and phase execution |
| C-74 | One writer, resumed across fix rounds; review and verify fresh each round | Cognition 2026 | Fresh writer avoids anchoring on its own mistakes | practitioner | preset | Resumed writers repeat rejected fixes more than fresh ones | Orchestrator ownership and phase execution |
| C-75 | Open-question protocol: subagent writes, stops; orchestrator asks, records, resumes | Claude AskUserQuestion removal; Codex Plan-mode gate | Subagents stop too often | untested | core preset | Questions are guessed or deadlock in evals | Harness and unharnessed flow variants |
| C-76 | Flow-owned worktree, orchestrator moves in; no tool-managed isolation for story phases | Claude isolation docs; Codex worktree docs; Cursor subagent docs | Parallel safety | vendor guidance | core preset | A phase runs on the wrong branch or loses hand-off state | Cross-harness skill packaging and switching |
| C-77 | Phase splitting is token-neutral or cheaper than one session on full tickets; fan-out is the multiplier | §1.1 estimate; Bai; Salim; Anthropic 15× | Prefix rewrites and rediscovery eat the savings | untested | preset | Eval shows b′ > 1.2× of (a) on the standard ticket | Evals with and without the baseline |
| C-78 | Tracker mirror, not a tracker-bound orchestrator | research-flows §2.3; Codex ignored files | Cloud-first teams want (d) | practitioner | preset | Cloud or cross-machine resume fails from ticket + Status | Cross-harness skill packaging and switching |
| C-79 | Plan writes `Touches` / `Must stay stable` / `Leave alone`; review compares the diff with them | proposals/pruner/governance.md §4.2; C-7 placement; C-37 structural delta | Three more plan lines nobody reads; scope drawn too tight blocks honest fixes | untested | core preset | Out-of-scope edits don't fall vs plans without the lines, or review overrides the lines on most PRs | governance fit |

## Operations

Origin: From research-ops.md §15.

| ID | Claim | Source(s) | Strongest critic | Evidence | Verdict | Falsified if | Map ticket |
|---|---|---|---|---|---|---|---|
| C-62 | Ops tier per boundary (none / release / deployed) gates all ops content | research-gaps service-shaped catalog; C-13 | Tier detection may misfire on monorepos | practitioner | core preset | Library fixtures receive ops rows in eval | Operational contract per boundary |
| C-63 | Operational contract per deployed boundary, ≤20 lines, links not copies | SRE SLO chapter; PRR; Atlassian ownership; YBIYRI | Gloaguen: content inferable from configs adds cost | practitioner | preset | Agents in observe/incident tasks find signals as fast without it | Operational contract per boundary |
| C-64 | Exact read-only query per signal in the contract | Gloaguen exact tools; mcp-grafana `--disable-write` | Queries rot as dashboards change | untested | preset | Observe tasks with vs without queries show no step drop | Agent access to production signals |
| C-65 | Ship-and-observe evidence block for deployed boundaries | SRE canarying; Atlassian detection; DORA instability | Ceremony on small changes | practitioner | preset (O1 deployed, O2 SLO-critical) | Blocks stay "inconclusive" or unread; no revert decision ever cites one | Ship-and-observe evidence and observe phase |
| C-66 | F10–F12: SLO-critical never A0; irreversible ≥A2; budget freeze holds non-fixes | Error budget policy; Azure SRE Agent review mode | Budget state is runtime, not baseline | vendor guidance | preset | SLO-critical A1 changes regress no less than others | Autonomy ladder and auto-merge eligibility |
| C-67 | Observe as a separate re-entrant phase and `/observe` flow | SRE canarying; deploy ≠ merge timing | Teams with CD see it in the same session | untested | preset | Observe runs are skipped on most deployed changes | Ship-and-observe evidence and observe phase |
| C-68 | PIR template with "Baseline feedback" section; flow proposes, never edits | SRE workbook; Atlassian PIR; C-45 | Post-mortems are process docs, route don't write | practitioner | preset (deployed), link-only elsewhere | PIR feedback items never land across runs | Incident and post-mortem flows |
| C-69 | `/incident` helper: read-only investigation, timeline, comms draft, revert PR only | Azure/AWS/Datadog read-only-first; practitioner tests | Agents miss or misjudge incidents | vendor guidance | opt-in | Helper output is ignored by IMs or wrong on replayed incidents | Incident and post-mortem flows |
| C-70 | Change-fail per class (reverts, hotfixes) lowers a rung on fine-tune | DORA change fail and rework rate; research-agile §9 | Small samples, noisy attribution | practitioner | preset (propose only) | Lowered classes show no fewer reverts | Rule escalation and retirement on fine-tune |
| C-71 | Vulnerability SLA per severity and `security-fix` change type | SSDF RV; CISA BOD 22-01 | Specialist policy; link only | vendor guidance | opt-in record, link preset | SLA lines never cited in security-fix PRs | Definition of Done and Ready per boundary |
| C-72 | Mobile/firmware release rows (staged %, halt criterion, min version, A/B fallback) instead of SLOs | Play/Apple rollout docs; SRE launches | Store consoles own it | vendor guidance | preset for those types | Mobile fixtures never use the rows | Core and conditional topics per project type |

## Glossary

Origin: From research-glossary.md §9. No Map ticket proposed.

| ID | Claim | Source(s) | Strongest critic | Evidence | Verdict | Falsified if | Map ticket |
|---|---|---|---|---|---|---|---|
| G-1 | Engineering terms page with preset definitions, admitted only where usage is contested and a flow decision depends on it | decisions.md; Fowler/Feathers/Khorikov | Gloaguen: models know textbook terms, so restating is inferable; mattpocock: no general terms in a glossary | our experience | preset (core 12) | Eval agents classify change types and doubles as well without `terms.md` | Glossary pages and engineering term presets |
| G-2 | Two pages, one row format | mattpocock GLOSSARY-FORMAT; Repo B path rule | One link is simpler | practitioner | preset | Users merge pages on most runs | Glossary pages and engineering term presets |
| G-3 | Domain glossary proposed when discovery finds ≥5 ambiguous terms (upgrades T9 from opt-in) | decisions.md; Evans; T9 | research-topics T9: only for DDD/non-obvious domains | practitioner | preset (conditional on discovery) | Seeded terms show no code-name convergence across two fine-tunes | Glossary pages and engineering term presets |
| G-4 | "Change type honest" review check for refactor/tidy PRs | Fowler refactoring def.; Beck Tidy First?; Conventional Commits | Anthropic: reviewers asked to find problems find something; assertion edits during legit moves cause false positives | untested | core preset (one of ≤8 checks) | False-positive rate on real refactor PRs above a set rate, or no mislabelled PR caught in a quarter | Structural-fit review contract |
| G-5 | Overrides replace rows and persist in saved answers | decisions.md "presets overridable"; C-34, C-43 | none found | our experience (Repo A standards) | core preset | Fine-tune re-proposes overridden presets | Glossary pages and engineering term presets |
| G-6 | Term drift scan (avoid-terms, double meanings, mislabelled commits) on fine-tune | T9 fine-tune; domain-modeling "cross-reference with code" | matklad: revisit rarely; noise | practitioner | preset | Most drift rows are dismissed by the user | Glossary pages and engineering term presets |

## Cost

Origin: From research-cost.md §9.

| ID | Claim | Source(s) | Strongest critic | Evidence | Verdict | Falsified if | Map ticket |
|---|---|---|---|---|---|---|---|
| CC-1 | First run writes the 25-topic Pareto set; the rest go to fog at `depth: off` | Ostrand; Tornhill; C-32; C-30 round budget | Users expect a complete setup; later additions cost a re-run | practitioner | preset | Fine-tune adds most of the deferred topics within two runs anyway | Core and conditional topics per project type |
| CC-2 | Depth by churn: pages for boundaries with ~80% of commits in the window | Tornhill hotspots; Nagappan & Ball; Walkinshaw critique | Churn rewards noisy areas, misses rare-but-critical ones (payments) | measured (mechanism) | preset; trap or protected boundary overrides | Escaped bugs cluster in boundaries rated cold | Depth dial and docs budgets |
| CC-3 | Stopping rules per phase with caps (fix ≤3 per check, review ≤2, re-plan after 2nd fix) | Repo A orchestration.md; Watanabe; Faros | Caps cut off near-done work | our experience | core preset | Escalations at the cap mostly get "just continue" from the human | Flow pool and phase catalog |
| CC-4 | Blocking findings must cite an ID, gate, DoD row or reproducible bug | Anthropic critic in C-35; OpenAI precision > recall | Real bugs outside any ID get waved through | vendor guidance | core preset | Post-merge bugs trace to findings marked non-blocking | Structural-fit review contract |
| CC-5 | Fine-tune reads cost signals from git (hot spots, two-week rework, fix-of-fix, reverts, review rounds) | DORA rework rate; GitClear churn; Tornhill | Proxies; git conventions vary (no `fix` prefix) | measured (mechanism) | preset | Proposals from signals are declined most of the time | Fine-tune git signals and divergence report |
| CC-6 | Revert lowers that change class one rung until a clean merge | DORA instability; research-agile §3.3 (start low, raise with evidence) | Punishes infra reverts that were the right call | untested | preset | Rung drops don't lower subsequent revert rate | Autonomy ladder and auto-merge eligibility |
| CC-7 | ADR only for one-way doors | Bezos 2015 [memory]; Eisele "ADRs rare" via research-noise | Teams lose rationale of two-way decisions | practitioner | preset | Re-litigated decisions are mostly two-way ones | File layout, frontmatter and stable IDs |
| CC-8 | Tidy only touched code, separate commit; refactor-only PRs ticketed | Beck 2023; Fowler YAGNI exception | Separate commits slow small fixes | practitioner | preset | Review time doesn't differ for split vs mixed PRs | Testing and principles presets |

## Socio-technical

Origin: From research-sociotech.md §9.

| ID | Claim | Source(s) | Strongest critic | Evidence | Verdict | Falsified if | Map ticket |
|---|---|---|---|---|---|---|---|
| S-1 | Owner column per boundary (team handle or `unowned`), linking CODEOWNERS/catalog, never copying | Conway 1968; Bird 2011; Nagappan 2008; research-ops owner | Gloaguen: inferable from CODEOWNERS | practitioner | cond (multi-team, enterprise); one line at one team; skip solo | Reviewers and agents route to owners as well without the column | Ownership and socio-technical fit |
| S-2 | Interaction line per cross-team edge (TT mode or DDD pattern) | Team Topologies 2019/2025; Evans 2003; ddd-crew | Colfer & Baldwin: mismatch often harmless | practitioner | cond (multi-team) | Lines never cited in review or drift across runs | Ownership and socio-technical fit |
| S-3 | Stewardship rule: owner team stewards agent code; requester is author of record, never approver | Skelton 2025/2026; GitHub approval docs | Small teams: requester is the only reviewer | vendor guidance | preset (one team and up) | Requester-approved agent PRs show no more reverts | Ownership and socio-technical fit |
| S-4 | Cross-team write by an agent → ≥A2 (owner refines) | Bird 2011 minor contributors; Borg 2023; bounded agency | Slows platform-wide mechanical changes | practitioner | preset (multi-team) | A2 cross-team agent PRs revert no less than A1 | Autonomy ladder and auto-merge eligibility |
| S-5 | Read-only divergence report D1–D6 on fine-tune | Cataldo 2008/2013; Tornhill; CodeScene | Mauerer 2021: congruence ≠ quality | practitioner | preset (multi-team); D4 only at one team | Users decline most proposed rows two runs running | Fine-tune git signals and divergence report |
| S-6 | Co-change (logical coupling) over imports as dependency signal | Cataldo 2008 [snippet]; Tornhill 2015/2024 | Noisy for large refactors, mono-commits | practitioner | preset | Co-change pairs confirmed no more often than import pairs | Fine-tune git signals and divergence report |
| S-7 | No standing agent per boundary; one writer per story, one boundary per story | Cognition; research-orchestration C-74; Skelton scoped context | Per-boundary agents keep warm context | practitioner | core preset | Per-boundary agents cut tokens with no quality loss in eval | Orchestrator ownership and phase execution |
| S-8 | Agent-assisted commits attributed to requester and owner team in stats | GitHub Copilot PR model; trailers | Trailers optional, often stripped | untested | preset | Attribution is unknown for most agent commits | Fine-tune git signals and divergence report |
| S-9 | Agent scoping mirrors into code (Conway for the agent fleet); scope by boundary, not layer | Conway 1968; Fowler 2022 | No evidence for agents yet | untested | preset (as wording only) | Boundary- vs layer-scoped runs show the same cross-boundary edits | Ownership and socio-technical fit |
| S-10 | Per-person socio-technical metrics never written to committed docs | privacy; blameless culture (SRE) | Teams want bus-factor names | our experience | core preset | n/a (policy) | Fine-tune git signals and divergence report |
| S-11 | Tier by team size; solo skips the topic | Fowler 2022 (small teams); Colfer & Baldwin | Solo + many agents behaves like a team | practitioner | core preset | Solo repos with agents need owner routing in eval | Core and conditional topics per project type |
| S-12 | Owner review load (D5) as the agent-era cognitive-load signal | Skelton (JetBrains [snippet]); Borg 2023 | Trend data too short per run | untested | opt-in | Load rows never lead to a WIP or ladder change | Fine-tune git signals and divergence report |
| S-13 | Accepted mismatches as DV-n with end date, not re-proposed | C-43 declined → ADR; T23 | Clutters DV list | practitioner | preset | Fine-tune re-proposes accepted mismatches | Rule escalation and retirement on fine-tune |

## Security (from research-security.md)

| ID | Claim | Source(s) | Strongest critic | Evidence | Verdict | Falsified if | Map ticket |
|---|---|---|---|---|---|---|---|
| SEC-1 | Secure-coding defaults are core when an edge or datastore is detected; rows only per detected surface | CWE Top 25 2025; OWASP Top 10:2025; BaxBench; C-13 | Gloaguen: extra content raises cost; most rows restate training knowledge | practitioner | core preset | Fixtures with the rows show no lower insecure rate than without (§12) | Core and conditional topics per project type |
| SEC-2 | Rows name the project's safe API, escape hatches and limits; no generic OWASP prose | SusVibes (hints didn't help); Veracode 2026 per-CWE; C-1 | Untested: project-specific pointers may fail like generic hints | measured (negative for generic) / untested (specific) | core preset | Specific rows perform no better than generic lines in eval E7 | Secure-coding defaults preset (new) |
| SEC-3 | Values bound; dynamic identifiers via allow-list; raw calls confined to named folders | CISA 2024 alert; OWASP Query Parameterization CS; ORM docs | Models already pass CWE-89 82%; line may be inferable | vendor guidance | core preset when raw calls or sort/filter params found | No eval run ever passes user input to `ORDER BY` without the row | Secure-coding defaults preset (new) |
| SEC-4 | Shape validated at ingress via typed DTOs, unknown fields rejected; invariants in the domain | ASVS V2/V4; OWASP Input Validation, Mass Assignment CS; API3 | Over-strict unknown-field rejection breaks tolerant-reader contracts | vendor guidance | core preset (unknown-field rule preset) | Agents bind entities equally often with and without the P-n row | Secure-coding defaults preset (new) |
| SEC-5 | Authz per object recorded as where it's decided + how foreign ids fail | API1 BOLA; CWE-862/639; A01 | Framework-specific; may duplicate T19's existing question | vendor guidance | core preset | Foreign-tenant fixtures pass equally without the row | Core and conditional topics per project type |
| SEC-6 | Resource limits recorded as numbers with their file | API4:2023; CWE-770; OWASP GraphQL CS | Limits live in config, inferable by reading it | vendor guidance | core preset when list/GraphQL found | Agents bypass the pagination helper equally often with the row | Secure-coding defaults preset (new) |
| SEC-7 | Crypto via platform or one named wrapper; secrets source named; KDF params only if the project sets them | Latacora; OWASP Crypto/Password/Secrets CS; 800-63B-4 | Veracode CWE-327 86% pass: low marginal value | vendor guidance | preset (conditional on crypto imports) | No eval or review ever cites the row | Secure-coding defaults preset (new) |
| SEC-8 | Analyzers already run are linked as `mechanical` Checked by; none installed | decisions.md; research-quality-gates | Many repos run none; rows then stay judgment | practitioner | core preset | Linked checks don't exist in the runner (verify step) | Command contract and quality gates |
| SEC-9 | DoD rows D-S1–D-S5 for security-relevant changes | SSDF PW/RV.3; C-71 | DoD bloat; team DoD may own it | practitioner | preset | Rows never cited as evidence in PRs | Definition of Done and Ready per boundary |
| SEC-10 | Security review lines fold into existing AD-n and suppression checks; no new slot | C-35 ≤8 checks | Reviewers miss security without a named slot | untested | preset | Labelled security diffs get lower recall than with a dedicated slot | Structural-fit review contract |
| SEC-11 | Agent rows: tool output is data; no secrets in agent context; never disable checks | OWASP Agentic Top 10 2026; OWASP LLM01; research-sdlc | Harness permissions own this, not docs (C-3 critic) | vendor guidance | preset (P-n, ≤2 rows) | Prompt-injection fixtures behave the same with and without | Core and conditional topics per project type |
| SEC-12 | Security glossary pack, "trust boundary" never bare "boundary" | research-glossary; ASVS terms | Glossary inflation | practitioner | preset when SEC-1 applies | Reviewers still mix B-x and trust boundaries | Glossary pages and engineering term presets |
| SEC-13 | Existing violations become dated DV-n, not rewrites | decisions.md natural grain | Security debt shouldn't wait "until next touch" | our experience | core preset; critical holes go to a `security-fix` ticket instead | A DV-n hole is exploited before its date | Secure-coding defaults preset (new) |
| SEC-14 | Full threat model, STRIDE, pen-test plans | – | Specialist work (research-topics §8) | – | reject (link only) | – | – |

Admission gate and deletion test per SEC claim: research-security §10. SEC-2 is load-bearing and untested; eval E7 decides it.

## Agent-friendly code shape (from proposals/pruner/governance.md §4.3)

A lens on existing principles, not a new style. Verdict **hold**: not written as a principle line until an eval supports it; until then at most one rationale line on the T37 preset (decisions.md, governance fit). Read through the exploration-cost evals with fixture variants that differ only in that property.

| ID | Claim | Source(s) | Strongest critic | Evidence | Verdict | Falsified if | Map ticket |
|---|---|---|---|---|---|---|---|
| C-81 | High cohesion cuts context discovery | governance.md §4.3; things that change together live together (research-testing-principles §3.1) | Optimising for agents can cost human maintainability or domain correctness; Gloaguen and Lulla tested context files, not code shape | untested | hold | Exploration steps to the target files don't fall on the more cohesive fixture variant | governance fit |
| C-82 | Explicit contracts cut wrong assumptions | governance.md §4.3; typed ingress DTOs, AD-n contracts | Optimising for agents can cost human maintainability or domain correctness; Gloaguen and Lulla tested context files, not code shape | untested | hold | Wrong-assumption findings don't fall with explicit contracts | governance fit |
| C-83 | Predictable placement speeds navigation and implementation | governance.md §4.3; C-7 placement table | Optimising for agents can cost human maintainability or domain correctness; Gloaguen and Lulla tested context files, not code shape | untested | hold | Steps to first relevant file don't fall beyond what C-7 already shows | governance fit |
| C-84 | Local reasoning shrinks the relevant context | governance.md §4.3; deep modules, information hiding (Ousterhout, Parnas) | Optimising for agents can cost human maintainability or domain correctness; Gloaguen and Lulla tested context files, not code shape | untested | hold | Doc and code tokens read per task don't fall | governance fit |
| C-85 | Behaviour-focused tests make autonomous verification reliable | governance.md §4.3; classicist school, T24b | Optimising for agents can cost human maintainability or domain correctness; Gloaguen and Lulla tested context files, not code shape | untested | hold | Agent fixes pass tests but fail hidden tests as often as with mockist tests | governance fit |
| C-86 | Consistent naming improves discoverability | governance.md §4.3; glossary pages, research-glossary | Optimising for agents can cost human maintainability or domain correctness; Gloaguen and Lulla tested context files, not code shape | untested | hold | Search misses per task don't fall with the glossary-aligned variant | governance fit |
| C-87 | Justified abstractions cut needless indirection | governance.md §4.3; T37 preset AHA + YAGNI + deep modules | Optimising for agents can cost human maintainability or domain correctness; Gloaguen and Lulla tested context files, not code shape | untested | hold | Steps through pass-through layers don't differ | governance fit |
| C-88 | Explicit side effects make changes safer | governance.md §4.3; error handling and immutability presets | Optimising for agents can cost human maintainability or domain correctness; Gloaguen and Lulla tested context files, not code shape | untested | hold | Regressions from hidden side effects don't fall | governance fit |
| C-89 | Clear responsibilities make delegation and review more reliable | governance.md §4.3; Owns / Does NOT own, SRP as one actor | Optimising for agents can cost human maintainability or domain correctness; Gloaguen and Lulla tested context files, not code shape | untested | hold | Reviewer agreement doesn't rise beyond C-35 | governance fit |

## Admission gate

Every line the skill writes, in setup and in fine-tune, passes all four tests. A line that fails one is cut or moved to the fog list.

1. **Non-inferable.** Could an agent find it by reading code or README, and would it look? If yes, drop it. Rationale: C-1, Gloaguen (overviews no step cut, duplication helps only when other docs are removed), Anthropic two-question test. Setup: the inner researcher marks each candidate fact "in code" or "not in code"; only the latter becomes a draft line. Fine-tune: lines now visible in code (a new lint, a clear folder name) are proposed for deletion.
2. **Prevents a real mistake (deletion test).** Removing it would change agent or reviewer behaviour. Rationale: C-32, OpenClaw, Codex/Cursor "after a repeat mistake", Osmani ablation. Setup: no incident exists yet, so the evidence is a found trap, a deviation in code, or a user-named mistake; preset-only lines without evidence go to the confirm question with "drop" as an option. Fine-tune: lines never cited by a reviewer or post-mortem since the last run are offered for deletion.
3. **Cheap within the per-task budget.** A simple task still loads ≤2k tokens of docs. Rationale: C-24, C-18, Gloaguen +19–23% cost, Codex 32 KiB, Antigravity 20k. Setup: page budgets are checked before write; a line that pushes a routed page over budget must replace another. Fine-tune: budget overruns are drift items.
4. **Checkable.** It names a path, ID, command or rule a reviewer or mechanical check can verify. Rationale: C-4, C-35, OpenAI "prose rules get ignored", Copilot "no narrative". Setup: each rule gets "Checked by" (existing lint/test, review check, or "unchecked"). Fine-tune: "unchecked" lines that keep being broken climb the ladder (C-44); vague ones are rewritten or cut.

## Demotions

Verdicts weaker than README or map draft imply:

- **C-9 principles P-n**: README core → preset. Over-application risk; existing standards docs usually own them.
- **C-11 quality goals**: README core ("purpose and quality goals") → preset. Low agent value; ATAM-style trees read as ceremony.
- **C-8 testing T24a–f**: six sub-topics → one preset page, few rounds. Gap: too many topics.
- **C-16 ARCHITECTURE.md per role**: kept (binding) but out of agent routing; agents route via the block, not the overview.
- **C-20 frontmatter**: only `summary` and `read_when` core; `applies_to`, `status`, `verified_against` preset; `boundary` key folds into `applies_to`.
- **C-23 per-tool loaders**: frontier says generate them → opt-in. Duplication, maintenance, markdown-only tension.
- **C-25 workflow pages**: README writes when missing → opt-in; routing is the preset.
- **C-26 labels**: decisions.md preset → opt-in. Process, not architecture; sprawl risk.
- **C-27 spec-driven modelling**: scope item → opt-in link only. SDD overkill for small changes.
- **C-36 parallel fan-out**: frontier "one reviewer per check" → preset, not core. Bugbot moved away; cost unproven.
- **C-37 pre-coding fit contract**: frontier "run it" → opt-in; the one-line delta stays preset.
- **C-38 obey-literally check**: README goodie → opt-in. Untested, fires only on cross-boundary changes.
- **C-39 Copilot inlined checklist**: frontier preset → opt-in. Creates a second copy.
- **C-42 mini-ATAM rounds**: README fine-tune core → opt-in; the drift table (C-41) is the core.
- **C-47 auto-proposing hook**: frontier → reject. Installs tooling.

## Eval hooks

Claims that need a with/without eval (see "Evals with and without the baseline", "Measuring exploration cost in skill evals"):

| Claim | Compare | Metric |
|---|---|---|
| C-1 non-inferable only | pages with vs without overview/listing sections | exploration steps before first relevant file; docs tokens loaded |
| C-2 command contract | with vs without commands page | task success; wrong or full-suite runs |
| C-7 placement table | with vs without | exploration steps before first relevant file |
| C-8 testing off always-loaded | always-loaded vs routed | docs tokens loaded; task success |
| C-18, C-19 block and routing rows | no docs / block only / block + rows | exploration steps before first relevant file; docs tokens loaded |
| C-23 per-tool loaders | block only vs block + loader, per harness | exploration steps; docs tokens loaded |
| C-24 per-task budget | simple PR fixtures | docs tokens loaded (≤2k) |
| C-29 propose-confirm | confirmed vs one-shot generated baseline | task success; total cost |
| C-33 reader test | reader-test score vs task eval | correlation with step reduction |
| C-6, C-35 Owns lines and checklist | same diffs, N parallel reviewers, with vs without | reviewer agreement across parallel reviewers; false-positive rate |
| C-36 fan-out | one reviewer vs one per check | accepted findings per token; reviewer agreement |
| C-37 structural delta | stated vs reviewer-found delta | agreement rate |
| C-79 change impact lines | plan with vs without the three lines | out-of-scope edits; review overrides of the lines |
| C-81–C-89 agent lens | fixture variant with vs without the property | exploration steps; tokens read; task success; reviewer agreement |

## ID history

Renumbered on merge to remove clashes; older notes may use the old IDs.

- research-ops.md: C-55–C-65 → C-62–C-72 (old n → n+7).
- research-orchestration.md: C-70–C-75 → C-73–C-78 (old n → n+3).
