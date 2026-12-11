# HTTPS

`https://` URLs work out of the box. hh200 verifies the server's certificate and
host name against the system CA store, and a failed check stops the run with the
reason:

```console
error: GET https://dev.local/: TLS: handshake failed: certificate has unknown CA
```

## Servers with their own CA

For a server the system doesn't trust, such as a dev server with its own CA,
add that CA rather than turning verification off:

```sh
hh200 --cacert dev-ca.pem flow.hhs
```

- `--cacert PATH` takes a PEM file (one or more certificates) or a directory of
  them, and adds them to the system store. Repeat it for several.
- Host names are still checked.
- A path with no certificates in it is an error before anything is sent.

## Skipping verification

```sh
hh200 --insecure flow.hhs    # or -k
```

The connection is still encrypted, but any certificate is accepted, so anyone
on the network path can impersonate the server. hh200 prints a warning on every
such run. Prefer `--cacert`.

Both flags also apply to [`--curl`](curl.md) runs. Runs started from the
[dashboard](dashboard.md) always verify against the system store.

## Known limitations

- TLS 1.2 servers must support the Extended Main Secret extension (RFC 7627).
  Older servers fail with `peer does not support Extended Main Secret`.
- Some servers fail the handshake with `cannot verify CertificateVerify` even
  though curl connects fine. httpbin.org is one. Plain `http://` works for those
  in the meantime.
