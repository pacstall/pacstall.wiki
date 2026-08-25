## Introduction

As you are making Pacscripts with certain build systems, such as Cargo, CMake, Make, Meson, Poetry, Shell, etc, you should know of some best practices in order to get the most out of your scripts.

Whenever possible, make sure to use the upstream developer's build system to install files as well.

For this guide, we are using the hypothetical directory `source/` as the directory where our sources were extracted to.

## General Best Practices

### Dependency Clamping

We as reviewers *love* when you include dependency clamps! But even more importantly, people who install your script will love you too! Users hate when they have a really long build, and hate it even more when it fails 10 minutes in because a dependency listed in your pacscript had too small a version. Whenever you can, include dependency clamps, especially if upstream provides them to you in a `BUILD.md` or some file like that. This means that instead of failing at compile-time, pacstall will alert the user that a version found in their repositories is too small and will provide a nicer error.

### Specific Version Packages

We also *love* when packages don't mess with other packages' versions! Let's use the imaginary package manager `foobar` as an example. On your system currently exists `foobar=1.0.0`, which you use for your job, but you install a pacscript that requires `foobar>=2.0.0` to build. Suddenly, you now have your global `foobar` at a version that you can't use for your work anymore, so you'll have to reinstall `foobar=1.0.0` manually afterwards.

Many package managers in Ubuntu are shipped so that you can install specific localized versions of many package managers, without tampering with the global one:

| Package Manager | Specific Version Scheme |      Example     |
|:---------------:|:-----------------------:|:----------------:|
|     `cargo`     |      `cargo-${ver}`     |   `cargo-1.94`   |
|     `golang`    |    `golang-${ver}-go`   | `golang-1.23-go` |
|      `zig`      |       `zig${ver}`       |     `zig0.16`    |

By using one of these specific versions (when available), your users can rest happy knowing that their global package manager versions are not being altered by one package.

---

### Cargo

#### Dependencies

For locking the dependencies in `makedepends`, the following scheme is used:

```bash
makedepends=("cargo-${_min_cargo} | cargo>=${_min_cargo} | rustup")
```

Where `$_min_cargo` is the MSRV. `cargo-${_min_cargo}` is ideal because it doesn't require the global rust package to be bumped, and if some bespoke version is installed, it won't mess around with another package (`cargo`)'s version. For instance, as of August 17th, 2026, Ubuntu Noble carries the following packages:
* `cargo-1.91`
* `cargo-1.89`
* `cargo-1.85`
* `cargo-1.84`
* `cargo-1.83`
* ...
* `cargo-1.74`

The downside of this approach is that if the exact cargo version is not available (but newer versions are), pacstall cannot detect that. For instance, if you have `_min_cargo='1.83'` on a system that only carries `cargo-1.84` and newer, even though there are versioned packages that will work, pacstall cannot detect it, and will move onto the next constraint.

The next best is `cargo>=${_min_cargo}`, which will bump the global rust package version.

Finally, `rustup` should be included as a last resort, since, if it can be installed, will install any rust version.

#### Best Practices

There are a couple practices that should be used when using Cargo, such as:

* Using the `Cargo.lock` file, instead of the `Cargo.toml` file, by supplying the [`--locked`](https://doc.rust-lang.org/cargo/commands/cargo-build.html#manifest-options) flag. This is used in order to make sure that you are using precise dependency version specifications chosen by upstream.
* Using the `--release` flag, in order to build the fastest and smallest binary.
* Use `-j"${NCPU}"` to build with all cores.
* Trying not to fiddle with build flags enabled in `Cargo.toml`. We believe that upstream knows best for their package and therefore try not to mess with their setup. The one exception is [feature flags](https://doc.rust-lang.org/cargo/reference/features.html), which you can change if enabling (or disabling) a feature would allow for better system integration or a generally better user experience.
* Use [`cargo msrv find`](https://github.com/foresterre/cargo-msrv) to find the lowest possible cargo version that can be used to build this package and version lock it in `makedepends`.

All together, your command to build the package should be this:

```bash
export PATH="/usr/lib/rust-${_min_cargo}/bin:${PATH}"
cargo build -j"${NCPU}" --release --locked
```

and all together for installation of the binary would be:

```bash
build() {
  cd source/
  export PATH="/usr/lib/rust-${_min_cargo}/bin:${PATH}"
  cargo build -j"${NCPU}" --release --locked
}

package() {
  cd source/
  install -Dm755 "target/release/binary" -t "${pkgdir}/usr/bin"
}
```

### Meson

* Set the package prefix to `/usr` using `--prefix=/usr` (as to not default to `/usr/local` as mandated by [Debian packaging guidelines](https://www.debian.org/doc/debian-policy/ch-opersys.html#site-specific-programs)).
* Set the buildtype to `release`, using [`--buildtype=release`](https://mesonbuild.com/Builtin-options.html#core-options).
* Install using [`DESTDIR`](https://www.gnu.org/software/make/manual/html_node/DESTDIR.html).

All together, your Pacscript should look similar to this:

```bash
prepare() {
  cd source/
  # Use `build` as the build directory
  meson setup build/ --buildtype=release --prefix=/usr
}

build() {
  cd source/
  ninja -C build/ -j"${NCPU}"
}

package() {
  cd source/
  DESTDIR="${pkgdir}" ninja -C build/ install
}
```

### Cmake

CMake can be a little tricky because some projects have very specific instructions for building their package, so please check with upstream first before using this guide.

Generally, you will want to:
* Setup a build directory in `prepare()`.
* Build inside that directory with a release flag and compile it.
* `make install` after.

All together, your pacscript might look like this:

```bash
prepare() {
  cd source/
  mkdir build/
}

build() {
  cd source/build/
  cmake -DCMAKE_BUILD_TYPE=Release ..
  make -j"${NCPU}"
}

package() {
  cd source/
  make DESTDIR="${pkgdir}" install
}
```

### Make

Generally, `make` follows a cycle that is very easy to follow. Check with upstream first if they use anything else before running `make`, but if they don't have that, generally you run:
* `make -j"${NCPU}"` to build the package with all cores.
* `make DESTDIR="${pkgdir}" install` to install the package to the staging area for package creation.

All together your Pacscript might look like this:

```bash
build() {
  cd source/
  make -j"${NCPU}"
}

package() {
  cd source/
  make DESTDIR="${pkgdir}" install
}
```

### AppImages

While technically not a build system, there are some packaging guidelines for these packages.

1. Never extract appimages out of their compressed format to install to `/`.
2. If you ship a [desktop file](https://wiki.archlinux.org/title/Desktop_entries), modify the `Exec` line to `Exec=env APPIMAGELAUNCHER_DISABLE=1 $COMMAND$` in order to prevent [AppImageLauncher](https://github.com/TheAssassin/AppImageLauncher) from trying to integrate an already integrated appimage to the system.
3. If you do not ship an external desktop file, you are permitted to extract it from the appimage itself, then follow step #2.

### Binary

Binary packages are one of the easiest package types to make besides `-deb`. Most binary packages will have one required command to install the program, and maybe a couple more for the license and documentation if provided. The `install` command is recommended because it can create the full directory you're installing to without needing `mkdir`, and it offers install permissions all in one command.

```bash
package() {
  cd source/
  install -Dm755 "binary" -t "${pkgdir}/usr/bin/"
  # Or to install to another name
  install -Dm755 "binary" "${pkgdir}/usr/bin/other_name"
}
```