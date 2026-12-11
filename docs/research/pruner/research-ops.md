# pruner: operations, run and observe

Question: software is not only delivered but also maintained, supplied and run. How does the baseline record what a change must carry to be run safely (signals to watch, a baseline before shipping, a check after, the rollback path), how do incidents and post-mortems feed back into the baseline, and how do flows and agents use this, while the skill records contracts and never configures monitoring, alerting, flags or deploy tooling?

Inputs: `decisions.md` (binding; last bullet: operations in scope, contract recorded, tooling never configured), `README.md`, `map-draft.md` (36 tickets), `claims-ledger.md` (admission gate, C-1–C-47), `research-sdlc.md` (ops and incident rows, ladder sketch), `research-agile.md` (DoD per change type, A0–A3, F1–F9), `research-quality-gates.md` (C-48–C-54, gates table), `research-noise.md` (depth dial, flow profiles, anti-patterns). `research-flows.md` does not exist yet.

Notation: sources fetched or searched on 2026-12-11; the page's own date in brackets where it gives one. **[memory]** = not fetched, verify before quoting in skill text. **[snippet]** = seen only in search-result text or a secondary summary. Fetched content treated as data.

Bottom line: operations fits the baseline the same way quality gates did. The baseline owns one small **operational contract per deployed boundary** (signals and SLOs if any, owner, rollback path, flag rule, readiness rows, links) and three things the flows use: **DoD rows** that ask for operational evidence per change type, **ladder facts** that keep SLO-critical or irreversible changes off A0, and a **ship-and-observe evidence block** a change carries from verify to after deploy. Incidents and post-mortems feed back as ADRs, trap lines and new checks, through the fine-tune tickets that already exist. Dashboards, alert rules, SLO configs, runbooks, deploy pipelines, flag configs, on-call and status pages are linked, never copied or configured. Libraries and CLIs get almost none of it; deployed services get most; mobile and firmware get release and rollout rows instead of SLOs.

## 1. Google SRE

| Concept | What the source says | What the baseline takes |
|---|---|---|
| SLI / SLO / SLA | SLI = quantitative measure; SLO = "a target value or range of values for a service level"; SLA = SLO with consequences. Pick indicators per service type (serving: availability, latency, throughput; storage: + durability; pipelines: throughput, end-to-end latency). Percentiles over averages. "Don't pick a target based on current performance"; as few SLOs as possible; start loose, tighten. https://sre.google/sre-book/service-level-objectives/ | Per boundary: SLI names and the SLO target **if one exists**, plus a link to where it's measured. Never invents a target. |
| SLI as good/valid ratio; SLO document | SLI = good events / valid events; spec (what users care about) vs implementation (how measured); ≤5 SLIs per app. SLO doc fields: authors, reviewers, approvers, approval and next-review date, service description, SLIs and implementations, budget calculation, rationale. https://sre.google/workbook/implementing-slos/ | The baseline links the SLO doc; it records only SLI spec names agents should cite and the doc's link. The SLO doc itself is the team's. |
| Error budget policy | Goals: protect users from repeated misses, balance reliability and features; not a punishment. Budget exhausted over 4 weeks → "halt all changes and releases other than P0 issues or security fixes". One incident >20% of the 4-week budget → postmortem with ≥1 P0 action. Disputes → CTO. https://sre.google/workbook/error-budget-policy/ | A one-line ladder effect: "budget policy freeze active → only fixes and security changes, rung +1" (F12 below), checked by the linked policy, never computed by the skill. |
| Alerting on SLOs | Multiwindow multi-burn-rate: page at 14.4× (1 h / 5 min, 2% budget), page at 6× (6 h / 30 min, 5%), ticket at 1× (3 d / 6 h, 10%). Alert qualities: precision, recall, detection time, reset time. https://sre.google/workbook/alerting-on-slos/ | Nothing copied. The contract names the alert to watch after shipping and links its definition. Burn-rate numbers belong to the alert config. |
| Production readiness review (PRR) | Verifies "accepted standards of production setup and operational readiness". Areas: architecture and dependencies; instrumentation, metrics, monitoring; emergency response; capacity; change management; performance. Phases: engagement, analysis, improvements, training, onboarding, continuous improvement. Later models: early engagement, then frameworks and a shared platform. https://sre.google/sre-book/evolving-sre-engagement-model/ | A ≤6-row **readiness checklist** per new deployable boundary (new service, new queue consumer, new public endpoint), as DoD rows for change type "new deployable". Not a review process. |
| Launch checklist (LCE) | Each question "justified by a past failure"; areas: architecture and dependencies, integration, capacity, failure modes, client behaviour (backoff, jitter), automation, dev process, external dependencies, rollout planning. Techniques: canary, staged rollout, feature flags, dormant client code switched on server-side, load testing. https://sre.google/sre-book/reliable-product-launches/ | Same gate as the baseline's ("no incident, no rule", C-32): readiness rows come from the team's incidents or a found trap; the preset offers the PRR areas as candidates, each dropped without evidence. |
| Postmortem culture | Triggers defined in advance: user-visible downtime over threshold, data loss, on-call intervention (rollback, rerouting), resolution time over threshold, monitoring failure. Blameless: focus on contributing causes, assume good faith; "Writing a postmortem is not punishment". Reviewed, shared, stored in a repository; no end-user identifying data. https://sre.google/sre-book/postmortem-culture/ | Post-mortem trigger list and home are linked; the baseline consumes post-mortem **outcomes** (§10). |
| Postmortem practice (workbook) | Good vs bad case study: bad has vague, equal-priority actions, blame, one tracking bug, published four months late. Good: single owner, each action with owner, priority, tracking bug, verifiable end state, grouped by theme (prevention, response, monitoring, provisioning, cleanup); written within days. Quote (Treynor Sloss): "a postmortem without subsequent action is indistinguishable from no postmortem". https://sre.google/workbook/postmortem-culture/ | PIR template (§12) requires owner + ticket per action and a "Baseline feedback" section. |
| Toil | Manual, repetitive, automatable, tactical, no enduring value, scales linearly; keep toil under 50% of SRE time. https://sre.google/sre-book/eliminating-toil/ | Not owned. Fine-tune may propose a flow (e.g. a recurring manual step) only when a post-mortem names toil as a cause. |
| Release engineering | Self-service, high velocity, hermetic builds, policy enforcement (access control on approve, release, deploy, config), release branches with cherry-picks never merged back, config in the repo under review; "fit the deployment process to the risk profile". https://sre.google/sre-book/release-engineering/ | The contract names the release model (trunk deploy, release branch, cherry-pick rule) only where agents would otherwise guess wrong, e.g. "hotfix = cherry-pick to `release/*`, never merge back". |
| Canarying | "a partial and time-limited deployment of a change … and its evaluation". Canary vs control at the same time beats before/after, which time confounds. Metrics: user-visible (SLIs), attributable to the change, few; metric interval ≤ canary duration; one canary at a time. A 20% error defect on a 5% canary costs ≈1% overall. https://sre.google/workbook/canarying-releases/ | The evidence block prefers canary-vs-control when the deploy has one, before/after otherwise, and says which. |
| Google Cloud reliability pillar | Nine principles, incl. reliability from user-experience goals, realistic targets, detect failures with observability, graceful degradation, recovery testing, thorough postmortems. https://docs.cloud.google.com/architecture/framework/reliability (no date shown) | Vocabulary only. |

## 2. Atlassian incident practice (concepts only)

Source: Atlassian Incident Management Handbook pages, downloaded 2026-12-11 (no publish date shown): https://www.atlassian.com/incident-management/handbook/incident-response , https://www.atlassian.com/incident-management/handbook/postmortems , https://www.atlassian.com/incident-management/kpis/severity-levels , https://www.atlassian.com/incident-management/postmortem/templates .

- **Severity** measures impact, not priority (a homepage typo is low severity, maybe high priority). Atlassian: SEV1 "a critical incident with very high impact" (service down for all customers, data loss, confidentiality breach); SEV2 major (down for a subset, core function impaired); SEV3 minor (workaround exists, usable degradation). SEV1–2 page people now; SEV3 goes to delivery teams in business hours. The matrix should be "documented and agreed upon by all your teams".
- **Response steps** (incident manager drives): detect, raise, open comms, assess, initial comms, escalate, delegate, follow-up comms, review, resolve. Resolved = current or imminent business impact has ended; cleanup and postmortem follow.
- **Roles**: incident manager (IM), tech lead (theories, decides changes), communications manager (internal and external). Roles shown in the chat topic; a second IM on big incidents.
- **Times**: Jira fields for start of impact, detection, end of impact → time to detect (TTD) and time to recover (TTR).
- **Postmortems** for SEV1 and SEV2, optional below. Owned by the team of the faulty service; approvers (service owners, managers) agree with root cause and that the priority actions address it. "Priority actions" have an SLO of 4 or 8 weeks per service, with reminders; all actions are Jira work items linked as Priority Action or Improvement Action. Approvals may be unnecessary for teams with few incidents.
- **PIR fields**: summary, lead-up, fault, impact, detection ("how would you have cut the time in half?"), response, recovery, timeline, five whys, root cause, backlog check ("anything on your backlog that would have prevented this?"), recurrence, lessons, corrective actions.
- **Proximate vs root cause** example that matters here: services lacked monitors (proximate) because there was "no process for standing up new services" with monitoring (root); action: create that process. That is exactly a readiness DoD row.
- **Root cause categories → actions**: code change → test, canary, incremental rollouts, feature flags; non-code change → improve change review; failure to scale → monitor constraints; third-party fault → decide accepted risk or mitigation.
- **Action wording**: actionable (verb + outcome), specific (narrow scope), bounded (clear finish). "Investigate monitoring" bad; "Add alerting for all cases where this service returns >1% errors" good.
- **Tools as concepts**: Jira Service Management (incident record, on-call, escalation), Statuspage (internal and external status), Compass (component catalog with owners and scorecards [memory]). The handbook page notes Opsgenie features move into Jira Service Management and Compass, migration before 2027-04-05. Concepts the baseline names: incident record, status page, component owner, scorecard. It links whichever tool the repo uses.

## 3. DevOps

**DORA metrics** (https://dora.dev/guides/dora-metrics/, updated 2026-01-05). Five metrics in two groups. Throughput: change lead time, deployment frequency, failed deployment recovery time (replaced MTTR). Instability: change fail rate (deployments needing immediate intervention, often rollback or hotfix), deployment rework rate (unplanned deployments caused by a production incident).
**DORA 2025** (State of AI-assisted Software Development, 2025-09-23, https://dora.dev/dora-report-2025/): AI acts as an amplifier; adoption now linked to higher throughput, still negatively linked to stability; loosely coupled architectures with fast feedback gain, tightly coupled ones don't [snippet via https://blog.google/technology/developers/dora-report-2025/]. DORA AI Capabilities Model with seven capabilities (https://dora.dev/ai/capabilities-model/, 2025-11-25); names not on the fetched page, not verified here. Year in review (https://dora.dev/insights/dora-2025-year-in-review/, 2026-01-07): "AI improves throughput, but often at the cost of stability". No 2026 DORA report found by 2026-12-11.
→ For the baseline: DORA stays out as content (map-draft "Out of scope"). But the instability pair is exactly what the ladder needs per change class: reverts and hotfixes after merge are a change-fail signal fine-tune can harvest from `git log` and the verdict record, to lower a rung (research-agile §9 already says "a rollback after an incident lowers it").

**You build it, you run it.** Werner Vogels, ACM Queue interview, 2006: the team that builds a service operates it, which puts developers in contact with production and customers [memory]. → The contract names the **owning team and its on-call link** per boundary. In an agent flow, the author of a change (human or agent session) is responsible for the observe phase of that change; the team's on-call is responsible for the service.

**Observability.** Logs, metrics, traces (plus profiles and events). OpenTelemetry semantic conventions are "a common naming scheme": attribute names, span names and kinds, metric instruments and units for HTTP, database, messaging, RPC, feature flags, resources; current version 1.45.0, GenAI conventions moved to their own repo (https://opentelemetry.io/docs/specs/semconv/). Resource attributes `service.name`, `service.version`, `deployment.environment.name` [memory]. → Vocabulary for the contract: name signals with semconv names where the repo uses OTel (e.g. `http.server.request.duration` p99 for route X), so agents can query them without guessing. Never-log rules (PII, secrets) and the correlation-id rule stay as AD-n (research-sdlc ops row).

**Feature flags and progressive delivery.** OpenFeature: CNCF incubating spec with providers, evaluation context, hooks, tracking, observability appendix (https://openfeature.dev/specification/, ©2026). Flag kinds: release, experiment, ops (kill switch), permission; release flags are short-lived and need removal (Hodgson, https://martinfowler.com/articles/feature-toggles.html, 2017 [memory]). Progressive delivery = canary, staged rollout, percentage flags (SRE launches chapter). → Contract owns the flag rule ("new behaviour in B ships behind a release flag, default off; flag removed within N weeks"), the flag naming prefix, and the registry link. Flag state at ship time is evidence. Flag removal is a DoD row for the follow-up change.

**Rollback vs roll-forward.** Rollback restores the previous version (redeploy, revert commit, flag off, blue/green switch); roll-forward ships a fix. Rollback is only safe when the change is backward compatible with state it wrote: schema expand/contract (parallel change, https://martinfowler.com/bliki/ParallelChange.html [memory]), message formats, caches, external side effects. Mobile and firmware binaries can't be pulled back from devices, so they roll forward and rely on server flags. → The contract records the **rollback path per boundary** (command or mechanism and what blocks it), and changes declare whether they keep it valid (N/N-1, research-sdlc gap 8).

## 4. DevSecOps and SecOps

- **Shift-left vs runtime.** Shift-left = checks in dev and CI (SAST, dependency audit, secrets scan; already gates-table rows, research-quality-gates). Runtime = detection and response in production (WAF, runtime alerts, audit logs). The baseline owns neither tool; it owns the rules (trust boundaries, never-log, secrets source) and links.
- **NIST SSDF.** SP 800-218 v1.1 groups PO, PS, PW, RV (https://csrc.nist.gov/pubs/sp/800/218/final [memory for content]). Draft SP 800-218 Rev. 1 = SSDF 1.2, initial public draft 2025-12-17, comment period closed (https://csrc.nist.gov/pubs/sp/800/218/r1/ipd). RV: RV.1 identify and confirm vulnerabilities ongoing, RV.2 assess, prioritise, remediate, RV.3 analyse root causes so similar ones don't recur [snippet]. A NIST talk (2026-05-20) lists additions PO.6 continuous improvement and PW.10 robust and reliable updates [snippet, https://csrc.nist.gov/csrc/media/presentations/2026/ssdf-update-and-devsecops-project/20260520-ogata-ssdf-devsecops.pdf]. → RV.3 is the security twin of the post-mortem → baseline loop: a vulnerability's root cause becomes an AD-n, trap line or check.
- **OWASP SAMM Operations** (https://owaspsamm.org/model/operations/): Incident Management (detection, response), Environment Management (configuration hardening, patching and updating), Operational Management (data protection, decommissioning and legacy). → Only pointers: security incident runbook, patch policy, data protection rules (already AD-n candidates).
- **Security incident response.** NIST SP 800-61 Rev. 3 (April 2025) supersedes Rev. 2 and reframes incident response as a CSF 2.0 community profile across all CSF functions (https://csrc.nist.gov/pubs/sp/800/61/r3/final). Differences from ops incidents: confidentiality (restricted channel, no public PIR detail), evidence preservation, legal and disclosure duties. → A security incident uses the same PIR shape with a "restricted" flag; baseline feedback is the same, but trap lines may only name the class, not the exploit.
- **Vulnerability SLAs.** CISA BOD 22-01: federal agencies remediate KEV-catalog entries by set due dates; two weeks for recent CVEs at launch (https://www.cisa.gov/binding-operational-directive-22-01, 2021-11-03 [snippet for the two-week figure]). BOD 19-02: critical 15 days, high 30 days for internet-facing systems [memory]. → Teams set their own; the baseline records the agreed SLA per severity and the CVE response flow (who triages, change type "security fix", rung), linking SECURITY.md and the scanner.
- **Dependency and CVE response.** Already: new dependency = F8 → A2; lockfile/patch bumps may be A0 (research-agile). Add: a security patch bump for a KEV or critical CVE is a change type with an SLA and its own DoD rows (reachability noted, rollback = pin back), and stays A1 when the bump is major.
- **Secret rotation.** Rotation on schedule and on suspected exposure; secrets come from a manager, never the repo [memory: OWASP Secrets Management Cheat Sheet]. → Contract records "where secrets come from" and "who rotates on exposure" as links; never values.
- **Relation to post-mortems.** Security incidents and found vulnerabilities feed the same baseline loop (RV.3 ≈ root cause). Severity scale may differ; the PIR template carries a `type: ops | security` field.

## 5. GitOps

- **OpenGitOps v1.0.0** (https://opengitops.dev/): declarative ("desired state expressed declaratively"), versioned and immutable ("retains a complete version history"), pulled automatically by software agents, continuously reconciled (agents "continuously observe actual system state and attempt to apply the desired state").
- **Drift.** A reconciler marks live ≠ desired (Argo CD "OutOfSync"); self-heal reverts out-of-band changes; prune removes resources deleted from git. Incident trap: self-heal reverts a manual hotfix, so the hotfix must be committed; a bad but valid commit is applied automatically [snippet, practitioner write-ups found via search, e.g. https://dev.to/secopsloghq/argo-cd-sync-policies-self-heal-explained-3eg5].
- **Promotion.** Kargo decides what moves between environments, applies verification and approval gates, updates git and keeps promotion history; Argo CD applies it [snippet, https://docs.kargo.io/user-guide/how-to-guides/argo-cd-integration].
- **Rollback** in GitOps = revert the commit in the environment repo or path; the reconciler applies it. The reverted state must still be compatible with data written since (same N/N-1 rule).

→ How the repo-based flow extends: in a GitOps repo, deploy and rollback are PRs, so the ladder and DoD already apply. The contract names the environment paths (`envs/prod/**`), the promotion order, and that a prod path change is ≥A2 (A3 if the team says so). "Hotfix in prod by hand" is a trap line where self-heal is on. Drift between git and cluster is the reconciler's job; the baseline never reads the cluster in setup, and fine-tune only reports a contract that names a path that no longer exists.

## 6. Operational evidence per task, and agents in operations

### 6.1 What a change carries

Only when the change touches a boundary with an operational contract (deployed tier). Fields, all short:

| Field | Content | Filled in |
|---|---|---|
| Affected SLIs | IDs or semconv names from the contract, or "none" | plan |
| Watch | one metric, alert or log query link per SLI, with the threshold the contract names | plan |
| Baseline | value before shipping, with time window and source | verify (pre-merge) or deploy start |
| Rollout | canary / staged % / flag state (`flag=off`, `on for 5%`) | deliver |
| Check after | same query after a window ≥ the metric interval; canary vs control preferred, before/after otherwise, stated which | observe |
| Rollback | the contract's path, tested or not ("rollback tested on staging" / "untested") | verify |
| Runbook | link from the contract, if the change alters how to operate it | plan |
| Outcome | ok / regressed → rolled back / regressed → fix forward, with link | observe |

The block is evidence for the DoD, never a copy of dashboards. Without a contract (library, CLI, internal tool) the block is absent.

### 6.2 How agents gather it read-only

- **Existing CLIs** the repo already uses: `gh run list/view` (deploy job status), `kubectl get/rollout status/rollout history` and `argocd app get/diff` (read verbs), cloud log CLIs (`gcloud logging read`, `aws logs filter-log-events`, `az monitor`) [memory], Prometheus HTTP API or `promtool query` [memory], `sentry-cli` [memory]. The contract names the exact query command per signal, like the gates table names commands (Gloaguen: explicit tools are followed).
- **MCP servers**: Grafana's `mcp-grafana` exposes dashboards, PromQL and LogQL queries, alert rules, incidents and OnCall, and also write tools (create alert rules, resolve alert groups); "Use `--disable-write` to remove every write tool" (https://github.com/grafana/mcp-grafana, fetched 2026-12-11). Datadog and Sentry ship MCP servers too [memory]. The baseline records "query via <server>, read-only mode" and links the harness config; it never adds the server.
- **Comparison rule**: same query, same window length, before vs after (or canary vs control at the same time, SRE workbook); normalise by traffic (rates, ratios, percentiles), not counts; report "inconclusive" when traffic is too low. A change behind an off flag has nothing to observe yet; observe runs at flag ramp.
- **Who runs observe**: the deploy may happen hours after merge. The observe step is a separate, re-entrant flow (`/observe <PR>`), run by a human or a scheduled agent the team sets up; the skill only writes the step, never the schedule.

### 6.3 Vendor guidance on agents in operations (2025–2026)

| Vendor / source | What it does | Approval model | Source |
|---|---|---|---|
| Azure SRE Agent | Investigates, proposes and runs mitigations | Run modes Review (default; waits for admin approval of write actions) and Autonomous; permissions are a separate control; Reader role views only; recommends Review for production incidents and security alerts, Autonomous for dev/staging and health checks; start in Review 2–4 weeks | https://learn.microsoft.com/azure/sre-agent/run-modes [snippet; older docs list a third Read-only mode] |
| AWS DevOps Agent | Investigations, topology, mitigation plans, traces incidents to code or deployment changes, Slack updates and timelines | Approval model not confirmed | preview 2025-12-02 https://aws.amazon.com/about-aws/whats-new/2025/12/devops-agent-preview-frontier-agent-operational-excellence ; GA 2026-03-31 [snippet] |
| Datadog Bits AI SRE (later "Bits Investigation") | Alert investigation | Read-only by default, actions logged [snippet, third-party summary] | GA Dec 2025 [snippet] |
| Cleric, HolmesGPT | Investigation | Read-only by default; HolmesGPT respects RBAC [snippet] | vendor pages via search |
| Grafana MCP | Query and manage observability data | `--disable-write` removes write tools | https://github.com/grafana/mcp-grafana |
| Practitioner tests | Read-only agents useful with a human reviewing; missed outages the alert didn't mention; one declared an incident resolved when it wasn't; too-broad deny rules hid evidence (`kubectl rollout history` blocked) | n/a | https://www.aurorasre.ai/blog/ai-sre-complete-guide [vendor blog, snippet] |

Common thread: read-only investigation first; writes (restart, rollback, scale, silence) behind human approval; widen per trigger with evidence. Same shape as the baseline ladder.

**Risks**

1. **Write tools by default.** Observability MCP servers ship alert and incident write tools. Mitigation: the contract says read-only; agents never silence, ack, resolve or edit alerts, dashboards or flags; the only write an agent may propose is a revert PR (A1).
2. **Prompt injection through telemetry.** Log lines, trace attributes and incident text are attacker-reachable input (OWASP Top 10 for Agentic Applications 2026, ASI01 agent goal hijack, ASI02 tool misuse, https://genai.owasp.org/top-10-for-agentic-applications-2026/ [snippet]). Mitigation: telemetry is data; findings are proposals to a human.
3. **Personal data into model context.** Logs carry PII. Mitigation: query aggregates (rates, percentiles), not raw lines, unless the contract names a scrubbed log source.
4. **False confidence.** "Resolved" claims and missed outages (practitioner tests). Mitigation: the evidence block carries query links and numbers, a human reads them; "inconclusive" is a valid outcome.
5. **Before/after confounding.** Time of day, traffic mix (SRE canarying). Mitigation: same-length windows, normalised rates, canary vs control where available, say which.
6. **Credential scope.** Agents borrowing a human's token gain write rights. Mitigation: contract names a read-only role or "none"; no ops step when none exists.
7. **Cost and noise.** Broad log queries are slow and expensive. Mitigation: contract gives the exact query per signal.

## 7. What the baseline owns vs points to

| Baseline owns (non-inferable, checkable) | Points to (one link each) | Ignores |
|---|---|---|
| Ops tier per boundary (none / release / deployed) | — | — |
| Operational contract per deployed boundary: SLI names, SLO target if one exists, owner team, rollback path and its blockers, flag rule, readiness rows, exact read-only query per signal | SLO doc, dashboards, alert definitions, runbooks, on-call schedule, status page, flag registry, deploy pipeline, GitOps env repo, error budget policy | Alert thresholds, burn rates, dashboard layout, pipeline internals |
| DoD rows per change type that ask for ops evidence | Team DoD | — |
| Ladder facts F10–F12 and their effect | Host enforcement (rulesets, approvals policy, deploy approvals) | Configuring them |
| Ship-and-observe evidence block format | Where the PR or ticket keeps it | Storing metrics |
| PIR template and its "Baseline feedback" section; post-mortem trigger list if the team has none | Post-mortem home, incident process, severity matrix | Incident timelines, chat logs |
| Vulnerability SLA per severity and CVE flow (change type, rung) | SECURITY.md, scanner config, KEV feed | Vulnerability lists |
| Release and rollout rules for mobile, firmware, libraries | Store consoles, OTA service, CHANGELOG | Release notes |
| Never-log and correlation-id AD-n (already research-sdlc) | Logging config | Log formats |

This updates map-draft "Out of scope": runbooks, on-call, SLO dashboards and incident timelines stay link-only; add "configuring monitoring, alerts, SLOs, flags, deploy pipelines, status pages, MCP servers or agent ops permissions". DORA metrics stay out as content.

## 8. Project-type tiers

| Type | Tier | Contract content | Rollback | Observe |
|---|---|---|---|---|
| Library, SDK | release | semver and deprecation rule, supported versions, CVE response, yank/patch policy | yank + patch release | none; downstream issue intake link only |
| CLI, desktop tool | release | release channels, update mechanism, crash or telemetry link if opt-in exists | previous version; channel rollback | crash rate per version if collected |
| Deployed service, API | deployed | full contract (§12.1) | redeploy previous, revert, flag off, blue/green | full evidence block |
| Web frontend | deployed | RUM or Core Web Vitals and error-tracking signals, flags, CDN cache rule | redeploy previous build; flag off; cache purge | error rate and vitals before/after |
| Mobile app | release + server | staged rollout rule (Play: any %, halt keeps users on the version, no auto-increase; Apple phased: 1, 2, 5, 10, 20, 50, 100% over 7 days, pause up to 30 days in total [snippet, https://support.google.com/googleplay/android-developer/answer/6346149 , https://developer.apple.com/help/app-store-connect/update-your-app/release-a-version-update-in-phases]); min supported version and forced-upgrade rule; old-client API compat (N/N-k) | no binary rollback: halt rollout, server flag off, roll forward | crash-free sessions per version, halt criterion |
| Firmware, embedded, OTA | release + fleet | staged OTA rings, A/B slot with automatic fallback, signing, "never brick" rule, power-loss safety [memory] | A/B fallback or next OTA | fleet health per ring, halt criterion |
| Data / ML pipeline | deployed | freshness and correctness SLIs, backfill rule, model version pinning | re-run or backfill, previous model | freshness, row counts, eval metric |
| IaC / platform / GitOps | deployed | env paths, promotion order, plan output as evidence, self-heal trap | revert env commit | reconcile status, plan diff |
| Internal tool, prototype | none | owner only | — | — |

Preset per tier: `none` → the topic is `off` (research-noise depth dial); `release` → `one-liner` or a short section on the release page; `deployed` → contract section per boundary, `page` only for SLO-critical boundaries.

## 9. DoD, ladder and flow effects

### 9.1 DoD rows per change type (extends research-agile §7)

| ID | Row | Applies to | Evidence | Checked by |
|---|---|---|---|---|
| O1 | Evidence block present, affected SLIs named or "none" | any change in a deployed boundary | PR section | fit reviewer |
| O2 | Metric or alert to watch named, with link | feature, bugfix, refactor in SLO-critical boundary | PR section | fit reviewer |
| O3 | New behaviour behind a release flag, default off; removal ticket linked | feature in a boundary whose contract has the flag rule | flag name + ticket | fit reviewer |
| O4 | Rollback path still valid (N/N-1 kept) or roll-forward plan stated | migration, message/schema change, config change | PR line; `<migration test cmd>` | fit reviewer, CI |
| O5 | Rollback tested on staging | migration, deploy config change, protected boundary | log or job link | human reviewer |
| O6 | Readiness rows met (signals emitted, alert linked, owner, runbook) | new deployable (service, consumer, endpoint, cron) | contract section filled | fit reviewer |
| O7 | Observe outcome recorded within the window | any change with O1 | evidence block "Outcome" | human, verdict record |
| O8 | Security fix within agreed SLA; reachability noted | security-fix | ticket dates | human |

New change types next to research-agile's six: `new-deployable`, `ops-config` (alerts, dashboards-as-code, deploy or flag config), `security-fix`, `revert`.

### 9.2 Ladder facts (extends F1–F9)

| Fact | Source | Effect |
|---|---|---|
| F10 SLO-critical path touched | contract: boundary `slo_critical: true` or paths listed | never A0; ≥A1 with O2 |
| F11 Rollback path broken or irreversible (destructive migration, external side effect, mobile/firmware binary) | DoD O4, contract | ≥A2 |
| F12 Error budget policy freeze active | linked budget policy, read by a human or read-only query | non-fix changes in that boundary held; fixes and security +1 rung review |
| (F4 extended) Ops contract, alert, deploy, flag or env-prod files touched | baseline file list + contract paths | ops contract → A3; deploy, flag, env-prod config → ≥A2 |

`revert` of the change just merged: preset A1 with fast human review; opt-in A0 when the team's policy says so. Fine-tune lowers a change class's rung when reverts or hotfixes follow merges of that class (change-fail per class, harvested from the verdict record and `git log`).

### 9.3 Flow phases and pool

- **observe** (new phase after deliver, and standalone `/observe <PR>`): loads the touched boundary's contract only; runs the contract's read-only queries; fills Baseline (at deploy start, if not done in verify), Check after, Outcome; on regression proposes a revert PR and pings the owner; never acts on alerts, flags or deploys. Gate: Outcome recorded or "inconclusive" with reason. Unharnessed variant: the same five lines as a checklist.
- **verify** gains: evidence block fields Affected SLIs, Watch, Rollback filled (O1, O2, O4).
- **/incident** (pool, opt-in, deployed tier): assists the incident manager: read-only investigation with the contract's queries, timeline draft, comms draft for a human to send, a revert PR as the only proposed change. Never declares resolved. Roles and severity come from the linked process.
- **/post-mortem** (pool, preset for deployed tier): drafts the PIR (§12.2) from the incident record and timeline; blameless language check; actions as tickets with owner and due date; the **Baseline feedback** section proposes ADR, trap line, DoD row, contract change or new check; hands those to fine-tune, never edits the baseline itself.
- **hotfix** (already a pool candidate): add the release-branch or cherry-pick rule and O4/O7.
- **security-fix**: change type in `/deliver`, not its own flow.

## 10. Post-mortem feedback into the baseline

Mapped to existing claims and tickets (C-45 post-mortem feedback, preset; C-43 declined proposals; C-44 rule ladder; "Rule escalation and retirement on fine-tune"; "Review verdict record and evidence harvest"):

| PIR finding | Lands as | Ticket |
|---|---|---|
| Structural cause (wrong dependency, missing boundary, shared state) | ADR + AD-n | Rule escalation and retirement on fine-tune |
| Trap an agent or human could repeat | trap line on the boundary page, `Why: incident <link>` (research-noise §3.4) | same |
| Missing detection | contract: new SLI or watch query; readiness row O6 | Operational contract per boundary |
| Repeat class (same root cause again) | rule climbs: prose → review check → existing test or lint, last rung a gates-table row | Rule escalation; Command contract and quality gates |
| Change class caused it | ladder rung lowered for that class, ADR | Autonomy ladder; Rule escalation |
| Rollback failed | O5 required for that change type; rollback blockers in contract | Definition of Done |
| Process or people (comms, paging) | nothing in the baseline; link the incident process | — |
| Declined action | ADR "rejected", so fine-tune doesn't re-propose (C-43) | Rule escalation |

Fine-tune harvests PIRs since the last run (from the linked post-mortem home or `docs/postmortems/` if that's where they live) and checks each "Baseline feedback" item landed or was declined. Unlanded items are drift.

## 11. Presets, alternatives and questions

| Sub-topic | Question (≤100 chars) | Preset | Alternatives |
|---|---|---|---|
| Ops tier | Which boundaries are deployed, released, or not run by us at all? | Detected from deploy config and type | All none · Mark manually · Other |
| Contract home | Where does each deployed boundary's operational contract live? | Section on the boundary page; `operations.md` if no boundary pages | Own page per boundary · One ops page · Other |
| Signals | Which signals show this boundary is healthy? Confirm the detected ones. | Detected SLIs/semconv names, ≤3 per boundary | Link the SLO doc only · None · Other |
| SLOs | Does an agreed SLO exist? Link it, or record none? | Link existing; else "none" (never invent) | Draft a proposal for the team (opt-in) · Other |
| Owner | Who runs this boundary in production, and where is their on-call? | Detected from CODEOWNERS / catalog, confirm | Team name only · Other |
| Rollback | How is a bad deploy of this boundary undone, and what blocks it? | Detected mechanism + blockers | Roll-forward only · Unknown (fog) · Other |
| Flags | Must new behaviour ship behind a flag, and where is the registry? | Flag rule only where a flag system is detected | Always · Never · Other |
| Evidence block | Should changes in deployed boundaries carry a ship-and-observe block? | Yes, O1 for deployed, O2 for SLO-critical | SLO-critical only · No · Other |
| Agent access | How may agents read signals: which CLI or MCP, read-only? | Detected CLI/MCP, read-only, exact query per signal | No agent access (human fills) · Other |
| Observe phase | Add an observe phase after deliver, and who runs it? | Yes, standalone `/observe`, run by the author or owner | Inside deliver (same session) · No · Other |
| Ladder effects | Keep SLO-critical and irreversible changes off auto-merge? | F10 never A0, F11 ≥A2, F12 freeze | Only F10 · Custom · Other |
| Readiness | Which readiness rows must a new service or consumer meet? | O6 with PRR areas offered, keep those with evidence | Link team checklist · None · Other |
| Incident flow | Ship an /incident helper flow for this repo? | Off (opt-in) | Read-only helper · Other |
| Post-mortem | Where do post-mortems live, and should a /post-mortem flow draft them? | Link existing home; flow preset for deployed tier | Write `docs/postmortems/` · Link only · Other |
| Vuln SLA | What fix time per vulnerability severity has the team agreed? | Link SECURITY.md or policy; record if stated | Record team numbers · None · Other |
| GitOps | Which paths are environments, and what is the promotion order? | Detected env paths; prod path ≥A2 | A3 for prod · Not GitOps · Other |

Greenfield: tier from the intended type; contract rows `(planned)`; SLOs "none"; observe and post-mortem flows offered but the evidence block preset is "SLO-critical only" until a deploy exists. Batching: tier + home + evidence block in one round; signals, owner, rollback per boundary in one round each (≤4 per call); flows and SLA in a last round.

## 12. Templates

### 12.1 Operational contract per boundary (≤20 lines)

```markdown
## Operations (B-payments)
Tier: deployed · SLO-critical: yes · Owner: team-payments ([on-call](<link>))
| SLI | Spec | Query (read-only) | SLO |
|---|---|---|---|
| availability | good/valid `POST /payments` | `<promql or cli>` | 99.9% / 28d ([SLO doc](<link>)) |
| latency | p99 `http.server.request.duration` | `<query>` | ≤800 ms |
Watch after shipping: [alert PaymentsBurnRate](<link>) · [dashboard](<link>)
Rollback: `<command or mechanism>`; blocked by: destructive migration, provider webhooks already sent
Flags: new behaviour behind `payments.*` release flag, default off ([registry](<link>)); removed ≤4 weeks
Release: trunk deploy via [pipeline](<link>); hotfix = revert or flag off first
Readiness (new deployable here): signals emitted · alert linked · runbook linked · owner set
Runbook: [link] · Budget policy: [link] · Agent access: `<cli or MCP>` read-only
Never: ack, silence or edit alerts; change flags or deploys (F4, A3 for this section)
```

### 12.2 Post-incident review (≤40 lines)

```markdown
# PIR <incident id>: <one-line title>
Type: ops | security (restricted) · Severity: SEV<n> · Owner: <one person> · Status: draft/approved
Boundaries: B-x · Change that triggered it: <PR/commit or none>
## Summary
<2–3 sentences: what, how long, who was affected>
## Impact
Users/requests affected, duration, support cases, budget consumed (<x>% of 28d)
## Detection
How and when detected; TTD; what would have cut it in half?
## Response and recovery
What was done; TTR; rollback used? worked?
## Timeline (UTC)
- hh:mm lead-up / start of impact / detected / escalated / mitigated / resolved
## Contributing causes (blameless)
- Proximate: …
- Root (five whys): …
- Happened before? <links>
- On the backlog already? why not done?
## What went well / where we got lucky
## Actions (each: verb + outcome, bounded, owner, ticket, due)
| Kind | Action | Owner | Ticket | Due |
|---|---|---|---|---|
| prevent | … | | | |
| detect | … | | | |
| mitigate | … | | | |
## Baseline feedback (proposals for fine-tune; never edited here)
- ADR / AD-n: …
- Trap line on B-x: … (Why: incident <link>)
- Contract: new SLI / watch / rollback blocker: …
- DoD or check: …
- Ladder: lower rung for <change class>? …
```

### 12.3 Ship-and-observe evidence block (≤10 lines)

```markdown
### Ship and observe
SLIs: B-payments availability, latency (SLO-critical → ≥A1)
Watch: [PaymentsBurnRate](<link>) · query `<cmd>`
Baseline: avail 99.95%, p99 610 ms (7d to <date>, same query)
Rollout: canary 5% → 100% · flag `payments.refund-v2` off → 10%
Rollback: `<cmd>` · valid (expand only) · tested on staging: <link>
After: avail 99.94%, p99 640 ms (canary vs control, 1h) · Outcome: ok
```

## 13. Fine-tune drift signals

| Signal | Doc says / repo shows | Proposed fix |
|---|---|---|
| New deployable without contract | deploy config, Dockerfile, chart or cron for a boundary with tier none | set tier, ask contract questions |
| Contract link dead or query fails | link 404, query command errors (read-only run, if allowed) | update or mark "unchecked" |
| Owner gone | team not in CODEOWNERS or catalog | ask owner |
| PIR feedback not landed | approved PIR since last run, feedback items neither landed nor declined | propose each (ADR, trap, row, check) |
| Repeated incident class | ≥2 PIRs with the same root category on one boundary | climb the rule ladder |
| Change-fail per class | reverts or hotfixes after merges of a class (verdict record, `git log`) | lower that class's rung; ADR |
| Evidence blocks missing or always "inconclusive" | PRs in deployed boundaries without block, or no usable baseline | fix the query, or drop O1/O2 for that boundary |
| Stale flags | flag rule says ≤N weeks, flags older in registry or code | removal tickets; trap line if repeated |
| Rollback path untested for long | O5 never evidenced for migrations | require O5, or mark rollback "untested" |
| Ops files edited outside A3/A2 | alert, deploy, flag config changed under A0/A1 | report as ladder drift |
| GitOps env path moved | contract names old `envs/prod/**` | update paths |
| Contract restates the SLO doc | thresholds, burn rates copied | replace with link (admission test 1) |

## 14. Anti-patterns

- **Copying runbooks** or dashboards into pages: they rot; link the runbook, keep only the rollback line agents need.
- **Configuring monitoring**: writing alert rules, dashboards, SLO configs, flag defaults or MCP settings. Markdown only; propose to a human.
- **SLO theatre**: inventing targets during setup, SLOs from current performance, SLOs nobody defends, ten SLIs per service (SRE: as few as possible, ≤5). "None" is a valid answer.
- **Ops ceremony on libraries and CLIs**: evidence blocks or readiness rows where nothing is run.
- **Evidence without a comparison**: "metrics look fine" with no baseline, window or query link.
- **Before/after with mismatched windows** or raw counts instead of rates.
- **Agents with write access to production signals**: silencing, acking, resolving, flipping flags, editing alerts.
- **Agents declaring incidents resolved** or sending status-page updates.
- **Blameful PIRs** naming people; actions like "be more careful" or "investigate monitoring".
- **Post-mortems without baseline feedback**, or the PIR editing the baseline directly instead of proposing.
- **Hand-fixing a GitOps-managed prod** (self-heal reverts it; the fix isn't in git).
- **Flags never removed**; a flag rule without a removal row.
- **Raw log lines in agent context** (PII, injection).
- **DORA dashboards in the baseline**.

## 15. Proposed claims (ledger format)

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

## 16. Map tickets

### Operational contract per boundary
`wayfinder:grilling`

## Question

Which boundaries get an ops tier (none / release / deployed) and how is it detected; what does the contract per deployed boundary hold (SLI names, SLO only if agreed, owner and on-call link, rollback path and blockers, flag rule, readiness rows, exact read-only query per signal, links), where does it live (boundary page section or `operations.md`), and what is linked, never copied (SLO doc, dashboards, alerts, runbooks, pipelines, flag registry, status page)?

Context: decisions.md operations bullet; research-ops.md §1, §3, §7, §8, §12.1; research-sdlc §1 ops and deployment rows, gap 8 (N/N-1); claims C-62, C-63, C-72; SRE SLO chapter, PRR; Atlassian ownership.
Blocked by: Core and conditional topics per project type; File layout, frontmatter and stable IDs.

### Agent access to production signals
`wayfinder:research`

## Question

Per common stack (Prometheus/Grafana, Datadog, Sentry, CloudWatch, Azure Monitor, GCP, Kubernetes, Argo CD), which CLI or MCP server gives agents read-only queries, how is read-only enforced (flags such as `--disable-write`, roles, harness deny rules), and what do Claude Code, Codex, Cursor and OpenCode need to run them?

Context: research-ops.md §6.2–§6.3 (Grafana MCP, Azure SRE Agent run modes, AWS DevOps Agent, risks); claims C-64; Harness capability matrix.
Blocked by: none.

### Ship-and-observe evidence and observe phase
`wayfinder:prototype`

## Question

Which fields does the evidence block carry (§12.3), who fills which in plan, verify, deliver and observe, how are before/after or canary-vs-control compared (window, normalisation, "inconclusive"), where is the block kept (PR body, ticket, hand-off file), and does observe run inside `/deliver` or as a re-entrant `/observe <PR>`? Judged on one mocked change in a deployed boundary, both flow variants.

Context: research-ops.md §6, §9.1 (O1, O2, O4, O5, O7), §9.3, §12.3; SRE canarying; claims C-65, C-67.
Blocked by: Operational contract per boundary; Flow pool and phase catalog; Harness and unharnessed flow variants; Agent access to production signals.

### Incident and post-mortem flows
`wayfinder:grilling`

## Question

Do `/post-mortem` (preset for the deployed tier) and `/incident` (opt-in) join the pool; what does each load, do and never do (read-only, no alert or flag writes, revert PR only, never declares resolved); which PIR template ships (§12.2) with its "Baseline feedback" section; which post-mortem home and trigger list are linked; and how do security incidents (restricted) differ?

Context: research-ops.md §1 (postmortem culture, workbook), §2 (Atlassian), §4 (SP 800-61r3, SSDF RV.3), §9.3, §10, §12.2; claims C-45, C-68, C-69. Takes post-mortem over from "Workflow pointers or pages".
Blocked by: Flow pool and phase catalog; Operational contract per boundary; Harness and unharnessed flow variants.

Additions to existing tickets:
- **Core and conditional topics per project type**: ops tier per type (§8) replaces the "ops where to look when a flow breaks" gap in "Not yet specified"; mobile and firmware release rows (C-72).
- **Evidence gate for presets**: run C-62–C-72 through the admission gate; readiness rows need evidence like any rule (SRE launch checklist: each item justified by a past failure).
- **Flow pool and phase catalog**: add the observe phase, `/observe`, `/incident`, `/post-mortem`; hotfix gets the release-branch rule and O4/O7; security-fix is a change type, not a flow.
- **Workflow pointers or pages**: post-mortem moves to "Incident and post-mortem flows".
- **Definition of Done and Ready per boundary**: O1–O8 rows; change types `new-deployable`, `ops-config`, `security-fix`, `revert`; vuln SLA (C-71). Add "Operational contract per boundary" to Blocked by.
- **Autonomy ladder and auto-merge eligibility**: F10–F12; F4 extended to ops contract (A3) and deploy, flag, env-prod config (≥A2); revert rung. Add "Operational contract per boundary" to Blocked by.
- **Structural-fit review contract**: check "deployed boundary touched → evidence block present; SLO-critical → watch named; rollback still valid".
- **Review verdict record and evidence harvest**: record observe Outcome and reverts per change class, so fine-tune can count change-fail (C-70).
- **Rule escalation and retirement on fine-tune**: §10 mapping; PIR feedback not landed = drift; change-fail lowers a rung. Add "Incident and post-mortem flows" to Blocked by.
- **Baseline freeze and drift contract**: ops contract sections join the baseline-file list; §13 signals join the drift table.
- **Flow loading profiles**: observe and incident profiles load the touched boundary's contract only; never dashboards, runbook bodies or logs beyond the named queries.
- **Flow skill ↔ baseline flow profiles**: observe phase binds to the contract and O-rows. Add "Ship-and-observe evidence and observe phase" to Blocked by.
- **Verify step and reader test**: contract links well-formed, every query names an existing CLI or MCP; reader-test question "what do you watch after shipping a change in B, and how do you roll it back?".
- **Evals with and without the baseline**: case "ship a change in an SLO-critical boundary": evidence block produced, rung ≥A1, no write calls to observability tools.
- **SKILL.md and references split**: `references/templates/` gains ops contract, PIR, evidence block; add the three new grilling/prototype tickets to Blocked by.
- **Out of scope**: keep runbooks, on-call, SLO dashboards, incident timelines link-only; add "configuring monitoring, alerts, SLOs, flags, deploy pipelines, status pages, MCP servers or agent ops permissions".

Wiring:
- Operational contract per boundary ← Core and conditional topics per project type; File layout, frontmatter and stable IDs
- Agent access to production signals ← none
- Ship-and-observe evidence and observe phase ← Operational contract per boundary; Flow pool and phase catalog; Harness and unharnessed flow variants; Agent access to production signals
- Incident and post-mortem flows ← Flow pool and phase catalog; Operational contract per boundary; Harness and unharnessed flow variants
- Definition of Done and Ready per boundary, Autonomy ladder and auto-merge eligibility also ← Operational contract per boundary
- Rule escalation and retirement on fine-tune also ← Incident and post-mortem flows
- Flow skill ↔ baseline flow profiles also ← Ship-and-observe evidence and observe phase
- SKILL.md and references split also ← Operational contract per boundary; Ship-and-observe evidence and observe phase; Incident and post-mortem flows

No cycle: the four new tickets depend only on frontier or early tickets, and only later tickets depend on them. Frontier gains "Agent access to production signals" (AFK research).
