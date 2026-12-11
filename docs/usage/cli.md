# CLI reference

```
hh200 [SOURCE] [options]
hh200 COMMAND [options]
```

`hh200 --help` and `hh200 COMMAND --help` print the same information.

## Running a script

```sh
hh200 flow.hhs                          # run once
hh200 flow.hhs -n 50 -t 60              # 50 virtual users for 60 seconds
hh200 --call 'GET http://localhost:8080/health'
hh200 --curl request.sh                 # run a curl snippet
```

| Option | Description |
|---|---|
| `SOURCE` | Path of the `.hhs` script (or snippet, with `--call` / `--curl`). |
| `-n`, `--nvu N` | Number of virtual users. Default `1`. |
| `-t`, `--duration S` | Keep repeating the script for `S` seconds. Default `0`: each virtual user runs the script once. |
| `--var NAME=VALUE` | Bind `{{NAME}}`. Repeatable. Wins over `HH200_VAR_NAME`. |
| `-C`, `--call` | `SOURCE` is the script text itself, not a path. |
| `--curl` | `SOURCE` is a [curl snippet](curl.md) file, or `-` for stdin. |
| `--emit-hhs` | With `--curl`: print the equivalent `.hhs` script instead of running it. |
| `--cacert PATH` | Also trust the CA certificate(s) in `PATH`, a PEM file or a directory. Repeatable. See [HTTPS](https.md). |
| `-k`, `--insecure` | Don't verify TLS certificates. Prefer `--cacert`. |
| `-V`, `--version` | Print the version (and commit, for nightlies) and exit. |
| `-h`, `--help` | Show help. |

Ctrl+C stops a run cleanly and records it; a second Ctrl+C kills the process.

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Every request met every expectation. hh200 prints nothing. |
| `1` | A parse error, an unbound variable, a connection or TLS error, or an unmet expectation. The reason is printed on stderr. |

## Commands

### `hh200 browse`

Start the [dashboard](dashboard.md).

| Option | Description |
|---|---|
| `-p`, `--port PORT` | HTTP port. Default `8089`. |

### `hh200 lsp`

Run the language server for [editors](editors.md).

| Option | Description |
|---|---|
| `--tcp PORT` | Serve on `127.0.0.1:PORT` instead of stdio. |

### `hh200 --mcp-stdio`

Run the [MCP server](editors.md#mcp-server) over stdio.

### Not implemented yet

These commands are listed in `--help` but stop with an error in `0.0.1`:

| Command | Intended use |
|---|---|
| `hh200 analyze [SOURCE] [--json] [-o PATH]` | Resolve configuration and statically check a script without sending anything. |
| `hh200 generate [-o PATH]` | Write an HTML report of the latest run. |

Until `analyze` lands, an editor with the [language server](editors.md) or the
MCP `validate_script` tool will report parse errors without running anything.

### Deprecated flags

| Old | Use instead |
|---|---|
| `-d`, `--lsp PORT` | `hh200 lsp --tcp PORT` |
| `--lsp-stdio` | `hh200 lsp` |
| `-F`, `--debug-config` | `hh200 analyze` |

## Environment variables

| Variable | Effect |
|---|---|
| `HH200_VAR_NAME` | Binds `{{NAME}}`, like `--var NAME=…`. |
| `HH200_SQLITE` | Path of the SQLite database. Default `$XDG_DATA_HOME/hh200/hh200.sqlite` (`~/.local/share/hh200/`). |
| `HH200_SCRIPT_ROOT` | Directory that dashboard runs may read scripts and files from. Default: the working directory. |
| `HH200_CONTROL_SOCKET` | Unix socket a run listens on for pause/resume/stop. Default `/tmp/uds_socket`. |
| `HH200_DEBUG` | When set, print each request, response and the bound variables to stderr. |
