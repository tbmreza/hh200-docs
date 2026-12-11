# Hello world

```hhs title="hello.hhs"
GET http://httpbin.org/get
HTTP 200
```

```console
$ hh200 hello.hhs
$ echo $?
0
```

No output means every expectation held. Change `HTTP 200` to `HTTP 201` and run
it again:

```console
$ hh200 hello.hhs
status=Status {statusCode = 200, ...}, expect=[Status {statusCode = 201, ...}]
...
$ echo $?
1
```

You can also skip the file for a quick check:

```sh
hh200 --call 'GET http://httpbin.org/get'
```

Next: [log in, then call the API](login-flow.md).
