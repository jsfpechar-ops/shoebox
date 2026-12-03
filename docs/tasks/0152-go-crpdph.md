# 0152: Go CRPDPH client (VAT payer register, SOAP) and a small XML tree package

Status: todo
Ticket: GO-12 | Depends on: 0150 | Base commit: 0c9c758 | Branch: task/0152-go-crpdph | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Write the client for the Czech VAT payer register (reliable payer status and published bank accounts, ADIS web service `getStatusNespolehlivySubjektRozsirenyV2`) in `backend/internal/registries`, tested only with recorded SOAP answers, plus the namespace-agnostic XML tree package `backend/internal/xmlnode` (also used by the ISDOC parser, brief 0166). There is no TypeScript implementation yet, only the interface in `packages/registries/src/types.ts`; this client is written from the spec below.

## 2. Context

- Rules: no network in tests (hard rule 4 spirit: recorded fixtures only); never log a body; no float; stdlib only.
- Registry facts (research/registries-and-formats.md section 2, `[O]` from the WSDL): namespace `http://adis.mfcr.cz/rozhraniCRPDPH/`; SOAP 1.1 document/literal; operation `getStatusNespolehlivySubjektRozsirenyV2`; up to 100 DIČ per call, digits only, 1 to 10 digits, **without** the `CZ` prefix. Endpoint: WSDL host `https://adisrws.mfcr.cz/adistc/axis2/services/rozhraniCRPDPH.rozhraniCRPDPHSOAP`; the WSDL says the service moved to `https://mojedane.gov.cz/dpr/axis2/services/rozhraniCRPDPH.rozhraniCRPDPHSOAP`. Make the URL an option, default to the `mojedane.gov.cz` one.
- `[verify]` (hard rule 9): the exact request element name, `SOAPAction` and response element names below are from memory of the WSDL. Step 1 tries to read the WSDL once; whatever you find goes in the report. If the network is blocked, say "unverified" and keep the names below, kept in ONE place (constants `crpdphSOAPAction`, `crpdphRequestElement`) so a later fix is one line. The parser must not depend on the response root element name or namespace prefix (use local names) and must read each field as an attribute OR a child element (`Node.Val`).
- Status codes: 0 OK; 1 OK but only the first 100 DIČ answered; 2 outage 00:00 to 00:10 (-> `unavailable/crpdph_outage`); 3 service unavailable (-> `unavailable/crpdph_unavailable`). HTTP non-2xx, a SOAP `Fault`, unparsable XML, a missing `status` element, a non-numeric `statusCode` -> `unavailable/http_error`. Timeout default 5000 ms -> `unavailable/timeout`.
- Result: `Result[CrpdphResponse]` (type in 0150 `types.go`); `ok` carries `fetchedAt`.
- Per subject (V2): `dic`, `nespolehlivyPlatce` (`ANO|NE|NENALEZEN`), `typSubjektu` (`PLATCE_DPH|IDENTIFIKOVANA_OSOBA|SKUPINA_DPH|NENALEZEN|NESPOLEHLIVA_OSOBA`), `datumZverejneniNespolehlivosti` (only when `ANO`), `cisloFu`, optional `nazevSubjektu`, and `zverejneneUcty/ucet[]` each with `datumZverejneni`, optional `datumZverejneniUkonceni`, and either `standardniUcet{predcisli?, cislo, kodBanky}` or `nestandardniUcet{cislo}`. Missing optional values -> nil pointer, missing `zverejneneUcty` -> empty slice (never nil).
- Input check (TypeScript says "rejects with RangeError"): zero DIČ, more than 100, or any value not matching `^[0-9]{1,10}$` -> return `ErrCrpdphInput` and make no request.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/xmlnode/xmlnode.go | create | the tree (exact text, step 2) |
| backend/internal/xmlnode/xmlnode_test.go | create | exact text, step 2 |
| backend/internal/registries/crpdph.go | create | types, request builder, client |
| backend/internal/registries/crpdph_test.go | create | tests (step 4) |

## 4. Steps

1. `[verify]` once: `curl -sS -m 20 "https://adisrws.mfcr.cz/adistc/axis2/services/rozhraniCRPDPH.rozhraniCRPDPHSOAP?wsdl" 2>&1 | grep -o 'getStatusNespolehlivySubjektRozsirenyV2[A-Za-z]*\|soapAction="[^"]*"' | sort -u | head -20`. Note the result for the report; do not save the WSDL.
2. Create `xmlnode.go` and `xmlnode_test.go` with exactly this text (package `xmlnode`).

`xmlnode.go`:
```go
// Package xmlnode is a tiny namespace-agnostic XML tree: element and attribute names are local names.
package xmlnode

import (
	"encoding/xml"
	"errors"
	"io"
	"strings"
)

type Node struct {
	Name     string
	Space    string // namespace URI of the element (empty when none)
	Attr     map[string]string
	Children []*Node
	Text     string
}

var ErrEmpty = errors.New("xmlnode: no root element")

// Parse reads the first element and everything below it. Text is the trimmed concatenation of the
// element's own character data.
func Parse(r io.Reader) (*Node, error) {
	dec := xml.NewDecoder(r)
	var stack []*Node
	var root *Node
	var text []strings.Builder
	for {
		tok, err := dec.Token()
		if err == io.EOF {
			break
		}
		if err != nil {
			return nil, err
		}
		switch t := tok.(type) {
		case xml.StartElement:
			n := &Node{Name: t.Name.Local, Space: t.Name.Space, Attr: map[string]string{}}
			for _, a := range t.Attr {
				n.Attr[a.Name.Local] = a.Value
			}
			if len(stack) > 0 {
				p := stack[len(stack)-1]
				p.Children = append(p.Children, n)
			} else if root == nil {
				root = n
			}
			stack = append(stack, n)
			text = append(text, strings.Builder{})
		case xml.CharData:
			if len(text) > 0 {
				text[len(text)-1].Write(t)
			}
		case xml.EndElement:
			n := stack[len(stack)-1]
			n.Text = strings.TrimSpace(text[len(text)-1].String())
			stack = stack[:len(stack)-1]
			text = text[:len(text)-1]
		}
	}
	if root == nil {
		return nil, ErrEmpty
	}
	return root, nil
}

// Child returns the first direct child with this local name, or nil.
func (n *Node) Child(name string) *Node {
	if n == nil {
		return nil
	}
	for _, c := range n.Children {
		if c.Name == name {
			return c
		}
	}
	return nil
}

// Kids returns every direct child with this local name.
func (n *Node) Kids(name string) []*Node {
	var out []*Node
	if n == nil {
		return out
	}
	for _, c := range n.Children {
		if c.Name == name {
			out = append(out, c)
		}
	}
	return out
}

// Find follows a path of local names through first children; nil when any step is missing.
func (n *Node) Find(path ...string) *Node {
	cur := n
	for _, p := range path {
		cur = cur.Child(p)
		if cur == nil {
			return nil
		}
	}
	return cur
}

// Val is the attribute with this name, else the text of the child with this name, else "".
func (n *Node) Val(name string) string {
	if n == nil {
		return ""
	}
	if v, ok := n.Attr[name]; ok {
		return v
	}
	if c := n.Child(name); c != nil {
		return c.Text
	}
	return ""
}

// Has reports whether Val would find the attribute or child.
func (n *Node) Has(name string) bool {
	if n == nil {
		return false
	}
	if _, ok := n.Attr[name]; ok {
		return true
	}
	return n.Child(name) != nil
}
```

`xmlnode_test.go`:
```go
package xmlnode
import ("strings";"testing")
func TestX(t *testing.T){
 n,err:=Parse(strings.NewReader(`<?xml version="1.0"?><a:E xmlns:a="u" v="1"><a:s dic="5"><a:u c="9"/><k> x </k></a:s><a:s/></a:E>`))
 if err!=nil{t.Fatal(err)}
 if n.Name!="E"||n.Space!="u"||n.Val("v")!="1"||len(n.Kids("s"))!=2||n.Find("s","u").Val("c")!="9"||n.Find("s").Val("k")!="x"||n.Find("s","zz")!=nil{t.Fatalf("%+v",n)}
}
```
   Run `cd backend && go test ./internal/xmlnode/... 2>&1 | tail -30` -> ok.
3. Write `crpdph_test.go` (step 4) first, then `crpdph.go`. API (exact): `const CrpdphMaxDicsPerCall = 100`; `var ErrCrpdphInput = errors.New("crpdph: 1 to 100 DIC of 1 to 10 digits, no CZ prefix")`; types `CrpdphAccountNumber{Kind string \`json:"kind"\`; Predcisli *string \`json:"predcisli,omitempty"\`; Cislo string \`json:"cislo"\`; KodBanky string \`json:"kodBanky,omitempty"\`}` (Kind `standard` or `nonstandard`), `CrpdphPublishedAccount{DatumZverejneni string; DatumZverejneniUkonceni *string; Ucet CrpdphAccountNumber}`, `CrpdphSubject{Dic, NespolehlivyPlatce, TypSubjektu string; DatumZverejneniNespolehlivosti, CisloFu, NazevSubjektu *string; ZverejneneUcty []CrpdphPublishedAccount}`, `CrpdphResponse{StatusCode int; StatusText, OdpovedGenerovana string; Subjects []CrpdphSubject}` (all with camelCase JSON tags as in `types.ts`, `subjects` for Subjects), `CrpdphOptions{Doer Doer; URL string; Timeout time.Duration; Now func() time.Time}`, `NewCrpdphClient(CrpdphOptions) *CrpdphClient`, `(*CrpdphClient) Status(ctx, dics []string) (Result[CrpdphResponse], error)`. The request is `POST` with `Content-Type: text/xml; charset=utf-8` and the `SOAPAction` header; body is the envelope with one `<rozh:dic>` per DIČ (built by `crpdphRequest(dics []string) string`). Parse with `xmlnode.Parse` over the whole response; find the first element named `status` and every element named `statusSubjektu` (search the tree recursively with a small helper).

   Test file `crpdph_test.go` (exact; reuse `fakeDoer`, `reply`, `fixedNow` from `ares_test.go`):

```go
package registries

import (
	"context"
	"errors"
	"io"
	"net/http"
	"reflect"
	"strings"
	"testing"
	"time"
)

const crpdphOK = `<?xml version="1.0" encoding="UTF-8"?>
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"><soapenv:Body>
<StatusNespolehlivySubjektRozsirenyV2Response xmlns="http://adis.mfcr.cz/rozhraniCRPDPH/">
<status odpovedGenerovana="2026-10-25" statusCode="0" statusText="OK"/>
<statusSubjektu dic="27082440" nespolehlivyPlatce="NE" typSubjektu="PLATCE_DPH" cisloFu="13">
<zverejneneUcty>
<ucet datumZverejneni="2021-03-01"><standardniUcet predcisli="19" cislo="2000145399" kodBanky="0800"/></ucet>
<ucet datumZverejneni="2022-05-10" datumZverejneniUkonceni="2023-01-31"><nestandardniUcet cislo="DE89370400440532013000"/></ucet>
</zverejneneUcty>
</statusSubjektu>
<statusSubjektu dic="12345679" nespolehlivyPlatce="ANO" datumZverejneniNespolehlivosti="2025-02-14" typSubjektu="NESPOLEHLIVA_OSOBA" cisloFu="451"/>
<statusSubjektu dic="99999990" nespolehlivyPlatce="NENALEZEN" typSubjektu="NENALEZEN"/>
</StatusNespolehlivySubjektRozsirenyV2Response></soapenv:Body></soapenv:Envelope>`

func crpdphStatus(code int) string {
	return `<Envelope xmlns="http://schemas.xmlsoap.org/soap/envelope/"><Body><R xmlns="http://adis.mfcr.cz/rozhraniCRPDPH/"><status odpovedGenerovana="2026-10-25" statusCode="` +
		string(rune('0'+code)) + `" statusText="x"/></R></Body></Envelope>`
}

func newCrpdph(respond func(*http.Request) (*http.Response, error)) (*CrpdphClient, *fakeDoer) {
	d := &fakeDoer{respond: respond}
	return NewCrpdphClient(CrpdphOptions{Doer: d, Now: fixedNow}), d
}

func TestCrpdphMapsSubjects(t *testing.T) {
	c, d := newCrpdph(reply(200, crpdphOK))
	r, err := c.Status(context.Background(), []string{"27082440", "12345679", "99999990"})
	if err != nil || r.Status != StatusOK || r.FetchedAt != "2026-10-25T10:00:00.000Z" {
		t.Fatalf("r = %+v err = %v", r, err)
	}
	got := r.Data
	if got.StatusCode != 0 || got.StatusText != "OK" || got.OdpovedGenerovana != "2026-10-25" || len(got.Subjects) != 3 {
		t.Fatalf("data = %+v", got)
	}
	a := got.Subjects[0]
	if a.Dic != "27082440" || a.NespolehlivyPlatce != "NE" || a.TypSubjektu != "PLATCE_DPH" || *a.CisloFu != "13" || a.DatumZverejneniNespolehlivosti != nil || a.NazevSubjektu != nil {
		t.Fatalf("subject 0 = %+v", a)
	}
	pre := "19"
	wantAcc := []CrpdphPublishedAccount{
		{DatumZverejneni: "2021-03-01", Ucet: CrpdphAccountNumber{Kind: "standard", Predcisli: &pre, Cislo: "2000145399", KodBanky: "0800"}},
		{DatumZverejneni: "2022-05-10", DatumZverejneniUkonceni: sp("2023-01-31"), Ucet: CrpdphAccountNumber{Kind: "nonstandard", Cislo: "DE89370400440532013000"}},
	}
	if !reflect.DeepEqual(a.ZverejneneUcty, wantAcc) {
		t.Fatalf("accounts = %+v", a.ZverejneneUcty)
	}
	b := got.Subjects[1]
	if b.NespolehlivyPlatce != "ANO" || *b.DatumZverejneniNespolehlivosti != "2025-02-14" || b.ZverejneneUcty == nil || len(b.ZverejneneUcty) != 0 {
		t.Fatalf("subject 1 = %+v", b)
	}
	if got.Subjects[2].NespolehlivyPlatce != "NENALEZEN" || got.Subjects[2].TypSubjektu != "NENALEZEN" {
		t.Fatalf("subject 2 = %+v", got.Subjects[2])
	}
	if len(d.calls) != 1 {
		t.Fatalf("calls = %v", d.calls)
	}
}

func TestCrpdphRequestBody(t *testing.T) {
	body := crpdphRequest([]string{"27082440", "12345679"})
	for _, want := range []string{"http://adis.mfcr.cz/rozhraniCRPDPH/", "<rozh:dic>27082440</rozh:dic>", "<rozh:dic>12345679</rozh:dic>", "Envelope"} {
		if !strings.Contains(body, want) {
			t.Errorf("request lacks %q", want)
		}
	}
}

func TestCrpdphStatusCodes(t *testing.T) {
	for code, want := range map[int]UnavailableReason{2: ReasonCrpdphOutage, 3: ReasonCrpdphUnavailable} {
		c, _ := newCrpdph(reply(200, crpdphStatus(code)))
		r, err := c.Status(context.Background(), []string{"27082440"})
		if err != nil || r.Status != StatusUnavailable || r.Reason != want {
			t.Errorf("code %d: r = %+v err = %v", code, r, err)
		}
	}
	c, _ := newCrpdph(reply(200, crpdphStatus(1)))
	if r, _ := c.Status(context.Background(), []string{"27082440"}); r.Status != StatusOK || r.Data.StatusCode != 1 {
		t.Errorf("code 1: r = %+v", r)
	}
}

func TestCrpdphFailures(t *testing.T) {
	cases := map[string]func(*http.Request) (*http.Response, error){
		"500":     reply(500, "oops"),
		"fault":   reply(200, `<Envelope xmlns="http://schemas.xmlsoap.org/soap/envelope/"><Body><Fault><faultstring>x</faultstring></Fault></Body></Envelope>`),
		"not xml": reply(200, "not xml"),
		"network": func(*http.Request) (*http.Response, error) { return nil, errors.New("boom") },
	}
	for name, respond := range cases {
		c, _ := newCrpdph(respond)
		r, err := c.Status(context.Background(), []string{"27082440"})
		if err != nil || r.Status != StatusUnavailable || r.Reason != ReasonHTTPError {
			t.Errorf("%s: r = %+v err = %v", name, r, err)
		}
	}
}

func TestCrpdphTimeout(t *testing.T) {
	slow := func(r *http.Request) (*http.Response, error) { <-r.Context().Done(); return nil, r.Context().Err() }
	d := &fakeDoer{respond: slow}
	c := NewCrpdphClient(CrpdphOptions{Doer: d, Now: fixedNow, Timeout: 20 * time.Millisecond})
	if r, _ := c.Status(context.Background(), []string{"27082440"}); r.Reason != ReasonTimeout {
		t.Fatalf("r = %+v", r)
	}
}

func TestCrpdphRejectsBadInput(t *testing.T) {
	c, d := newCrpdph(reply(200, crpdphOK))
	many := make([]string, 101)
	for i := range many {
		many[i] = "1"
	}
	for name, in := range map[string][]string{"empty": {}, "prefix": {"CZ27082440"}, "letters": {"1234567A"}, "11 digits": {"12345678901"}, "101": many} {
		if _, err := c.Status(context.Background(), in); !errors.Is(err, ErrCrpdphInput) {
			t.Errorf("%s: err = %v", name, err)
		}
	}
	if len(d.calls) != 0 {
		t.Fatalf("calls = %v", d.calls)
	}
	_ = io.EOF
}
```
   Implement until the tests pass; do not edit the test file (remove the unused `io` import line only if the compiler rejects it, and say so in the report).
4. Run §6.

## 5. Do not touch

`ares.go`, `types.go` (only append if a type is missing; say so), `packages/`. Hard rules 1, 4, 9. No dependency.

## 6. Commands

- `cd backend && go test ./internal/xmlnode/... ./internal/registries/... 2>&1 | tail -30` -> ok
- `cd backend && go vet ./... 2>&1 | tail -30` -> clean
- `cd backend && go test ./... 2>&1 | tail -30` -> all ok

## 7. Acceptance

- [ ] All tests pass, none skipped; no network used
- [ ] `[verify]` finding (WSDL names confirmed, or "unverified: network blocked") written in the report
- [ ] Invalid input never produces a request

## 8. Stop and ask

Stop if: the WSDL shows a different request shape (report it with the three element names, do not guess a redesign); a test fails twice; 25 tool calls.

## 9. Report

`docs/tasks/0152-report.md`, 600 tokens at most, as in 0100, plus the `[verify]` finding.

## Risk list

`backend/internal/registries/crpdph.go` (decides "unreliable payer" and published accounts: § 109 ZDPH liability).

## Owner steps

1. When convenient, record two real CRPDPH answers (one reliable, one not found) for a public company, strip nothing, and put them in `backend/internal/registries/testdata/` (a later brief adds them as fixtures). Not needed to merge this brief.
