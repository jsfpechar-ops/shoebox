# 0143: Go validation parity on the full TypeScript corpus

Status: todo
Ticket: GO-05 | Depends on: 0140, 0141, 0142 | Base commit: 0c9c758 | Branch: task/0143-go-validation-parity | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Run every case of `testdata/validation-corpus-v1.json` through Go `validation.Run` (directly, and after `CheckInputFromFields` for the re-check path) and require 100 % identical results to TypeScript, plus check that every message key Go emits exists in the web's English messages. Passing this brief is the validation half of gate G2.

## 2. Context

- Package `backend/internal/validation`: `Run(in, Options{Today, Org, Rules}) ([]Result, error)` (0140), `CheckInputFromFields(fields, documentClass *string) Input` (0141), harness `loadRules`, `decodeInput`, `assertSameResults`, `canonical`, `loadVectors` (0135).
- Corpus shape (0142): `{ "version": 1, "source": "golden-v1", "cases": [{ name, input, today, org?, results }], "fieldCases": [{ name, fields, documentClass, today, org, results }] }`.
- Messages: the web renders `key` with `packages/i18n/messages/en.json`, a flat JSON object (`"proto.check.vat_sum.pass": "..."`). 29 `proto.check.*` keys exist. Go never renders text.
- The vector file (`validation-vectors-v1.json`) is already replayed in full by 0140; this brief adds the corpus and the key check across both files.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/validation/parity_test.go | create | full text in step 1 |

No other file may change.

## 4. Steps

1. Create `parity_test.go` with exactly:

```go
package validation

import (
	"encoding/json"
	"os"
	"sort"
	"strings"
	"testing"
)

const (
	corpusPath = "../../../testdata/validation-corpus-v1.json"
	enPath     = "../../../packages/i18n/messages/en.json"
)

type corpusFieldCase struct {
	Name          string            `json:"name"`
	Fields        map[string]string `json:"fields"`
	DocumentClass *string           `json:"documentClass"`
	Today         string            `json:"today"`
	Org           *Org              `json:"org"`
	Results       json.RawMessage   `json:"results"`
}

type corpusFile struct {
	Version    int               `json:"version"`
	Cases      []checkCase       `json:"cases"`
	FieldCases []corpusFieldCase `json:"fieldCases"`
}

func loadCorpus(t *testing.T) corpusFile {
	t.Helper()
	data, err := os.ReadFile(corpusPath)
	if err != nil {
		t.Fatalf("read corpus: %v", err)
	}
	var c corpusFile
	if err := json.Unmarshal(data, &c); err != nil {
		t.Fatalf("parse corpus: %v", err)
	}
	if c.Version != 1 {
		t.Fatalf("corpus version %d", c.Version)
	}
	return c
}

func TestParityCorpusRun(t *testing.T) {
	c := loadCorpus(t)
	rs := loadRules(t)
	if len(c.Cases) < 500 {
		t.Fatalf("only %d corpus cases", len(c.Cases))
	}
	results := 0
	for _, k := range c.Cases {
		in := decodeInput(t, k.Name, k.Input)
		got, err := Run(in, Options{Today: k.Today, Org: k.Org, Rules: rs})
		if err != nil {
			t.Errorf("%s: %v", k.Name, err)
			continue
		}
		assertSameResults(t, k.Name, got, k.Results)
		results += len(got)
	}
	t.Logf("parity corpus: %d cases, %d results", len(c.Cases), results)
}

func TestParityCorpusRecheck(t *testing.T) {
	c := loadCorpus(t)
	rs := loadRules(t)
	if len(c.FieldCases) < 120 {
		t.Fatalf("only %d field cases", len(c.FieldCases))
	}
	for _, k := range c.FieldCases {
		in := CheckInputFromFields(k.Fields, k.DocumentClass)
		got, err := Run(in, Options{Today: k.Today, Org: k.Org, Rules: rs})
		if err != nil {
			t.Errorf("%s: %v", k.Name, err)
			continue
		}
		assertSameResults(t, k.Name, got, k.Results)
	}
	t.Logf("parity recheck: %d field cases", len(c.FieldCases))
}

func TestEveryEmittedKeyHasEnglishCopy(t *testing.T) {
	data, err := os.ReadFile(enPath)
	if err != nil {
		t.Fatalf("read en.json: %v", err)
	}
	var en map[string]json.RawMessage
	if err := json.Unmarshal(data, &en); err != nil {
		t.Fatalf("parse en.json: %v", err)
	}
	rs := loadRules(t)
	seen := map[string]bool{}
	collect := func(name string, raw json.RawMessage, today string, org *Org) {
		got, err := Run(decodeInput(t, name, raw), Options{Today: today, Org: org, Rules: rs})
		if err != nil {
			t.Fatalf("%s: %v", name, err)
		}
		for _, r := range got {
			seen[r.Key] = true
		}
	}
	for _, k := range loadVectors(t).Checks {
		collect(k.Name, k.Input, k.Today, k.Org)
	}
	for _, k := range loadCorpus(t).Cases {
		collect(k.Name, k.Input, k.Today, k.Org)
	}
	keys := make([]string, 0, len(seen))
	for k := range seen {
		keys = append(keys, k)
		if _, ok := en[k]; !ok {
			t.Errorf("key %q has no entry in en.json", k)
		}
	}
	sort.Strings(keys)
	want := 0
	for k := range en {
		if strings.HasPrefix(k, "proto.check.") {
			want++
		}
	}
	if len(keys) != want {
		t.Errorf("Go emitted %d distinct keys, en.json has %d proto.check keys: %v", len(keys), want, keys)
	}
}
```

   Run `cd backend && go test ./internal/validation/ -run 'Parity|EnglishCopy' -v 2>&1 | tail -30` → 3 ok.
2. Run §6.

## 5. Do not touch

Every non-test file in `backend/internal/validation/`, `testdata/`, `packages/`. A parity mismatch is a **finding**: do not change Go code or the corpus in this brief; STOP and report.

## 6. Commands

- `cd backend && go test ./internal/validation/... -v -run 'Parity|EnglishCopy|Run' 2>&1 | tail -30` → ok, counts printed
- `cd backend && go vet ./... 2>&1 | tail -30` → clean
- `cd backend && go test ./... 2>&1 | tail -30` → all ok (nofloat included)

## 7. Acceptance

- [ ] 100 % of corpus cases and field cases match TypeScript; counts in the log
- [ ] Every emitted key is in `en.json`; Go emits all 29 `proto.check.*` keys across vectors and corpus
- [ ] `go test ./...` green

## 8. Stop and ask

Stop if: any mismatch (report up to 10 case names with the Go and TS lines and stop; the fix goes in a new brief); `en.json` is not a flat object; 25 tool calls.

## 9. Report

`docs/tasks/0143-report.md`, 600 tokens max: files changed, command tails, §7 ticked, and a table: source (vectors, corpus, recheck), cases, results, mismatches.

## Risk list

None beyond the test file: it reads, it does not decide. The reviewer confirms the counts in the log.

## Owner steps

None. After merge the orchestrator records "G2 validation half: passed" in `docs/context/status.md`.
