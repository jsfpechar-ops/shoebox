# 0189: Queue compatibility decision: Go on the pg-boss tables, or a new queue

Status: todo
Ticket: GO-29 | Depends on: 0180, 0181 | Base commit: 0374ca9 | Branch: task/0189-go-queue-decision | PR base: main
Executor: Sonnet 5.5 (reason: architecture decision across two codebases with a live schema; no vector can tell the executor the answer; see choosing-the-executor, owner request) | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Decide, with evidence from the installed pg-boss source and a real schema dump, whether the Go worker (a) reads and then owns the existing `pgboss` Postgres schema (default), (b) uses a new Go-native queue, or (c) keeps TypeScript pg-boss for scheduling only. Produce the schema snapshot and the exact SQL semantics that briefs 0190, 0191, 0247 and 0248 implement. No Go code in this brief.

## 2. Context

- Today: `apps/worker/src/worker.ts` starts `new PgBoss({ connectionString: serviceUrl, schema: 'pgboss' })` (pg-boss `12.35.1`, `apps/worker/package.json`); `registry.ts` creates a dead-letter queue `<name>.dlq` then the queue with `{deadLetter, retryLimit: 4, retryDelay: 30, retryBackoff: true, retryDelayMax: 3600}` (`DEFAULT_RETRY`), enqueues tenant jobs with `boss.send(name, data, { id: jobIdFromKey(key), singletonKey: key })` and system jobs with `boss.send(name, data)`, works queues with `boss.work(name, { pollingIntervalSeconds: 2, batchSize: 1 }, handler)`, and schedules crons with `boss.schedule(name, cron, {}, { tz: 'Europe/Prague' })`. Attempt number in handlers is `job.retryCount + 1`.
- ADR-003: pg-boss, idempotency key, DLQ, revisit above ~50 jobs/s; worker is a Cloud Run worker pool with one instance. Plan gate G3: the Go worker runs in shadow for one week, G4 cut-over with rollback.
- Constraints to weigh: (1) shadow mode must read jobs without claiming, locking or changing any row of production queues; (2) during cut-over exactly one runtime may claim jobs; (3) rollback to TypeScript pg-boss must work with the same tables, so Go must never run pg-boss migrations nor change `pgboss.version`; (4) the web app enqueues through TypeScript pg-boss until its own API moves to Go (that is another area; assume the web keeps enqueuing for now); (5) no new dependency without an owner line (hard rule 7), the database driver comes from the DB-layer area (`database/sql` with a registered driver); (6) no real documents or customer data in any dump or fixture.
- Options to compare in a table (criteria: shadow safety, cut-over risk, rollback, features lost: priorities, singleton policies, retry/backoff, DLQ, cron, maintenance (expire, archive, delete), tracing metadata; effort in briefs; dependency count): A Go consumer and producer on the pg-boss schema (default, per the owner's instruction), B new Go-native queue table with a one-time job drain, C TypeScript pg-boss kept as scheduler only.

## 3. Files

| Path | Action | What |
|---|---|---|
| docs/tasks/0189-decision.md | create | the decision document (structure in step 3) |
| testdata/pgboss/schema-12.35.1.sql | create | schema-only dump of the pgboss schema as created by pg-boss 12.35.1 (no data) |
| testdata/pgboss/README.md | create | 5 lines: how the dump was produced, version, "never restore into production" |

No other file may change.

## 4. Steps

1. Locate the source: `ls node_modules/pg-boss/dist 2>&1 | tail -20`. If pg-boss is not installed, STOP and ask the owner to run `pnpm install` (do not install it yourself). Read only the files that contain the SQL builders (`plans` file) and the version/migration file; use `grep -n` to find `fetch`, `completeJobs`, `failJobs`, `retry`, `createQueue`, `insertJob`, `schedule`, `expire`, `archive`, `deleteJobs`, `version`, then read ranges.
2. Produce the schema dump: if `which postgres pg_ctl docker` finds a local Postgres 17, create a throw-away database, run a 10-line Node script (kept in the scratchpad, not committed) that starts pg-boss 12.35.1 with schema `pgboss`, creates one queue with a DLQ, sends one job, and stops; then `pg_dump --schema-only --schema=pgboss --no-owner`. If no Postgres is available, write the DDL by hand from the migration source, mark the file header `-- DERIVED FROM SOURCE, NOT DUMPED` and list this in the report as unverified.
3. Write `docs/tasks/0189-decision.md` (at most 250 lines) with exactly these sections: (a) Decision (one paragraph, default A unless the evidence kills it); (b) Option table (§2); (c) Schema facts: tables, columns that matter, job states and their order, the partitioning of the job table, unique indexes that implement `singletonKey` and `id` idempotency; (d) The SQL of each operation as pg-boss runs it, copied and trimmed: create queue, send (with id and singletonKey, conflict behaviour), fetch (claim with `FOR UPDATE SKIP LOCKED`, state change, `retry_count` handling), complete, fail (retry vs dead letter, backoff formula incl. `retryDelayMax`), expire of stuck active jobs, archive and delete, schedule and the cron monitor; (e) What Go must NOT do (migrations, `pgboss.version`, creating queues with different options than `DEFAULT_RETRY`, touching jobs it did not claim); (f) Shadow-mode read recipe: the exact read-only SELECTs 0190 implements, and how a shadow runner avoids reading a job the TypeScript worker is mid-way through (state and `started_on` rules); (g) Cut-over recipe: how to stop TypeScript pg-boss gracefully, how to prove no active job remains, how Go takes over maintenance and cron; (h) Rollback recipe; (i) Trace metadata: whether pg-boss v12 has a column for `traceparent`, else say traceparent travels in `data._tp` (an owner question, since payloads are strict ids-only); (j) Proposed `decisions.md` line (for the orchestrator to paste, you do not edit decisions.md); (k) Open questions for the owner.
4. Run §6 (docs lint only). Do not write Go.

## 5. Do not touch

All of `apps/`, `packages/`, `backend/`, `docs/context/` (the orchestrator pastes the decision line). Never print or store production data. No `pnpm install`.

## 6. Commands

- `python3 scripts/context_lint.py 2>&1 | tail -30`

## 7. Acceptance

- [ ] Decision document has sections (a) to (k) and cites the pg-boss source file and line range for every SQL block in (d)
- [ ] Schema file exists; header states dumped or derived; no data rows
- [ ] Report states whether pg-boss source was available and whether Postgres was available

## 8. Stop and ask

Stop if: pg-boss source is missing (ask the owner to install); the source contradicts §2 (e.g. no singletonKey index): write what you found as the decision and mark option A `at risk`; any dump would contain data; 25 tool calls.

## 9. Report

`docs/tasks/0189-report.md`, 600 tokens max, as in 0100, plus the chosen option and the three riskiest SQL differences found.

## Risk list

`docs/tasks/0189-decision.md` and `testdata/pgboss/schema-12.35.1.sql`: every later queue brief trusts them. The reviewer verifies (d) against the pg-boss source.

## Owner steps

1. If the executor stops because pg-boss is not installed: in a terminal at the repo root run `pnpm install`, then tell the orchestrator "go on".
2. After review, read section (k) of the decision document and answer each question in one line in the chat.
