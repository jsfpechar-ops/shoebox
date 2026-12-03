# 0196: Go doc.extract handler: control flow, status changes, retry vs final failure

Status: todo
Ticket: GO-36 | Depends on: 0182, 0192, 0194 | Base commit: 0374ca9 | Branch: task/0196-go-docextract-handler | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Port the control flow of `apps/worker/src/doc-extract/handler.ts` to `backend/internal/docextract/handler.go`: load, skip when not `received`/`extracting`, set `extracting`, fetch the file, read, save; re-throw on non-final attempts so the queue retries, record the failure on the final attempt. The reading itself (LLM, parse, checks) is injected, so this brief needs no network.

## 2. Context

- TypeScript source `apps/worker/src/doc-extract/handler.ts` (lines 55 to 169; read them). Behaviour:
  1. `doc = load(tx, documentId)`; null: return (no error).
  2. status not `received` and not `extracting`: return (already read or failed).
  3. `final = attempt >= DEFAULT_RETRY.retryLimit + 1` (= attempt 5).
  4. `setStatus(tx, id, 'extracting')`.
  5. mime type unsupported: `fail(tx, {..run, error: 'unsupported_type', final: true})` and return (no retry).
  6. `blobs.get(doc.storagePath)` throws: error code `storage` (see `onError`).
  7. reading step throws or the save throws: `onError(error, code)`. `onError`: if not final re-throw (queue retries) else `fail(tx, {orgId, documentId, model, promptVersion, attempt, error: code, final: true})` and return.
  - Error codes: `http_<status>` for an upstream HTTP error, `parse` for any error after the model answered, `storage`, `error` otherwise; never the message.
- Go design (package `docextract`), everything injected:

```go
type Doc struct { ID, OrgID, Status, MimeType, StoragePath string; OrgICO, OrgDIC *string }
type FailedRead struct { OrgID, DocumentID, Model, PromptVersion string; Attempt int; Error string; Final bool }
type Store[Tx any] interface {
    Load(ctx context.Context, tx Tx, documentID string) (*Doc, error)
    SetStatus(ctx context.Context, tx Tx, documentID string, s pipeline.Status) error
    Save(ctx context.Context, tx Tx, w ReadingWrite) error
    Fail(ctx context.Context, tx Tx, f FailedRead) error
}
type Reader interface {                // 0197 implements it
    Supports(mediaType string) bool
    Read(ctx context.Context, doc Doc, file []byte, attempt int) (ReadingWrite, error) // error has Code() string
    Model() string
    PromptVersion() string
}
```
`ReadingWrite{OrgID, DocumentID string; Status pipeline.Status; Patch DocumentPatch; VATSummary []VATSummaryRow; Fields []FieldRow; Validations []ValidationRow; Run RunRecord}` and `RunRecord{Model, PromptVersion string; Attempt int; InputTokens, OutputTokens, CacheReadTokens, CacheWriteTokens, LatencyMs int64}`; `ValidationRow` is defined by the validation-port area ("package validation ported"): for this brief declare `type ValidationRow = validation.Row` ONLY if `backend/internal/validation` exists, else define a local `ValidationRow struct{ Code, Severity string }` with the comment `TODO: replace by validation.Row` and report it.
- Wiring to the registry (0192): `var DocExtractJob = worker.TenantJob{Name: "doc.extract", Version: 1, Retry: pipeline.DefaultRetry, Parse: ...}` where `Parse` uses `pipeline.ParseDocumentStagePayload` and returns a value implementing `worker.TenantPayload` (`GetOrgID`, `GetEntityID` = documentId); `func NewHandler[Tx any](s Store[Tx], blobs BlobGetter, r Reader) worker.TenantHandler[Tx]`; `BlobGetter interface{ Get(ctx, path string) ([]byte, error) }` (satisfied by `blobstore.BlobStore`).

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/docextract/handler.go | create | `Store`, `Reader`, `Doc`, `FailedRead`, `ReadingWrite`, `RunRecord`, `DocExtractJob`, `NewHandler` |
| backend/internal/docextract/handler_test.go | create | tests with fakes |

No other file may change.

## 4. Steps

1. Test first (fake store records calls in order): (a) load returns nil: nothing else called, nil error; (b) status `ready`/`failed`/`needs_review`: nothing called; (c) happy path from `received`: calls in order Load, SetStatus(extracting), Read, Save; `Reader.Read` gets the bytes from the blob fake and `attempt`; (d) status `extracting` is also processed; (e) unsupported mime: SetStatus then Fail(error `unsupported_type`, Final true), no Get, nil error; (f) blob error on attempt 1: handler returns an error and Fail is not called; on attempt 5: Fail with `storage`, nil error; (g) `Read` error with `Code()` `http_429` on attempt 2 returns error, on attempt 5 Fail `http_429`; error without Code: `error`; (h) `Save` error on attempt 5: Fail with the code; (i) `Parse` of a payload with extra key fails; of a valid payload yields orgID/documentID.
2. Implement handler.go until it passes; do not edit the test.
3. Run §6 (including `-race`).

## 5. Do not touch

`apps/`, `packages/`, `internal/worker` (use only), blob and store implementations (other areas). Hard rule 4: no document content in errors.

## 6. Commands

- `cd backend && go test ./internal/docextract/... 2>&1 | tail -30`
- `cd backend && go test -race ./internal/docextract/... 2>&1 | tail -30`
- `cd backend && go vet ./... 2>&1 | tail -30`

## 7. Acceptance

- [ ] All tests pass
- [ ] The attempt-5 boundary is tested at 4 and 5
- [ ] Error text of the fake errors never reaches `FailedRead.Error` (asserted)

## 8. Stop and ask

Stop if: an excerpt is not found verbatim; a test or vector fails twice; a vector looks like a TypeScript bug (report it, never make Go differ silently); a new dependency seems needed; a file outside §3 needs a change; 25 tool calls.

## 9. Report

`docs/tasks/0196-report.md`, 600 tokens max, as in 0100.

## Risk list

`backend/internal/docextract/handler.go` (retry and failure recording decide whether a document is lost or stuck).

## Owner steps

None.
