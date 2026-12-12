# Round 1: Person A

Received 2026-12-11, kept as received (two messages). Input to round 1, not binding. Person A read `decisions.md` on GitHub; `answers/questions.md` wasn't available to them, so they worked from the 12 questions as posted.

## Opening message

I agree with the overall direction, particularly the distinction between architectural governance, mechanical enforcement, and agent autonomy.

Before freezing the decisions, I want to challenge three potential weaknesses:

1. Blocking authority: A citation should establish which rule applies, but not automatically prove that a finding is correct. Otherwise, a reviewer can manufacture a blocker simply by citing `review#n`.
2. CI-only checks: I agree with the exception, provided the check is reproducible and its results are inspectable. An exit code alone is insufficient if the check is unreliable.
3. `.pruner.yml`: Committed state is useful, but "never loaded by agents" needs a precise definition. The pruner skill itself must be able to read and update that state without treating its contents as instructions.

I also support the A2 `/unticketed` experiment, particularly because you've attached a measurable rollback condition.

One distinction I want to preserve throughout: pruner establishes and evolves the architectural contract; `/deliver` and `/unticketed` enforce it during actual work. We should avoid turning pruner into a heavyweight process engine.

Question 1, preliminary position: yes to all three, with one qualification: `review#n` should identify the finding, while `AD-n`, `P-n`, `D-n`, `R-n`, or another applicable frozen rule establishes the authority to block. That keeps findings traceable without allowing a review document to create new architectural law.

## Assessment of all 12

Treats `decisions.md` as binding and the picks as proposed amendments. Agrees with all 12 in principle; distinguishes governance rules, evidence, enforcement mechanisms and experimental hypotheses.

### 1. Blocking review citations: accept with clarification

Add `review#n`, `D-n`, `R-n`; no `O-n`. Authority per citation:

| Citation | Authority |
|---|---|
| `AD-n`, `B-x`, `P-n` | Architectural and engineering rules |
| `D-n` | Completion requirements |
| `R-n` | Readiness requirements |
| `DV-n` | Authorized, scoped deviations |
| `review#n` | Traceable review finding |

A `review#n` can carry forward an unresolved blocker but cannot establish a new rule. Every blocking judgment finding needs an applicable frozen rule, concrete evidence and an explanation of the violation. R-n blocks entering implementation; D-n blocks delivery; neither blocks every phase.

Freeze: review findings inherit blocking authority; they do not create it.

### 2. CI-only blocking checks: accept

Parity stays the default; universal parity would exclude CodeQL, history secret scans, deployment verification, integration checks on protected infrastructure. A CI-only blocking check records: why local runs aren't possible, the CI job and failure condition, where its evidence can be inspected, which delivery gate it blocks. Agents distinguish `passed`, `failed`, `pending`, `not run`; local success never implies CI success.

Freeze: parity is the default; explicitly registered CI-only mechanical checks may block delivery.

### 3. Security exception to natural grain: accept with safeguards

| Finding | Treatment |
|---|---|
| Exposed credentials | Revoke or rotate first |
| Confirmed exploitable vulnerability | Restricted remediation ticket |
| Existing insecure design | Time-bound security deviation where temporarily accepted |
| Security improvement opportunity | Normal incremental improvement |

Security deviations need an owner, an explicit end date and documented risk acceptance; no "until next touch". Exploit details stay out of the broadly readable baseline (a non-sensitive reference may stay). Pruner doesn't silently remediate during discovery.

Freeze: natural grain never constitutes implicit security risk acceptance.

### 4. `.pruner.yml` as persistent state: accept with clarification

Three layers: `.pruner.yml` (configuration, confirmed answers, schema version, reconciliation state; read and reconciled by pruner) · Markdown baseline (the contract) · `/deliver` and `/unticketed` (operationalize it). "Never loaded by agents" becomes "never loaded as routine delivery context". Pruner reads it; it holds structured state, not prompts, hidden rules, secrets or sensitive findings. When state and baseline disagree, pruner reconciles explicitly, never silently overwrites the contract.

Freeze: YAML is the control state; Markdown is the authoritative contract.

### 5. Continuing unticketed A2 work: accept as experiment

A0–A1 continue · A2 conditional (explicit choice, plan gate, PR, structural review, owner approval at merge) · A3 hard stop, route to ticketed flow. The PR is the work record: rationale, scope, plan, acceptance criteria, structural delta. Rollback criterion: reverts alone are insufficient at small samples; compare ticketed vs unticketed A2 on revert rate, corrective follow-ups, review rework and architectural violations, adjusted for comparable complexity.

Freeze: ticketless does not mean uncontrolled; A2 keeps its requirements whatever the intake channel.

### 6. Grok Build and Antigravity: accept

Six harnesses, one contract: core flow (harness-independent semantics) · harness adapter (questions, subagents, hooks, worktrees) · plain-markdown fallback · compatibility eval. Distinguish intended compatibility, verified compatibility, benchmarked effectiveness; advertise "verified" only after the compatibility tests pass.

Freeze: harnesses adapt the execution mechanism, never the governance semantics.

### 7. Hard release gates vs effect-size gates: accept with refinements

| Metric | Threshold | Consequence |
|---|---|---|
| Documentation context | ≤2,000 tokens per window | Block release |
| Out-of-phase loading | ≤1 page | Block release |
| Quality regression | No unacceptable regression | Block release |
| Security regression | No unacceptable regression | Block release |
| Blocking verdict precision | ≥0.8 | Block release |
| Token, runtime, exploration savings | Measured effect | Update claim |

Refinements: (1) context window = pruner-controlled docs loaded per phase, always-loaded baseline included, not the whole conversation; (2) quality regression against an explicit rubric and comparator; confirmed critical security regressions always block; (3) measure recall next to precision and track missed critical violations (one correct blocker and nine misses is 100% precision).

Freeze: release gates protect correctness and governance; effect-size gates govern what can be claimed about efficiency.

### 8. Frontmatter exemptions: accept

ADRs keep MADR metadata, found by citation, ADR index or routing; `.pruner.yml` is state, not a page.

Freeze: pruner frontmatter applies to routable baseline docs, not every artifact in the doc home.

### 9. Multi-team without CODEOWNERS: accept

Multi-team when confirmed by CODEOWNERS, catalog or the user; no evidence → ask or leave unresolved. Multi-team doesn't mean ownership is known: unknown owners stay explicitly unknown.

Freeze: human-confirmed organizational facts are valid without repo metadata.

### 10. Eval fixtures: accept

Repo A snapshot (brownfield realism) · Orders API (controlled ground truth, deliberate violations) · small library or CLI in another language (portability and proportionality: pruner must show when not to add architecture). Pin fixture revisions; sanitize Repo A before external model providers; keep a holdout set never used for tuning.

Freeze: evaluate realism, correctness and proportionality independently.

### 11. Labelling the 30 diffs: accept with one correction

Don't drop disagreements (it removes the hardest cases and inflates precision). Three labels: agreed violation (scored), agreed non-violation (scored), disputed (reported separately or adjudicated). Record rule, evidence and rationale per label; the blind agent never sees the human verdict first. 30 diffs suit a first experiment, not strong statistical claims.

Freeze: disagreement is evidence about the contract's quality, not noise.

### 12. Cost eval harnesses: accept

Flow compatibility on all six; cost and effectiveness on Codex and Claude Agent SDK; structural review on labelled fixtures; release regression on a fixed configuration. ~216 runs per release, subject to actual cost. Record model versions, reasoning settings, tool availability, fixture revisions, cache behaviour, baseline versions; paired comparisons where possible.

Freeze: compatibility is broad; effectiveness claims are limited to the environments measured.

## Verdict and principle

Accept 1–6, 8–10, 12 (with the clarifications above); refine 7 (measurement, recall) and 11 (keep disagreements). Q7 and Q11 deserve the most attention before freezing.

Principle: governance should be strict about outcomes, lightweight about process, proportional to risk, and continuously validated by evidence. The baseline governs changes, changes produce evidence, evidence informs the next fine-tune.
