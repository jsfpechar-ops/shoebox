# 0240: Shadow-mode design for gate G3: capture, replay, compare (design document)

Status: todo
Ticket: GO-40 | Depends on: 0189, 0198 | Base commit: 0374ca9 | Branch: task/0240-go-shadow-design | PR base: main
Executor: Sonnet 5.5 (reason: design that must stay safe against a live production queue and must be checked against pg-boss retention behaviour; owner asked for Sonnet on the shadow design) | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Write the shadow-mode design the briefs 0241 to 0246 and 0249 implement, and settle the open details (retention race, thresholds, privacy) against the decision of 0189. Shadow mode must never touch a production row: the only table the Go shadow process may write is `shadow_results`.

## 2. Context

- Gate G3 (docs/tasks/go-migration-plan.md): "Go worker processes the queue in shadow mode for one week with identical results". Rule 8/4 and hard rule 3 (every new table has `org_id`, RLS and an RLS test).
- Proposed design (the executor reviews it, fixes what the evidence breaks, and records every change):
  1. **Capture (TypeScript, 0242):** when env `SHADOW_CAPTURE=1`, the TS `doc.extract` handler, right before `store.save`, inserts one row into `shadow_inputs` (org_id, document_id, job_id, attempt, `extraction` = the parsed proto extraction JSON, `expected` = the `ReadingWrite` it is about to save without the `run` block). Off by default; failure to capture is logged with an `errorCode` and never fails the job.
  2. **Copy of the job:** the shadow runner (Go, 0244) reads completed `doc.extract` jobs of the real queue through the read-only `queue.Reader` (0190), parses each payload with `pipeline.ParseDocumentStagePayload`, recomputes `JobIDFromKey(IdempotencyKey({orgId,"doc.extract",documentId,1}))` and compares it with the real job id (this validates 0180 and 0181 on production data), then loads the matching `shadow_inputs` row.
  3. **Dry run:** the runner calls the real `docextract.Reader` (0197) with a replay `Extractor` that returns the captured extraction (no model call, no cost, no nondeterminism), the real Go rules and checks; it has no `Store`, no blob store and no queue producer in scope, and its database role can only SELECT from `shadow_inputs` and `pgboss.job`/`pgboss.archive`, and INSERT into `shadow_results`.
  4. **Compare (0245):** Go output vs `expected`, canonical JSON, differences recorded as paths and kinds only (never values: values are document content).
  5. **Verdict (0246):** `cmd/shadowreport` computes G3.
  6. The live model call of Go is not part of G3 (that is G2, `pnpm eval` parity). State this in the document and why.
- Questions the executor must answer from evidence: (a) pg-boss retention: how long do `completed` jobs stay in `job` before moving to `archive`, and is the runner's polling interval (default 60 s) safe? (b) what if the TS worker retried: capture row per attempt or only the one saved (default: only the saved one, unique on `job_id`); (c) thresholds for G3 (defaults: span of at least 7 days between the first and last result; at least `--min-jobs` documents (owner sets, default 50); zero `mismatch`, `go_error`, `key_mismatch`, `payload_invalid`; `missing_input` at most 1 %); (d) retention of `shadow_inputs` and `shadow_results` (default 14 days after the verdict, purge command in 0246); (e) is `expected`/`extraction` PII under the privacy rules (yes: same class as `document_fields`; RLS service-only, EU DB, purge); (f) what the runner does when the Go reader panics (record `go_error`, continue); (g) idempotency: unique `(job_id, runner_version)` so re-running is safe.
- Table sketches (final DDL is 0241): `shadow_inputs(id, org_id, document_id, job_id, extraction jsonb, expected jsonb, created_at)` unique `(job_id)`; `shadow_results(id, org_id, document_id, job_id, runner_version text, outcome text check in ('identical','mismatch','missing_input','payload_invalid','key_mismatch','go_error'), diff_paths text[], go_duration_ms int, job_completed_on timestamptz, created_at)` unique `(job_id, runner_version)`.

## 3. Files

| Path | Action | What |
|---|---|---|
| docs/tasks/0240-design.md | create | the design (at most 200 lines): sections Purpose, Data flow (ASCII), Tables (final column list for 0241), Safety invariants (each with the test that enforces it, by brief number), Thresholds, Retention and privacy, Failure modes, Changes to this proposal, Open owner questions |

No other file may change.

## 4. Steps

1. Read `docs/tasks/0189-decision.md` sections (c) (d) (f) and `docs/tasks/0190-go-queue-reader.md`. Read nothing else except the files named in §2.
2. Verify questions (a) to (g) of §2 against the decision document and, for (a), against pg-boss source if `node_modules/pg-boss` exists (grep `archive`, `deleteAfter`, `retention`).
3. Write `docs/tasks/0240-design.md`. The "Safety invariants" section lists at least: S1 the shadow DB role cannot write any table except `shadow_results` (test in 0243); S2 shadow mode refuses to start the live worker (test in 0198); S3 the runner has no import of `docextract.Store`, `blobstore` or `queue.Queue` (a Go test in 0244 parses the package imports); S4 diffs carry paths, never values (test in 0245); S5 TS capture cannot fail a job (test in 0242); S6 no real data in fixtures.
4. Run §6.

## 5. Do not touch

Everything except the new file. Do not write code or SQL beyond the table sketches.

## 6. Commands

- `python3 scripts/context_lint.py 2>&1 | tail -30`

## 7. Acceptance

- [ ] The design contains answers (a) to (g) with evidence or `unverified`
- [ ] Final column list for both tables is present (0241 copies it)
- [ ] Every safety invariant names the brief and test that enforces it

## 8. Stop and ask

Stop if: pg-boss retention makes completed jobs unreadable within the polling interval (then propose a shorter interval or reading `archive`, and mark it `owner decision`); the TS handler cannot capture without a behaviour change (report it); 25 tool calls.

## 9. Report

`docs/tasks/0240-report.md`, 600 tokens max, as in 0100.

## Risk list

`docs/tasks/0240-design.md` (the whole shadow safety argument).

## Owner steps

1. Read the "Open owner questions" section of `docs/tasks/0240-design.md`.
2. Answer each in one line in the chat: especially the G3 thresholds (minimum number of documents, allowed share of missing captures) and that document data copied into the shadow tables for 14 days is acceptable.
