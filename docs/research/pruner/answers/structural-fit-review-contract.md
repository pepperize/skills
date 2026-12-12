# Structural-fit review contract
Status: proposed answer, not decided.

## Answer

**Home.** The checklist goes in `docs/architecture/review.md`. It's a baseline file, so reviewers read it from the base branch (F4). It holds the vertical-flow recipe (owned by "Reviewer fan-out and vertical-flow recipe"), then `## Checks` (≤8 numbered lines) and `## Verdict` (template, ≤10 lines), ≤40 lines in all. Checks are cited as `review#n`, which adds no new ID namespace (same form as the "Checked by: review#n" rows in Command contract and quality gates). Every check is labelled `judgment`. Mechanical checks stay in `quality-gates.md`. The reviewer runs the review-lane command and cites the failing ones by task name.

**The 8 checks** (the preset text. Setup rewrites the Cites column with the project's own IDs):

| # | Check | Flag | Safe (counterexample) | Cites | Outcome |
|---|---|---|---|---|---|
| 1 | Placement and ownership | New code sits outside its placement row, or in a boundary whose `Does NOT own` names it | Code moved to the row the table names | placement row, `B-x Owns/Does NOT own` | block, or `rule change` if the row itself must move |
| 2 | Rules hold | A diff path matched by `applies_to` breaks an AD-n (dependency direction, invariants and the security lines SEC-10 folds in), or breaks a P-n with no `Waives:` trailer, or adds a new instance of a DV-n pattern outside the DV's listed paths | P-n broken with a `Waives: P-n (reason)` trailer. Code inside a DV-n's paths shrinks the gap | AD-n, P-n, DV-n | AD-n / P-n: block. Waived P-n: note |
| 3 | Docs still match | A baseline or routed doc line names a path, symbol or command that the diff removes or renames | A doc line that only describes intent | the page line (`file:line`) | block when grep confirms the dead name; otherwise note |
| 4 | Tests not weakened | An existing test is deleted, skipped or has an assertion loosened, and the PR's stated behaviour change doesn't explain it | Test deleted along with the code it tested. Test moved or renamed. Assertion changed to match a stated `feat`/`fix` | DoD row, F7 | block if unexplained. Explained: rung ≥A1 |
| 5 | Change type honest | A `refactor:`/tidy PR (a) changes or removes an existing assertion, expected value, snapshot or golden file, or (b) changes a public contract (API or message schema, migration, error code, config default, CLI flag), or (c) adds tests that aren't characterization tests | Extract method, rename symbol and test name, file move | DoD refactor row, `terms.md#refactoring` | block. Way out: split into a tidy PR and a behaviour PR, or relabel `fix`/`feat` |
| 6 | Gates not loosened | Suppression added, ratchet file grown, threshold loosened, gating job removed, or CI command now differs from the local task | Ratchet shrinks. A suppression with a reason that the `Structural-delta:` trailer names | gate task name, `Ratchet:` line | not in the delta: block. In the delta: rung ≥A2 |
| 7 | New dependency | A manifest or lockfile adds a direct package | Version bump of an existing package. Package listed in the delta and found in its registry | F8, DoD dependency row | not in the delta, or not in its registry: block. Otherwise rung A2 |
| 8 | Boundary contract (conditional) | Deployed boundary touched with no evidence block, no watch named for an SLO-critical boundary, or the rollback path broken (e.g. a contracting migration with no expand step). Cross-team boundary touched and its interaction line broken | Deployed boundary touched with the evidence block filled. Cross-team change through the recorded interface | O-rows, boundary `Rollback:`, interaction line | missing evidence or rollback broken: block. Owner team not requested: rung ≥A2, not a block |

Check 8 is written only when the ops tier is `deployed` or the ownership tier is multi-team. Otherwise the list has 7 checks. Opt-ins stay outside the 8: C-38 "obey every rule literally" (note only, cross-boundary diffs) and C-37 pre-coding fit contract (plan phase, not review).

**Blocking rule** (CC-4, decisions.md §Checks):

1. A finding blocks only if it cites (an AD-n, a P-n without a waiver, a `review#n` whose Outcome says block, a gate task name, a DoD row, or a reproduced bug: command + output) **and** gives `file:line` evidence.
2. Everything else is a note. Notes never start a review → implement round; they become a PR comment or a follow-up task.
3. **A stated delta turns a block into a rung.** Checks 6 and 7, and an explained check 4, block only when the author didn't declare the change. Declared, they raise the rung for a human to decide.
4. The verdict is stated outright. The reviewer doesn't ask "is this OK?".

**Verdict** (template in `review.md`, one per review; the fields are what "Review verdict record" persists):

```text
Verdict: fits | deviation | rule change
Delta: stated <trailer> · found <none | IDs> · match yes|no
Rung: A0–A3 (F1, F2, F3, F4, F7, F8 as found)
Gates failing: <task names> | none
Blocking:
- review#2 AD-4 · src/billing/x.ts:42 · <one line> · way out: fix | DV-n | ADR
Notes: <≤3 lines, no round>
```

- `fits`: no blocking finding. `deviation`: there are blocking findings, and a fix or a human-accepted DV-n closes them. `rule change`: the change only fits if an AD-n, placement row or boundary changes, so it needs an ADR before code, rung A3.
- If the found delta doesn't match the stated delta, that is a blocking finding against the DoD "delta stated" row. The rung is taken from the found delta.
- The reviewer reports the rung and never applies the eligibility label.

**Testing each check (C-40):** the skill repo ships a trigger / safe / unrelated triple per preset check as promptfoo cases (24 tiny diffs). The `Safe` column is the counterexample written into the project. When a project's check text is reworded, the old triple is re-run on the next fine-tune.

## Why

- **≤8, by folding, not by dropping.** Placement and Owns/Does NOT own answer the same question (where does this belong?), so they are one check. DV goes into check 2, because a new DV-pattern instance is an AD-n break. Gating job removed and CI drift go into check 6 (research-quality-gates §6 step 8, §12). Security review lines go into checks 2 and 6 (SEC-10, research-security §7). The three ops candidates and the two ownership candidates share one conditional slot. Both read facts from the touched boundary's row (research-ops §16, research-sociotech §10). Amp spawns one subagent per check (research-frontier §Amp, https://ampcode.com/news/liberating-code-review), and Codex says to start with 2–3 consequential rules (https://developers.openai.com/blog/custom-code-review-rules-for-codex). A short list is what keeps the checks being checked.
- **One check per rule class, not per invariant group** (differs from the research-topics T28 template). Check 2 reaches every AD-n through `applies_to`, so the list doesn't grow with the baseline and stays ≤8 as AD-n are added. The flow loading profile already loads only the rows the diff cites (answers/flow-loading-profiles).
- **Tests and change type stay separate.** Check 4 covers every change type (an agent loosens a test to make a `feat` pass; research-sdlc §3 gap 7). Check 5 covers only `refactor`/tidy, and also catches contract edits that touch no test. G-4 is a core preset in its own slot. Definition: Fowler, refactoring is behaviour-preserving (https://martinfowler.com/bliki/DefinitionOfRefactoring.html), and Conventional Commits `refactor` means "neither fixes a bug nor adds a feature" (https://www.conventionalcommits.org/en/v1.0.0/). The (a)–(c) list comes from research-glossary §8.
- **New dependency is its own check.** Agents suggest packages that don't exist (Spracklen et al., https://arxiv.org/abs/2406.10279; research-sdlc gap 6). A registry lookup is a cheap, objective trigger.
- **Precision over recall.** OpenAI: "Precision is more important for usability than recall" (https://openai.com/safety-alignment/scaling-code-verification/). Anthropic: a reviewer asked for problems always finds something (research-frontier §Claude). Hence: only cited findings with evidence block, notes start no round (CC-4, research-cost §10), and Claude's REVIEW.md asks for file:line citations on behaviour claims (https://code.claude.com/docs/en/code-review-customize).
- **Stated delta → rung, not block.** This keeps the ladder honest (research-agile §5, F1/F2/F7/F8) without turning a deliberate, declared loosening into a fight. The human decides at the rung. Integrity holds because an undeclared loosening still blocks.
- **`review#n` instead of a new prefix.** decisions.md §Name froze the namespaces, and command-contract already uses `review#n`.
- **Charter.** Outputs: baseline (`review.md`) and the feedback loop (verdict fields feed fine-tune). Cost: during review (fewer rounds, no taste blocks) and after (fewer fix-of-fix, since test weakening and hidden behaviour changes are caught). Constraints: integrity (checks 1, 2, 6), quality (checks 4, 5, 7) and collaboration (declared delta, a verdict any harness can read). Markdown only, so it holds across languages and harnesses. How reviewers include the file per harness is a separate ticket.

## Open conflicts settled

The ticket has no "Open conflict:" line. Tensions settled on the way:
- **research-topics T28 (one check per invariant group) vs C-35 ≤8:** pick one rule-class check (check 2) routed by `applies_to`.
- **"Needs rule change" vs C-35 "rule change":** use `rule change` (ledger wording).
- **Cross-team owner reviewer (research-sociotech) as a block vs a rung:** rung ≥A2. CODEOWNERS and the host enforce the reviewer. The checklist records the rung and never duplicates host enforcement (research-agile §5 "points to").

## Assumed from blockers

- One rule list or P-n beside AD-n: two prefixes, `Waives: P-n (reason)` trailer, DV-n against AD-n only (answers/one-rule-list-or-p-n-beside-ad-n).
- File layout, frontmatter and stable IDs: pages carry `applies_to`. Boundaries are B-x with Owns / Does NOT own lines. IDs are never reused.
- Baseline freeze and drift contract: baseline files (incl. `review.md`) are read from the base branch and editing them is A3 (research-sdlc gap 2).
- Command contract and quality gates: gate task name = check ID, `Ratchet:` lines, `Checked by: review#n` (answers/command-contract-and-quality-gates).
- Glossary pages and engineering term presets: `terms.md#refactoring` holds the behaviour-preserving definition that check 5 cites.
- Operational contract per boundary: ops tier none/release/deployed, a `Rollback:` line per deployed boundary, O-rows in the DoD.

## Disagrees with decisions.md

None. Note: decisions.md §Checks says a judgment finding blocks with "an ID plus file evidence". This answer reads "ID" as CC-4's set (ID, gate, DoD row, reproduced bug) plus `review#n`. If decisions.md means AD-n/P-n only, checks 3–5 and 7 must cite a DoD row instead of `review#n`.

## Needs the user

1. Can `review#n` be cited on its own for a block? **Pick: yes**, when its Outcome column says block. Otherwise checks 3, 5 and 7 need DoD rows first.
2. Keep "tests not weakened" and "change type honest" as two slots? **Pick: yes.** Merging them frees a slot but hides contract edits that touch no test.
3. Owner team not requested on a cross-team change: block or rung? **Pick: rung ≥A2.**
4. Which real diff for the mocked review? **Pick: one merged Repo A provider-client PR.** Its coding standards give clear AD-like rules (stay in the client, throw on unknown outcomes, `tx.Id` as reference).

## Falsifier

- **Mocked review (this ticket's gate).** One real diff plus 8 seeded variants (one trigger per check) and 8 safe variants. Run 3 fresh reviewers with `review.md` and 3 without. The contract is wrong if M-I1 verdict precision is <0.8, or M-I3 agreement is <2 of 3 on ≥80% of variants (C-35), or with-checklist recall (M-I2) is no better than without. Measures: answers/measures-for-the-objective.
- **A check is noise** if it fires on its safe variant or the unrelated diff (C-40), or if its findings are overturned more often than the rule-escalation threshold. Then it is reworded or cut on fine-tune (decisions.md).
- **The blocking rule is wrong** if post-merge bugs trace back to findings marked as notes (CC-4 falsifier). Read from post-mortems and fix-of-fix commits (Delivery quality).
- **Stated → rung is wrong** if declared loosenings (checks 6, 7) pile up without later shrinking. Read from `Ratchet:` growth per fine-tune.
