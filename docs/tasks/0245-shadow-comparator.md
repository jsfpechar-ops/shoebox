# 0245: Go comparator: structural diff returning paths only

Status: todo
Ticket: GO-45 | Depends on: 0180 | Base commit: 0374ca9 | Branch: task/0245-shadow-comparator | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Implement `shadow.Compare(expected, got json.RawMessage) ([]string, error)`: a canonical structural comparison of two JSON documents that returns the JSON paths that differ and never any value (invariant S4: values are document content).

## 2. Context

- Semantics: both inputs are parsed with `json.Decoder.UseNumber`; objects compare by key sets (a key present on one side only is a difference at that path); arrays compare by length and element order (differences by index; a length difference is reported at the array path with the suffix `#len`); numbers compare as exact decimal strings (`1.50` vs `1.5` differ: money is string typed in rows, a number appearing here is a finding); `null` and absent are different; strings compare by bytes after Unicode NFC is NOT applied (TypeScript does not normalise here).
- Path syntax: `$.patch.totalNet`, `$.fields[3].valueText`, `$.vatSummary#len`. At most 50 paths are returned (then the last entry is `...`).
- Errors (invalid JSON in either input): `fmt.Errorf("compare: invalid json")` with no content.
- Ignoring: none; the caller removes `run` before calling.
- Put the type-level doc comment: "paths only, never values".

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/shadow/compare.go | create | `Compare` |
| backend/internal/shadow/compare_test.go | create | tests |

No other file may change.

## 4. Steps

1. Test first: identical objects with different key order give `nil`; a changed nested string gives exactly `["$.a.b"]`; extra key on either side; array element changed `$.rows[1].x`; array length `$.rows#len`; `1.50` vs `1.5` differ; null vs absent differ; 60 differences returns 50 paths and `...`; invalid JSON returns the fixed error; **S4**: a test compares documents whose values are `SECRET-ACME-123` and asserts neither the returned paths nor the error contain `SECRET`.
2. Implement until it passes; do not edit the test. Run §6.

## 5. Do not touch

Everything outside §3. No dependency.

## 6. Commands

- `cd backend && go test ./internal/shadow/... 2>&1 | tail -30`
- `cd backend && go vet ./... 2>&1 | tail -30`

## 7. Acceptance

- [ ] All tests pass including S4
- [ ] No `float` types (nofloat passes)

## 8. Stop and ask

Stop if: an excerpt is not found verbatim; a test or vector fails twice; a vector looks like a TypeScript bug (report it, never make Go differ silently); a new dependency seems needed; a file outside §3 needs a change; 25 tool calls.

## 9. Report

`docs/tasks/0245-report.md`, 600 tokens max, as in 0100.

## Risk list

`backend/internal/shadow/compare.go` (leaks and false identical results).

## Owner steps

None.
