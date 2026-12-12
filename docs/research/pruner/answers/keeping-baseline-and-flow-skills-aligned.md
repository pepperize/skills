# Keeping baseline and flow skills aligned
Status: proposed answer, not decided.

## Answer

**Core idea: a fixed anchor contract, so most baseline changes touch no flow line.** Flows cite only the anchors below, never rows, rules, commands or rungs' contents. Content behind an anchor changes freely; flows need re-tailoring only when an anchor itself moves, a profile or command-line name is added or removed, a project fact changes, the template version changes, or a flow is added or retired.

**1. Anchor contract** (the only baseline targets a flow may cite; listed once on `flows.md`, frozen with it):

| Anchor | Cited by flow slot | Owner ticket |
|---|---|---|
| `flows.md#<profile>` (plan, implement, test, review, pr, verify, operate) | `Load:` | Flow loading profiles |
| AGENTS.md `agents` block `Run:` line names `dev`, `test`, `fix`, `review` | `Run:` | Command contract and quality gates |
| `workflow-agreements.md#definition-of-ready`, `#definition-of-done`, `#ladder` | refine, verify, deliver steps | DoD and Ready; Autonomy ladder |
| `review.md` (fit checklist + vertical-flow recipe) | review step | Structural-fit review contract |
| `quality-gates.md` (failing row by check name) | check step | Command contract and quality gates |
| `boundaries/<b>.md#operations` | observe step | Operational contract per boundary |
| `docs/agents/harness.md` | one pointer line | Harness and unharnessed flow variants |
| Rung names A0–A3 | deliver step | decisions.md (only change scale) |

Paths in a flow come only from its `project` block (Cross-harness answer); the body names slots, not paths.

**2. `project` block = derived block, fixed keys** (≤10 lines, rebuilt from the baseline and saved answers on every pruner run, like `catalog`):

```md
<!-- pruner:start project -->
doc-home: docs/architecture/
profiles: docs/architecture/flows.md
agreements: docs/architecture/workflow-agreements.md
review: docs/architecture/review.md
gates: docs/architecture/quality-gates.md
harness: docs/agents/harness.md
commands: AGENTS.md agents block, Run line
tracker: jira (acli) | github (gh) | none
branch: <type>/<slug>-<KEY> from main
<!-- pruner:end project -->
```

No other key; no sentence; an extra key or a rule restated in the block is a drift row.

**3. Which flow lines change with which baseline change:**

| Baseline change | Flow lines that change | Who re-tailors |
|---|---|---|
| Rule or row content: AD-n, P-n, DV-n, DoD/DoR row, rung facts, gate row, profile cell, ops contract | none | nobody |
| Command text in the block or gates table | none (flows name the line) | nobody |
| Command-line name added or removed | `Run:` slots | the same PR |
| Profile row added, renamed or removed | `Load:` slots | the same PR |
| Contract anchor renamed or moved, doc home moved | `project` block | the same PR (fine-tune only, rule 4) |
| Tracker, branch pattern, base branch, detected tools | `project` block | fine-tune re-ask, same branch |
| `harness.md` content | none | nobody |
| pruner template version newer than `metadata.pruner-version` | body + version | fine-tune upgrade row |
| Flow added or retired from the pool | whole folder, shims, `openai.yaml`, baseline-file list line | fine-tune (Q1 re-ask, user confirms) |

**4. Rules.**
1. **Done = citations resolve in the PR head.** A PR that edits a baseline file is not done until every flow citation (slots + `project` block) resolves against its own head. Same PR, never a follow-up; the flow's next run never re-tailors itself (flows are baseline files, human-merged).
2. **Fine-tune always rebuilds the `project` block and checks citations**, even with no trailers in its window. No change → no diff (C-41).
3. **`/deliver` and `/unticketed` verify:** when the diff touches a baseline file, run the citation check; a broken citation fails verify (back to implement).
4. **Contract anchors and profile/command-line names change only in a fine-tune PR or an ADR PR that also edits the flows.** Code PRs may add rows, never rename anchors.
5. **Flow preflight** (one line after Resume): every path in the `project` block exists, else stop with "flow out of date: run pruner fine-tune". Paths only; anchors are checked by verify and fine-tune.
6. **Template upgrade** (Copier-style, simplified because the body must equal the template): replace body with the new template, rebuild the block, bump `pruner-version`, show the template diff in the fine-tune PR as one drift row.
7. **Retire a flow:** remove folder, `.claude/skills` link, shims and its baseline-file list line in one fine-tune PR; no ADR (the protected file goes with its protection). Add: copy template, build block, add shims and list line.

**5. Stale-flow check (static, markdown only, run by fine-tune and verify):**

| Check | Stale when | Drift kind |
|---|---|---|
| Path | a `project` block path doesn't exist | references |
| Anchor | a `Load:` profile, `#definition-of-*`, `#ladder`, `#operations` heading is missing | references |
| Command name | a `Run:` name isn't in the block's `Run:` line | references |
| ID | a flow line names an ID (B-x, AD-n…) | references (flows cite slots, not IDs) |
| Body | body differs from template at `pruner-version` | references, "flow edited by hand": default restore template, move the line to the baseline page it restates; keep → saved override |
| Block | extra key, prose, or value ≠ rebuilt value | references |
| Version | `pruner-version` < running pruner | upgrade row |
| Budget | deliver >60, unticketed >40, harness.md >30 lines | references |

Shown in the fine-tune drift table (Baseline freeze answer), right after integrity rows.

## Why

- **Change surface, not change process, is the cheap lever.** The Question lists pages, anchors, commands, DoD rows and rungs as candidates. Citing slots instead of content takes DoD rows, rungs and commands out of the surface entirely (research-flows §4 generation rules: "never copy a rule, a command list or a checklist"; C-55). review-notes §6 names the same thing: flows and baseline "joined by an anchor contract". Charter: feedback loop; lowers after-change cost (most fine-tunes touch zero flow lines); falsifier in §Falsifier.
- **Same PR, not a later step.** decisions.md §Purpose: a baseline change is not done until flows are re-tailored. A follow-up step leaves a window where `/deliver` cites a dead anchor, and C-55's counter-evidence is that agents skip or improvise around missing pages. Rule 5's preflight turns that into a stop.
- **Derived block, rebuilt every run.** Owned pages answer: derived blocks are rebuilt from their source and hand edits become drift rows. Idempotent, so it adds no PR when nothing changed (C-41).
- **Version pin + check, prior art.** Cruft stores "the git hash of the template used" and `cruft check` returns exit 1 "if the project is out-of-date", meant for CI "to ensure projects don't unintentionally drift" (https://cruft.github.io/cruft/). Copier regenerates the old template, diffs it against the project, updates, then "re-applies the previously obtained diff" (https://copier.readthedocs.io/en/stable/updating/). Our body has no legitimate local edits (Cross-harness answer §2), so the merge collapses to replace + show diff. The pin lives in the spec's `metadata` string map (https://agentskills.io/specification).
- **Restated rules.** research-flows §6 risk 1 (Repo B relapse, 853 lines) and risk 2 (dangling anchors); review-notes §4 "a check that cited paths, IDs and commands still resolve". Body = template makes "a rule the flow restates" detectable by diff, no judgment needed.
- **Pool changes.** research-flows §6 risk 12 and the Flow pool answer: fine-tune re-asks Q1, removal needs the user's yes.
- **Constraints kept:** integrity (flows on the baseline-file list, human-merged; code PRs can't rename anchors), quality (verify fails on broken citations), collaboration (any tool resumes; a stale flow stops with one clear line instead of improvising).

## Open conflicts settled

No "Open conflict:" line. Found in Context:
- **Anchor spelling:** Flow loading profiles uses `#dod`/`#dor`; research-flows §5 and the DoD answer use heading-derived `#definition-of-done`. Pick heading-derived: anchors follow headings everywhere (File layout answer), so no second naming scheme.
- **Who re-tailors** (same fine-tune / separate pruner step / flow's next run): the PR that changes the baseline; fine-tune when it is the editor. A separate step breaks decisions.md's done rule; the flow can't edit itself under the freeze.
- **research-flows §4 "fine-tune diffs the copy against the template and the baseline" vs review-notes §6 sibling package:** both: the template is the pruner asset (Cross-harness answer), the diff is the Body + Version checks.

## Assumed from blockers

- Flow skill ↔ baseline flow profiles (no answer yet): each phase carries `Load:`/`Run:`/`Write:`/`Gate:` slots; flows cite the anchors in table 1; budgets deliver ≤60, unticketed ≤40, harness ≤30.
- Cross-harness skill packaging and switching: template in `skills/pruner/assets/flows/`, deployed to `.agents/skills/<flow>/` with a `project` marked block and `metadata.pruner-version`; body verbatim.
- Baseline freeze and drift contract: deployed flows are on the baseline-file list; baseline PRs human-merged; one drift table, `references` kind; flows read the baseline from base for review.

## Disagrees with decisions.md

None. Note: decisions.md implies every baseline change may need re-tailoring; here most don't, by design.

## Needs the user

1. Who may rename a contract anchor: **fine-tune or an ADR PR that also edits the flows** (pick), or any PR that passes the citation check?
2. Flow preflight path check: **yes, one line** (pick), or rely on verify and fine-tune only?
3. Hand edit in a flow body: **restore the template, move the line to the baseline** (pick), or keep it as a saved override?
4. Template upgrade: **offered as a drift row whenever the version differs** (pick), or only when asked?
5. Anchor spelling: **heading-derived (`#definition-of-done`)** (pick), or short (`#dod`)?

## Falsifier

- Fixture eval: fine-tune renames a profile row and moves the doc home; afterwards any flow citation fails to resolve, or the next `/deliver` run reads a missing page without stopping. Read by: exploration steps per task; checks green before review.
- Real repos: more than ~1 in 4 fine-tunes need flow edits beyond the `project` block → the anchor contract is too unstable; widen or reshape it. Read by: drift items per fine-tune (`references` kind).
- `flow edited by hand` rows declined run after run → users need local flow edits; body = template is wrong; add a second marked block for local steps. Read by: sections confirmed vs bulk-accepted.
- No-op fine-tune touches a flow file → block rebuild isn't idempotent (C-41).
