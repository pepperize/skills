# Questions for the user

Status: proposed, not decided · 2026-12-11. High stakes first. Each pick is recommended. "Row n" points to consistency.md § Contradictions settled.

1. **Which citations may make a judgment finding block?** Allow `review#n` (anchor in `review.md`), and add D-n (DoD rows, ops and security folded in) and R-n (DoR R1–R6) to decisions.md's frozen ID list (B-x, AD-n, DV-n, P-n, F-facts, A0–A3)?
   - Pick: yes to all three. `review#n` blocks when its Outcome column says block. No `O-n` prefix (row 4).
   - Alternatives: list unchanged (checks 3, 5, 7 cite DoD rows by name); D-n only; `review#n` only.
   - From: Structural-fit review contract; Definition of Done and Ready per boundary.

2. **Is a CI-only check with an exit code (CodeQL, history secret scan) mechanical and allowed to block?** decisions.md says mechanical = same run locally and in CI.
   - Pick: yes, Local = `CI only`; the fix step reads the CI log by job name. One exception added to decisions.md §Checks.
   - Alternatives: strict reading; CI-only rows are judgment and can't block (CC-4).
   - From: Command contract and quality gates; Secure-coding defaults preset.

3. **Security exception to natural grain?** Exposed holes found at setup go to a restricted security-fix ticket with nothing in the baseline; security DV-n always need an end date.
   - Pick: yes to both. Secrets rotated first. When unsure, preset "exposed".
   - Alternatives: every security gap is an ordinary DV-n, "until next touch" allowed; or only one of the two.
   - From: Secure-coding defaults preset.

4. **Saved answers as `<doc home>/.pruner.yml`, an exception to "output is markdown only"?**
   - Pick: yes, committed, never loaded by agents or flows; it is skill state, not reader output.
   - Alternatives: `.pruner.md` with the YAML in a fenced block.
   - From: Saved answers and resume.

5. **When /unticketed stops at A2, may the user pick "continue here as A2"?** Plan gate in chat, PR required, owner approves at merge, `Change: <type> A2 (<facts>, no ticket)`. A3 and cap rows stay hard stops.
   - Pick: yes, A2 only. Drop it if these PRs show more reverts or fix-of-fix than ticketed A2.
   - Alternatives: hard stop always, as README §Goal reads.
   - From: When unticketed work needs a ticket; Flow skill ↔ baseline flow profiles. (Only contradiction still open.)

6. **Are Grok Build TUI and Antigravity supported targets, beyond the four tools decisions.md names?**
   - Pick: supported with fixture evals; matrix rows, harness.md lines and the Antigravity guarded description ship; open cells become eval rows.
   - Alternatives: best effort, rows kept, no harness.md lines, guards or eval cells.
   - From: Harness capability matrix; Cross-harness skill packaging and switching. (The Flows group had dropped this as settled; it extends decisions.md's tool list, so it stays a question.)

7. **Should a pass/fail gate block a skill release, or only decide a claim's verdict?**
   - Pick: hard gates block (docs ≤2k per window, ≤1 leaked page per phase, no quality or security drop, flow/setup/safety cells pass, verdict precision ≥0.8); effect-size gates only move ledger verdicts; thresholds fixed before the first run, re-set once after arm `none`.
   - Alternatives: all gates block; none block, report only.
   - From: Evals with and without the baseline; Measures for the objective.

8. **ADRs (and `.pruner.yml`) exempt from pruner frontmatter?**
   - Pick: exempt; ADRs are loaded by citation, never routed, and keep the repo's own MADR status/date.
   - Alternatives: ADRs get `summary`/`read_when` so the catalog lists them.
   - From: File layout, frontmatter and stable IDs.

9. **May a round-1 bulk row ("one team / several teams") put a repo without CODEOWNERS or a catalog into the multi-team tier?**
   - Pick: yes, detected tier shown as one bulk row the user can raise.
   - Alternatives: CODEOWNERS/catalog trigger only, as decisions.md words it.
   - From: Ownership and socio-technical fit.

10. **Which repos back the eval fixtures?**
    - Pick: FX1 a local Repo A snapshot, never committed, results reported not committed; FX2 a purpose-built Orders API in the skill repo; FX3 a small library or CLI in another language.
    - Alternatives: public layered .NET sample for FX1; FX2 from a public OSS service with seeded additions.
    - From: Measures for the objective; Evals with and without the baseline.

11. **Who labels the 30 review diffs for verdict precision (M-I1)?**
    - Pick: you plus one blind agent; disagreements dropped.
    - Alternatives: two humans; two blind agents plus your spot-check.
    - From: Measures for the objective.

12. **Which harnesses run the cost evals, at what budget?**
    - Pick: Codex and the Claude Agent SDK, about 216 runs per release; no Cursor or OpenCode cost evals in v1.
    - Alternatives: Claude only for releases, both for Tier-2 ablations; Codex only.
    - From: Measuring exploration cost in skill evals; Evals with and without the baseline.

## Taken as the pick

Baseline shape
- Core topics Q1 (Pareto core vs full by default) → decisions.md §Question rounds.
- Core topics Q2 (T19a core with edge/datastore) → Secure-coding uses the same trigger.
- Core topics Q3 (principles in one round) → Testing and principles; QRM round 4 (row 6).
- Core topics Q4 (command deny rules = judgment) → pick; vendor docs: Bash rules aren't a boundary.
- Entry file Q1 (catalog its own file) → Shared names `catalog.md`; row 14.
- Entry file Q2 (name `catalog.md`) → pick, reversible.
- Entry file Q3 (ARCHITECTURE.md ≤40 with role table) → File layout and Depth dial adopt ≤40.
- Entry file Q4 (precedence in catalog footer) → pick; detection signal 3.
- Entry file Q5 (root preset home for ARCHITECTURE.md) → pick; existing file linked (row 25).
- Owned pages Q1 (hand edit in agents block kept) → pick; AGENTS.md block drift list assumes it.
- Owned pages Q2 (deleted block = declined) → pick; Thin loaders same rule.
- Owned pages Q3 (named markers) → two blocks remain (`agents`, `claude`).
- Owned pages Q4 (human-touched lines in PR body) → pick, low.
- One rule list Q1 (waiver as trailer) → Review verdict record trailer block.
- One rule list Q2 (P-n IDs into foreign doc) → row 24, cite `doc#anchor`.
- One rule list Q3 (threshold 3) → row 23, ≥2.
- File layout Q1 (`verified_against` in frontmatter) → Saved answers stores no hashes.
- File layout Q3 (hard budgets, no cap 120) → Depth dial hard ≤80.
- File layout Q4 (slug boundary IDs) → pick; others assume B-slug.
- Depth dial Q1 (budget per context window) → Evals gate ≤2k per window.
- Depth dial Q2 (drop `depth` key) → Shared names frontmatter.
- Depth dial Q3 (12-month churn) → Shared names; row 12.
- Depth dial Q4 (five cold overrides) → Page pruning uses the same five.
- Depth dial Q5 (chain warn only) → pick.
- AGENTS.md block Q1 + Thin loaders Q2 (create CLAUDE.md) → row 11.
- AGENTS.md block Q2 (1,600-byte cap) → pick.
- AGENTS.md block Q3 (rank rows by 180-day commits) → overridden: 12 months (row 12).
- AGENTS.md block Q4 (flow-skill line) → pick; flows are manual-only.
- AGENTS.md block Q5 (guardrail line in L0) → pick.
- Thin loaders Q1 (path loaders opt-in) → pick; C-23.
- Thin loaders Q3 (Copilot excludeAgent code-review) → pick.
- Thin loaders Q4 (Claude skills symlink) → Cross-harness packaging.
- Thin loaders Q5 (tool-dir markdown files) → decisions.md bans tooling, not markdown.
- Adopting Q1 (adopt a step) → decisions.md §Modes.
- Adopting Q2 (existing ADR folder) → decisions.md natural grain.
- Adopting Q3 (merge opt-in) → pick.
- Adopting Q4 (foreign catalog entry from saved answers) → Adopting's never-touch rule.
- Adopting Q5 (wikis linked, facts to fog) → pick.
- Greenfield Q1 (ADR-0001 contents) → pick.
- Greenfield Q2 (zero threshold, no ratchet) → pick.
- Greenfield Q3 (walking skeleton in report) → pick.
- Greenfield Q4 (no microservices as option 1) → pick; Monolith First.
- Style-kit Q1 (card now, prototype later) → pick.
- Style-kit Q2 (test row in card) → Testing takes T24a from the card.
- Style-kit Q3 (keep 9 kits) → pick.
- Style-kit Q4 (never verbatim) → Greenfield maps seeds to the planned tree.
- SKILL.md split Q1–Q5 (assets/templates, split by step, ≤300 lines/≤5k tokens, ask column in topics.md, conditional reference files) → picks; Agent Skills spec.

Content presets
- Glossary Q1 (test-terms owner) → row 29.
- Glossary Q2 (core 11 rows) → pick.
- Glossary Q3 (≥3 ambiguous terms) → pick; drift can raise it.
- Glossary Q4 (boundary vs module) → decisions.md.
- Glossary Q5 (drift on new usage only) → natural grain.
- Testing Q1 (T24c–e from facts) → decisions.md §How the skill runs.
- Testing Q2 (tidying as P-n) → pick.
- Testing Q3 (P-n IDs inline with a yes) → row 24 (option 2).
- Testing Q4 (no soft size limits) → pick.
- Secure-coding Q1 (tolerant fields + DTO) → pick.
- Secure-coding Q4 (no generic agent rows) → pick; harness owns C-3.
- Secure-coding Q5 (sixth slot by hits) → pick.
- Command contract Q2 (Speed column from CI) → pick.
- Command contract Q3 (Mismatch line vs DV-n) → row 31.
- Command contract Q4 (lane budgets as drift thresholds) → pick; C-53.
- Ownership Q1 (enterprise as link variant) → Shared names team tiers.
- Ownership Q3 (solo writes nothing) → decisions.md.
- Ownership Q4 (interaction line placement) → pick.
- Ops Q1 (operations.md with split) → pick; split at 80 (row 5), not 40.
- Ops Q2 (SLO link only) → Evidence gate C-63.
- Ops Q3 + Evidence gate Q2 (readiness rows only with evidence) → pick, merged.
- Ops Q4 (unknown rollback = irreversible) → ladder F11.
- Evidence gate Q1 (`Why: preset` flag) → pick.
- Evidence gate Q3 (no delivery/rollout topic) → Command contract and Ops own them.
- Evidence gate Q4 (S-9 as rationale) → Ownership uses it as wording.
- Workflow Q1 (`docs/CONTRIBUTING.md`) → pick; row 33.
- Workflow Q2 (imitate git log) → pick; drift signal raises the page.
- Workflow Q3 (SDD folder linked) → decisions.md bulk confirm.

Run mechanics
- QRM 1 (one Tuning screen) → pick; row 6.
- QRM 2 (Keep as is first) → row 36.
- QRM 3 (independent questions in one call) → decisions.md.
- QRM 4 (ladder asked, preset all A1) → Autonomy ladder.
- Saved 2 (commit mid-run) → pick, no; row 37.
- Saved 3 (declines expire) → Page pruning, no expiry.
- Verify 1 (execute project commands) → pick, names only; decisions.md markdown-only.
- Verify 2 (one fresh agent per reader question) → pick.
- Verify 3 (reader misses block PR) → decisions.md gates light.
- Verify 4 (fog in catalog footer) → row 15.
- Harness 2 (matrix home) → Harness variants + SKILL.md split.
- Harness 3 (Codex chat fallback) → pick.

Review and gates
- Structural-fit Q2 (separate checks) → pick.
- Structural-fit Q3 (owner team not requested) → ladder F3.
- Structural-fit Q4 (mocked review diff) → Evals FX1.
- Verdict record Q1 (drop review-log.md) → Shared names; row 14 family.
- Verdict record Q2 (keep `Checked:`) → rule-escalation needs it.
- Verdict record Q3 (gh host step) → pick.
- Verdict record Q4 (missing PR block = drift) → pick.
- Fan-out Q1 (one reviewer preset) → pick.
- Fan-out Q2 (trigger ≥2 boundaries and A2+, cap 4) → pick.
- Fan-out Q3 (recipe home) → `review.md#recipe`.
- Fan-out Q4 (verifier only on blocking) → pick.
- Fan-out Q5 (unharnessed A2+ waits) → ladder + row 41.
- Where-review Q1 (marked block in REVIEW.md) → pick.
- Where-review Q2 (head-reading reviewers advisory) → baseline freeze reads base.
- Where-review Q3 (opt-in Copilot copy) → pick.
- Where-review Q4 (no Amp files) → decisions.md tool list.
- Where-review Q5 (Codex pointer) → pick; row 46.
- DoD Q1 (add D-n, R-n) → merged into question 1.
- DoD Q2 (WIP 2 per reviewer) → pick.
- DoD Q3 (DoR on when ticketed) → pick; asked in round 8.
- DoD Q4 (revert type) → ladder class table.
- Ladder Q1 (20 clean merges, 14 days) → pick.
- Ladder Q2 (start all A1) → pick; row 53.
- Ladder Q3 (solo requester approves A1) → Ownership.
- Ladder Q4 (revert A1) → pick.
- Ladder Q5 (lower on revert, A0 only) → Evidence gate; row 56.

Flows
- Flow pool Q1 (two presets) → decisions.md §Skill split; row 47.
- Flow pool Q2 (hotfix as change type) → overridden: `bugfix` on release base (row 9).
- Flow pool Q3 (refine opt-in) → pick.
- Flow pool Q4 (research always) → row 48.
- Flow pool Q5 (unused-flow removal at fine-tune) → pick.
- Orchestrator Q1 (round 2 fresh) → row 40.
- Orchestrator Q2 (watch mode) → pick.
- Orchestrator Q3 (≤60k budget) → pick.
- Orchestrator Q4 (two-boundary story) → DoR R5 + fan-out.
- Harness variants Q1 (agent teams) → row 49.
- Harness variants Q2 (same-session not eligible) → row 41.
- Harness variants Q3 (resumed writer) → pick.
- Harness variants Q4 (prototype in Claude only) → pick; Switch A–C evals.
- Cross-harness Q1 (standalone skills + identical template) → decisions.md §Skill split.
- Cross-harness Q2 (one project block) → Owned pages + Keeping aligned.
- Cross-harness Q3 (duplicate listing) → pick.
- Cross-harness Q4 (Grok TUI / Antigravity) → not dropped; question 6.
- Cross-harness Q5 (`.worktreeinclude`) → pick.
- Flow loading Q1 (own flows.md) → row 13.
- Flow loading Q2 (seven rows, Operate) → Shared names phase.
- Flow loading Q3 (Run holds names) → Shared names marker.
- Flow loading Q4 (one bulk question) → pick.
- Flow loading Q5 (routing row to flows.md) → pointer line (Shared names).
- Flow skill Q1 (cite sections only) → pick.
- Flow skill Q2 (orchestrator reference file) → pick.
- Flow skill Q3 (unharnessed reads flows.md row) → pick.
- Flow skill Q4 (A0 merge by host) → decisions.md.
- When-unticketed Q2 (plan ≤10 lines) → flow pool + orchestrator.
- When-unticketed Q3 (file ticket via CLI on yes) → pick.
- When-unticketed Q4 (refactor-only ad-hoc) → pick.
- Ship-and-observe Q1 (block in PR body) → pick; verdict record harvests it.
- Ship-and-observe Q2 (1 h default window) → pick.
- Ship-and-observe Q3 (agent writes Outcome: ok) → pick.
- Ship-and-observe Q4 (unticketed PR for deployed) → deployed-tier D-n row.
- Incident Q1 (/incident in v1) → pick, no; row 52.
- Incident Q2 (PIR home) → pick.
- Incident Q3 (security incidents) → pick; matches question 3.
- Incident Q4 (SRE triggers as `Why: preset`) → pick.
- Agent access Q1 (CLI first) → pick.
- Agent access Q2 (no deny snippet) → decisions.md.
- Agent access Q3 (stack table) → pick.

Fine-tune and measures
- Freeze Q1 (code PR adds its row, goes A3) → pick.
- Freeze Q2 (mini-ATAM opt-in) → pick; C-42.
- Freeze Q3 (run marker) → row 55.
- Freeze Q4 (flow skills on baseline list) → Keeping aligned, flow profiles.
- Freeze Q5 (ADR to raise a rung) → ladder.
- Fine-tune signals Q1 (`cost` kind) → pick; order per row 8.
- Fine-tune signals Q2 (keyword fallback) → pick.
- Fine-tune signals Q3 (cap 7 cost rows) → pick.
- Fine-tune signals Q4 (re-propose declined) → no expiry.
- Rule escalation Q1 (2/2/2-run, ≥5 touches) → pick.
- Rule escalation Q2 (one ADR per run) → row 58.
- Rule escalation Q3 (incident/protected exempt) → pick.
- Rule escalation Q4 (repeat PIR climbs) → pick.
- Page pruning Q1–Q4 (grace, no expiry, ≤5 shape rows, no transcripts) → picks.
- Keeping aligned Q1 (anchor renames only via fine-tune/ADR) → pick.
- Keeping aligned Q2 (preflight path check) → pick.
- Keeping aligned Q3 (flow-body hand edit restored) → pick.
- Keeping aligned Q4 (template upgrade as drift row) → pick.
- Keeping aligned Q5 (anchor spelling) → heading slugs.
- Measuring cost Q2 (temp fixture copy) → pick.
- Measuring cost Q3 (Codex child-thread items) → prototype fact, not a decision.
- Measuring cost Q4 (files_read heuristic + audit) → pick.
- Measures Q3 (confirmed/edited/bulk) → saved-answers rule 7.
- Measures Q4 (pre-registered thresholds) → merged into question 7.
- Evals Q5 (should-not-stop tasks) → pick.

Sweep
- Whether to create a missing CLAUDE.md (sweep's one open item) → row 11.
