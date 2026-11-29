# Detections

Every detection this project ships, what it actually proves, and what it
cannot see. The blind spots are listed with the detections deliberately —
a detection whose limits aren't stated is worse than no detection, because
someone will trust it past its range.

**Jump to:** [Syscall integrity](#syscall-table-integrity) ·
[Hidden modules](#hidden-module-detection) ·
[ptrace / process_vm](#ptrace-and-process_vm-denial) ·
[RWX and anon-exec](#rwx-and-anonymous-executable-mappings) ·
[Memory baselines](#memory-integrity-baselines) ·
[Render hooks](#render-api-inline-hook-detection) ·
[LD_PRELOAD and Vulkan layers](#ld_preload-and-vulkan-layer-detection) ·
[Implicit layer manifests](#implicit-vulkan-layer-manifest-detection) ·
[VM detection](#vmhypervisor-detection)

## Severity, and what feeds the ban pipeline

This distinction runs through everything below, so it belongs first.

| Class | Log level | Auto-reported? |
| --- | --- | --- |
| Kernel-integrity and tamper findings | `LOG_ALERT` / `LOG_CRIT` | yes, if `AC_REPORT_URL` is set |
| Heuristic signals (`LD_PRELOAD`, Vulkan layers, VM presence, JIT-allowlisted anon-exec growth) | `LOG_WARNING` | **no** |

The auto-report hook in `logmsg()` fires only at `pri <= LOG_CRIT`. That is not
merely a log-verbosity choice: it is the mechanism that keeps a machine running
MangoHud from quietly accumulating reports against its `client_id`.

---

## Syscall-table integrity

**Command:** `anticheat syscalls` · **Periodic:** every 5 s ·
**Events:** `AC_EV_SYSCALL_HOOK`, `AC_EV_SYSCALL_REDIRECT`

Two independent checks over the same table.

### Range check → `AC_EV_SYSCALL_HOOK`

Every table entry must lie inside core kernel text (`[_stext, _etext)`) **and**
outside any loaded module. The classic rootkit hook — redirecting a syscall
into module or vmalloc memory — violates both and is flagged.

*Blind spot, by construction:* a hook that redirects one core-kernel handler to
another (`sys_read` → `sys_write`) never leaves kernel text, so the range check
alone cannot see it. That gap is what the next check exists for.

### Boot-baseline check → `AC_EV_SYSCALL_REDIRECT`

Every handler address is snapshotted and SHA-256-checksummed once at module
load. Each later check recomputes and compares **per slot** against that
baseline, so an in-text redirect installed after load is caught without needing
to classify it by address range. `struct ac_syscall_check` reports
`baseline_ready`, `redirected`, `checksum_mismatch`, and both hex digests — the
whole-table checksum also catches handler churn the per-slot walk didn't
individually flag.

*Blind spots, stated plainly:*

- A redirect **already present before the module loaded** is captured as
  normal and never flagged. The baseline is of whatever was there at `insmod`.
- An attacker with kernel-write privilege equal to or greater than the module's
  own can patch `ac_syscall_baseline[]` exactly as easily as the table. This
  raises the bar against the in-scope adversary; it does not close the gap
  against the out-of-scope one. See [Threat Model](Threat-Model).

---

## Hidden-module detection

**Command:** `anticheat modules` · **Periodic:** every 10 s

The kernel's internal module list is walked in-kernel (preemption disabled,
capped at 1024 entries — `module_mutex` isn't exported) and the daemon diffs
that against `/proc/modules`. A module present in the kernel's own list but
absent from procfs is hiding, which is not something legitimate modules do.

*Known race:* the walk isn't atomic against concurrent load/unload. A
worst-case snapshot may contain a torn entry or miss a module unloading at that
exact instant. Documented and bounded, not silently wrong.

---

## ptrace and `process_vm` denial

**Enforced continuously in-kernel** ·
**Events:** `AC_EV_PTRACE`, `AC_EV_PROCESS_VM`

Kprobes on `__arm64_sys_ptrace` and its 32-bit compat entry intercept
attach/debug requests against a protected process. The request argument is
rewritten to an invalid value, so the syscall fails with `-EIO` and **the
attach never happens** — there is no side effect to unwind.

`process_vm_readv` / `process_vm_writev` — the standard way to read or write
another process's memory without ever calling `ptrace(2)` — get the same
treatment via their own native and compat kprobes: the pid argument is
rewritten, the call fails with `-ESRCH`, and not one byte of the protected
process's memory is touched.

Under `ac_policy` bit 0 (default on) the offending process is also SIGKILLed,
from a private workqueue — safe from atomic kprobe context. `ac_policy=0` makes
it log-and-deny only.

*Blind spot:* a cheat reaching process memory through some other kernel path
entirely — neither `ptrace(2)` nor `process_vm_{read,write}v` — is out of scope
for v1. There is also a narrow pid-reuse race between the kprobe's lookup and
the real syscall body's own; see [Threat Model](Threat-Model), where it's
described in full rather than minimised.

---

## RWX and anonymous executable mappings

**Command:** `anticheat scan --pid N` · **Periodic:** every 30 s
(`AC_SCAN_CHECK_INTERVAL`) · **Events:** `AC_EV_RWX`, `AC_EV_ANON_EXEC`

### RWX

A mapping that is simultaneously writable and executable is the classic
runtime code-injection signature. Flagged directly.

### Anonymous executable

An executable mapping with **no backing file at all**. Legitimate code is
always backed by a file — the binary or a shared library — so this also catches
the write-then-`mprotect(R-X)` pattern, where shellcode is written into a RW
mapping and only then made executable. W and X are never set at the same
instant, so it never trips the RWX check.

`vdso` and `vvar` legitimately land in this category. Rather than allowlisting
them by name, the daemon records **each pid's count when it is first observed**
and alerts only on a later *increase* (`anon_baseline_check()`). `vdso`/`vvar`
are present from process start and never change, so they never generate noise.

*Blind spot, and it's a real one:* this flags **presence, not content**. It has
no signature scanning and cannot distinguish injected shellcode from a
legitimate JIT engine (V8, .NET, JVM) mapping freshly-generated machine code.
A JIT-heavy protected process will legitimately grow its count over its
lifetime.

`protect --pid N --jit` marks a pid as a known JIT-using binary. Growth on an
allowlisted pid is **still logged**, at `LOG_WARNING`, just not auto-reported —
an operator still sees it; it just doesn't accumulate against a `client_id`.
The flag is per-pid and inherited by forked children, never keyed on comm or
path, since a cheat could spoof either to gain immunity.

Treat this as a signal to correlate with other evidence, not a verdict.

---

## Memory-integrity baselines

**Commands:** `scan --pid N --hash --save` / `--hash --check` ·
**Periodic:** every 60 s (`check_baselines_periodic()`)

SHA-256 over a protected process's file-backed executable mappings, compared
against a baseline an operator explicitly saved. A mismatch is a strong signal
of runtime code patching.

**The daemon never creates a baseline on its own.** Only an operator running
`--save` against a binary they have already verified clean does that. A process
with no saved baseline is silently *skipped*, not auto-trusted — the failure
mode of the opposite choice is baselining the cheat.

### Storage layout

Baselines live in `/var/lib/anticheat/baselines/`, one file per path, named by
a SHA-256 of the path (override with `AC_BASELINE_DIR`). Up to 256 segment
records per file.

Within a file, each file-backed executable mapping gets its own record keyed by
**`(inode, file offset, size)`**, not path alone. So:

- A library with more than one executable `PT_LOAD` segment gets one
  independently tracked record per segment, instead of the last `--save`
  silently overwriting the others.
- Two mappings sharing a starting file offset at different lengths don't evict
  each other.
- A mapping at a known `(inode, offset)` whose **size no longer matches** — the
  file was rebuilt at the same path — is treated as having *no compatible
  baseline* and reported as such, rather than hashed against a stale digest.
  Same treatment for a baseline written by a pre-#51 daemon in the old format.

### Durability

`--save` writes via a same-directory temp file plus `rename()`, under an
`flock()` held on the target. A write error, a killed process, or two
concurrent `--save` runs against the same path cannot corrupt the file or drop
another segment's already-saved record. A file already holding 256 *other*
segments' records fails the save outright rather than silently dropping it.

---

## Render-API inline hook detection

**Command:** `scan --pid N --check-hooks` · **Periodic:** every 30 s
(`AC_RENDER_HOOK_CHECK_INTERVAL`)

Inline-hooking the graphics API's frame-present call is *the* classic
ESP/overlay/aimbot technique. All three APIs a Linux game realistically uses
are checked:

| Symbol | Library | Covers |
| --- | --- | --- |
| `vkQueuePresentKHR` | `libvulkan.so` | native Vulkan, and Proton D3D9/10/11/12 via DXVK/VKD3D |
| `glXSwapBuffers` | `libGL.so` | native OpenGL, older Proton on wined3d's GL backend |
| `eglSwapBuffers` | `libEGL.so` | EGL contexts — increasingly common under Wayland, GLES engines |

A process using only one of the three reports the rest as "not loaded", not as
an error. Most processes only ever map one.

### Why it can't go stale

No signature database is involved. The daemon reads **the exact same on-disk
file the target has mapped**, parses its ELF section headers to find the
symbol's file-relative offset, and compares those bytes against the same offset
read from the target's memory via `/proc/<pid>/mem`. The reference copy is
whatever the target itself is currently using, read fresh at check time. Mesa,
NVIDIA driver and Vulkan loader versions can change freely; there is nothing to
maintain.

An inline/trampoline hook patches the function's bytes to jump into injected
code. That changes them. An unmodified process matches byte-for-byte.

### It compares the whole symbol, not a fixed guess

The ELF symbol table carries each function's actual size (`st_size`); the check
reads exactly that many bytes, clamped to `[AC_HOOK_CHECK_MIN_BYTES,
AC_HOOK_CHECK_MAX_BYTES]` = `[8, 512]`, or a 32-byte default when size is
unavailable.

This matters in both directions, verified against real data rather than
assumed: `glXSwapBuffers` is **17 bytes** on a real system — *smaller* than the
old fixed 32-byte window, which read past the symbol into whatever followed —
while `vkQueuePresentKHR` is **81**, long enough to hide a hook past where a
32-byte window would look. `test.sh` self-hooks `vkQueuePresentKHR` at offset
**40** and confirms the scan still flags it.

`st_size` comes from the same attacker-influenceable file as everything else
here, so it's bounded and never trusted as authoritative on its own.

### It never `dlopen()`s the target's library

This is a security property, not a style preference. The path is resolved
through the *target's own* mount namespace, which is not a trusted input — a
process can be set up so an attacker controls what is mounted at the path the
kernel reports for it. `dlopen()` would run that file's constructors **as
root**. The ELF symbol table is parsed with plain `pread()` instead. Verified
directly: a constructor planted in a file at an attacker-controlled
mount-namespace path does not run when the check reads it.

### Mount-namespace awareness

Opening the kernel-reported path from the daemon's own (host) namespace would
assume the file there is the one the target actually mapped — untrue for a
process in a container or sandbox with a private bind-mount at that path
(Flatpak, Steam Runtime). The daemon opens `/proc/<pid>/root/<path>` instead,
which the kernel resolves exactly as the target sees it. For a target sharing
the daemon's namespace, `/proc/<pid>/root` is just `/`, so this is a strict
correctness fix with no downside.

Verified empirically: without it, a private bind-mount shadowing an otherwise
identical host path silently produced the wrong reference bytes and the check
could only report "inconclusive". `test/mount_ns_probe.c` plus a real
`unshare --mount` namespace in `test.sh` exercise this against a real loaded
module.

### Blind spots

- **`LD_PRELOAD` interposition and malicious Vulkan layers** never touch the
  target symbol's bytes at all. Partially covered by the next two sections, as
  heuristics — and the environment-based part can be evaded by a process that
  scrubs its own `environ` after launch (see
  [#111](https://github.com/keanehatescoding/anticheat-arm64/issues/111)). (Neither GLX nor EGL has a layer system, so that specific gap is
  Vulkan-only; `LD_PRELOAD` applies to all three equally.)
- **Hooks inside DXVK/VKD3D's own translation-layer code**, rather than in
  `libvulkan.so` itself.
- **Hooks in the Vulkan loader's internal dispatch table**, rather than the
  exported symbol.
- **A symbol with no size info** (stripped or unusual builds) falls back to the
  32-byte default window, so a sufficiently deep detour into an unsized symbol
  could still be missed.

---

## `LD_PRELOAD` and Vulkan-layer detection

**Commands:** `scan --pid N --check-preload`, `scan --pid N --check-vklayers` ·
**Periodic:** every 10 s, **at most once per pid**

Both read `/proc/<pid>/environ` and report specific variables if set. Together
they cover the two render-hook blind spots above: interposition and layers
never touch target bytes, but both require setting something in the process's
environment to get loaded at all — with one exception, closed in the next
section.

- `--check-preload` looks for `LD_PRELOAD`.
- `--check-vklayers` looks for `VK_INSTANCE_LAYERS` / `VK_LOADER_LAYERS_ENABLE`
  (force-enabling a layer by name — the older and current loader mechanisms)
  and `VK_LAYER_PATH` / `VK_ADD_LAYER_PATH` (pointing the loader at extra
  manifest directories, which is how an attacker's layer becomes discoverable
  at all).

Both share one internal primitive, `ac_read_environ_vars()`, which reads
`environ` once and checks every candidate name in the same pass.

`/proc/<pid>/environ` is a **live read** of the process's own environment
memory (`mm->env_start..env_end`), not a snapshot taken at `exec()`. A process
can overwrite that region after launch — scrubbing `LD_PRELOAD` once its
library is loaded — and the check then sees nothing. This is a known evasion
(tracked in [#111](https://github.com/keanehatescoding/anticheat-arm64/issues/111)),
which is why these checks are heuristic signals, not verdicts. A scrubbed
preload library still appears in `/proc/<pid>/maps`.

Consequences for the output: the CLI reports `not set` when nothing is found
(that is *absence of an observed value*, not proof the process never had one),
and the periodic check stays silent when nothing is found. Log lines say
`observed in environment`, not `set at exec`.

**Warn-once-per-pid** is a noise control: the periodic check warns the first
time it observes a value for a pid and doesn't repeat it every cycle.
### Deliberately heuristics, not verdicts

MangoHud, gamemode, gamescope and plenty of other entirely legitimate tools use
both mechanisms routinely — MangoHud's overlay *is* a Vulkan layer. A game
running with an FPS overlay is normal, not suspicious, and both checks say so
in their output rather than framing every hit as an alert. Both log at
`LOG_WARNING`, below the auto-report threshold.

---

## Implicit Vulkan-layer manifest detection

**Command:** `scan --pid N --check-implicit-layers` · **Periodic:** every 30 s
(`AC_IMPLICIT_LAYER_CHECK_INTERVAL`)

`--check-vklayers` covers only the environment-variable activation path. An
*implicit* layer manifest dropped into one of the loader's default search
directories is auto-enabled with **no environment variable at all**.

This check replicates what the Vulkan loader itself does:

1. Enumerate the same directories the loader searches — the target user's own
   per-user paths (`~/.config/vulkan/implicit_layer.d/`,
   `~/.local/share/vulkan/implicit_layer.d/`, the more realistic injection
   vector since writing there needs no elevated privilege at all) and the
   system-wide ones (`/etc/vulkan/implicit_layer.d/`,
   `/usr/share/vulkan/implicit_layer.d/`, plus `/usr/local/...` counterparts).
2. Parse each `*.json` manifest found.
3. Cross-reference against the target's own `environ` (reusing
   `ac_read_environ_vars()`) to decide whether each discovered layer is
   actually active for that specific process right now — present, and not
   disabled via its own `disable_environment` variable if the manifest defines
   one.

**Per-user paths resolve against the target's user, not root's.** The daemon
runs as root while the target runs as its own user, so the uid is read from
`/proc/<pid>/status`'s `Uid:` line and resolved with `getpwuid_r()`. Using
root's `$HOME` would silently miss the entire per-user vector.

### Manifests are parsed, never executed, never trusted as well-formed

This is exactly the kind of file the check exists to be suspicious of.
`json_extract_string()` / `json_extract_disable_env()` are a small, bounded,
targeted extractor for the three fields this schema needs (`name`,
`library_path`, and the single key inside `disable_environment`'s nested
object) — not a general JSON parser. Same posture as the ELF parsing above.
Nothing from a discovered layer's `library_path` is ever opened or loaded, only
reported.

Verified directly: a truncated, syntactically broken manifest and 500 bytes of
raw random data dropped in the same directory don't crash or hang the check —
they're skipped.

### Allowlist, and why it isn't a security boundary

A small, explicitly non-exhaustive allowlist of legitimate overlay/vendor layer
name prefixes (MangoHud, vkBasalt, RenderDoc, LatencyFleX, Steam's overlay and
Fossilize layers, and the Mesa/NVIDIA/AMD/Intel/Khronos layers) keeps the
periodic check quiet on a normal Linux gaming machine. It was verified against
a real one — an actual installed Steam and Mesa layer set caught a
case-sensitivity bug in the allowlist before it shipped.

A cheat could name its own layer `VK_LAYER_MANGOHUD_overlay` to blend in. So
the **one-shot CLI check reports every active layer regardless of the
allowlist**, precisely so a human reviewing it isn't relying on name matching
alone.

### Why this one re-scans every cycle

Unlike environ, manifest files live on disk and can change while a session is
already running. Checking once per pid would be wrong here. It instead reuses
`anon_baseline_check()`'s design: whatever unrecognised layers are active the
first time a pid is observed become that pid's baseline, silently, and only a
*later increase* — a new unrecognised layer appearing mid-session — earns a
`LOG_WARNING`.

`test.sh` proves that behaviour end to end: protect a victim with no manifest
present, confirm the first pass logs nothing, drop the manifest in while the
daemon is still running, confirm the very next cycle logs it. It also proves
the whole mechanism against a real user's real `$HOME` via `$SUDO_USER` —
negative case, positive case, `disable_environment` suppression, and the
baseline/growth behaviour.

---

## VM/hypervisor detection

**Command:** `anticheat vmcheck` · **Run once at daemon startup**, not polled

Checks whether the OS itself — not any specific process — is running inside a
virtual machine. Cheat authors routinely develop and test inside a VM to keep
real hardware unbanned, or run the target game in one to reverse-engineer it in
a disposable environment.

Deliberately one-shot: unlike every process-specific check above, whether the
OS is virtualised is a fact about the machine that cannot change mid-session.
`cmd_start()` runs it once and logs the result.

**Purely userspace, no kernel module involvement.** The DMI/SMBIOS strings
under `/sys/class/dmi/id/` (`sys_vendor`, `product_name`, `board_vendor`,
typically world-readable) already return the authoritative firmware answer to
any process on the machine. Routing this through the module would add ioctl
surface for no security benefit.

AArch64 has no CPUID-style hypervisor signal, so there is no CPUID leg here —
DMI only. The x86-64 side, including its CPUID check, lives in the sibling
`anticheat_x86-64` repo.

`Microsoft Corporation` is matched **only** in combination with a
`product_name` containing `Virtual Machine` (Hyper-V's actual value), never on
`sys_vendor` alone — real Microsoft Surface hardware reports the same vendor
string and would otherwise be a false positive.

*Known, unavoidable limitation:* a hypervisor can be explicitly configured to
override those strings (QEMU's `-smbios` flag). That defeats the check
outright. It's a property of the technique, not a gap more engineering closes.

Heuristic, like the two sections above — running in a VM is completely normal
for cloud gaming, CI, testing, and GPU-passthrough streaming rigs. Logs at
`LOG_WARNING`/`LOG_INFO`, never feeds the ban pipeline.
