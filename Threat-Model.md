# Threat model

The single place stating the adversary this project defends against, what is
explicitly out of scope, and what "production-ready" does and does not claim.

Every limitation named here is also documented inline where the relevant code
lives — this page compiles them rather than introducing anything new. The
canonical copy is [`THREAT_MODEL.md`](https://github.com/keanehatescoding/anticheat-arm64/blob/master/THREAT_MODEL.md)
in the repo.

## Adversary

Root appears on **both sides** of this model, in two roles that must not be
conflated.

### Trusted root — the operator

Loading `anticheat.ko`, running the daemon, and calling its ioctls all require
root / `CAP_SYS_ADMIN`. That is assumed trusted throughout — it's the
prerequisite for running the tool at all, the same way `sudo make install` and
DKMS's Secure Boot signing already assume the person running them is
legitimate.

**Nothing here defends against the machine's own administrator.** If the
operator is the adversary, no client-side or kernel-side tool can help.

### The attacker — a cheat author with ordinary user-level access to their own machine

This is the realistic adversary: the same starting privilege as any other
process the player can run. Not someone who already has kernel-level code
execution equal to or greater than `anticheat.ko`'s.

Most detections here **don't check the caller's privilege at all** — the ptrace
kprobe, the syscall-integrity check, and the memory scans all run in-kernel
regardless of who's asking. So an attacker who escalates to root *userspace*
privilege (via `sudo`, say) *after* the module is already loaded and protecting
a process does not, by itself, defeat those checks.

Two explicit exceptions, both called out below: `SIGKILL`ing the daemon
outright, and unloading the module if it isn't `lock`ed.

Loading their own kernel module is **within** this model's detection surface —
module enumeration exists specifically to catch a cheat's own LKM running
alongside `anticheat.ko`. But a cheat module capable of operating at full,
undetectable kernel privilege — a genuine rootkit, not just a hidden LKM —
crosses into the next case.

### Out of scope: an attacker who already has kernel-privileged code execution

Via a sufficiently sophisticated module of their own, an unrelated kernel
exploit, or any other means.

**This is a fundamental limit, not a gap specific to this project.** No purely
in-kernel detector can defend against an adversary operating at its own
privilege level or higher.

Everything this project detects follows from the middle case: syscall-table
hooks, hidden modules, ptrace and `process_vm_*` calls against a protected
process, RWX/anon-exec regions, runtime code patching, and render-API inline
hooks are all things a user-level-to-root-userspace attacker can attempt
without yet having kernel-level code execution.

---

## Trust boundaries

| Component | Position |
| --- | --- |
| `anticheat.ko` | ring 0, trusted, **the actual root of trust**. If this is compromised or was never loaded, nothing else holds. |
| The daemon | userspace, runs as root, self-protects on startup, but otherwise an ordinary process |
| The protected process | the thing being defended; untrusted from the module's point of view until the checks say otherwise |
| `server/ac_server.py` | **a separate trust domain regardless of where it physically runs** |

On that last one: the server running on localhost, on the LAN, or on a
genuinely separate host are equally supported. "Separate trust domain"
describes the *authorization* boundary — it never trusts a report as ground
truth, no matter who's asking — not a requirement for different hardware. The
daemon runs on the exact machine a cheat author controls, so a report can be
wrong, spoofed, or replayed whether or not the server is co-located.

---

## Explicitly out of scope

Known, accepted gaps. Not oversights.

### A kernel-privileged attacker

Covered above. Fundamental.

### A PID-reuse race in the ptrace / `process_vm` kprobes

Both kprobes resolve the target pid to a `task_struct`, decide
protected-or-not, and release that reference **before** the real syscall body
(`ptrace()`'s dispatch, `process_vm_rw_core()`'s `find_get_task_by_vpid()`)
does its own separate lookup of the same pid number.

If the target task exits and that exact pid is reused by a newly-registered
protected process inside that window, the kprobe's "not protected" verdict was
correct at the time but stale by the time the real lookup runs.

**The window is a single syscall's worth of ordinary kernel C code** —
non-atomic, preemptible, page-fault-capable — not a scheduler-atomic instant.
So this isn't purely theoretical. It does require winning a race on a specific
pid being freed and immediately reused by a process the operator happens to
register as protected in that same window, which is far outside attacker
control.

Fixing it properly means binding the protection decision to the exact
`task_struct` the real syscall body resolves, or revalidating immediately
before memory access, instead of a separate earlier lookup. That's a real
architectural change to how these two kprobes enforce policy, not a one-line
fix. **Not attempted here.**

### DXVK/VKD3D-internal and Vulkan loader dispatch-table hooks

Render-hook detection verifies the exported symbol's own bytes in
`libvulkan.so`/`libGL.so`/`libEGL.so`. A hook inside a translation layer's own
code, or in the loader's internal dispatch table rather than the exported
symbol, is invisible to it.

### `LD_PRELOAD` interposition and malicious Vulkan layers that never touch target bytes

`--check-preload` / `--check-vklayers` / `--check-implicit-layers` are
heuristic environment and manifest signals for a human to correlate, not
verdicts. A sufficiently disguised layer — named to blend into the allowlist —
or a preload library that does nothing detectably wrong isn't flagged by name
alone.

The environment read is also **evadable by the target itself**:
`/proc/<pid>/environ` is a live read of the process's own memory, not an
exec-time snapshot, so a process can scrub `LD_PRELOAD` after its library has
loaded. The checks therefore give a heuristic signal and don't close this blind
spot; the library remains visible in `/proc/<pid>/maps`. A kernel-side exec-time
snapshot / mapping-based detection is tracked in
[#111](https://github.com/keanehatescoding/anticheat-arm64/issues/111).

### Within-core-kernel-text redirects

The range check flags entries pointing outside `[_stext, _etext)` or into a
module. A hook redirecting one core-kernel handler to another (`sys_read` →
`sys_write`) stays inside kernel text and is invisible to that check alone.

The boot-time handler-address checksum (`AC_EV_SYSCALL_REDIRECT`) raises the
bar: an in-text redirect installed any time after module load is caught on the
next periodic or on-demand check, without needing to identify it by range.

**It does not close the gap against the adversary this document excludes.** An
attacker with kernel-write privilege equal to or greater than the module's own
can patch the in-kernel baseline exactly as it patches the table, and a
redirect already present *before* the module's load-time snapshot is captured
as the new "normal" and never flagged.

Still a narrow, mostly-theoretical gap against the actual in-scope adversary —
ordinary user-to-root-userspace, or a cheat module installing the redirect
*after* this module has snapshotted the table — and also visually detectable by
other means.

### `SIGKILL` of the daemon by a root-privileged attacker

Daemon self-protection only stops ptrace-based attacks, via the same kprobe
everything else uses. Nothing here hides or hardens the daemon process against
an attacker who already has root — and doing so would bring its own
detection-evasion tradeoffs.

### Anonymous-executable *content*

`AC_EV_ANON_EXEC` flags the presence of new anon-exec mappings, not their
content. It cannot distinguish injected shellcode from a legitimate JIT
engine's freshly-generated code. The baseline-delta design and the `--jit`
allowlist reduce noise; they do not eliminate the ambiguity.

### Report authenticity

The server never auto-bans on a report alone. A report is one client's
unverified claim about itself, reviewed by a human before any ban.

### A hypervisor deliberately configured to hide itself

`vmcheck`'s DMI/SMBIOS strings are attacker-controllable at the
hypervisor-configuration level (QEMU's `-smbios`). An attacker who controls the
VM configuration, not just the guest OS, can suppress the signature.
Fundamental to the technique.

---

## Operating assumptions

- **ARM64 (AArch64) only.** Kprobe names, syscall-argument unpacking, CI and
  packaging all target ARM64; x86-64 lives in the sibling repo. Anything beyond
  ARM64 is unscoped work, not a bug.
- **`CONFIG_KPROBES` / `CONFIG_KALLSYMS_ALL`** must be enabled. If a probe
  can't register, the module still loads and logs the limitation rather than
  failing to load.
- **`kallsyms_lookup_name` and `module_mutex` are not exported** as of the 6.12
  floor, so syscall-table discovery and the module-list walk are
  hand-implemented — kprobe-based address discovery, and a
  preemption-disabled, 1024-entry-capped single-pass walk. Both are therefore
  racy against concurrent kernel-internal changes in a **bounded, documented**
  way (a worst-case snapshot may contain a torn entry or miss a module
  unloading at that instant) rather than wrong outright.
- **Secure Boot enrollment is a manual, one-time, interactive step.** Nothing
  here can or should auto-approve a new trusted key.

---

## What "production-ready" claims today

Everything above is a *design* boundary — accepted scope. Separately, there are
engineering gates not yet closed, and this does not paper over them.

### No independent security audit of the kernel module

A memory-safety bug in `src/anticheat_module.c` is a ring-0 crash or exploit —
materially worse than a userspace bug anywhere else here.

CI runs `sparse` on every push and it's currently clean. That's real but
narrow: sparse catches type, context and locking-annotation violations, not
general logic bugs, use-after-free, or races.

An ioctl fuzz harness exists. Every push runs its **dry run against the
userspace mock**, which proves the harness is correct, not that the kernel
survives malformed input — the mock has none of the kernel's own
`copy_from_user()`/`access_ok()` to stress. The real run does happen, just not
on every push.

### KASAN/lockdep coverage is recent, not long-proven

A KASAN+lockdep kernel boots in a VM nightly and on-demand, the real module
loads, and the daemon CLI plus the real non-safe-mode fuzz harness run against
it. The job fails if the run never reaches its completion marker or if the
captured console shows a KASAN report, lockdep splat, or oops/warning/GPF. A
seeded subset also runs per-push on changes touching the module or fuzz
sources.

Nightly rather than fully per-push is deliberate: a full instrumented kernel
build plus VM boot takes minutes, and GitHub-hosted runners don't reliably
offer `/dev/kvm`.

**Until this has run clean a meaningful number of times, treat it as
recently-added coverage — not yet a long-proven baseline the way sparse's clean
run is.**

### So: what is actually claimed

"Production-ready" means safe to run in **the deployment this project has
actually been built and tested against**: a machine you control, with the
server on localhost or on a trusted, isolated LAN, or behind the documented TLS
reverse proxy for anything else.

That LAN case is narrower than it sounds. `ac_server.service` runs with no TLS,
so `Authorization: Bearer` keys go out in plaintext — fine on a network where
no untrusted party can observe traffic, **not** fine on a LAN an attacker or
another tenant can sniff or sit on-path of, where the reverse proxy is
required, not optional.

**None of this is yet a claim that this is safe to distribute to end users'
machines you don't control, or to expose to the open internet without the
operator's own additional review.**

---

## Unix-domain-socket transport extends the supported surface

`AC_REPORT_URL=unix:///path/to/socket` paired with
`ac_server.py --unix-socket PATH` sends the same HTTP/1.1 request over an
`AF_UNIX` `SOCK_STREAM` socket.

Daemon and server co-located on one host is, in practice, the more likely
deployment than the LAN case — and this option removes the
plaintext-network-credential exposure **entirely** for it. There is no network
segment for the bearer key to traverse.

This **changes what the trust boundary is**, not just narrows it: for this
transport it's filesystem permissions on the socket path, not network
reachability.

- The socket is created `0600` and that mode is reapplied on every start, so
  anyone able to open it has already cleared the same bar as reading the SQLite
  DB directly.
- **That mode isn't durably widenable.** A daemon running as a different user
  than the server can't be accommodated by loosening the socket's group or ACL
  after the fact — the next restart resets it. Daemon and server must run as
  the same user, or the daemon as root.
- **`0600` is not the whole boundary.** It gates *opening* the bound socket,
  not deleting or replacing the path before the server binds. The containing
  directory (e.g. `/run/anticheat/`) must itself be writable only by that same
  user. Before binding, the server refuses to touch a stale path that isn't a
  socket, and refuses to steal a path something is still actively listening on,
  rather than unconditionally unlinking whatever it finds.

Additive, not a replacement: plain HTTP-over-TCP keeps working unchanged for
existing LAN/reverse-proxy deployments. Per-source-IP rate limiting doesn't
apply meaningfully here — every connection is attributed to one fixed
placeholder identity, and `--trust-proxy` is rejected outright alongside
`--unix-socket` rather than letting a client forge that identity via
`X-Forwarded-For`. Acceptable because reaching the socket at all is already
permission-gated, unlike an open TCP port.

**HTTPS with a pinned certificate remains a documented follow-up**, not
attempted. It's the right answer for a genuinely remote deployment, which the
Unix-socket option does not address.
