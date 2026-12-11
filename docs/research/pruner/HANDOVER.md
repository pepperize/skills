# Handover: pruner research

For: the next session (the "follower") picking up this work. Written by the session that ran the research, 2026-12-11.

## Status

- Phase: research done; consolidation done; conflicts open; wayfinder not started.
- Repo: github.com/pepperize/skills. `main` holds one empty commit. Everything here is **uncommitted. Don't commit or push until the user says so.**
- Done since: `research-harness-grok-antigravity.md` (Grok Build = renamed Cursor; its Agents Window cleanup deletes `git worktree add` worktrees, a risk for hand-off files; Antigravity reads `.agents/skills` but has no manual-only flag; only `.agents/handoff/` may be git-ignored). Also done: `research-glossary.md` (two pages: domain GLOSSARY.md + engineering `docs/architecture/terms.md`, core 12 terms, a "change type honest" review check; claims G-1–G-6). Also done: `research-cost.md` (claims CC-1–CC-8; a 25-topic Pareto core set for the first run, about 8–10 question rounds, which resolves the round-count conflict if accepted; caps: 3 fix tries per check, 2 review rounds). Also done: `research-sociotech.md` (claims S-1–S-13; owner column per boundary, agents never owners, read-only divergence report D1–D6, tiers by team size). **All research is done; nothing running or queued.** If those output files don't exist, start the briefs (one subagent each, at most 2 at once).

## Goal

Build `pruner`, an opinionated, language-agnostic meta skill for pepperize/skills. It sets up, and on re-run fine-tunes, a thin markdown baseline for a project: rules, locations, flows. Agents get pointed to the right page instead of scanning, and parallel reviewers check structural fit against it. It also ships project-local flow skills (`/deliver`, `/unticketed`, …) from a common pool, harness-agnostic across Claude Code, Codex, Cursor, OpenCode (and possibly Grok Build, Antigravity). Every choice is a question with the user's preset first.

The binding source is `decisions.md`. Read it before anything else.

## Start here: your own broad first research

The user wants you to pick this up openly, not just continue mechanically. Before consolidating:

1. Read `decisions.md`, then `README.md`, then `map-draft.md`.
2. Do your own broad first pass on the goal: skim every `research-*.md`, `claims-ledger.md` and `topic-groups.md`. Note where you disagree, what's missing, and what's over-built. The admission gate in `claims-ledger.md` and the noise findings in `research-noise.md` are the yardstick against bloat.
3. Write your view as `follower-notes.md` in this folder (≤60 lines): agreements, disagreements, gaps, proposed cuts. Show it to the user before changing the map.

## Consolidation (done 2026-12-11, follower session)

- `follower-notes.md`: the follower's own view (≤60 lines). The user chose "consolidate map first" over "prototype first"; the notes' cuts and merges are **not** applied.
- Claims merged into `claims-ledger.md` with unique IDs: C-1–C-78, G-1–6, CC-1–8, S-1–13. Ops C-55–C-65 became C-62–C-72, orchestration C-70–C-75 became C-73–C-78 ("ID history" at the ledger's end). Every Map ticket cell names a real ticket.
- `map-draft.md`: all new research folded in, 36 → 44 tickets, wiring checked (no dangling titles, no cycles, frontier matches).
- Four conflicts settled by the user (decisions.md last bullet; tickets say "Decided"). Seven near-duplicate claim pairs remain as "Open conflict: …" lines for their tickets to settle (CC-6/C-70, C-50/C-18, S-7/C-36, C-73/C-76/C-59, C-68/C-45, CC-7/C-43, G-1/C-1).
- Next: the user settles the conflicts and reviews the map. Since then: renamed to `pruner`, made a continuously run flow skill; `proposals/pruner/fit.md` §7 holds the open questions (modes seed / tend / prune, tend vs `/deliver`, tiers vs ladder). Wayfinder can only be started by the user; file issues only when they ask.

## How the user works

- Terse. A researcher per new topic, at most 2 running at once; queue the rest.
- Wants presets, then alternatives, then "Other"; markdown only; no tooling installed; thin output (about 2k doc tokens per task).
- No commits or pushes without an explicit ask.
- Raw chat history is not kept; `research-inner.md` holds what mattered from it.

## Files

| File | Holds |
|---|---|
| decisions.md | Binding user decisions, in order |
| README.md | Synthesis, flow, prior art, goodies, research round 2 |
| map-draft.md | Wayfinder map draft, 45 tickets, wiring checked |
| follower-notes.md | Follower session's own view: purpose, v1 cut, gaps, map shape, questions |
| claims-ledger.md | 119 claims with critics, admission gate, demotions, eval hooks, ID history |
| topic-groups.md | 10 topic groups, phase matrix, question order, layout |
| research-inner / github / web / frameworks / frontier | Round 1: own projects, prior art, vendors, ISO 42010/ATAM/TOGAF, frontier labs |
| research-topics / testing-principles / gaps | Topic catalog, testing and principles, blind gap analysis |
| research-noise / sdlc / agile / quality-gates | Bloat control, SDLC gaps, DoR/DoD/autonomy ladder, static analysis and CI |
| research-flows / orchestration / ops | Flow pool and cross-harness skills, orchestrator model, operations |
| research-security | Secure-coding defaults, T19a/T19b split, SEC-1–SEC-14, open questions §13 |
| research-glossary / cost / sociotech | Glossary pages and term presets; cost of change and Pareto core set; Conway and ownership |
| HANDOVER-PROMPT.md | Paste-ready opening prompt for the follower |
| research-harness-grok-antigravity | Grok Build and Antigravity rows for the capability matrix, switching risks |
| briefs/ | Briefs for researchers not yet run |
| proposals/ | External proposals kept as received, each with a fit.md: sdlc-architect, pruner (open questions in pruner/fit.md §7) |
