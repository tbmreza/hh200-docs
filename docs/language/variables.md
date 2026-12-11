# Variables & captures

`{{NAME}}` anywhere in a URL, header, request section or body is replaced by the
value bound to `NAME`. `{{ … }}` can also hold a whole
[expression](asserts.md#expressions), such as `{{jsonpath "$.id"}}` or
`{{100 * 24}}`.

A name can be bound in three ways, from outside the script to inside it:

| Source | Example | Scope |
|---|---|---|
| Command line | `--var TOKEN=abc` (repeatable) | whole run |
| Environment | `HH200_VAR_TOKEN=abc` binds `TOKEN` | whole run |
| `[Vars]` | `TOKEN: abc` in a request | that request onwards |
| `[Captures]` | `TOKEN: {{jsonpath "$.token"}}` in a response | later requests |

When `--var` and `HH200_VAR_*` both bind a name, `--var` wins.

## Unbound variables

If a request uses a bare `{{NAME}}` that nothing has bound, hh200 doesn't send
it. It names the variable and exits with `1`:

```console
$ hh200 login.hhs
error: login: unbound variable {{PASSWORD}}; bind with --var NAME=VALUE, HH200_VAR_NAME, [Vars] or [Captures]
```

This is what makes external variables a safe place for secrets: a missing API key
stops the run before anything leaves the machine.

## External variables

Use them for anything that changes between environments or shouldn't be in the
file: base URLs, credentials, user names.

```hhs
POST {{BASE}}/login
{ "username": "{{USER}}", "password": "{{PASSWORD}}" }
```

```sh
export HH200_VAR_PASSWORD=…        # from your secret store
hh200 login.hhs --var BASE=https://staging.example.com --var USER=bob
```

## `[Vars]`

`[Vars]` binds names just before its request is sent. Each entry can use
external variables and earlier captures, but not another entry of the same
block.

Two value forms read local files:

- `file,PATH` binds the file's text (it must be UTF-8).
- `base64-file,PATH` binds the base64 encoding of the file's bytes, for example
  an email attachment.

Relative paths resolve against the script's directory (the working directory
for `--call` snippets). [Dashboard runs](../usage/dashboard.md#which-files-a-dashboard-run-can-read)
only read files under `HH200_SCRIPT_ROOT`.

```hhs
POST https://api.resend.com/emails
Authorization: Bearer {{RESEND_API_KEY}}
Content-Type: application/json
[Vars]
IMG_BASE64: base64-file,photo.png
{
  "from": "sender@example.com",
  "to": ["recipient@example.com"],
  "subject": "Email with local image",
  "attachments": [ { "filename": "photo.png", "content": "{{IMG_BASE64}}" } ]
}
HTTP 200
```

## Captures

`[Captures]` binds names from the response so later requests can use them:

```hhs
POST http://localhost:8080/api/updates
{ "body": "hello" }
HTTP 201
[Captures]
UPDATE_ID: {{jsonpath "$.id"}}
AUTH: Bearer {{jsonpath "$.token"}}
```

**Captures keep their JSON type.** An entry that is exactly one template keeps
the value's type: on `{"id": 5}`, `UPDATE_ID` is the number `5`, so
`>jsonpath "$.id" == UPDATE_ID` passes, and a captured object or array stays an
object or array. A capture of a missing value is `null`.

An entry with text around its template, like `AUTH` above, is always a string.

## Templates in a JSON body

How a value is inserted depends on where the template sits:

- **Inside a JSON string**, `"user-{{ID}}"`, the value is escaped as string
  content.
- **Outside a string**, `{"id": {{ID}}}`, it's inserted as JSON: `5` stays a
  number, an object stays an object.
- **As the whole body**, `{{BODY}}`, a string value is sent as its text
  (`Content-Type: text/plain`), so `--var 'BODY={"a":1}'` sends that object; any
  other value is sent as JSON.

Outside bodies (in a URL, header or query), a number renders as its digits:
`/items/{{ID}}` becomes `/items/5`.

## Secrets in stored runs

Every run is stored in SQLite. The `Authorization` header is stored as
`[REDACTED]`, and failure output prints it that way too. Other headers and bodies
are stored as sent, so prefer `Authorization` for credentials.
