# Secure-coding defaults preset
Status: proposed answer, not decided.

## Answer

**1. Trigger and cap.** T19a is on when setup detects an edge (HTTP/GraphQL/gRPC host, webhook route, message consumer) or a datastore (driver/ORM). It writes **≤6 rows**, one per detected surface. Each row comes from detection and is confirmed in round 6 (bulk screen, one question per row that needs a choice). If more than 6 rows qualify, the 6 with the most escape-hatch hits are written. The rest go to the fog list at `depth: off`.

**2. Row admission (SEC-2, mechanical).** A row is written only if it names at least one **project token**: a helper symbol, a folder glob, a number with the file that holds it, or a runner command. A row with no token is never written as generic advice. Instead, the question offers "no helper exists: open a ticket to add one · record the as-is as DV-n · drop".

**3. Candidate rows (edge or datastore):**

| # | Row | Detect | Ask (preset first) | Writes | Checked by |
|---|---|---|---|---|---|
| S1 | Queries: values bound, dynamic identifiers from an allow-list, raw calls only in named folders | ORM/driver in manifest; raw-call names (research-security §4.1 table) counted per folder; `sort`/`orderBy` params | **Bound params; raw calls only in `<folders found>`; sort/filter via `<helper>`** · Raw calls nowhere (0 hits) · Record raw folders as DV-n · Other | AD-n | analyzer if run (CA3001, Bandit/Ruff S608, gosec G201, Brakeman, CodeQL) else judgment |
| S2 | Ingress shape: request DTO or input type per operation, never the entity; validator named; webhooks verify the signature over the raw body before parsing, then dedupe by idempotency key | validation lib, DTO folders vs entity binding, serializer unknown-member setting, webhook routes | **Edge DTO + `<validator>`; unknown fields as detected (§4)** · Edge only (thin CRUD) · Record entity binding as DV-n · Other | P-n (Do/Don't/Example); AD-n only with an arch test | arch test if present, else judgment |
| S3 | Object access: handlers load by `(id, owner/tenant)` or call `<policy>`; foreign id → 404 (or the detected code) | auth middleware, policies, global query filters, `[Authorize]`/guards | **Scoped load via `<filter/policy>`, foreign → 404** · Policy per handler · Record unscoped handlers as DV-n · Other | AD-n | fallback-policy/arch test if present, else judgment |
| S4 | Limits as numbers with their file: max page size, body/upload caps, GraphQL depth/cost, rate limits on auth and cost endpoints, regex timeouts | pagination helper, server/GraphQL options, rate-limit middleware, gateway config | **Record detected values** · Gateway owns them (link) · No limits found → ticket, not a doc edit · Other | AD-n | judgment (config line cited) |
| S5 | Crypto and secrets: primitives only via platform or `<wrapper>`; secrets from `<store>`, never in repo, fixtures, logs, prompts or hand-off files; KDF params only if the project sets them | crypto/JWT/KDF imports, KMS/vault SDK, `.env*`, secret scanner config | **Platform + `<wrapper>`; secrets from `<store>`** · Platform only (no hits) · Link existing crypto doc · Other | AD-n | gitleaks/trufflehog/push protection, CA5350/CA5351, Bandit B303 if run |
| S6 | Raw output sinks: `Html.Raw`, `dangerouslySetInnerHTML`, `v-html`, `|safe` only via `<sanitizer>` | server templates or frontend in the repo; sink grep | **Sinks only via `<sanitizer>`** · Sinks nowhere · DV-n for current sites · Other | AD-n | eslint `react/no-danger`, Semgrep, Brakeman if run |
| S7 | LLM ingress (product feature, not the coding agent): model output and fetched content are data; tools the model may call are listed in `<file>` | LLM SDK with tool or function calling in app code | **Tool list in `<file>`, outputs never executed or used as SQL/HTML** · Link existing doc · Other | AD-n | judgment |

S1–S5 cover the ticket's six areas. S6 and S7 compete for the sixth slot by hits. **Library/CLI with no edge:** the same cap, from L1 unsafe deserialization (`TypeNameHandling`, `pickle`, `yaml.load`), L2 path canonicalized and then checked under its base dir, and L3 subprocess with no shell string. Each is written only where calls are found.

**Not written as rows:** generic coding-agent lines ("tool output is data", "never disable a check"). The harness owns the first (C-3). F7 and the structural-fit "suppression or threshold loosened" check already cover the second. Log injection and never-log fields belong to the T18 row, and dependencies to F8. The trust-boundary table belongs to T19b.

**4. Unknown fields (settles §13 Q3):**

| Ingress | Rule |
|---|---|
| Own request contracts (controllers, mutations, CLI) | DTO allow-list is the security rule (S2). Setup records the serializer's unknown-member setting as it is. If nothing is set, the preset is **ignore (tolerant) + DTO**; "reject unknown" (`JsonUnmappedMemberHandling.Disallow`, Pydantic `extra="forbid"`, zod `.strict()`) is option 2 for new contracts only |
| Consumed contracts (webhooks, bus messages, provider responses) | Always tolerant: read only the fields used; verify the signature or schema version first |
| Changing a global serializer setting | Never at setup. Record it as direction, applied per contract when it is next touched (natural grain), with the G3.1 N/N-1 rule for rolling deploys |

**5. Home and move rule:**
- While there are ≤4 security rows and no T19b table, AD-n rows live in `cross-cutting.md` and P-n rows in `principles.md`.
- At ≥5 rows, or once the T19b trust-boundary table is written, the rows move to `docs/architecture/security.md`. That page is ≤80 lines, routed by `read_when` (routes, resolvers, consumers, webhooks, queries, auth, crypto), never always loaded, and has one deep link from AGENTS.md.
- IDs stay stable on a move: the old location keeps no copy. Fine-tune applies the same threshold in both directions.

**6. Holes found at setup (settles §13 Q4).** Setup reads; it never probes or exploits. Each finding is one of two classes:

| Class | Test | Goes to | Baseline gets |
|---|---|---|---|
| Exposed hole | Reachable from an untrusted ingress without the check, crosses owner/tenant, or a live secret in the repo or its history | Drafted `security-fix` ticket the user files in a restricted place (private advisory, restricted issue, SECURITY.md channel). Secrets: rotate first | Nothing that describes it. After the fix, D-S5 adds the root cause to the row (SSDF RV.3) |
| Pattern gap | Breaks the rule the team wants, no exploit path found (constant-only raw SQL, entity binding of a type with no sensitive fields, crypto outside the wrapper but correct) | DV-n | DV-n with owner and an **end date**; "until next touch" is not offered for security DV-n |

If setup is unsure, the question asks "exposed or pattern gap?" with **exposed** as the preset.

## Why

- **Generic lines don't help, specific ones are untested.** Generic vulnerability hints didn't fix agent output (SusVibes, https://arxiv.org/abs/2512.03262). Models already bind plain SQL (82%) but fail XSS (15%) and log injection (13%) (Veracode 2026, research-security §1). So rows must carry project tokens (admission test 1). S6 moves into the set because XSS is CWE Top 25 #1 and the worst-measured gap (research-security §2, §5). Log injection is already the T18 row.
- **Each row serves the baseline and the review loop.** It lowers cost during the change: one placement decision per surface instead of re-deriving it. It also lowers cost after the change: cheap review citing AD-n, fewer `security-fix` rounds. It keeps integrity without new tooling: `Checked by` only links runners that already exist (decisions.md "markdown only"; research-security §6).
- **DTO, not strict rejection, carries the security part.** OWASP's mass-assignment fix is DTOs and allow-list binding (https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html). Rejecting unknown fields mostly catches client bugs. RFC 9413 argues for strictness in protocol maintenance (https://www.rfc-editor.org/rfc/rfc9413.html), but consumers should read only what they need (Tolerant Reader, https://martinfowler.com/bliki/TolerantReader.html). Proto3 preserves unknown fields (https://protobuf.dev/programming-guides/proto3/). .NET ignores unmapped members by default and allows `Disallow` from .NET 8 on (https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/missing-members). A global flip at setup would be the rip-and-replace that decisions.md natural grain forbids, and it breaks N/N-1 deploys (G3.1).
- **Exposed holes stay out of the docs.** The baseline is agent context, may be public, and is routed to every reviewer. Writing an exploitable hole there is disclosure. GitHub advisories support private triage and a private fork until the fix ships (https://docs.github.com/en/code-security/security-advisories/working-with-repository-security-advisories/about-repository-security-advisories). This matches the SEC-13 verdict ("critical holes go to a `security-fix` ticket") and C-71/D-S5.
- **End dates on security DV-n** answer SEC-13's critic ("security debt shouldn't wait until next touch"). It also makes "DV-n past end date" readable as an integrity measure (README §How we know it works).
- **Move threshold 4/5** is kept from research-security §9. Five rows plus a trust table no longer fit two shared pages without pushing them over budget (admission test 3).
- **Agent rows dropped:** SEC-11's own gate note is "drop if harness deny rules exist" (research-security §10), and harnesses already treat tool output as data. S7 keeps the part that is project-specific.

## Open conflicts settled

- **Unknown fields strict vs tolerant (§13 Q3, G4.2).** Pick: tolerant + DTO by default, strict as option 2 for own request contracts, never strict on consumed contracts. Why: OWASP puts the security fix in the DTO. Tolerant reader plus N/N-1 make global strictness a breaking change. Natural grain records the as-is setting. This differs from SEC-4's "strict preset".
- **Critical holes: DV-n or `security-fix` ticket (§13 Q4, SEC-13).** Pick: exposed holes always get a restricted ticket and no baseline line. Pattern gaps get a dated DV-n. Why: disclosure risk and SEC-13's verdict. The natural-grain DV-n still covers non-exploitable gaps.

## Assumed from blockers

- **Core and conditional topics per project type:** T19a is core when an edge or datastore is detected, rows are gated per surface, lib/cli gets the reduced set, T19b is conditional, and everything is asked in round 6 (answers/core-and-conditional-topics-per-project-type.md).
- **One rule list or P-n beside AD-n:** P-n stays beside AD-n. If one list wins instead, S2 becomes an AD-n with a Do/Don't example and nothing else changes.
- **Command contract and quality gates:** `Checked by` names an existing runner task with an exit code. Detected analyzers are linked as `mechanical`. A grep counts only if it is already a task (C-54, §13 Q2). Otherwise the check is `judgment`.

## Disagrees with decisions.md

- **Natural grain** says a gap between code and a wanted rule "becomes a dated deviation (DV-n)". This answer exempts exposed security holes: they go to a restricted `security-fix` ticket and get no DV-n. It also drops the "until next touch" option for security DV-n. Both narrow decisions.md; neither overrides it here.

## Needs the user

1. Unknown fields: **tolerant + DTO by default, strict as option 2 (pick)** · strict preset (SEC-4).
2. Exposed holes: **restricted `security-fix` ticket, nothing in the baseline (pick)** · dated DV-n.
3. Security DV-n: **end date required (pick)** · "until next touch" allowed as for other DV-n.
4. Coding-agent rows: **not written; LLM-ingress row only when the product has LLM tool calls (pick)** · SEC-11's two P-n rows.
5. Sixth slot: **raw-HTML sinks or LLM ingress by hits (pick)** · fixed list of the ticket's six areas.

## Falsifier

- **E7:** specific rows give no lower insecure rate than generic lines or no docs. Then SEC-2 fails and T19a drops to conditional. Measure: delivery quality (insecure rate in evals) and cost of change (doc tokens).
- **E1–E5 per row:** a row's fixture passes equally often without the row. Cut it on fine-tune. Measure: deletion test in evals.
- **E2:** tolerant binder + DTO still lets `ownerId`/`status` be set more often than strict. Then flip the preset to strict. Measure: delivery quality.
- **Exposed/pattern split:** the user overturns more than half of setup's "exposed" calls (read from the saved answers file), or a pattern-gap DV-n is exploited before its date (read from post-mortems). Then the test in §6 is wrong. Measures: collaboration and delivery quality.
- **Integrity:** security DV-n past their end date keep growing across fine-tunes. Then end dates are ceremony. Read from the fine-tune drift table.
- **Review:** rows are never cited in review of diffs that touch an ingress or a query over two fine-tunes. Offer them for deletion. Read from verdict records.
