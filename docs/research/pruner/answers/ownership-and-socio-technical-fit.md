# Ownership and socio-technical fit
Status: proposed answer, not decided.

## Answer

**1. Three tiers, set per repo (per package in `mono`).** Enterprise is not a tier. It is the multi-team tier with the catalog present, and the owner cell links the catalog entry.

| Tier | Detected by (read-only, 12-month window) | Writes | Asks |
|---|---|---|---|
| Solo | 1 human author; bots (`*[bot]`, `Copilot`) and `Co-authored-by:` agents excluded; no team in CODEOWNERS | nothing | nothing |
| One team | ≥2 human authors, 0–1 owner team in CODEOWNERS or catalog | one owner line in `index.md`; stewardship block | nothing (bulk-confirmed in round 1) |
| Multi-team | ≥2 owner teams in CODEOWNERS (`.github/`, root, `docs/`, first found) or catalog (`catalog-info.yaml`, `compass.yml`, Port) | owner column; interaction lines; stewardship block; socio DV-n rows | one round (§4) |

- Team count decides the tier; author count only separates solo from one team. The "≤~8 authors" heuristic (research-sociotech §6) is dropped.
- The detected tier is one row on the round-1 bulk screen ("Who works here: one team (detected)"). A multi-team repo with no CODEOWNERS can still enter the tier there.
- Greenfield: the tier comes from that row. Owners are written as `<team> (planned)`.

**2. What the baseline owns.** Each item is one line or cell, written only where review or the ladder reads it.

| Item | Where | Exact shape |
|---|---|---|
| Owner | `index.md` boundaries table, `Owner` column (decided) | `team-x` · `unowned` · `shared: team-x, team-y`. Never a person or an agent |
| Review route | the column header, once | `Owner (checked by: [CODEOWNERS](../../.github/CODEOWNERS))` or `Owner (checked by: unchecked)` |
| One-team owner | `index.md`, one line above the table | `Owner: all boundaries: team-x (checked by: …)` |
| Interaction line | page of the depending boundary, `## Interfaces`, cross-team edges only | `→ B-y (team-y): X-as-a-Service` (Team Topologies mode), or a DDD pattern (`customer/supplier`, `ACL`, `conformist`, `partnership`, `shared kernel`, `open host`) when T10 is on. One vocabulary per repo |
| Stewardship block | `workflow-agreements.md#stewardship`, 3 lines | see below |
| Accepted mismatch | `rules.md` DV-n table, normal DV-n row | `DV-n · B-x/B-y · team-x writes in team-y's boundary · accepted: partnership · owner team-x · until 2027-06-30` |

Stewardship block (preset, one team and up):
```
- Agent-written code is stewarded by the boundary's owner team. The human who started the run is the author of record.
- The author of record never approves; approval comes from a non-author human of the owner team.
- An agent writes only inside the story's boundary and its tests. Another team's boundary → A2 (F3).
```
In one-team repos, line 3 keeps only its first sentence. Agent scope is by boundary, not layer (S-9, wording only). No line names a standing agent per boundary (S-7).

**3. What the baseline only links (one link, never copied or edited):** CODEOWNERS (as "checked by"), the catalog entry or team page (owner cell link, multi-team only), on-call (ops contract only, decided), rulesets and approval policy (stewardship block "checked by"), and ADRs for any re-org the team decides.

It never writes or holds: org charts, team type or charter, cognitive-load scores, per-person counts or names, or edits to CODEOWNERS or the catalog (F4: human only).

**4. Questions (multi-team only): one extra round right after T5 boundaries, ≤4 questions, prefilled.**

| # | Question (≤100 chars) | Option 1 (preset) | Alternatives |
|---|---|---|---|
| 1 | Which team owns each boundary? (pre-filled from CODEOWNERS/catalog) | detected owners, `unowned` where none | edit per row · `shared:` · Other |
| 2 | How do PRs reach the owning team? | CODEOWNERS, linked as checked by | named reviewer per boundary · unchecked |
| 3 | How do these teams work together across each cross-team edge? | mode proposed per edge (bulk) | Collaboration · X-as-a-Service · Facilitating · DDD pattern · Other |
| 4 | Agent code: owner team stewards, requester never approves, other team's boundary → A2? | yes (block above) | requester owns · no A2 rule · Other |

- Cross-team edges come from the dependency rows of `rules.md` and the import edges the inner researcher finds (D6). Co-change (D2) waits with the divergence report (decided: after v1).
- Mismatches found at setup (one boundary split across CODEOWNERS teams, or the column disagreeing with CODEOWNERS) show as an extra option on Q1: "keep as DV-n until <date>". They are not a fifth question.
- Interaction vocabulary is not asked. It follows T10 detection (DDD patterns when on, Team Topologies modes otherwise) and is shown as the round's header line.
- Round totals: solo +0, one team +0, multi-team +1 (fits ≤12 with conditional groups, Question-round mechanics).

**5. Fine-tune (v1, read-only):** only the cheap D1 checks run: owner missing, owner gone (handle not in CODEOWNERS/catalog), column ≠ CODEOWNERS, socio DV-n past its end date. Each becomes a drift row with one question. D2–D5 and agent attribution (S-8) belong to "Read-only ownership divergence report", after v1.

## Why

- **Tier by teams, not authors.** decisions.md says T29 is asked only at ≥2 teams. Fowler says Conway matters little for a team of a dozen, while cross-team interfaces need to be explicit (https://martinfowler.com/bliki/ConwaysLaw.html; research-sociotech §1). Author counts add a threshold with no source ([heuristic] in §6).
- **Enterprise folded in.** Its only difference in §6 is a link in the owner cell and a cheaper D2, and D2 is not in v1. Pareto: one fewer branch to explain, test and eval.
- **Owner column, CODEOWNERS linked.**
  - GitHub reads CODEOWNERS from `.github/`, root, `docs/` (first found), and the last matching pattern wins. Owners need write access or they are not assigned. Review is required only via branch protection or rulesets (https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners).
  - So the column carries the one non-inferable fact (which team owns a *boundary*, not a glob), and "checked by" names the real gate (S-1; Gloaguen critic answered by linking, evidence-gate answer item 5).
  - Owner review for non-owner changes is the one practice with repeated support (Bird 2011, Borg 2023; research-sociotech §1 implication 4).
- **Interaction line only on cross-team edges.**
  - Team Topologies' three modes (https://teamtopologies.com/key-concepts) and the DDD context-map patterns (https://github.com/ddd-crew/context-mapping) are the cheapest facts that change review: X-as-a-Service means "use the interface, don't edit inside".
  - Team type changes no check, so it stays linked (§8 anti-pattern "team-type labels").
  - Placing the line on the depending boundary's page puts it where an agent planning that change already reads (Flow loading profiles: plan loads `boundaries/<b>.md`).
- **Stewardship block.**
  - GitHub: "You will also not be able to approve a pull request that was raised by GitHub Copilot if it was you who assigned Copilot" (https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/approving-a-pull-request-with-required-reviews). The block generalises this to every harness.
  - Skelton: each agent is governed by one long-lived team, and humans stay accountable (https://teamtopologies.com/news-blogs-newsletters/team-topologies-for-the-ai-age-stewardship-of-value-flow). Bounded agency (https://www.infoq.com/news/2026/03/ai-agency-team-topologies).
  - research-agile A2 row: the boundary owner reviews cross-boundary work.
- **Mismatch = DV-n with end date, never a re-org.** Mirroring is common, not universal (Colfer & Baldwin 2016), and congruence did not predict bugs in 25 OSS projects (Mauerer et al. 2021, https://arxiv.org/abs/2105.08198). So a mismatch is a question, and an accepted one is a dated deviation (S-13, decisions.md natural grain).
- **One round, ≤4 questions.** decisions.md caps calls at ≤4 questions. Prefilled answers make it a near-bulk screen, and solo and one-team repos pay nothing.
- **Charter.**
  - Output: baseline (column, lines, block), `/deliver` (review route, A2 rule) and the feedback loop (D1 drift rows).
  - Cost: before the change (whom to ask, refine at A2), during (review routed first time) and after (fewer cross-team reverts).
  - Constraint: integrity (an interface mode is respected) and collaboration (approval by a non-author). Quality is unaffected.

## Open conflicts settled

The ticket has no explicit "Open conflict:" line. These research disagreements are settled here:
- **T29 tier: opt-in (topic-groups) vs cond (sociotech).** cond, as decided.
- **Author-count tier (sociotech §6) vs team-count trigger (decisions.md).** Team count. Authors only separate solo.
- **Four tiers vs three.** Three; enterprise becomes a link variant.
- **Review route as its own column (sociotech §3) vs one fact.** It goes in the column header, once. Per-boundary routing differs only when the user picks "named reviewer".
- **Stewardship at one team: preset (S-3) vs "asked only at ≥2 teams".** It is written at one team as a bulk-confirmed fact, not a T29 question. Both hold.
- **Rounds: one at one team, two at multi-team (sociotech §7) vs merged into round 4 (Core and conditional topics answer) vs +1 after T5 (Question-round mechanics).** One team +0 and multi-team +1, after T5. Round 4 stays T5-only, so it stays small.
- **Interaction vocabulary asked (sociotech §7) vs derived.** Derived from T10.

## Assumed from blockers

- Core and conditional topics per project type: its draft answer is taken as given. T29 is cond at multi-team, one owner line at one team, and solo skips it. Ownership questions sit right after T5.
- File layout, frontmatter and stable IDs:
  - Files are `index.md` (boundaries table), `boundaries/<b>.md` with `## Interfaces`, `rules.md` (AD-n, dependency rows, DV-n table) and `workflow-agreements.md` with anchors.
  - IDs B-x and DV-n keep their formats. The boundary sits in frontmatter `applies_to`.

## Disagrees with decisions.md

None. One refinement: the round-1 tier row lets a repo without CODEOWNERS enter multi-team, where decisions.md names only CODEOWNERS or catalog as triggers.

## Needs the user

1. **Enterprise as a link variant of multi-team (pick), or a fourth tier?**
2. **Tier row on the round-1 bulk screen so a repo without CODEOWNERS can say "several teams" (pick), or the CODEOWNERS/catalog trigger only?**
3. **Solo with agents: write nothing (pick), or the stewardship block's line 1 only?** (S-11 critic: solo plus many agents behaves like a team.)
4. **Interaction line on the depending boundary's page (pick), or a cross-team edge table in `index.md`?**

## Falsifier

- **Owner column.** In the eval case "agent change touching another team's boundary", the owner review request and an A2 rung appear as often without the column as with it (CODEOWNERS alone suffices) → S-1 is wrong: drop the column and keep the link. Measure: verdict precision, review rounds per change.
- **Interaction lines.** They are never cited in verdict records or drift rows across two fine-tunes → S-2 is wrong: cut them. Measure: drift items per fine-tune.
- **Stewardship block.** Agent PRs approved by their requester show no more reverts or fix-of-fix commits than non-author-approved ones → S-3 is wrong. Measure: `git log` reverts and fix-of-fix commits.
- **Solo skip.** Solo fixtures with agents need owner routing in evals → the S-11 critic holds: write line 1 for solo too.
- **Rounds.** Median multi-team setup exceeds 12 rounds, or Q1–Q4 are mostly edited rather than accepted → the prefill is too weak. Measure: saved answers file (sections confirmed vs bulk-accepted).
- **Cross-language and harness.** Every fact is read from CODEOWNERS, catalogs and git, so it is language-agnostic. On GitLab and Bitbucket, CODEOWNERS paths differ: falsified if detection misses them on a GitLab fixture.
