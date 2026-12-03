# 0254: Cross-tenant guard in saveDocumentReading (TypeScript, before the Go port)

Status: todo
Ticket: GO-PRE-01 | Depends on: none | Base commit: 7d3477a | Branch: task/0254-ts-reading-tenant-guard | PR base: main
Executor: Opus 5.5 (reason: critical, tenant isolation (RLS) on the money-writing path) | Fits one session: 30 tool calls, 60k tokens
Risk: HIGH

## 1. Objective

`saveDocumentReading` first checks, inside the same tenant transaction, that the document belongs to the caller's org and is not deleted, and throws `DocumentNotFoundError` before any write. Today a document id of another org makes org A write an extraction run, VAT recap, fields and checks that point at org B's document.

## 2. Context

- **Order (owner, 2026-12-03):** this TypeScript fix lands **before Go brief 0213** (Go save-reading). 0213 §2 already demands the same `select … for update` guard and `ErrNotFound`; after this brief TypeScript and Go agree, so 0213's report no longer lists the gap as a TS difference. Any TypeScript vector or fixture file generated from this function before this PR must be regenerated after it (none exists at base commit 7d3477a).
- **Why the hole exists:** `extraction_runs`, `document_vat_summary`, `document_fields`, `validation_results` reference `documents(id)` with a single-column FK (`packages/db/migrations/0006_documents_detail.sql`: `document_id uuid not null references documents(id) on delete cascade`). An FK check runs without RLS. Inside `withTenant(ORG_S)` an insert with `org_id = ORG_S, document_id = <ORG_R's doc>` passes RLS (`org_id` matches `app.org_id`) and passes the FK. The `update documents … where id and org_id` then silently touches 0 rows.
- Rules (docs/context/rules.md, Database): every tenant table has `org_id` and RLS through policies; no raw SQL outside `packages/db`; no `select *`. AGENTS hard rule 3: every query is org-scoped.
- Current code, `packages/db/src/document-reading.ts` (verbatim, lines 105-107):

```ts
/** Writes one successful reading; returns the extraction run id. */
export async function saveDocumentReading(tx: TenantTx, write: ReadingWrite): Promise<string> {
  const { orgId, documentId, run } = write;
```

  The imports at the top already include `and, eq, isNull` from `drizzle-orm` and `documents` from `./schema/documents`. `packages/db/src/index.ts` has `export * from './document-reading';`, so a new export is public without editing index.ts.
- Test file `packages/db/test/document-reading.db.test.ts` (191 lines) runs only when `DATABASE_URL` is set (`describe.skipIf(DATABASE_URL === undefined)`). Fixtures: `ORG_R` owns `DOC` (status `received`) on source file `SF`; `ORG_S` owns nothing. Tests 3 and 4 count rows by `document_id = DOC`, so the new tests go **at the end** of the `describe` (a leaking run before the fix must not disturb those counts). `afterAll` deletes both orgs; every table cascades from `organizations`.
- `documents_source_page` is unique only `where deleted_at is null`, so a deleted second document may reuse `SF`.

## 3. Files

| Path | Action | What |
|---|---|---|
| packages/db/test/document-reading.db.test.ts | edit | import + 2 cross-tenant tests (step 1) |
| packages/db/src/document-reading.ts | edit | `DocumentNotFoundError` + guard (step 2) |

No other file may change.

## 4. Steps

1. **Tests first.** In `packages/db/test/document-reading.db.test.ts`:
   a. Anchor `  loadDocumentForRead,` (line 4, inside the import block; unique with the trailing comma). Insert one line directly above it, so the block starts:

```ts
import {
  DocumentNotFoundError,
  loadDocumentForRead,
```

   b. Anchor (unique, line 188): `` await sql`select count(*)::int as n from extraction_runs where document_id = ${DOC} and not ok and error = 'http_529'`; `` followed by `    expect(runs).toEqual({ n: 2 });`, `  });`, `});`. Insert between that `  });` and the final `});`:

```ts

  it('0254: refuses a reading for a document of another org and writes nothing', async () => {
    const before = await sql`select status, total_gross from documents where id = ${DOC}`;
    await expect(
      db.withTenant(ORG_S, (tx) => saveDocumentReading(tx, write({ orgId: ORG_S }))),
    ).rejects.toBeInstanceOf(DocumentNotFoundError);
    const [leaked] = await sql`select
        (select count(*)::int from extraction_runs where org_id = ${ORG_S}) as runs,
        (select count(*)::int from document_vat_summary where org_id = ${ORG_S}) as vat,
        (select count(*)::int from document_fields where org_id = ${ORG_S}) as fields,
        (select count(*)::int from validation_results where org_id = ${ORG_S}) as checks`;
    expect(leaked).toEqual({ runs: 0, vat: 0, fields: 0, checks: 0 });
    expect(await sql`select status, total_gross from documents where id = ${DOC}`).toEqual(before);
  });

  it('0254: refuses a deleted document of the own org and writes nothing', async () => {
    const DOC_DEL = 'eeeeeeee-0000-4000-8000-0000000000d2';
    await sql`insert into documents (id, org_id, source_file_id, status, deleted_at)
      values (${DOC_DEL}, ${ORG_R}, ${SF}, 'received', now())`;
    await expect(
      db.withTenant(ORG_R, (tx) => saveDocumentReading(tx, write({ documentId: DOC_DEL }))),
    ).rejects.toBeInstanceOf(DocumentNotFoundError);
    const [rows] =
      await sql`select count(*)::int as n from extraction_runs where document_id = ${DOC_DEL}`;
    expect(rows).toEqual({ n: 0 });
  });
```

   Run §6 command 2 (database). Expected **before step 2**: typecheck error or the two new tests FAIL (`DocumentNotFoundError` is not exported / promise resolved instead of rejecting); the first 4 tests pass. This proves the leak. Commit `0254 step 1`.

2. In `packages/db/src/document-reading.ts`:
   a. Anchor `/** Writes one successful reading; returns the extraction run id. */`. Insert directly **above** it:

```ts
/** saveDocumentReading: the document is absent, deleted or another org's (0254). Carries the id only, never content. */
export class DocumentNotFoundError extends Error {
  constructor(documentId: string) {
    super(`document ${documentId} not found for this org`);
    this.name = 'DocumentNotFoundError';
  }
}

```

   b. Anchor `  const { orgId, documentId, run } = write;` (inside `saveDocumentReading`). Insert directly below it:

```ts

  // Foreign keys do not see RLS: without this check the rows below could point at another org's
  // document (0254). FOR UPDATE keeps a concurrent delete out until the transaction ends.
  const [owned] = await tx
    .select({ id: documents.id })
    .from(documents)
    .where(
      and(eq(documents.id, documentId), eq(documents.orgId, orgId), isNull(documents.deletedAt)),
    )
    .for('update');
  if (!owned) throw new DocumentNotFoundError(documentId);
```

   Run §6 commands 1 and 2. Expected: typecheck clean; 6 tests passed, 0 skipped. Commit `0254 step 2`.

3. Run §6 command 3 (RLS suite, unchanged) → passes. No commit.

## 5. Do not touch

`packages/db/migrations/` (no schema change), `packages/db/src/schema/`, `recordFailedRead`, `loadDocumentForRead`, `setDocumentStatus`, `apps/worker/` (the handler already loads the document with `loadDocumentForRead` first; a thrown error there is the existing failure path), `backend/`, `testdata/`. Hard rules 3 (org-scoped), 4 (no document content in errors or logs), 8.

## 6. Commands

Database first (test-map row `packages/db`): `pnpm db:start 2>&1 | tail -5`. In the sandbox without Docker (K-P03) use `bash packages/db/scripts/local-pg.sh start 2>&1 | tail -3`; its last line is `DATABASE_URL=postgresql://postgres@127.0.0.1:54399/shoebox_test`. Use that URL below as `$URL`.

1. `pnpm --filter @shoebox/db typecheck 2>&1 | tail -30` → no errors.
2. `DATABASE_URL=$URL pnpm --filter @shoebox/db test -- document-reading 2>&1 | tail -30` → `6 passed`, **0 skipped** (skipped = no database = not done).
3. `DATABASE_URL=$URL pnpm --filter @shoebox/db test -- migrations rls 2>&1 | tail -30` → all passed, 0 skipped.

## 7. Acceptance

- [ ] Step 1 commit shows the new tests failing on the old code (paste the failing line in the report).
- [ ] `git diff --stat main` lists exactly the 2 files of §3.
- [ ] 6 passed, 0 skipped in `document-reading`; RLS suite green.
- [ ] `grep -n "for('update')" packages/db/src/document-reading.ts` → 1 hit, before the first `insert`.

## 8. Stop and ask

Stop, and write the report, if:

- an excerpt is not found;
- a test fails twice, or a test the brief wrote seems wrong;
- the step-1 tests already pass on the old code (then the hole is closed elsewhere: report how);
- `.for('update')` does not exist on the drizzle select builder (report the drizzle version; do not use raw SQL);
- no database can be started (write `blocked`, steps 1-2 can still be typechecked);
- you reach 25 tool calls or about 50k tokens (write the report as `blocked`, see executor.md);
- a new dependency seems needed;
- a file outside §3 needs a change;
- §5 would be touched;
- a step is unclear;
- you need push to `main`, merge, secrets, accounts or deploy (hand that to the owner with the exact command).

## 9. Report

Write `docs/tasks/0254-report.md` (600 tokens at most) and set `Status: review`. The report has:

1. The files changed (`git diff --stat`).
2. Each command, with the last 5 lines of its output.
3. §7 ticked.
4. Deviations, and `[verify]` findings with their source.
5. Questions (state: `recordFailedRead` has the same FK gap for `extraction_runs`; left for a follow-up).
6. Owner steps left.

## Risk list (for the reviewer)

- `packages/db/src/document-reading.ts`: the guard runs before the first insert, filters by id **and** org **and** `deleted_at is null`, and locks the row.
- `packages/db/test/document-reading.db.test.ts`: the leak counts query all four tables by `org_id = ORG_S`.

## Owner steps

None (merge the PR as usual).
