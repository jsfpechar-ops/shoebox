# 0186: Go BlobStore interface and path rules (platform storage, part 1)

Status: todo
Ticket: GO-26 | Depends on: 0100 | Base commit: 0374ca9 | Branch: task/0186-go-blobstore-paths | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Port the storage path builders and validators and the `BlobStore` interface to Go, proven against a TypeScript-generated vector file, so Go can never write outside `org/{uuid}/` (storage RLS keys on that prefix).

## 2. Context

- ADR-004: layout `org/{org_id}/files/{sha256}` (content addressed), `org/{org_id}/eml/{message_id}.eml`, `org/{org_id}/exports/...`, `org/{org_id}/filings/...`; bucket `org-files`; signed download URL default 300 s, maximum 604800 s; errors never carry a path.
- TypeScript source `packages/platform/src/blob-store/blob-store.ts` (read it fully, 134 lines; it is the spec). Key rules: `UUID_RE=^[0-9a-f]{8}-...-[0-9a-f]{12}$` (lowercase only, no version check), `SHA256_RE=^[0-9a-f]{64}$`, `SEGMENT_RE=^(?!\.{1,2}$)[A-Za-z0-9._-]{1,255}$`; kinds `files|eml|exports|filings`; `orgIdOfPath` returns the org id or null; `files` paths have exactly one segment (a sha256); `assertTtl` requires an integer 1..604800; error codes `invalid_path|invalid_ttl|not_found|forbidden|upstream`; message `blob-store: <op> failed (<code>[ <status>])`.
- Vector file `testdata/blob-paths-v1.json`: `{ "version": 1, "probes": [ {"fn": "filePath"|"emlPath"|"blobPath"|"orgIdOfPath"|"assertBlobPath"|"assertTtl", "args": [...], "result": <string|null|true> | "error": "<code>"} ] }`. At least 40 probes: valid and invalid for each fn, including uppercase uuid, 63 and 65 hex chars, uppercase sha, `..`, `.`, empty segment, space in segment, 255 and 256 character segments, unknown kind, `files` with two segments, path not starting with `org/`, ttl 0, 1, 300, 604800, 604801, 1.5, -1.
- Go signatures (package `blobstore`, `backend/internal/platform/blobstore`): `type Kind string` (`Files`, `EML`, `Exports`, `Filings`), `FilePath(orgID, sha256 string) (string, error)`, `EMLPath(orgID, messageID string) (string, error)`, `BlobPath(orgID string, kind Kind, segments ...string) (string, error)`, `OrgIDOfPath(path string) (string, bool)`, `AssertBlobPath(path string) error`, `AssertTTL(seconds int) error` (a non-integer cannot occur in Go: the probe `1.5` is skipped by the Go test with a comment), `type Error struct{Op string; Code ErrCode; Status int}` with `Error()` text as above, `type PresignedPut struct{URL, Token string}`, and
```go
type BlobStore interface {
    Put(ctx context.Context, path string, body []byte, contentType string) error
    Get(ctx context.Context, path string) ([]byte, error)
    PresignPut(ctx context.Context, path string) (PresignedPut, error)
    SignedURL(ctx context.Context, path string, ttlSeconds int) (string, error) // 0 means default 300
    Delete(ctx context.Context, paths []string) error
}
```

## 3. Files

| Path | Action | What |
|---|---|---|
| packages/platform/test/blob-paths-snapshot.test.ts | create | GEN_SNAPSHOT pattern of 0180, calls the real functions, records result or error code |
| testdata/blob-paths-v1.json | create | generated |
| backend/internal/platform/blobstore/paths.go | create | builders, validators, `Error` |
| backend/internal/platform/blobstore/blobstore.go | create | the interface and constants |
| backend/internal/platform/blobstore/paths_test.go | create | replays the vectors |

No other file may change.

## 4. Steps

1. TS snapshot test (as 0180 step 1). Run with `GEN_SNAPSHOT=1`, then plain.
2. Go test first: replay every probe (skip `assertTtl` 1.5 with a logged reason), print `probes: N`; `Error()` text for `{Op:"get",Code:"not_found",Status:404}` is `blob-store: get failed (not_found 404)` and for status 0 has no status part.
3. Implement paths.go and blobstore.go until it passes. Do not edit the test.
4. Run §6.

## 5. Do not touch

`apps/`, `packages/platform/src` (read only), migration 0008. No dependency.

## 6. Commands

- `pnpm --filter @shoebox/platform test -- blob-paths-snapshot 2>&1 | tail -30`
- `cd backend && go test ./internal/platform/blobstore/... 2>&1 | tail -30`
- `cd backend && go vet ./... 2>&1 | tail -30`

## 7. Acceptance

- [ ] Go replays 100 % of the probes (count in the report)
- [ ] No error text contains the path (asserted)

## 8. Stop and ask

Stop if: an excerpt is not found verbatim; a test or vector fails twice; a vector looks like a TypeScript bug (report it, never make Go differ silently); a new dependency seems needed; a file outside §3 needs a change; 25 tool calls.

## 9. Report

`docs/tasks/0186-report.md`, 600 tokens max, as in 0100.

## Risk list

`backend/internal/platform/blobstore/paths.go` (tenant isolation by path).

## Owner steps

None.
