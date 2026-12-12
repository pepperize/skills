# One rule list or P-n beside AD-n
Status: proposed answer, not decided.

## Answer

Two namespaces. The prefix is the strength, so there's no strength field. Behaviour specs get no new namespace: they stay plain bullets unless they are invariants, and then they are AD-n.

**What each ID means**

| Prefix | Meaning | Lives in | Columns | How a finding ends |
|---|---|---|---|---|
| AD-n | Invariant. Breaking it is wrong unless the architecture changes | `rules.md` (global, ≤10), boundary pages (local), topic briefs (core specs) | `ID \| Binds \| Rule \| Prevents \| Checked by` (T6) | Fix the code, or a human accepts a DV-n (owner, end date), or an ADR changes the rule |
| P-n | Default. Right in most cases; may be waived with a reason | `principles.md`, or the routed standards doc | `ID \| Do \| Don't \| Why` (≤20 + ≤10 words, §3.4) | Fix the code, or a waiver line with a reason |
| DV-n | Dated deviation from an AD-n only | `rules.md#deviations` / `debt.md` | T23 shape | Removed when fixed; flagged past its end date |
| (none) | Behaviour spec checked by a named test | topic brief `## Core specs`, boundary page | `- WHEN … THEN …. Checked by: <test>` | The failing test is the gate |

**Classification rule** (the skill applies it to every candidate rule at setup and fine-tune):

1. If the line can't change without an ADR, and a reviewer should block whatever reason is given, it is an **AD-n**. Prefer `Checked by: <command/test>`, else `review`.
2. If it can be right in some case given a reason (taste, a pattern choice, "extract on the third copy"), it is a **P-n**.
3. If it is a behaviour fact that a named test checks, it is a **plain bullet** with `Checked by: <test>` and no ID. The test name is the citation, and a red test blocks as a gate (CC-4).
4. If it is a behaviour fact with no test that reviewers must block on, it is an **AD-n** with `Checked by: review`, as AD-13 is in the noise §2 example. The skill proposes adding a test, which would demote it to a bullet.
5. Anything else is a Trap line or isn't written (admission gate 2 and 4).

**Rules for the IDs**

- One counter per prefix per repo, shared across pages. AD-12 in a topic brief is in the same series as AD-1 in `rules.md`. A number is never reused.
- A change of strength is a rule change. Promoting a P-n gives it a new AD-n whose Rule ends "(was P-6)", and the P row is deleted. Demoting works the same way in reverse. Both IDs go into `Structural-delta:`, and an ADR is needed only when a boundary moves (decisions.md "ADR before code").
- DV-n records only standing gaps against AD-n. A standing exception to a P-n goes on the boundary page as a `Differs from defaults: P-6 not here (reason)` line (testing-principles §7) or as a narrower P-n scope. It never becomes a DV-n.
- No MUST/NEVER in caps in either list (§3.4 rule 5). The prefix carries the strength.

**What the review verdict does with each ID** (input to "Structural-fit review contract")

| Finding cites | Blocks? | Author's way out |
|---|---|---|
| AD-n + file evidence | yes | fix · DV-n accepted by a human · ADR + rule change |
| P-n + file evidence, no waiver | yes | fix · waiver line |
| P-n with a waiver line | no; the reviewer may comment on the reason but can't block | none |
| Plain behaviour bullet | only through its test (gate) or a reproducible bug | fix |
| Taste with no ID | no (CC-4) | none |

**Waiver line.** A commit trailer `Waives: P-6 (reason ≤10 words)`, next to `Structural-delta:`. Fine-tune finds waivers with `git log` the way it finds non-`none` deltas, so there's no queue file and no PR API. Fine-tune rules:
- A P-n waived ≥3 times since the last run is proposed for narrowing or dropping (C-9 over-application).
- A P-n never cited is offered for deletion (admission gate 2).
- An unchecked P-n broken without a waiver ≥3 times is proposed for promotion to AD-n (C-44 ladder).

## Why

- **The prefix is read where it matters.** A finding, a trailer and a verdict that say "P-6" tell the author and the reviewer agent that the rule is waivable without loading the table. With one list plus a strength field, every citation needs a lookup, and agents misjudge strength when they skip it. This lowers review cost (rounds, tokens) and keeps the blocking rule (decisions.md §Checks, CC-4) exact.
- **Loading profiles already split them.** Implement loads "principles rows the plan names". Review loads AD-n rows routed by `applies_to` (research-noise §3 profile table). Pages split the same way (research-testing-principles §6: `principles.md` vs `rules.md`). One list would merge pages that are loaded at different phases, or force a filter on every read.
- **P-n can be cut on its own.** review-notes §2 and review-notes-2 cut generic P-n for v1 ("overrides only, e.g. no strategy classes"). With its own namespace, an empty P-n set costs nothing and leaves AD-n untouched.
- **External precedent for "default with a reason".** RFC 2119 SHOULD means "there may exist valid reasons in particular circumstances to ignore a particular item", and MUST is reserved for what is "actually required" (https://www.rfc-editor.org/rfc/rfc2119 §3, §6). That matches P-n and AD-n. ESLint's `-- reason` on disable comments (https://eslint.org/docs/latest/use/configure/rules) is the model for the waiver line. ESLint keeps severity in config because one shared rule ID serves many projects with different severities. pruner's rules are project-authored and have one severity each, so that reason for a strength field doesn't apply here.
- **No shouting.** Anthropic says current models overtrigger on "CRITICAL: You MUST" and advises normal phrasing with the reason given (https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices). The prefix carries the strength, so the rule text stays plain.
- **Behaviour bullets need no ID.** The admission gate needs a checkable line (gate 4), and a test name is a check. CC-4 already lets a failing gate or a reproducible bug block. An ID adds value only where review is the only check, and that is an invariant (AD-n). This keeps the noise §2 example as it is and keeps the count of namespaces where decisions.md §Name froze it (B-x, AD-n, DV-n, P-n).
- **Charter.** It serves the baseline and the feedback loop. It lowers cost during review (no lookup, no taste blocks) and after (fine-tune reads waivers from `git log`). It keeps integrity, because AD-n still block, and collaboration, because waivers are recorded, not argued. It holds across languages and harnesses because it is plain markdown plus a git trailer.

## Open conflicts settled

- **testing-principles §7 (separate namespaces) vs research-noise §2 (no new namespace).** They don't clash. §7 is about principles and §2 is about behaviour specs. Pick: separate P-n, and no S-n for specs.
- **testing-principles §6 ("P-n deviations are DV entries") vs §7 ("waive with a reason").** Pick: one-off breaks get a waiver trailer, and standing exceptions get a "Differs from defaults" line. DV-n stays AD-n only, so the measure "DV-n past their end date" (README) counts only architecture debt.
- **research-cost §10 (P-n findings block) vs "reviewer may waive".** Pick: a P-n finding blocks until the author adds a waiver line. The reviewer can't waive it alone, and once the line is there the finding no longer blocks.
- **C-4 field set (Statement / Rationale / Implications / Checked by) vs T6 columns.** Pick T6: `Binds | Rule | Prevents | Checked by`. "Prevents" is the rationale, and Implications are dropped (budget ≤15 lines).

## Assumed from blockers

None (Blocked by: none). Tickets that depend on this one take the table, the classification rule and the waiver trailer as input.

## Disagrees with decisions.md

None. One refinement for decisions.md §Checks: a P-n judgment finding with an ID and evidence blocks only until a waiver line exists.

## Needs the user

1. Should the waiver be a commit trailer `Waives: P-n (reason)` or a PR body line? Pick: **trailer**, because fine-tune already reads trailers from `git log` and a PR line needs the host API.
2. When the standards doc is routed (e.g. Repo A's coding-standards), should the skill add P-n IDs to it? Pick: **propose IDs as option 1**, with "cite `doc#anchor` instead" as option 2. Findings then cite the anchor, and blocking and waivers work the same.
3. Is the threshold of ≥3 waivers or ≥3 unwaived breaks per fine-tune window right for narrowing or promotion? Pick: **3**, to be retuned after the first eval round.

## Falsifier

- **Merge the namespaces** if reviewer agents on labelled diffs block P-n and AD-n at the same rate, or treat waived P-n as blocking (measure: structural-fit verdict precision).
- **Drop the P-n list** if P-n rows are mostly waived or never cited (measure: `Waives:` counts and citations per fine-tune; C-9 and C-21 falsifiers).
- **Give specs IDs** if post-merge bugs trace to plain behaviour bullets whose findings were marked non-blocking (measure: escaped defects in post-mortems; CC-4 falsifier).
- **Switch to a strength field** if strength changes (promotions plus demotions) exceed about 1 per fine-tune (measure: fine-tune drift table).
