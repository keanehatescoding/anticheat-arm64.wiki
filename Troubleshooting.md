# Troubleshooting

Crashes, panics, and safe recovery. For normal usage see
[CLI Reference](CLI-Reference) and [Installation](Installation).

---

## Was it this module?

Every kernel-log line this module emits is prefixed `anticheat:` (`pr_fmt` is
`KBUILD_MODNAME ": "`, and the object is `anticheat.o`/`anticheat.ko`). After a
crash, reboot and check:

```sh
journalctl -k -b -1 | grep -i anticheat   # previous boot's kernel log
dmesg | grep -i anticheat                 # only if the crash was this boot
                                          # and dmesg survived it
```

A **hard panic** (not just an oops) means the current boot's `dmesg` has
nothing from before the crash. You need either `journalctl -b -1` (requires
`Storage=persistent` in journald's config) or a real crash dump — see below.

### Two different claims — keep them separate

**Module implicated** — this module is involved *somewhere*, not necessarily
its kprobes: any frame in `anticheat_module.c` at all, or `anticheat` in the
`Tainted:` line's loaded-module list right before the backtrace.

**A kprobe path specifically implicated** — one of these named handlers:

| Handler | Path |
| --- | --- |
| `ac_ptrace_pre` | native/compat `ptrace` kprobe |
| `ac_exit_pre` | `do_exit` kprobe |
| `ac_exec_pre` | native/compat `execve`/`execveat` kprobes |
| `ac_clone_ret` | `kernel_clone` kretprobe (fork/exec inheritance) |
| `ac_kill_worker` | deferred `SIGKILL` of a ptrace offender, on the `anticheat` workqueue |

That workqueue is used for **nothing else**. Everything else, the VMA scan
included, runs synchronously in ioctl context — so a VMA-scan crash shows up as
"module implicated", not under one of these names. That distinction narrows a
search considerably.

---

## Immediate steps

1. **Don't reload it yet.** If it caused a real crash, reloading the same
   binary against the same kernel will very likely reproduce it.
2. **Capture everything before touching anything else:**
   - the full `journalctl -k -b -1` output (or crash dump)
   - `uname -r`
   - which install method was used — `make install`, DKMS via
     `scripts/dkms-install.sh`, or `install-deck`
   - the exact command or `anticheat` CLI action in flight at the time
     (`protect`, `scan --hash --check`, `start`, …) — check
     `/var/log/anticheat.log` for the last daemon-side line before the crash
3. **Check `ac_policy` / `ac_verbose`.** If the module was loaded with
   non-default module params, note the values — they change which code paths
   actually ran.

---

## Keeping it from loading again

> **Nothing in this project auto-*loads* the module on boot, DKMS included.**
> Worth being precise about, because it's easy to assume otherwise.
> `AUTOINSTALL="yes"` in `dkms.conf` only makes DKMS automatically *rebuild and
> install* `anticheat.ko` for each newly-installed kernel via the distro's
> `/etc/kernel/postinst.d/dkms` hook. It does not `modprobe` it.
> `scripts/dkms-install.sh` says so explicitly at the end of a fresh install:
> `load it with: sudo modprobe anticheat`. That step is manual, on every
> install and every subsequent kernel upgrade alike.

So, in the state this project ships in:

### If you never load it again, it never runs again

Whatever `insmod`/`modprobe` invocation loaded it the first time — by hand, or
from a script or cron job you set up yourself — is the only thing that can load
it again. Check for exactly that. This project provides no such mechanism: no
`/etc/modules-load.d/` entry, no systemd unit for the module itself, no
`modprobe_on_install` in DKMS's `framework.conf`.

### Blacklist it anyway, as a hard stop against forgetting

```sh
echo "blacklist anticheat" | sudo tee /etc/modprobe.d/blacklist-anticheat.conf
sudo depmod -a
```

This makes any future `modprobe anticheat` — yours, a script's, or a future
reintroduction of an autoload mechanism — fail loudly instead of silently
succeeding.

**It has no effect on `insmod ./anticheat.ko` run directly**, which bypasses
`modprobe`/`depmod` entirely. The blacklist is a safety net for the loading
path this project's own instructions tell you to use, not a guarantee against
every possible way to load a `.ko`.

### Remove the DKMS registration entirely

```sh
sudo dkms remove -m anticheat -v 1.0.0 --all   # version from dkms.conf's PACKAGE_VERSION
```

This stops future rebuild-on-kernel-upgrade too, not just loading.

---

## Getting a real crash dump

`dmesg`/`journalctl` only help if the machine survived long enough to flush
logs. A hard panic often doesn't.

If this is reproducible enough to be worth debugging properly, set up **kdump
before reproducing it again**:

| Distro | Package |
| --- | --- |
| Debian/Ubuntu | `kdump-tools` |
| Fedora/RHEL | `kexec-tools` |
| Arch | `linux-crashdump` + `crash` |

That captures a real `vmcore`, loadable with `crash` against the matching
`vmlinux` plus `Module.symvers`/`anticheat.ko`, instead of whatever fragment of
`dmesg` made it to disk.

### Check pstore first — much lower bar

If EFI pstore is available (`/sys/fs/pstore` populated after a panic on most
UEFI systems with `CONFIG_PSTORE`/`CONFIG_EFI_VARS_PSTORE`) and kdump isn't set
up, look there first. It often has at least the panic backtrace:

```sh
ls /sys/fs/pstore/
cat /sys/fs/pstore/dmesg-efi-*   # or whichever backend is in use
```

---

## `rmmod` problems (routine, not post-crash)

`ac_exit()` deregisters the misc device, unregisters every kprobe, clears the
protected-process table, and destroys the workqueue, in that order. This is
expected to be clean and `test.sh` exercises it.

### `EBUSY`

The daemon is holding `/dev/anticheat` open, or the module is explicitly
locked.

```sh
sudo ./anticheat unlock
```

**This is safe even if the locking process already crashed or was killed** —
`unlock` balances the pin count directly rather than requiring the original
process to release it. That is the documented panic-button recovery path; the
lock is global, not per-fd, and surviving the locker's death is the point.

### Hangs — not `EBUSY`, just doesn't return

This would mean a kprobe unregister or the workqueue drain is stuck. **Not a
known or expected failure mode.** Capture a stack trace of the `rmmod` process
itself in addition to `dmesg` before filing:

```sh
cat /proc/<rmmod-pid>/stack
```

---

## Syscall table not found

`dmesg` says so explicitly and suggests a larger window;
`anticheat syscalls` reports `baseline_ready == 0`, meaning the boot-time
handler-address snapshot couldn't be captured either.

```sh
echo "options anticheat ac_scan_window=67108864" | sudo tee /etc/modprobe.d/anticheat.conf
sudo rmmod anticheat && sudo modprobe anticheat
```

Large debug or KASAN images can push the table further out than the default
32 MB covers. Clamped to 1–256 MB. Only raise it if `dmesg` actually asks.

---

## A probe failed to register

The module **still loads** and logs the limitation rather than failing
outright. Check that `CONFIG_KPROBES` and `CONFIG_KALLSYMS_ALL` are enabled in
the running kernel. Partial coverage is intentional — but read the log so you
know which coverage you don't have.

---

## kprobes and kernel live-patching

kprobe addresses are resolved **once**, against the currently running kernel's
symbols, at `insmod` time (`ac_register_kprobes()`). This module has no notion
of live re-resolution and doesn't need one under normal operation: a kernel
update takes effect on the *next* boot, by which point the module would be
freshly reloaded against the new kernel's symbols anyway.

The genuinely untested combination is a **live-patching mechanism** (`kpatch`,
`livepatch`, `ksplice`) that redirects one of the exact functions this module
already hooks — `do_exit`, `kernel_clone`, the native/compat `ptrace` and
`execve`/`execveat` entries — out from under an already-loaded kprobe.

**Nothing in this project has been verified against that interaction either
way.** If you use kernel live-patching:

- Treat combining it with this module as unverified.
- Reload `anticheat.ko` after applying a livepatch that touches any of those
  functions.
- If you hit a crash correlated with a livepatch load, **say so explicitly**
  when filing — it narrows the search enormously.

---

## Filing a bug report

Include at minimum:

- `uname -r` and distro
- Install method (`make install` / DKMS / `install-deck`)
- `ac_policy` / `ac_verbose` values if non-default
- The **full** `journalctl -k -b -1` (or crash-dump backtrace), not just the
  last few lines
- The last `anticheat`/daemon action in flight, from `/var/log/anticheat.log`
- Whether any kernel live-patching mechanism is in use

> **Found a security vulnerability?** Don't open a public issue. See
> [SECURITY.md](https://github.com/keanehatescoding/anticheat-arm64/blob/master/SECURITY.md).
