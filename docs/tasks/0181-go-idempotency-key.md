# 0181: Go idempotency key and deterministic job id (pipeline, part 2)

Status: todo
Ticket: GO-21 | Depends on: 0180 | Base commit: 0374ca9 | Branch: task/0181-go-idempotency-key | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Port `idempotencyKey` and `jobIdFromKey` to Go bit-for-bit. A job enqueued by Go with the same key as one from TypeScript must get the same pg-boss job id, otherwise duplicate processing is possible during shadow mode and cut-over.

## 2. Context

- Rule (03 ADR-003): key = `{org_id}:{stage}:{entity_id}:{version}`; same key means no second job (`singletonKey` and deterministic id).
- TypeScript source, `packages/pipeline/src/jobs.ts`:

```ts
const KEY_PART_RE = /^[^:\s]+$/;
export function idempotencyKey({orgId, stage, entityId, version}) {
  if (!z.uuid().safeParse(orgId).success) throw new TypeError('idempotencyKey: orgId must be a UUID');
  if (!KEY_PART_RE.test(stage) || !KEY_PART_RE.test(entityId)) throw new TypeError('...');
  if (!Number.isInteger(version) || version < 1) throw new TypeError('...');
  return `${orgId}:${stage}:${entityId}:${version}`;
}
export function jobIdFromKey(key: string): string {
  const bytes = createHash('sha1').update(`shoebox.job:${key}`).digest().subarray(0, 16);
  bytes[6] = ((bytes[6] ?? 0) & 0x0f) | 0x50;
  bytes[8] = ((bytes[8] ?? 0) & 0x3f) | 0x80;
  const hex = bytes.toString('hex');
  return `${hex.slice(0, 8)}-${hex.slice(8, 12)}-${hex.slice(12, 16)}-${hex.slice(16, 20)}-${hex.slice(20)}`;
}
```
- Snapshot `testdata/pipeline-keys-v1.json`: `{ "version": 1, "probes": [ {"orgId","stage","entityId","version","key"|"error": true,"jobId"} ] }`. 12 valid probes (versions 1, 2, 99; stages `doc.extract`, `doc.split`, `ledger.rebuild_org`; two uppercase UUIDs) and 8 error probes (bad orgId, stage with `:`, empty entityId, entityId with a space, version 0, version 1.5, version -1, empty stage). Error probes carry `"error": true` and no key.
- Go: `IsUUID` exists from 0180.

## 3. Files

| Path | Action | What |
|---|---|---|
| packages/pipeline/test/keys-snapshot.test.ts | create | same GEN_SNAPSHOT pattern as 0180 |
| testdata/pipeline-keys-v1.json | create | generated |
| backend/internal/pipeline/key.go | create | `IdempotencyKey`, `JobIDFromKey`, `KeyParts` |
| backend/internal/pipeline/key_test.go | create | replays the snapshot |

No other file may change.

## 4. Steps

1. TS sync test as in 0180 step 1, using `idempotencyKey` and `jobIdFromKey` (probe `error` = it threw). Run with `GEN_SNAPSHOT=1`, then plain.
2. `key.go`: `type KeyParts struct{ OrgID, Stage, EntityID string; Version int }`; `func IdempotencyKey(p KeyParts) (string, error)`; `func JobIDFromKey(key string) string` using `crypto/sha1`, `hex`, same byte edits (`b[6]=b[6]&0x0f|0x50`, `b[8]=b[8]&0x3f|0x80`), 8-4-4-4-12 hyphenation. Error messages are fixed strings without the input.
3. `key_test.go`: replay every probe; print `probes: N`. Implement until it passes; never edit the test.
4. Run §6.

## 5. Do not touch

`apps/`, `packages/pipeline/src`, any queue code. No dependency.

## 6. Commands

- `pnpm --filter @shoebox/pipeline test -- keys-snapshot 2>&1 | tail -30`
- `cd backend && go test ./internal/pipeline/... 2>&1 | tail -30`
- `cd backend && go vet ./... 2>&1 | tail -30`

## 7. Acceptance

- [ ] Go reproduces every TS key and jobId (20 probes)
- [ ] `go.mod` unchanged

## 8. Stop and ask

Stop if: an excerpt is not found verbatim; a test or vector fails twice; a vector looks like a TypeScript bug (report it, never make Go differ silently); a new dependency seems needed; a file outside §3 needs a change; 25 tool calls.

## 9. Report

`docs/tasks/0181-report.md`, 600 tokens max, as in 0100.

## Risk list

`backend/internal/pipeline/key.go` (a wrong id lets a job run twice).

## Owner steps

None.
