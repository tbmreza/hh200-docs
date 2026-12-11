# curl snippets

API docs, browser dev tools and colleagues all hand you curl commands. hh200 can
run one directly, or turn it into a `.hhs` script you can extend.

```sh
hh200 --curl send.sh              # run it
hh200 --curl send.sh --emit-hhs   # print the .hhs equivalent
pbpaste | hh200 --curl -          # read from stdin
```

Given `send.sh`:

```sh
TOKEN=abc
curl -s -X POST http://localhost:8080/echo \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"hello": "world"}'
```

`--emit-hhs` prints:

```hhs
POST http://localhost:8080/echo
Authorization: Bearer {{TOKEN}}
Content-Type: application/json
[Vars]
TOKEN: abc
{"hello": "world"}
HTTP 200
```

## Never a shell

hh200 doesn't hand the snippet to bash. It reads a fixed subset of shell syntax
itself, and refuses anything else with the line and column, so a pasted snippet
can't run anything but the one HTTP request.

What it accepts:

- `NAME=value` and `export NAME=value` lines before the curl command.
- `NAME=$(base64 -w 0 PATH)` (also `-w0`, `-i PATH`, `< PATH`), which becomes a
  [`base64-file,PATH`](../language/variables.md#vars) variable.
- One `curl` command, with `\` line continuations, `'…'` and `"…"` quoting, and
  `$NAME` / `${NAME}`, which become `{{NAME}}`.
- Flags: the URL (or `--url`), `-X`, `-H`, `-d`, `--data`, `--data-raw`,
  `--data-binary`, `--json`. `-s -S -v -L -f -i` are accepted and ignored.
- `--data-binary @-` with a heredoc (`<<EOF`, `<<-EOF`, `<<'EOF'`).

What it refuses: pipes, `;`, `&&`, other command substitutions, redirections,
and any other flag. `--data @FILE` and `-F` aren't supported yet.

## Example: an email with an attachment

```sh
IMG=$(base64 -w 0 photo.png)
curl -X POST https://api.resend.com/emails \
  -H "Authorization: Bearer $RESEND_API_KEY" \
  -H 'Content-Type: application/json' \
  --data-binary @- <<EOF
{
  "from": "sender@example.com",
  "to": ["recipient@example.com"],
  "subject": "Photo",
  "attachments": [{ "filename": "photo.png", "content": "$IMG" }]
}
EOF
```

`$RESEND_API_KEY` isn't assigned in the snippet, so it becomes an external
variable: pass `--var RESEND_API_KEY=…` or set `HH200_VAR_RESEND_API_KEY`.

`--cacert` and `--insecure` apply to `--curl` runs too.
