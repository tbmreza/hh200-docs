# Roadmap

hh200 is at `0.0.1`. This page has two halves: the milestones that define each
major version, and the concrete work planned next. Nothing here has a date.

## Versions

Each version is defined by what it lets you do.

### Version 0 — Alpha: a Hurl alternative

- [ ] An honest script interpreter: a script that runs means exactly what it says.
      *Most of the language works today; see the [language reference](../language/index.md).*

### Version 1 — Beta: running distributed

- [ ] Load generation across several machines (containerized or ssh-based
      orchestration, undecided). *Today one process drives the load; see
      [scaling out](#scaling-out-past-one-process) below.*

### Version 2 — Stable: ecosystem enablement

- [ ] Syntax support and LSP in editors: Neovim, VS Code, Emacs. *Neovim and
      VS Code have highlighting; Neovim has an LSP client.*
- [ ] "Copy as hh200" in Postman and httpie.
- [ ] A TUI.
- [ ] Prebuilt packages for Debian, Nix and Docker Hub. *npm and pacman exist.*
- [ ] Presence in learnxinyminutes, cheat.sh, awesome lists, and LLM context.

### Version 3 — Maintenance: pushing benchmarks

- [ ] Lexer rewrite.
- [ ] Dependency rewrites.

## Near term

### Correctness first

- Enforce one run at a time, and treat a run whose control socket no longer
  answers as stale.
- Settle on one version number across the package, changelog and releases.
- Implement `hh200 analyze` (static check without sending) and `hh200 generate`
  (HTML report), which are placeholders today.

### More from the MCP server

- `run_script`, confined to `HH200_SCRIPT_ROOT` like dashboard runs.
- `get_run` and `list_runs` to read results back.
- Refuse runs with `duration > 0` or `nvu > 1` unless the caller explicitly
  allows them, since load runs repeat side effects.
- `translate_curl`.

### The language

- Assert that a list *contains* a captured value, e.g. that a post shows up
  somewhere in a feed, not only at `items[0]`.
- Retry a request until an assert passes or a deadline passes, to measure how
  long a change takes to propagate.
- The planned [BEL helpers](../language/asserts.md#planned): dates, random
  values, regex matching.
- curl front end: map `--data @FILE` onto `file,` values and `-F` onto
  `[MultipartFormData]`.

### 10,000 connections per process

In order, each step measured by the connection benchmark:

1. Measure: time to connect, requests/s, memory per VU, GC share.
2. Build and test on native Windows.
3. A pre-flight check that computes the per-target connection budget for the
   current OS and warns before a run exceeds it.
4. Raise the open-files limit automatically at startup.
5. `--ramp-up` on the CLI, so 10k VUs don't open 10k connections in one burst.
6. Bound the request-capture queue under load, recording bodies only for
   failures and a sample.
7. Cut memory per VU.
8. `--source-addr` to multiply the port budget.

### Request-count and arrival-rate runs

- `--requests N`: stop after N requests across all VUs.
- `--rate R`: send at R requests/s whatever the response time (an open model),
  with `--nvu` as the concurrency cap, and report achieved vs requested rate.

### Scaling out past one process

- `--start-at TIME` so several processes start together.
- `--shard i/n` so each process takes its share of the rate, requests and VUs.
- `hh200 merge a.db b.db …` to combine their databases into one run.

The detailed, living version of this list is
[`ROADMAP.md`](https://github.com/tbmreza/hh200/blob/main/ROADMAP.md) in the main
repository.
