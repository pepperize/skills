# Saved answers and resume

Status: proposed answer, not decided.

## Answer

**Home:** one file, `<doc home>/.pruner.yml` (default `docs/architecture/.pruner.yml`), committed with the baseline. Not index frontmatter. Never loaded by agents, `/deliver`, `/unticketed` or reviewers; not in `catalog.md`.

**One fact, one owner.** Pages own content. The file owns only the choice, where it came from, what it depends on, and what was declined. Long answers (boundaries table, DV-n rows, DoD rows) are stored as a pointer to the page anchor, not copied.

**Shape** (flat, sorted keys, one topic per key so git merges line by line):

```yaml
# pruner saved answers. Not loaded by agents. Pages win over this file.
schema: 1
pruner: 0.4.0            # skill version of the last run
cadence: none            # none | monthly | quarterly (asked at setup)
run:
  mode: setup            # setup | fine-tune
  read_at: 3f2c9ab       # commit the run's research read; next fine-tune lists Structural-delta trailers since it
  phase: rounds          # research | rounds | draft | written | done
  started: 2026-12-11
topics:
  T4:
    value: hexagonal     # one line; or "see: structure.md#boundaries"
    how: asked           # detected | bulk | asked | hand
    pick: preset         # preset | alt | other
    needs: [T1]          # upstream IDs (question-round order)
    status: answered     # open | answered | stale | written
    depth: page          # off | pointer | one-liner | page
    on: 2026-12-11
budgets: {block: 13, page: 80, catalog: 40, task_tokens: 2000}
overrides: [glossary/legacy-code, P-3, block/agents]   # preset rows replaced by the team; never re-proposed
declined:                                               # never re-proposed
  - {what: "merge testing.md into structure.md", on: 2026-12-11}
  - {what: "re-add agents block in CLAUDE.md", on: 2026-12-11}
```

What is stored per topic, and where it isn't:

| Item | In `.pruner.yml` | Owner of the content |
|---|---|---|
| Answer | `value` (one line or page pointer), `how`, `pick` | the page |
| Depth | `depth` (only home: `off` topics have no page) | file |
| Budgets | `budgets` | file; catalog footer quotes them |
| Flow profiles | `topics.profiles.value` (`presets` / `rows-only`) | `flows.md` table |
| Preset overrides (G-5) | `overrides` IDs | the page row |
| Rejected prune/merge, deleted blocks, dropped presets (C-43) | `declined` | – |
| Hashes, managed-file manifest | not stored | git (`read_at`) |

**Mode detection** (first match wins):

| Found | Mode |
|---|---|
| `.pruner.yml` with `phase` ≠ `done` | Resume: one question "Resume at <next topic> (Recommended) / Start over / Other" |
| `.pruner.yml` with `phase: done` | Fine-tune |
| No file, but `pruner:start agents` block | Fine-tune; file rebuilt from pages, every answer `how: detected`, `status: answered` |
| Other docs | Adopt |
| Nothing | Setup |

**Rules.**

1. **Write after every round** to the working tree, so another session, harness or person can resume from files alone. Pages are still written only after the last round (C-29). The file is committed once, with the run's branch.
2. **Resume:** skip `answered` topics; continue at the first `open` or `stale` one in dependency order. If HEAD moved past `read_at` with changes outside the doc home, re-run inner research; detected facts whose value changed become `stale`.
3. **One topic** (`pruner fine-tune --topic <id>`, or "only testing"): ask that topic with "Keep as is" first, then its dependents through `needs` (stale rule from Question-round mechanics). Upstream is never asked. If an upstream topic is `open`, ask it first and say why.
4. **Replay on fine-tune:** answered topics are not shown unless flagged: a drift row, `stale`, budget overrun, or **preset changed**: `pick: preset` and the skill's current preset differs from `value` → option 1 "Keep as is", option 2 the new preset. `pick: alt | other`, `overrides` and `declined` are never re-proposed. No flags → no questions, report says "no change".
5. **Page wins.** When a page line contradicts the file (a human edited it), fine-tune updates the answer to `how: hand, pick: other` and lists it in the report. It never rewrites the page from the file (Owned pages or marked blocks, page rule 2).
6. **Hand edits to the file are allowed.** Removing a `declined` or `overrides` line re-enables the proposal on the next run.
7. **Measure fields:** M-C3 reads `how`/`pick`: confirmed = `asked`+`preset`; edited = `alt`/`other`/`hand`; bulk = `bulk`/`detected`.

## Why

- research-gaps §3 "Partial runs": state must live in a file, not chat. README §Goal Collaboration measure: "resume … from files alone"; a per-round write is the cheapest way to meet it.
- Not index frontmatter: proposals/pruner/challenge.md §6 (state churn in a human page); entry-file answer already leaves `.pruner.yml` out of the catalog; topic-groups G0.11 names `.pruner.yml`, "never loaded".
- No hashes: owned-pages answer treats the page as current state and uses git since the last run; `read_at` gives the same signal with no churn. Re-run trigger in decisions.md needs exactly one sha ("lists every non-`none` trailer since its last run").
- Prior art: Copier keeps `.copier-answers.yml` in the repo with the template version (`_commit`) and replays answers on update, re-asking with old answers as defaults; `--defaults` skips prompts (https://copier.readthedocs.io/en/stable/configuring/, https://copier.readthedocs.io/en/stable/updating/). Cookiecutter replay stores answers per template for re-runs (https://cookiecutter.readthedocs.io/en/stable/advanced/replay.html). We differ on one point: Copier says never edit the file by hand because it regenerates and diffs; pruner never regenerates, so the page wins and hand edits are fine.
- Preset-changed rule: C-34 falsifier "re-runs re-ask settled questions" and G-5 falsifier "fine-tune re-proposes overridden presets" are both met by asking only when `pick: preset` and the preset moved.
- research-noise §6 lists what to store (depth, budgets, profiles, rejected suggestions); §3.3 C-43 declined items.

Charter: Output = feedback loop (fine-tune) and setup. Cost = after the change (fine-tune asks only flags) and during setup (resume, no re-asks). Constraint: collaboration up (any harness or person resumes), integrity kept (page is truth, file can't become a second baseline because no agent loads it).

## Open conflicts settled

1. **Index frontmatter vs `.pruner.yml`:** `.pruner.yml`. Frontmatter would churn a human page and mix state into it.
2. **State manifest with hashes** (challenge.md §6, sdlc-architect fit §1): dropped; `pruner` version + `read_at` sha. Git owns history.
3. **`depth:` in frontmatter and saved answers** (research-noise §3.1): file only. `off` topics have no page; two homes would drift.
4. **`how: detected | bulk | asked`** (Question-round mechanics) **vs confirmed/edited/bulk** (Measures, M-C3): keep `how`, add `hand`, add `pick`; mapping in rule 7.
5. **Mode signal: catalog block in `index.md`** (Owned pages) **vs whole-file `catalog.md`** (Entry file): the signal no longer depends on the catalog: `.pruner.yml` first, the `agents` block second.

## Assumed from blockers

- Entry file and page catalog home: `catalog.md` owned whole by pruner; `.pruner.yml` not listed in it.
- Owned pages or marked blocks: page is current state, never regenerated; hand edits in the `agents` block become `overrides`; a deleted block becomes `declined`.
- Question-round mechanics: answers carry `how` and `needs`; changes mark dependents `stale`; nothing written before the last round; fine-tune option 1 is "Keep as is".

## Disagrees with decisions.md

- decisions.md "Output is markdown only". `.pruner.yml` is one YAML file. It is state for the skill, not output for readers, and installs no tooling. If strict, the fallback is `.pruner.md` holding the same YAML in a fenced block; it costs nothing but reads worse.

## Needs the user

1. YAML file or markdown? Pick: `.pruner.yml` (exception to markdown-only, state only).
2. Commit mid-run so another person can resume? Pick: no. Write after each round, commit once at the end; pushing an unfinished branch is the user's step.
3. Do `declined` items expire? Pick: never. Delete the line to re-enable.

## Falsifier

- M-C2: a no-op fine-tune on an unchanged fixture asks any question whose answer is in the file → replay rule wrong.
- Resume eval: a run stopped after round 4 and resumed in another harness re-asks an answered topic or loses one → per-round write or resume rule wrong (Collaboration measure).
- A fine-tune re-proposes an `overrides` or `declined` item (G-5, C-43) → storage incomplete.
- Page-vs-file contradictions found by fine-tune that it didn't report, or flow skills that read `.pruner.yml` → file has become a second baseline; drop fields until it can't.
