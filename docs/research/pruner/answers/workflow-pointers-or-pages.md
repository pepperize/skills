# Workflow pointers or pages
Status: proposed answer, not decided.

## Answer

Linking is the preset for every process doc the flow skills don't cover. If the user opts in and no owner doc exists, setup writes one page, not one per flow. Flows themselves are skills, never pages.

| Process doc | Owner exists (detected) | No owner, preset | No owner, opt-in |
|---|---|---|---|
| Commits (T30) | One routing row + catalog line; `deliver`/`unticketed` cite it at their commit and deliver phases | Line under "Not yet documented" in `index.md`; flows say "match the last 20 `git log` subjects" | "Commits" section in the one page below |
| Branches, worktrees, cleanup (decisions.md round 2) | `docs/development/branches.md` links the detected pattern (CONTRIBUTING or ≥60% of the last 50 branch names) | `docs/development/branches.md` (≤30): `<type>/<slug>-<KEY>`, sibling worktree path, cleanup rules | – (always written; it carries the flows' worktree and cleanup steps) |
| PRs (T31b) | Same; a PR template counts as the owner | Same; flows follow `.github/pull_request_template.md` if present | "PRs" section in the one page |
| Labels (T31) | Link the existing label doc or `labels.yml` | Nothing (labels are opt-in, decisions.md) | "Labels" section: state labels + `area:<boundary-ID>`, only when the label opt-in is taken |
| Specs (T12, §3.10) | Existing SDD folder (`openspec/`, `specs/NNN-*`, `.kiro/specs/`) detected → bulk-confirm one `Spec:` line per boundary | Topic brief for big topics (≤40 lines, `depth: page`, in `docs/architecture/`) | Change brief, opt-in: lives in the PR body or ticket, never a repo file |
| Dev setup (T34) | `docs/development/index.md` links the README quick start / CONTRIBUTING | `docs/development/setup.md` (≤40) from detected facts (decisions.md round 2) | – |
| Research, review, post-mortem | n/a here: moved to "Flow pool and phase catalog" and "Incident and post-mortem flows" | | |

The one page (opt-in only):
- Path: an existing `CONTRIBUTING.md` wins (link it; if the user asks, add the missing section there). Otherwise create `docs/CONTRIBUTING.md`, not `docs/workflow/<flow>.md`. GitHub finds it in `docs/` and links it from every new issue and PR, so humans see it without any routing.
- Budget ≤30 lines. Sections: Commits, PRs, Labels (only if opted in). Branches live in `docs/development/branches.md`; this page links it. Every line passes the admission gate: something `git log` and the template don't already show.
- Frontmatter: `summary`, `read_when: committing, opening a PR, labelling`, role line `For: developer, agent`.
- Loaded only by the PR profile (research-noise §4) and by the flows' commit and deliver phases. Never in the AGENTS.md block, and no `@import`.
- Preset content when the user accepts it: Conventional Commits for subjects if `git log` already mostly follows them (≥60% of the last 50), otherwise the detected pattern. Branch `<type>/<slug>[-<KEY>]`. PR title = commit subject; body lists what changed, why, the `Structural-delta:` line and the ticket link.

The question (T30/T31 merged into one, so one round):
- "Who owns commit, branch and PR rules?" Options: link `<detected doc>` (preset when found) · not yet documented, flows imitate `git log` (preset when none found) · write `docs/CONTRIBUTING.md` (≤30 lines) · Other.
- Specs come in their own question (§3.10): none, topic brief for big topics (preset) · change brief in PR/ticket · link `<detected SDD folder>` · Other.

On fine-tune, these are drift items (report only):
- A pointer target is gone, or the routed anchor is missing.
- Of the last 50 subjects, more than 20% don't match the documented convention: propose a fix to the doc or to the flows.
- The page restates README/CONTRIBUTING lines: propose a link (research-noise §3.5).
- The PR profile never loads the page across the runs the evals or transcripts show: collapse candidate.
- A change brief file exists in the repo after merge, or a spec restates an architecture page.

## Why

- **Output:** `/deliver` and `/unticketed` (commit and deliver phases); the baseline only routes. **Cost:** cuts deliver-phase rework (wrong subject, branch or PR shape) without adding always-loaded tokens. **Constraint:** keeps one owner per fact (collaboration), and nothing in it touches integrity.
- A process belongs in a skill, which loads lazily, not in an always-on file (Anthropic, research-web §4.1). So flows become skills, and the remaining docs are conventions the skills cite.
- Owner docs already exist where teams have them: Repo A's `docs/agents/git-and-prs.md` and `issue-tracker.md` (research-flows §8). The gap analysis argues that contribution process isn't architecture, so route only (research-gaps §4). C-25 gives route as the preset and the page as opt-in; this answer keeps that verdict.
- Writing stubs by default (research-topics T30–T34 rec., §10 rows T30/T31b) repeats Repo B's mistake: an 853-line workflow README (research-flows §1.1). It also goes against the study lessons: LLM-generated files cost 20–23% more and gave no gain (decisions.md §Study lessons). When no owner exists, `git log` is the convention the code already states; a page would restate it.
- One page beats one per flow: fewer files to route and budget. `docs/CONTRIBUTING.md` is a path GitHub recognizes (".github, root or docs"), and GitHub links it from every new issue and PR: https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/setting-guidelines-for-repository-contributors. It also stays inside the `docs/` home (decisions.md).
- The agents.md sample keeps PR rules to a short section of two lines (title format, checks before commit), so convention docs this small are normal: https://agents.md/
- Specs: decisions.md makes the topic brief the preset for big topics and says heavy SDD adds noise. C-27 keeps SDD links opt-in, because Böckeler found SDD overkill for small changes (research-web §4.1, §3.3). The template and its rules are in research-noise §2, the switch in §3.10, the anti-patterns ("change specs that stay routed after merge", Eisele) in §5. Keeping the change brief in the PR or ticket means there is nothing to delete on merge.

## Open conflicts settled

- **Write or route when no owner exists.** research-topics T30–T34 and §10 say write a stub. research-gaps §4, C-25 and T30's own row say route only. Pick: route, and list the gap under "Not yet documented"; the page is opt-in. Why: it serves the same output for fewer tokens. The commit and PR convention stays checkable against `git log`, and fine-tune can propose the page later if conventions drift (the >20% mismatch signal).
- **Page path.** README and research-topics §5 say `docs/workflow/<flow>.md`, one per flow. Pick: a single `docs/CONTRIBUTING.md`, or the existing CONTRIBUTING. Why: one owner and one file, it is recognized by the host, and it is surfaced to humans for free.
- **Change brief: a deleted file or a PR body.** research-noise §3.10 says a file deleted on merge. Pick: the PR body or the ticket. Why: no cleanup step, no stale routing, and a git-ignored hand-off file still covers multi-session work.
- **Linking a detected SDD folder: opt-in or confirm.** C-27 says opt-in. Pick: if a folder is detected, its link is bulk-confirmed as a repo fact; the skill never proposes adopting SDD. This is consistent with C-27, which is about adopting SDD, not linking one that already exists.

## Assumed from blockers

- Core and conditional topics per project type: T30, T31 and T34 are core pointer rows (one line each). T12 is a skill-level convention plus a per-boundary `Spec:` line when detected. T32 and T33 are no longer in this ticket.
- Flow pool and phase catalog: `deliver` and `unticketed` are the preset, and each has a commit/deliver phase that cites the commit and PR owner by path. Research, review and post-mortem are flows in the pool, not pages.

## Disagrees with decisions.md

None. decisions.md leaves the write-vs-route split "to confirm in the flow proposal", and labels stay opt-in. The page path differs from README §Output layout (`docs/workflow/<flow>.md`), which is not binding. README and research-topics §5 should be updated if this answer is accepted.

## Needs the user

1. Where does the opt-in page go? Pick: `docs/CONTRIBUTING.md` (or the existing CONTRIBUTING). Alternative: `docs/workflow/contributing.md`.
2. Without an owner doc, may the flows imitate `git log`, or should they stop and ask? Pick: imitate, and list the gap under "Not yet documented".
3. Should a detected SDD folder be linked by bulk confirmation (pick), or asked as its own opt-in question?

## Falsifier

- **Cost:** in evals on a repo with no owner doc, run `deliver` with the page and with `git log` imitation only. Read subject, branch and PR-shape conformance, review rounds, and doc tokens. If conformance is clearly better with the page (≥15 points), the preset should write the page. If it is equal, the page stays opt-in. If the page adds tokens with no gain, drop it.
- **Collaboration:** a written page duplicates CONTRIBUTING lines, or the PR profile never loads it (C-25's falsifier). Read on fine-tune and in eval transcripts.
- **Cost (specs):** small changes take more steps or tokens with spec routing on (C-27). Read from the evals' exploration steps and tokens.
- **Quality:** the >20% subject-mismatch drift item fires on most runs. That means imitation fails, so make the page the preset.
