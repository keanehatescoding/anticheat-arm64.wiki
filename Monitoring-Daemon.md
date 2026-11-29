# Monitoring daemon

`anticheat start` is the thing that actually runs continuously. Everything
else in the CLI is a one-shot view of state the daemon maintains anyway.

```sh
sudo ./anticheat start              # daemonize
sudo ./anticheat start --foreground # stay attached (systemd, debugging)
```

## Startup sequence

1. **Opens `/dev/anticheat`** — which implicitly pins the module for as long as
   the fd is held.
2. **Protects its own pid** (`AC_IOCTL_ADD_PROC` in `cmd_start()`), so it can't
   simply be ptrace-attached or debugged away.
3. **Runs `vmcheck` once** and logs the result. Not re-polled: unlike every
   process-specific check below, whether the OS itself is virtualised cannot
   change mid-session.

## The check schedule

| Check | Interval | Override | Cadence notes |
| --- | --- | --- | --- |
| Event ring drain | continuous, blocking | — | blocks interruptibly up to 1 s per call rather than spinning |
| Syscall integrity | 5 s | — | both range and boot-baseline checks |
| Module visibility | 10 s | — | kernel list vs `/proc/modules` |
| VMA scan (RWX + anon-exec) | 30 s | `AC_SCAN_CHECK_INTERVAL` | per-pid baseline delta |
| Render-hook check | 30 s | `AC_RENDER_HOOK_CHECK_INTERVAL` | all three graphics APIs |
| Implicit Vulkan layers | 30 s | `AC_IMPLICIT_LAYER_CHECK_INTERVAL` | re-scans every cycle, warns on growth |
| Memory baselines | 60 s | `AC_BASELINE_CHECK_INTERVAL` | only pids that have a saved baseline |
| `LD_PRELOAD` | 10 s | `AC_LD_PRELOAD_CHECK_INTERVAL` | **at most once per pid** |
| Vulkan layer env vars | 10 s | `AC_VK_LAYER_CHECK_INTERVAL` | **at most once per pid** |

## Three different noise-control designs, and why each is what it is

This is the part worth understanding before tuning anything.

### Silent unless something is found

Baselines, render hooks, and anon-exec growth log **nothing** on a clean pass.
A clean result every cycle for every protected process would be log volume, not
signal.

### Warn once per pid — the environ-based checks

`/proc/<pid>/environ` is a live read of the process's own environment memory,
so a process can overwrite it after launch (see
[Detections](Detections#ld_preload-and-vulkan-layer-detection)). In the common
case the values don't change, and re-warning about the same `LD_PRELOAD` every
10 seconds forever would be pure noise, so `check_ld_preload_periodic()` and
`check_vk_layers_periodic()` warn at most once per pid. When nothing is found the
periodic check stays silent; an unreadable/oversized environ (≥ `AC_ENVIRON_BUF`)
logs a once-per-pid *inconclusive* warning instead.

### Baseline-then-growth — anon-exec and implicit layers

Whatever is already present the first time a pid is observed becomes that pid's
baseline, silently. Only a later *increase* is the signal.

- **Anon-exec** (`anon_baseline_check()`): this is exactly what keeps `vdso`
  and `vvar` quiet without allowlisting them by name — they're present from
  process start and never change.
- **Implicit Vulkan layers** (`check_implicit_layers_periodic()`): reuses the
  same design, but re-scans **every cycle** rather than once per pid, because
  manifest files live on disk and can change while a session is running.
  Treating the once-per-pid environ logic as a model here would be wrong.

## Baseline checking never auto-trusts

`check_baselines_periodic()` re-hashes every protected process's executable,
file-backed mappings against whatever baseline was **already saved** for them
via `scan --hash --save`.

It never creates one. A process with no saved baseline is silently skipped, not
auto-trusted — because the alternative is baselining whatever state the process
happens to be in, cheat included. Only an operator running `--save` on a binary
they have verified clean establishes ground truth.

## Logging and the report threshold

Alerts go to syslog (`LOG_AUTH`) and `/var/log/anticheat.log`.

The auto-report hook in `logmsg()` fires only at `pri <= LOG_CRIT`. That single
threshold is what separates the two classes of finding:

- **`LOG_ALERT` / `LOG_CRIT`** — syscall hook, hidden module, ptrace denial,
  baseline tamper, anon-exec growth, render hook. Reported if
  `AC_REPORT_URL` is set.
- **`LOG_WARNING`** — `LD_PRELOAD`, Vulkan layers, VM presence, and anon-exec
  growth on a `--jit`-allowlisted pid. Visible to an operator, but never
  accumulates as a report against a `client_id`.

## Reporting

Entirely opt-in via two environment variables:

```sh
AC_REPORT_URL=host:port
AC_REPORT_KEY=<report-key>
```

Unset — the default — reporting is a complete no-op with **no network activity
at all**.

When set, every qualifying detection is POSTed as
`{client_id, event_type, detail, ts}`. `client_id` is `/etc/machine-id`,
falling back to the hostname.

### A hung server cannot stall detection

Connect, send and receive are all bounded to 3 s.
`ac_connect_timeout()` does a non-blocking connect plus `poll()`, because
`SO_SNDTIMEO`/`SO_RCVTIMEO` alone do not bound `connect()` itself on Linux — a
host that blackholes SYN packets rather than refusing them would otherwise hang
for the kernel's full TCP retry timeout instead of 3 seconds.

A failed or partially-sent report logs a local warning and nothing more. It
never blocks or crashes the monitoring loop.

**`getaddrinfo()` is not itself timeout-bounded.** Configure `AC_REPORT_URL` as
a literal IP if that matters for your deployment.

### Unix-domain-socket transport

```sh
AC_REPORT_URL=unix:///run/anticheat/ac_server.sock
```

Sends the exact same HTTP/1.1 request over an `AF_UNIX` `SOCK_STREAM` socket.
The natural fit when daemon and server are co-located — and it removes the
plaintext-credential exposure entirely, since there is no network segment for
the `Authorization: Bearer` key to cross. Pair with
`ac_server.py --unix-socket PATH`. See [Report Server](Report-Server) and
[Threat Model](Threat-Model).

Plain `host:port` TCP keeps working unchanged. This is an additional option,
not a replacement.

### Backoff

After `AC_REPORT_FAIL_THRESHOLD` (3) consecutive failures the daemon backs off
for `AC_REPORT_COOLDOWN_SEC` (60) rather than retrying every event against an
endpoint that is plainly down. Both are compile-time constants, not tunables.

## Shutdown

`SIGTERM` triggers a graceful shutdown — the blocking event-ring wait is
interrupted (the ioctl returns `-EINTR`/`-ERESTARTSYS` rather than blocking
through the signal), the fd is closed, and the module's implicit pin is
released. The mock test suite exercises this path.

If the daemon was killed hard while holding an explicit `anticheat lock`, the
pin survives by design — run `anticheat unlock` to release it. See
[Troubleshooting](Troubleshooting).

## Running under systemd

There is no shipped unit for the daemon itself (`server/ac_server.service` is
for the report server). Use `--foreground` with `Type=simple` and let systemd
own the lifecycle.

Note the self-protection limit: it only stops ptrace-based attacks, via the
same kprobe everything else uses. It does **not** stop `SIGKILL` from a
root-privileged attacker, and nothing in this design can without a much larger
effort to hide and harden the daemon process — which brings its own
detection-evasion tradeoffs. See [Threat Model](Threat-Model).
