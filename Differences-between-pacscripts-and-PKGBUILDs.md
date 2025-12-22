Because pacscripts are not designed for Arch Linux and PKGBUILDs for Debian-based systems, there are of course subtle differences and additions that we have made to the PKGBUILD format that comprise a "pacscript", which are will be documented here, and will be split into three sections: [changes](#changes), [enhancements](#enhancements), and [missing](#missing), although many enhancements will also change functionality, so you should read through it all.

# Changes
## `pkgver()` is internalized
`pkgver()` is usually defined explicitly in a PKGBUILD but has been internalized in the pacscript format, so you may use it in functions without defining it.

## `install` files

> [!NOTE]
> https://github.com/pacstall/pacstall/wiki/101.2-Functions#maintainer-scripts.

These do not exist in pacscripts, instead they are functions.

# Enhancements
## `arch` additions
### `any`/`all` difference

> [!NOTE]
> https://github.com/pacstall/pacstall/wiki/101.1-Variables#arch.

In a PKGBUILD, `arch=(any)` indicates that a package can be built on any architecture and once built, it can function on any other architecture. Examples include bash scripts, Java programs, etc. In the pacscript format, there is a subtle change to this alongside another key that can be used.

In the pacscript format, `arch=('any')` *now* indicates that a package can be built for *any* architecture, but once built, only works on the architecture that it was built for. This is common for source packages. `arch=('all')` indicates that a package can be built for *all* architectures, and once built, works on *all* architectures.

While a pacscript that is ported from the AUR using `arch=(any)` will work (at least locally), it is technically incorrect and should be fixed.

### `AARCH`

In order to keep relatively high compatibility with PKGBUILDs, we offer the `AARCH` variable alongside `CARCH`.

`AARCH` will give the Arch Linux version of the current architecture, or the output of `$HOSTTYPE` otherwise.

`CARCH` now is the output of `dpkg --print-architecture`.

# Missing
## `depends` soname detection

pacscripts do not currently support `.so` names as dependencies, nor clamping versions.

## `groups`

pacscripts do not support this array.

## `options`

pacscripts do not support this array.