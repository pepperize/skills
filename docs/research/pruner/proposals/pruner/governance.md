# Proposal: Continuous Architecture Governance

Source: external proposal, received 2026-12-11. Kept as received. It refines the [`pruner` hand-off spec](part-1.md) and its [`fit`](fit.md) and [`challenge`](challenge.md) notes. Its fit against the research (§9) is in [`governance-fit.md`](governance-fit.md).

**Status:** Proposed  
**Scope:** Product vision, strategic direction and capability refinement  
**Applies to:** `pruner`, `deliver`, `unticketed`

## 1. Product vision

**Pruner is a continuous architecture governance system for human-agent software engineering.**

It establishes, operationalizes, evaluates and continuously improves a project's software development lifecycle architecture.

Its purpose is to reduce the total cost of change throughout the software lifecycle while preserving:

- Architectural integrity.
- Delivery quality.
- Efficient collaboration between humans and agents.

These are non-negotiable constraints, not competing optimization targets.

Pruner is not merely an architecture documentation generator, an SDLC setup assistant, a coding methodology or an agent orchestration framework. It connects architecture, development execution, evaluation and evolution into a continuous governance loop.

## 2. Governance model

The system consists of four interconnected capabilities:

| Capability | Responsibility |
|---|---|
| Architecture | Establish what is expected, permitted and protected. |
| Execution | Operationalize the architecture during development. |
| Evaluation | Determine whether changes fit and whether the system works. |
| Evolution | Improve the architecture and development flows based on evidence. |

```mermaid
flowchart LR
    A[Architecture] --> B[Execution]
    B --> C[Evaluation]
    C --> D[Evolution]
    D --> A
```

Architecture is the shared contract. Execution applies the contract. Evaluation produces evidence. Evolution closes the feedback loop.

Governance is continuous, lightweight, distributed and integrated into routine development rather than imposed as a separate bureaucratic process.

## 3. Skill responsibilities

The existing three-skill architecture remains unchanged.

### Pruner — governs the development system

- Discovers the project's natural architectural grain.
- Establishes a human-confirmed, project-specific SDLC baseline.
- Tailors and deploys `deliver` and `unticketed`.
- Evaluates architectural drift, recurring friction and outdated agreements.
- Proposes incremental improvements.
- Maintains alignment between the baseline and both flow skills.

### Deliver — executes ticket-driven development

- Routes work through the appropriate project-specific flow.
- Applies relevant architecture rules and working agreements.
- Produces implementation and verification evidence.
- Enables distributed structural-fit review.
- Reports structural changes and meaningful development friction.

### Unticketed — executes ad-hoc development

- Applies the same architectural contract without requiring a ticket.
- Selects a proportionate flow for the requested change.
- Preserves the same quality and structural-fit expectations.
- Contributes evidence to the same continuous improvement loop.

Pruner operates **on** the development system. Deliver and Unticketed operate **within** it.

## 4. Proposed capability refinements

### 4.1 Architecture fitness evaluations

**Priority: P0**

Evaluate whether Pruner's outputs improve actual software development outcomes.

Compare equivalent development tasks performed with and without the generated baseline and tailored skills.

Candidate evaluation dimensions:

- Functional correctness.
- Architectural integrity.
- Context consumption and exploration effort.
- Execution time and computational cost.
- Unnecessary modifications.
- Review findings and rework cycles.
- Required human interventions.
- Structural-fit review precision.

Evaluation must distinguish between improvements in speed, cost and correctness. Reduced token consumption alone is not evidence of improved engineering.

Initially, these evaluations belong to the development and validation of Pruner itself. They must not impose additional infrastructure on downstream projects.

### 4.2 Change impact routing

**Priority: P0**

Extend architectural placement and boundary guidance into proportionate change impact guidance.

For a given change, the baseline should help humans and agents determine:

- Where the change belongs.
- Which adjacent boundaries may be affected.
- Which contracts and invariants must remain stable.
- Which tests and verification steps are relevant.
- Which unrelated areas should remain untouched.

Reuse existing boundary pages, placement tables, dependency rules and testing matrices.

Do not introduce a separate impact documentation system or require a complete dependency graph.

The objective is localized reasoning, reduced context discovery, safer changes and fewer unintended modifications.

### 4.3 Agent-friendly engineering principles

**Priority: P0**

Evaluate established software engineering principles through the additional perspective of human-agent collaboration.

Relevant characteristics include:

| Characteristic | Expected benefit |
|---|---|
| High cohesion | Reduced context discovery. |
| Explicit contracts | Fewer incorrect assumptions. |
| Predictable placement | Faster navigation and implementation. |
| Local reasoning | Smaller relevant context. |
| Behaviour-focused tests | Reliable autonomous verification. |
| Consistent naming | Improved discoverability. |
| Justified abstractions | Reduced unnecessary indirection. |
| Explicit side effects | Safer modifications. |
| Clear responsibilities | More reliable delegation and review. |

These characteristics do not constitute a new architecture style.

They provide an additional perspective for evaluating existing styles, patterns and engineering decisions against the total cost of change.

Avoid optimizing software exclusively for agents at the expense of human maintainability or domain correctness.

### 4.4 Friction-driven architectural evolution

**Priority: P1**

Architectural compliance does not necessarily imply architectural effectiveness.

A change may satisfy every documented rule while still being unnecessarily expensive to understand, implement, verify or review.

Pruner should consider recurring development friction as evidence for architectural improvement.

Examples:

- Repeated discovery of the same context.
- Ambiguous ownership or placement.
- Excessive indirection.
- Unnecessarily broad change propagation.
- Expensive or unreliable verification.
- Repeated reviewer corrections.
- Frequent clarification of the same architectural rule.
- Recurring human interventions for otherwise routine work.

Integrate meaningful observations into existing handoffs, structural-delta reporting and post-mortem feedback.

Fine-tuning should identify recurring patterns and propose small, reversible improvements.

An isolated difficulty is not sufficient justification for an architectural change. Observations should be evidence, not automatically generated obligations.

Do not introduce mandatory telemetry, separate friction registers or additional reporting ceremonies.

### 4.5 Architecture rule admission and removal

**Priority: P1**

Every architectural rule carries a context, maintenance and enforcement cost.

Pruner must be as capable of removing rules as it is of introducing them.

A rule is a candidate for admission when it:

- Protects an important invariant.
- Prevents recurring mistakes.
- Reduces meaningful decision ambiguity.
- Communicates non-obvious project knowledge.
- Makes implementation or review more reliable.
- Reduces the expected total cost of change.

A rule is a candidate for removal or revision when it:

- Duplicates another authoritative source.
- No longer reflects a relevant constraint.
- Is already adequately enforced by existing tooling.
- Produces recurring unjustified review findings.
- Introduces disproportionate development friction.
- Costs more to maintain and apply than it saves.

The absence of recent violations is not sufficient reason to remove a protective rule.

A deviation from a rule is not automatically evidence that the rule is wrong.

Changes to the baseline remain human-confirmed and subject to existing governance agreements.

### 4.6 Cross-harness continuity

**Priority: P1**

Harness independence must extend beyond the ability to execute the same skill in different environments.

A development task should be transferable between agents and harnesses without losing its architectural context, decisions, progress or verification evidence.

For example:

```mermaid
flowchart LR
    A[Claude Code: Research] --> B[Codex: Implementation]
    B --> C[OpenCode: Review]
    A --- D[Shared project state]
    B --- D
    C --- D
```

The project owns the workflow state, not the agent harness.

Continuity should rely on existing project-owned artifacts:

- Git history and working changes.
- The architecture baseline.
- Accepted decisions.
- Task status and handoffs.
- Verification evidence.

Evaluate cross-harness handovers during unfinished tasks, not merely independent executions of completed tasks.

Do not introduce a proprietary state format or orchestration runtime.

## 5. Governance principles

### Distributed, not centralized

Any human or agent should be able to evaluate structural fit using the same baseline without reconstructing the architecture independently.

### Evidence-driven, not speculative

Architectural improvements should respond to demonstrated needs, meaningful risks or recurring friction.

### Proportionate, not bureaucratic

The governance effort must remain proportionate to the significance and risk of a change.

Routine development should remain fast.

### Continuous, not disruptive

Architecture evolves through small, reversible changes that respect the project's existing structure and direction.

### Project-owned, not harness-owned

Architecture, agreements, decisions and relevant development state belong to the project.

### Minimal, not comprehensive

The baseline contains what materially guides development and review. It does not attempt to document everything that can be documented.

### Human-confirmed, not agent-imposed

Agents discover, propose, execute and evaluate within agreed boundaries. Architectural governance remains accountable to the humans responsible for the project.

## 6. Continuous improvement loop

```mermaid
flowchart TD
    A[Project baseline] --> B[Deliver / Unticketed]
    B --> C[Implementation and verification]
    C --> D[Structural-fit review]
    D --> E[Delivery and handoff]
    E --> F{Meaningful evidence?}
    F -->|No| A
    F -->|Structural delta or recurring friction| G[Pruner fine-tune]
    G --> H[Proposed improvements]
    H --> I[Human confirmation]
    I --> J[Update baseline and re-tailor skills]
    J --> A
```

The baseline and tailored skills form one coordinated system.

A baseline change affecting either flow skill is incomplete until the affected skill has been re-tailored.

Feedback should improve the development system rather than accumulate documentation about it.

## 7. Strategic differentiation

| Approach | Primary focus |
|---|---|
| Architecture skills | How software should be structured. |
| Spec-driven development | How requirements become implementation. |
| Agent orchestration | How agents coordinate and execute tasks. |
| Quality gates | Whether changes satisfy defined checks. |
| Architecture governance | How architecture is maintained and protected. |
| Pruner | How all of these cooperate and evolve within a project-specific human-agent SDLC. |

Pruner's differentiation is not the invention of new software engineering practices.

It is the integration of established practices into a coherent, tailored and continuously improving development system.

## 8. Scope protection

This proposal does not introduce:

- Additional mandatory skills.
- A custom orchestration runtime.
- A proprietary configuration or state format.
- Mandatory architecture enforcement tooling.
- Vector databases or external knowledge infrastructure.
- Mandatory development telemetry.
- Additional governance ceremonies.
- A new architecture methodology.

All proposed capabilities should fit within the existing three-skill architecture, Markdown-first outputs, Git-first workflows and established project agreements.

The priorities indicate strategic importance, not an instruction to expand the first release indiscriminately.

## 9. Integration with existing research

This proposal is a synthesis and strategic refinement, not a replacement for existing research or binding decisions.

Before adopting individual capabilities:

1. Map them against the existing research, topic groups, claims ledger and draft map.
2. Identify existing coverage and genuine gaps.
3. Consolidate overlapping concepts instead of creating parallel topics.
4. Distinguish established evidence from hypotheses requiring evaluation.
5. Present any necessary changes to binding decisions for human confirmation.

Existing binding decisions take precedence until explicitly revised.

## 10. Success criterion

Pruner succeeds when a project becomes progressively less expensive to understand, change, verify, review and maintain, without sacrificing architectural integrity, delivery quality or effective human-agent collaboration.

The measure of success is not the completeness of its documentation, the sophistication of its orchestration or the number of rules it establishes.

It is the sustained reduction of the total cost of change.

**Architecture is the contract. Execution applies it. Evaluation provides evidence. Evolution keeps it relevant.**

That is continuous architecture governance for human-agent software engineering.
