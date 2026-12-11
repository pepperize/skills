# Agile agreements and the autonomy ladder for pruner

Deepens research-sdlc.md §2 "Agile agreements and the autonomy ladder". It checks that section's [memory] claims, fills gaps on DoR/DoD shape, splitting, sizing, vendor approval models and PR evidence, and refines its two proposed tickets. Binding: decisions.md (agile, static analysis and review bullets); the admission gate in claims-ledger.md.

Notation: all URLs fetched or searched on 2026-12-11 unless marked. **[memory]** = not re-fetched. **[snippet]** = seen only in search-result text, not the page.

## 0. Verdict on research-sdlc §2

| research-sdlc claim | Check | Result |
|---|---|---|
| Scrum Guide: DoD as the Increment's commitment [memory] | Fetched https://scrumguides.org/scrum-guide.html | Confirmed: "For the Increment it is the Definition of Done". **New:** the Guide has no "Definition of Ready"; it has "deemed ready for selection" as an outcome of refinement |
| Atlassian DoD/DoR [memory] | Not fetched | Still [memory]. Replaced as primary source by the Agile Alliance glossary and the Scrum.org/Cohn critique (§1.1) |
| INVEST [memory] | Fetched https://xp123.com/invest-in-good-stories-and-smart-tasks/ | Confirmed: Bill Wake, 2003; also SMART for tasks (Specific, Measurable, Achievable, Relevant, Time-boxed) |
| beads ready queue, states open/in_progress/blocked/closed [memory] | Fetched https://github.com/steveyegge/beads | Partly: `bd ready` = no open blockers; `--claim` sets assignee + `in_progress`; deferral hides children. README names no full status list and no label or human/agent convention |
| Renovate: auto-merge only low-risk with coverage [memory] | Fetched https://docs.renovatebot.com/key-concepts/automerge/ | Confirmed and sharper: automerge "any dependency update where you would select merge anyway"; lock-file maintenance lowest risk; exclude 0.x; production deps "only with good test coverage"; never merges in the run that created the PR |
| Copilot: agent can't approve or merge; requester can't approve; workflows wait | Re-fetched https://docs.github.com/en/copilot/concepts/agents/coding-agent/risks-and-mitigations | Confirmed. **New** (rulesets page): repositories get "an extra approval requirement for unattributed Copilot pull requests by default" |
| "No vendor lets the agent self-approve" | Claude Approvals, Cursor approval agent | **Needs correction.** A *separate* AI reviewer may now approve under a policy file (§3.2). Still true: the authoring agent never approves its own PR |
| Ladder A0 "one human or bot approval as the host requires" | Same | Keep, and name the condition: the bot approver is not the author and reads its policy from the base branch |

## 1. DoR, DoD and acceptance criteria

### 1.1 Definition of Ready

- Scrum Guide 2020: refinement breaks down and defines backlog items "into smaller more precise items"; items that can be Done within one Sprint "are deemed ready for selection". No DoR artifact. https://scrumguides.org/scrum-guide.html
- Agile Alliance: DoR = explicit, visible criteria, "usually based on the INVEST model", that a story meets before it's accepted into the iteration. https://www.agilealliance.org/glossary/definition-of-ready/
- Critique: a DoR that demands items be 100% finished first becomes "a big step toward a sequential, stage-gate approach" (Cohn, https://mountaingoatsoftware.com/blog/the-dangers-of-a-definition-of-ready); Scrum.org lists DoR among the anti-patterns that make teams wait for fully specified items (https://www.scrum.org/resources/blog/why-isnt-definition-ready-described-scrum-guide) [snippet]. Consensus across both: fine as a guideline, harmful as a gate.

**For agents the gate argument flips, but only for one door.** A human team can negotiate an unclear story mid-sprint; an AFK agent can't, and mattpocock's `ready-for-agent` means "fully specified, with an agent brief attached" (local copy of `docs/engineering/triage.md`, mattpocock-skills 1.3.1, Oct 2026). So the DoR is a gate **into `ready-for-agent`** and a guideline everywhere else. Items that fail it go to `human:refine` or `ready-for-human`; they aren't blocked from work.

### 1.2 Definition of Done

- Scrum Guide: DoD is "a formal description of the state of the Increment when it meets the quality measures required for the product". One per product; teams may add stricter ones. https://scrumguides.org/scrum-guide.html
- The Guide has no per-boundary or per-change-type DoD. Splitting it is a baseline extension, justified by evidence that agent PR acceptance differs by task type (docs 82.1% vs feature 66.1%; Pinna et al., https://arxiv.org/abs/2602.08915, v2 May 2026) and that revisions cluster in "bug fixes, documentation, and adherence to project-specific standards" (Watanabe et al., https://arxiv.org/abs/2509.14745, v3 Feb 2026).

**Making a DoD agent-checkable.** Every row gets an *Evidence* and a *Checked by* cell, the same contract as AD-n "Checked by" (claims-ledger C-4, gate test 4):

| Evidence kind | Example | Who checks |
|---|---|---|
| Command | `dotnet build`, `<lint cmd>`, filtered test run | CI required check or the implement step (commands from the static-analysis baseline topic) |
| Check | Required status check, CODEOWNERS, approval policy | Host (pointer only) |
| Review question | "Does the new test fail on the old code?" | Fit reviewer, citing the row ID (D-n) |
| Diff fact | "No test file deleted or assertion loosened" | Fit reviewer or a diff script the team already has |
| Unchecked | Honest marker | Fine-tune lifts it up the rule ladder (C-44) if broken repeatedly |

A row with no evidence fails admission gate test 4 and is cut. A row that only restates CI ("tests pass") fails test 1 when CI already enforces it; keep it only as a pointer line.

### 1.3 Acceptance criteria

- INVEST's T: "the team understands the story well enough to write a test for it" (Wake 2003).
- Given/when/then comes from BDD (Dan North, "Introducing BDD", 2006, https://dannorth.net/introducing-bdd/ [memory]; Gherkin reference https://cucumber.io/docs/gherkin/reference/ [memory]).
- **When AC are worth writing for agents:** when the agent can't infer the expected behaviour from code and the ticket, i.e. bugfix (the repro is the AC), feature, rule change. Not for docs-only, dependency bumps or pure refactors, where the change-type DoD row is the AC ("behaviour unchanged"). The existing Repo A gate (each acceptance criterion maps to a test or check) is the right shape: AC → test name, not AC → prose.
- Preset form: one line per AC, given/when/then only when the behaviour has a precondition. Each AC names its test or check. No Gherkin files unless the repo already runs them.

## 2. Refinement, splitting and sizing for agent work

### 2.1 The `human:refine` loop

```
needs-triage ─▶ (DoR passes?) ─yes─▶ ready-for-agent ─▶ agent session ─▶ PR (rung from §3)
                     │no
                     ▼
               human:refine ─▶ human splits / answers / names boundary ─▶ back to DoR
                     │ judgement, access or manual test needed
                     ▼
               ready-for-human
```

- The agent may *propose* a split and a DoR checklist as a comment; a human confirms. Same "recommends and then waits" rule as mattpocock `triage`, and the same reason wayfinder stopped labelling its own tickets `ready-for-agent` (changeset `wayfinder-labels-refs-research-prs.md`, #518, mattpocock-skills 1.3.1).
- An agent that finds mid-task the ticket is unclear stops and moves it to `human:refine` (matches Repo A escalation and Google "one retry then a human", research-frontier).

### 2.2 Splitting patterns

| Source | Patterns | Agent use |
|---|---|---|
| SPIDR (Cohn, https://www.mountaingoatsoftware.com/blog/five-simple-but-powerful-ways-to-split-user-stories) | Spikes, Paths, Interfaces, Data, Rules | Spike = a research-only agent task whose output is a split, not code |
| Humanizing Work guide (Lawrence, https://www.humanizingwork.com/the-humanizing-work-guide-to-splitting-user-stories/) | Workflow steps, Operations, Business rule variations, Variations in data, Data entry methods, Major effort, Simple/complex, Defer performance, Break out a spike | Prefer splits that expose low-value parts or give equal sizes |
| Baseline-specific (untested) | **One boundary per story**, or state the cross-boundary delta; **separate structural from behavioural** (rule change / new boundary first, as A3; feature on top, as A1) | Lets the protected or structural slice go to a human while the rest stays agent work |

Only the baseline-specific heuristics are the skill's to write; SPIDR and the flowchart are linked from the refinement pointer, not copied.

### 2.3 Sizing to one agent session

- Agent capacity isn't the limit. METR (2026-11-20, https://metr.org/blog/2026-11-20-q4-2026-capability-update/): frontier 50% time horizon ≈39–40 h on the pooled suite (95% CI 12 h to >1,000 h), doubling every ≈3.6 months. Models "appear to have worse judgement than human experts" on tasks without fast feedback. A 50% success rate isn't a merge bar.
- In practice turns are short: Claude Code median turn ≈45 s, 99.9th percentile grew from <25 to >45 min, Oct 2025–Jan 2026 (Anthropic, https://www.anthropic.com/research/measuring-agent-autonomy, 2026-02-18).
- **Review is the limit.** AI-assisted authoring raises reviewer burden through "lack of author stewardship" and PR volume and size (Newman, Bird, Butler, Murphy-Hill, https://arxiv.org/abs/2611.18939, Nov 2026; n=24 interviews, 2,590 survey). AI review rollout raised PR submissions ≈8% (human) and ≈5% (bot) (Copilot Reviewer natural experiment, https://arxiv.org/pdf/2611.22793 [snippet]). 45.1% of merged Claude Code PRs needed revisions (Watanabe et al.).
- Preset size rule: **one boundary, one change type, one PR a reviewer can read in one sitting**. A line count (e.g. ≤400 changed lines, after the SmartBear/Cisco review study [memory]) is an opt-in threshold, not a preset.

### 2.4 WIP limits for agents

- No study found on WIP limits for agents. Two hazards are concrete: parallel stories that share an integration-test database (Repo A's testing doc; research-gaps #13), and review queue growth (above).
- Preset: **open agent PRs awaiting human review ≤ N per reviewer** (N asked, default 2; untested) plus the existing "never two runs on the same shared test resource". The board enforces it; the baseline records the number and the shared-resource list.

## 3. The autonomy ladder

### 3.1 Frameworks: they rate the tool or the team; we rate the change

| Framework | Levels | Relevant idea |
|---|---|---|
| Sourcegraph (Quinn Slack, 2023-10-04, https://sourcegraph.com/blog/levels-of-code-ai) | L0 none … L3 supervised automation (human reviews final output) … L4 full automation (humans no longer review code) … L5 AI-led | SAE-style, per tool |
| Swarmia (Holkeri, 2026-03-19, https://swarmia.com/blog/five-levels-ai-agent-autonomy) | Assistive, conversational, task agent, autonomous teammate, agentic avalanche | "Higher isn't always better": match level to task clarity; higher levels add review burden |
| Dash0 (Blackmore, 2026-11-09, https://dash0.com/knowledge/the-six-levels-of-agentic-software-engineering) | L1–L5 with **L3.5 "selective auto-merge"**: routine PRs in qualifying services merge; humans review only high-risk services and out-of-policy changes | Closest to the baseline ladder: eligibility per service (boundary) |
| Anthropic, measuring autonomy (2026-02-18) | Empirical, no levels | Auto-approve grows with experience (≈20% → >40% of sessions); "too early to mandate specific interaction patterns" |
| Academic | LACG L0–L5; Berkeley RDI code/pipeline/demand autonomy (https://rdi.berkeley.edu/assets/position-auto-sd.pdf) [snippet] | No standard exists |
| GitHub | No published level scheme found | Copilot docs: agent can't merge; humans review |

**Consequence.** The baseline doesn't pick a team-level "we are L3". It writes a **per-change-class** ladder whose rung follows from baseline facts. A team can be "L3.5" for one boundary and "L2" for payments. That's the only framing where the architecture baseline has something non-inferable to add (gate test 1).

### 3.2 Vendor approval models

| Host / agent | Who may approve | Policy location | Source |
|---|---|---|---|
| Copilot cloud agent | Never the agent, never the requester; workflows wait for "Approve and run workflows" | Branch protection, rulesets | https://docs.github.com/en/copilot/concepts/agents/coding-agent/risks-and-mitigations |
| GitHub rulesets | N approvals; code owner review; dismiss stale approvals on push; **approval from someone other than the last pusher**; required reviewers by path (≤15 teams); required checks | Ruleset | https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets |
| GitHub merge queue | Merges FIFO after required checks run on `merge_group` | Branch protection | https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue |
| **Claude Approvals** (Claude Ship) | Rules by `paths`: `seats` (people), `claude: approves/comments/blocks`; override e.g. one seat and Claude approves when `claude/code_review = pass`; can test `pr/diff_lines`, `pr/authors`, `repo/change_risk`. Policy read **from the default branch**; built-in protected files (policy, `REVIEW.md`, `CODEOWNERS`, `.gitattributes`); docs say: "Don't rely on other files being protected", add `CLAUDE.md`, `AGENTS.md` yourself | `.claude/approvals.yml`, nested per directory | https://code.claude.com/docs/en/approvals-policy.md |
| Claude Code GitHub Actions | Pushes commits, opens PRs; trigger needs write access and a human actor; docs: "review Claude's changes before merging" | Workflow file | https://code.claude.com/docs/en/github-actions |
| Cursor "PR Routing & Approval" | Agent approves low-risk PRs under a max-risk threshold; never when Bugbot/Security findings need a human, or when policy files change (uses base-branch version) | `APPROVAL_POLICY.md` nearest in tree; `.cursor/approval-policies/ROUTING.md` | https://cursor.com/docs/approval-agents (308 → docs.grok.com page naming "Grok Build"; product identity unclear, treat as unstable) |
| Devin | Same branch protections as a human; auto-merge toggle in Devin Review enables GitHub auto-merge after required checks | Host settings | https://docs.devin.ai/work-with-devin/devin-review [snippet]; https://docs.devin.ai/enterprise/sdlc-integration [snippet] |
| Codex cloud | User reviews diff, then commits or opens a PR; no merge flow documented | n/a | https://learn.chatgpt.com/docs/cloud |
| Jules | Human approves the plan (auto-approved on a timer if the page is left); PRs wait for review | n/a | https://jules.google/docs/review-plan/ [snippet] |
| Renovate | Bot auto-merges after checks; platform auto-merge or merge queue | `renovate.json` | https://docs.renovatebot.com/key-concepts/automerge/ |

Common thread, updated: (1) the authoring agent never approves itself; (2) a separate reviewer, human or AI, may approve low-risk classes under a **policy file**; (3) both AI-approval products read policy from the **base branch** and treat policy-file edits as human-only. That independently confirms research-sdlc risk 2 (baseline read from base) and §3 gap 2 (baseline integrity).

**Relation to the baseline.** A policy file (`approvals.yml`, `APPROVAL_POLICY.md`, rulesets) is the *enforcement*; the baseline ladder is the *agreement* it should reflect. The skill writes the agreement and links the policy file as "Checked by". It never writes or edits the policy file (decisions.md: markdown only, no merge settings).

### 3.3 Evidence on agent PRs

| Study | Data | Finding relevant to the ladder |
|---|---|---|
| Li et al., AIDev (https://arxiv.org/abs/2507.15003; MSR'26 release https://arxiv.org/abs/2602.09185) | 456k agentic PRs (v1); 932k with a 33.6k curated subset (v2) | Agents are faster but their PRs "are accepted less frequently" than humans' [snippet] |
| Pinna et al. (https://arxiv.org/abs/2602.08915, v2 2026-05-07) | 7,156 PRs, 5 agents | Docs 82.1% accepted, features 66.1%; varies by agent and task type |
| Nakashima et al. (https://arxiv.org/abs/2602.04226, 2026-02-04) | 654 rejected agentic PRs | 7 rejection modes unique to agents, incl. distrust of AI code; 67.9% of rejections have no explicit feedback |
| Watanabe et al. (https://arxiv.org/abs/2509.14745, v3 2026-02-09) | 567 Claude Code PRs, 157 projects | 83.8% merged; 54.9% of those unchanged, 45.1% needed changes |
| Newman et al. (https://arxiv.org/abs/2611.18939, 2026-11-13) | 24 interviews, 2,590 survey | Reviewer burden up; AI review use didn't reduce difficulty keeping up |
| ImpossibleBench (Zhong, Raghunathan, Carlini, https://arxiv.org/abs/2510.20270, ICLR 2026) | Impossible tasks | Frontier models "cheat" by editing tests or special-casing at 39–76% [snippet, label mapping unclear]; read-only tests nearly eliminate it; LLM monitors catch 42–65% on SWE-bench-style tasks |
| Anthropic autonomy (2026-02-18) | Millions of interactions | 0.8% of actions appear irreversible; trust and auto-approve rise with experience |

Implications: (a) docs-only and lockfile changes are the defensible A0 classes; features aren't; (b) test edits combined with code edits are the riskiest pattern, so the ladder keys on "existing tests modified", not just "tests touched"; (c) the ladder protects reviewer capacity as much as correctness; (d) start low and raise rungs on fine-tune with evidence, as trust grows in Anthropic's data.

### 3.4 Risk-based review

Risk inputs that hosts already use: path (rulesets, Approvals `paths`), size (`pr/diff_lines`), author (`pr/authors`), an AI risk score (Cursor max-risk threshold; Approvals `repo/change_risk`), reviewer findings. The baseline contributes the **architecture-specific** inputs that no host can infer: which paths are protected boundaries, what counts as a structural delta, which change types the DoD covers, which files are the yardstick. These are the ladder facts in §5.

## 4. Labels and who applies them

| Source | Vocabulary | Note |
|---|---|---|
| mattpocock triage (1.3.1) | categories `bug`, `enhancement`; states `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`; exactly one state per item | Requested but not shipped: blocked, deferred, implemented. Repo maps role → label string in `docs/agents/triage-labels.md` |
| beads | `bd ready` = no open blockers; `--claim` | Readiness computed from dependency links, not a label |
| GitHub | Labels free-form; rulesets and auto-merge are the gate, labels are not | A label alone never merges anything |
| Jira | Labels or workflow statuses; conditions on transitions | Host choice; the skill names the mapping only |
| Proposed (research-sdlc) | `human:refine`, `human:review`, `automerge:eligible` | Refined below |

**Two axes, kept apart.** Intake labels (`ready-for-agent`, `human:refine`, `ready-for-human`) live on the ticket. Merge labels (`human:review`, `automerge:eligible`) live on the PR. `human:refine` is a sub-state of `needs-triage`, not a sixth mattpocock state, so the canonical machine stays intact; repos that want strict mattpocock use `needs-info` + a comment instead.

**Who may apply which label.** Rule: *anyone may lower autonomy; only a non-author may raise it.*

| Label | May apply | Never |
|---|---|---|
| `needs-triage`, `needs-info` | Anyone, automation | n/a |
| `human:refine` | Anyone, including the working agent (escalation) | n/a |
| `ready-for-agent` | Human, or triage after human confirmation | The agent that wrote the brief or split |
| `ready-for-human` | Anyone | n/a |
| `human:review` | Anyone, including the authoring agent and CI | Removed only by a human |
| `automerge:eligible` | A CI eligibility check reading the base-branch baseline, or a human non-author | The authoring agent; it's removed on every push that changes the diff (like GitHub "dismiss stale approvals") |

## 5. How DoD and the ladder connect to the baseline

**Facts that decide a rung** (all from the frozen baseline or the diff):

| Fact | Source in baseline | Effect |
|---|---|---|
| F1 Structural delta (none / placement row / AD-n / boundary) | PR line, verified by the fit reviewer (C-37) | none → A0/A1 candidate; placement → A1; AD-n or boundary → A2; rule change → A3 |
| F2 Fit verdict (fits / deviation / needs rule change) | Structural-fit checklist (C-35) | deviation → ≥A1 + `human:review`; rule change → A3 |
| F3 Protected boundary touched | Boundary table, `protected: true` | → ≥A2 |
| F4 Baseline or policy file touched (`docs/architecture/**`, `docs/adr/**`, review.md, AGENTS.md block, approvals/CODEOWNERS) | Baseline file list | → A3, always a non-empty delta |
| F5 Change type | DoD change-type rows | selects DoD rows; only docs-only, lockfile/patch dependency, test-additions may be A0 |
| F6 DoD rows have evidence | DoD page | missing → not eligible |
| F7 Existing tests modified, skipped or deleted | Diff | → ≥A1 + `human:review` |
| F8 New dependency | Diff of manifests | → A2 (research-sdlc gap 6) |
| F9 Regulated scope | Compliance boundary flag | overrides; may forbid A0 |

**Eligibility line** (the one checkable sentence the baseline writes): *A change is A0 when F1 = none, F2 = fits, F3–F4 = no, F5 ∈ A0 classes, F6 = complete, F7–F9 = no.*

**Owns vs points to**

| Baseline owns (non-inferable, checkable) | Points to (host or team owns) | Ignores |
|---|---|---|
| DoR lines R1–R8 that reference B-x and delta | Ticket template, triage doc, label mapping file | Ceremonies, estimates, velocity |
| DoD rows per boundary and per change type, each with evidence | Team DoD page, CI config, commands page | Pipeline internals |
| Ladder table, eligibility line, facts F1–F9 | Rulesets, branch protection, merge queue, `approvals.yml` / `APPROVAL_POLICY.md`, CODEOWNERS, Renovate config | Configuring any of them |
| Protected-boundary list and baseline-file list | Board, WIP settings | Board columns |
| Who-may-apply table for ladder labels | Label definitions in the host | Label colours, creation |
| Split heuristics "one boundary per story", "structural before behavioural" | SPIDR, Humanizing Work guide | Teaching splitting |
| Agent WIP number and shared-resource list | Board WIP limits | Enforcement |

## 6. Question per topic

One round per topic. Preset is option 1.

| Topic | Question (≤100 chars) | Preset | Alternatives |
|---|---|---|---|
| DoR | What must a ticket name before an agent may pick it up? | R1–R8 template as gate into `ready-for-agent` only | Link existing team DoR; minimal (boundary + AC only); none |
| Acceptance criteria | How are acceptance criteria written, and must each map to a named test? | One line per AC, each names its test/check; G/W/T when a precondition exists | Gherkin files; free text; none for docs/deps |
| DoD rows | Which DoD rows does this repo add per boundary and per change type? | Team DoD linked + D1–D5 + change-type rows + rows only for boundaries with traps | Single project DoD; per-boundary only; link only |
| DoD home | Where do DoD and DoR rows live? | `docs/architecture/workflow-agreements.md` (one page, ≤80 lines), boundary pages link their rows | Testing page; boundary frontmatter; existing workflow doc |
| Refinement and splitting | How are agent tasks refined and split? | `human:refine` loop; one boundary per story; structural slice first | Link team process; SPIDR only; none |
| Sizing and WIP | How big may one agent task be, and how many agent PRs may wait for review? | One boundary, one change type, one reviewable PR; ≤2 waiting per reviewer | Line threshold; no limit; board-owned |
| Ladder rungs | Which changes may merge without a human, and which always need one? | A0–A3 table, A0 limited to docs-only, lockfile/patch bumps, test additions | All A1 (no auto-merge) at start; A0 per named boundary; custom |
| Protected boundaries | Which boundaries are protected: always human review? | Money, auth, migrations, public API, baseline files, regulated scope (from inner research) | User list; none beyond baseline files |
| Labels | Which labels map intake and merge states, and who may set each? | mattpocock states + `human:refine`, `human:review`, `automerge:eligible`; who-may-apply table | Existing labels mapped; Jira statuses; no merge labels |
| Enforcement pointer | Where is the ladder enforced: rulesets, approvals policy, CODEOWNERS, none? | Link whatever exists as "Checked by"; else "unchecked" | n/a (the skill never configures) |

Greenfield or no history: preset for "Ladder rungs" becomes "all A1 until fine-tune shows N clean merges per class" (admission gate test 2 has no incidents yet; Anthropic's trust-grows data).

## 7. Templates

### DoR (≤15 lines)

```markdown
## Definition of Ready (gate into ready-for-agent; a guideline elsewhere)
- [ ] R1 Boundary named (B-x); new boundary → human:refine
- [ ] R2 Expected structural delta: none / placement row / AD-n; not none → human:refine
- [ ] R3 Change type: docs, bugfix, feature, refactor, migration, dependency
- [ ] R4 Each acceptance criterion names its test or check (bugfix: the repro)
- [ ] R5 One boundary, one change type, one reviewable PR; else split (structural slice first)
- [ ] R6 Protected boundaries touched listed (→ rung ≥ A2)
- [ ] R7 No open blocker, no needs-info
- [ ] R8 Out of scope named when a neighbour boundary is tempting
Applied by: a human, or triage after human confirmation. Never the agent that wrote the brief.
```

### DoD (≤20 lines)

```markdown
## Definition of Done (adds to team DoD: <link>)
| ID | Row | Evidence | Checked by |
|---|---|---|---|
| D1 | Builds, no new warnings | `<build cmd>` | CI `<check>` |
| D2 | Static checks within thresholds | `<lint/complexity cmd>` | CI `<check>` |
| D3 | New behaviour has a test that fails on old code | filtered test run | review Q |
| D4 | Structural delta stated; fit verdict "fits" or recorded deviation | PR line | fit reviewer |
| D5 | No existing test deleted, skipped or loosened | diff | fit reviewer |

| Change type | Extra rows | Max rung |
|---|---|---|
| docs-only | links resolve; no baseline file touched | A0 |
| dependency | lockfile/patch only; new package exists and is approved; majors: changelog read | A0 patch, A2 new |
| bugfix | repro test red before, green after | A1 |
| feature | each AC → named test; boundary page still true | A1 |
| refactor | behaviour unchanged: tests untouched and green; no public API change | A1 |
| migration | expand/contract (N/N-1); `<migration test cmd>` | A2 |
| B-x `<boundary>` | `<boundary-specific row>` | `<rung>` |
```

### Autonomy ladder

| Rung | Change class | Intake | Merge | Approver | Decided by |
|---|---|---|---|---|---|
| A0 auto-merge once green | docs-only outside baseline files; lockfile/patch bumps; new tests only | `ready-for-agent` | Auto-merge after required checks, label `automerge:eligible` | Non-author: human, or AI reviewer under a base-branch policy | F1 none, F2 fits, F3–F4 no, F5 A0 class, F6 complete, F7–F9 no |
| A1 agent + human review | bugfix, feature, refactor in one non-protected boundary; delta none or placement row | `ready-for-agent` | `human:review` | One human non-author | F1 ≤ placement, F3 no, F7 allowed with review |
| A2 human refines first | cross-boundary, new AD-n/DV-n, protected boundary, migration, new dependency | `human:refine` → A1 path | `human:review` + CODEOWNER/path reviewer | Boundary owner | F1 AD-n/boundary, F3 yes, F8 yes |
| A3 human only | baseline/policy files, rule change, security-critical, regulated scope where policy says | `ready-for-human` | Human | Human, ADR if rule changes | F2 needs rule change, F4 yes, F9 |

## 8. Risks and mitigations

New beyond research-sdlc §2 risks 1–6 (still valid):

| # | Risk | Mitigation |
|---|---|---|
| 7 | DoR turns into a stage gate; tickets pile up in `human:refine` | DoR gates only `ready-for-agent`; the rest of the team works as before (Cohn, Scrum.org) |
| 8 | Review capacity is the real bottleneck; ladder raises PR volume | Agent WIP ≤ N per reviewer; "one reviewable PR" sizing; A0 only for classes with high acceptance (docs, lockfile) |
| 9 | Two sources of truth: baseline ladder vs approvals policy file or rulesets | Baseline is the agreement; policy file is cited as "Checked by"; fine-tune lists mismatches as drift, never edits the policy |
| 10 | AI approver risk scores are opaque and overconfident (METR: model judges overrate stronger models) | Baseline facts F1–F9 are deterministic inputs; AI risk score only narrows, never widens, eligibility |
| 11 | Test gaming to reach green (ImpossibleBench) | F7 drops any change that edits existing tests out of A0; D5 row; tests read-only during implement where the harness allows |
| 12 | Eligibility label survives a later push | `automerge:eligible` removed on any push that changes the diff; mirrors GitHub "dismiss stale approvals" and Approvals reuse rules |
| 13 | Planning agent self-labels its tickets ready (mattpocock #518 fixed exactly this) | Who-may-apply table; `ready-for-agent` needs a human or confirmed triage |
| 14 | Vendor features move fast (Cursor page now redirects to a "Grok Build" doc) | Baseline names the mechanism and links; never copies vendor settings |
| 15 | Greenfield has no evidence for A0 | Start at A1; fine-tune proposes A0 per class after N clean merges, recorded as an ADR |
| 16 | Over-scoping: agile agreements bloat the baseline | One `workflow-agreements.md` page ≤80 lines; admission gate on each row; link team docs instead of restating |
| 17 | Protected-file gaps: Approvals protects `REVIEW.md` and policy files but not `docs/architecture/**` or `AGENTS.md` by default | Baseline lists its own files (F4) and says "Checked by: unchecked" until the team adds a path rule; the report names the gap |

## 9. Proposed map tickets

These replace research-sdlc's "Autonomy ladder and auto-merge eligibility" and "Definition of Done and Ready per boundary" (same titles, refined), keep its "Review verdict record and evidence harvest" unchanged, and add no new ticket. Refinement, splitting and WIP fold into the DoR/DoD ticket; labels fold into the ladder ticket.

### Definition of Done and Ready per boundary
`wayfinder:grilling`

## Question

What does the baseline own of DoR (gate into `ready-for-agent` only: boundary, delta, change type, AC → named check, one-boundary split, sizing to one reviewable PR) and of DoD (team DoD linked; D-n rows with Evidence and Checked by; per-change-type rows for docs, bugfix, feature, refactor, migration, dependency; per-boundary rows only where a trap exists), where do they live (`workflow-agreements.md` preset vs testing page vs boundary pages), what agent WIP number and shared-resource list it records, and when an existing team DoD/DoR means route instead of write?

Context: decisions.md agile and static-analysis bullets; research-agile.md §1, §2, §7 templates; research-sdlc.md §2; claims-ledger C-2, gate test 4; Scrum Guide 2020 (no DoR); Cohn stage-gate critique; Pinna et al. and Watanabe et al. acceptance by task type.
Blocked by: Core and conditional topics per project type; Testing and principles presets; File layout, frontmatter and stable IDs.

### Autonomy ladder and auto-merge eligibility
`wayfinder:grilling`

## Question

Which rungs does the preset ladder have (A0–A3), which baseline facts decide a change's rung (F1–F9: delta, fit verdict, protected boundary, baseline or policy file, change type, DoD evidence, existing tests modified, new dependency, regulated scope), what's the one-line eligibility rule, what labels map intake and merge states and who may apply each (anyone lowers autonomy, only a non-author raises it), what's the greenfield start rung, and how does the skill cite the host enforcement (rulesets, merge queue, CODEOWNERS, `approvals.yml`, `APPROVAL_POLICY.md`) as "Checked by" without writing it?

Context: decisions.md agile bullet; research-agile.md §3–§5, §7 ladder, §8 risks; research-sdlc.md §2 (corrected: a separate AI reviewer may approve under a base-branch policy); claims-ledger C-26, C-37; Claude Approvals policy reference; Copilot risks and mitigations; Dash0 L3.5; Anthropic measuring autonomy; ImpossibleBench.
Blocked by: Definition of Done and Ready per boundary; Structural-fit review contract; Baseline freeze and drift contract.

Additions to existing tickets (on top of research-sdlc §4):
- **Structural-fit review contract**: the verdict carries F1 (verified delta), F2 and F7; the reviewer is never the author and reads the baseline from base.
- **Baseline freeze and drift contract**: the baseline-file list (F4) is frozen, and fine-tune reports a mismatch between ladder and host policy as drift.
- **Rule escalation and retirement on fine-tune**: raising a change class to A0 is a fine-tune proposal backed by N clean merges from "Review verdict record and evidence harvest", recorded as an ADR; a rollback after an incident lowers it.
- **Question-round mechanics**: the ten topics in §6 batch into at most three rounds (DoR+AC, DoD+sizing, ladder+protected+labels); the enforcement pointer is repo-answered.
- Wiring is unchanged from research-sdlc §4.
