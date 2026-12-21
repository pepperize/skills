# pruner proposal: fit against the research

Compares [`part-1.md`](part-1.md) with `decisions.md` (binding), `map-draft.md`, `claims-ledger.md`, `research-agile.md`, `research-flows.md`, `research-noise.md` and the earlier [`sdlc-architect fit`](../sdlc-architect/fit.md). Decided already: name `pruner`, continuously run, bonsai philosophy holds (decisions.md). Nothing else here is binding until §7 is settled.

## 1. What changes: from setup tool to continuous flow

Until now the skill ran rarely: setup once, fine-tune after structural PRs. The proposal makes it a loop on **every task** (`tend`). Two consequences:

- **Cost matters more.** A per-task loop pays its reading cost on every PR. The ~2k-token-per-task target (goodie 12, C-24) becomes a hard design limit, not an aspiration. "Read the roots" must be routed reading (AGENTS.md block → one or two pages by `read_when`), never "read agent-context + overview + all touching ADRs".
- **Pruning is literal.** The name fits our anti-bloat core: no incident no rule, the deletion test (C-32), `depth: off`, the fog list, the "one level down" fine-tune rule (research-noise §3.4). Pruner prunes the **docs** as much as the code: rules that fail the deletion test get cut on the next pass.

## 2. Philosophy mapped to what we have

| Bonsai rule | Ours | Where |
|---|---|---|
| Living system, tended often | Outer loop: re-run after structural PRs, ADRs, post-mortems | README §Loops |
| Guide wires (light, objective gates) | Structural-fit checklist, F1–F9 facts, eligibility line | C-35, research-agile §F-facts |
| Pruning shears | Deletion test, admission gate, fine-tune one level down | C-32, research-noise §3.4 |
| Don't slow routine commits | A0/A1 rungs; docs-only, lockfile, test additions auto-merge eligible | research-agile ladder |
| `docs/` as shared soil | `docs/architecture/`, `docs/adr/`, `docs/workflow/` | decisions.md layout |
| Git-first, idempotent, never overwrite owned text | Marked blocks, propose-then-apply, branch + PR for baseline changes | sdlc-architect fit §2.2 |

The philosophy adds no new rule; it names the stance the research already took. Worth adopting as the SKILL.md opening line and as the test for every future addition: *does this wire guide growth, or does it slow routine commits?*

## 3. Modes

| Proposal | Ours | Proposed |
|---|---|---|
| `seed`: bootstrap + template upgrade | Setup mode + adopt (foreign docs) | **seed** = setup + adopt |
| — | Fine-tune (mini-ATAM, drift table, review-log) | **prune** = fine-tune: drift, deletion test, rung changes. Periodic or after a non-empty delta |
| `tend`: per-task loop | `/deliver`, `/unticketed` flow skills (research-flows) | **Decided:** no tend mode. `deliver` and `unticketed` are the per-task loop and carry tend's parts (route → classify → wire before cutting → handoff line) |

Decided (decisions.md, skill split): the skill repo ships `pruner`, `deliver`, `unticketed`; pruner deploys `deliver` and `unticketed` into the downstream repo. pruner keeps two modes, setup and fine-tune (names decided, no seed / prune).

## 4. Risk tiers vs the autonomy ladder

| Proposal tier | Ladder | Deciding facts |
|---|---|---|
| Tier 1 Trim: local fix, docs, internal refactor | A0 (docs, lockfile, test additions) or A1 | F1 none, F3–F4 no |
| Tier 2 Shape: feature, dependency, module interface | A1 (feature, one boundary) or A2 (new dependency F8, cross-boundary) | F1 placement/AD-n, F8 |
| Tier 3 Re-wire: architecture, auth, schema, public API | A2 (migration, protected boundary) or A3 (rule change, baseline files, security) | F1 boundary/rule, F3, F4, F9 |

Tiers say **how big the cut is**; rungs say **who may merge it**. They're two views of the same F-facts. Proposal: keep the F-facts as the single source; Trim / Shape / Re-wire become the change-size words in the tend handoff and DoD rows; A0–A3 stays the merge rule. "Auto-escalate on protected paths" is F3/F4 already.

## 5. New, worth adopting

1. **Tend handoff line** (Gardener's Handoff): tier + scope · gates verified · docs/ADRs touched · next cut. Merge into the `/deliver` Status block; one line in the PR body next to "structural delta".
2. **Wire before cutting.** Tier 3 writes the ADR before code and stops for approval. Matches research-agile "structural before behavioural (A3 first, feature on top as A1)"; sharpens it into a flow step.
3. **Gate list per tier.** Secret scan and dependency audit by tier; rollback plan for Re-wire (research-ops). Rows in the quality-gates table, recorded, never installed (sdlc-architect fit §2.6).
4. **Protected-path list as data.** The F4 baseline file list plus auth, migrations, manifests, one checkable list on the boundaries page.

## 6. Conflicts with decisions.md

Same as sdlc-architect fit §3, still unanswered there: `scripts/` (now Python: also a runtime dependency on a language-agnostic skill), CI workflow template, `gates.yaml` / `state.yaml` vs markdown only, `agent-context.md` with a repo map (Gloaguen: listings don't help), `docs/sdlc/` folder, ADRs under `docs/architecture/` vs `docs/adr/`. New in this proposal:

| Proposal | Conflict | Proposed handling |
|---|---|---|
| `pruner_check.py` runs commands and gates | Markdown only; baseline records checks, never runs its own | Tend calls the project's own commands from the command contract; no skill-side runner |
| Tend reads overview + all touching ADRs | ~2k tokens per task; routed reading | Route by `read_when`; ADRs only when the delta is non-empty |
| ADR before "significant Tier 2" | ADR only for structural delta (sdlc-architect fit §2.3) | ADR when the delta names an AD-n, boundary or rule; not per feature |

## 7. Open questions

1. ~~Modes~~ Decided: no tend mode; pruner + deliver + unticketed; modes stay setup / fine-tune.
2. ~~Tend~~ Decided: lives in `deliver` and `unticketed`.
3. ~~Tiers~~ Decided: metaphor only, none of the proposal wording; A0–A3 stays the one scale, the tiers are dropped (decisions.md).
4. ~~From sdlc-architect~~ Decided: no scripts in v1 (round 3); state file `.pruner.yml` (round 1); baseline changes only via a human-merged PR, and a rule change needs an ADR (baseline freeze contract).
