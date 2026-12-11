# Your first script

This walkthrough takes about ten minutes. Every script on this page runs against
[httpbin.org](http://httpbin.org), a public service that echoes back what you
send it, so you can paste each one into a file and run it as-is.

## 1. One request

Create `hello.hhs`:

```hhs
GET http://httpbin.org/get
HTTP 200
```

The first line is the request: a method and a URL. `HTTP 200` is what you expect
back. Run it:

```sh
hh200 hello.hhs
echo $?   # 0
```

hh200 prints nothing when every expectation holds, and exits with `0`. That makes
it easy to drop into CI or a shell `&&` chain.

!!! tip
    `HTTP 200` is the default. A request with no response section at all is still
    expected to return `200`. Write `HTTP 200 201 204` to accept any of several
    codes.

## 2. A failing request

Ask for a status the server will refuse to give you:

```hhs
GET http://httpbin.org/status/404
HTTP 200
```

```console
$ hh200 notfound.hhs
status=Status {statusCode = 404, ...}, expect=[Status {statusCode = 200, ...}]
...
$ echo $?
1
```

hh200 stops at the first request that disagrees with you, prints what it got
and what you declared, and exits with `1`. This is the [fail fast](../index.md#what-it-trades-for-what)
rule: no request after a failure is sent.

## 3. Send a body, check the response

```hhs
POST http://httpbin.org/anything
Content-Type: application/json
{ "username": "bob", "plan": "free" }
HTTP 200
[Asserts]
>jsonpath "$.json.plan" == "free"
>header "Content-Type" exists
```

- Headers go on the lines right after the URL, as `Name: value`.
- The JSON body follows the headers.
- Each line in `[Asserts]` starts with `>` and is an expression that must be
  true. `jsonpath` looks into the response body; `header` checks response headers.

See [Asserts & expressions](../language/asserts.md) for everything an assert can do.

## 4. Chain two requests

Real flows pass data along: log in, then use the token. `[Captures]` stores a
value from one response under a name, and `{{NAME}}` uses it later.

```hhs linenums="1"
"sign up"
POST http://httpbin.org/anything/users
Content-Type: application/json
{ "username": "{{USER}}", "plan": "free" }
HTTP 200
[Captures]
NAME: {{jsonpath "$.json.username"}}

"sign up" then "fetch profile"
GET http://httpbin.org/anything/users/{{NAME}}
Authorization: Bearer secret-token
HTTP 200
[Asserts]
>jsonpath "$.url" == "http://httpbin.org/anything/users/bob"
```

Three new things:

- **Names.** `"sign up"` names the first request. `"sign up" then "fetch profile"`
  names the second and declares that it depends on the first. Names show up in
  error messages, and a dependency on a request that doesn't come earlier in the
  file is a parse error.
- **Captures.** Line 7 binds `NAME` to the `username` field httpbin echoed back.
- **External variables.** `{{USER}}` isn't bound anywhere in the file. Pass it in:

```sh
hh200 signup.hhs --var USER=bob
# or
HH200_VAR_USER=bob hh200 signup.hhs
```

Forget it, and hh200 refuses to send anything:

```console
$ hh200 signup.hhs
error: sign up: unbound variable {{USER}}; bind with --var NAME=VALUE, HH200_VAR_NAME, [Vars] or [Captures]
```

Keeping secrets and per-environment values out of the script this way means the
same file runs against staging and production. See
[Variables & captures](../language/variables.md).

## 5. Turn it into a load test

The script you just wrote is already a load test. Add virtual users and a
duration:

```sh
hh200 signup.hhs --var USER=bob --nvu 20 --duration 30
```

Twenty virtual users each run the whole script, start to finish, over and over
for thirty seconds. The first failed expectation in any of them stops the run.

!!! warning "Be kind to public services"
    Point load tests at servers you own or have permission to test, not at
    httpbin.org.

## 6. Look at the results

Every run, including the single checks above, is stored in SQLite. Open the
dashboard to browse them:

```sh
hh200 browse         # http://localhost:8089
```

See [Dashboard & runs](../usage/dashboard.md).

## Where next

- [Language reference](../language/index.md): every part of a request and response.
- [Load testing](../usage/load-testing.md): how virtual users behave and how to
  size a run.
- [curl snippets](../usage/curl.md): run a pasted curl command, or convert it to `.hhs`.
- [Editors](../usage/editors.md): highlighting, diagnostics and formatting.
