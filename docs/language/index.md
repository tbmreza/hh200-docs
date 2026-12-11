# Script structure

An hh200 script (a `.hhs` file) is a list of **call items** separated by blank
lines. Each call item is one HTTP request and, optionally, what you expect back.
Items run top to bottom; the first unmet expectation stops the run.

The layout is the same as a [Hurl](https://hurl.dev/docs/hurl-file.html) file,
so the [structure diagram](../index.md#structure) on the home page applies.

```hhs
# Comments start with #, on their own line or after code.

"create"                                  # (1) optional name
POST {{BASE}}/api/items                   # (2) method and URL
Authorization: Bearer {{TOKEN}}           # (3) request headers
[Query]                                   # (4) request sections
dry_run: false
{ "title": "milk", "qty": 2 }             # (5) JSON body
HTTP 201                                  # (6) expected status code(s)
Content-Type: application/json            # (7) expected response headers
[Captures]                                # (8) response sections
ITEM_ID: {{jsonpath "$.id"}}
[Asserts]
>jsonpath "$.qty" == 2
{ "title": "milk" }                       # (9) expected body, as a subset

"create" then "read"
GET {{BASE}}/api/items/{{ITEM_ID}}
```

## The request

**Name and dependencies** *(optional)*
:   A quoted string on the line above the request (or at the start of the same
    line) names the item. `"a" "b" then "c"` names it `c` and declares that it
    depends on items `a` and `b`. Dependencies must name *earlier* items, and each
    name may be used once, or the script doesn't parse. Names label the item in
    error messages.

**Method**
:   One of `GET POST PUT DELETE PATCH OPTIONS HEAD TRACE CONNECT`. It defaults to
    `GET` when omitted. Write it in uppercase: the method is sent exactly as
    written.

**URL**
:   Starts with `http://` or `https://`, or, after a method, with a `{{ }}`
    template such as `{{BASE}}/api/feed`. The template must render to the start
    of a URL, scheme included. This is how one script targets several hosts.

**Headers**
:   `Name: value` lines right after the URL. Values may contain templates.

**Sections** — see [below](#request-sections).

**Body** *(optional)*
:   A JSON object, which may span several lines. If you don't set
    `Content-Type`, hh200 sends `application/json`. Templates are allowed inside
    it; see [Variables](variables.md#templates-in-a-json-body). For a body that
    isn't a JSON object, make the whole body one template, `{{BODY}}`: a string
    value is sent as its text (`text/plain`), anything else as JSON.

## The response

The whole response part is optional. Without one, hh200 expects `200`.

**Status line**
:   `HTTP` followed by one or more accepted codes: `HTTP 200`, `HTTP 200 201 204`.

**Headers**
:   `Name: value` lines that must be present in the response, with that value.
    Header names are case-insensitive.

**Sections** — `[Captures]` and `[Asserts]`, see [below](#response-sections).

**Body** *(optional)*
:   A JSON object the response body must *contain*. The comparison is a
    structural subset (⊆): every key you write must be present with an equal
    value, and extra keys in the response are fine. `{ "id": 5 }` matches
    `{"id": 5, "name": "x"}` but not `{"id": 6}`.

## Request sections

Each section is a `[Name]` line followed by `key: value` lines. Values may
contain templates. Put sections after the headers and before the body.

| Section | What it does |
|---|---|
| `[Query]` | Appended to the URL as a query string (URL-encoded). |
| `[Form]` / `[FormParams]` | Sent as an `application/x-www-form-urlencoded` body. |
| `[MultipartFormData]` | Sent as a `multipart/form-data` body. |
| `[Cookies]` | Sent in the `Cookie` header. |
| `[Vars]` | Binds variables just before this request is sent. See [Variables](variables.md#vars). |
| `[Configs]` | Parsed and reserved for per-request settings; no keys have an effect yet. |

```hhs
GET http://localhost:8080/search
[Query]
q: hello world
page: 2
HTTP 200
```

sends `GET /search?q=hello%20world&page=2`.

## Response sections

| Section | What it does |
|---|---|
| `[Captures]` | Binds names to values from this response, for later requests. See [Variables](variables.md#captures). |
| `[Asserts]` | Lines starting with `>`, each an expression that must be true. See [Asserts](asserts.md). |

## Comments

`#` starts a comment that runs to the end of the line, either on its own line or
after code.

## Grammar

In short:

```
script    := call_item (newline+ call_item)*
call_item := [name | deps "then" name] request [response]
request   := [method] url newline [headers] [sections] [body] newline
response  := ["HTTP" codes newline] [headers] [sections] [body] newline
```

The lexer and parser are generated with Alex and Happy from
[`src/L.x`](https://github.com/tbmreza/hh200/blob/main/hh200/src/L.x) and
[`src/P.y`](https://github.com/tbmreza/hh200/blob/main/hh200/src/P.y). The
grammar builds on [Hurl's](https://hurl.dev/docs/grammar.html), and special
characters in URLs follow
[Hurl's rules](https://hurl.dev/docs/hurl-file.html#special-characters-in-strings).
