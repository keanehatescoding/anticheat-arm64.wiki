# ioctl ABI

`src/anticheat.h` — the shared contract between `anticheat.ko` and the
userspace daemon. Plain C types only, so the same header compiles into both
kernel and userspace code.

```c
#define AC_DEV_PATH      "/dev/anticheat"
#define AC_IOCTL_MAGIC   0xAC
#define AC_IOCTL_VERSION 2
```

**Every command rechecks `CAP_SYS_ADMIN`**, not just `open()`. See
[Kernel Module](Kernel-Module#privilege-checks).

## Why bulk data uses begin/get/end triples

The kernel's ioctl size field is **14 bits** — 16383 bytes maximum. A 4096-entry
VMA snapshot or a 1024-entry module list cannot travel in one struct. So both
are transferred as: `BEGIN` (build the snapshot, return counts), `GET` (pull one
entry by index), `END` (release it).

## Commands

| Command | Nr | Direction | Payload |
| --- | --- | --- | --- |
| `AC_IOCTL_STATUS` | 1 | R | `struct ac_status` |
| `AC_IOCTL_ADD_PROC` | 2 | W | `struct ac_proc_id` |
| `AC_IOCTL_DEL_PROC` | 3 | W | `struct ac_proc_id` |
| `AC_IOCTL_SCAN_BEGIN` | 4 | RW | `struct ac_scan_begin` |
| `AC_IOCTL_CHECK_SYSCALLS` | 5 | R | `struct ac_syscall_check` |
| `AC_IOCTL_GET_EVENTS` | 7 | RW | `struct ac_event_list` |
| `AC_IOCTL_FLUSH_EVENTS` | 8 | — | none |
| `AC_IOCTL_LIST_PROTECTED` | 9 | R | `struct ac_prot_list` |
| `AC_IOCTL_LOCK` | 10 | — | none |
| `AC_IOCTL_UNLOCK` | 11 | — | none |
| `AC_IOCTL_SCAN_GET` | 12 | RW | `struct ac_scan_get` |
| `AC_IOCTL_SCAN_END` | 13 | — | none |
| `AC_IOCTL_MODS_BEGIN` | 14 | R | `unsigned int` (count) |
| `AC_IOCTL_MODS_GET` | 15 | RW | `struct ac_mod_get` |
| `AC_IOCTL_MODS_END` | 16 | — | none |

Nr 6 is unused — it is not a gap to be filled casually. See the versioning note
at the bottom.

### 32-bit (AArch32) callers

`struct ac_vma_info` contains an `unsigned long flags`, which is 4 bytes for a
32-bit process and 8 for a native arm64 one. That changes `sizeof(struct
ac_scan_get)` (176 vs 184) and therefore the `_IOWR` number, so a 32-bit
`AC_IOCTL_SCAN_GET` cannot be forwarded unchanged. The module registers
`.compat_ioctl` (under `CONFIG_COMPAT`):

- every ioctl whose layout is identical in both ABIs goes through
  `compat_ptr_ioctl()`;
- `AC_IOCTL_SCAN_GET32` (`_IOWR(AC_IOCTL_MAGIC, 12, struct ac_scan_get32)`) is
  handled explicitly: `CAP_SYS_ADMIN` check, `compat_ptr()` on the argument, the
  shared `ac_scan_fetch()` helper, then conversion with `ac_vma_info_to32()`.
  `flags` is narrowed to its low 32 bits, so arm64-only high VM bits are dropped.

`AC_IOCTL_VERSION` is unchanged: the native layout did not change. The layout
contract is pinned by `test/compat_ioctl_layout_test.c`
(`make compat-ioctl-layout-test`, part of `make ci`).

## Limits

| Constant | Value |
| --- | --- |
| `AC_MAX_COMM` | 16 |
| `AC_MAX_PROCS` | 64 |
| `AC_MAX_PROTS` | 64 |
| `AC_MAX_VMAS` | 4096 |
| `AC_VMA_PATH` | 128 |
| `AC_MOD_NAME_LEN` | 64 |
| `AC_MAX_MODS` | 1024 |
| `AC_MAX_EVENTS` | 64 |
| `AC_EVENT_DATA` | 128 |
| `AC_GET_EVENTS_MAX_BLOCK_MS` | 1000 |

## Event types

```c
AC_EV_FORK = 1        protected process forked (child inherits)
AC_EV_EXEC            protected process called execve
AC_EV_EXIT            protected process exited
AC_EV_PTRACE          ptrace attempt against a protected process (denied)
AC_EV_SYSCALL_HOOK    syscall table entry outside core kernel text
AC_EV_RWX             executable+writable mapping in a protected process
AC_EV_ANON_EXEC       executable mapping with no backing file
AC_EV_INFO            informational (module load/unload, ...)
AC_EV_PROCESS_VM      process_vm_readv/writev against a protected process (denied)
AC_EV_SYSCALL_REDIRECT  handler address changed vs boot baseline, still in-text
```

**`AC_EV_PROCESS_VM` and `AC_EV_SYSCALL_REDIRECT` were appended, not inserted**
alongside the semantically related `AC_EV_PTRACE` and `AC_EV_SYSCALL_HOOK`.
Inserting would have renumbered every later value, so a daemon and module built
at different versions could silently misclassify events that already shipped.
Appending is the rule here, and it's worth preserving.

## Key structures

### `struct ac_status`

Reports `version` (`AC_IOCTL_VERSION`), the discovered `syscall_table_addr`,
`active_procs`, `events_dropped` (cumulative since load), `locked`, and
`syscall_hook_count` from the last check.

### `struct ac_proc_id`

```c
int  pid;
int  ref_pid;      /* <=0: resolve pid in the caller's own namespace (default).
                    * >0:  resolve pid within the namespace host-pid ref_pid
                    *      lives in -- see --ns-of. */
int  jit_allowed;  /* mark this pid as a known JIT-using binary */
char comm[AC_MAX_COMM];   /* informational, may be empty on input */
```

### `struct ac_scan_begin`

Inputs `pid`, `ref_pid`, and `emit_events` (1 = also push `AC_EV_RWX`).

Outputs `n_vmas`, `rwx_count`, `exec_count`, `anon_exec_count`, `truncated`
— and `resolved_pid`.

> **`resolved_pid` is not decoration.** It is `pid` as seen in the *caller's*
> namespace — identical to the input when `ref_pid <= 0`, otherwise the host
> pid the ns-of lookup landed on. Use it, never the input `pid`, for any
> `/proc/<pid>/...` access on the host side after a namespace-relative scan.

### `struct ac_syscall_check`

The range-check fields — `table_addr`, `nr_syscalls`, `total`, `non_text`,
`hooked` (kept equal to `non_text` for compat), `ok` — only ever describe
*where* an entry points relative to core text. A hook swapping one in-text
handler for another is invisible to them **by design**.

The baseline fields are what close that:

```c
unsigned int baseline_ready;      /* 1 if a boot-time snapshot was captured */
unsigned int redirected;          /* entries differing from baseline, still in-text */
unsigned int checksum_mismatch;   /* whole-table SHA-256 differs */
char baseline_sha256[65];         /* captured at load; empty if !baseline_ready */
char current_sha256[65];          /* live table as of this check */
```

`checksum_mismatch` is redundant with `redirected` for the in-text case, but
also catches handler churn the per-slot walk didn't individually flag.

`baseline_ready == 0` means the syscall table couldn't be located at load time
— see [`ac_scan_window`](Configuration#ac_scan_window).

### `struct ac_event_list`

```c
unsigned int count;
unsigned int dropped;    /* cumulative */
unsigned int block_ms;   /* in */
struct ac_event events[AC_MAX_EVENTS];
```

`block_ms` is the one field with subtle semantics:

- **0 — including a zero-filled struct, exactly what every pre-v2 caller
  sends — returns immediately**, identical to behaviour before the field
  existed.
- **>0** asks the kernel to block interruptibly for up to that many
  milliseconds, woken early the moment an event is pushed. The kernel clamps it
  down to `AC_GET_EVENTS_MAX_BLOCK_MS` (1000), so a malicious or just buggy
  caller can't tie up a kernel thread indefinitely — and the worst-case
  ioctl-fuzz cost of landing on this command with an empty ring stays bounded.
- **A signal interrupts the wait** — including one used only to ask a thread to
  stop, e.g. `SIGTERM` — and the ioctl returns `-EINTR`/`-ERESTARTSYS`.
  **Callers must not treat that as the field being ignored.**
- It is **not echoed back on output**; the kernel does not promise to preserve
  it across the call.

### `struct ac_vma_info`

`start`, `end`, `offset`, `inode`, raw `flags` (kernel `VM_*` semantics),
`is_file`, and `path[AC_VMA_PATH]`.

The daemon interprets flags with its own constants rather than pulling in
kernel headers:

```c
#define AC_VM_EXEC  0x4
#define AC_VM_WRITE 0x2
```

These are the Linux ABI bit numbers, stable for decades. The module reports
**raw** `vma->vm_flags`, so these values must match the running kernel.

### `struct ac_prot_item` / `ac_prot_list`

`pid`, `jit_allowed` (echoes the registry's current flag), `comm`. Up to
`AC_MAX_PROTS` items.

---

## Versioning

`AC_IOCTL_VERSION` is **not** the package version. It moves on a much rarer
trigger: bump it only when the ioctl struct layout itself changes
incompatibly. A daemon and module built at different `AC_IOCTL_VERSION`s are
precisely the "these two don't speak the same protocol" case it guards against
— `anticheat status` is where a mismatch surfaces.

`dkms.conf`'s `PACKAGE_VERSION` and `MODULE_VERSION()` move together on their
own schedule. See [Releasing](Releasing).

## Fuzzing this interface

`test/ioctl_fuzz` hammers every `AC_IOCTL_*` with malformed sizes, boundary
values, and null/unmapped/wild pointers — the actual attack surface any local
process holding an open fd can reach. See [Testing](Testing#ioctl-fuzzing).
