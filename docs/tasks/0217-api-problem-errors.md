# 0217: API error model: `application/problem+json` with stable codes

Status: todo
Ticket: GO-API-02 | Depends on: 0216, 0203 | Base commit: 0c9c758 | Branch: task/0217-api-problem-errors | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

One Go package that turns every API failure into the `Problem` body of the contract (status, stable code, developer title, request id) and maps internal errors to codes. The web shows its own i18n text per code; no error body ever carries document content, personal data or internals.

## 2. Context

- Contract (`backend/api/openapi.yaml`, 0216), verbatim:
  ```yaml
       ProblemCode:
         type: string
         enum: [unauthenticated, forbidden, not_found, invalid_request, already_has_firm, invalid_profile, rate_limited, unavailable, internal]
       Problem:
         type: object
         required: [status, code, title, requestId]
  ```
- Web today (`apps/web/src/auth/authz.ts`): "A non-member gets `forbidden`, never "not found", so the answer does not reveal whether the org exists (V4.2)."
- Rule 4: "Logs and Sentry get ids and error codes, never document content, names, IBANs or amounts tied to a person." The title is a fixed English string per code (developer-facing; rule 6 i18n applies to UI copy, which the web renders from `code`).
- `db.PgCode(err)`, `db.ErrInvalidOrgID`, `db.ErrInvalidUserID` from 0200/0201/0203.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/api/problem/problem.go | create | codes, Problem, Write, Error, From |
| backend/internal/api/problem/problem_test.go | create | no tag |

No other file may change.

## 4. Steps

1. `problem.go`:
   ```go
   package problem

   type Code string
   const (
   	Unauthenticated Code = "unauthenticated" // 401 "Sign-in required."
   	Forbidden       Code = "forbidden"       // 403 "Not allowed."
   	NotFound        Code = "not_found"       // 404 "Not found."
   	InvalidRequest  Code = "invalid_request" // 400 "The request is not valid."
   	AlreadyHasFirm  Code = "already_has_firm" // 409 "This account already has a firm."
   	InvalidProfile  Code = "invalid_profile" // 422 "The firm profile is not valid."
   	RateLimited     Code = "rate_limited"    // 429 "Too many requests."
   	Unavailable     Code = "unavailable"     // 503 "Temporarily unavailable."
   	Internal        Code = "internal"        // 500 "Something went wrong."
   )
   type Problem struct {
   	Status    int    `json:"status"`
   	Code      Code   `json:"code"`
   	Title     string `json:"title"`
   	RequestID string `json:"requestId"`
   }
   // Error carries a code through Go error returns; Cause is for errors.Is and is never serialised.
   type Error struct{ Code Code; Cause error }
   func (e *Error) Error() string // "problem: <code>"
   func (e *Error) Unwrap() error
   func E(code Code, cause error) error // &Error{code, cause}

   func New(code Code, requestID string) Problem // unknown code → Internal
   func Status(code Code) int
   // Write sends p with Content-Type application/problem+json, Cache-Control no-store and the status.
   func Write(w http.ResponseWriter, code Code, requestID string)
   // From maps any error to a code: *Error → its code; db.ErrInvalidOrgID → Forbidden;
   // db.ErrInvalidUserID → Unauthenticated; SQLSTATE 42501 → Forbidden; context.DeadlineExceeded or
   // context.Canceled → Unavailable; SQLSTATE class 08 (connection) → Unavailable; else Internal.
   func From(err error) Code
   ```
2. `problem_test.go`: table over all nine codes: `Status` and title as in the comments; `Write` sets the three headers and the body equals `{"status":<n>,"code":"<c>","title":"<t>","requestId":"r1"}` exactly (marshal order as the struct); `New("nope", "r")` → Internal 500; `From` table: `E(NotFound, nil)` → NotFound; `fmt.Errorf("x: %w", E(Forbidden, nil))` → Forbidden; `db.ErrInvalidOrgID` → Forbidden; `&pgconn.PgError{Code: "42501"}` is not importable here (rule from 0207), so build it with `fmt.Errorf("%w", err)` from a helper: instead test SQLSTATE mapping through an unexported `fromCode(sqlstate string) Code` (`"42501"` → Forbidden, `"08006"` → Unavailable, `"23505"` → Internal); `context.DeadlineExceeded` → Unavailable; `errors.New("x")` → Internal. Also: a `Problem` built from an error whose message contains `"Faktura 123"` never contains that text (From returns only a code).
3. Run §6.

## 5. Do not touch

`backend/internal/api/gen` (generated), the db tree. Rule 4. No dependency; do not import pgx here (0207).

## 6. Commands

1. `cd backend && go vet ./... 2>&1 | tail -30`
2. `cd backend && go test ./internal/api/problem/ ./internal/dbimports/ 2>&1 | tail -30` → ok

## 7. Acceptance

- [ ] All cases pass; the code list equals the `ProblemCode` enum of the spec (a test compares with the generated `gen.ProblemCode*` constants)

## 8. Stop and ask

Stop if: the generated enum has a value the list above lacks (contract drift); a test fails twice; 25 tool calls. Not a stop: generated constant names other than `gen.ProblemCode<Value>`; use what was generated and name it in the report.

## 9. Report

`docs/tasks/0217-report.md` (600 tokens max), as in 0200. Set `Status: review`.

## Risk list

`backend/internal/api/problem/problem.go` (what leaves the server on errors).

## Owner steps

None.
