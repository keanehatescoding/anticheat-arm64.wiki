# CLI reference

One binary, `anticheat`. Every command needs `CAP_SYS_ADMIN` — the module
rechecks it on **every** ioctl, not just at `open()`.

```
anticheat status                     module status
anticheat protect --pid N            protect a process (children inherit)
anticheat protect --pid N --ns-of REFPID   resolve N in REFPID's pid namespace
anticheat protect --pid N --jit      mark as a known JIT-using binary
anticheat protect --comm NAME [--jit]   protect by comm name
anticheat unprotect --pid N
anticheat list                       list protected processes
anticheat scan --pid N               VMA scan, RWX + anon-exec detection
anticheat scan --pid N --hash --save    create memory-integrity baselines
anticheat scan --pid N --hash --check   verify runtime memory vs baseline
anticheat scan --pid N --check-hooks    Vulkan + GLX/OpenGL + EGL present-call hooks
anticheat scan --pid N --check-preload  LD_PRELOAD check (heuristic)
anticheat scan --pid N --check-vklayers Vulkan-layer env var check (heuristic)
anticheat scan --pid N --check-implicit-layers  implicit layer manifests (heuristic)
anticheat syscalls                   verify syscall table integrity
anticheat modules                    detect modules hidden from /proc/modules
anticheat vmcheck                    VM/hypervisor detection (heuristic)
anticheat events [--watch]           dump security events
anticheat lock | unlock              pin / unpin the kernel module
anticheat start [--foreground]       monitoring daemon
```

---

## `status`

Reports `AC_IOCTL_VERSION`, the discovered syscall table address, the protected
process count, cumulative event-ring drops, whether the module is locked, and
the hook count from the last syscall check.

If the daemon and module were built at different `AC_IOCTL_VERSION`s, this is
where you find out — see [ioctl ABI](Ioctl-ABI).

## `protect` / `unprotect` / `list`

```sh
anticheat protect --pid 1234
anticheat protect --comm mygame
anticheat protect --pid 7 --ns-of 1234
anticheat protect --pid 1234 --jit
```

Protection is **inherited by forked children**, tracked with a kretprobe on
`kernel_clone`. Inheritance keys off thread-group membership, so a worker
thread that forks or execs is covered too. Registry capacity is 64 processes.

### `--comm NAME`

Matches by comm name across the daemon's view of `/proc`. Note the truncation:
comm is 16 bytes (`AC_MAX_COMM`) including the NUL, kernel-wide — a longer
process name is matched on its truncated form. When a `--comm` match set is
truncated by the registry cap, the daemon says so rather than silently
protecting a subset.

### `--ns-of REFPID`

Pids are resolved in the **caller's own** namespace by default (normally the
host/init namespace), and that is already correct with no extra flags for the
common sandboxed-game case: `/proc` viewed from an ancestor namespace already
shows host-visible pids for descendant-namespace tasks, and `--comm` matches on
that view directly.

The remaining gap is narrower than it sounds — it's when you have a **raw
in-namespace pid number and no usable comm**. Then `--ns-of REFPID` resolves
`N` within the pid namespace that host-pid `REFPID` lives in, using any other
host-resolvable pid known to be in that same namespace as a reference point.

**Prefer `--comm` whenever a comm name is available.** Reach for `--ns-of` only
when it isn't. It cannot be combined with `--comm`.

### `--jit`

Marks a protected pid as a known JIT-using binary, so anon-exec growth logs at
`LOG_WARNING` rather than being auto-reported to the ban pipeline. Per-pid and
inherited by children — never keyed on comm or path, since a cheat could spoof
either to gain immunity. See [Detections](Detections#rwx-and-anonymous-executable-mappings).

## `scan`

All scan modes take `--pid N` and accept `--ns-of REFPID`.

| Flag | What it does |
| --- | --- |
| *(none)* | VMA snapshot; reports RWX and anon-exec counts |
| `--hash --save` | write SHA-256 baselines for file-backed executable mappings |
| `--hash --check` | verify current memory against those baselines |
| `--check-hooks` | byte-compare `vkQueuePresentKHR` / `glXSwapBuffers` / `eglSwapBuffers` against the target's own mapped library |
| `--check-preload` | report `LD_PRELOAD` if set (heuristic) |
| `--check-vklayers` | report Vulkan layer-activation env vars (heuristic) |
| `--check-implicit-layers` | enumerate and evaluate implicit layer manifests (heuristic) |

`--save` only ever runs when *you* run it. The daemon never creates a baseline
on its own, and skips processes that have none rather than treating them as
clean. Baseline storage, the `(inode, offset, size)` record key, and the
atomic-write design are covered in
[Detections](Detections#memory-integrity-baselines).

The one-shot `--check-implicit-layers` reports **every** active layer,
allowlisted or not — the periodic check is the one that filters, so a human
reviewing the one-shot output isn't relying on name matching.

## `syscalls`

Runs both integrity checks: the range check (`AC_EV_SYSCALL_HOOK`) and the
boot-baseline comparison (`AC_EV_SYSCALL_REDIRECT`). Reports
`baseline_ready`, the per-slot `redirected` count, `checksum_mismatch`, and
both SHA-256 digests.

`baseline_ready == 0` means the syscall table could not be located at module
load — usually a scan-window problem. See
[Configuration](Configuration#ac_scan_window).

## `modules`

Walks the kernel's internal module list and diffs it against `/proc/modules`.
Anything in the former but not the latter is hidden.

## `vmcheck`

One-shot DMI/SMBIOS hypervisor check. Heuristic; never feeds the ban pipeline.

## `events`

```sh
anticheat events           # drain and print
anticheat events --watch   # follow
```

Event types are the `AC_EV_*` enum: `FORK`, `EXEC`, `EXIT`, `PTRACE`,
`SYSCALL_HOOK`, `RWX`, `ANON_EXEC`, `INFO`, `PROCESS_VM`, `SYSCALL_REDIRECT`.
The ring holds `AC_MAX_EVENTS` (64); overflow increments a cumulative
`dropped` counter that `status` and each drain report, rather than being hidden.

## `lock` / `unlock`

`lock` pins the module so `rmmod` fails with `EBUSY`. The pin is **global, not
per-fd**, and intentionally survives the locking process exiting or crashing —
that's the point of a panic button.

If the locking daemon crashed or was killed without unlocking, run
`anticheat unlock` from any privileged shell: it balances the global count
directly rather than requiring the original process to release it.

The daemon also pins the module implicitly for as long as it holds
`/dev/anticheat` open.

## `start`

```sh
anticheat start              # daemonize
anticheat start --foreground # stay in the foreground (systemd, debugging)
```

The monitoring loop. Protects its own pid on startup, runs `vmcheck` once, then
polls events and re-runs each check on its own timer. Full detail, including
every interval and its override, is in [Monitoring Daemon](Monitoring-Daemon).

Alerts go to syslog (`LOG_AUTH`) and `/var/log/anticheat.log`.
