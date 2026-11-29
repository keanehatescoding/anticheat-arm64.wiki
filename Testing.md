# Testing

Pick the tier that matches your change. Most changes need neither root nor a
VM.

| Tier | Command | Needs |
| --- | --- | --- |
| The full no-root gate | `make ci` | nothing |
| Daemon/CLI logic | `make test-mock` | nothing |
| Daemon unit tests | `make baseline-test`, `make ac-report-*-test`, `make daemon-limits-test` | nothing |
| Server | `./server/test_server.sh` + the two Python unit tests | nothing |
| One specific kernel behaviour | the purpose-built live-test helpers | root + real module |
| Full end-to-end | `sudo ./test.sh` | root + real module |
| ioctl fuzzing | `./test/ioctl_fuzz` | mock, or root + real module |
| 32-bit ioctl layout | `make compat-ioctl-layout-test` | nothing |
| KASAN + lockdep boot | `./scripts/kasan_boot_test.sh` | Linux host, ideally `/dev/kvm` |

> **Run anything that loads the real module in a VM, not your main machine.** A
> bug in a loaded kernel module can panic or corrupt the host, not just crash a
> process.

---

## `make ci` — the pre-PR gate

Runs exactly what CI's `userspace` job runs. That job only installs the
cross-compiler and shellcheck first; everything else is this target.

- Rebuilds the daemon and mock with `-Wall -Wextra -Werror` — zero warnings
  required.
- Runs the full mock suite.
- Runs the daemon unit tests, the server tests, and the ioctl-fuzz dry run.
- shellcheck, executable-bit checks, AUR metadata check, aarch64 cross-build.

**Never add a CI userspace step that `make ci` doesn't cover.** The point of
the target is that it *is* the gate.

Without `gcc-aarch64-linux-gnu` the cross-build step warns and skips; without
`shellcheck` the shell checks warn and skip. CI installs both, so it still
enforces them there.

---

## The userspace mock — no root, no module

```sh
make test-mock          # or: ./test/mock_test.sh
LD_PRELOAD=test/libmock_anticheat.so ./anticheat status
```

`test/mock_anticheat.c` intercepts `open`/`ioctl`/`geteuid` via `LD_PRELOAD`
and implements the same ioctl ABI. That makes the **entire CLI** exercisable
end-to-end with no kernel module and no root: status, protect/list/unprotect,
VMA scan, SHA-256 baselines, syscall integrity (clean *and* compromised),
hidden-module detection, events, lock/unlock, and the monitoring daemon
including graceful SIGTERM shutdown.

State persists across CLI invocations in `$AC_MOCK_STATE`. Simulation flags:

| Variable | Simulates |
| --- | --- |
| `AC_MOCK_ROOT=1` | privilege (without it the mock's own capability check rejects everything) |
| `AC_MOCK_HOOKED=1` | a hooked syscall table |
| `AC_MOCK_REDIRECT=1` | an in-text syscall redirect |
| `AC_MOCK_CHECKSUM_ONLY=1` | whole-table checksum mismatch with no per-slot flag |
| `AC_MOCK_ATTACK=1` | a ptrace attack |
| `AC_MOCK_PF_KTHREAD=1` | a kernel-thread target |
| `AC_MOCK_VERSION=N` | an ABI version mismatch |

The mock always injects one `hidden_rootkit` module, so the hidden-module path
runs every time.

**The mock is a development tool only. It never loads code into the kernel.**

---

## Daemon unit tests

Each pulls `anticheat_daemon.c` in directly — no kernel or mock scan involved —
and proves one specific behaviour. The comment above each target in the
`Makefile` says which.

| Target | Proves |
| --- | --- |
| `make baseline-test` | baseline record keying, atomic save, legacy-format handling |
| `make ac-report-status-test` | report status handling |
| `make ac-report-url-test` | `AC_REPORT_URL` parsing, TCP and `unix://` |
| `make ac-report-cooldown-test` | failure threshold and backoff |
| `make daemon-limits-test` | bounds: truncated `--comm` sets, stray event counts |
| `make compat-ioctl-layout-test` | AArch32 `ac_scan_get32` layout, ioctl-number difference, native→compat conversion |

Touching `ac_report()`? Run the `ac-report-*` ones.

---

## Live-test helpers — root + real module

Each proves one specific kernel-side behaviour that's hard to get right and
easy to regress. All are run by `sudo ./test.sh` as part of the live suite.

| Target | Proves |
| --- | --- |
| `priv-drop-test` | `ac_ioctl()` rechecks `CAP_SYS_ADMIN` — open as root, drop privileges with the fd still open, next ioctl gets `-EPERM` |
| `render-hook-test` | self-hooks a library/symbol pair in a throwaway process and confirms `scan --check-hooks` flags it; defaults to `vkQueuePresentKHR`/`libvulkan.so.1`, or any pair via `argv[1]`/`argv[2]` |
| `mount-ns-test` | render-hook detection resolves the *target's* mount-namespace view of a path, not the host's — exercised against a real `unshare --mount` namespace |
| `anon-exec-test` | anon-exec baseline-then-growth behaviour |
| `thread-exit-migration-test` | leader thread exits via `pthread_exit()` while a worker lives on — the registry entry migrates instead of dropping protection |
| `thread-spawn-after-protect-test` | threads spawned after `protect` are covered |

---

## `sudo ./test.sh` — full end-to-end

Loads the module, protects a victim `sleep` process, verifies fork
inheritance, attempts a `strace -p` attach (which must be denied), runs scans
and baselines, and verifies lock/unlock semantics.

Beyond the obvious, it proves several things that are easy to claim and hard to
actually demonstrate:

- **Render hooks past a naive window.** Self-hooks `vkQueuePresentKHR` at
  offset **40** — past where the old fixed 32-byte window would have looked —
  and confirms the scan still flags it. All three APIs (Vulkan, GLX, EGL) are
  exercised separately, through both the one-shot `scan` path and the periodic
  monitoring-loop path.
- **Mount-namespace correctness**, against a real namespace, not in theory.
- **Malformed input handling**: a truncated, syntactically broken Vulkan
  manifest and 500 bytes of raw random data in the same directory don't crash
  or hang the check.
- **Implicit-layer baseline-then-growth**: protect a victim with no manifest
  present, confirm the first pass logs nothing, drop the manifest in while the
  daemon is still running, confirm the very next cycle logs it.
- **The full mechanism against a real user's real `$HOME`** via `$SUDO_USER` —
  since this runs as root but must resolve a *different* user's paths to mean
  anything. Negative case, positive case, `disable_environment` suppression,
  and the periodic behaviour.
- **The report wire format**, by starting a real `ac_server.py` instance and
  confirming the daemon's report actually arrives over real HTTP — proof the
  two sides agree, not just that each compiles.

The check intervals are env-overridable
([Configuration](Configuration#check-intervals)) precisely so this can drive
the monitoring loop through several cycles without waiting minutes.

If a live test ends in a crash or hang rather than a clean result, go to
[Troubleshooting](Troubleshooting) **before** reloading the module.

---

## ioctl fuzzing

```sh
make ioctl-fuzz
./test/ioctl_fuzz [iterations-per-command] [seed]   # seed always printed, for reproducing
```

Hammers every `AC_IOCTL_*` with malformed sizes, boundary values, and
null/unmapped/wild pointers — the actual attack surface any local process
holding an open fd to `/dev/anticheat` can reach. (Who's allowed to hold that
fd at all is already covered by `ac_ioctl()`'s per-call `CAP_SYS_ADMIN`
recheck; this is about what a process that legitimately has it can throw at the
interface.)

**Two very different runs, proving two different things:**

### Against the mock — proves the harness

```sh
LD_PRELOAD=test/libmock_anticheat.so AC_MOCK_ROOT=1 \
    IOCTL_FUZZ_SAFE_POINTERS_ONLY=1 ./test/ioctl_fuzz
```

`IOCTL_FUZZ_SAFE_POINTERS_ONLY=1` is **required** here: the mock is plain
userspace code with none of the kernel's `copy_from_user()`/`access_ok()`
protecting it, so a wild pointer crashes the *mock*, not the module under test.
That variant only means something with a real kernel on the other end.

CI runs exactly this on every push. It is a dry run, not a kernel-robustness
check.

### Against a real loaded module as root — the run that matters

```sh
sudo insmod ./anticheat.ko
sudo ./test/ioctl_fuzz
```

**The harness's exit code is not the pass condition.** A crashed kernel doesn't
necessarily crash the calling process cleanly enough to be caught here at all.
Watch `dmesg` during and after the run for any oops, `WARNING`, or lockdep
splat. A clean exit *with no kernel-log findings* is the actual pass.

---

## KASAN + lockdep boot testing

```sh
./scripts/kasan_boot_test.sh
```

Builds a linux-6.12 kernel with `CONFIG_KASAN` / `CONFIG_LOCKDEP` /
`CONFIG_PROVE_LOCKING`, boots it in a VM via
[virtme-ng](https://github.com/arighi/virtme-ng), `insmod`s the real
`anticheat.ko`, runs the daemon CLI through a smoke sequence, then runs the
**real** ioctl fuzz harness — full pointer-corruption fuzzing, no
safe-pointers-only — against the real `/dev/anticheat`.

The job captures the VM console (which includes the kernel's printk/dmesg
stream) and fails if either:

- the in-VM script never reaches its own completion marker — boot, insmod, or
  one of the CLI/fuzz steps crashed or hung partway through; or
- the captured log shows a KASAN report, a lockdep splat, or any
  oops/warning/GPF.

Same "watch the kernel log, not the exit code" pass condition as the manual run
above — just automated, instrumented, and with the additional completion check.

**Requirements:** a Linux host (ideally with `/dev/kvm` — it falls back to much
slower QEMU/TCG emulation without it), `virtme-ng`
(`pipx install virtme-ng`, or `pip install` in a venv — recent distros mark the
system Python externally-managed), `qemu-system-arm` (provides `qemu-system-aarch64`),
`aarch64-linux-gnu-gcc` when building on a non-ARM host, and the same kernel
build deps the `module` CI job uses: `bc flex bison libelf-dev libssl-dev
dwarves`.

---

## Continuous integration

### Per push / PR — `.github/workflows/ci.yml`

1. **`userspace`** — `make ci` (see above).
2. **`module`** — fetches a pinned linux-6.12 LTS tree, prepares it
   (`defconfig` + `scripts` + `modules_prepare`), and cross-builds
   `anticheat.ko` against it. A prepared tree has no `Module.symvers`, so CI
   synthesizes one from the object's undefined symbols
   (`KBUILD_EXTRA_SYMBOLS`) to let the final modpost link succeed. **This is a
   compile smoke test** — real load-time symbol resolution is validated on a
   live kernel. The `.ko` is uploaded as a build artifact. The same job runs
   `sparse` (`make C=2`) over `anticheat_module.c` and fails on any finding;
   the first-ever run came back clean, so this holds a verified baseline rather
   than a hoped-for one. Plus an aarch64 daemon cross-build check.
3. **`kasan-fuzz-seed`** — only on pushes and PRs touching
   `src/anticheat_module.c`, `src/anticheat.h`, `test/ioctl_fuzz.c`, or
   `scripts/kasan_boot_test.sh`: boots a real KASAN+lockdep kernel under
   virtme-ng and fuzzes the loaded module. That is genuine load-time testing on
   a qualifying change — and it takes minutes (kernel build plus VM boot), so
   expect a longer wait when it triggers.

### Nightly

- **`kasan-boot.yml`** — the full `scripts/kasan_boot_test.sh` run, plus
  on-demand via `workflow_dispatch`.
- **`stress.yml`** — `server/stress_test.sh` under sustained concurrent load.

### Why the heavy jobs aren't per-push

Building a full instrumented kernel and booting it in a VM takes minutes, not
seconds, and GitHub-hosted runners don't officially or reliably offer
`/dev/kvm`. A per-push gate on that infrastructure would risk being slow and
flaky rather than a real quality bar.

**So a green CI run does not cover everything.** For a security-relevant
change, expect to wait for or manually trigger one of the nightly jobs before
merging.

---

## What the test suite does *not* yet establish

Stated here rather than left to be inferred:

- The kernel module has had **no independent security audit**. A memory-safety
  bug there is a ring-0 crash or exploit — a materially worse failure mode than
  a userspace bug anywhere else in this project.
- `sparse` is real but narrow: type, context and locking-annotation violations,
  not general logic bugs, use-after-free, or races.
- KASAN/lockdep boot testing is **recently added coverage**, not yet a
  long-proven baseline the way sparse's clean run is. Treat it as such until it
  has run clean a meaningful number of times.

See [Threat Model](Threat-Model#what-production-ready-claims-today).
