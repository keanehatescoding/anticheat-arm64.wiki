# Architecture

Three components, two of them required, one optional and in its own trust
domain.

```
┌────────────────────────────┐        ┌──────────────────────────────┐
│  userspace                 │ ioctl  │  kernel                      │
│  anticheat daemon/CLI      │◄──────►│  anticheat.ko (LKM)          │
│  · status / protect / scan │        │  · syscall table discovery   │
│  · baselines (SHA-256)     │        │  · syscall integrity checks  │
│  · monitor loop (start)    │        │  · module enumeration        │
└──────────────┬─────────────┘        │  · protected process registry│
               │ HTTP (opt-in,        │  · ptrace denial (kprobe)    │
               │  AC_REPORT_URL)      │  · fork/exec/exit tracing    │
               ▼                      │  · VMA scan (RWX + anon-exec)│
┌────────────────────────────┐        │  · event ring buffer         │
│  server/ac_server.py       │        └──────────────────────────────┘
│  (optional, separate host) │
│  · report ingestion        │
│  · ban list (SQLite)       │
└────────────────────────────┘
```

## The kernel module — `src/anticheat_module.c`

The root of trust. Everything else in the system depends on this being loaded
and uncompromised. It exposes a misc device at `/dev/anticheat` and nothing
else; there is no sysfs surface, no netlink, no procfs entry.

Its responsibilities:

- Locating and validating the syscall table without `kallsyms_lookup_name`
  (unexported since 5.7).
- Holding the **protected process registry** — `task_struct` references, not
  raw pid numbers, so the registry is namespace-safe and immune to pid reuse.
- Enforcing **ptrace / `process_vm_*` denial** from kprobe context.
- Tracing **fork / exec / exit** to maintain inheritance and emit events.
- Building **VMA snapshots** of a protected process's address space.
- Maintaining a fixed-size **event ring buffer** the daemon drains.

Detail: [Kernel Module](Kernel-Module) · [Detections](Detections)

## The daemon / CLI — `src/anticheat_daemon.c`

One binary, two personalities. As a CLI it is a thin, human-facing front end
to the ioctl interface. As a daemon (`anticheat start`) it is the thing that
actually runs continuously:

- Drains the kernel event ring.
- Re-runs the kernel-side checks on timers (syscall integrity, module
  visibility, VMA scans).
- Runs the checks the kernel has no business doing — SHA-256 baseline
  verification, ELF parsing for render-hook detection, `/proc/<pid>/environ`
  reads, Vulkan manifest enumeration.
- Optionally POSTs high-severity detections to the report server.
- Protects its own pid on startup, so it can't simply be ptrace-attached
  away.

Detail: [Monitoring Daemon](Monitoring-Daemon) · [CLI Reference](CLI-Reference)

## The report server — `server/ac_server.py`

Optional, stdlib-only Python (`http.server` + `sqlite3`), and **a separate
trust domain regardless of where it runs**. It ingests reports and serves ban
lookups; it is deliberately not an enforcement point, because this project has
no game or matchmaking server to enforce against. It is the API a real one
would call.

Unset `AC_REPORT_URL` — the default — and reporting is a complete no-op with
no network activity at all.

Detail: [Report Server](Report-Server)

## Why the split lands where it does

The dividing line is **what requires kernel privilege to observe, and what
doesn't**. Syscall table contents, the internal module list, ptrace
interception, and a coherent VMA snapshot all need ring 0. SHA-256 hashing,
ELF parsing, `/proc` reads, and DMI string lookups don't — routing those
through the module would add ioctl attack surface for no security benefit.

`vmcheck` is the clearest example: the DMI/SMBIOS strings under
`/sys/class/dmi/id/` already return the authoritative firmware answer to any
process on the machine, so that check has no kernel component at all.

## Data flow for a typical detection

1. The module observes something (a ptrace attempt, a table entry gone bad) or
   the daemon asks it to look (a VMA scan on a timer).
2. The module pushes an `struct ac_event` into the ring buffer. If the ring is
   full the event is dropped and a cumulative `dropped` counter increments —
   the daemon surfaces that rather than pretending no events were lost.
3. The daemon drains the ring via `AC_IOCTL_GET_EVENTS`, which can block
   interruptibly for up to `AC_GET_EVENTS_MAX_BLOCK_MS` waiting for work
   instead of spinning.
4. The daemon logs to syslog (`LOG_AUTH`) and `/var/log/anticheat.log`.
5. `logmsg()` fires the auto-report hook **only** at `LOG_ALERT`/`LOG_CRIT`.
   Heuristic findings log below that line on purpose, so they inform an
   operator without accumulating against a `client_id`.

The ioctl wire format is documented in full at [ioctl ABI](Ioctl-ABI).

## Module pinning

While the daemon holds `/dev/anticheat` open — or after an explicit
`anticheat lock` — `rmmod` fails with `EBUSY`. The lock is **global, not
per-fd**, and deliberately survives the locking process exiting or crashing;
that is the entire point of a panic button. `anticheat unlock` balances the
count from any privileged shell, so a crashed daemon isn't a wedged module.
