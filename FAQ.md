# FAQ

### Does this work on x86-64?

No. The module hooks `__arm64_sys_*` / `__arm64_compat_sys_*` symbols and
unpacks syscall arguments from the AArch64 `pt_regs` layout; an `#error` guard
rejects any other tree. x86-64 lives in the sibling `anticheat_x86-64` repo.

The **userspace daemon** is portable C and builds anywhere for development, but
releases ship the `aarch64` binary.

### Why kernel 6.12 as the floor?

`sized_strscpy`, the `_noprof` allocator variants, `for_class_mod_mem_type`,
and maple-tree VMA iteration. None exist before 6.12.

### Can I try it without root, or without loading a kernel module?

Yes — that's exactly what the mock is for:

```sh
make test-mock
```

It runs the **entire CLI** against an `LD_PRELOAD` stand-in implementing the
same ioctl ABI: status, protect/list/unprotect, VMA scan, baselines, syscall
integrity clean *and* compromised, hidden-module detection, events,
lock/unlock, and the monitoring daemon. See [Testing](Testing).

The mock never loads code into the kernel. It's a development tool.

### Will this stop a real cheat?

It raises the cost and detects the *typical* hook points. It is
defense-in-depth, not a proof. **A determined adversary with kernel privileges
can defeat any in-band detector, this one included** — that's a fundamental
limit of the technique, not a gap more engineering closes. Read
[Threat Model](Threat-Model) before deploying this anywhere that matters.

### Does it ban people automatically?

No, and that's deliberate. A report is a client-side daemon's **unverified
claim about itself**, produced on the exact machine a cheat author controls. It
can be wrong, spoofed, or replayed by someone probing for false positives.

Reports accumulate for a human to review (`GET /reports/<id>`) before deciding
to `POST /ban`. Auto-banning on unverified client input would turn a bug or a
spoofed report into a banned real player — a worse failure mode than a slower
human-in-the-loop pipeline.

### I run MangoHud / gamescope / gamemode. Will I get flagged?

Those checks are **heuristics, not verdicts**, and the design accounts for you
specifically. MangoHud's overlay *is* a Vulkan layer; `LD_PRELOAD` shims are
routine.

`--check-preload`, `--check-vklayers`, `--check-implicit-layers` and `vmcheck`
all log at `LOG_WARNING`. The auto-report hook fires only at
`LOG_ALERT`/`LOG_CRIT`, so these are visible to an operator but **never
accumulate as a report against your `client_id`**. The implicit-layer check
additionally carries a small allowlist of common legitimate overlay and vendor
layers.

### My game is a JIT (Java, .NET, Electron, a browser). Won't anon-exec detection scream?

Somewhat, yes — this is an honest limitation. `AC_EV_ANON_EXEC` flags
*presence*, not *content*, and cannot distinguish injected shellcode from a JIT
engine mapping freshly-generated code.

Two things reduce it:

1. The **baseline-delta design** — only growth *after* a pid is first observed
   counts, which is also what keeps `vdso`/`vvar` quiet without allowlisting
   them by name.
2. **`protect --pid N --jit`** marks a pid as a known JIT-using binary. Growth
   is still logged, at `LOG_WARNING`, just not auto-reported.

The flag is per-pid and inherited by forked children — never keyed on comm name
or path, since a cheat could spoof either to gain immunity.

### Does `vdso`/`vvar` cause false positives?

No. They're present from process start and never change, so the
first-observation baseline absorbs them and only later growth alerts.

### Why does `scan --check-hooks` say "not loaded" for two of the three APIs?

Because most processes only ever map one. A native Vulkan game has
`libvulkan.so` but no `libGL.so` or `libEGL.so`. That's a clean result, not an
error.

### Will the render-hook check break when Mesa or my driver updates?

No. There's no signature database. The daemon reads **the exact same on-disk
file the target has mapped**, parses its ELF headers for the symbol's offset,
and compares against the same offset in the target's memory. The reference copy
is whatever the target itself is using, read fresh at check time. There is
nothing to maintain across driver or loader versions.

### Why doesn't it just `dlopen()` the library to find the symbol?

Because the path resolves through the **target's own mount namespace**, which
is not a trusted input — a process can be set up so an attacker controls what's
mounted at the path the kernel reports for it. `dlopen()` would run that file's
constructors **as root**. The symbol table is parsed with plain `pread()`
instead, and this was verified directly, not just reasoned about.

### Does it work with Flatpak, Steam Runtime, or containers?

Yes for path resolution: the daemon opens `/proc/<pid>/root/<path>`, which the
kernel resolves exactly as the target sees it, so a private bind-mount doesn't
produce wrong reference bytes.

For pids: the default namespace resolution is already correct for the common
sandboxed-game case, because `/proc` viewed from an ancestor namespace shows
host-visible pids for descendant tasks, and `--comm` matches on that view. Only
if you have a **raw in-namespace pid and no usable comm** do you need
`protect --pid N --ns-of REFPID`. Prefer `--comm`.

### `rmmod` says `EBUSY`.

The daemon is holding `/dev/anticheat` open, or the module is explicitly
locked. Run `sudo ./anticheat unlock` — safe even if the locking process
already crashed, since it balances the global pin count directly. See
[Troubleshooting](Troubleshooting).

### Will it load itself at boot?

**No.** Nothing here auto-loads the module — not `make install`, not DKMS.
DKMS's `AUTOINSTALL="yes"` only rebuilds and installs the module for each new
kernel; loading remains a manual `modprobe`. There's no
`/etc/modules-load.d/` entry, no systemd unit for the module, and no
`modprobe_on_install` in DKMS's framework config.

### Will it survive a kernel upgrade?

`make install` won't. **Use DKMS** (`sudo ./scripts/dkms-install.sh`) or one of
the distro packages, which rebuild automatically on each new kernel. On SteamOS
and other immutable distros neither applies — use `make install-deck` and
rebuild manually after each OTA update. See [Installation](Installation).

### Secure Boot?

DKMS's built-in signing is wired to a self-generated MOK under
`/var/lib/anticheat/mok/`. The **first** build on a Secure Boot machine asks
you to reboot once and approve the key in the firmware's blue MOK Management
screen. That's a UEFI requirement — no software can auto-approve a new trusted
key — and it happens once per machine, not per kernel update.

### `dmesg` says the syscall table wasn't found.

Raise `ac_scan_window` (default 32 MB, clamped 1–256 MB) — large debug or KASAN
images can push the table further out. `anticheat syscalls` will also report
`baseline_ready == 0` in this state. See
[Configuration](Configuration#ac_scan_window).

### Does the report server need TLS?

For anything beyond localhost or a genuinely trusted LAN, **yes** — it speaks
plain HTTP, so bearer keys travel in plaintext. Put a reverse proxy in front
and pass `--trust-proxy`.

If the daemon and server are on the same host, `--unix-socket` sidesteps the
problem entirely rather than working around it. See
[Report Server](Report-Server).

### Does reporting phone home by default?

No. `AC_REPORT_URL` unset — the default — means reporting is a complete no-op
with **no network activity at all**.

### Can a hung report server stall detection?

No. Connect, send and receive are each bounded to 3 s, using a non-blocking
connect plus `poll()` rather than `SO_SNDTIMEO` alone (which doesn't bound
`connect()` on Linux). A failed report logs a local warning and nothing else.
One caveat: `getaddrinfo()` isn't timeout-bounded — use a literal IP if that
matters.

### Is it safe to run on my main machine?

The *daemon and CLI*, yes. Anything that **loads the real module for
testing** — `sudo ./test.sh`, the live-test helpers, real-module ioctl
fuzzing — should run in a VM. A bug in a loaded kernel module can panic or
corrupt the host, not just crash a process. And the module has had no
independent security audit; see
[Threat Model](Threat-Model#what-production-ready-claims-today).

### Can I use this to bypass or disable another anticheat?

No. This is defensive security instrumentation and contains no code to bypass,
disable, or defeat any other protection. Use it only on systems you own or are
authorised to protect.

### I found a security bug.

Don't open a public issue or PR. Follow
[SECURITY.md](https://github.com/keanehatescoding/anticheat-arm64/blob/master/SECURITY.md).
