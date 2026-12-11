# hh200

**hh200 is a small language for testing HTTP servers.** You write the requests
you expect to succeed in a plain-text `.hhs` file, chain them together, and run
the same file as a one-off check, in CI, or as a load test with thousands of
virtual users.

```hhs
"login"
POST https://api.example.com/login
Content-Type: application/json
{ "username": "bob", "password": "{{PASSWORD}}" }
HTTP 200
[Captures]
TOKEN: {{jsonpath "$.token"}}

"login" then "profile"
GET https://api.example.com/me
Authorization: Bearer {{TOKEN}}
HTTP 200
[Asserts]
>jsonpath "$.username" == "bob"
```

```sh
hh200 login.hhs --var PASSWORD=secret              # check it once
hh200 login.hhs --var PASSWORD=secret -n 200 -t 60 # 200 virtual users for a minute
```

<div class="grid cards" markdown>

-   :material-download: **[Install](getting-started/index.md)**

    One binary, from npm, pacman or a tarball.

-   :material-school: **[First script](getting-started/first-script.md)**

    Ten minutes from `GET` to a chained, load-tested flow.

-   :material-book-open-variant: **[Language](language/index.md)**

    Requests, responses, variables, captures and asserts.

-   :material-console: **[CLI reference](usage/cli.md)**

    Every flag, subcommand, environment variable and exit code.

</div>

## The name

The repeated *h* stands for chained HTTP calls, one after another. *200* is the
`200 OK` status code: you declare what success looks like, and hh200 tells you
which of your declarations the server disagreed with.

## What it trades for what

hh200 makes a few deliberate trade-offs. They explain most of its behaviour.

**Fail fast, never skip.**
:   The first request that doesn't meet its expectation stops the run with a
    non-zero exit code. There is no "skip this case" and no pass percentage: a
    well-functioning server is the only thing that counts. *Costs:* you don't get
    a report of how many of the other cases would have passed.

**An embedded expression language.**
:   `{{ … }}` templates, `[Captures]` and `[Asserts]` share one small expression
    language, BEL, compiled into the binary. *Costs:* binary size.

**Hurl's grammar, not a new one.**
:   If you have written a [Hurl](https://hurl.dev) file, you can read an hh200
    file. hh200 avoids stylistic inventions and adds only what Hurl can't express:
    named dependencies between requests and virtual users.

**One machine, done well.**
:   A single `hh200` process drives the load, aiming at 10,000 concurrent
    connections. Distributing load over several machines is deferred to a later
    version.

**No shell.**
:   `hh200 --curl` runs a pasted curl command by reading a fixed subset of bash
    itself. Nothing is ever handed to a shell.

## How it fits together

```mermaid
flowchart LR
    S[".hhs script"] --> P["Parser<br/>(Hurl-derived grammar)"]
    C["curl snippet"] -->|"--curl"| P
    P --> R["Concurrent HTTP client<br/>one courier per virtual user"]
    R --> T[("SQLite<br/>runs &amp; requests")]
    T --> D["Dashboard<br/>hh200 browse"]
    D -. "pause / resume / stop" .-> R
    M["MCP client"] -. "validate, pause / resume / stop" .-> R
    E["Editor"] <-->|"hh200 lsp"| P
```

Everything above ships in the one `hh200` binary.

## Structure

hh200 takes active measures not to fight the ecosystem, so a script is
structured exactly like a Hurl file. The diagram below is adapted from Hurl's
documentation; the [language reference](language/index.md) has the details.

<div class="hurl-structure-schema">
  <p>
    Only URL part of the first line in request spec is mandatory.
  </p>
  <div class="hurl-structure">
    <div class="hurl-structure-col-0">
        <div class="hurl-part-0">
            PUT https://sample.net
        </div>
        <div class="hurl-part-1">
            accept: */*<br>x-powered-by: Express<br>user-agent: Test
        </div>
        <div class="hurl-part-2">
            [Options]<br>...
        </div>
        <div class="hurl-part-2">
            [Query]<br>...
        </div>
        <div class="hurl-part-2">
            [Form]<br>...
        </div>
        <div class="hurl-part-2">
            [BasicAuth]<br>...
        </div>
        <div class="hurl-part-2">
            [Cookies]<br>...
        </div>
        <div class="hurl-part-2">
            ...
        </div>
        <div class="hurl-part-2">
            ...
        </div>
        <div class="hurl-part-3">
            {<br>
            &nbsp;&nbsp;"type": "FOO",<br>
            &nbsp;&nbsp;"value": 356789,<br>
            &nbsp;&nbsp;"ordered": true,<br>
            &nbsp;&nbsp;"index": 10<br>
            }
        </div>
    </div>
  </div>

  <p>
    The entire (in sum and parts) response spec section below is optional.
  </p>

  <div class="hurl-structure">
    <div class="hurl-structure-col-0">
        <div class="hurl-part-0">
            HTTP 200
        </div>
        <div class=" hurl-part-1">
            content-length: 206<br>accept-ranges: bytes<br>user-agent: Test
        </div>
        <div class="hurl-part-2">
            [Captures]<br>...
        </div>
        <div class="hurl-part-2">
            [Asserts]<br>...
        </div>
        <div class="hurl-part-3">
            {<br>
            &nbsp;&nbsp;"type": "FOO",<br>
            &nbsp;&nbsp;"value": 356789,<br>
            &nbsp;&nbsp;"ordered": true,<br>
            &nbsp;&nbsp;"index": 10<br>
            }
        </div>
    </div>
</div>
</div>

!!! warning "Early days"
    hh200 is pre-1.0 (`0.0.1`). The language and the CLI may still change, and
    some commands are placeholders; the [CLI reference](usage/cli.md) marks them.
    If something isn't as documented here, please
    [open an issue](https://github.com/tbmreza/hh200/issues) or a pull request
    against [these docs](https://github.com/tbmreza/hh200-docs).
