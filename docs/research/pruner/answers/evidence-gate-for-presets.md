# Evidence gate for presets

Status: proposed answer, not decided.

## Answer

**Gate.** Every written line, setup and fine-tune, passes four tests (claims-ledger §Admission gate, kept as is). The decided admission question ("does this line guide the next change, or does it slow routine work?") is the gate's headline in the confirm question, not a fifth test: tests 2 and 3 already cover it.

| # | Test | Setup input | Fails → |
|---|---|---|---|
| 1 | Non-inferable | Inner researcher tags each fact `in code` / `in README` / `in other doc` / `nowhere` | `in code`/`in README`: cut. `in other doc`: pointer line |
| 2 | Deletion test | Evidence: incident, found trap (path), deviation in code, ADR, or a mistake the user names | No evidence: preset-only, written flagged `Why: preset` (see below) or dropped |
| 3 | Per-task budget | Page budget checked before write; simple task ≤2k doc tokens (C-24) | Must replace another line, or fog list |
| 4 | Checkable | Names a path, ID, command, number or team handle; rules carry `Checked by` | Rewrite until checkable, else cut |

**Evidence tag.** Rule-type lines only (AD-n, P-n, guardrails, DoD/DoR rows, checklist checks, readiness rows, ops contract rules) end with `Why: <kind> <ref>`. Five kinds:

| Kind | Ref | Example |
|---|---|---|
| `incident` | PIR or ticket link | `Why: incident DBCS-1717` |
| `trap` | path (found trap or code deviation) | `Why: trap src/Billing/Legacy/` |
| `decision` | ADR id | `Why: decision ADR-0004` |
| `user` | none (named at setup, or "corrected twice") | `Why: user` |
| `preset` | none | `Why: preset` |

Pointers and commands carry no tag (a command's evidence is its exit code). Tags count toward the page budget (≤5 tokens each).

**Setup surfacing.** Two questions, batched in the tuning round after the topic set:

1. "Keep preset-only rules that have no evidence in this repo?" Options: keep, flagged `Why: preset`, review on next fine-tune (preset) · drop them now · Other. ("Keep unflagged" is removed, see conflicts.)
2. "Found N lines README/CONTRIBUTING/code already say. Replace with links?" Options: link (preset) · keep copy · Other. Shown side by side.

Fine-tune: `Why: preset` lines never cited by a reviewer, post-mortem or user since the last run are offered for deletion; lines now visible in code are offered for deletion with `Checked by` moved to that lint/test.

**Verdict rule.** A claim's verdict is the weakest test it passes by default, on the project types it applies to. Tier (core/conditional per type) is separate and comes from the blocker ticket.

| Verdict | Rule |
|---|---|
| core preset | Passes 1–4 on every applicable project because the researcher always finds the evidence (detected fact, command, path) |
| preset | Passes 1, 3, 4; test 2 evidence often absent → written `Why: preset`, user may drop |
| opt-in | Fails 2 or 3 by default (ceremony, duplicate copy, per-change cost) → offered off |
| deferred | Decided out of v1 (decisions.md) |
| reject | Fails 1 or 4 by design, or breaks a constraint (installs tooling, prescribes an org, per-person data) |

`untested` evidence doesn't lower a verdict; it requires an eval hook row.

**Verdicts: gap topics (G4.1–G4.4, gaps #4–#7, #11).** Bodies are not written here; only what may enter.

| Topic | Verdict | Admitted lines | Never written |
|---|---|---|---|
| G4.1 Data lifecycle and privacy | preset, conditional (user data found) | ≤4 rows with a path: PII marking/redaction helper, deletion/retention code path, migration rule link (T14) | GDPR prose, data maps |
| G4.2 Release and compatibility | preset, conditional (lib, CLI, mobile, public API) | public surface path, deprecation rule, supported versions → manifest link; semver policy as pointer if CONTRIBUTING has it | Changelog mechanics |
| G4.3 Compliance scope | preset, conditional on a regime the repo or user names | one `applies_to` line per in-scope folder + its extra rule + link to system of record | Regime summaries, control lists |
| G4.4 Dependency policy | preset, all types | one row: new dependency = structural delta (fit check, ≥A2); licence/pinning policy linked if it exists | Licence lists, scanner config |
| Delivery and rollout (gaps #5) | no own topic | CI jobs that gate merge → C-48 table; rollout/rollback → C-62 tier rows | Pipeline internals |

**Verdicts: ops (C-62–C-72).** Ledger kept except C-67 note and C-68.

| ID | Verdict | Gate note |
|---|---|---|
| C-62 tier | core preset | Detected fact; gates all ops lines |
| C-63 contract | preset (deployed) | Links, never copies of dashboards/config (test 1) |
| C-64 queries | preset | Only queries the user or repo gives; none invented (test 2) |
| C-65 evidence block | preset (O1 deployed, O2 SLO-critical) | – |
| C-66 F10–F12 | preset | – |
| C-67 observe phase | preset (flow) | Untested: eval hook needed |
| C-68 PIR | **feedback section preset (= C-45); PIR template and `/post-mortem` flow opt-in** | decisions.md post-mortem bullet |
| C-69 `/incident` | opt-in | – |
| C-70 + CC-6 | preset, propose only, merged into one row | Same rule twice (revert/hotfix lowers a class one rung) |
| C-71 vuln SLA | opt-in record, link preset | – |
| C-72 release rows | preset for mobile/firmware | – |
| Readiness rows (PRR areas) | **evidence only, no `Why: preset`** | Shown as unchecked candidates; written only with `incident`, `trap` or `user` |

**Verdicts: cost (CC-1–CC-8).** Confirm ledger: CC-1, CC-2, CC-5, CC-7, CC-8 preset; CC-3, CC-4 core preset; CC-6 merged into C-70.

**Verdicts: socio-technical (S-1–S-13).**

| ID | Verdict |
|---|---|
| S-1 owner column | conditional (≥2 teams); links CODEOWNERS/catalog, never copies |
| S-2 interaction line | conditional (multi-team), only for edges with evidence (co-change, incident) |
| S-3, S-4, S-13 | preset (S-4 multi-team) |
| S-5, S-6, S-8, S-12 | **deferred** (divergence report after v1, decisions.md) |
| S-7, S-10, S-11 | core preset |
| S-9 | **reject as a written line** (fails test 4); kept as rationale behind S-7 |

## Why

- Volume has a measured price: generated context +20–23% cost, overviews no step cut (Gloaguen, https://arxiv.org/html/2602.11988; research-noise §1); one distractor lowers accuracy (Chroma, https://www.trychroma.com/research/context-rot). Tests 1 and 3 serve cost before the change (place, refine).
- Claude Code: each CLAUDE.md line "takes a little of Claude's attention on every task"; keep what code can't show and "anything you've had to correct twice" (https://code.claude.com/docs/en/best-practices). Hence `user` covers corrected-twice, and test 1.
- SRE launch checklists: "Every question's importance must be substantiated, ideally by a previous launch disaster", with careful curation and yearly pruning (https://sre.google/sre-book/reliable-product-launches/; research-ops §1, §15). Readiness rows add cost on every deploy, so they get the strict form; rules get the flagged form, because greenfield has no incidents (ledger C-32 critic; research-noise §3.4).
- Prose rules get ignored; must-hold rules belong in a check (OpenAI harness engineering via research-noise §1; Claude Code hooks guidance above). Test 4 plus `Checked by` keeps integrity checkable by the structural-fit review.
- Generic security/compliance prose is inferable and doesn't change agent output (research-security §1: SusVibes, Veracode); project-specific paths do. Same logic applied to G4.1–G4.3.
- New-dependency row: package hallucination is agent-specific (Spracklen et al., https://arxiv.org/abs/2406.10279; research-sdlc §3 gap 6).
- The tag makes fine-tune deletion cheap (cost after the change) and keeps the "why" for the next person (decisions.md bonsai: shared roots). Charter: serves baseline and feedback loop; keeps all three constraints.

## Open conflicts settled

1. **research-noise §3.4 "keep unflagged" option vs fine-tune deletion signal.** Drop the option: unflagged preset lines can't be found for deletion later. "Other" still allows it.
2. **Ledger C-68 "preset (deployed)" vs decisions.md (PIR template and flow opt-in).** decisions.md wins: only the feedback section stays preset (C-45).
3. **Ledger S-5/S-6/S-8/S-12 preset/opt-in vs decisions.md "divergence report after v1".** Deferred.
4. **Learned vs curated rules (research-frontier "Disagreements": Bugbot auto-promotes).** Curated: fine-tune proposes, the user confirms (C-29, C-47 reject); auto-promotion would skip test 2.
5. **Gloaguen critic on C-48, C-63, S-1 (inferable from CI/configs/CODEOWNERS).** Keep the row, link the config, write only the non-inferable column (which job gates, which flow step, which team routes review).
6. **Fifth admission question (proposals/pruner/challenge.md) vs four tests.** Headline only; a fifth test duplicates 2 and 3.
7. **Delivery as a conditional topic (README tiers, gaps #5) vs C-48/C-62.** No own topic; its lines already have owners.

## Assumed from blockers

- Core and conditional topics per project type: tiers as topic-groups §2 (G4.1–G4.3 conditional, G4.4 preset), ops tier none/release/deployed per C-62, solo skips ownership (S-11), first run writes the CC-1 Pareto set with the rest at `depth: off`.

## Disagrees with decisions.md

None. (Disagrees with claims-ledger C-68, S-5, S-6, S-8, S-9, S-12 and CC-6; the ledger should follow.)

## Needs the user

1. Default for preset-only rules: **keep flagged `Why: preset`** (pick) or drop now?
2. Readiness rows stricter than rules (no `Why: preset`): **yes** (pick) or same as rules?
3. Delivery and rollout: **no own topic, lines go to C-48 and C-62** (pick) or a conditional page?
4. S-9 (agent scoping mirrors code): **reject as a line, keep as S-7's rationale** (pick) or keep as wording?

## Falsifier

- Ablating `Why: preset` lines on eval fixtures leaves exploration steps, tokens and structural-fit precision unchanged → flip the setup default to "drop" (Cost and Integrity measures, evals with and without).
- After two fine-tunes, `preset` lines are cited by reviewers as often as evidence-tagged ones → test 2 doesn't discriminate; tag kinds are noise (review-log citations, Integrity measure).
- Users bulk-accept the preset-rules question >90% without reading → the question is ceremony; fold it into bulk-confirm (Collaboration: confirmed vs bulk-accepted).
- Gap-topic fixtures (lib, regulated) get lines with no path → admission test 4 isn't applied by the skill (verify step).
