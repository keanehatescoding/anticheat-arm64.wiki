# Contributing

This is a kernel module paired with a userspace daemon, so a few things work
differently from a typical userspace-only project. The canonical copy of this
is [`CONTRIBUTING.md`](https://github.com/keanehatescoding/anticheat-arm64/blob/master/CONTRIBUTING.md).

## Before you open a PR

- **Found a security vulnerability?** Don't open a public PR or issue — see
  [SECURITY.md](https://github.com/keanehatescoding/anticheat-arm64/blob/master/SECURITY.md).
- **Touching the kernel module or anything security-relevant?** Read the
  [Threat Model](Threat-Model) first. It defines the adversary and the trust
  boundaries this code actually needs to hold, which makes changes far easier
  to reason about and to review.
- **Run the gate:** `make ci`. That's the userspace build with
  `-Wall -Wextra -Werror` plus the full no-root suite — exactly what CI's
  `userspace` job runs.
- If you touched the module and you're on ARM64, also `make module` against
  your own headers and, if you can, boot-test it in a VM. On other
  architectures rely on CI's cross-build — the `#ifndef CONFIG_ARM64` guard
  rejects an x86_64 tree outright.

## Prerequisites

| For | You need |
| --- | --- |
| The module | ARM64 kernel headers **≥ 6.12** (`sized_strscpy`, `_noprof` allocators, `for_class_mod_mem_type`, maple-tree VMA iteration) |
| Anything | `gcc` or `clang` — the Makefile auto-detects `LLVM=1` if your running kernel was itself clang-built |
| `make ci`'s cross-build step | `gcc-aarch64-linux-gnu` (without it that step warns and skips; CI installs it) |
| The server and its tests | Python 3 |
| The same static analysis CI runs | `shellcheck` and `sparse` |

```sh
# Debian/Ubuntu
apt install shellcheck sparse
# Arch
pacman -S shellcheck sparse
# Fedora
dnf install ShellCheck sparse
```

Cross-building the module from x86_64:

```sh
make KDIR=<path-to-arm64-tree> ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- module
```

The daemon, mock tests, and server need none of this.

## Building

```sh
make            # module + daemon
make module     # just the module
make daemon     # just the daemon
make clean
```

## Pick the test tier that matches your change

Most changes need neither root nor a VM. The full breakdown is in
[Testing](Testing); the short version:

| Change touches | Run |
| --- | --- |
| anything | `make ci` — **before opening the PR** |
| daemon/CLI logic | `make test-mock` |
| `ac_report()` | `make ac-report-status-test`, `ac-report-url-test`, `ac-report-cooldown-test` |
| baselines | `make baseline-test` |
| daemon bounds/limits | `make daemon-limits-test` |
| the server | `./server/test_server.sh`, `python3 server/test_ratelimiter_unit.py`, `python3 server/test_store_retention_unit.py` |
| a specific kernel behaviour | the matching live-test helper — `priv-drop-test`, `render-hook-test`, `mount-ns-test`, `anon-exec-test`, `thread-exit-migration-test`, `thread-spawn-after-protect-test` |
| anything kernel-side, end to end | `sudo ./test.sh` |
| the ioctl surface | `make ioctl-fuzz`, then `./test/ioctl_fuzz` |

> **Run `test.sh` and the live helpers in a VM, not your main machine.** A bug
> in a loaded kernel module can panic or corrupt the host, not just crash a
> process.

**Never add a CI userspace step that the `ci` target doesn't cover.** The point
of `make ci` is that it *is* the gate — if CI checks something locally
unreachable, the gate has a hole in it.

## Code conventions

- New C files start with `SPDX-License-Identifier: GPL-2.0` plus a short
  comment describing the file's purpose, matching the existing files in `src/`.
- **Kernel-side changes stay sparse-clean.** `make module` currently has zero
  sparse warnings; keep it that way.
- Shell scripts pass `shellcheck` **and keep their executable bit**. A rebase
  or auto-fix commit can silently drop it — CI checks for this specifically,
  because it has happened before.
- Commit messages follow conventional-commit style (`fix(...):`, `feat(...):`)
  — keep new ones consistent with recent history.

## Touching the ioctl ABI

If a change alters the layout of a struct shared between the module and the
daemon (`src/anticheat.h`), **say so explicitly in the PR description**. That
determines whether `AC_IOCTL_VERSION` needs to bump — see
[Releasing](Releasing) — independently of any normal version bump.

Related rule worth internalising: **new event types are appended, never
inserted.** `AC_EV_PROCESS_VM` and `AC_EV_SYSCALL_REDIRECT` went at the end
rather than next to the values they're semantically related to, so that a
daemon and module built at different versions can't silently misclassify events
that already shipped. See [ioctl ABI](Ioctl-ABI#event-types).

## What happens after you open a PR

`ci.yml` runs automatically:

- **`userspace`** — `make ci`: warnings-as-errors build plus the full no-root
  suite (mock, unit, server, ioctl-fuzz dry run, shellcheck, executable-bit and
  AUR metadata checks, aarch64 cross-build). That job only installs the
  cross-compiler and shellcheck first.
- **`module`** — cross-builds for ARM64 against pinned linux-6.12 headers, plus
  a sparse run and an aarch64 daemon cross-build check.
- **`kasan-fuzz-seed`** — only on pushes and PRs touching
  `src/anticheat_module.c`, `src/anticheat.h`, `test/ioctl_fuzz.c`, or
  `scripts/kasan_boot_test.sh`. Boots a real KASAN+lockdep kernel under
  virtme-ng and fuzzes the loaded module. Genuine load-time testing — and it
  takes minutes (kernel build plus VM boot), so expect a longer wait when it
  triggers.

An automated Claude Code Review comment will show up. **Treat it as a
first-pass reviewer, not a merge gate.**

> **A green CI run doesn't cover everything.** The full KASAN/lockdep boot fuzz
> and the stress test run nightly rather than per-PR. For a security-relevant
> change, expect to wait for or manually trigger one of those before it's
> merged.

## License

GPL-2.0, same as the rest of the project. By submitting a PR you agree your
contribution is under the same license.
