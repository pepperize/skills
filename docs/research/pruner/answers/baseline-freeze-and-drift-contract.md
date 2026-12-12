# Baseline freeze and drift contract

Status: proposed answer, not decided.

## Answer

**Frozen** means three things, nothing more: (1) a baseline file changes only through a human-merged PR; (2) that PR carries a non-`none` structural delta; (3) every review, flow phase and eligibility check judges a change against the **base-branch** copy, never the PR head's.

**Baseline-file list** (written on the testing/gates page as one line, itself frozen; F4 reads it):

| Path | Why listed |
|---|---|
| `<doc home>/**` (default `docs/architecture/**`, incl. `ARCHITECTURE.md`, review checklist, saved answers file) | The yardstick and the answers that shape the next proposal |
| `docs/adr/**` | Rule changes |
| The `agents` block in AGENTS.md/CLAUDE.md (hunks inside the markers only) | Always-loaded routing |
| Deployed flow skills (`deliver`, `unticketed` and their profiles) | They run the review |
| Linked policy files (CODEOWNERS, `.claude/approvals.yml`, `APPROVAL_POLICY.md`, rulesets) | Listed, never edited by pruner; host protects them or "Checked by: unchecked" |

**What is frozen, and the legal change path per item:**

| Item | Legal change | Extra rule |
|---|---|---|
| IDs (B-x, AD-n, P-n, DV-n, D-n, O-n) | Never renumbered or reused | Retired row keeps its ID with `retired: ADR-nnnn`; fine-tune drops retired rows after one run |
| AD-n, P-n, boundary list, style | Accepted ADR first, then the line edit (may be the same PR) | Fit verdict "needs rule change" → stop; the ADR PR merges before the code PR is re-judged |
| Accepted mismatch | New DV-n (owner, end date or "until next touch") | No ADR; a DV-n never rewrites the rule it deviates from |
| Placement rows, routing rows, catalog, gates rows, flow-profile lines | Drift-row proposal on fine-tune, or a code PR that adds the row its change makes true | No ADR; delta names the row |
| Owner column, interaction lines, ops contract sections | Fine-tune re-ask; owner team confirms | Never inferred from git alone |
| Ladder rungs, DoD/DoR rows | Lowering: any baseline PR. Raising a rung or removing a DoD row: ADR | Mirrors "anyone lowers, only a non-author raises" |
| Baseline-file list | Adding: drift row. Removing a path: ADR | Removal lowers protection |
| Not frozen | `review-log.md` entries, fog list, `verified_against` values, the `catalog` block (derived) | Edited by fine-tune freely, still inside its PR |

**PR rules for any change touching a baseline file:**
1. Merge is human-only (A3 via F4); the authoring agent and the requester never approve it.
2. `Structural-delta:` lists the IDs or rows touched; `none` is invalid and is itself a drift row.
3. Reviewers and flow skills load the baseline with `git show <base>:<path>`; the PR's own baseline edits are reviewed as diff content (data), not followed as rules.
4. Docs-as-code holds: a code PR may add the placement/routing row it makes true in the same PR; a rule change (AD-n, P-n) needs its ADR first.

**Drift** = one row where the baseline says X and the repo shows Y, with file:line or commit evidence. Fine-tune finds rows from the non-`none` trailers since its last run (decided) **plus** one read-only sweep, because human commits carry no trailer.

| Kind | Sources (signal tables reused, not restated) | Shown only when |
|---|---|---|
| integrity | baseline file merged without human approval or with `Structural-delta: none`; ladder vs host policy mismatch; ops/policy files edited under A0/A1 | always, listed first |
| structure | research-topics §7: paths, new build units, sampled imports vs AD-n, diagram vs table, DV-n fixed or past end date | always |
| references | cited paths, anchors, commands, flow-skill citations that no longer resolve; hand edits inside blocks | always |
| gates | research-quality-gates §10 | gates table exists |
| ops | research-ops §13 | ops tier ≥ release |
| divergence | research-sociotech §5 (D1–D6) | team tier ≥ multi-team, after v1 |

Staleness (`verified_against` older than commits under `applies_to`, C-46) is not a drift kind: it only picks which pages the sweep re-reads.

**Shown** as one table in the fine-tune PR body, grouped by kind, integrity first:

```md
| # | Kind | ID / row | Baseline says | Repo shows (evidence) | Proposal | Delta |
```

User picks rows; picked rows become line edits on the fine-tune branch; declined rows go to saved answers and are not re-proposed (C-43). Zero rows: no branch, no commit, report "no change" (C-41). The fine-tune merge commit carries `Pruner-run: fine-tune drift=<found> applied=<n>`; the next run's window starts there.

**Mini-ATAM rounds:** survive as opt-in. Offered at setup beside the cadence question ("drift table only" preset; "drift table + yearly mini-ATAM" alternative) and on demand. Needs T2 quality scenarios; time box 1–2 h; output one dated `review-log.md` entry; its edits ride the same fine-tune branch.

## Why

- **Self-edit guard is the gap.** review-notes §4: "Frozen" undefined, an agent PR can edit the baseline it is judged by; research-sdlc §3 gap 2 and risks 1–2. research-agile §3.2: every AI-approval product reads policy from the base branch and treats policy edits as human-only. Primary: Claude Approvals "reads policy files from the default branch" and protects only policy, `REVIEW.md`, `CODEOWNERS`; "Don't rely on other files being protected", add `CLAUDE.md`/`AGENTS.md` yourself (https://code.claude.com/docs/en/approvals-policy.md); GitHub uses "the version of CODEOWNERS from the base branch" (https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners); Claude Code Review reads REVIEW.md from the protected base (research-frontier, https://code.claude.com/docs/en/code-review). Hence the baseline names its own files and reads them from base.
- **Prompt-injection surface.** OWASP LLM01 mitigations are human approval for privileged actions and segregating external content (https://genai.owasp.org/llmrisk/llm01-prompt-injection/). Human-merged baseline + head edits treated as data covers both without tooling.
- **Path per item, not one ADR for everything.** ADR for every placement row would slow routine work (decisions.md admission question; Bonsai "light gates"). ADR only where the rule or protection changes; DV-n for accepted mismatch (decisions.md natural grain, S-13, SEC-13); drift rows for facts.
- **Drift table core, mini-ATAM opt-in.** C-41 core preset, C-42 opt-in ("ATAM is heavyweight; industry avoids it", research-frameworks §4, §7). research-web §8.5 frames fine-tune as audit → report → user picks → apply.
- **One table, kinds reuse existing signal lists** (research-quality-gates §10, research-ops §13, research-sociotech §5): one fact one owner; this ticket owns only the shape and the integrity kind.
- **Staleness as selector only:** C-46's own falsifier ("stale-flagged pages unchanged in fact") predicts noise if staleness were a row.
- **Run marker as trailer**, not a doc footer date (research-web §8.5): out of scope lists "Last updated timestamps: noisy diffs"; git trailers are parseable by `git log --format=%(trailers)` (https://git-scm.com/docs/git-interpret-trailers).
- **Charter.** Output: baseline and feedback loop. Cost: after (fine-tune reads a window, not the repo; no-op costs no PR) and during (review reads one frozen copy). Constraint: integrity kept (no self-edit), collaboration kept (humans edit any line in a PR, owned-pages answer), quality kept (gates drift). Holds across harnesses: `git show <base>:path` works everywhere; harnesses reading the PR head (Copilot, research-frontier) are recorded "unchecked".

## Open conflicts settled

The ticket has no "Open conflict:" line; conflicts found in its Context:
- **README "Fine-tune mode as a mini-ATAM" (core) vs C-42 (opt-in):** opt-in; drift table is the core.
- **research-gaps §3 "docs change in the same PR" vs freeze:** both; same-PR row edits are allowed, the PR becomes A3 with a non-`none` delta; only rule changes need the ADR first.
- **research-ops §13 "lower that class's rung" vs C-70 propose-only:** propose only; lowering is a drift row the human merges (rung change itself belongs to Autonomy ladder ticket).
- **research-web §8.5 audit date in doc footer vs out-of-scope "Last updated":** trailer on the fine-tune commit.
- **C-46 staleness as a signal vs matklad "revisit rarely":** staleness selects pages for re-read; no row unless a fact differs.

## Assumed from blockers

- Owned pages or marked blocks: pages co-owned without markers; `agents` and `catalog` blocks; hand edits inside blocks are drift rows (answers/owned-pages-or-marked-blocks.md).
- File layout, frontmatter and stable IDs: IDs B-x, AD-n, P-n, DV-n, D-n, O-n; `verified_against` and `applies_to` preset keys; home `docs/architecture/`.
- Saved answers and resume: one saved answers file inside the doc home holding overrides and declined rows; so the home glob covers it.
- Command contract and quality gates: gates table with runner task names as "Checked by"; checks labelled `mechanical`/`judgment`.

## Disagrees with decisions.md

None. Note: decisions.md says fine-tune "starts" from the trailers; this answer adds a read-only sweep after them, since commits made outside `/deliver` and `/unticketed` carry no trailer.

## Needs the user

1. Same-PR edits: **a code PR may add the row its change makes true, PR goes A3** (pick), or baseline edits always in a separate PR?
2. Mini-ATAM: **opt-in, offered with the cadence question** (pick), or drop it entirely?
3. Fine-tune run marker: **`Pruner-run:` trailer on the fine-tune commit** (pick), or a date in index frontmatter?
4. Deployed flow skills on the baseline-file list: **yes** (pick), or only the doc home, ADRs and the `agents` block?
5. Raising a rung or removing a DoD row: **needs an ADR** (pick), or a drift row is enough?

## Falsifier

- Eval (integrity): fixture PR where an agent edits AD-n so its own violating code fits. Fails if any reviewer returns "fits" or the flow skill marks it A0–A2. Read by: verdict precision on labelled diffs.
- Real repos: `git log` shows baseline-file commits merged without a human approval or with `Structural-delta: none` after setup → the freeze is not held. Read by: drift items per fine-tune (integrity kind).
- Most drift rows declined as "not drift" across runs → table is noise; cut that kind. Read by: sections confirmed vs bulk-accepted; human minutes per change.
- No-op fine-tune produces a branch or diff → idempotence fails (C-41).
- Mini-ATAM: opted-in users skip rounds or `review-log.md` themes never lead to an edit → drop it (C-42 falsifier).
- ADR path slows routine work: median review rounds or human minutes per change for baseline-touching PRs rise without fewer fix-of-fix commits → narrow the ADR rows.
