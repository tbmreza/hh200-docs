# Email with an attachment

Send one email with an image attached through the
[Resend](https://resend.com) API.

```hhs title="send_email.hhs"
POST https://api.resend.com/emails
Authorization: Bearer {{RESEND_API_KEY}}
Content-Type: application/json
[Vars]
IMG_BASE64: base64-file,photo.png
{
  "from": "sender@example.com",
  "to": ["recipient@example.com"],
  "subject": "Email with local image",
  "html": "<p>See attached image.</p>",
  "attachments": [ { "filename": "photo.png", "content": "{{IMG_BASE64}}" } ]
}
HTTP 200
[Captures]
EMAIL_ID: {{jsonpath "$.id"}}
```

```sh
HH200_VAR_RESEND_API_KEY=re_… hh200 send_email.hhs
```

- The API key comes from outside the script. If it's missing, hh200 stops
  before sending anything.
- `base64-file,photo.png` reads `photo.png` from the script's directory and
  binds its base64 encoding.
- The `Authorization` header is stored as `[REDACTED]` in the run database.

!!! warning "Don't load-test this"
    With `--nvu` or `--duration`, every iteration sends another email.

The same request as a curl snippet, and how hh200 runs it without a shell, is on
the [curl snippets](../usage/curl.md#example-an-email-with-an-attachment) page.
