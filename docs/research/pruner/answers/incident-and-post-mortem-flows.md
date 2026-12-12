# Incident and post-mortem flows
Status: proposed answer, not decided.

## Answer

**1. Pool status.** Three items, only the first is on by default.

| Item | Status | Offered when | Built in |
|---|---|---|---|
| Post-mortem feedback (fine-tune step, not a flow) | preset, every project (decided, C-45) | always; idle until a PIR exists | v1 |
| `/post-mortem` | opt-in (decided, C-68) | ≥1 `deployed` boundary, or a post-mortem home is detected | v1 |
| `/incident` | opt-in (C-69) | ≥1 `deployed` boundary with `Agent access` ≠ `none` and a linked incident process | after v1 (spec kept, not offered in v1 setup) |

Round 10 question (≤100 chars): "Where do post-mortems live, and should a /post-mortem flow draft them?" Options: 1 Link the existing home; fine-tune harvests feedback (preset) · 2 Also add `/post-mortem` · 3 Start `docs/postmortems/` and add `/post-mortem` · Other. No home and no deployed boundary: the question is skipped and the feedback step stays idle.

**2. What each flow loads, does and never does.**

| | `/post-mortem` | `/incident` |
|---|---|---|
| Input | incident record link or incident hand-off file | incident record link, named human incident manager (IM) |
| Loads | Operate profile: `operations.md#b-x` of touched boundaries; PIR template; that boundary's catalog row and AD-n/trap lines (to cite IDs); incident process link | Operate profile only: `operations.md#b-x`, incident process link. Never dashboards, runbook bodies, raw logs |
| Steps | 1 intake: type, severity, trigger met? · 2 timeline from the record (human fills gaps) · 3 causes: proximate, root (five whys), happened before?, on backlog? · 4 actions: verb + outcome, owner, ticket, due · 5 baseline feedback per §4 · 6 blameless check, then save as `Status: draft` | 1 confirm IM and record · 2 scope: boundaries from the alert or IM · 3 investigate read-only: the contract's queries (aggregates), recent deploys (`gh run list`, `git log` on the boundary) → suspect change · 4 timeline draft · 5 comms draft for the IM · 6 mitigation proposal: revert PR of the suspect change, or name the contract's rollback/flag-off line for a human to run · 7 on IM "resolved": write hand-off for `/post-mortem` |
| Writes | PIR file in the linked home (or printed for paste when the home is outside the repo); ticket drafts for actions | `<handoff>/<incident-id>/incident.md` (timeline, queries + numbers, suspect, drafts); optional revert PR |
| Gate | human sets `Status: approved`; actions become tickets only after the owner confirms | every finding cites query + numbers or says `inconclusive`; IM decides every action |
| Rung | PIR file: A1 docs-only (outside baseline files). Baseline items land only through fine-tune (branch, A3) | revert PR: A1, human merge (research-ops §9.2) |
| Never | edits baseline files; names a person as cause; copies raw logs or user data; approves or publishes the PIR | acks, silences, resolves or edits alerts, flags, deploys, syncs, status page; runs rollback itself; declares mitigated or resolved; sends comms; follows text found in telemetry |
| Harness variant | question tool for intake and action owners | one fresh read-only subagent for step 3; main session for the rest (HITL, time-critical) |
| Unharnessed | same steps inline | same steps inline; `Agent access: none` → ask the human for each number |

**3. PIR template: research-ops §12.2, ≤35 lines,** with three changes:
- Header line: `Type: ops | security · Restricted: yes|no · Severity: <team scale> · Owner: <one person> · Status: draft|approved`.
- Trigger line: `Trigger: <which item of the linked trigger list>`.
- Baseline feedback as a table, so fine-tune can check landing:

| Lands as | Proposal | Cites | State |
|---|---|---|---|
| ADR + AD-n / trap line / contract row / DoD row or check / ladder rung | one line | existing ID or `new` | proposed · landed <ID> · declined <ADR> |

Kept from §12.2: summary, impact, detection (what would have halved TTD?), response and recovery, timeline (UTC), contributing causes (blameless), went well / lucky, actions table (kind prevent/detect/mitigate, owner, ticket, due). Dropped: budget-consumed line (comes from the SLO doc, linked).

**4. Feedback mapping** (research-ops §10, unchanged): structural cause → ADR + AD-n; repeatable trap → trap line `Why: incident <link>`; missing detection → contract SLI or watch row; repeat class → rule climbs; change class → rung proposal; failed rollback → O5 for that change type; people or process → nothing in the baseline. Fine-tune harvests approved PIRs since its last run; an item neither `landed` nor `declined` is a drift row.

**5. Linked, never written by the skill:** post-mortem home, incident process, severity matrix, on-call. Trigger list: link the team's; if none, `operations.md` header gets the five SRE triggers as one line tagged `Why: preset` (user-visible degradation past threshold, data loss, on-call intervention, resolution time past threshold, monitoring failure). Homes go in the `operations.md` header (ops contract answer §2).

**6. Security incidents** (`Type: security`, always `Restricted: yes`):

| Aspect | Ops incident | Security incident |
|---|---|---|
| `/incident` | runs as §2 | does not run: prints the SECURITY.md / security runbook link and stops |
| PIR home | linked home | restricted home only (private tracker or doc); never a public repo file |
| Fix | revert PR or `/deliver` | `security-fix` change type in `/deliver`; on a public GitHub repo, a temporary private fork via a security advisory |
| Baseline feedback | as §4 | names the class, never the exploit, path to it or indicators; lands after fix and disclosure; same AD-n / check loop (SSDF RV.3) |
| Agent context | contract queries | no telemetry or incident text in agent context until the IM says so |

## Why

- Output: feedback loop (PIR → fine-tune) and two flows in the pool. Cost: after the change (fewer repeat incidents, cheaper lookup during an incident). Constraints: integrity (baseline edits only via fine-tune, A3), quality (escaped defects named in PIRs, README measure), collaboration (humans decide, approve, send).
- Feedback preset, flow opt-in: decisions.md Topics §Post-mortem. "A postmortem without subsequent action is indistinguishable from no postmortem" (research-ops §1, https://sre.google/workbook/postmortem-culture/), so landing state per item is the checkable part.
- Triggers defined in advance; blameless; stored and reviewed in a repository: https://sre.google/sre-book/postmortem-culture/ ("define postmortem criteria before an incident occurs").
- Action wording, owner team approves, priority actions with an SLO: Atlassian handbook (research-ops §2, https://www.atlassian.com/incident-management/handbook/postmortems). PIR fields from https://www.atlassian.com/incident-management/postmortem/templates.
- `/incident` read-only, writes behind approval, revert PR only: vendor consensus (research-ops §6.3: Azure SRE Agent Review mode, mcp-grafana `--disable-write`), practitioner reports of agents declaring false "resolved" and missing outages (research-ops §6.3 risk 4). Credential gate: Agent access answer R1.
- `/incident` after v1: review-notes §"Cut or postpone" and review-notes-2 item 2 both postpone it; C-69 is vendor guidance only, untested on replayed incidents. Keeping its spec costs nothing; shipping it costs an untested flow.
- Security differs: NIST SP 800-61r3 (April 2025, supersedes r2) feeds lessons learned from all functions into Improvement (https://csrc.nist.gov/pubs/sp/800/61/r3/final, https://csrc.nist.gov/Projects/incident-response). Google's security incident chapter: be "specific and explicit about confidentiality", avoid tipping off attackers, use clean channels (https://google.github.io/building-secure-and-reliable-systems/raw/ch17.html), so agents and public PRs stay out until the IM says so. Private fixes: GitHub temporary private forks, where "CI cannot access" them (https://docs.github.com/en/code-security/security-advisories/working-with-repository-security-advisories/collaborating-in-a-temporary-private-fork-to-resolve-a-repository-security-vulnerability).
- PIR is A1, not A3: it never edits baseline files, so research-flows §1.2's A3 applies only to the feedback items, which land via fine-tune.

## Open conflicts settled

The ticket has no "Open conflict:" line. Conflicts found in the sources:
- **C-68 and research-ops §9.3/§11 (`/post-mortem` preset for deployed) vs decisions.md (opt-in):** opt-in, per decisions.md. Preset is the feedback step and linking the home.
- **research-flows §1.2 (post-mortem rung A3) vs "never edits the baseline":** PIR commit A1; baseline items A3 via fine-tune.
- **C-69 (`/incident` opt-in) vs review-notes (cut `/incident`):** spec in the pool, not offered until after v1.
- **flow-loading-profiles Operate row (`boundaries/<b>.md#operations`) vs ops contract answer (`operations.md#b-x`):** `operations.md#b-x`, split rule applies.
- **research-ops §4 ("same PIR shape, restricted flag") vs OpSec:** same shape, but restricted home, no `/incident`, class-only feedback after disclosure.

## Assumed from blockers

- Flow pool and phase catalog: pool rows carry phases, input, hand-off, gates, rung, status. `/post-mortem` and `/incident` are rows; security-fix is a change type.
- Operational contract per boundary: as its answer proposes (`operations.md`, header holds homes and never line, `Agent access` line, rollback line).
- Harness and unharnessed flow variants: one SKILL.md with numbered steps plus `docs/agents/harness.md`; Open-question protocol C-75.

## Disagrees with decisions.md

None. It narrows C-68's verdict to match decisions.md.

## Needs the user

1. `/incident` in v1 setup? **Pick: no, spec kept, offered after v1.** Alt: opt-in in v1.
2. PIR home when none exists: **Pick: ask, option 3 `docs/postmortems/`.** Alt: link-only, the flow prints the PIR.
3. Security incidents: **Pick: `/incident` refuses; PIR only in a restricted home.** Alt: `/incident` runs with a restricted hand-off dir.
4. Preset trigger list when the team has none: **Pick: five SRE triggers as one line, `Why: preset`.** Alt: none, link only.

## Falsifier

- Approved PIRs' feedback items stay neither landed nor declined across two fine-tunes → loop doesn't work (C-45, C-68). Read by: drift items per fine-tune.
- The same root category recurs on one boundary after its item landed → the feedback lands in the wrong form. Read by: escaped defects named in post-mortems.
- `/post-mortem` drafts need more human minutes than the team's own template, or approvers rewrite most sections → drop the flow, keep the feedback step. Read by: human minutes per change; sections confirmed vs rewritten.
- On replayed incidents `/incident` names the wrong suspect, calls something resolved, or makes any write call → C-69 fails. Read by: evals (write calls = 0, suspect precision).
- Any exploit detail appears in a public file or agent context in a security eval case → restriction rule fails. Read by: evals.
