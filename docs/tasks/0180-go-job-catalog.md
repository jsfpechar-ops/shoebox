# 0180: Go job catalog and strict payloads (port of packages/pipeline jobs, part 1)

Status: todo
Ticket: GO-20 | Depends on: 0100 | Base commit: 0374ca9 | Branch: task/0180-go-job-catalog | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Port the job names, name check, default retry policy, dead-letter name and the strict `doc.*` stage payload to Go in `backend/internal/pipeline`, proven against a snapshot generated from the TypeScript source. This is the vocabulary every Go worker brief uses; it must not drift from `packages/pipeline`.

## 2. Context

- Rule 10 of 03 §3.1: names are canonical; payloads carry ids only (never document content); unknown payload keys are rejected (zod `strictObject`).
- Style of 0101/0103: TypeScript is the source, a committed JSON snapshot is the contract, a TS test fails when the snapshot is stale, the Go test replays it. Regenerate with `GEN_SNAPSHOT=1 pnpm --filter @shoebox/pipeline test -- jobs-snapshot`.
- zod 4 `z.uuid()` rules decide what a valid UUID is; the probes below are the truth, the Go regex must satisfy all of them (case-insensitive hex, version nibble 1 to 8, variant 8/9/a/b; nil and max UUID also accepted by zod 4: check with the probes).
- Snapshot `testdata/pipeline-jobs-v1.json`: `{ "version": 1, "jobNames": [...], "families": [...], "cronTimeZone": "...", "defaultRetry": {...}, "heartbeat": {"name","cron","retryLimit"}, "nameProbes": [{"name","ok"}], "payloadProbes": [{"payload": <json>, "valid": bool}] }`.
- nameProbes (write exactly these): `doc.split` true, `ops.heartbeat` true, `bank.poll` true, `bank.a.b` true, `bank.` false, `Bank.poll` false, `bank.A` false, `foo.bar` false, `doc.unknown` false, `` (empty) false.
- payloadProbes (write exactly these): valid `{orgId: U1, documentId: U2}`; invalid: missing documentId; extra key `{orgId,documentId,x:1}`; `orgId: "not-a-uuid"`; `documentId: 5`; `[]`; `null`. U1=`11111111-1111-4111-8111-111111111111`, U2=`22222222-2222-4222-8222-222222222222`. Also valid: U1 uppercased.

Excerpt, `packages/pipeline/src/jobs.ts` (canonical names, 03 §3.1; the Go list must equal this, in this order):

```ts
export const JOB_NAMES = [
  'doc.split','doc.classify','doc.link_supporting','doc.extract','extract.llm','extract.llm_escalated',
  'extract.learn_hints','doc.validate','validate.registry_retry','validate.scope','validate.catalog_upgrade',
  'doc.categorize','ingest.item.process','ingest.expand','ingest.bundle.assemble','ingest.rescan',
  'ingest.cleanup','email.received','email.render_body','expected.sweep','import.spreadsheet.parse',
  'import.spreadsheet.run','ledger.rebuild_document','ledger.rebuild_transaction','ledger.rebuild_org',
  'ledger.verify','vat.period.evaluate','vat.filing.generate','vat.workbook.generate','vat.amendment.detect',
  'podklady.generate','obligations.generate','obligations.nightly','notifications.evaluate',
  'notifications.digest','notifications.urgent',
] as const;
export const JOB_FAMILIES = ['bank', 'package', 'retention', 'privacy', 'ops'] as const;
const FAMILY_MEMBER_RE = /^(bank|package|retention|privacy|ops)\.[a-z][a-z0-9_]*(\.[a-z][a-z0-9_]*)*$/;
export function isJobName(name) { return JOB_NAMES.includes(name) || FAMILY_MEMBER_RE.test(name); }
export const CRON_TIME_ZONE = 'Europe/Prague';
export const DEFAULT_RETRY = { retryLimit: 4, retryDelaySeconds: 30, retryBackoff: true, retryDelayMaxSeconds: 3600 };
export function deadLetterName(name) { return `${name}.dlq`; }
export const documentStagePayload = z.strictObject({ orgId: z.uuid(), documentId: z.uuid() });
export const opsHeartbeatJob = defineSystemJob({ name: 'ops.heartbeat', payload: z.strictObject({}), cron: '* * * * *', retry: { retryLimit: 0 } });
```

## 3. Files

| Path | Action | What |
|---|---|---|
| packages/pipeline/test/jobs-snapshot.test.ts | create | builds the snapshot object from `src/jobs.ts`; if env `GEN_SNAPSHOT=1` writes `testdata/pipeline-jobs-v1.json`, else deep-equals the committed file |
| testdata/pipeline-jobs-v1.json | create | generated, committed |
| backend/internal/pipeline/jobs.go | create | `JobName`, `JobNames`, `IsJobName`, `CronTimeZone`, `RetryPolicy`, `DefaultRetry`, `DeadLetterName`, `IsUUID`, `DocumentStagePayload`, `ParseDocumentStagePayload` |
| backend/internal/pipeline/jobs_test.go | create | replays the snapshot |

No other file may change.

## 4. Steps

1. Create the TS sync test. It imports `JOB_NAMES, JOB_FAMILIES, CRON_TIME_ZONE, DEFAULT_RETRY, opsHeartbeatJob, isJobName, documentStagePayload` from `../src/jobs`, builds the object of §2 (probe `valid` computed with `documentStagePayload.safeParse`, `ok` with `isJobName`; the probe lists are fixed literals), and compares or writes as §2 says. Run it with `GEN_SNAPSHOT=1` once, then without. Commit message `0180 step 1`.
2. Create `backend/internal/pipeline/jobs.go`, package `pipeline`, stdlib only. Signatures exactly:
   - `type JobName string`; `var JobNames = []JobName{...}` (the 36 names, same order); `const CronTimeZone = "Europe/Prague"`.
   - `func IsJobName(s string) bool` (list membership or family regexp `^(bank|package|retention|privacy|ops)\.[a-z][a-z0-9_]*(\.[a-z][a-z0-9_]*)*$`).
   - `type RetryPolicy struct{ RetryLimit, RetryDelaySeconds int; RetryBackoff bool; RetryDelayMaxSeconds int }`; `var DefaultRetry = RetryPolicy{4, 30, true, 3600}`.
   - `func DeadLetterName(n JobName) string` returns `string(n)+".dlq"`.
   - `func IsUUID(s string) bool` (regexp as in §2).
   - `type DocumentStagePayload struct { OrgID string (json tag "orgId"); DocumentID string (json tag "documentId") }` and `func ParseDocumentStagePayload(raw []byte) (DocumentStagePayload, error)`: `json.Decoder` with `DisallowUnknownFields`, both fields required (use `map[string]json.RawMessage` first to detect missing/non-string), both `IsUUID`; a trailing second JSON value is an error. Errors never contain the input bytes.
3. Create `jobs_test.go`: load `../../../testdata/pipeline-jobs-v1.json`; assert `JobNames` equals `jobNames`, `CronTimeZone`, `DefaultRetry`, and for every probe `IsJobName`/`ParseDocumentStagePayload` agree with `ok`/`valid`; print `probes: N`. Implement until it passes; do not edit the test after it passes.
4. Run §6.

## 5. Do not touch

`apps/`, other `packages/`, `packages/pipeline/src` (read only), rule values. Hard rule 1: no float. No dependency.

## 6. Commands

- `pnpm --filter @shoebox/pipeline test -- jobs-snapshot 2>&1 | tail -30`
- `pnpm --filter @shoebox/pipeline typecheck 2>&1 | tail -30`
- `cd backend && go test ./internal/pipeline/... 2>&1 | tail -30`
- `cd backend && go vet ./... 2>&1 | tail -30`

## 7. Acceptance

- [ ] TS sync test fails if `jobs.ts` changes without regenerating the snapshot (show by report: you did not need to prove it by editing source)
- [ ] Go replays 100 % of probes, log shows `probes: N`
- [ ] `JobNames` has 36 entries equal to the snapshot
- [ ] nofloat test passes; go.mod unchanged

## 8. Stop and ask

Stop if: an excerpt is not found verbatim; a test or vector fails twice; a vector looks like a TypeScript bug (report it, never make Go differ silently); a new dependency seems needed; a file outside §3 needs a change; 25 tool calls.

## 9. Report

`docs/tasks/0180-report.md`, 600 tokens max, as in 0100.

## Risk list

`backend/internal/pipeline/jobs.go` (job names and retry policy are the contract with the live queue).

## Owner steps

None.
