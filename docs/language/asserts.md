# Asserts & expressions

A response can be checked three ways, all of which must hold:

1. **Status**: `HTTP 200 201` lists the accepted codes (default `200`).
2. **Shape**: response headers and a JSON body written under the status line;
   the body is matched as a [subset](index.md#the-response).
3. **Asserts**: expressions under `[Asserts]`, one per line, each starting
   with `>`.

```hhs
GET http://localhost:8080/api/items/5
HTTP 200
[Asserts]
>jsonpath "$.id" == 5
>jsonpath "$.tags[0]" != "archived"
>jsonpath "$.price" * 2 <= 100
>jsonpath "$.deleted_at" == null
>header "ETag" exists
>header "X-Debug" not exists
```

The first assert that's false stops the run.

## Expressions

`{{ … }}` templates, `[Captures]` values and `[Asserts]` lines all use the same
small expression language, **BEL**
([`bel-expr`](https://github.com/tbmreza/bel-expr)). It's intentionally modest,
in the spirit of [CEL](https://github.com/google/cel-spec).

### Values

- numbers: `5`, `2.5`
- strings: `"text"`
- booleans: `true`, `false`
- names bound by `--var`, `[Vars]` or `[Captures]`: `ITEM_ID`

`null`, arrays and objects aren't literals, but they come out of `jsonpath` and
captures and can be compared: `>jsonpath "$.x" == null`.

### Operators

From tightest to loosest binding, all left-associative:

| Operators | Meaning |
|---|---|
| `*` `/` | multiply, divide |
| `+` `-` | add, subtract |
| `==` `!=` `<=` `>=` | compare |

Prefix `-` negates.

### Built-ins

| Built-in | Result |
|---|---|
| `jsonpath "$.path"` | The first [JSONPath](https://goessner.net/articles/JsonPath/) match in the response body, or `null` if there's none. Use bracket notation for keys with special characters: `$.headers['Content-Type']`. |
| `header "Name" exists` | Whether the response has that header. |
| `header "Name" not exists` | The opposite. |
| `debug <expr>` | Always passes. A placeholder while you write a script; it doesn't print the value yet. |
| `<expr> copy` | Copies the value to the clipboard. |

### Planned

These helpers are designed but not wired into the evaluator yet:

- dates and times: `today()`, `year()`, `dayOfMonth()`, `timestamp()`,
  `duration()`, `dateIso()`
- `randInt(lo, hi)`, `loremChars(n)` for generated data
- `size(s)`, `matches(s, regex)` for strings
- asserting that a list *contains* a captured value (see the
  [roadmap](../project/roadmap.md))

## Seeing what happened

Set `HH200_DEBUG=1` to print, on stderr, the variables bound before each request,
the request hh200 sends, and the status and body it gets back:

```console
$ HH200_DEBUG=1 hh200 item.hhs
[hh200] external vars:
[hh200] after [Vars]:
[hh200] request: GET http://localhost:8080/api/items/5
...
[hh200] response: status=200 body={"id": 5, ...}
```

## Types matter

Comparisons are typed. If a capture holds the number `5`, `ID == 5` passes and
`ID == "5"` fails. See
[captures keep their JSON type](variables.md#captures).
