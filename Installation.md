# Installation

**ARM64 (AArch64) only.** The module has an `#error` guard and refuses to build
anywhere else. The userspace daemon is portable C and builds anywhere for
development, but releases ship the `aarch64` binary.

## Requirements

| Component | Needs |
| --- | --- |
| Daemon / CLI | a C compiler. That's it. |
| Kernel module | kernel headers for **6.12 or newer**, for the kernel you intend to load it on |
| Report server | Python 3, stdlib only — zero third-party dependencies |

The module uses `sized_strscpy`, the `_noprof` allocators,
`for_class_mod_mem_type`, and maple-tree VMA iteration, none of which exist
before 6.12. `CONFIG_KPROBES` and `CONFIG_KALLSYMS_ALL` must be enabled.

The Makefile **auto-detects a clang/LLVM-built kernel** (as on Arch and
CachyOS) and builds with the matching toolchain.

## Building

```sh
make              # anticheat.ko + anticheat binary
make daemon       # userspace only
make module       # module only
make test-mock    # run the CLI against the userspace mock (no root needed)
```

Cross-compiling the module from x86-64:

```sh
make KDIR=<path-to-arm64-tree> ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- module
```

## Loading and first use

```sh
sudo insmod ./anticheat.ko          # or: sudo modprobe anticheat, after install
sudo ./anticheat status
sudo ./anticheat protect --pid $(pgrep -x mygame)
sudo ./anticheat scan --pid <pid> --hash --save
sudo ./anticheat start
```

`sudo make install` puts the binary in `/usr/local/sbin` and the module in
`/lib/modules/$(uname -r)/extra/`.

> **Nothing here auto-loads the module at boot.** Not `make install`, not DKMS.
> Whatever `insmod`/`modprobe` you ran is the only thing that will load it
> again. See [Troubleshooting](Troubleshooting) if that's not what you want.

---

## DKMS — surviving kernel upgrades, and Secure Boot

`make install` places a static build. It does **not** survive the next kernel
upgrade, and it will not load at all under Secure Boot without a signature. For
a normal desktop distro, use DKMS:

```sh
sudo ./scripts/dkms-install.sh
```

This registers the module with DKMS, which rebuilds it automatically whenever a
new kernel package is installed.

### Secure Boot signing

The installer also drops `/etc/dkms/framework.conf.d/anticheat.conf`, pointing
DKMS's **built-in** module signing at a self-generated Machine Owner Key under
`/var/lib/anticheat/mok/`. From then on DKMS signs every build with it
automatically — no custom signing script involved.

The *first* build on a machine with Secure Boot enabled will ask you to reboot
once and approve the key in the firmware's blue **MOK Management** screen.
That's a UEFI requirement — no software can auto-approve a new trusted key, by
design — and it happens once per machine, not per kernel update.

### Toolchain detection

DKMS builds use the same clang/LLVM autodetection as `make module`, via
`scripts/dkms-build.sh` (called from `dkms.conf`): a target kernel built with
clang gets `LLVM=1` (full LLVM) or `CC=clang` (mixed toolchain) automatically,
based on the target's own `.config`. If that config is unreadable and the
target kernel needs clang, export `LLVM=1` or `CC=clang` for the build by hand.

### Removing the DKMS registration

```sh
sudo dkms remove -m anticheat -v 1.0.0 --all   # version from dkms.conf
```

This stops rebuild-on-kernel-upgrade as well as removing the built module.

---

## Distribution packages

All three produce the same `hypranticheat` / `hypranticheat-dkms` split, with
the DKMS + MOK setup wired into the package manager's own hooks rather than a
manual script run.

### Arch Linux / AUR

`packaging/aur/` — a split-package `PKGBUILD` hooked into pacman's
`post_install` / `post_upgrade` / `pre_remove`. See `packaging/aur/README.md`.

**This one has been built and verified on a real Arch machine.**

### Debian / Ubuntu

`packaging/debian/` — a `debian/` control directory. Stage it as `debian/` at
the repo root to build; see `packaging/debian/README.md`. DKMS + MOK setup
lives in the `postinst` / `prerm` maintainer scripts.

Not uploaded to the Debian archive — build a local `.deb` with
`dpkg-buildpackage`.

### Fedora / RPM

`packaging/fedora/hypranticheat.spec` — a standard `rpmbuild` spec, with the
DKMS + MOK setup in `%post` / `%preun` scriptlets. See
`packaging/fedora/README.md`.

> **Debian and Fedora packaging has not yet been run through a real
> `dpkg-buildpackage` / `rpmbuild` plus install cycle.** Read the "Not yet
> verified" section in each one's README before relying on it. This is stated
> rather than implied because the AUR package *has* been verified and the
> difference matters.

---

## SteamOS / Steam Deck / other immutable distros

`/lib/modules` and `/usr` are read-only on SteamOS and are replaced wholesale
on every OTA update, so neither `make install` nor DKMS's kernel-postinst
rebuild hook applies. Use:

```sh
make install-deck                                # installs under ~/.local/share/anticheat
sudo insmod ~/.local/share/anticheat/anticheat.ko
```

This must be rebuilt and reloaded **manually after every SteamOS update** —
there is no on-device header package for DKMS to rebuild against. Making this
survive updates unattended would mean CI-prebuilding a `.ko` per SteamOS kernel
release.

---

## Verifying the install

```sh
sudo ./anticheat status     # version, syscall table address, counts
sudo ./test.sh              # full end-to-end live test (root; loads the module)
sudo ./diag.sh              # dmesg, discovery details, module walk
```

`test.sh` loads the module, protects a victim `sleep` process, verifies fork
inheritance, attempts a `strace -p` attach (which must be denied), runs scans
and baselines, and verifies lock/unlock semantics. If it ends in a crash or
hang rather than a clean result, go to [Troubleshooting](Troubleshooting)
**before** reloading the module.

## Uninstalling

```sh
sudo ./anticheat unlock     # if pinned
sudo rmmod anticheat
sudo make uninstall         # or: make uninstall-deck
```

`rmmod` returning `EBUSY` means the daemon still holds the device open or the
module is explicitly locked. `unlock` is safe even if the locking process
already died.
