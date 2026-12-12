# Round 1: Person B

Received 2026-12-11, opinions, kept as received (two messages, condensed only where the text repeats the question). Input to round 1, not binding. Person B read `decisions.md` and the research README; `answers/questions.md` wasn't available to them, so they worked from the 12 questions as posted.

## Opening message

Ready to take the high-stakes ones (1–7) one at a time. On Q1: current `decisions.md` treats mechanical checks (exit code) as blocking and judgment findings as blocking only with an ID plus file evidence; rule IDs are the frozen set (B-x, AD-n, DV-n, P-n, F-facts, A0–A3). Asks whether the pick matches the intended blocking contract or the alternatives should be walked first.

## Assessment of all 12

Each pick judged against `decisions.md` (total cost of change; integrity, quality and collaboration as constraints; thin frozen baseline; light gates; natural grain; markdown-only; same local/CI commands; four named tools) and the research (quality gates, security, flows, noise budgets).

### High stakes

**1. Blocking citations: accept as stated.** Extending the frozen set with D-n (ops and security folded in), R-n and `review#n` keeps the rule simple and checkable without a new prefix. Risk: the set grows and agents cite everything. Mitigate with the "ID + concrete file evidence" requirement and the rule that repeatedly overturned findings get reworded or removed on fine-tune. No `O-n` is right: open items shouldn't freeze into the blocking list.

**2. CI-only checks: accept.** Same named task locally and in CI stays the default; CodeQL and full-history secret scans are legitimately CI-only (or nightly). Recording them as the single exception avoids fake local stubs. Phrase narrowly: "exit-code checks that cannot reasonably run locally (full-history secret scan, CodeQL) may be CI-only; all others stay identical."

**3. Security exception: accept.** Natural grain fits ordinary architecture; security holes left as open deviations create ongoing risk and agents may follow the insecure as-is pattern. Restricted ticket plus end dates on security DV-n is right; rotate secrets first. Add: the security-fix ticket follows the normal flow once the secret is rotated.

**4. `.pruner.yml`: accept.** Durable state across runs (saved answers, last fine-tune, cadence), in Git, out of the context window, not part of the baseline. State explicitly that it is never routed or loaded by agents or the flow skills.

**5. `/unticketed` A2: accept.** research-flows already stops unticketed on structural delta, protected boundary or new dependency; a conscious "continue as A2" with extra gates is a controlled escape that leaves A3 intact. The empirical drop condition is good discipline. Make plan gate and owner approval explicit in the flow skill text.

**6. Grok Build and Antigravity: accept,** but gate the claim on the test-repo evals existing before the release that lists them.

**7. Eval gates: accept.** Hard gates protect the core cost-of-change claim; effect sizes are weaker evidence and only move claim status. Publish the exact hard-gate numbers in the skill's release checklist.

### Lower stakes

**8. Frontmatter exemptions: accept.** ADRs have their own fields; `.pruner.yml` isn't a reader page.

**9. Multi-team bulk row: accept.** Prefer CODEOWNERS when it exists; the bulk row is the fallback.

**10. Fixtures: accept.** Good coverage without polluting the skill repo or leaking private code.

**11. Labelling: accept** (you + blind agent, disagreements dropped). Record the agreement rate; if low, the 0.8 gate in Q7 becomes hard to hit and the protocol may need a second human.

**12. Cost-eval harnesses: accept for v1.** Note the limitation in the claims ledger.

## Verdict

All twelve directionally sound. Residual risks: ID-set growth (Q1), the CI-only exception becoming a loophole (Q2), the A2 unticketed path causing more reverts than it saves (Q5). Ready to treat the set as settled and draft the `decisions.md` updates.
