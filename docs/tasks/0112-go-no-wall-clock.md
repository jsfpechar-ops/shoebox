# 0112: Go test that bans wall-clock reads in domain packages

Status: todo
Ticket: GO-DOM-03 | Depends on: 0111 | Base commit: 0c9c758 | Branch: task/0112-go-no-wall-clock | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Add a Go test that fails when a domain package calls `time.Now`, `time.Since` or `time.Until`. This is the Go twin of the TypeScript lint `no-date-now-in-domain`: domain results must depend only on their inputs and a passed `clock.Clock`, so tests and the shadow run (gate G3) are reproducible.

## 2. Context

- M12 §4.1 rule 2 (pasted): "packages/domain never reads the wall clock. Callers pass a Clock; the system clock is built outside the domain (apps, worker)."
- In Go the domain packages are these directories under `backend/internal/`: `dates`, `money`, `rules`, `czrules`, `enums`, `overview`. Some do not exist yet; the test skips a missing directory. The only allowed reader is `backend/internal/clock` (`clock.System()`), which is **not** in the list. Other packages (worker, logging, DB) may read the clock and are not checked.
- `_test.go` files are skipped (tests may build instants).
- The import of `"time"` may be renamed (`import t "time"`); the test resolves the local name. A dot import of `time` is reported as an error.

## 3. Files

| Path | Action | What |
|---|---|---|
| `backend/internal/nowallclock/nowallclock_test.go` | create | full text in step 1 |

No other file may change.

## 4. Steps

1. Create `backend/internal/nowallclock/nowallclock_test.go` exactly as below. Command: `cd backend && go test ./internal/nowallclock/... -v 2>&1 | tail -30` → `PASS` and a `checked N files` log line with N ≥ 2.

```go
// Package nowallclock holds one test: domain packages never read the wall clock (M12 §4.1 rule 2).
package nowallclock

import (
	"go/ast"
	"go/parser"
	"go/token"
	"io/fs"
	"os"
	"path/filepath"
	"strconv"
	"strings"
	"testing"
)

// Directories under backend/internal that hold pure domain code. Add new domain packages here.
var domainDirs = []string{"dates", "money", "rules", "czrules", "enums", "overview"}

var banned = map[string]bool{"Now": true, "Since": true, "Until": true}

func TestNoWallClockInDomain(t *testing.T) {
	checked := 0
	for _, dir := range domainDirs {
		root := filepath.Join("..", dir)
		if _, err := os.Stat(root); os.IsNotExist(err) {
			continue
		}
		err := filepath.WalkDir(root, func(path string, d fs.DirEntry, err error) error {
			if err != nil {
				return err
			}
			if d.IsDir() || !strings.HasSuffix(path, ".go") || strings.HasSuffix(path, "_test.go") {
				return nil
			}
			checked++
			fset := token.NewFileSet()
			f, err := parser.ParseFile(fset, path, nil, 0)
			if err != nil {
				return err
			}
			timeName := ""
			for _, imp := range f.Imports {
				if p, _ := strconv.Unquote(imp.Path.Value); p != "time" {
					continue
				}
				timeName = "time"
				if imp.Name != nil {
					timeName = imp.Name.Name
				}
			}
			switch timeName {
			case "", "_":
				return nil
			case ".":
				t.Errorf("%s: dot import of time hides wall-clock reads", path)
				return nil
			}
			ast.Inspect(f, func(n ast.Node) bool {
				sel, ok := n.(*ast.SelectorExpr)
				if !ok {
					return true
				}
				if x, ok := sel.X.(*ast.Ident); ok && x.Name == timeName && banned[sel.Sel.Name] {
					t.Errorf("%s: time.%s reads the wall clock; take a clock.Clock instead",
						fset.Position(sel.Pos()), sel.Sel.Name)
				}
				return true
			})
			return nil
		})
		if err != nil {
			t.Fatal(err)
		}
	}
	if checked == 0 {
		t.Fatal("no domain files found; is backend/internal/dates there?")
	}
	t.Logf("checked %d files", checked)
}
```

2. Prove the ban: create `backend/internal/dates/zz_tmp.go` with

```go
package dates

import tm "time"

var _ = tm.Now()
```

   run `cd backend && go test ./internal/nowallclock/... 2>&1 | tail -30` → FAIL naming `zz_tmp.go` and `time.Now`. Delete the file, rerun → ok. Do not commit the temporary file.

3. Run §6.

## 5. Do not touch

Every other file under `backend/`, `packages/`, `apps/`. No dependency (stdlib only). Never edit `backend/internal/nofloat/`.

## 6. Commands

- `cd backend && go test ./internal/nowallclock/... -v 2>&1 | tail -30` → PASS, `checked N files`
- `cd backend && go vet ./... 2>&1 | tail -30` → no output
- `cd backend && go test ./... 2>&1 | tail -30` → all `ok`

## 7. Acceptance

- [ ] the test passes on the current tree and fails on the planted renamed import (step 2, then removed)
- [ ] `git status` shows only the one new file

## 8. Stop and ask

Stop, and write the report, if:

- `backend/internal/dates` does not exist (0111 not merged);
- the test fails on the current tree: list the file:line findings in the report; do not change domain code;
- a test the brief wrote seems wrong, or a file outside §3 needs a change;
- you reach 25 tool calls or about 50k tokens (write the report as `blocked`, see executor.md).

## 9. Report

Write `docs/tasks/0112-report.md` (600 tokens at most) and set `Status: review`: files changed (`git diff --stat`), each command with its last 5 lines (including the planted failure), §7 ticked, deviations, questions.

## Risk list (for the reviewer)

`backend/internal/nowallclock/nowallclock_test.go` (a guard: check the directory list matches the Go domain packages).

## Owner steps

None.
