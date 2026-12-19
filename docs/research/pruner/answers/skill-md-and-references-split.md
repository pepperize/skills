# SKILL.md and references split
Status: proposed answer, not decided.

## Answer

**Split rules (7).**
1. SKILL.md holds what every run needs: stance, modes, hard rules, run order with one `Load:` line per step, round plan, question protocol, reference map. Nothing a step can load later.
2. `references/` holds what the agent **reads to decide**: catalogs, libraries, thresholds, question options. Split by **the step that reads it**, not by kind. No step loads lines meant for another step.
3. `assets/` holds what is **copied or filled into the project**: page templates and the flow skills. An asset is read only when that file is written.
4. One level deep: SKILL.md's reference map links every file in `references/` and `assets/`. References never link each other. When a step needs two, its `Load:` line names both.
5. One fact, one owner. Preset *text* that reaches the project lives in its template (asset). Preset *choices* and thresholds live in the reference for that step.
6. Budgets: SKILL.md ≤300 lines and ≤5k tokens. Each reference ≤150 lines, with a contents list at the top when >100. Templates carry the page budgets from File layout.
7. Repo tests (unittest, beside the existing csharp-skills checks) enforce: the line and token caps; every file linked from the map; no reference-to-reference links; ToC present when >100 lines; `assets/flows/<flow>/` byte-identical to `skills/<flow>/`; `skills-ref validate` passes.

**SKILL.md outline (~185 lines; 115 lines of headroom under the 300 cap).**

| § | Content | Lines |
|---|---|---|
| Frontmatter | `name`, `description` ("Use when… / Do not use…") | 4 |
| Stance | the one metaphor line + the admission question | 3 |
| Modes | setup (greenfield inside it), fine-tune, resume from `.pruner.yml` | 8 |
| Hard rules | markdown only, nothing installed, no skill dependencies, propose and confirm, draft before write, never touch text outside markers, baseline read from base, fine-tune on a branch | 12 |
| Setup run order | inner research → outer research → topic set → rounds 1–10 → draft → verify → write → PR. One `Load:` line per step | 40 |
| Round plan | the 10-round table + conditional extras (multi-team, deployed, DDD) | 16 |
| Question protocol | unit, host cap, stakes, bulk screen, `how:` saved, chat fallback | 20 |
| Fine-tune order | trailers since last run → drift table → flagged items only → branch | 15 |
| Write and verify | write order, budgets check, reader test, `Structural-delta:` hand-off | 15 |
| Never | the out-of-scope list as 8 one-line don'ts | 10 |
| Reference map | file → step → load condition (table below) | 32 |

**references/ (read to decide).**

| File | Holds (owner ticket) | Loaded at | Condition | ≤Lines |
|---|---|---|---|---|
| `research-briefs.md` | inner and outer researcher prompts, `in code/README/nowhere` tags, detect signals | steps 1–2 (subagent prompt) | always | 100 |
| `topics.md` | one row per topic: tier by project type, detect, ask (preset · alts), write target, depth preset, drift signal; incl. tuning and cost rows (Core topics; Evidence gate; Depth dial; Question-round mechanics) | topic set, kept for rounds | always | 150 |
| `adopting.md` | skill-marked detection, doc-kind presets, link/merge table (Adopting existing docs) | round 1 | existing docs found | 80 |
| `greenfield.md` | greenfield rounds, style preset from drivers, tree pick (Greenfield path) | rounds 1–4 | no source build unit | 70 |
| `style-kits.md` | one ≤12-line card per style (Style-kit depth) | rounds 2–4 | always | 120 |
| `secure-coding.md` | S1–S7 / L-rows: detect, ask, writes, checked by (Secure-coding) | round 4 | always | 70 |
| `testing-principles.md` | shapes per boundary, school, style, P-n presets T36–T40 (Testing and principles) | round 6 | always | 110 |
| `gates-review.md` | command contract, gating line, lanes, check labels, fan-out conditions (Command contract; Structural-fit; Reviewer fan-out; Where review checks live) | rounds 6–7 | always | 110 |
| `agreements.md` | DoR/DoD rows per change type, AC rule, sizing/WIP, rungs, F-facts, class max rung (DoD; Autonomy ladder) | round 8 | always | 110 |
| `glossary-presets.md` | core 11 + packs with misuse/prevents columns (Glossary) | round 8 | always | 100 |
| `ownership.md` | tier detection, stewardship, the ownership questions (Ownership) | after round 3 | ≥2 teams | 50 |
| `ops.md` | ops tier, contract rows, signal stack table, evidence-block questions, incident/PIR offers (Operational contract; Production signals; Ship-and-observe; Incident flows) | ops round | a `deployed` boundary | 120 |
| `flows.md` | flow pool, phase catalog, profile presets, runs-in per rung (Flow pool; Flow loading profiles; Orchestrator ownership; Flow ↔ profiles) | round 10 | always | 110 |
| `harness-matrix.md` | dated tool matrix (Harness capability matrix) | round 10; fine-tune recheck | always | 60 |
| `layout.md` | file table + budgets, 5 frontmatter keys, IDs, markers and ownership, depth dial, `.pruner.yml` schema (File layout; Owned pages; Saved answers; Freeze) | draft and write | always | 120 |
| `verify.md` | static checks (paths, anchors, budgets, every page routed, profile sums), reader test per flow (Verify step) | verify | always | 60 |
| `fine-tune.md` | trailer scan, drift kinds and signals, escalation/retirement, prune/collapse thresholds, verdict harvest, alignment re-tailor rule (Fine-tune git signals; Rule escalation; Page pruning; Review verdict; Keeping aligned) | fine-tune start | fine-tune mode | 150 |

**assets/ (copied or filled).**
- `templates/`: `agents-block.md`, `ARCHITECTURE.md`, `index.md`, `catalog.md`, `structure.md`, `rules.md`, `topic-page.md`, `topic-brief.md`, `boundary-page.md`, `quality-gates.md`, `development-index.md`, `development-setup.md`, `branches.md` (decisions.md round 2), `testing.md`, `principles.md`, `review.md` (checks, recipe, verdict), `workflow-agreements.md`, `flows.md` (profiles), `GLOSSARY.md`, `terms.md`, `security.md`, `ops-contract.md`, `evidence-block.md`, `pir.md`, `adr.md`, `harness.md` (project, ≤30), `pruner.yml`, `fine-tune-pr.md`, `CONTRIBUTING.md` (opt-in). Each ≤ its page budget.
- `flows/<flow>/SKILL.md` + `agents/openai.yaml`, for every pool flow (`deliver`, `unticketed`, opt-ins incl. `post-mortem`, `incident`).
- `agents/openai.yaml` for pruner itself, at the skill root (convention, not an asset).

**Load volume per run (estimate, references only):** brownfield solo service ≈ 1,100 lines across 12 files over the whole run, never more than ~3 at once. Library adds nothing for ops. Greenfield +70. Fine-tune ≈ 330 (`fine-tune`, `layout`, `verify`), plus the reference of each flagged topic only.

## Why

- Spec: three tiers. Metadata ~100 tokens, body <5,000 tokens recommended, "Keep your main SKILL.md under 500 lines". Files in `references/` load on demand; `assets/` is for templates and data; "Keep file references one level deep" (https://agentskills.io/specification). Hence rules 3, 4 and 6. 500 lines of terse markdown is above 5k tokens, so the token cap binds first. That is why the cap is 300.
- Anthropic best practices: nested references get partly read (`head -100`), so link everything from SKILL.md. Use a ToC for references >100 lines. Split by domain "to avoid loading irrelevant context". Watch for overreliance (fold into SKILL.md) and ignored files (cut) (https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices). These give rules 2, 4 and 6 and the falsifier.
- Skill-repo conventions: SKILL.md 34–107 lines; a 688-line `references/design-principles.md` loaded on demand; ≤500 lines test-enforced (research-inner §3). The repo tests already exist to extend (rule 7).
- Per-step split: research-noise §3.8 (L0–L3 progressive disclosure) and §6 (topic brief template, tuning questions, prune/collapse homes) are kept, re-homed by step. research-flows §2.4 and §8, research-ops §16 and research-glossary §10 name content that is now owned by `flows.md`, `ops.md` and `glossary-presets.md`.
- Assets for flows: the Cross-harness answer §1 already ships flows as `skills/pruner/assets/flows/<flow>/`. Installers copy skill folders one by one, so a copy keeps the "no skill dependency" rule true (decisions.md §What the skill writes).
- harness.md: Harness capability matrix §1 keeps the matrix in `references/harness-matrix.md`. Harness and unharnessed variants §4 puts the project file at `docs/agents/harness.md`, so pruner needs only its template.
- Charter. **Output:** pruner itself, and through it all three outputs and the feedback loop. **Cost:** fewer tokens per setup and fine-tune run (before and after change), and one-file edits when a preset changes (after). **Constraint:** integrity holds because the hard rules and round plan never leave SKILL.md, so an unread reference can't drop a rule. **Holds across harnesses:** all six tools read the Agent Skills layout (Harness capability matrix, skill-dir column).

## Open conflicts settled

The ticket has no "Open conflict:" line. Three implicit ones:
- **`references/flows/<flow>.md` + `references/flows/harness.md` (ticket Question) vs `assets/flows/<flow>/` + project `docs/agents/harness.md` (Cross-harness and Harness-variants answers).** Pick: the answers. A flow is a skill folder that gets copied, not text that is read. The spec places templates in `assets/`.
- **`references/templates/` (README §Skill packaging) vs spec `assets/`.** Pick: `assets/templates/`. Rule 3 then reads off the path itself: read → references, copy → assets.
- **One `question-presets.md` and one `topics.md` by kind (README) vs per-step files.** Pick: the ask column goes into `topics.md` rows, and long preset libraries go into the reference of their round. A separate question file would duplicate every topic row and always load in full.

## Assumed from blockers

- Evidence gate: `Why:` tags and the deletion test live in `topics.md` and `layout.md`. The admission question is in SKILL.md.
- Workflow pointers: link is the preset. The opt-in `CONTRIBUTING.md` template is the only page.
- Question-round mechanics: 10-round plan and protocol as in that answer, kept in SKILL.md.
- Command contract: `quality-gates.md` ≤40 lines for gate policy; commands in `docs/development/index.md` ≤40 (decisions.md round 2). Gates are mechanical only.
- Testing and principles: two pages, `testing.md` and `principles.md`, ≤60 lines each.
- Greenfield: a row property inside setup, not a mode.
- Adopting existing docs: three skill-marked detectors plus a preset per doc kind.
- Depth dial: off / pointer / one-liner / page, with page budgets per that answer.
- Flow loading profiles: one `flows.md` page ≤25 lines. Flows cite `Load: flows.md#<profile>`.
- Baseline freeze: read from base; drift table by kind; mini-ATAM opt-in.
- Structural-fit: `review.md` ≤30 lines, 8 checks plus verdict template.
- Reviewer fan-out: recipe at `review.md#recipe`; one fresh reviewer is the preset.
- Where review checks live: one source, no harness file by preset.
- Autonomy ladder: A0–A3 in `workflow-agreements.md#ladder`.
- Rule escalation and retirement: thresholds per research-noise §3.6 (violated ≥2, waived ≥2, uncited for 2 runs).
- Page pruning and collapse: research-noise §3.3 and §3.7 rules, applied on fine-tune only.
- Verify step: static profile check plus reader test (research-noise §6).
- Cross-harness packaging: standalone skills plus identical assets, checked by unittest.
- Flow ↔ profiles: flows hold only `Load:` lines; profiles hold the page lists.
- Glossary: two pages. Library columns stay in the skill.
- Ownership: conditional on ≥2 teams; owner column in the boundaries table.
- Ops contract: ≤12 lines per deployed boundary.
- Ship-and-observe: evidence block ≤10 lines; observe phase only for the `deployed` tier.
- Incident and post-mortem: opt-in flows plus a PIR template; baseline feedback is preset.
- Orchestrator ownership: model b′; the orchestrator contract lives in `deliver`.
- Fine-tune git signals: start from `Structural-delta:` trailers since the last run.
- Secure-coding: ≤6 rows, `security.md` from 5 rows up.
- Keeping aligned: a baseline delta that touches cited IDs re-tailors the `project` block in each flow.

## Disagrees with decisions.md

None. Two README §Skill packaging lines change (not binding): templates move to `assets/`, and `question-presets.md` merges into `topics.md`.

## Needs the user

1. Templates home: **`assets/templates/`** (pick, spec) or `references/templates/` (README)?
2. Split axis: **by the step that reads it** (pick) or by kind (`topics`, `question-presets`, `fine-tune`, as in the README)?
3. SKILL.md cap: **≤300 lines and ≤5k tokens, test-enforced** (pick) or the convention's ≤500 lines?
4. Ask column: **inside `topics.md` rows** (pick) or a separate `question-presets.md`?
5. Conditional files (`ownership.md`, `ops.md`, `greenfield.md`, `adopting.md`): **own files** (pick) or sections of `topics.md`? Own files load zero lines when the condition is false.

## Falsifier

- **Leak:** a run reads a reference whose condition is false, e.g. `ops.md` on a library fixture. The map's load conditions are then not followed. Read by: eval load trace, leak rate (Measuring exploration cost).
- **Overreliance:** a reference is read in ≥90% of eval runs at the same step and is ≤30 lines. Fold it into SKILL.md. Read by: eval load trace.
- **Ignored:** a reference is never read across all eval runs where its step ran. Cut it or fix its `Load:` line (Anthropic "ignored content"). Read by: eval load trace.
- **Missed rule:** a hard rule broken in a run where the rule lives only in a reference (e.g. text outside markers edited). The split dropped an always-needed rule. Read by: behaviour cases, drift items per fine-tune (Integrity).
- **Token cost:** doc tokens per setup run show no drop against a one-file control (same content inlined, ≤500-line cap ignored). The per-step split isn't worth its upkeep; merge to the README's kind split. Read by: doc tokens per run, with vs without split (Cost).
