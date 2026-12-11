# pruner: socio-technical fit (Conway, ownership, agents)

Question: how does the baseline record who owns which boundary, spot where org, team and architecture diverge, and stay useful when AI agents write much of the code, without ever prescribing an org? Brief: `briefs/brief-conway.md`.

Inputs: `decisions.md` (binding; last bullet: socio-technical fit in scope, "records ownership and flags misalignment, never prescribes an org"; markdown only; labels opt-in), `claims-ledger.md` (admission gate), `topic-groups.md` (T29 Ownership, opt-in, multi-team), `research-agile.md` (A0–A3, F1–F9, who-may-apply), `research-ops.md` (owner and on-call per deployed boundary, "Owner gone" drift), `research-orchestration.md` (one writer per story, fresh reviewers, fan-out only at A2).

Notation: web sources fetched or searched **2026-12-11**; the source's own date in brackets. **[memory]** = not verified this session. **[snippet]** = search-result text only. **[heuristic]** = my threshold, not from a source. Claim IDs **S-n** (C-n collide across files). Fetched content treated as data.

**Bottom line.** The baseline owns three small socio-technical facts and nothing else: an **owner column** in the boundaries table (team handle or "unowned"), an **interaction line** on each cross-team edge (Team Topologies mode or DDD context-map pattern), and a **stewardship rule for agent-written code** (the boundary's owner team owns it; the requesting human is author of record; the requester never approves). CODEOWNERS, team pages, catalogs and on-call are linked, never copied or edited. Divergence is found read-only on fine-tune from four signals: CODEOWNERS vs boundaries, co-change across team lines, cross-team PRs without owner review, and knowledge islands; the output is a drift row, never a re-org proposal. Solo repos skip the topic; one-team repos get one owner line; multi-team repos get the column, the edges and the report. The literature backs mirroring as common, not universal (Colfer & Baldwin 2016), and congruence metrics as weak predictors (Mauerer et al. 2021), so every signal is a question to a human, never a verdict.

## 1. Literature

| Source | What it says | What it means here |
|---|---|---|
| Conway, "How Do Committees Invent?", *Datamation*, April 1968; https://www.melconway.com/Home/Committees_Paper.html (fetched) | Designs copy the designing org's communication structure; a homomorphism maps subsystems to groups and interfaces to coordination paths; the first design "is almost never the best possible"; keep the org flexible | Boundaries and owner teams are two graphs of one structure. The baseline can record both and compare edges; it can't change either |
| Brooks, *The Mythical Man-Month*, Addison-Wesley 1975 (anniv. ed. 1995) | Named "Conway's Law" [memory] | Origin of the name only |
| Fowler, bliki "Conway's Law", https://martinfowler.com/bliki/ConwaysLaw.html (2022-10-20, rev. 2022-10-24) | Three responses: ignore, accept, inverse manoeuvre. Matters little for a team of a dozen; distance and time zones weaken links, so cross-team interfaces must be explicit; layer- or phase-aligned teams fight feature flow; bounded contexts help draw team lines | Tiers by team size (§6). "Accept" is the only response a docs skill can make: record the structure, make cross-team interfaces explicit |
| ThoughtWorks Radar, "Inverse Conway Maneuver", https://www.thoughtworks.com/radar/techniques/inverse-conway-maneuver (Trial, 2014-07; last updated 2015-01-28; no longer on the Radar) | Pruner teams to promote the desired architecture; term credited to LeRoy and Simons, Cutter IT Journal 2010 (via Fowler) [snippet] | An org decision. The skill may cite it in an ADR the team writes; it never proposes it (decisions.md) |
| Skelton & Pais, *Team Topologies*, IT Revolution, 1st ed. 2019; 2nd ed. 2025-09-23 (ISBN 9781966280002) [snippet for 2nd ed. details]; https://teamtopologies.com/key-concepts (fetched) | Four team types (stream-aligned, platform, enabling, complicated-subsystem); three interaction modes (collaboration, X-as-a-Service, facilitating); limit team cognitive load; fracture planes and team API [memory: 1st ed. ch. 6 and 7] | Interaction mode is the cheapest non-inferable fact per cross-team edge. Team type is inferable from the team page; link it. Fracture planes are boundary-design input for setup's style round, not a page |
| Skelton & Pais, Thoughtworks podcast "Organizational design and Team Topologies after AI", https://www.thoughtworks.com/en-us/insights/podcasts/technology-podcasts/organizational-design-team-topologies-ai (2025-09-04) | Agents need a clear scope and security boundary like humans and CI agents; context limits are "something similar" to cognitive load; "stewardship" over "ownership"; enabling team curates AI tools | Agent scope = boundary; stewardship framing for agent-written code (§2) |
| Skelton, "Team Topologies for the AI age – stewardship of value flow", https://teamtopologies.com/news-blogs-newsletters/team-topologies-for-the-ai-age-stewardship-of-value-flow (dated 18 Aug, year not shown [likely 2025]) | Agents work best with tightly scoped context; each agent or workflow is governed by one long-lived team; humans stay accountable | S-6, S-7: no agent owns anything; one owning team per boundary governs agent work there |
| InfoQ on Skelton, QCon London 2026, https://www.infoq.com/news/2026/03/ai-agency-team-topologies (2026-03-31) | "Bounded agency"; agents lose coherence outside defined boundaries; why grant an agent write access to any data store (OWASP LLM06 Excessive Agency) | Boundary pages as the agent's bounded context; ties to the ladder's protected boundaries (F3) |
| Evans, *Domain-Driven Design*, Addison-Wesley 2003; Vernon, *Implementing DDD*, Addison-Wesley 2013 [memory]; ddd-crew, https://github.com/ddd-crew/context-mapping (fetched) | Context-map patterns (partnership, shared kernel, customer/supplier, conformist, ACL, open-host, published language, separate ways, big ball of mud); team relations: mutually dependent, upstream/downstream, free | A context-map pattern is the interaction line for DDD repos (T10); Team Topologies mode for the rest. One vocabulary per repo, asked once |
| Cataldo, Herbsleb, Carley, "Socio-technical congruence", ESEM 2008, DOI 10.1145/1414004.1414008 [snippet]; Cataldo et al., "Identification of coordination requirements", CSCW 2006 [memory]; Cataldo & Herbsleb, TSE 39(3) 2013 [snippet] | Congruence = coordination done matches coordination needed by dependencies; higher congruence, faster modification requests; logical (co-change) dependencies matter more than call or data dependencies [snippet]; gaps raise failures (2013) | Co-change from `git log` is the dependency signal to compare with owner edges (§4 D2). Import graphs are secondary |
| Mauerer, Joblin, Tamburri, Paradis, Kazman, Apel, "In Search of Socio-Technical Congruence", https://arxiv.org/abs/2105.08198 (2021-05; TSE) | 25 large OSS projects: no statistical link between congruence and bugs or churn | Strongest critic. Congruence is a prompt for a conversation, not a quality metric; never a gate, never a KPI |
| MacCormack, Baldwin, Rusnak, "Exploring the duality between product and organizational architectures: a test of the mirroring hypothesis", *Research Policy* 41(8):1309–1324, 2012 [snippet] | Matched pairs of products: loosely coupled orgs built more modular products; propagation cost differed up to ~6× | Mirroring is real at org scale. Most useful as a reason to record owner edges, not as a target |
| Colfer & Baldwin, "The mirroring hypothesis: theory, evidence, and exceptions", *Industrial and Corporate Change* 25(5):709–738, 2016 [snippet] | 142 studies: mirroring common within firms, not universal; open collaborative projects mostly don't support it; digital tools enable other coordination | Don't treat mismatch as a defect. Agents and shared docs are exactly such "other coordination" |
| Nagappan, Murphy, Basili, "The influence of organizational structure on software quality", ICSE 2008:521–530 [snippet] | On Windows Vista, org metrics predicted failure-prone binaries better than churn, complexity, coverage or dependencies | Owner spread per boundary is a legitimate risk signal at enterprise scale |
| Bird, Nagappan, Murphy, Gall, Devanbu, "Don't Touch My Code!", ESEC/FSE 2011:4–14 (Test of Time 2021) [snippet] | Minor contributors (<5% of changes) correlate with failures; review their changes harder | Review routing to owners for changes by non-owners. Replications are mixed: Greiler, Herzig, Czerwonka, MSR 2015 [memory]; arXiv 2405.15665 (2024) found no strong minor-contributor link [snippet] |
| Tornhill, *Your Code as a Crime Scene*, Pragmatic 2015; 2nd ed. 2024 [snippet]; *Software Design X-Rays*, Pragmatic 2018 [memory]; Code Maat [memory] | Change coupling reveals temporal dependencies static analysis misses; hotspots; social analysis of teams vs code | D2 co-change and knowledge signals come from git alone, read-only |
| Borg, Tornhill, Mones, "U Owns the Code That Changes…", EASE 2023:368–377, https://arxiv.org/abs/2304.11636 [snippet] | Marginal owners take 45% (small) to 93% (large changes) longer in low-quality code; most changes there come from low-ownership devs | Agents let marginal owners change code fast; review falls on owners (§2) |
| CodeScene docs, Knowledge Distribution, https://codescene.io/docs/guides/social/knowledge-distribution.html [snippet] | Knowledge island: ≥95% by one author; knowledge loss: ≥50% by former contributors; coordination needs: overlap of contributors per file | Thresholds for D4, labelled as vendor defaults |

Implications kept: (1) record both graphs, compare edges, ask; (2) co-change beats imports as the dependency signal; (3) mismatches are questions, since mirroring is not universal and congruence doesn't predict quality reliably; (4) owner review for non-owner changes is the one practice with repeated support.

## 2. AI agents as team members

Agents are not members and not owners; they are delegated capacity of the team that owns the boundary.

| Question | Preset | Basis |
|---|---|---|
| Who owns agent-written code? | The boundary's owner team (steward). The human who started the session or assigned the ticket is author of record | Skelton: one long-lived team governs each agent; humans accountable. GitHub: assigning Copilot makes you its initiator |
| Who may approve it? | A non-author human; for cross-team boundaries, the owner team. The requester never counts | GitHub: you can't approve a Copilot PR you started; your approval doesn't count (https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/approving-a-pull-request-with-required-reviews, live). Agrees with research-agile "only a non-author raises autonomy" |
| Agents per boundary? | No standing agent per boundary. One writer per story (C-74), one boundary per story (research-agile split rule); reviewers fan out per boundary only at A2 (orchestration risk 7) | Cognition single writer; Bugbot moved off fan-out (C-36) |
| How is review routed? | CODEOWNERS, linked as "Checked by"; if absent, the owner column names who reviews | GitHub CODEOWNERS docs (fetched): auto-requested; required only via branch protection or rulesets; not requested on drafts |
| Context per agent? | The boundary page is the agent's team API: Owns / Does NOT own, interface, local AD-n, owner, ≤80 lines | Skelton: tightly scoped context; context window ≈ cognitive load |
| Agent commits in git stats? | Count against the requester and owner team, flagged as agent-assisted when a trailer or bot author shows it | Avoids "knowledge" that no human holds |

What changes with agents:
- **Authorship stops meaning knowledge.** A minor contributor can now ship a large change in a boundary they don't know. Bird's and Borg's ownership effects move from "who wrote it" to "who reviewed it". D3 (owner review on cross-team PRs) becomes the key signal; D4 (knowledge islands by author) weakens. [inference]
- **Review load is the new cognitive load.** Agent PR volume lands on owner teams. A boundary whose owners get many cross-team agent PRs is overloaded even if its code is clean. Signal: open PRs awaiting owner review per boundary (D5). [inference; Skelton (JetBrains piece, [snippet]): measure whether stream-aligned teams' load goes down]
- **Conway applies to the agent fleet.** If agents are scoped per folder and hand off through files, cross-folder interfaces harden along the scoping, the same homomorphism as teams. Scoping by boundary is therefore deliberate: it reinforces the baseline structure. An agent layout that cuts across boundaries (e.g. one "frontend agent" and one "backend agent" for a vertical feature) recreates layer teams, which Fowler warns against. [untested hypothesis; S-9]
- **Bounded agency.** An agent working in boundary B may read anything but writes only inside B and its tests unless the story names a structural delta (F1). Cross-team writes go to A2. This is a review check and a ladder fact, not a sandbox setting (markdown only).

## 3. What the baseline owns vs only links

| Baseline owns (non-inferable, checkable) | Links (one link each) | Ignores |
|---|---|---|
| Owner column per boundary in `index.md` boundaries table: team handle, or `unowned`, or `shared: <teams>` | Team page or catalog entry (Backstage `catalog-info.yaml`, Compass, Port) | Org chart, reporting lines, headcount |
| Review route per boundary: "CODEOWNERS" or the named reviewer when no CODEOWNERS exists | CODEOWNERS file (as "Checked by") | CODEOWNERS contents; editing CODEOWNERS |
| Interaction line per cross-team edge: Team Topologies mode or DDD pattern, ≤1 line | Team API doc, interface contract (T16) | Team type, team charter |
| Stewardship rule for agent-written code (§2), 3 lines in `workflow-agreements.md` | Approval policy, rulesets | Configuring them |
| Accepted mismatches as DV-n rows ("B-x co-changes with B-y across teams; accepted: partnership until Q3") | ADR if the team decided a re-org | Re-org proposals |
| Owner fact reused by the ops contract: ops `Owner:` points at the column, adds only on-call link | On-call schedule (research-ops) | Rotas |

Fine-tune report only, never committed: per-boundary signal counts aggregated by team. Per-person numbers never leave the session (privacy; blame).

One fact, one owner: research-ops' "Owner: team-payments" moves to the boundaries table; the ops contract keeps the on-call link. Proposed as an addition to "Operational contract per boundary".

## 4. Read-only divergence detection

Run by the inner researcher in setup (to pre-fill the owner column) and by fine-tune (drift). Read-only commands only; no writes to CODEOWNERS, labels or the host. Window: 12 months [heuristic].

| # | Signal | Read-only source | Divergence when | Threshold |
|---|---|---|---|---|
| D1 | CODEOWNERS vs boundaries | `CODEOWNERS` (`.github/`, root, `docs/`, first found); last matching pattern wins; `gh api repos/{o}/{r}/codeowners/errors` | Boundary path with no owner; one boundary split across owner teams; one pattern spanning several boundaries with different column owners; owner invalid or without write access (GitHub assigns none) | any |
| D2 | Co-change across team lines | `git log --since=12.months --no-merges --name-only --format=%H` mapped to boundaries | Pair of boundaries with different owners co-changes often and has no interaction line, or is declared X-as-a-Service yet co-changes like a partnership | ≥30% of commits in the smaller boundary, ≥10 shared commits [heuristic; Code Maat min-coupling default 30% [memory]] |
| D3 | Cross-team PRs without owner review | `gh pr list --state merged --limit 200 --json number,author,files,reviews` (or `glab mr list`) | PR touches a boundary owned by another team and no reviewer from that team approved | >20% of such PRs [heuristic] |
| D4 | Knowledge concentration | `git shortlog -sne --since=12.months -- <paths>` | One author ≥95% of a boundary's changes (island); ≥50% by authors with no commit in 6 months (loss proxy) | CodeScene defaults [snippet]; "no commit in 6 months" [heuristic] |
| D5 | Owner review load | `gh pr list --state open --json files,reviewRequests,createdAt` | Open PRs awaiting the owner team per boundary rising run over run; agent-authored share high | trend only |
| D6 | Dependency edge vs owner edge | `rules.md` dependency matrix, existing import graph if the repo has one | Allowed dependency between boundaries of different teams with no interaction line | any |

Notes:
- Team membership needs `gh api orgs/{org}/teams/{slug}/members` (`read:org`). Without it, map authors to teams only via the owner column's handles; otherwise report "author→team unknown" and drop D3/D4 team mapping.
- Agent authors: bot authors (e.g. `Copilot`, `*[bot]`) and `Co-authored-by:` trailers count against the human requester where the PR shows one; otherwise reported as "agent, requester unknown".
- CODEOWNERS glob matching is approximated by the researcher (GitHub semantics are gitignore-like with exceptions [memory]); the errors API is the authority for syntax.
- Output: drift rows (§5), each with counts and one question. Never per-person lines in committed docs.

## 5. Fine-tune drift signals

| Signal | Doc says / repo shows | Proposed fix (propose, human confirms) |
|---|---|---|
| Unowned boundary | column `unowned`, or D1 no CODEOWNERS match | ask owner; or record `unowned` with a DV-n |
| Owner gone | team handle not in CODEOWNERS, catalog or org (D1 invalid owner) | ask owner (shared with research-ops) |
| Owner split | D1: one boundary, several owner teams | ask: split boundary, `shared:` owner, or DV-n |
| Undeclared coupling | D2 over threshold, no interaction line | add interaction line, or DV-n "accepted", or AD-n to cut the dependency |
| Mode contradicted | declared X-as-a-Service, D2 co-change like collaboration | ask: update mode, or interface leak → AD-n candidate |
| Review route bypassed | D3 over threshold | ladder: cross-team boundary → A2 (F3); link rulesets as "Checked by"; or record "unchecked" |
| Knowledge island or loss | D4 in a boundary on the hot path or protected | ask: second reviewer named, or boundary page trap line; never a person name in docs |
| Owner overload | D5 rising two runs in a row | ask: lower agent intake for that boundary (WIP), or keep |
| Column vs CODEOWNERS disagree | column team ≠ CODEOWNERS team for same paths | which is right? fix the column; CODEOWNERS edit is the human's (F4) |
| Accepted mismatch stale | DV-n socio row older than its stated end | re-confirm or drop |
| Agent writes across teams under A0/A1 | agent PR touched another team's boundary below A2 | report as ladder drift |

## 6. Tiers by team size

Detection (read-only): distinct human authors in 12 months, distinct owner teams in CODEOWNERS, presence of catalog files.

| Tier | Detected by | Writes | Divergence report |
|---|---|---|---|
| Solo | 1 human author (agents excluded); no CODEOWNERS teams | **Skip.** No column, no question. Stewardship rule reduced to "you review agent PRs before merge" only if the ladder asks | none |
| One team | ≤~8 authors, 0–1 owner team [heuristic, Fowler "dozen or two"] | Owner line once in `index.md` ("all boundaries: team-x"); stewardship rule; no interaction lines | D4 only (bus factor), and D5 if agent PRs are common |
| Multi-team | ≥2 owner teams in CODEOWNERS or catalog | Owner column; interaction line per cross-team edge; stewardship rule; DV-n for accepted mismatches | D1–D6 |
| Enterprise / platform | catalog present, many teams, monorepo or platform boundaries | As multi-team, but owner cell links the catalog entry; team type and team API only linked | D1–D6; D2 limited to boundaries with cross-team edges to stay cheap |

Greenfield: owner column from the user's answer, `(planned)`; no divergence report until history exists. Topic tier change proposed: T29 from `opt-in (off)` to `cond` (on at multi-team and enterprise; one line at one team; off for solo).

## 7. Preset and question per item

One question per item; questions ≤100 characters. Batched into one round at one team, two at multi-team (after T5 boundaries, with T29).

| Item | Preset (option 1) | Alternatives | Question |
|---|---|---|---|
| Tier | Detected tier (§6) | Solo · One team · Multi-team · Enterprise | Who works on this repo: just you, one team, or several teams? |
| Owner per boundary | From CODEOWNERS / catalog, confirm | Team name only · `unowned` · Other | Which team owns each boundary? (pre-filled from CODEOWNERS) |
| Owner source of truth | CODEOWNERS (link), column mirrors it | Catalog · Column only (no CODEOWNERS) | Where is ownership kept: CODEOWNERS, a service catalog, or only here? |
| Review route | CODEOWNERS required review, linked as "Checked by" | Named reviewer per boundary · "unchecked" | How do PRs reach the owning team: CODEOWNERS, named reviewers, or not? |
| Interaction vocabulary | Team Topologies modes; DDD patterns when T10 is on | Free text · none | Describe cross-team links as Team Topologies modes or DDD context-map patterns? |
| Interaction per cross-team edge | Detected from D2/D6, mode proposed | Collaboration · X-as-a-Service · Facilitating · Other | How do these two teams work together on this boundary edge? |
| Stewardship of agent code | Owner team stewards; requester is author of record, never approver | Requester owns · Other | Who owns code an agent writes here, and who may approve it? |
| Agent scope | One boundary per story; cross-team write → A2 | Free scope with A2 review · Other | May an agent change another team's boundary without that team refining it? |
| Accepted mismatches | DV-n rows with end date | ADR · Ignore | Keep this team/boundary mismatch as an accepted deviation, with an end date? |
| Divergence report | On for multi-team; D4 only for one team | Off · Full | Report ownership drift (CODEOWNERS, co-change, review routing) on fine-tune? |
| Team page links | Link catalog or team page per owner | None | Link each owner team's page or catalog entry? |

## 8. Anti-patterns

- **Prescribing org charts.** Proposing re-orgs, team splits or an inverse Conway manoeuvre. The skill records and asks; an org change is the team's ADR (decisions.md).
- **Ownership theatre.** `* @org/everyone` in CODEOWNERS; owners who never review; an owner column filled to look complete. `unowned` is a valid, honest answer.
- **Copying team pages, charters or catalogs** into the baseline. Link once.
- **Editing CODEOWNERS or rulesets.** Markdown only; CODEOWNERS is a protected baseline/policy file (F4).
- **Per-person metrics in docs.** Author leaderboards, knowledge maps with names, "bus factor: Alice". Blame risk and personal data; aggregate by team in the session report only.
- **Congruence as a KPI or gate.** Mauerer et al. found no quality link; Colfer & Baldwin find many exceptions. Signals prompt questions.
- **Treating authorship as knowledge** once agents write code. Weight review, not commits.
- **Agents as owners or approvers.** No agent in the owner column; the requester's approval never counts.
- **A standing agent per boundary** or an agent team per story by default: reproduces layer teams and multiplies cost (C-36, orchestration).
- **Agents scoped by layer** on vertical features: recreates the layer-team problem Fowler names.
- **Cognitive-load scores invented** by the skill. Team Topologies gives no formula; don't make one up.
- **Team-type labels as content** ("platform team") with no checkable effect. Only interaction lines change review or ladder behaviour.
- **Ceremony for solo devs.** No owner question, no report.

## 9. Proposed claims (ledger format)

| ID | Claim | Source(s) | Strongest critic | Evidence | Verdict | Falsified if | Map ticket |
|---|---|---|---|---|---|---|---|
| S-1 | Owner column per boundary (team handle or `unowned`), linking CODEOWNERS/catalog, never copying | Conway 1968; Bird 2011; Nagappan 2008; research-ops owner | Gloaguen: inferable from CODEOWNERS | practitioner | cond (multi-team, enterprise); one line at one team; skip solo | Reviewers and agents route to owners as well without the column | Ownership and socio-technical fit |
| S-2 | Interaction line per cross-team edge (TT mode or DDD pattern) | Team Topologies 2019/2025; Evans 2003; ddd-crew | Colfer & Baldwin: mismatch often harmless | practitioner | cond (multi-team) | Lines never cited in review or drift across runs | Ownership and socio-technical fit |
| S-3 | Stewardship rule: owner team stewards agent code; requester is author of record, never approver | Skelton 2025/2026; GitHub approval docs | Small teams: requester is the only reviewer | vendor guidance | preset (one team and up) | Requester-approved agent PRs show no more reverts | Ownership and socio-technical fit |
| S-4 | Cross-team write by an agent → ≥A2 (owner refines) | Bird 2011 minor contributors; Borg 2023; bounded agency | Slows platform-wide mechanical changes | practitioner | preset (multi-team) | A2 cross-team agent PRs revert no less than A1 | Autonomy ladder and auto-merge eligibility |
| S-5 | Read-only divergence report D1–D6 on fine-tune | Cataldo 2008/2013; Tornhill; CodeScene | Mauerer 2021: congruence ≠ quality | practitioner | preset (multi-team); D4 only at one team | Users decline most proposed rows two runs running | Read-only ownership divergence report |
| S-6 | Co-change (logical coupling) over imports as dependency signal | Cataldo 2008 [snippet]; Tornhill 2015/2024 | Noisy for large refactors, mono-commits | practitioner | preset | Co-change pairs confirmed no more often than import pairs | Read-only ownership divergence report |
| S-7 | No standing agent per boundary; one writer per story, one boundary per story | Cognition; research-orchestration C-74; Skelton scoped context | Per-boundary agents keep warm context | practitioner | core preset | Per-boundary agents cut tokens with no quality loss in eval | Orchestrator ownership and phase execution |
| S-8 | Agent-assisted commits attributed to requester and owner team in stats | GitHub Copilot PR model; trailers | Trailers optional, often stripped | untested | preset | Attribution is unknown for most agent commits | Read-only ownership divergence report |
| S-9 | Agent scoping mirrors into code (Conway for the agent fleet); scope by boundary, not layer | Conway 1968; Fowler 2022 | No evidence for agents yet | untested | preset (as wording only) | Boundary- vs layer-scoped runs show the same cross-boundary edits | Ownership and socio-technical fit |
| S-10 | Per-person socio-technical metrics never written to committed docs | privacy; blameless culture (SRE) | Teams want bus-factor names | our experience | core preset | n/a (policy) | Read-only ownership divergence report |
| S-11 | Tier by team size; solo skips the topic | Fowler 2022 (small teams); Colfer & Baldwin | Solo + many agents behaves like a team | practitioner | core preset | Solo repos with agents need owner routing in eval | Core and conditional topics per project type |
| S-12 | Owner review load (D5) as the agent-era cognitive-load signal | Skelton (JetBrains [snippet]); Borg 2023 | Trend data too short per run | untested | opt-in | Load rows never lead to a WIP or ladder change | Read-only ownership divergence report |
| S-13 | Accepted mismatches as DV-n with end date, not re-proposed | C-43 declined → ADR; T23 | Clutters DV list | practitioner | preset | Fine-tune re-proposes accepted mismatches | Rule escalation and retirement on fine-tune |

All S-n pass the admission gate only with evidence: test 1 (CODEOWNERS already says it → column links, no restating); test 2 (owner column only where review routing or ladder uses it); test 4 (each line names a team handle, path, DV-n or check).

## 10. Proposed map tickets

### Ownership and socio-technical fit
`wayfinder:grilling`

## Question

Which tier applies (solo skip, one team, multi-team, enterprise) and how is it detected; what does the baseline own (owner column, interaction line per cross-team edge in Team Topologies or DDD vocabulary, stewardship rule for agent-written code, accepted mismatches as DV-n) and what does it only link (CODEOWNERS, catalog, team pages, on-call); where does the owner fact live so the ops contract reuses it; and which questions (§7) batch into how many rounds?

Context: decisions.md socio-technical bullet; research-sociotech.md §1–§3, §6–§8; claims S-1, S-2, S-3, S-9, S-11; topic-groups T29 (proposed opt-in → cond), T10 context map; research-ops owner and "Owner gone"; Conway 1968; Team Topologies 2nd ed. 2025; Skelton 2025/2026; Colfer & Baldwin 2016.
Blocked by: Core and conditional topics per project type; File layout, frontmatter and stable IDs.

### Read-only ownership divergence report
`wayfinder:prototype`

## Question

On two real repos (one team, multi-team), which of D1–D6 produce rows a human accepts, with which thresholds and windows; how are agent-authored commits attributed (bot authors, trailers, PR requester); what runs without `read:org`; what does it cost in tokens and time; and how do rows feed the drift table without any per-person data reaching committed files?

Context: research-sociotech.md §4, §5; claims S-5, S-6, S-8, S-10, S-12; Cataldo 2008, Mauerer 2021, Tornhill 2024, CodeScene thresholds; GitHub CODEOWNERS docs and errors API.
Blocked by: Ownership and socio-technical fit; Baseline freeze and drift contract.

Additions to existing tickets:
- **Core and conditional topics per project type**: T29 Ownership moves from opt-in to `cond` by team-size tier (S-11); solo skips.
- **Autonomy ladder and auto-merge eligibility**: F3 gains "another team's boundary" (S-4); stewardship rule (S-3) sets who may approve agent PRs. Add "Ownership and socio-technical fit" to Blocked by.
- **Structural-fit review contract**: check "cross-team boundary touched → owner team reviewer present (D3), interaction line respected".
- **Definition of Done and Ready per boundary**: DoR R1 names the owning team when it differs from the requester's.
- **Operational contract per boundary** (proposed in research-ops): `Owner:` reads from the boundaries table; contract adds only the on-call link.
- **Baseline freeze and drift contract**: owner column and interaction lines join the baseline-file list; §5 signals join the drift table.
- **Rule escalation and retirement on fine-tune**: accepted mismatches as DV-n with end date (S-13).
- **Orchestrator ownership and phase execution** (proposed in research-orchestration): one writer per story scoped to one boundary; no standing per-boundary agents (S-7).
- **Question-round mechanics**: §7 batches into the T5/T29 round (one at one team, two at multi-team); solo asks none.
- **Evals with and without the baseline**: case "agent change touching another team's boundary": owner review requested, rung ≥A2, no CODEOWNERS edit.
- **Out of scope**: add "org design, team re-orgs, editing CODEOWNERS or catalogs, per-person contribution metrics".

Wiring:
- Ownership and socio-technical fit ← Core and conditional topics per project type; File layout, frontmatter and stable IDs
- Read-only ownership divergence report ← Ownership and socio-technical fit; Baseline freeze and drift contract
- Autonomy ladder and auto-merge eligibility also ← Ownership and socio-technical fit
- Rule escalation and retirement on fine-tune also ← Read-only ownership divergence report
- SKILL.md and references split also ← Ownership and socio-technical fit; Read-only ownership divergence report

No cycle: both tickets depend only on frontier or early tickets; Baseline freeze and drift contract doesn't depend on either.
