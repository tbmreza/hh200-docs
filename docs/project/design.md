# Design decisions

Why hh200 is built the way it is. Each decision names what it costs.

## Language

| Decision | Why | Cost |
|---|---|---|
| **Grammar derived from Hurl's** | An existing ecosystem and muscle memory; no stylistic inventions. | Inherits Hurl's choices, including ones we might have made differently. |
| **Fail fast, no skip** | A working server is the only result that matters, so the first unmet expectation ends the run. | No pass percentage; you can't see how the rest would have fared. |
| **Success as the default expectation** | A request with no response part expects `200`. You declare what success means; hh200 points at the declaration the server disagreed with. | — |
| **JSON body asserted as a subset** | Responses grow fields; tests shouldn't break when they do. | An unexpected extra field never fails a test. |
| **Embedded expression language (BEL)** | One evaluator for templates, captures and asserts. | Binary size. |
| **Typed captures** | A captured `5` stays a number, so `== 5` behaves as you'd expect. | `ID == "5"` fails on a numeric capture. |
| **Case-insensitive header names** | HTTP says so. | — |
| **Checked before sending** | Bad dependencies are a parse error; a request with an unbound variable is never sent. | Some dynamic patterns aren't expressible. |

## Runtime

| Decision | Why | Cost |
|---|---|---|
| **Haskell, single binary** | Lightweight threads make thousands of virtual users cheap; one file to install. | A large binary (~60 MB) and a less common contributor language. |
| **One courier thread per virtual user** | Each VU runs the whole script with its own state; simple to reason about. | Closed-loop load: throughput falls when the server slows. An open model (`--rate`) is planned. |
| **One shared TLS context** | 1,000 VUs used to take 13.7 s and 1.5 GB just to load CA stores; now 0.3 s and 2 MB. | — |
| **Single-machine load first** | Doing one machine well comes before distribution. | Very large tests need several processes, coordinated by hand for now. |
| **SQLite for every run** | Zero setup, queryable, one file to share. | One writer; capture can bottleneck under heavy load. |
| **Unix socket control channel** | Pause/resume/stop from the dashboard, MCP or anything else. | One run at a time. |
| **Never run a shell for `--curl`** | A pasted snippet can only ever make one HTTP request. | Only a subset of shell syntax is understood. |
| **Dashboard scripts confined to `HH200_SCRIPT_ROOT`** | A web UI shouldn't read arbitrary files. | CLI runs are deliberately not confined. |

## Tooling

| Decision | Why |
|---|---|
| **Alex lexer + Happy parser** | A real LR grammar, rather than an ad-hoc parser. |
| **LSP in the same binary** | The editor uses the very parser that runs the script, so they can't disagree. |
| **curl's test suite for conformance** | curl's HTTP tests are the closest thing to a reference for what a client should send and accept. See [Contributing](../contributing/index.md#conformance-tests-from-curl). |
