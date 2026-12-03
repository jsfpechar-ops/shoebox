# 0182: Go document status machine and statusAfterRead (pipeline, part 3)

Status: todo
Ticket: GO-22 | Depends on: 0180 | Base commit: 0374ca9 | Branch: task/0182-go-status-machine | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Give Go one table of allowed document status transitions and a port of `statusAfterRead`, so no handler can move a document to an illegal status. The machine is specified in 03 §3; the TypeScript code never encoded it as a table, so this brief writes it down once.

## 2. Context

- 03 §3: `received ► split ► classified ► extracted ► validated ► categorized ► ready ► finalized`; from any stage `needs_review`; also `supporting` (non-bookable class), `duplicate`, `failed` (dead-lettered; user can retry). Manual entries start at validating. `finalized` is immutable (corrections are revisions, not status moves).
- The DB enum `document_status` (packages/domain/src/enums/index.ts) is: `received, splitting, classifying, extracting, validating, categorizing, needs_review, ready, finalized, supporting, duplicate, failed`. Use these 12 strings exactly. (03 §3 draws the stages as past participles; the enum is the truth.)
- The proto extraction step (`apps/worker/src/doc-extract/handler.ts`) moves `received` or `extracting` to `extracting`, then to `ready`, `needs_review` or `supporting` in one write; so `extracting` has direct edges to those three.
- Edges to implement (default, owner can change; leave the comment `TODO(decision-XX): reprocess edges`):
  - chain: received→splitting→classifying→extracting→validating→categorizing→ready→finalized; plus received→extracting, received→validating (manual entry), extracting→ready, extracting→needs_review, extracting→supporting, validating→ready, categorizing→ready.
  - only `received, splitting, classifying, extracting, validating, categorizing` may go to `needs_review`, `supporting`, `duplicate` or `failed`.
  - reprocess (default): failed→received, needs_review→validating, ready→needs_review, ready→validating.
  - `finalized`, `duplicate`, `supporting` have no outgoing edges.
  - same-status (`extracting`→`extracting`) is allowed only for `extracting` (retry re-entry).
- `statusAfterRead` (TypeScript, `apps/worker/src/doc-extract/rows.ts`):

```ts
export function statusAfterRead(x, rows): 'ready' | 'needs_review' | 'supporting' {
  if (x.document_class === 'non_document') return 'supporting';
  if (x.document_class === 'unreadable' || x.document_class === 'unknown') return 'needs_review';
  if (rows.some((r) => r.severity === 'blocking')) return 'needs_review';
  return 'ready';
}
```

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/pipeline/status.go | create | `Status`, `Statuses`, `CanTransition`, `StatusAfterRead` |
| backend/internal/pipeline/status_test.go | create | tests below |

No other file may change.

## 4. Steps

1. Create `status_test.go` first (package `pipeline`): (a) `TestStatusCount`: `len(Statuses)==12` and the strings equal the enum list in §2 in that order; (b) `TestTerminal`: no edge leaves `finalized`, `duplicate`, `supporting`; (c) `TestChain`: every adjacent pair of the chain is allowed and its reverse is not (except via reprocess edges); (d) `TestEveryActiveToNeedsReview`: from each of received, splitting, classifying, extracting, validating, categorizing, `CanTransition(s, NeedsReview)` is true and to Failed true; (e) `TestIllegal`: ready→received false, finalized→ready false, failed→finalized false, received→finalized false, extracting→extracting true, ready→ready false; (f) `TestStatusAfterRead` table with 8 cases: non_document→supporting; unreadable→needs_review; unknown→needs_review; invoice+no rows→ready; invoice+[warning]→ready; invoice+[warning,blocking]→needs_review; invoice+[info]→ready; non_document+[blocking]→supporting.
2. Create `status.go`: `type Status string` with 12 constants (`Received`, `Splitting`, ... `Failed`), `var Statuses []Status` in enum order, `func CanTransition(from, to Status) bool` backed by a `map[Status]map[Status]bool` built in `init`-free var literal, `func StatusAfterRead(documentClass string, severities []string) Status`. Unknown `from` returns false. Put the edge list in one block with the `TODO(decision-XX)` comment above the reprocess edges.
3. Implement until the tests pass; do not edit the test.
4. Run §6.

## 5. Do not touch

`apps/`, `packages/`, the DB enum. Hard rule 5 (names canonical in 04): add no status.

## 6. Commands

- `cd backend && go test ./internal/pipeline/... 2>&1 | tail -30`
- `cd backend && go vet ./... 2>&1 | tail -30`

## 7. Acceptance

- [ ] All 6 tests pass
- [ ] The edge list matches §2 and the TODO comment is present
- [ ] No file outside §3 changed

## 8. Stop and ask

Stop if: an excerpt is not found verbatim; a test or vector fails twice; a vector looks like a TypeScript bug (report it, never make Go differ silently); a new dependency seems needed; a file outside §3 needs a change; 25 tool calls.

## 9. Report

`docs/tasks/0182-report.md`, 600 tokens max, as in 0100, plus the full edge list as a table (it goes to the owner for decision-XX).

## Risk list

`backend/internal/pipeline/status.go` (state machine; the owner reviews the reprocess edges).

## Owner steps

None.
