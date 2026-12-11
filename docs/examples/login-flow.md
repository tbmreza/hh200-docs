# Log in, then call the API

The most common shape of an API test: get a token, then use it.

```hhs title="login.hhs" linenums="1"
"login"
POST {{BASE}}/login
Content-Type: application/json
{ "username": "{{USER}}", "password": "{{PASSWORD}}" }
HTTP 200
[Captures]
TOKEN: {{jsonpath "$.token"}}

"login" then "profile"
GET {{BASE}}/me
Authorization: Bearer {{TOKEN}}
HTTP 200
[Asserts]
>jsonpath "$.username" == USER
>header "Content-Type" exists

"login" then "create item"
POST {{BASE}}/items
Authorization: Bearer {{TOKEN}}
{ "title": "milk", "qty": 2 }
HTTP 201
[Captures]
ITEM_ID: {{jsonpath "$.id"}}

"create item" then "read item"
GET {{BASE}}/items/{{ITEM_ID}}
Authorization: Bearer {{TOKEN}}
HTTP 200
{ "title": "milk", "qty": 2 }
```

- **Line 2:** `{{BASE}}` makes the host a parameter, so the same file runs
  against every environment.
- **Line 7:** the token is captured once and used by every later request.
- **Line 14:** asserts can compare against variables, not only literals.
- **Lines 24 and 30:** the ID the server assigned is captured as a number and
  reused in a URL.
- **Line 30:** the expected body is a subset: the response may have more fields.

Run it against staging, with the password coming from the environment:

```sh
export HH200_VAR_PASSWORD=…
hh200 login.hhs --var BASE=https://staging.example.com --var USER=bob
```

Then ask how it holds up with 100 users for two minutes:

```sh
hh200 login.hhs --var BASE=https://staging.example.com --var USER=bob -n 100 -t 120
```

Every virtual user logs in and gets its own token, because captures belong to
the virtual user that made them.
