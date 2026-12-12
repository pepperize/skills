# Fine-tune git signals and divergence report
Status: proposed answer, not decided.

## Answer

**0. Scope.** v1 ships the cost signals (§3) plus the cheap D1 checks (ownership answer §5). D2–D5 and agent attribution in ownership rows come after v1 (decided). §6 specifies them so the after-v1 prototype starts from a fixed shape. Everything is read-only: `git`, the baseline files, and `gh`/`glab` only when they are already authenticated.

**1. Harvest rule (cost of the run).** A shell pipeline computes the counts. Only per-boundary aggregates enter the model's context, never raw `git log` output. Paths are mapped to boundaries through the `applies_to` globs. Generated and vendored paths are skipped, and so are lockfile-only and bot dependency commits. The unit is one change: a first-parent commit on the default branch, i.e. one squash or merge (review-verdict answer §2).

| Window | Used by |
|---|---|
| 12 months, or all history if the repo is younger | hot spots (depth-dial answer §3), D2, D4 |
| Since `read_at` (last `Pruner-run:` commit), with a 14-day lookahead | every other signal. Changes from the last 14 days stay "pending" and are counted next run |
| Minimum sample | If fewer than 20 changes since `read_at`, extend back to 90 days. A boundary below 8 changes in its window never fires a ratio signal; the report shows "too few changes" |

**2. Change classes, robust without commit prefixes.** Use the first source that answers. The evidence column says which source was used.

| # | Source | Gives |
|---|---|---|
| 1 | `Change:` trailer from `/deliver` / `/unticketed` (review-verdict answer) | class and rung; authoritative |
| 2 | `This reverts commit <sha>` in the body, or a subject starting `Revert "` | revert, plus a link to the reverted change |
| 3 | Conventional prefix `^(fix\|hotfix)(\(.*\))?!?:` | fix |
| 4 | Host label `bug`/`fix` on the merged PR (only if `gh`/`glab` is authenticated) | fix |
| 5 | Keyword in the subject: `\b(fix(e[sd])?\|bug\|hotfix\|regression)\b`, case-insensitive; `prefix` and `fixture` excluded | fix, marked `keyword` |
| 6 | none | `unclassed` |

Setup samples the last 200 subjects and records `commit_style: trailer | conventional | free` in `.pruner.yml`. Under `free`, source 5 is used, its precision is flagged in the report, and fix-based signals need twice the count to fire. If more than 70% of changes are `unclassed`, fix-of-fix is reported as "unknown". It is never guessed.

**3. v1 signals → exactly one proposal each.** Every row also offers "Keep as is". Thresholds are presets and untested. "Default proposal" means the default option shown.

| Signal | Read-only source | Fires when | Default proposal (alternative) |
|---|---|---|---|
| Hot without depth | 12-month changes per boundary (depth-dial answer) | boundary in the ≥80% hot set, with no page or routing row | depth one level up + routing row |
| Cold with depth | same count; page IDs never in `Checked`/`Violated`/`Waives`/PIR | 0–1 changes in 12 months, never cited, no cold override | collapse to one-liner (owned by "Page pruning and collapse") |
| Fix-after (rework) | change re-touched within 14 days by a fix or revert (classes 1–5) | ≥2 in one boundary since `read_at` | trap line on the boundary page (DoD row) |
| Re-touch (prefix-free rework) | any later change re-touching the same files within 14 days | boundary share ≥1.5× the repo median AND ≥8 changes | shown as evidence only; becomes a proposal only alongside fix-after or a revert |
| Revert | class 2 | ≥1 in a boundary since `read_at` | DoD row for that change type; rung down one step for class × boundary (ladder answer: lowering is any baseline PR) |
| Repeat violation | `Violated:` trailers | same ID ≥2 | rewrite shorter or climb a rung (owned by "Rule escalation") |
| Repeat waiver | `Waives:` trailers | same ID ≥2 | demote or delete the rule (same owner) |
| Review rounds | host only: reviews with "changes requested" per PR | median >2 in a boundary, ≥8 PRs | tighten sizing (G7.7) or the AC → check row (G7.2) |
| Unreviewed share | changes without a `Fit:` line (from v1 on) | >50% of changes in a boundary at rung ≥A1 | integrity row: review route bypassed |
| Ratchet growth | `git diff --numstat <read_at>..HEAD -- <suppression files on the gates page>` | any growth not named in a `Structural-delta:` | integrity row |
| Docs carry | bytes ÷ 4 per flow profile | over the 2k-per-window budget | cut or split (depth-dial answer) |
| D1 owner checks | CODEOWNERS (`.github/`, root, `docs/`, first found); last match wins | missing, gone or mismatched owner; socio DV-n past its end date | ask the owner (ownership answer §5) |

**Report cap (Pareto):** at most 7 cost rows per run, ranked by boundary change count. Integrity rows are never capped. Fired signals that don't make the cap go on one "also fired" line. Cost rows join the drift table as a new kind, `cost`, placed after `structure`. Each row cites the commits as short SHAs.

**4. Deferred topics come back.** Each fog topic at `depth: off` carries one re-entry trigger, written on its fog line. A trigger proposes the topic with depth one level up for that boundary only. It never writes the topic.

| Deferred topic | Re-entry trigger |
|---|---|
| T24a–c testing extras | fix-after ≥2, or test-only changes ≥30% of a hot boundary's changes |
| T17 errors and resilience · G4.5 cross-cutting | fix-after ≥2 in ≥2 boundaries with the same keyword family (timeout, retry, idempotent, timezone, rounding) |
| T2 quality goals · T21 performance | revert or post-mortem citing latency, availability or capacity |
| T36–T40 principle extras | repeat violation of one P-n, or two `judgment` findings without an ID in one boundary |
| G4.4 dependency policy | ≥3 new manifest dependencies since `read_at` |
| T7 build units · G2.1 generated map | a new build unit or codegen config appears (structure drift) |
| T10 contexts | same glossary term cited with ≥2 meanings across boundaries in review |
| any other topic | the user names it; a declined re-entry is never re-proposed |

**5. Privacy.** No per-person data reaches any committed file or the PR body. Author identities exist only inside the pipeline. Rows aggregate by boundary or owner team, e.g. "one author made ≥95% of B-x's changes", never a name, handle or e-mail. The chat session may show the same aggregates and nothing more.

**6. After v1: divergence D2–D5.** This is a prototype spec, not v1.

| # | Runs | Threshold (start) | Needs `read:org` |
|---|---|---|---|
| D2 co-change across team lines | multi-team | ≥30% of the smaller boundary's changes and ≥10 shared; first-parent changes only; changes touching >10 boundaries skipped (mass refactors) | no (owner column gives the teams) |
| D3 cross-team PR without owner review | multi-team, host | >20% of those PRs | yes, to map reviewers to teams. Without it, only CODEOWNERS-listed handles count; otherwise "unknown" |
| D4 knowledge concentration | one team and up | one author ≥95% of a hot boundary's changes; ≥50% by authors silent for 6 months (CodeScene's knowledge-loss cut) | no |
| D5 owner review load | multi-team, host | open PRs awaiting the owner team rising two runs in a row | yes, else per-CODEOWNERS-handle only |
| D6 dependency vs owner edge | multi-team | any allowed cross-team edge with no interaction line | no (this is setup data; already in v1 through the ownership answer) |

Agent attribution order: (1) the pruner trailer block means flow-authored; (2) the author is a bot (`*[bot]`, `Copilot`, `Claude <noreply@anthropic.com>`, plus `agent_authors` in `.pruner.yml`), and the human `Co-authored-by:` is the requester; (3) a `Co-authored-by:` naming a known agent, where the human author is the requester; (4) the host PR's author or assignee; (5) "agent, requester unknown". If attribution is unknown for more than 50% of changes, agent splits are dropped from the report.

**7. Prototype protocol (two real repos: one team, multi-team).** Run fine-tune twice, a month apart, on each repo. Record: rows fired per signal; rows accepted, edited or declined; tokens entering context; wall time; and the precision of class 5 on 50 hand-labelled subjects. Pass: ≥50% of fired cost rows accepted or edited, ≤8k tokens of harvest output, ≤3 min on 10k commits, and class 5 precision ≥0.7.

## Why

- Signals and thresholds start from research-cost §6 and CC-5. The windows follow the depth-dial answer (12 months for hot spots) and the decisions.md re-run trigger (since the last run). The minimum-sample rule guards against the small-number noise Walkinshaw & Minku warn about (research-cost §1.2).
- Fix markers are proxies. SZZ found fixes through issue IDs and keywords. Keyword-only "ad-hoc SZZ" is common but noisy, and ~20% of fix-removed lines are refactoring (Śliwerski, Zimmermann, Zeller, MSR 2005, as summarised in [Rosa et al., developer-informed SZZ oracle](https://ar5iv.arxiv.org/html/2102.03300)). Hence the ladder: trailer first, keyword last and flagged, and "unknown" over a guess.
- Re-touch is prefix-free but coarse: file-level, where GitClear measures lines (research-cost §1.4). A relative threshold (×1.5 the repo median) cancels a repo's own style, and re-touch alone proposes nothing.
- Reverts are the most robust marker: git writes `This reverts commit <sha>` by default ([git-revert](https://git-scm.com/docs/git-revert)). Rung-down follows CC-6 and the ladder answer §5.
- Repeat and waived counts come from the review-verdict trailers (review-verdict answer §3; research-noise §3.6). `review-log.md` is gone, so research-cost §6's review-rounds source becomes the host or nothing.
- The report cap and the "keep as is" option come from C-41 and from research-cost §5's "80% enough" rule. A long cost list is itself a cost of carry (Gloaguen, research-cost §1.4).
- Attribution can't rest on co-author trailers alone. Copilot coding agent commits are co-authored by the requester, and the requester can't approve ([GitHub](https://docs.github.com/copilot/concepts/coding-agent/about-copilot-coding-agent)). Claude Code's `Co-Authored-By` trailer is on by default but can be removed through `attribution` ([Claude Code settings](https://code.claude.com/docs/en/settings-reference#includecoauthoredby)). Repos that forbid co-author lines exist (S-8 critic). The pruner trailer block is the one marker the flows control.
- Team membership needs `read:org` ([GitHub REST teams/members](https://docs.github.com/en/rest/teams/members)). CODEOWNERS lookup order, last-match-wins, the write-access rule and skipped invalid lines come from the [GitHub CODEOWNERS docs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners).
- D-signals prompt questions; they are not gates. Mauerer et al. found congruence unrelated to bugs or churn across 25 projects ([arXiv 2105.08198](https://arxiv.org/abs/2105.08198)). D4 uses CodeScene's 50% knowledge-loss cut ([CodeScene docs](https://codescene.io/docs/guides/social/knowledge-distribution.html)). Its "island" has no numeric cut, so the 95% is our heuristic (research-sociotech §4).
- No per-person data: S-10, decisions.md socio-technical bullet.
- Charter: these signals serve the feedback loop. They lower the after-change cost (fix, re-fix, review) and keep integrity, because integrity rows are never capped. Each signal has a falsifier below.

## Open conflicts settled

- **Review-rounds source: `review-log.md` (research-cost §6) vs trailers (review-verdict answer).** Pick: host reviews when authenticated; otherwise "unknown". `review-log.md` no longer exists.
- **Declined proposal: ADR (C-43, research-cost §6) vs saved answers (baseline-freeze answer) vs ADR only for one-way doors (CC-7).** Pick: saved answers. A declined cost row is a two-way door. The final call belongs to "Rule escalation and retirement".
- **Window: 12 months (research-cost §7, research-sociotech §4) vs since the last run (decisions.md).** Pick both, per signal (§1): stock signals use 12 months, flow signals use since `read_at`.
- **Agent PR revision rate >50% (research-cost §6).** Dropped from v1. It needs reliable attribution and duplicates review rounds; it returns with D5.
- **D4 at one team (research-sociotech §6) vs the report after v1 (decided).** Pick: after v1, kept decided.

## Assumed from blockers

- Core and conditional topics: Pareto first run; fog topics at `depth: off`; team tier decides T29.
- Baseline freeze and drift: one drift table with kinds; `read_at` / `Pruner-run:` sets the window. This answer adds the `cost` kind.
- Review verdict record: `Fit:`/`Checked:`/`Violated:`/`Waives:`/`Change:` trailers on first-parent commits.
- Autonomy ladder: lowering a rung is any baseline PR; raising needs an ADR plus ≥20 clean merges.
- Ownership: three tiers; only D1 checks run in v1.

## Disagrees with decisions.md

None.

## Needs the user

1. Add a `cost` kind to the drift table? **Pick: yes**, shown after `structure`.
2. Keyword fallback (class 5) on when commits carry no prefixes? **Pick: on**, flagged, with double counts needed to fire.
3. Cap cost rows at 7 per run? **Pick: yes**; integrity rows uncapped.
4. Re-propose a declined cost row once its count doubles? **Pick: no** in v1 (never re-propose); revisit after the prototype.

## Falsifier

- Fewer than 30% of fired cost rows are accepted or edited, over two runs on both repos (CC-5, S-5). Read by: the M-C3-style accept/decline counts in saved answers.
- Fix-after or revert proposals don't lower repeats in that boundary or class by the next run. Read by: M-Q3 (fix-of-fix and reverts, research-cost §6).
- Escaped defects cluster in boundaries rated cold (CC-2). Read by: M-Q4.
- Class-5 precision below 0.7 on labelled subjects, or harvest above 8k tokens or 3 min. Read by: the prototype log (§7).
