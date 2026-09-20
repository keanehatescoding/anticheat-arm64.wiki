# Releasing

Canonical copy:
[`RELEASING.md`](https://github.com/keanehatescoding/anticheat-arm64/blob/master/RELEASING.md).

## Two version numbers that mean different things

### The package version — moves every release

Tracked in **two places that must move together**:

- **`dkms.conf`'s `PACKAGE_VERSION`.** This is not cosmetic. It's the literal
  path component DKMS uses for the staged source
  (`/usr/src/anticheat-$PACKAGE_VERSION`) and the built module
  (`/var/lib/dkms/anticheat/$PACKAGE_VERSION/...`). `scripts/dkms-install.sh`
  reads it dynamically rather than hardcoding it, so that script needs no edit
  on a bump.
- **`MODULE_VERSION("...")`** at the bottom of `src/anticheat_module.c` —
  what `modinfo anticheat.ko` shows.

Plain `MAJOR.MINOR.PATCH`, bumped by judgment rather than a mechanical rule,
since this is a kernel module plus CLI pair, not a library with a formal public
API:

| Bump | When |
| --- | --- |
| **MAJOR** | an incompatible change to the daemon↔module ioctl wire protocol, or removing/renaming a CLI subcommand or its documented behaviour |
| **MINOR** | a new detection feature, subcommand, or flag, backward compatible |
| **PATCH** | bug fixes, hardening, docs, CI — no new user-facing surface |

### `AC_IOCTL_VERSION` — moves on a much rarer trigger

In `src/anticheat.h`. This is the **wire-protocol version** for the
`/dev/anticheat` ioctl ABI, reported by `anticheat status` — not the package
version.

Bump it **only when the ioctl struct layout itself changes incompatibly**. A
daemon and module built at different `AC_IOCTL_VERSION`s are precisely the
"these two don't speak the same protocol" case it guards against. It moves
independently of whatever `PACKAGE_VERSION`/`MODULE_VERSION` bump is happening
in the same release.

See [ioctl ABI](Ioctl-ABI#versioning).

---

## Checklist

**1.** Confirm `master` is green and skim `git log v<LAST>..HEAD` for anything
that changes the bump above. Does anything touch the ioctl ABI? A new
subcommand? Just fixes?

**2.** Bump `dkms.conf`'s `PACKAGE_VERSION` and `MODULE_VERSION(...)` in
`src/anticheat_module.c` **together, in one commit**. Bump `AC_IOCTL_VERSION`
in `src/anticheat.h` too — but **only** if this release actually changes the
ioctl struct layout.

**3.** Open that as a normal PR, same flow as every other change. Get it
through CI. Merge it.

**4.** Tag the merged commit and push the tag:

```sh
git checkout master && git pull --ff-only
git tag -a v<VERSION> -m "v<VERSION>"
git push origin v<VERSION>
```

**5.** The tag push triggers `.github/workflows/release.yml`, which builds the
userspace daemon for ARM64 — packaged as a **permission-preserving**
`anticheat-<tag>-aarch64.tar.gz`, because a bare binary asset doesn't reliably
keep its executable bit through a GitHub Release download — and creates a
Release at that tag.

That's the actual point of tagging: CI-built artifacts from a plain push are
ephemeral (they expire, and aren't a stable download link); a Release's
attached assets are permanent.

> **The kernel module is deliberately not published as a raw `.ko` asset.** The
> workflow still builds it — the same linux-6.12-headers compile smoke test
> `ci.yml` runs on every push, so the Release is gated on it compiling — but
> doesn't attach it. A `.ko` linked against a *synthesized* `Module.symvers` to
> satisfy modpost is not the same thing as a module verified to load on a real
> running kernel; vermagic and, on a target with `CONFIG_MODVERSIONS`, symbol
> CRC checks would plausibly reject it against a real distro kernel. Publishing
> it as a generic downloadable "linux 6.12 module" would overstate what was
> verified. `make module`, `scripts/dkms-install.sh`, and the AUR package each
> build a real one against the installing machine's own kernel instead.

**6.** Sanity-check the published Release **before announcing anything**:
download each daemon archive, `tar -xzf` it, confirm the extracted binary is
executable without a manual `chmod`, and run its `--help`/`status` against the
userspace mock (no root needed).

This is **not** a substitute for real load-time testing of the kernel module on
a live kernel — see step 5 — just a check that the shipped assets aren't
obviously broken.

**7.** Update the AUR package to match, in *its* own git checkout, not this
repo:

```sh
sed -i "s/^pkgver=.*/pkgver=<VERSION>/; s/^pkgrel=.*/pkgrel=1/" PKGBUILD
updpkgsums
makepkg --printsrcinfo > .SRCINFO
git commit -am "Update to v<VERSION>" && git push
```

`pkgrel` bumps on its own, without a `pkgver` change, only if the *packaging*
changes but upstream didn't — e.g. a PKGBUILD fix.

**8.** Bump the in-repo Debian and Fedora packaging to match. Neither is
published anywhere automatically — no PPA or COPR is wired up — this just keeps
`packaging/` buildable at the new version for anyone building locally:

```sh
# packaging/debian/changelog -- new entry at the top
cd packaging/debian && dch -v <VERSION>-1 "New upstream release." && cd -

# packaging/fedora/hypranticheat.spec -- bump Version: and add a %changelog entry
rpmdev-bumpspec -n <VERSION> -c "New upstream release." packaging/fedora/hypranticheat.spec
```

---

## No pre-release versions

There is no separate `-dev` or pre-release version between releases. The next
bump happens at **step 2 of the next release**, not right after this one ships.
