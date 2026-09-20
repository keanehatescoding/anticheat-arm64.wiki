# anticheat-arm64

A Linux **kernel-mode anticheat for AArch64**: a loadable kernel module
(`anticheat.ko`) that performs kernel-level integrity checks and enforces
process protection, a userspace daemon/CLI that drives it over a small
ioctl interface on `/dev/anticheat`, and an optional report-ingestion /
ban-lookup server.

> **This is defensive security instrumentation.** It detects tampering with
> the running kernel (syscall hooks, hidden modules) and with protected
> processes (RWX code caves, debugger attaches, runtime code patching,
> render-API hooks). It contains no code to bypass, disable, or defeat any
> other protection, and must not be used for that.

x86-64 lives in the sibling `anticheat_x86-64` repo. The module has an
explicit `#error` guard and refuses to build on any other architecture.

---

## Start here

| If you want to… | Go to |
| --- | --- |
| Understand how the pieces fit together | **[Architecture](Architecture)** |
| Build it, install it, keep it alive across kernel upgrades | **[Installation](Installation)** |
| Look up a command or a flag | **[CLI Reference](CLI-Reference)** |
| Know what it actually detects, and how | **[Detections](Detections)** |
| Run the monitoring loop in anger | **[Monitoring Daemon](Monitoring-Daemon)** |
| Wire detections to a ban pipeline | **[Report Server](Report-Server)** |
| Tune intervals, paths, module params | **[Configuration](Configuration)** |
| Know what this does *not* defend against | **[Threat Model](Threat-Model)** |
| Recover from a crash, or file a good bug | **[Troubleshooting](Troubleshooting)** |
| Hack on it | **[Contributing](Contributing)** · **[Testing](Testing)** · **[ioctl ABI](Ioctl-ABI)** · **[Releasing](Releasing)** |
| Just have a question | **[FAQ](FAQ)** |

---

## Sixty-second tour

```sh
make                                          # anticheat.ko + anticheat binary
sudo insmod ./anticheat.ko
sudo ./anticheat status
sudo ./anticheat protect --pid $(pgrep -x mygame)
sudo ./anticheat scan --pid <pid> --hash --save   # baseline a verified-clean binary
sudo ./anticheat start                            # run the monitor
```

No root, no kernel module, nothing to lose:

```sh
make test-mock      # the whole CLI against a userspace LD_PRELOAD mock
```

See [Testing](Testing) for what that covers.

## What it detects

Kernel side, continuously and on demand:

- **Syscall-table hooks** — entries pointing outside core kernel text or into
  a module (`AC_EV_SYSCALL_HOOK`), plus in-text redirects caught against a
  boot-time handler-address baseline (`AC_EV_SYSCALL_REDIRECT`).
- **Hidden kernel modules** — the kernel's internal module list walked
  directly and diffed against `/proc/modules`.
- **ptrace and `process_vm_readv`/`writev`** against a protected process —
  denied in-kernel before any side effect, offender optionally SIGKILLed.
- **RWX code caves** and **anonymous executable mappings** appearing after a
  process was first observed.
- **Runtime code patching** — SHA-256 of file-backed executable mappings
  against an operator-saved baseline.

Userspace side, layered on top:

- **Render-API inline hooks** — `vkQueuePresentKHR`, `glXSwapBuffers`,
  `eglSwapBuffers`, verified byte-for-byte against the target's *own* mapped
  library, resolved through the target's *own* mount namespace.
- **`LD_PRELOAD`**, **Vulkan-layer env vars**, **implicit Vulkan-layer
  manifests**, and **VM/hypervisor presence** — deliberately heuristics, not
  verdicts. They never feed the ban pipeline on their own.

Full detail per detection, including the known blind spots each one has, is
in [Detections](Detections).

## Design commitments worth knowing up front

- **Heuristic, not provably secure.** An adversary already holding
  kernel-privileged code execution defeats any in-band detector, this one
  included. See [Threat Model](Threat-Model).
- **Nothing auto-trusts, and nothing auto-bans.** Baselines are only ever
  created by an operator running `--save` on a binary they verified clean; a
  process with no baseline is skipped, not trusted. Reports are one client's
  unverified claim about itself, reviewed by a human before any ban.
- **Heuristics are labelled as such, in the logs too.** MangoHud, gamescope,
  gamemode and friends legitimately use `LD_PRELOAD` and Vulkan layers. Those
  checks log at `LOG_WARNING`, below the `LOG_ALERT`/`LOG_CRIT` threshold the
  auto-report hook fires on, so they stay visible to an operator without
  accumulating as a report against a `client_id`.
- **Untrusted files are parsed, never executed.** ELF symbol tables and Vulkan
  layer manifests are read with `pread()` and a small bounded extractor — never
  `dlopen()`ed, since the paths involved resolve through a namespace the target
  can influence.
