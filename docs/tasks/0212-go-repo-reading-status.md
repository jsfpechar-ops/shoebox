# 0212: Go repository: document reading, part 1 (load, status, failed read)

Status: todo
Ticket: GO-DB-13 | Depends on: 0201, 0208 | Base commit: 0c9c758 | Branch: task/0212-go-repo-reading-status | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Port three worker queries of `packages/db/src/document-reading.ts` to Go under the tenant scope: load a document for reading, set its status, record a failed model call. The Go pipeline port (other area) calls them; the write of a successful reading is 0213.

## 2. Context

- TS source of truth (`packages/db/src/document-reading.ts`, read only), verbatim:
  ```ts
  /** The document (not deleted) with its file and the org's IČO/DIČ; null when absent or another org's. */
  export async function loadDocumentForRead(tx: TenantTx, documentId: string): Promise<DocumentForRead | null> {
      .select({ id: documents.id, orgId: documents.orgId, status: documents.status,
        storagePath: sourceFiles.storagePath, mimeType: sourceFiles.mimeType,
        orgIco: organizations.ico, orgDic: organizations.dic })
      .from(documents)
      .innerJoin(sourceFiles, eq(sourceFiles.id, documents.sourceFileId))
      .innerJoin(organizations, eq(organizations.id, documents.orgId))
      .where(and(eq(documents.id, documentId), isNull(documents.deletedAt)))
      .limit(1);
  /** Sets only the status (e.g. 'extracting' before the model call). */
  export async function setDocumentStatus(tx: TenantTx, documentId: string, status: 'extracting' | 'failed')
  /** Records a failed model call; with `final` the document becomes 'failed'. `error` is a code, never content. */
    await tx.insert(extractionRuns).values({ orgId: failure.orgId, documentId: failure.documentId,
      stage: 'extract', method: 'llm', ok: false, model: failure.model,
      promptVersion: failure.promptVersion, attempt: failure.attempt, error: failure.error });
    if (failure.final) { await tx.update(documents).set({ status: 'failed' })
        .where(and(eq(documents.id, failure.documentId), eq(documents.orgId, failure.orgId))); }
  ```
  (Lines joined for length; the logic is exact.)
- `extraction_runs` (0006): `org_id, document_id, stage text check in (split,classify,extract,categorize), method field_source, model text, prompt_version text, attempt smallint not null default 1, ok boolean not null, error text, created_at`.
- Go differences (deliberate, list them in the report): the org always comes from `tx.OrgID()` (no org parameter, so it cannot differ from the scope); every query also filters `org_id = tx.OrgID()`; `error` must match `^[a-z0-9_.:-]{1,64}$` (a code, never content, rule 4) else `ErrBadErrorCode`; `attempt` must be 1..32767.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/db/reading/reading.go | create | the three functions |
| backend/internal/db/reading/reading_test.go | create | `//go:build dbtest` |

No other file may change.

## 4. Steps

1. `reading.go`:
   ```go
   package reading

   type DocumentForRead struct {
   	ID, OrgID, Status, StoragePath, MimeType string
   	OrgICO, OrgDIC                           *string
   }
   type FailedRead struct {
   	DocumentID, Model, PromptVersion string
   	Attempt                          int
   	Error                            string // a code, never content
   	Final                            bool
   }
   var ErrBadStatus = errors.New("reading: status must be extracting or failed")
   var ErrBadErrorCode = errors.New("reading: error must be a short code")
   var ErrBadAttempt = errors.New("reading: attempt out of range")

   func LoadDocumentForRead(ctx context.Context, tx *db.TenantTx, documentID string) (DocumentForRead, bool, error)
   func SetDocumentStatus(ctx context.Context, tx *db.TenantTx, documentID string, status dbenum.DocumentStatus) error
   func RecordFailedRead(ctx context.Context, tx *db.TenantTx, f FailedRead) error
   ```
   `LoadDocumentForRead`: one query as the TS join plus `and d.org_id = $2`; ok=false for a non-UUID id or no row. `SetDocumentStatus`: only `DocumentStatusExtracting` or `DocumentStatusFailed`, else `ErrBadStatus`; `update documents set status = $1::document_status where id = $2 and org_id = $3`. `RecordFailedRead`: validate, insert the run (`stage 'extract'`, `method 'llm'`, `ok false`), then if `Final` the status update; both in the caller's transaction.
2. `reading_test.go` (package `reading_test`): seed org R1 and R2 (`dbtest.SeedOrg`, ids prefixed `b2b2b2b2-0000-4000-8000-`, org R1 with `ico '12345678'` set via `dbtest.Exec`), a source file and document in each (as in brief 0211 §4 step 3, `status 'received'`). Cases, all through `d.WithTenant`:
   - R1 scope: `LoadDocumentForRead(docR1)` → ok, `OrgICO == "12345678"`, storage path and mime as seeded; `LoadDocumentForRead(docR2)` → ok=false.
   - `SetDocumentStatus(docR1, Extracting)` → status `extracting` (check with `dbtest.Query1`); `SetDocumentStatus(docR1, Ready)` → `ErrBadStatus`; R1 scope `SetDocumentStatus(docR2, Failed)` → nil error and docR2 unchanged.
   - `RecordFailedRead{docR1, "claude-haiku-5-5", "p1", 1, "timeout", false}` → one run row `ok=false error='timeout'`, status unchanged; again with `Final: true`, attempt 2 → status `failed`, two runs.
   - `Error: "Faktura č. 123 obsahuje..."` → `ErrBadErrorCode`, no row written; `Attempt: 0` → `ErrBadAttempt`.
3. Run §6.

## 5. Do not touch

`packages/db/src/document-reading.ts` (read only), the scopes, migrations. Rules 3 and 4.

## 6. Commands

1. `cd backend && go vet ./... 2>&1 | tail -30`
2. Local DB per the test-map row `backend/internal/db`, then `cd backend && go test -tags dbtest -count=1 ./internal/db/reading/ 2>&1 | tail -30` → ok

## 7. Acceptance

- [ ] All cases pass; the report lists the three deliberate differences from TS

## 8. Stop and ask

Stop if: the TS excerpt differs from the file; a seed insert fails; 25 tool calls.

## 9. Report

`docs/tasks/0212-report.md` (600 tokens max), as in 0200. Set `Status: review`.

## Risk list

`backend/internal/db/reading/reading.go`.

## Owner steps

None.
