# Dashboard & runs

Every run, from the CLI or the dashboard, is recorded in a local SQLite
database. The dashboard is a web UI over that database, served by the same
`hh200` binary.

```sh
hh200 browse              # http://localhost:8089
hh200 browse --port 9000
```

From the dashboard you can browse past runs and their requests, start a run from
a script, and pause, resume or stop the run in progress.

## Controlling a run

A running test listens on a Unix socket (`/tmp/uds_socket`, or
`HH200_CONTROL_SOCKET`) for `pause`, `resume` and `stop`. The dashboard's buttons
and the [MCP server](editors.md#mcp-server) both use it, for runs started from
the CLI as well as from the dashboard.

!!! note
    Only one run at a time is supported. Starting a second run while one is live
    isn't refused yet, but the control buttons keep talking to the first.

## Which files a dashboard run can read

A run started from the dashboard only reads scripts, and the files those
scripts name with [`file,` and `base64-file,`](../language/variables.md#vars),
under `HH200_SCRIPT_ROOT` (default: the directory you started `hh200 browse`
in). Paths are resolved, symlinks included, before the check. CLI runs aren't
confined.

```sh
HH200_SCRIPT_ROOT=~/api-tests hh200 browse
```

## The database

The database lives at `~/.local/share/hh200/hh200.sqlite`
(`$XDG_DATA_HOME/hh200`), or wherever `HH200_SQLITE` points. hh200 creates and
migrates it itself. It's ordinary SQLite, so you can query it directly:

```sh
sqlite3 ~/.local/share/hh200/hh200.sqlite \
  "select status_code, count(*), avg(duration_ms)
     from requests where run_id = (select max(id) from runs)
     group by status_code"
```

| Table | Holds |
|---|---|
| `runs` | One row per run: name, script, start and end time, status, number of VUs. |
| `requests` | One row per request: method, URL, status, duration, bytes, VU, error. |
| `request_headers` | Request and response headers. `Authorization` is stored as `[REDACTED]`. |
| `request_bodies` | Request and response bodies, truncated at 64 KB. |
| `metric_windows` | Aggregated latency and throughput per endpoint and time window. |

The full schema is in [Database schema](../contributing/database-schema.md).

To keep separate projects apart, give each its own database:

```sh
HH200_SQLITE=./runs.sqlite hh200 flow.hhs -n 100 -t 60
HH200_SQLITE=./runs.sqlite hh200 browse
```
