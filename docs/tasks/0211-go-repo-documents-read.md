# 0211: Go repository: Inbox list and document detail (reads)

Status: todo
Ticket: GO-DB-12 | Depends on: 0203, 0208 | Base commit: 0c9c758 | Branch: task/0211-go-repo-documents-read | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Port the two document reads of the web app (Inbox list, document detail) to typed Go queries under the user scope, with every amount kept as an exact decimal string. The API handlers of 0224 serve them.

## 2. Context

- TS today, `apps/web/src/documents/inbox-data.ts` (verbatim):
  ```ts
  export const PROCESSING_STATUSES: readonly DocumentStatus[] = [
    'received', 'splitting', 'classifying', 'extracting', 'validating', 'categorizing',
  ];
  const INBOX_COLUMNS =
    'id, status, class, currency, total_gross, issue_date, created_at, partner_snapshot, source_files(original_filename)';
      .eq('org_id', orgId)
      .is('deleted_at', null)
      .order('created_at', { ascending: false })
      .limit(100);
    title: supplier ?? fileName ?? null,   // supplier = partner_snapshot.name
    total: amount !== null && currency !== null ? { value: amount, currency } : null,
  ```
  `apps/web/src/documents/detail-data.ts` (verbatim):
  ```ts
  const DOCUMENT_COLUMNS =
    'id, status, class, currency, total_net, total_vat, total_gross, issue_date, duzp, due_date, document_number, variable_symbol, partner_snapshot, pay_to_account, created_at, source_files(storage_path, mime_type, original_filename)';
        .from('document_vat_summary').select('vat_rate_pct, base, vat').eq('document_id', id)
        .order('vat_rate_pct', { ascending: false }),
        .from('validation_results').select('rule_id, severity, params').eq('document_id', id).eq('state', 'open'),
  ```
  Detail title is `partner_snapshot.name` (text, else null).
- Columns (migrations 0005/0006): `documents.total_net/total_vat/total_gross numeric(15,2)`, `currency char(3)`, `issue_date/duzp/due_date date`, `partner_snapshot jsonb`, `pay_to_account jsonb {account, bank_code, iban, bic}`, `deleted_at`; `document_vat_summary(vat_rate_type, vat_rate_pct numeric(5,2), base numeric(15,2), vat numeric(15,2))`; `validation_results(rule_id text, severity severity, state validation_state, params jsonb)`; `source_files(storage_path, mime_type, original_filename)`.
- Money rule (AGENTS rule 1, plan: "Money crosses the boundary as a decimal string"): select every numeric as `::text` (Postgres prints numeric(15,2) with exactly two decimals), never scan into a float, never `pgtype.Numeric`. Validate the text with the regex below; a mismatch is an error (corrupt data), not a silent fix. Dates as `::text` (`YYYY-MM-DD`).
- `params` values: decode with `json.Decoder.UseNumber()`; string → as is; `json.Number` → its text; bool → `"true"`/`"false"`; any other kind is dropped. No float ever (the nofloat test from 0100 scans this file).
- Explicit org filter in every query in addition to RLS (rule 3: "Every query is org-scoped").

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/db/decimal.go | create | `ValidDecimal2`, `ValidRatePct` |
| backend/internal/db/decimal_unit_test.go | create | table test |
| backend/internal/db/documents/documents.go | create | ListInbox, GetDetail |
| backend/internal/db/documents/documents_test.go | create | `//go:build dbtest` |

No other file may change.

## 4. Steps

1. `decimal.go`:
   ```go
   // ValidDecimal2 reports whether s is a numeric(15,2) as Postgres prints it: optional "-", 1 to 13
   // integer digits without a leading zero (except "0"), ".", exactly 2 digits. Example "1210.00".
   func ValidDecimal2(s string) bool  // ^-?(0|[1-9][0-9]{0,12})\.[0-9]{2}$
   // ValidRatePct: numeric(5,2), e.g. "21.00", "0.00".
   func ValidRatePct(s string) bool   // ^(0|[1-9][0-9]{0,2})\.[0-9]{2}$
   ```
   Unit test: `"0.00" "1210.00" "-0.50" "9999999999999.99"` true; `"1210" "1.5" "01.00" "1e3" "" "12345678901234.00" " 1.00"` false; rates `"21.00" "0.00"` true, `"21" "1000.00"` false.
2. `documents.go`:
   ```go
   package documents

   type Amount struct{ Value, Currency string }
   type InboxRow struct {
   	ID, Status, Class string
   	Title             *string // partner_snapshot.name, else source_files.original_filename, else nil
   	Total             *Amount // nil when total_gross is null
   	IssueDate         *string
   	CreatedAt         time.Time
   	Processing        bool    // status in PROCESSING_STATUSES
   }
   type PayTo struct{ Account, BankCode, IBAN, BIC *string }
   type VatLine struct{ RatePct, Base, Vat string }
   type Check struct {
   	RuleID   string
   	Severity string
   	Params   map[string]string
   }
   type File struct {
   	StoragePath, MimeType string
   	Name                  *string
   }
   type Detail struct {
   	ID, Status, Class, Currency                         string
   	Title                                               *string
   	CreatedAt                                           time.Time
   	DocumentNumber, VariableSymbol, IssueDate, Duzp, DueDate *string
   	TotalNet, TotalVat, TotalGross                      *string
   	PayToAccount                                        *PayTo
   	VatLines                                            []VatLine // vat_rate_pct desc, then vat_rate_type
   	Checks                                              []Check   // open only; blocking, warning, info; then rule_id
   	File                                                *File
   }
   var ErrCorrupt = errors.New("documents: stored value has an unexpected shape")

   const InboxLimit = 100
   func ListInbox(ctx context.Context, tx *db.UserTx, orgID string) ([]InboxRow, error)
   func GetDetail(ctx context.Context, tx *db.UserTx, orgID, documentID string) (Detail, bool, error)
   ```
   `ListInbox` SQL:
   ```sql
   select d.id::text, d.status::text, d.class::text, d.currency::text, d.total_gross::text,
          d.issue_date::text, d.created_at, d.partner_snapshot->>'name', sf.original_filename
   from documents d left join source_files sf on sf.id = d.source_file_id and sf.org_id = d.org_id
   where d.org_id = $1 and d.deleted_at is null
   order by d.created_at desc, d.id desc
   limit 100
   ```
   `GetDetail`: three queries in the same transaction (document + file with `d.id = $1 and d.org_id = $2 and d.deleted_at is null`; vat lines `where org_id = $1 and document_id = $2`; checks `where org_id = $1 and document_id = $2 and state = 'open'` ordered `case severity when 'blocking' then 0 when 'warning' then 1 else 2 end, rule_id`). Not found or either id not a UUID → `ok=false`, err nil. Every amount/rate through `ValidDecimal2`/`ValidRatePct`, else `ErrCorrupt`. Empty `VatLines`/`Checks` are empty non-nil slices.
3. `documents_test.go` (package `documents_test`): seed with `dbtest.SeedOrg` org G1 (owner U1) and org G2 (owner U2), ids prefixed `a1a1a1a1-0000-4000-8000-`; with `dbtest.Exec` insert in G1: a source file (`sha256` = 64 × `"a"`, `storage_path 'org/<G1>/x.pdf'`, `mime_type 'application/pdf'`, `byte_size 10`, `original_filename 'faktura.pdf'`, `channel 'upload'`), document D1 (`status 'ready'`, `class 'received_invoice'`, `currency 'CZK'`, `total_net '1000.00'`, `total_vat '210.00'`, `total_gross '1210.00'`, `issue_date '2026-11-02'`, `partner_snapshot '{"name":"Dodavatel s.r.o."}'`), a vat line (`standard`, `21.00`, `1000.00`, `210.00`), validation results `MATH_A` blocking open with `params '{"expected": 1210.5, "field": "total_gross", "ok": true}'`, `MATH_B` warning open, `MATH_C` blocking resolved; document D2 in G1 with no file, `entry_mode 'manual'`, `status 'extracting'`, null totals; a deleted document D3 in G1 (`deleted_at now()`); document D4 in G2. Cases:
   - U1 `ListInbox(G1)` → D2 then D1 (D2 inserted later; set `created_at` explicitly), not D3, not D4; D1 `Total == &Amount{"1210.00","CZK"}`, title "Dodavatel s.r.o."; D2 `Processing == true`, `Total == nil`, `Title == nil`.
   - U1 `ListInbox(G2)` → empty (RLS), not an error.
   - U1 `GetDetail(G1, D1)` → totals `"1000.00" "210.00" "1210.00"`, one vat line `{"21.00","1000.00","210.00"}`, checks `[MATH_A, MATH_B]`, `MATH_A.Params == {"expected":"1210.5","field":"total_gross","ok":"true"}`, file name `faktura.pdf`.
   - U1 `GetDetail(G1, D4)` and `GetDetail(G2, D4)` → ok=false; `GetDetail(G1, "x")` → ok=false.
4. Run §6.

## 5. Do not touch

The scopes, migrations, `apps/web`. Rules 1 and 3. No dependency.

## 6. Commands

1. `cd backend && go vet ./... 2>&1 | tail -30` and `cd backend && go test ./... 2>&1 | tail -30` (nofloat included)
2. Local DB per the test-map row `backend/internal/db`, then `cd backend && go test -tags dbtest -count=1 ./internal/db/documents/ 2>&1 | tail -30` → ok

## 7. Acceptance

- [ ] All cases pass; `grep -n "float\|Numeric" backend/internal/db/documents/documents.go` prints nothing
- [ ] Every numeric column is selected with `::text` and validated

## 8. Stop and ask

Stop if: an insert in the seed fails on a constraint not named in §2 (report it); a test fails twice; 25 tool calls.

## 9. Report

`docs/tasks/0211-report.md` (600 tokens max), as in 0200. Set `Status: review`.

## Risk list

`backend/internal/db/decimal.go`, `backend/internal/db/documents/documents.go` (amounts shown to the user).

## Owner steps

None.
