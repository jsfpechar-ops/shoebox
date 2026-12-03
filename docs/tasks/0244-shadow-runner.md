# 0244: Go shadow runner: read completed jobs, replay captured extraction, compare, record

Status: todo
Ticket: GO-44 | Depends on: 0243, 0245, 0197, 0181, 0180 | Base commit: 0374ca9 | Branch: task/0244-shadow-runner | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Build the shadow runner loop and the `cmd/shadow` binary. For each completed `doc.extract` job it validates the payload and the job id, replays the captured extraction through the real Go reader, compares with TypeScript's saved rows and inserts one result row. It cannot write anything else.

## 2. Context

- Design: `docs/tasks/0240-design.md` (Data flow, Safety invariants, Failure modes). Read those sections. Comparator: 0245 `shadow.Compare(expected, got json.RawMessage) []string` (paths).
- Per job (outcome precedence): payload does not parse: `payload_invalid`; `JobIDFromKey(IdempotencyKey(orgId,"doc.extract",documentId,1)) != job.ID`: `key_mismatch`; no `shadow_inputs` row: `missing_input`; reader error or panic (recover): `go_error`; else `Compare`: empty: `identical`, else `mismatch` with the paths. `GoDurationMs` measured around `Read`. Insert with `RunnerVersion` = build constant `runnerVersion` (string, bumped by hand when Go logic changes).
- Replay extractor: `type replayExtractor struct{ x extraction.ProtoExtraction; model string }` implementing `docextract.Extractor`; `Extract` returns the stored extraction and ignores the file; the runner passes an empty file and a media type that `Supports` accepts. `Doc` for `Read` is built from the input (`ID`, `OrgID`). `OrgICO` and `OrgDIC` are not captured, so checks that need them run without them: this is a known limitation, state it in the report; if `docs/tasks/0240-design.md` decided to capture them, follow the design.
- Expected shape: `Expected` = JSON of `ReadingWrite` without `run`; the runner marshals the Go `ReadingWrite` the same way (same field tags) with `Run` zeroed before comparing.
- Loop: every `SHADOW_POLL` (default 60 s, from env) fetch `CompletedJobs(after=cursor, limit=100)`, process, advance the cursor to the last `completed_on`; log per job only `jobId`, `documentId`, `orgId`, `outcome`, `durationMs`; never diffs values.
- `cmd/shadow/main.go`: requires `SHOEBOX_MODE=shadow` (else exits 2 with a message: mirror of the guard in 0198) and `SHADOW_DATABASE_URL`; health endpoint of 0193 on `PORT`.
- Invariant S3 (test `imports_test.go`): parse every non-test `.go` file of `internal/shadow` and `cmd/shadow` with `go/parser` and fail when (a) a file imports a path ending in `/blobstore` or uses the selector `docextract.Store`, or (b) any selector expression is one of `queue.New`, `queue.Queue`, or a method call named `Complete`, `Fail`, `Send`, `Fetch`, `EnsureQueue`. Importing `queue` for the read-only `JobRow` type is allowed.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/shadow/runner.go | create | `Runner`, `Process`, `replayExtractor`, `runnerVersion` |
| backend/internal/shadow/runner_test.go | create | tests with a fake `DB` |
| backend/internal/shadow/imports_test.go | create | S3 test |
| backend/cmd/shadow/main.go | create | binary entry |

No other file may change.

## 4. Steps

1. Test first with a fake `shadow.DB`: one test per outcome (`payload_invalid` with an extra payload key; `key_mismatch` with a wrong job id; `missing_input`; `go_error` via a reader fake that panics; `identical`; `mismatch` with a changed total giving a non-empty path list); cursor advances; the same job twice yields one insert (the fake enforces the unique key); the log output contains `outcome` and no field value; `imports_test.go` as in §2.
2. Implement until it passes; do not edit tests. `main.go` is thin; a test that `SHOEBOX_MODE=live` exits 2.
3. Run §6.

## 5. Do not touch

`apps/`, `packages/`, `internal/docextract` (use only), the live worker `cmd/worker`.

## 6. Commands

- `cd backend && go test ./internal/shadow/... 2>&1 | tail -30`
- `cd backend && go build -o /dev/null ./cmd/shadow 2>&1 | tail -30`
- `cd backend && go vet ./... 2>&1 | tail -30`

## 7. Acceptance

- [ ] All outcomes tested; S3 test passes
- [ ] `go build ./cmd/shadow` passes
- [ ] No reference to `Complete`, `Fail`, `Send`, `Fetch`, `blobstore`, `Store` in non-test shadow sources (grep output in the report)

## 8. Stop and ask

Stop if: an excerpt is not found verbatim; a test or vector fails twice; a vector looks like a TypeScript bug (report it, never make Go differ silently); a new dependency seems needed; a file outside §3 needs a change; 25 tool calls.

## 9. Report

`docs/tasks/0244-report.md`, 600 tokens max, as in 0100, plus the known limitation about org identifiers.

## Risk list

`backend/internal/shadow/runner.go` (the S3 safety test must stay meaningful: reviewer reads it).

## Owner steps

None.
