# Operational contract per boundary
Status: proposed answer, not decided.

## Answer

**1. Ops tier: three values per boundary, set by detection and confirmed in bulk.** It is stored as an `Ops` column in the `index.md` boundaries table, next to Owner. `deployed*` marks an SLO-critical boundary (F10).

| Tier | Detected from (any one, with file evidence) | Writes |
|---|---|---|
| `none` | no deploy or publish evidence; catalog `lifecycle: experimental`; internal tool, prototype | nothing (G9 `off`) |
| `release` | publish config (package manifest publish, release workflow), store or OTA config (mobile, firmware) | release lines where G4.2 lives; mobile/firmware rows per C-72. No SLO rows |
| `deployed` | Dockerfile, Helm chart, k8s/Kustomize manifests, serverless or PaaS config (Procfile, app.yaml…), workflow job that deploys to an environment, GitOps env path, scheduled job definition | contract (§3) |

- In a monorepo the tier is per package or boundary (C-62 critic). If evidence conflicts (e.g. a Dockerfile only used for local dev), the preset is the lower tier with the evidence shown. The user then raises it.
- SLO-critical (`*`) is set only when an SLO doc exists or the user names it. It is never inferred from traffic or code.
- Greenfield: the tier comes from the intended type, and contract rows are marked `(planned)`.

**2. Home: `docs/architecture/operations.md`, one `## B-x` section per deployed boundary.**
- The page exists only if ≥1 boundary is `deployed`. Frontmatter: `read_when`: observe, incident, rollback, editing deploy/flag/alert config, adding a deployable. `applies_to`: deploy config paths.
- The page header holds shared lines once: the agent-never line, the post-mortem home, incident process, status page, error budget policy (when it covers all boundaries), and the shared release model.
- Split rule: when `operations.md` would pass 80 lines, each boundary's section moves to its boundary page `#operations`, and `operations.md` keeps the header plus one link line per boundary.
- The boundary page and catalog carry no ops lines besides that link.

**3. Contract per deployed boundary: ≤12 lines; required rows plus conditional rows.**

```markdown
## B-payments
Tier: deployed · SLO-critical: yes · On-call: [link]
| SLI (spec) | Read-only query | SLO |
|---|---|---|
| availability: good/valid `POST /payments` | `<exact cmd>` | [SLO doc](<link>) or none |
| latency: p99 `http.server.request.duration` | `<exact cmd>` | [SLO doc](<link>) or none |
Watch after shipping: [alert <name>](<link>) · [dashboard](<link>)
Rollback: `<command or mechanism>` · blocked by: <destructive migration | external side effects | none> | unknown
Agent access: <cli|mcp> · Read-only by: <role> · Checked by: <link|none> · Verified: <date|unchecked|none>
Flags: new behaviour behind `<prefix>.*`, default off; removed ≤<N> weeks ([registry](<link>))   (conditional)
Release: <hotfix/cherry-pick rule agents would get wrong>                                        (conditional)
Readiness (new deployable): <rows with evidence only>                                            (conditional)
Runbook: [link]
```

| Row | Required? | Preset source | Rule |
|---|---|---|---|
| Tier / SLO-critical / On-call | yes | boundaries table; CODEOWNERS/catalog/paging config | Owner is **not** repeated here (decided); on-call is a link only |
| SLI table | yes, ≤3 rows; `none` allowed | OTel semconv names or metric names found in code; existing SLO files | SLO column = link or `none`. **No target numbers, windows or burn rates copied** |
| Watch | if an alert or dashboard exists | alert/dashboard config in repo or linked | links only |
| Rollback | yes | deploy tool (redeploy previous, revert, flag off, `rollout undo`, `argocd app rollback`); blockers from migrations and external side effects | `unknown` is valid. F11 then reads it as irreversible (≥A2) until stated |
| Agent access | yes | Agent access answer (line shape, R1–R5) | `none` when no read-only credential exists |
| Flags | only if a flag SDK/registry is detected | OpenFeature/vendor SDK in deps | the rule + prefix + registry link. Flag state is evidence, not contract |
| Release | only if agents would guess wrong | release branches, cherry-pick workflows | one line |
| Readiness | only with evidence (an incident or a found trap) | PRR areas offered as candidates | each row needs `Why:`; none by default |
| Runbook | if one exists | link | never copy steps |

- Header line, written once: `Agents never ack, silence, resolve or edit alerts, dashboards, flags, syncs or rollouts; the only write an agent proposes is a revert PR.` (F4; edits to `operations.md` are A3).

**4. Linked, never copied** (one link each; a restated line fails the admission gate and is a fine-tune drift row): SLO doc and targets, error budget policy, dashboards, alert definitions (thresholds, burn rates), runbooks, on-call schedule, paging/escalation policy, status page, flag registry and flag configs, deploy pipeline and its internals, GitOps env repo, incident process and severity matrix, post-mortem home, catalog entity.
- Kept in place despite a source elsewhere: the one rollback line and the exact query per signal. Agents need both at observe time without reading the source (Gloaguen: exact tools; research-ops §14).

**5. Questions** (fit the 10-round plan of "Core and conditional topics", no new round):
- Round 9: one bulk screen with the tier per boundary (detected, with evidence) and the SLO-critical flag. Each contract is also a bulk screen per deployed boundary: detected rows are prefilled; only empty required rows are asked (≤4 per call: signals, SLO link, rollback, agent access). Presets are the ones in research-ops §11, with the changes above.
- Round 10: the observe, incident and post-mortem flow offers (owned by their own tickets).

## Why

- **Tier gates everything** (C-62, core preset; research-ops §8; core-topics answer §4). Libraries and CLIs pay 0 tokens for ops (C-13; research-ops §14 "ops ceremony on libraries"). Serves the baseline and `/deliver` (verify, observe). It lowers the cost of the change by skipping reads. Monorepo misfire is answered by tiering per boundary.
- **`operations.md` over a boundary-page section:**
  - Most boundaries are table rows, not pages (depth-dial §2–3). A boundary-page section would often have no host, or would force a page into existence.
  - The ops reader row in `ARCHITECTURE.md` already routes `operations.md` → `#operations` (entry-file answer §4).
  - Observe and incident profiles load one file. Plan, implement and review on a boundary page don't pay for ops lines they rarely use: research-ops §9.3 profiles load "the touched boundary's contract only", and Gloaguen found that unneeded always-read content costs tokens.
  - The split rule keeps the ≤80-line budget (File layout).
- **No SLO numbers in the contract:**
  - The SLO doc is the team's, with approvers and review dates (https://sre.google/workbook/implementing-slos/). Copies drift: research-ops §13 already lists "contract restates the SLO doc" as drift.
  - Targets need reflection, not current values: "adopting values without reflection may lock you into supporting a system that requires heroic efforts" (https://sre.google/sre-book/service-level-objectives/). So the skill never infers a target, and `none` is valid (research-ops §14 "SLO theatre").
  - "Choose just enough SLOs" (same URL) supports ≤3 SLIs.
- **≤12 lines, not ≤20:**
  - Pareto. The rows agents act on are the queries, the rollback and the access line. Owner moved out (decided).
  - The never line is shared, so it isn't repeated per boundary.
  - Flags, release and readiness are conditional, so most contracts stay at 7–9 lines.
- **Readiness rows need evidence:** SRE launch checklists justify every item by a past failure (https://sre.google/sre-book/reliable-product-launches/; research-ops §1). Pruner's "no incident, no rule" (C-32) says the same.
- **Rollback `unknown` → ≥A2:**
  - Rollback is only safe for backward-compatible state changes (research-ops §3; research-sdlc gap 8, N/N-1).
  - Treating an unknown rollback as irreversible keeps integrity without forcing an answer at setup.
- **Detection sources** are files the inner researcher already reads, plus catalog conventions:
  - Backstage `spec.lifecycle` has `experimental`/`production`/`deprecated`, and `spec.owner` is "the singular entity … that bears ultimate responsibility" (https://backstage.io/docs/features/software-catalog/descriptor-format/).
  - Sentry is linked via `sentry.io/project-slug` (https://backstage.io/docs/features/software-catalog/well-known-annotations/).
- **Charter:**
  - Outputs: baseline, plus `/deliver` verify/observe and the fine-tune drift rows.
  - Cost: lowers after-change cost (rollback, observe, incident lookup) and review (SLO-critical → watch named).
  - Constraints kept: integrity (F10/F11), quality (evidence), collaboration (links to team-owned docs).

## Open conflicts settled

- **Boundary page section (research-ops §11 preset; topic-groups G9.2) vs `operations.md`:** `operations.md`, with a split to `#operations` past 80 lines. Reasons in Why.
- **research-ops §12.1 template (owner, SLO numbers inline) vs decided owner placement and §13 drift row:** owner removed (on-call link only); SLO column holds a link only.
- **Ops tier with 5 values (core-topics §4: release + server / release + fleet) vs 3 (C-62):** 3 stored values. Mobile and firmware are `release`, and their extra rows come from the type tag (C-72). This keeps the column simple; nothing is lost.
- **Readiness as preset O6 rows (research-ops §9.1, §11) vs C-32 evidence gate:** evidence-gated. PRR areas are offered, not written.
- **"Agent access" free line (§12.1) vs the Agent access answer's line shape:** the answer's shape.

## Assumed from blockers

- **Core and conditional topics per project type:** types are tags, tiers per boundary, ops rows asked in round 9 (that answer, as written).
- **File layout, frontmatter and stable IDs:** the `index.md` boundaries table has `B-x` IDs plus Owner and Ops columns; pages are ≤80 lines with `summary/read_when/applies_to/boundary` frontmatter; anchors `#b-x` are stable.
- **Ownership and socio-technical fit:** owner lives in the boundaries table only; the contract keeps the on-call link; on solo repos the on-call row reads `none`.

## Disagrees with decisions.md

None. It narrows research-ops §12.1 (≤20 → ≤12 lines, no SLO numbers), which decisions.md doesn't fix.

## Needs the user

1. Contract home preset: `operations.md` with a split past 80 lines (pick), or a section on each boundary page.
2. SLO column: link only, no numbers (pick), or target + link.
3. Readiness rows: only with evidence (pick), or the PRR rows as a preset for every new deployable.
4. Unknown rollback read as irreversible (≥A2) (pick), or as ≥A1.

## Falsifier

- Library and CLI fixtures get any `operations.md` line or SLI row → tier detection is wrong (C-62). Read by: evals, docs tokens per task.
- On observe or incident eval tasks, agents with the contract find the signal query and rollback in no fewer steps and tokens than without it → the contract adds cost (C-63). Read by: exploration steps and doc tokens, with vs without the baseline.
- Plan or implement tasks in deployed boundaries load `operations.md` without using it → `read_when` is too wide. Read by: docs tokens per task.
- Fine-tune finds contract lines dead or queries failing in most deployed boundaries per run → links rot faster than they help. Read by: drift items per fine-tune.
- `unknown` rollbacks stay unknown across runs and hold changes at A2 with no regressions → the rule is too strict. Read by: human minutes per change, reverts per class.
