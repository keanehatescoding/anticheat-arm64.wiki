# Report server

`server/ac_server.py` — stdlib-only Python (`http.server` + `sqlite3`, zero
third-party dependencies). Report ingestion and ban lookup.

Everything else in this project is client-side detection with nowhere for the
result to go. This closes that gap — and it is **deliberately not an
enforcement point**, because this project has no game or matchmaking server to
enforce anything against. It is the API a real one would call.

## Endpoints

Two separate bearer-token tiers.

| Endpoint | Tier | Purpose |
| --- | --- | --- |
| `POST /report` | report-key | what the daemon sends |
| `POST /ban` | admin-key | `{client_id, reason}` |
| `POST /unban` | admin-key | `{client_id}` |
| `GET /banned/<id>` | admin-key | what a game server would call |
| `GET /reports/<id>` | admin-key | raw reports for a human to review |

## Running it

```sh
AC_SERVER_REPORT_KEY=<report-key> AC_SERVER_ADMIN_KEY=<admin-key> \
    ./server/ac_server.py --host 127.0.0.1 --port 8787 --db ac_server.db
```

Or over a Unix domain socket instead of TCP:

```sh
AC_SERVER_REPORT_KEY=<report-key> AC_SERVER_ADMIN_KEY=<admin-key> \
    ./server/ac_server.py --unix-socket /run/anticheat/ac_server.sock --db ac_server.db
```

Both keys are **required at startup** — it refuses to run with no auth
configured rather than defaulting to open. Client IDs are validated against a
bounded alnum/`.`/`_`/`-` pattern before touching the database, and report
bodies are capped at 4 KiB.

Full flag list: [Configuration](Configuration#report-server-flags).

## Connecting the daemon

```sh
AC_REPORT_URL=host:port  AC_REPORT_KEY=<report-key>  anticheat start
AC_REPORT_URL=unix:///run/anticheat/ac_server.sock  AC_REPORT_KEY=...  anticheat start
```

Unset, reporting is a complete no-op with no network activity at all. When set,
every detection logged at `LOG_ALERT`/`LOG_CRIT` is POSTed as
`{client_id, event_type, detail, ts}`, where `client_id` is `/etc/machine-id`
falling back to the hostname.

Heuristic findings log below that threshold on purpose and are never reported.
See [Detections](Detections#severity-and-what-feeds-the-ban-pipeline).

---

## Reports never auto-ban

A report is a client-side daemon's **unverified claim about itself**, produced
on the exact machine a cheat author controls. It can be wrong, spoofed, or
replayed by someone probing for false positives.

Accumulated reports are for a human to review via `GET /reports/<id>` before
deciding to `POST /ban`. Auto-banning on unverified client input would turn a
bug or a spoofed report into a banned real player — a worse failure mode than a
slower human-in-the-loop pipeline.

This is the same design instinct as `--hash --save` never auto-creating
baselines.

---

## Unix-domain-socket transport

`AC_REPORT_URL=unix:///path/to/socket` paired with
`ac_server.py --unix-socket PATH` sends the identical HTTP/1.1 request over an
`AF_UNIX` `SOCK_STREAM` socket instead of a network connection.

This is the natural fit when daemon and server are co-located — in practice the
more likely deployment than the LAN case — and it **removes the
plaintext-network-credential exposure entirely**, because there is no network
segment for the `Authorization: Bearer` key to cross.

It changes what the trust boundary *is*, not just how wide it is: filesystem
permissions on the socket path, rather than network reachability.

- The socket is created `0600` (owner-only, mirroring the DB file's own
  permissions) and that mode is **reapplied on every start**.
- A stale socket file from a previous run is unlinked before binding — but
  "stale" is checked, not assumed: binding refuses to touch the path if
  something is still listening on it, or if it exists and isn't a socket.

**Two consequences worth being explicit about:**

1. **The mode is not durably widenable.** A daemon running as a different user
   than the server cannot be accommodated by loosening the socket's group or
   ACL after the fact — the next start resets it to `0600`. The daemon and
   server must run as the same user, or the daemon as root.
2. **`0600` gates opening the socket, not the path.** It cannot stop someone
   who can write to the socket's *parent directory* from deleting or replacing
   the path before the server binds. Put the socket in a directory only the
   server's own user can write to, e.g. `/run/anticheat/` owned by the service
   user.

Rate limiting is per-source-IP, which doesn't mean much for a local socket:
every connection shares one fixed bucket and is recorded with
`source_addr: "unix"`. `--trust-proxy` is a TCP-only concept and is **rejected
outright** alongside `--unix-socket` — trusting a client-supplied header there
would just let that client forge its own identity.

Plain HTTP-over-TCP keeps working unchanged. This is additive.

---

## No TLS

`ac_server.py` speaks plain HTTP. It is meant for localhost/LAN, or behind a
reverse proxy that terminates TLS for anything reachable over an untrusted
network. **This is a real gap for a production deployment, not an oversight
being papered over** — this is the minimal version of the pipeline, not the
finished one.

The LAN case is narrower than it sounds: `Authorization: Bearer` keys go out in
plaintext. Fine on a network where no untrusted party can observe traffic; not
fine on a LAN an attacker or another tenant can sniff or sit on-path of, where
the reverse proxy is required, not optional.

If daemon and server are co-located, `--unix-socket` sidesteps this entirely
rather than working around it.

### Caddy

```caddy
ac.example.com {
    reverse_proxy 127.0.0.1:8787
}
```

### nginx

```nginx
server {
    listen 443 ssl;
    server_name ac.example.com;
    ssl_certificate     /etc/letsencrypt/live/ac.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/ac.example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:8787;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

Behind either, pass `--trust-proxy` so the rate limiter and each report's
recorded `source_addr` use the real client IP — the **last**, proxy-authored
hop of `X-Forwarded-For`. It's off by default because trusting that header from
anything other than a proxy you control lets a client spoof both.
`proxy_add_x_forwarded_for` appends rather than replaces, which is exactly what
`_client_ip()` depends on.

---

## Rate limiting

Every endpoint, not just `/report`, limited per source IP —
`--rate-limit`/`--rate-window`, default 60 requests per 60 s. This bounds two
different things: a compromised or misbehaving client flooding the ingestion
pipeline and the SQLite file, and an attacker hammering `/banned/<id>` to
enumerate client IDs or brute-force the admin key.

It's a **sliding-window** counter over the trailing window, so requests bunched
on both sides of a boundary can't combine into a burst the way a fixed-window
counter allows. Not built for distributed scale — enough to bound abuse against
a single small process, which is the deployment this targets.

`--max-connections` caps concurrent handler threads; excess connections get an
immediate `503` and close rather than spawning unbounded threads under a
many-slow-connection burst.

`--max-reports-per-client` (default 1000, 0 disables) caps stored `reports`
rows per `client_id`, trimming oldest on insert, so one spammy daemon can't
grow the SQLite file without bound.

---

## Failure behaviour

- An uncaught exception in a handler — a real disk-full or locked-database
  error, not just a bad request — returns a clean `500`, not a dropped
  connection with no response.
- A client disconnecting mid-response is handled quietly rather than logged as
  a bug.
- **`SIGTERM`** (what `systemctl stop` and most orchestrators send) triggers the
  same clean shutdown Ctrl-C already did. Previously only `SIGINT` was handled,
  and `SIGTERM`'s default disposition would have hard-killed the process with
  no Python cleanup at all.

---

## Deployment

`server/ac_server.service` is a ready-to-copy systemd unit: dedicated non-root
user, `Restart=on-failure`, and standard sandboxing directives
(`ProtectSystem=strict`, `NoNewPrivileges=true`, and friends — the process only
ever touches its own DB file and the network). It relies on the `SIGTERM`
handling above for a clean stop/restart, so no `KillSignal=` override is
needed. Install steps are in the comment block at the top of the file.

## Key rotation

Keys are static for the life of the process. To avoid a hard cutover where
every daemon and admin client must update in lockstep, each tier accepts one
additional `-old` key during a rotation window:

1. Restart with the **new** key as `--report-key`/`--admin-key` and the
   about-to-be-retired one as `--report-key-old`/`--admin-key-old`. Both are
   accepted.
2. Roll every daemon (`AC_REPORT_KEY`) and admin client onto the new key.
3. Restart once more without the `-old` flags.

This is **not zero-downtime in the connection sense** — `ac_server.service` is
a plain `Type=simple` unit with no socket activation, so `systemctl restart`
still stops the listener before starting the replacement, and a request
arriving in that gap is refused or times out like any other brief restart. What
the `-old` key avoids is a *coordinated* cutover.

## Backups

The `bans` table is the one piece of state that actually matters operationally;
`reports` is useful history but not authoritative. SQLite's online backup
handles this without stopping the server, via the external `sqlite3` CLI — a
separate package on most distros, not a Python dependency and not installed
just because `ac_server.py` imports the stdlib `sqlite3` module:

```sh
sudo install -d -m 0700 -o anticheat -g anticheat /var/lib/anticheat/backups
sqlite3 /var/lib/anticheat/ac_server.db \
    ".backup /var/lib/anticheat/backups/ac_server-$(date +%F).db"
```

**The backup directory must exist first** — `.backup` fails with "unable to
open database file" if its parent is missing; it won't create one. Run the
`sqlite3` line from cron or a systemd timer once that's in place. WAL mode is
already enabled (`Store._connect()`), so this doesn't block concurrent
reads/writes while it runs.

## Tests

| Test | Needs | Covers |
| --- | --- | --- |
| `server/test_server.sh` | nothing | full flow: report → review → ban → query → unban → query |
| `server/test_ratelimiter_unit.py` | nothing | `RateLimiter._buckets` actually shrinks after `_prune()` instead of growing one entry per source IP forever |
| `server/test_store_retention_unit.py` | nothing | per-client report retention trimming |
| `server/stress_test.sh` | nothing | `$STRESS_CONCURRENCY` workers hammering `/report` for `$STRESS_DURATION` s; every successful report lands durably and the server stays responsive |

The first three run on every push. `stress_test.sh` runs nightly
(`.github/workflows/stress.yml`); locally,
`STRESS_DURATION=1800 STRESS_CONCURRENCY=50 ./server/stress_test.sh` for a
longer soak.

`test.sh`'s baseline-tamper check additionally starts a real `ac_server.py` and
confirms the daemon's report actually arrives over real HTTP — proof the two
sides' wire format agrees, not just that each compiles.
