# Follower notes 3: reassessment after product clarification

Kept as received (2026-12-11); only the markdown headings and list markers lost in pasting were restored. Section names it cites ("Hurts solved", "Continuous needs a trigger", the map-first decision) refer to the committed versions of `decisions.md` and `HANDOVER.md`. See `lead-review.md` §3.

---

# Pruner — reassessment after product clarification

Scope: decisions.md remains binding; user clarified Pruner delivers tailored SDLC architecture AND both project-local skills.
Method: reassessment of second review and repository research; no new empirical runs or subagents.

## 1. Purpose and beneficiary
- Pruner is an SDLC architecture assembler: discover, propose, confirm, generate and continuously reconcile project agreements and their execution flows.
- Human first at setup (control); agent first during delivery (actionable guidance); reviewer closes the evidence loop. No universal beneficiary ranking.
- Disagree with both earlier reviews' narrow architecture-contract framing: documentation is one output, not the product. [decisions.md: purpose, skill split; README: What the skill is]
- Success is lower lifetime cost of correct change, including refinement, execution, review and operations. [research-cost §§3–6]

## 2. V1: retain breadth, reduce depth
- Keep discovery, boundaries, placement, invariants, deviations, project-specific engineering/testing/security, exact commands, DoR/DoD and A0–A3.
- Keep both tailored skills end-to-end: refine, plan, implement, check, review, verify, deliver; operational evidence where applicable.
- Keep setup and fine-tune of all three outputs; one coordinator, inline fallback, fresh reviewer where available.
- Defer advanced style kits, generic glossary packs, elaborate depth dials, fan-out optimization, divergence analytics and optional incident flows; retain binding scope.
- Do not require every researched topic in every project. [decisions.md; research-cost §§4–5; topic-groups §§2–4; research-flows §1]

## 3. Over-built / weak evidence
- Breadth of research is justified; independent configuration axes are the danger: depth, profiles, masks, ladder, boundary/change DoD and harness variants.
- Order them: project facts → confirmed agreements → change classification → flow execution → harness adaptation. Avoid duplicated policy. [research-agile §§3–5; research-noise §§3–4; research-flows §1.3]
- Human confirmation is not human authorship; routing savings, 2k budgets, phase splitting, fan-out and Pareto counts remain hypotheses. [research-web §3; research-orchestration §1; claims-ledger: Eval hooks]
- Churn misses cold critical paths; structural compliance does not establish maintainability or correctness. [research-cost §6; research-security §4]
- Earlier mode/round/split conflicts are settled; stale research must not override decisions.md. Do not reopen them.

## 4. Missing: assembly and reconciliation contract
- Specify how detected facts and confirmed agreements become baseline content AND executable instructions in both skills. One owner per rule; flows route rather than duplicate policy.
- Distinguish observed facts, inferred patterns, approved rules and unknowns. Never promote repeated bad code automatically. [research-inner §1; map: Not yet specified]
- Track approved baseline revision, managed content, deployed flow versions and fine-tune checkpoint in Git; preserve unmanaged customizations.
- Validate references, IDs, commands and phase applicability; identical inputs should yield semantically equivalent outputs and a no-op re-run.
- Handle stale branches, rule retirement, squash/rebase trailer loss and human changes without trailers. [decisions.md: Continuous needs a trigger; map: Baseline freeze and drift contract]

## 5. Frozen baseline + structural fit
- Keep it as the shared contract of the SDLC, not the whole product. Freeze per change against an approved revision; proposed rule changes need separate approval.
- Mechanical failures block; judgment findings require ID + file evidence. Behaviour, security and maintainability need separate evidence. [decisions.md: Hurts solved; research-quality-gates §§4–6]
- Biggest risk is policy/execution divergence: baseline says one thing, generated skills do another, or agents ignore both.
- Fine-tune reconciles baseline and both skills together; prefer removal/narrowing to accumulation. [research-noise §3; research-cost §5]

## 6. Skills and orchestration
- Binding split: Pruner assembles and deploys tailored deliver/unticketed; they execute the project SDLC. They are first-class outputs, not optional consumers.
- Share semantics and references; differ in intake, tracker interaction and delivery obligations, not architecture or quality policy.
- One coordinator owns writes/questions; durable Git/Markdown state records task, base, phase, evidence, decisions, delta and resume point.
- Harness adapters change mechanisms, never policy. Inline fallback preserves gates; test invocation, isolation, resume and tool switching across all target harnesses.
- [decisions.md: Skill split; research-flows §§2–5; research-orchestration §§3–8; research-harness-grok-antigravity §§4–6]

## 7. Wayfinder map
- Respect user's map-first decision. Keep research references, but group tickets around coherent deliverables and explicit interfaces, not a giant final packaging dependency.
- First specify assembly contract + discovery brief; then a minimal end-to-end setup/deliver/unticketed/fine-tune acceptance scenario.
- Merge layout/ownership/adoption/IDs; routing/loaders/profiles/budgets; review/verdict/check placement; fine-tune/drift/retirement/pruning.
- Split flow semantics from harness adapters and orchestration optimization. Make both generated skills and synchronization explicit acceptance outputs.
- Evaluate on contrasting projects, ticketed/ad-hoc tasks, structural and routine changes, a no-op re-run and a tool-switch resume. [map: dependencies, Not yet specified; claims-ledger: Eval hooks]

## 8. Questions before proceeding
1. How much may generated skills be customized manually, and who owns conflicts on fine-tune?
2. Should project-specific flow tailoring change phase order, or only applicability, checks and approvals?
3. Which contrasting projects and tasks are the first acceptance fixtures?
4. What is the minimum acceptable cross-harness capability, and what is experimental?
5. Who approves baseline/flow changes; must fine-tune detect uninstrumented commits?
6. What measurable correctness/rework/cost improvement justifies setup and maintenance?

No map edits, claim renumbering, commits or pushes. This supersedes my second review's product framing, not binding decisions.
