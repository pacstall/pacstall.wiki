### Introduction

As you are making Pacscripts with certain build systems, such as Cargo, CMake, Make, Meson, Poetry, Shell, etc, you should know of some best practices in order to get the most out of your scripts.

#### Cargo
There are a couple practices that should be used when using Cargo, such as:
* Using the `Cargo.lock` file, instead of the `Cargo.toml` file, by supplying the `--locked` flag. This is used in order to make sure that you are following how upstream builds their package exactly.
* Using the `--release` flag, in order to build the fastest and smallest binary.
* Using the `-j"$(nproc)"` flag, which will tell Cargo to build the package with as many cores as possible.

All together, your command to build the package should be this:
```bash
cargo build -j"$(nproc)" --release --locked
```

#### Meson
* Set the package prefix to `/usr` using `--prefix=/usr`.
* Install using `DESTDIR`.

All together, your Pacscript should look similar to this:
```bash
prepare() {
    # Use `build` as the build directory
    meson build --prefix=/usr
}

build() {
    ninja -C build -j"$(nproc)"
}

install() {
    sudo DESTDIR="${pkgdir}" ninja -C build install
}
```