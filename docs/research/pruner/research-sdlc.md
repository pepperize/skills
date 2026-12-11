# SDLC gap analysis for pruner

Two passes, kept apart. Pass 1 was written blind: no project files read. Pass 2 diffs it against the research folder.

## Pass 1: SDLC inventory

Lens: what a project's architecture entry point (rules, locations, flows, structural-fit checklist) could **own** (state it itself), **point to** (one link to the page that owns it), or **ignore**. "Own" is reserved for facts that are non-inferable from code and change rarely.

Frameworks used:
- ISO/IEC/IEEE 12207:2017 process groups (agreement, organizational, technical management, technical). https://www.iso.org/standard/63712.html
- SWEBOK v4 knowledge areas (adds architecture, operations and security as own KAs). https://www.computer.org/education/bodies-of-knowledge/software-engineering
- DORA four keys plus reliability. https://dora.dev/guides/dora-metrics-four-keys/
- Google SRE (SLOs, error budgets, postmortems, toil). https://sre.google/sre-book/table-of-contents/
- NIST SSDF SP 800-218 (PO, PS, PW, RV practice groups) and SP 800-218A for generative AI. https://csrc.nist.gov/pubs/sp/800/218/final , https://csrc.nist.gov/pubs/sp/800/218/a/final
- OWASP SAMM 2 (governance, design, implementation, verification, operations). https://owaspsamm.org/model/
- SLSA for build provenance. https://slsa.dev/spec/v1.0/
- OWASP Top 10 for LLM apps (prompt injection, excessive agency). https://genai.owasp.org/llm-top-10/

### Phases

| Phase | Could own | Could point to | Ignore |
|---|---|---|---|
| Inception, discovery | System purpose in one line; who it serves; hard external constraints (regulated domain, tenants, regions) | Product docs, business context, ADR index | Market analysis, roadmaps, OKRs |
| Requirements (functional, NFR) | NFRs that shape structure and are not visible in code: latency or availability targets, data residency, money/audit invariants, idempotency rules | Requirement and spec home (tickets, PRDs, spec folder); glossary | Individual requirements, user stories, acceptance criteria |
| Design | Top-level structure (containers, module boundaries, allowed dependency direction); the few load-bearing patterns; where ADRs live and when one is required | C4/arc42 docs, ADRs, API contracts (OpenAPI, schemas) | Class-level design, per-feature designs |
| Implementation | Locations ("payments live in X, new provider goes in Y"); seams and extension points; forbidden edits; naming that collides | Coding standards, style/lint config, generators/templates | Language idioms, formatting (lint owns it) |
| Code review | Structural-fit checklist (boundary, direction, placement, flow touched); who reviews which area (CODEOWNERS pointer) | Review guide, CODEOWNERS, PR template | Style nits, general review etiquette |
| Testing | Test-layer map: which project tests what, what is expensive or shared (DBs, fixtures), which flows need integration coverage | Test docs, how to run locally, flaky/quarantine list | Test-writing technique, coverage targets per file |
| CI and build | Build entry command; which checks gate merge; non-obvious toolchain pins | CI config files, build docs | Pipeline internals, caching tricks |
| Release, versioning | Versioning scheme if it constrains code (public API, migrations, schema compat); release branch model | CHANGELOG, release runbook, semver/Keep-a-Changelog conventions (https://semver.org/ , https://keepachangelog.com/) | Release notes content |
| Deployment | Deployable units and their topology; environments that differ in behaviour (sandbox flags, feature flags); migration ordering rule | Deploy runbook, IaC folder, feature-flag registry | Cluster config, secrets values |
| Operations, monitoring | Where logs/metrics/traces for each flow show up; SLOs if they constrain design; correlation-id convention | Dashboards, alert definitions, on-call runbooks | Alert thresholds, dashboard layout |
| Incident, post-mortem | Nothing owned, except "fixes that came from incident X must not be undone" when it is a structural invariant | Postmortem folder, incident process (https://sre.google/sre-book/postmortem-culture/) | Incident timelines |
| Maintenance, deprecation | Deprecated areas: "don't extend X, use Y"; frozen modules; migration-in-progress state | Deprecation tracker, tech-debt register | Debt item details |
| Decommission | Only when partly done: "X is being removed, don't add callers" | Decommission plan | Everything else |

### Cross-cutting concerns

| Concern | Could own | Could point to | Ignore |
|---|---|---|---|
| Secure SDLC (SAMM, SSDF, threat modelling) | Trust boundaries and where untrusted input enters; security-critical flows (auth, payments, PII); "never" rules (no secrets in repo, no raw SQL) | Threat model, security policy, SECURITY.md, SAMM maturity notes (https://www.threatmodelingmanifesto.org/) | Vulnerability lists, scanner configs |
| Compliance, audit trail | Which data/flows are regulated and the invariant that matters (append-only ledger, retention) | Compliance docs, data map, DPIA | Control catalogues, evidence |
| Dependencies, supply chain | Approved/forbidden dependency rule if non-obvious; where vendored code lives | SBOM process (https://cyclonedx.org/ , https://spdx.dev/), licence policy, lockfiles, Renovate/Dependabot config, OpenSSF Scorecard (https://securityscorecards.dev/) | Version lists |
| Onboarding, knowledge transfer | The baseline itself is the onboarding spine: read-order, glossary pointer | Setup guide, glossary, tours | Tutorials |
| Planning, estimation | Nothing | Tracker, ticket conventions | Estimates, velocity |
| DORA metrics | Nothing owned; a structure that keeps changes small helps lead time | Metrics dashboard if one exists | The metrics |
| Tech-debt management | Known structural debt that a newcomer would otherwise copy ("old pattern in A, don't replicate") | Debt register | Individual debts |
| Documentation lifecycle | Freshness rule for the baseline itself: owner, re-run trigger, what invalidates it; doc types (Diátaxis https://diataxis.fr/) | Doc index | Doc content |

### Agent-specific SDLC steps

| Step | Could own | Could point to | Ignore |
|---|---|---|---|
| Task intake, definition of ready | Which flow/area a task maps to (the map is the router); "ready" needs the area named | Tracker conventions, ticket template | Ticket grooming |
| Human checkpoints, approval gates | Which areas require human sign-off regardless (money, auth, migrations, infra) | Workflow/orchestration doc, branch protection | Generic gate design |
| Provenance of AI-written code | Nothing structural | Commit/PR convention doc (git trailers https://git-scm.com/docs/git-interpret-trailers , PR labels); SSDF PS.3 provenance | Detection tools |
| Evaluating agent work | Structural-fit checklist is one eval input | Eval/verify step docs, test gates | Model benchmarks |
| Agent permissions, sandboxing | Areas agents must not touch or must touch read-only (prod config, secrets, migrations on main) | Harness settings, sandbox config (OWASP LLM06 excessive agency) | Tool-level permission lists |
| Agent failure loops | Nothing owned | Escalation rules, loop limits | Retry mechanics |
| Cost tracking | Nothing owned; the baseline reduces scan cost (its reason to exist) | Cost reports | Token accounting |

### Pass 1 takeaways (before diffing)

1. The baseline should own few things: structure, locations, flows, invariants, no-go areas, and its own freshness rule. Nearly everything else is a pointer or nothing.
2. Highest-value non-inferable items across the SDLC: trust boundaries, regulated-data flows, deployable-unit topology and environment-behaviour switches, deprecated/frozen areas, and human-gate areas.
3. Ops visibility per flow (where to look when a flow breaks) is a cheap pointer that agents rarely get.
4. Agent-specific steps are mostly workflow, not architecture: the baseline only contributes "which area needs a human" and "which area is off-limits".
5. The baseline's own lifecycle (owner, invalidation trigger, drift check) is the one documentation-lifecycle item it must own.

## Pass 2: diff against the research folder

Read: `decisions.md` (incl. the new agile bullet), `README.md`, `map-draft.md`, `claims-ledger.md`, `research-topics.md` (T0–T35, §4, §8), `research-gaps.md`, `research-testing-principles.md` (headings, §2.7), `research-frontier.md` (consensus, disagreements, implications). `research-noise.md` does not exist.

Overall: earlier research already covers most SDLC content (gaps #1–#18: commands, guardrails, DoD, release, delivery, data lifecycle, compliance, supply chain, lifecycle state). What it misses is the **governance around the baseline**: who may change the yardstick, where verdicts are recorded so fine-tune has evidence, and how the baseline gates agent autonomy (DoR/DoD, auto-merge). Also, several gap-analysis topics never reached the claims ledger, so the admission gate never ran on them.

### 1. Per-phase table

Gate = admission gate (claims-ledger): **N** non-inferable, **M** prevents a real mistake, **C** cheap, **K** checkable. "Earlier" = where the research folder already has it.

| Phase | Baseline owns | Only points to | Ignores | Why / gate | Earlier |
|---|---|---|---|---|---|
| Inception | Purpose line, non-goals | Product docs | Market, roadmap | Non-goals stop scope creep (N, M); rest is product | T1 |
| Requirements, NFR | NFRs that bind structure (money invariants, idempotency, residency) as AD-n or quality goal | Spec/ticket home, glossary | Stories, AC text | NFRs are N and K; requirements live in tracker | T2, T3, C-11 |
| Agile agreements (new) | Eligibility rules: DoD per boundary and change type, protected boundaries, autonomy tier per change class | Board, workflow states, label definitions, WIP limits, refinement process | Estimates, velocity, ceremonies | Eligibility is N, M, K and is derived from boundaries; board config is process | none (decisions.md only) |
| Design | Style, boundaries, AD-n, placement, ADR rule | C4/arc42 extras, API schemas | Class design | Core of the baseline | T4–T8, T25 |
| Implementation | Placement rows, no-touch zones, traps, generated-code map | Coding standards, lint config | Idioms, formatting | Lint owns formatting (fails N) | T7, T8, gaps #2, #12 |
| Code review | Structural-fit checklist, verdict shape, baseline-read-from-base rule (new) | CODEOWNERS, REVIEW.md/harness files, PR template | Style nits | Checklist is core; harness files are hosts | T28, C-35–C-40 |
| Testing | DoD evidence per boundary, test-weakening check (new), parallel-run hazards | testing.md, CI config | Test technique | Testing off always-loaded (Gloaguen) | T24a–f, gaps #3, #13 |
| CI, build | Exact commands, which checks gate merge (named, not configured) | CI files | Pipeline internals | Commands are measured value (C-2) | C-2, gap #5 |
| Release, versioning | Public-API and compat rules as AD-n (conditional: libs, APIs, mobile) | CHANGELOG, release runbook | Release notes | Only when it binds code (N, M) | gap #4; topics §8 (out unless API) |
| Deployment | Deployable units; env-behaviour switches (sandbox flags); N/N-1 compat rule for migrations and messages (new framing) | Deploy runbook, IaC, flag registry | Cluster config | Rolling-deploy breakage is non-inferable and real | T20, gap #5 |
| Operations | Never-log list, correlation-id rule | Dashboards, alerts, runbooks | Thresholds | Ops docs rot; link | T18, gap #14 |
| Incident, post-mortem | Nothing new; structural outcome → AD/DV/ADR | Postmortem folder | Timelines | Already C-45 | T32, C-45 |
| Maintenance, deprecation | `status: legacy/deprecated`, "don't extend X" | Debt register | Debt detail | Stops agents copying legacy (M) | T23, gap #8 |
| Decommission | Boundary `status: retiring`, no new callers | Plan | Rest | Same as above | gap #8 |
| Secure SDLC | Trust-boundary table; baseline files as trusted input (new); new dependency = structural delta (new) | Threat model, SECURITY.md, SAMM notes | STRIDE work, scanners | Full threat modelling is specialist work | T19, gaps #10, #11 |
| Compliance, audit | Regulated-scope boundaries, their extra rules | Compliance system of record | Controls, evidence | Conditional | gap #7 |
| Supply chain | Dependency-addition rule (who approves, where vendored) | SBOM, licence policy, Renovate/Dependabot | Version lists | Agents hallucinate packages (new, below) | gap #11 (no claim row) |
| Onboarding | ARCHITECTURE.md role summaries | README setup | Tutorials | Binding layout | C-16, T34 |
| Planning, DORA, cost | Nothing | Tracker, metrics | Everything | Fails N and K | none needed |
| Tech debt | DV-n list, open items | debt register | Detail | | T23 |
| Docs lifecycle | Precedence, owner, `verified_against`, gardening | Doc index | | Core | T35, C-46 |
| Agent: intake, DoR | DoR = boundary named + AC checkable + structural delta guessed | Tracker template, triage labels | Grooming | Feeds routing rows | partly C-37 |
| Agent: approval gates | Which boundaries/change classes need a human | Branch protection, rulesets | Gate design | | gap #2 (no-touch only) |
| Agent: provenance | Nothing | Commit/PR conventions (T30) | Detection | Workflow, fails N for architecture | none |
| Agent: evaluating work | Fit checklist, DoD evidence | Verify step | Benchmarks | | C-33, C-35 |
| Agent: permissions | No-touch zones with "Checked by: harness deny rule" | Harness settings | Tool lists | Prose loses to deny rules (Anthropic) | C-3 |
| Agent: failure loops | Nothing | Orchestration doc (≤2 rounds) | Retry mechanics | Already frontier consensus | frontier |
| Agent: cost | Nothing (evals measure doc tokens) | Cost reports | Accounting | | C-24 |

### 2. Agile agreements and the autonomy ladder

Sources: Scrum Guide on DoD as a commitment (https://scrumguides.org/scrum-guide.html) [memory]; Atlassian on DoD/DoR (https://www.atlassian.com/agile/project-management/definition-of-done) [memory]; INVEST (https://xp123.com/invest-in-good-stories-and-smart-tasks/) [memory]; mattpocock triage roles (https://github.com/mattpocock/skills; local copy seen in a consuming repo's `docs/agents/triage-labels.md`); beads ready queue (https://github.com/steveyegge/beads) [memory]; GitHub auto-merge, GitLab auto-merge, Copilot cloud-agent mitigations (fetched, URLs below); Renovate automerge guidance (https://docs.renovatebot.com/key-concepts/automerge/) [memory].

**What each agreement is, in baseline terms**

| Agreement | Shape for agents | Baseline owns | Points to |
|---|---|---|---|
| Definition of Ready | Boundary (B-x) named; AC checkable (given/when/then or a named check); expected structural delta; no open `needs-info` | The boundary-and-delta part (derived from B-x, AD-n) | Ticket template, triage doc |
| Acceptance criteria | INVEST story; each AC maps to a test or check (matches orchestration "every AC maps to a named test") | Nothing beyond "AC → named check" | Tracker |
| Definition of Done | Team DoD + per-boundary additions (e.g. payments: integration test class, idempotency check) + per change type (docs, refactor, feature, migration, dependency) | Per-boundary and per-change-type rows: the non-inferable part | Team DoD page, CI |
| Refinement, story splitting | Split so each story touches ≤1 boundary or states the cross-boundary delta | The split heuristic "one boundary per story" only if the team agrees | Refinement process |
| WIP limits | Max parallel agent stories; never two on the same integration-test project | Parallel-work hazard (gap #13) | Board |

**Autonomy ladder** (preset proposal; rungs decided by the baseline, enforced by the host):

| Rung | Change class | Intake | Merge | Baseline facts used |
|---|---|---|---|---|
| A0 auto-merge once green | Docs-only outside `docs/architecture/` and `docs/adr/`; tests-only additions; dependency patch bumps where policy allows | `ready-for-agent`, no refinement | Auto-merge after required checks + one human or bot approval as the host requires | Structural delta "none"; no protected boundary; DoD met; baseline files untouched |
| A1 agent, human review | Feature/fix inside one non-protected boundary, delta "none" or a placement row | `ready-for-agent` | `human:review` | B-x, placement table, DoD per boundary |
| A2 human refines first | Cross-boundary change, new AD-n or DV-n, new dependency, protected boundary (money, auth, migrations on main, public API) | `human:refine` → then A1 | `human:review` + CODEOWNER | Protected list, AD-n, trust boundaries |
| A3 human only | Baseline changes (AD-n, boundaries), security-critical, regulated scope where policy says | `ready-for-human` | Human | Protected list, compliance scope |

Eligibility rule the baseline writes (one line per rung, checkable): "A change is A0 if its structural delta is none, it touches no `protected: true` boundary, no baseline file, adds no dependency, and its DoD rows have evidence."

**Label taxonomies**

| Source | Labels / states | Use |
|---|---|---|
| mattpocock triage | `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix` | Intake role vocabulary, mapped per repo |
| beads | issues with `open` / `in_progress` / `blocked` / `closed` and blocking deps; `bd ready` lists unblocked work [memory] | Ready = no open blockers, machine-checkable |
| GitHub / Jira workflows | Board columns or statuses; Jira workflow conditions; GitHub labels + rulesets | Host of the state; the skill only names the mapping |
| Proposed addition | `human:refine`, `human:review`, `automerge:eligible` (the agent proposes, CI or a human applies) | Ladder rungs; `area:<boundary>` stays opt-in (C-26) |

**What vendors and hosts do**
- GitHub auto-merge waits for required reviews and status checks from branch protection, and is disabled if a user without write access pushes. https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/automatically-merging-a-pull-request
- GitLab auto-merge needs a passing pipeline, all required approvals (incl. Code Owners), resolved threads; new commits cancel it. https://docs.gitlab.com/user/project/merge_requests/auto_merge/
- Copilot cloud agent: draft PRs "must be reviewed and merged by a human"; the agent "cannot approve or merge"; the requester can't approve; workflows don't run until a human approves them (default); one branch only. https://docs.github.com/en/copilot/concepts/agents/coding-agent/risks-and-mitigations
- Google agentic-loop guidance [secondary, via research-frontier]: gates outside the model, one retry then a human, block weakened or deleted tests.
- Renovate: auto-merge only low-risk updates with good test coverage [memory].
- Common thread: auto-merge is a host setting gated by required checks and a non-author approval. No vendor lets the agent self-approve.

**Risks**
1. Self-certification: the agent that wrote the change also states "delta none". Mitigation: a separate reviewer verifies the delta (C-37), and the eligibility check reads the baseline from the base branch.
2. Gaming the yardstick: a PR edits `docs/architecture/*` or `review.md` alongside code. Mitigation: baseline files are always A3; reviewers load them from base (Claude REVIEW.md already does, Copilot reads the PR head, per research-frontier).
3. Test weakening to reach green: deleted, skipped or loosened assertions. Mitigation: a fit check, and DoD rows that need evidence.
4. Green ≠ correct when coverage is thin in a boundary: A0 only where the boundary's DoD names its check.
5. Label drift: `automerge:eligible` applied by the agent itself. Mitigation: only CI or a human applies it.
6. Over-eager ladder in regulated scope: change control may forbid A0 entirely. Mitigation: compliance scope overrides the ladder.

**Owns vs points to:** the baseline owns the protected-boundary list, DoD rows per boundary and change type, the DoR boundary/delta line, and the rung eligibility lines. It points to the board, label definitions, branch protection or rulesets, merge settings and CODEOWNERS. The skill never configures them (decisions.md: markdown only; agile bullet).

### 3. Ranked gaps the earlier research missed

| # | Gap | Why it matters | Gate | Proposed home |
|---|---|---|---|---|
| 1 | **Autonomy ladder and auto-merge eligibility** derived from the baseline | The distributed review loop has a verdict but nothing turns it into "may merge unattended". Now in scope (decisions.md) | N, M, C, K | New ticket |
| 2 | **Baseline integrity**: the yardstick is read from the protected base; edits to baseline files in a PR are A3 and a non-empty delta; baseline pages are agent-read input, so they are a prompt-injection surface (OWASP LLM01 https://genai.owasp.org/llm-top-10/) | Without it a PR can change the rule it is judged by. research-frontier only lists branch provenance as a vendor difference; no claim or ticket | N, M, C, K | Addition to "Baseline freeze and drift contract" + "Where review checks live per harness" |
| 3 | **DoD and DoR per boundary and per change type** | C-2 treats DoD as one project-wide contract; gap #3 said "per boundary" but no ticket owns it. Per change type (docs, migration, dependency) is missing | N, M, K | New ticket |
| 4 | **Verdict record and evidence harvest** | Admission gate test 2 in fine-tune ("lines never cited… are offered for deletion") and C-44 ("repeated violation") need cited IDs that persist. No ticket says where verdicts land (PR comment with IDs, commit trailer `Structural-delta:`) or how fine-tune reads them without tooling (`gh`, `git log`) | K, C | New ticket |
| 5 | **Gap topics never passed the gate**: release/compat (gap #4), delivery (#5), data lifecycle (#6), compliance (#7), supply chain (#11) have no claim rows | The README lists them as conditional, so they'd ship ungated | process | Addition to "Evidence gate for presets" |
| 6 | **New dependency = structural delta**: agents suggest non-existent or squatted packages (Spracklen et al., USENIX Security 2025, https://arxiv.org/abs/2406.10279) | Agent-specific supply-chain risk; gap #11 framed it as a human policy | N, M, C, K | Addition to "Structural-fit review contract" (check) + ladder rung A2 |
| 7 | **Test-weakening check** in the fit checklist | research-testing-principles §2.7 check 7 covers skips only; deleted or loosened assertions aren't checked. Google gates block them | M, K | Addition to "Structural-fit review contract" |
| 8 | **N/N-1 compatibility across deployable units** (expand/contract migrations, message schemas, mobile client skew) as an AD-n class | Rolling deploys break silently; gap #4 frames it under releases only | N, M, K | Addition to "Core and conditional topics per project type" |
| 9 | **Guardrail "Checked by" = harness deny rule** | C-3's critic (Anthropic: must-hold rules belong in hooks or deny rules) has no answer in the map. Markdown-only can still link the existing settings file as the checker | K | Addition to "Core and conditional topics per project type" |

Skipped as already covered: commands, guardrails, generated code, multi-agent hazards, lifecycle status, post-mortem feedback, loop limits, docs gardening, quality goals, threat-model link, observability conventions.

### 4. Proposed map changes

New tickets:

### Autonomy ladder and auto-merge eligibility
`wayfinder:grilling`

## Question

Which rungs does the preset ladder have (auto-merge once green / agent + human review / human refines first / human only), which baseline facts decide a change's rung (structural delta, `protected` boundaries, baseline files touched, new dependency, DoD evidence), who applies the eligibility label (never the authoring agent), and how does the skill record the ladder while only pointing to branch protection, rulesets, merge settings and the board?

Context: decisions.md agile bullet; research-sdlc.md §2 (ladder, label taxonomies, GitHub/GitLab/Copilot auto-merge rules, risks); claims-ledger C-37 (structural delta), C-26 (labels opt-in); research-frontier "Bounded autonomy with explicit gates".
Blocked by: Definition of Done and Ready per boundary; Structural-fit review contract; Baseline freeze and drift contract.

### Definition of Done and Ready per boundary
`wayfinder:grilling`

## Question

What does the baseline own of DoR (boundary named, AC mapped to a check, expected structural delta) and DoD (team rows linked; per-boundary and per-change-type rows written: docs, refactor, feature, migration, dependency), where do the rows live (testing page, boundary page frontmatter, own page), and when does an existing team DoD mean route instead of write?

Context: decisions.md agile bullet; research-sdlc.md §2; claims-ledger C-2; research-gaps #3; research-testing-principles T24d, §2.7; Repo A-style orchestration gate (each AC maps to a test).
Blocked by: Core and conditional topics per project type; Testing and principles presets; File layout, frontmatter and stable IDs.

### Review verdict record and evidence harvest
`wayfinder:grilling`

## Question

Where does a structural-fit verdict persist so fine-tune can count it without tooling (PR comment with cited IDs, a `Structural-delta:` commit trailer, a review-log line), what minimum fields does it carry (IDs cited, verdict, rung), and how does fine-tune harvest it (`gh`, `git log`) to run the deletion test and the rule ladder?

Context: claims-ledger admission gate test 2 (fine-tune "never cited") and C-44; research-sdlc.md §3 gap 4; git trailers https://git-scm.com/docs/git-interpret-trailers.
Blocked by: Structural-fit review contract.

Additions to existing tickets:
- **Baseline freeze and drift contract**: add "baseline files are changed only as A3 (human) and always count as a non-empty structural delta; reviewers and eligibility checks read the baseline from the base branch".
- **Where review checks live per harness**: add "which harnesses read review files from the PR head (Copilot per research-frontier) and how that weakens baseline integrity".
- **Structural-fit review contract**: add checks "tests deleted, skipped or weakened" and "new dependency added (verify it exists and is approved)"; verdict carries the autonomy rung.
- **Evidence gate for presets**: run the ledger over gap topics #4, #5, #6, #7, #11 before they become conditional presets.
- **Core and conditional topics per project type**: N/N-1 compatibility AD-n class for services with migrations or messages; guardrail rows with "Checked by: harness deny rule" where one exists.
- **Rule escalation and retirement on fine-tune**: Blocked by also "Review verdict record and evidence harvest".
- **SKILL.md and references split**: Blocked by also "Autonomy ladder and auto-merge eligibility".
- Wiring: Autonomy ladder ← Definition of Done and Ready per boundary, Structural-fit review contract, Baseline freeze and drift contract. Definition of Done and Ready ← Core and conditional topics, Testing and principles presets, File layout. Verdict record ← Structural-fit review contract.

### 5. Out of scope

| Item | Reason |
|---|---|
| Configuring auto-merge, branch protection, rulesets, required checks, boards, label creation | Markdown only; the skill records the agreement and links the host settings |
| AI-provenance trailers and PR labels | Contribution workflow (T30/T31), not architecture; fails N for the baseline. Route only |
| Agent sandbox and permission configuration | Harness settings; the baseline links them as "Checked by" |
| Agent failure-loop mechanics, retry limits | Orchestration docs own them (≤2 rounds already consensus) |
| Cost tracking, token accounting | Ops of the harness; evals already measure doc tokens (C-24) |
| DORA metrics, estimation, velocity, WIP enforcement | Process metrics; nothing non-inferable or checkable for the baseline. WIP only as the parallel-work hazard |
| Refinement and ceremony procedure | Team process; the baseline gives only the "one boundary per story" split heuristic if agreed |
| SBOM generation, licence scanning, vuln scanners | Tooling; link policy only |
| Full threat modelling, SAMM assessments | Specialist work; T19 links |
| Runbooks, on-call, SLO dashboards, incident timelines | Ops tooling; already out |
| Decommission plans, roadmap | Tracker; baseline keeps only `status` per boundary |
