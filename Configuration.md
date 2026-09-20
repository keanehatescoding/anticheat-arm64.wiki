# Configuration

Three separate surfaces: module parameters (set at `insmod` time), daemon
environment variables (read at startup), and report-server flags. Nothing here
is configured through a config file.

---

## Module parameters

All are `insmod`-time settable, mode `0600`, and **read-only at runtime**.

| Parameter | Type | Default | Meaning |
| --- | --- | --- | --- |
| `ac_policy` | bitmask | bit 0 set | bit 0 = SIGKILL ptrace / `process_vm` offenders |
| `ac_verbose` | bool | off | extra diagnostics in `dmesg` |
| `ac_scan_window` | ulong | 32 MB | syscall-table scan window, forward and backward |

```sh
sudo insmod anticheat.ko ac_policy=0        # log-and-deny only, no kill
sudo insmod anticheat.ko ac_verbose=1
```

### `ac_scan_window`

Clamped to 1–256 MB. Needs no rebuild and no DKMS interaction — set it
persistently on any installed system via modprobe.d:

```sh
echo "options anticheat ac_scan_window=67108864" | sudo tee /etc/modprobe.d/anticheat.conf
sudo rmmod anticheat && sudo modprobe anticheat   # or reboot
```

**Only raise it if `dmesg` reports the syscall table was not found and suggests
a larger window.** Large debug or KASAN images can push the table further out
than the default covers. Raising it otherwise just lengthens the scan.

If discovery fails, `anticheat syscalls` reports `baseline_ready == 0` — the
boot-time handler-address snapshot could not be captured either.

---

## Daemon environment variables

These are the complete set. Everything else `AC_*` in the source is a
compile-time constant, not a tunable.

### Reporting

| Variable | Default | Meaning |
| --- | --- | --- |
| `AC_REPORT_URL` | unset | `host:port` for TCP, or `unix:///path/to/socket`. **Unset = reporting is a complete no-op, no network activity at all.** |
| `AC_REPORT_KEY` | unset | bearer token sent as `Authorization: Bearer` |

Both must be set for reporting to happen. See
[Report Server](Report-Server).

> `getaddrinfo()` is not timeout-bounded. Use a literal IP in `AC_REPORT_URL`
> if DNS latency matters for your deployment. Connect, send and receive are all
> bounded to 3 s.

### Baseline storage

| Variable | Default | Meaning |
| --- | --- | --- |
| `AC_BASELINE_DIR` | `/var/lib/anticheat/baselines` | where memory-integrity baselines live |

One file per path, named by a SHA-256 of that path, up to 256 segment records
per file. Layout detail in
[Detections](Detections#memory-integrity-baselines).

### Check intervals

All in **seconds**. A malformed value — non-numeric, trailing garbage, empty,
zero, negative, or out of `int` range — falls back to the default rather than
silently misbehaving on an operator typo.

| Variable | Default | Controls |
| --- | --- | --- |
| `AC_BASELINE_CHECK_INTERVAL` | 60 | re-hash protected executables vs saved baselines |
| `AC_SCAN_CHECK_INTERVAL` | 30 | VMA scan: RWX + anon-exec growth |
| `AC_RENDER_HOOK_CHECK_INTERVAL` | 30 | Vulkan / GLX / EGL present-call hook check |
| `AC_IMPLICIT_LAYER_CHECK_INTERVAL` | 30 | implicit Vulkan-layer manifest re-scan |
| `AC_LD_PRELOAD_CHECK_INTERVAL` | 10 | `LD_PRELOAD` check (warns at most once per pid) |
| `AC_VK_LAYER_CHECK_INTERVAL` | 10 | Vulkan layer env-var check (once per pid) |

Syscall integrity (5 s) and module visibility (10 s) are **not** overridable.

These exist primarily so `test.sh` can drive the monitoring loop through
several cycles without waiting minutes. Lowering them in production buys
faster detection at the cost of more scanning; the per-check noise-control
designs described in [Monitoring Daemon](Monitoring-Daemon) hold regardless of
interval.

---

## Notable compile-time constants

Not configurable, but worth knowing when reading output or filing a bug.

| Constant | Value | Meaning |
| --- | --- | --- |
| `AC_MAX_PROTS` | 64 | protected process registry capacity |
| `AC_MAX_VMAS` | 4096 | VMA snapshot cap; `truncated` reported when hit |
| `AC_MAX_EVENTS` | 64 | event ring size |
| `AC_MAX_MODS` | 1024 | module walk cap |
| `AC_MAX_COMM` | 16 | comm length, kernel-wide |
| `AC_VMA_PATH` | 128 | VMA path string length |
| `AC_HASH_CAP` | 16 MB | max bytes hashed per mapping |
| `AC_BASELINE_MAX_RECORDS` | 256 | segment records per baseline file |
| `AC_PROTECT_COMM_MAX` | 256 | max pids matched by one `--comm` |
| `AC_HOOK_CHECK_MIN/MAX_BYTES` | 8 / 512 | render-hook comparison clamp |
| `AC_MANIFEST_MAX_BYTES` | 64 KB | max Vulkan manifest size parsed |
| `AC_ENVIRON_BUF` | 256 KB | max `/proc/<pid>/environ` read |
| `AC_REPORT_TIMEOUT_SEC` | 3 | connect/send/recv bound |
| `AC_REPORT_FAIL_THRESHOLD` | 3 | consecutive failures before backoff |
| `AC_REPORT_COOLDOWN_SEC` | 60 | backoff duration |
| `AC_GET_EVENTS_MAX_BLOCK_MS` | 1000 | kernel clamp on a caller's requested block time |

---

## Report-server flags

`server/ac_server.py`. Every flag has an `AC_SERVER_*` environment equivalent
for the keys.

| Flag | Default | Meaning |
| --- | --- | --- |
| `--host` | `127.0.0.1` | TCP bind address |
| `--port` | `8787` | TCP port |
| `--unix-socket PATH` | off | listen on `AF_UNIX` instead; `--host`/`--port` ignored |
| `--db` | `ac_server.db` | SQLite path |
| `--report-key` | `$AC_SERVER_REPORT_KEY` | token for `POST /report` |
| `--admin-key` | `$AC_SERVER_ADMIN_KEY` | token for ban/unban/query |
| `--report-key-old` | `$AC_SERVER_REPORT_KEY_OLD` | previous key, accepted during a rotation window |
| `--admin-key-old` | `$AC_SERVER_ADMIN_KEY_OLD` | same, admin tier |
| `--rate-limit` | 60 | max requests per window, per source IP, **every** endpoint |
| `--rate-window` | 60 | window in seconds |
| `--max-connections` | see `DEFAULT_MAX_CONNECTIONS` | concurrent handler threads; excess get an immediate 503 |
| `--max-reports-per-client` | 1000 | stored `reports` rows per `client_id`, oldest trimmed; 0 disables |
| `--trust-proxy` | off | trust the **last** hop of `X-Forwarded-For` |

Both keys are **required** — the server refuses to start with no auth
configured rather than defaulting to open. A key can never be valid for both
tiers at once, `-old` included; the server refuses to start on a collision.

`--trust-proxy` is rejected outright alongside `--unix-socket`: trusting a
client-supplied header on a local socket would just let that client forge its
own `source_addr`.

Deployment, rotation procedure, and backups: [Report Server](Report-Server).

---

## Mock environment variables

Only meaningful under `LD_PRELOAD=test/libmock_anticheat.so`. Development tool
only — the mock never loads code into the kernel.

| Variable | Meaning |
| --- | --- |
| `AC_MOCK_STATE` | file where mock state persists across CLI invocations |
| `AC_MOCK_ROOT` | simulate privilege; without it the mock's own capability check rejects everything |
| `AC_MOCK_HOOKED` | simulate a hooked syscall table |
| `AC_MOCK_REDIRECT` | simulate an in-text syscall redirect |
| `AC_MOCK_CHECKSUM_ONLY` | simulate whole-table checksum mismatch with no per-slot flag |
| `AC_MOCK_ATTACK` | simulate a ptrace attack |
| `AC_MOCK_PF_KTHREAD` | simulate a kernel-thread target |
| `AC_MOCK_VERSION` | override the reported `AC_IOCTL_VERSION` |

The mock always injects one `hidden_rootkit` module, so the hidden-module path
is exercised on every run. See [Testing](Testing).
