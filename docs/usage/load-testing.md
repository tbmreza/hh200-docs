# Load testing

There is no separate load-test format. Any script becomes a load test when you
give it virtual users and a duration:

```sh
hh200 checkout.hhs --nvu 200 --duration 120
```

## How virtual users behave

- Each **virtual user** (VU) runs the whole script, top to bottom, with its own
  captures. Two VUs never share a token they captured.
- With `--duration S`, each VU starts the script again as soon as it finishes,
  until `S` seconds have passed. Without it, each VU runs the script once.
- VUs are **closed-loop**: a VU sends its next request when the previous
  response arrives. So throughput is roughly `nvu / response time`, and it drops
  when the server slows down.
- **Fail fast applies to load too.** The first unmet expectation in any VU
  stops the run and exits with `1`. A load test here answers "does it still
  behave correctly at this load?", not "what percentage succeeded?".
- Each request carries an `x-hh-vu` header naming the VU that sent it, so you can
  tell users apart in server logs.

!!! warning "Load runs repeat side effects"
    Every iteration re-sends every request. A script that sends an email or
    charges a card will do so `nvu × iterations` times. Point load tests at test
    environments, and use idempotency keys where the API supports them.

## Results

Every request (method, URL, status, timing, sizes, and headers and bodies up to
64 KB) is stored in [SQLite](dashboard.md#the-database), one row per request,
tagged with its run and VU. `hh200 browse` shows them.

## How far one machine goes

One `hh200` process aims to hold **10,000 concurrent connections**, one per VU,
to one target. Measurements so far, on a 20-core WSL2 machine against a local
server:

| VUs | all connected after | requests/s | peak memory |
|---:|---:|---:|---:|
| 1 | 0.05 s | 180 | 67 MB |
| 1,000 | 0.42 s | 4,976 | 229 MB |
| 4,000 | 0.97 s | 4,587 | 488 MB |

Expect about 60 KB of memory per VU. Throughput currently levels off around
5,000 requests/s per process, whatever the VU count; that ceiling is being
investigated. What usually limits connections first is the operating system:

| | Linux | Windows | WSL2 |
|---|---|---|---|
| Ephemeral ports per source address | ~28k per destination | ~16k, shared with every other program | NAT mode: as Linux. Mirrored mode: ~4k |
| Open files | soft limit often 1,024: raise it with `ulimit -n` | — | usually high |

On mirrored-mode WSL2, 10,000 VUs against one address stop at about 4,094
connections. Switch to `networkingMode=nat` in `.wslconfig`, or spread the VUs
over several target addresses.

## Sizing a requirement

Load requirements usually arrive as "N requests in T". Turn that into hh200
settings in three steps.

**1. Restate it as a rate.** "A million requests in 5 minutes" is
1,000,000 / 300 s ≈ **3,334 requests/s**, sustained. (If someone really means a
million requests in flight at the same instant, that's a million open
connections, a very different and rarely needed test.)

**2. Get concurrency from Little's law.** Connections needed = rate × response
time. Size by the slow end (p99), because slow responses hold connections
longest:

| p99 response time | VUs needed at 3,334 req/s |
|---|---|
| 50 ms | 167 |
| 200 ms | 667 |
| 1 s | 3,334 |
| 3 s | 10,000 |

**3. Run it and check the count.** Each VU repeats the script, so requests =
iterations × requests per script:

```sh
hh200 script.hhs --nvu 1000 --duration 300
```

Check in the dashboard that the run reached the request count you need; if not,
raise `--nvu`. At ~5k requests/s per process today, a 3.4k requests/s target
fits with little margin, so plan for two processes.

!!! tip "Watch the load generator, not just the target"
    If the machine running hh200 is CPU-bound, the latencies measure hh200, not
    your server. Keep it under about 70% CPU, and run it close to the target
    (same region or network) so you measure the server rather than the internet.

## Planned

These are designed but not built yet; see the [roadmap](../project/roadmap.md).

- `--requests N`: stop after exactly N requests.
- `--rate R`: an open model that sends at R requests/s whatever the response
  time, with `--nvu` as a cap.
- `--ramp-up`: start VUs gradually instead of all at once.
- A pre-flight check that warns when `--nvu` exceeds what the OS allows.
- `--source-addr` to multiply the port budget, and `--start-at`, `--shard i/n`
  and `hh200 merge` to run several processes or machines as one test.
