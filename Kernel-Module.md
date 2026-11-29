# Kernel module

`src/anticheat_module.c` — AArch64 only, kernel **6.12 or newer**.

## Why 6.12 is the floor

The module uses `sized_strscpy`, the `_noprof` allocator variants,
`for_class_mod_mem_type`, and maple-tree VMA iteration. None of those exist on
older kernels. Build it against the headers of the kernel you intend to load it
on — not against whatever tree happens to be lying around.

## Why AArch64 only

The module hooks `__arm64_sys_*` / `__arm64_compat_sys_*` kprobe symbols and
unpacks syscall arguments from the AArch64 `pt_regs` layout. An explicit
`#ifndef CONFIG_ARM64` `#error` guard rejects any other tree rather than
producing a module that compiles and then misbehaves. x86-64 lives in the
sibling `anticheat_x86-64` repo.

## Kernel config requirements

`CONFIG_KPROBES` and `CONFIG_KALLSYMS_ALL` must be enabled. If a specific probe
cannot be registered, the module **still loads** and logs the limitation rather
than failing outright — partial coverage beats no coverage, as long as the gap
is stated.

## Syscall-table discovery

`kallsyms_lookup_name` has not been exported since 5.7, so the table is found
the hard way:

1. Resolve the `__arm64_sys_read` and `__arm64_sys_write` handler addresses
   with kprobes.
2. Scan the kernel image for the 8-byte slot equal to the read handler.
3. Cross-validate the candidate against the write handler.

Addresses are KASLR-randomised at boot, and kprobe lookups return *runtime*
addresses, so the scan works on the live image. There are no hardcoded vmlinux
offsets anywhere.

The scan window is `ac_scan_window` (default 32 MB forward and backward,
clamped to 1–256 MB). Large debug or KASAN images can push the table further
out than the default covers; `dmesg` says so explicitly and suggests raising
it. See [Configuration](Configuration).

### Text bounds fallback

The range check needs `[_stext, _etext)`. Those are section labels and are not
always probe-able. If the kprobe lookups fail, the module derives the bounds
from the syscall table entries themselves and falls back to a ±64 MB window
around a known handler. Both paths cover every legitimate handler.

## The kprobe set

Twelve probe symbols, all registered at `insmod` time against the currently
running kernel:

| Probe | Symbol(s) | Purpose |
| --- | --- | --- |
| `ac_ptrace_pre` | `__arm64_sys_ptrace`, `__arm64_compat_sys_ptrace` | deny ptrace against protected processes |
| (process_vm) | `process_vm_readv` / `process_vm_writev`, native + compat | deny cross-process memory access |
| `ac_exec_pre` | `__arm64_sys_execve[at]`, `__arm64_compat_sys_execve[at]` | exec tracing |
| `ac_exit_pre` | `do_exit` | exit tracing, registry cleanup |
| `ac_clone_ret` | `kernel_clone` (kretprobe) | fork inheritance + events |
| `ac_kill_worker` | — | deferred `SIGKILL` of an offender, on a private workqueue |

`execve`/`execveat` have genuinely distinct compat syscall definitions, so the
32-bit syscall table entry is the compat wrapper rather than the generic stub —
both are probed.

### Reading syscall arguments correctly

The `__arm64_sys_*` wrappers receive a `struct pt_regs *` in `x0`
(`regs->regs[0]`) and unpack the actual syscall arguments from that frame
(native and compat args alike in `args->regs[0]` / `args->regs[1]`). The
ptrace and `process_vm` kprobes therefore read and rewrite the request/pid
**in that frame**, not in the kprobe's own `regs`, which holds the frame
pointer. Getting this backwards is the classic way to write a probe that looks
correct and silently does nothing.

### Denial without side effects

The ptrace probe rewrites the *request* argument to an invalid value, so the
syscall fails cleanly with `-EIO` and the attach never happens. The
`process_vm_*` probes rewrite the *pid* argument, so they fail with `-ESRCH`
before a single byte of the protected process's memory is touched. Neither
path lets the operation partially succeed and then get undone.

Per `ac_policy` bit 0 (default on) the offending tracer is additionally
SIGKILLed — from a private workqueue, never from atomic kprobe context.

## The protected process registry

Processes are registered **by `task_struct` reference**, not by pid number.
That makes the registry namespace-safe and immune to pid reuse for the
registry itself. (The separate, narrower pid-reuse race in the kprobes' own
lookups is documented honestly in the [Threat Model](Threat-Model).)

- **Fork inheritance** is tracked with the `kernel_clone` kretprobe. Children
  of a protected process are protected.
- **Inheritance and exec tracing key off thread-group membership**, not the
  exact registered `task_struct`. A worker thread of a protected process that
  calls `fork()` or `execve()` is covered too.
- Registry capacity is `AC_MAX_PROTS` (64).
- The `jit_allowed` flag is per-pid, set at protect time, and inherited by
  forked children — never keyed on comm name or path, since a cheat process
  could spoof either to gain immunity. `protect` itself already requires
  `CAP_SYS_ADMIN`.

## Module enumeration

`module_mutex` is not exported, so the module list is walked in a single pass
with preemption disabled and a hard cap of `AC_MAX_MODS` (1024) entries. This
races with concurrent module load/unload in a bounded, documented way: a
worst-case snapshot may contain a torn entry or miss a module being unloaded at
that instant. It is *safe*, not *atomic* — and the alternative (an unexported
mutex) isn't available.

The daemon diffs the result against `/proc/modules` to find modules hidden from
procfs.

## VMA scanning

A snapshot of the target's address space is built under the mmap **read** lock
using the maple-tree iterator, then served to userspace via a
`SCAN_BEGIN` / `SCAN_GET` / `SCAN_END` triple. The split exists because the
kernel's ioctl size field is 14 bits — 16383 bytes max — so bulk data cannot
travel in one struct. Cap is `AC_MAX_VMAS` (4096), and `truncated` is reported
when the cap is hit rather than silently returning a short list.

Unlike the ptrace kill path, the VMA scan runs **synchronously in ioctl
context**, not deferred to the workqueue. That matters when reading a crash
backtrace: a VMA-scan fault shows up as "module implicated", not under one of
the named workqueue handlers.

## 32-bit control-device callers

`ac_fops` sets both `.unlocked_ioctl` and, under `CONFIG_COMPAT`, `.compat_ioctl`
(`ac_compat_ioctl()`), so AArch32 processes can drive the control device. Only
`SCAN_GET` needs translation; see [Ioctl ABI](Ioctl-ABI#32-bit-aarch32-callers).

## Privilege checks

`CAP_SYS_ADMIN` is rechecked **on every ioctl**, not just at `open()`. A
process that opens the device while privileged and later drops privileges — a
normal and good pattern — does not retain access. Neither does one that
receives the fd via `SCM_RIGHTS` or inherits it across `exec()`.

`test/priv_drop_test.c` proves this directly against a real loaded module: open
as root, drop all privileges on the same process with the fd still open,
confirm the next ioctl is rejected with `-EPERM`.

## Module parameters

All three are `insmod`-time settable, mode `0600`, and read-only at runtime.

| Parameter | Default | Meaning |
| --- | --- | --- |
| `ac_policy` | bit 0 set | bitmask; bit 0 = SIGKILL ptrace/`process_vm` offenders. `ac_policy=0` is log-and-deny only. |
| `ac_verbose` | off | extra diagnostics in `dmesg` |
| `ac_scan_window` | 32 MB | syscall-table scan window, clamped 1–256 MB |

Setting them persistently via modprobe.d, and the rest of the tunables, are in
[Configuration](Configuration).

## Unload path

`ac_exit()` deregisters the misc device, unregisters every kprobe, clears the
protected-process table, and destroys the workqueue — in that order. `test.sh`
exercises it. If `rmmod` returns `EBUSY` the module is pinned; see
[Troubleshooting](Troubleshooting).

## Static analysis

CI runs `sparse` (`make C=2`, Kbuild's built-in integration) over
`anticheat_module.c` on every push and fails the build on any finding. The
first-ever run came back completely clean, so this holds a real verified
baseline rather than a hoped-for one — but sparse catches type, context and
locking-annotation violations, not logic bugs, use-after-free, or races. What
covers those is in [Testing](Testing).
