# 0242: TypeScript capture of extraction input and expected output (flagged, never fails a job)

Status: todo
Ticket: GO-42 | Depends on: 0241 | Base commit: 0374ca9 | Branch: task/0242-shadow-capture-ts | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

In the TypeScript `doc.extract` handler, when `SHADOW_CAPTURE=1`, write one `shadow_inputs` row per saved reading (the parsed extraction and the exact rows TypeScript saves). With the flag off nothing changes. This is the only TypeScript backend change of the migration, allowed as a fix-class change.

## 2. Context

- Handler: `apps/worker/src/doc-extract/handler.ts`: after the `try { ...; write = {...} } catch` block (lines ~100 to 137) `write` holds the final `ReadingWrite` and `extraction` is in scope inside the first try block; then `await store.save(ctx.tx, write)` (lines ~139 to 143). `ReadingStore` (lines ~28 to 39) lists `load`, `setStatus`, `save`, `fail`; `DocExtractDeps` (lines ~41 to 47) lists `llm, blobs, model, clock, store?`.
- Design: add an optional dependency `capture?: (tx: TenantTx, row: ShadowInput) => Promise<void>` to `DocExtractDeps`; the handler calls it after `store.save` succeeded (never before, so a job that fails to save leaves no capture) inside its own try/catch: a capture error is swallowed (it must not fail or retry the job and must not abort the transaction: use a savepoint `tx.transaction` if the tx type supports nested transactions; if it does not, STOP and report). `ShadowInput = { orgId, documentId, jobId: string, extraction: unknown, expected: Omit<ReadingWrite, 'run'> }`. `jobId` comes from `ctx.jobId`.
- DB insert helper in the worker (not in `packages/db`): `apps/worker/src/doc-extract/shadow-capture.ts` exporting `createShadowCapture(): (tx, row) => Promise<void>` using the same query style as `@shoebox/db` helpers (read how `saveDocumentReading` runs SQL: `grep -n "saveDocumentReading" -r packages/db/src | head -3`, read that function only). `on conflict (job_id) do nothing`.
- `register.ts`: pass `capture: createShadowCapture()` only when `env.SHADOW_CAPTURE === '1'`; log `shadow capture on` once (no values).
- Data is stored as `jsonb`; extraction contains document content: never logged.

## 3. Files

| Path | Action | What |
|---|---|---|
| apps/worker/src/doc-extract/shadow-capture.ts | create | insert helper |
| apps/worker/src/doc-extract/handler.ts | edit | optional `capture` dependency, call after save |
| apps/worker/src/doc-extract/register.ts | edit | flag wiring |
| apps/worker/test/doc-extract-shadow-capture.test.ts | create | tests |

No other file may change.

## 4. Steps

1. Test first (fake store, fake capture): (a) without `capture` the handler behaves as before (existing tests stay green: run them); (b) with `capture` it is called once with `jobId`, `extraction` equal to the parsed one and `expected` equal to `write` without `run`; (c) a capture that throws does not change the outcome: `save` was called, handler resolves; (d) capture is not called when `save` throws; (e) capture is not called for `unsupported_type` and failure paths; (f) `register` wires capture only for `SHADOW_CAPTURE=1`.
2. Create `shadow-capture.ts`; edit `handler.ts` and `register.ts` with the smallest diffs. Implement until the tests pass; existing tests must pass unchanged.
3. Run §6.

## 5. Do not touch

`packages/db`, queue code, other handlers, existing tests (do not edit). Hard rule 4: no document content in logs.

## 6. Commands

- `pnpm --filter @shoebox/worker test -- doc-extract 2>&1 | tail -30`
- `pnpm --filter @shoebox/worker typecheck 2>&1 | tail -30`

## 7. Acceptance

- [ ] New tests pass; the existing doc-extract tests pass unchanged
- [ ] `git diff --stat` shows handler.ts changed by at most 20 lines
- [ ] With `SHADOW_CAPTURE` unset nothing new executes (test (a))

## 8. Stop and ask

Stop if: an excerpt is not found verbatim; a test or vector fails twice; a vector looks like a TypeScript bug (report it, never make Go differ silently); a new dependency seems needed; a file outside §3 needs a change; 25 tool calls.

## 9. Report

`docs/tasks/0242-report.md`, 600 tokens max, as in 0100.

## Risk list

`apps/worker/src/doc-extract/handler.ts` (production path of every document) and `shadow-capture.ts`.

## Owner steps

Set `SHADOW_CAPTURE=1` on the TypeScript worker only when 0249 tells you to.
