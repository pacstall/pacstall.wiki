## Creating a pacscript

This page is a reference page containing most variables/arrays/functions that a person should reasonably expect to have when creating a pacscript. Below is a list of every base variable/function/array, and each will be explained later down.

```bash
pkgname="foo" # Package name
repology=("project: bar") # Repology reference for pacup
arch=('any' 'amd64' 'arm64') # Architectures that this program can build on
pkgver="1.0.0" # Upstream package version
pkgrel="3" # Counter for pacscript modifications past $pkgver
epoch="4" # Force a package to be seen as newer than any previous version
url='https://foo.com/bar' # Homepage for package
source=(
  "https://github.com/Elsie19/foo/archive/refs/tags/${pkgver}.zip"
  "https://github.com/Elsie19/foo/archive/refs/tags/foo.desktop"
) # A list of downloadable files
{b2 sha512 sha384 sha256 sha224 sha1 md5}sums=("9cc57f2ca39c2d81aed7e3d82af0b5711863bd3403bb8f024c4c3b4ecf9652a4" 'SKIP') # A list of sums based on a given hash type
nosubmodules=("foo") # List of sources that should not clone submodules
noextract=("bar") # List of sources that should not be extracted
depends=("kdenlive") # Dependencies needed during runtime
makedepends=("ed>=1.20.1" "gcc") # List of dependencies only needed to build
checkdepends=("just") # List of dependencies only needed for testing
optdepends=("bar: not foo"
  "alacritty: a blazing fast terminal"
) # A list of optional dependencies and a description
pacdeps=("dmenu" "tuner") # List of packages from pacstall to be used as dependencies
breaks=("libbar-git") # Packages that conflict with this package
conflicts=("libfoo-git" "libfoo-bin" "libfoo-app") # Packages that cannot be installed at the same time as $pkgname
replaces=("alacritty") # This package can overwrite files from packages in replaces
gives="libfoo" # Override $pkgname to create a package with name $gives
pkgdesc="Ultimate program capable of foo and bar
Here is a long description started on a newline." # Description for package
backup=('usr/share/pacstall/repo/pacstallrepo') # A list of files without the leading '/' that tell dpkg to consider them configuration files
priority='essential' # Tells dpkg to set a package priority
maintainer=("Mr. Person <mr.person@protonmail.com>" "Other person <other@gmail.com>") # List of maintainers of a package
mask=('fizzle') # Prevent apt packages from being installed with this name
provides=('foo') # Provides virtual package that satisfies $provides as a dependency
incompatible=('debian:stretch' 'debian:sid' '*:jammy' '*:20.04') # List of incompatible distros/versions
compatible=('debian:stretch' 'debian:sid' '*:jammy' '*:20.04') # Inverse of $incompatible
license=('LGPL-2.1-or-later') # Array of licenses

prepare() {
  cd "${pkgname}-${pkgver}"
  ./autogen.sh
  ./configure
}

build() {
  cd "${pkgname}-${pkgver}"
  make -j"${NCPU}" # Use this wherever you'd usually use $(nproc)
}

check() {
  cd "${pkgname}-${pkgver}"
  make checks
}

package() {
  cd "${pkgname}-${pkgver}"
  # It is recommended for paths to be condensed with
  # variables and to be wrapped by double quotes
  make install DESTDIR="${pkgdir}"

  # If the package comes already compiled, use 'install'
  install -Dm755 "${pkgname}" -t "${pkgdir}/usr/bin"
}

pre_install() {
  echo "Do pre-unpacking stuff here"
}

post_upgrade() {
  # run if a previous version of this package exists
  echo "Do post-upgrade stuff here"
}

post_remove() {
  # remove directories that are not removed during removal
  rm -rf somedir
}
```

### Built-in Variables

| Variable Name   | Purpose                                                            | Value                                                                 | Notes                                                                                     |
| --------------- | ------------------------------------------------------------------ | --------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `pkgdir`        | Staging area for pacscripts                                        | `/usr/src/pacstall/${pkgname}`                                        |                                                                                           |
| `srcdir`        | Download area for pacscripts and starting area for functions       | `/tmp/pacstall/${pkgname}~${pkgver}`                                  |                                                                                           |
| `_archive`      | Directory of first source key                                      | `${srcdir}/location`, where `location` is directory of `${source[0]}` extracted | Deprecated for new scripts, unless defined explicitly in the pacscript.        |
| `homedir`       | The home directory of the running user regardless of who calls it. | `/home/$USER/`                                                        |                                                                                           |
| `git_pkgver`    | Commit hash of first source key                                    | e.g. `1a2b3c4d` | Only works if `$pkgname` ends in `-git`        |
| `CARCH`         | Current architecture running                                       | `$ dpkg --print-architecture`                                         |                                                                                           |
| `NCPU`          | User overridable core count                                        | `$ nproc` or set by `${PACSTALL_BUILD_CORES}`                         |                                                                                           |
| `DISTRO`        | Value of the current distro and codename                           | `$base:$codename`, such as `ubuntu:jammy` or `debian:bookworm`        | Should only be used inside of packaging functions. Use distro enhanced variables instead. |
| `PACSTALL_USER` | User who invokes pacstall                                          | `$ logname 2> /dev/null \|\| echo "${SUDO_USER:-${USER:-$(whoami)}}`  |                                                                                           |

---

### Variables: Package Info

#### `pkgname`

This is what Pacstall records as the name of the built package. Use the following naming schema:

- Keep it lowercase
- Pacscripts that install from a `deb` file should be called `pkgname-deb`
- Pacscripts that install from a git repository should be called `pkgname-git`
- Pacscripts that install an appimage should be called `pkgname-app`
- Pacscripts that install the binary of the package should be called `pkgname-bin`
- If a Pacscript does not fall under any of the categories above, use `pkgname`

> [!IMPORTANT]  
> The package suffix (`-deb`, `-git`, etc) must match the filename of the pacscript. If `pkgname="foo-deb"`, the file must be named `foo-deb.pacscript`. If there is no suffix, the file should be named `foo.pacscript`.

#### `repology`

This is what [Pacup](https://github.com/pacstall/pacup) uses to get the latest version of your packaged program for updating the pacscript.
Read [this](https://github.com/pacstall/pacup/wiki/Wiki) to know how to add it to your repository.

If the `repology` variable isn't present in the pacscript, Pacup will refuse to update it.

#### `arch`

This array is used to define what architectures your pacscripts will work on. If your package works on any architecture, leave it out completely, or if you really want to, put `arch=('any')`. The variable `$CARCH` is also available to you, and is linked to the current running architecture. You can get the value that this would be on your system by running `dpkg --print-architecture`. Pacstall supports all architectures that have an [official Debian port](https://www.debian.org/ports/). These are currently:

- `amd64`
- `arm64`
- `armel`
- `armhf`
- `i386`
- `mips64el`
- `ppc64el`
- `riscv64`
- `s390x`

#### `pkgver`

This is the version number. It should ideally (but not required) be using [semver](https://semver.org). As long as the version number can be handled by `dpkg --validate-version`, it is valid.

#### `pkgrel`

This is used when you wish to trigger an update on users computers but [pkgver](#pkgver) has not been updated. This could be used if you fix a dependency in a pacscript, or perhaps you forgot to add a line to the building process. It is implicitly set to `1` if not included, and should not be included by default. Every time [pkgver](#pkgver) is updated, `pkgrel` should be removed.

#### `epoch`

This variable is used to forcibly upgrade a package in any circumstance. In most cases, a `pkgrel` bump will work just fine, but certain circumstances may require an upgrade that breaks [normal comparison logic](https://wiki.archlinux.org/title/PKGBUILD#epoch). It is assumed to be 0 [by default](https://www.debian.org/doc/debian-policy/ch-controlfields.html#version), and if used, should be a small integer.

> [!CAUTION]  
> Use this _sparingly_, as any package using `epoch` cannot remove the `epoch` on the next `pkgver` update.

#### `url`

This variable is used to show the homepage/website of the package (if any).

#### `incompatible`

This array is a list of distros/versions that cannot be used to build this package, for example due to outdated dependencies. Elements follow a schema of `$distro:$version`, where either `$distro` or `$version` can be a glob character ('\*'), but not both. `$version` can be a distro name (`jammy`, `noble`, `sid`, etc) or a version number (`22.04`, `16.04`, etc).

#### `compatible`

This is the opposite of [incompatible](#incompatible). `compatible` will only build on distros/versions found inside.

#### `pkgdesc`

This is a variable that sets the description of the package. Try to keep it as close as possible to upstream. This variable can be multi-lined for extended descriptions. Do not end the short description (first line) with a period. For example:

```bash
pkgdesc="Provide limited super user privileges to specific users
Sudo is a program designed to allow a sysadmin to give limited root
privileges to users and log root activity. The basic philosophy is to give
as few privileges as possible but still allow people to get their work done."
```

#### `license`

An array of licenses that this package is licensed under. Valid licenses are listed in [https://spdx.org/licenses/](https://spdx.org/licenses/). Custom licenses can be included with the prefix `custom:`.

#### `maintainer`

An array of keys that contain the name and contact email of the package maintainer(s). The primary maintainer of the package should be listed first, and others after them. Subsequent maintainers will be marked as "Uploaders" in the final package. The keys take the form like this:

```bash
"my name <email here>"
```

---

### Variables: Package Sources

#### `source`

This is an array with URLs as elements. These will be downloaded by pacstall before the [prepare](#prepare) function. `source` can be created many different ways, and is incredibly powerful in functionality.

Inside a `source` array, you have the following schema:

- Elements can be optionally prefixed with `dest::` which will instruct pacstall to download (or copy) that archive to the name `dest`.
    - Note that `dest` is **not** where the final *extracted* output of a download would be, but where the download is *going to*.
- Git sources must have their URL prefixed with `git+` if the URL does not end with `.git`.
- Git sources may end in `#branch=`, `#tag=`, or `#commit=`, followed by their respective contents.
    - If this is not provided, then it is assumed to clone from `HEAD` of the repository. This is often the `master` or `main` branch.
- To use sources relative in location to the pacscript, there are two main options:
    - Use `file://` for installing local archives relative to the pacscript. Generally will look like `file://${PWD}/example.zip` or `file:///home/pacstall/example.zip`.
    - For installing files relative to the pacscript from the `pacstall-programs` repository, list the file plainly, like `"example.desktop"`. The file should be stored in the same folder as the pacscript, in `packages/${pkgname}/`. This is useful for avoiding large echos in pacscripts, but should only be used for standard text files, or potentially small images for icons. Larger archives should be stored externally.
- Deb sources can only be provided one entry. More complex array options are described below.

An example with every option added (not functional) would look like:

```bash
custom-location.zip::git+file://example.com/archive.tar.xz?h=file#branch=master
```

Extraction method is calculated from the initial url basename and not `dest`, so an example like above would still extract with the correct method. The following extensions can be extracted by default:
- `*.zip`
- `*.tar.gz`/`*.tgz`
- `*.tar.bz2`/`*.tbz2`
- `*.tar.xz`/`*.txz`
- `*.tar.zst`/`*.tzst`
- `*.gz`
- `*.bz2`
- `*.xz`
- `*.lz`
- `*.lzma`
- `*.zst`
- `*.7z`
- `*.rar`
- `*.lz4`
- `*.tar`

If using an archive that contains a `*.tar.*` extension that is not covered by any of the above listed, pacstall will attempt to extract it with the regular `*.tar` method. If pacstall does not recognize the extension, it will not try to extract it. If you do not want to extract a certain source, see [noextract](#noextract).

You may define architecture specific sources like `source_$arch`, and you can define distro sources like `source_$DISTRO`, where `$DISTRO` can be either `ubuntu` or `debian`, or a codename of a release, such as `jammy` or `bookworm`. If you want to combine both a distro and architecture, you may do `source_${DISTRO}_${arch}`. A CI maintained file in [pacstall/pacstall-programs](https://github.com/pacstall/pacstall-programs/blob/master/distrolist) will provide an up-to-date list of the supported releases.

Enhanced arrays can also be used in conjunction with the existing normal arrays, as a way to append. They append in order of increasing specificity:

| order          | array                        |
|----------------|------------------------------|
| Least specific | `source`                     |
|                | `source_$arch`               |
|                | `source_$distrobase`         |
|                | `source_$distrorel`          |
|                | `source_${distrobase}_$arch` |
| Most specific  | `source_${distrorel}_$arch`  |
  > [!IMPORTANT]  
  > `-deb` packages can only use one source entry. Use the enhanced arrays to provide for multiple targets.

#### `*sums`

These sets of arrays are used in relation to [source](#source) and are used to verify the integrity of the downloaded package. The following hashing programs can be used for the name of the sums array:

1. `sha256sums`
2. `sha512sums`
3. `sha384sums`
4. `sha224sums`
5. `sha1sums`
6. `md5sums`
7. `b2sums`

Along with these sums arrays, the same `$arch` and `$DISTRO` rules from [source](#source) apply.

If you do not wish to check the hash of a certain file, you may put `SKIP` as the element corresponding to the location of the file in `source`.

#### `nosubmodules`

Use this array to prevent pacstall from cloning submodules for any source array with `dest` where `dest` is included in this array. For example:

```bash
source=(
  "rpk::https://github.com/rhino-linux/rhino-pkg.git"
  "https://github.com/tamton-aquib/stuff.nvim.git"
)
nosubmodules=("rpk")
```

#### `noextract`

Use this array like you would with [nosubmodules](#nosubmodules) except this is for when you do not want a source to be extracted.

#### `backup`

In dpkg, files in `/etc` are set as "configuration files", meaning that by default they will not be removed when one runs `apt remove pkg`, but will with `apt purge pkg`. This array should be filled with file paths (without the leading slash), and every file in it will be set as a configuration file. Do not include any files that will be unpacked in `/etc`, as that is already handled by dpkg. There is one special exception you may add to a key, and that is a leading `r:`, which instructs dpkg to **delete** that file on the next upgrade. If you include `r:` in a key, that file _cannot_ appear in the binary package.

---

### Variables: Package Dependencies

#### `depends`

This is an array used to declare runtime dependencies of a package. As with [source](#source), this array can be enhanced by `$arch` and/or `$DISTRO`. Along with that, you can _also_ add version constraints, which take the following schema:

1. Any dependency can optionally have the following format:
   1. `pkg>=version`
   2. `pkg<=version`
   3. `pkg>version`
   4. `pkg<version`
   5. `pkg=version`
2. Dependencies can be alternative, so that if the first package cannot be found or it's dependency constraints cannot be satisfied, will attempt to find the alternative package:
		- `pkg | pkg2`
   These constraints apply to all dependency arrays, with the exception of [pacdeps](#pacdeps).

#### `makedepends`

This is an array used to declare build-time dependencies. Everything from [depends](#depends) apply here.

#### `checkdepends`

This is an array used to declare dependencies only needed for testing in the [check](#check) function. Everything from [depends](#depends) apply here.

#### `optdepends`

This is an array used to declare optional dependencies. Everything from [depends](#depends) apply here, with one addition, that being the requirement of a description, which takes the form of `pkg: description here`. Remember that `pkg` in this case can be any version constraint, including an alternative, so this is valid:

```bash
"libidk:i386<5.2.3 | libidk:i386>1.2.5: provides libidk support"
```

#### `pacdeps`

This is an array that is used to declare dependencies on other pacstall packages. Functionally, they will be installed like [makedepends](#makedepends) (before building) and will be logged like [depends](#depends) (required). Unlike the other `*depends` arrays, these **cannot** use version constraints, but may still be enhanced by `$arch` and/or `$DISTRO`.

---

### Variables: Package Relations

#### `breaks`

This is an array that declares packages that cannot be installed alongside this package. Any package declared in `breaks` can be unpacked alongside this package, but both cannot exist. Essentially, this is what you should use to declare incompatibilities between packages that do _not_ have file path conflicts. 

This array can be enhanced by `$arch` and/or `$DISTRO`.

#### `conflicts`

This is an array similar to [breaks](#breaks), except it declares that packages _cannot_ be unpacked at the same time, likely due to having files in the same locations.

This array can be enhanced by `$arch` and/or `$DISTRO`.

#### `replaces`

This is an array that declares packages to be replaced. This functionality is available only in conjunction with [conflicts](#conflicts), and will automatically append to the `conflicts` array if `replaces` is used.

This array can be enhanced by `$arch` and/or `$DISTRO`.

#### `provides`

A list of packages that this package can satisfy as a dependency. For instance, the package `foobar-plus` could satisfy `foobar`, so you would have this:

```bash
provides=("foobar")
```

This array can be enhanced by `$arch` and/or `$DISTRO`.

#### `gives`

This variable is used generally in conjunction with [pkgname](#pkgname), in which `gives` will override the name that the package will take. General examples look like:

```bash
pkgname="foo-git"
gives="foo"
```

In order to distinguish the pacstall name and the installed package name.

This variable can be enhanced by `$arch` and/or `$DISTRO`. *However*, unlike the arrays, entries do not append, but instead override. They override in order of increasing specificity:

| order          | variable                    |
|----------------|-----------------------------|
| Least specific | `gives`                     |
|                | `gives_$arch`               |
|                | `gives_$distrobase`         |
|                | `gives_$distrorel`          |
|                | `gives_${distrobase}_$arch` |
| Most specific  | `gives_${distrorel}_$arch`  |

#### `priority`

Sets the [priority](https://www.debian.org/doc/debian-policy/ch-archive.html#s-priorities) of a package. It can have the following values if included:

1. `essential`
2. `required`
3. `important`
4. `standard`
5. `optional`

> [!CAUTION]
> Do not include `priority` unless you know what you're attempting to do.

#### `mask`

An array containing `apt` or `pacstall` package names. Once this package is installed, anything inside `mask` will be prevented from showing up in `apt` and `pacstall` search results, or anything relating to `dpkg`. Once the package is removed, the effect reverses and `mask` contents will be visible again.

> [!CAUTION]
> Do not use `mask` unless you know what you're doing.

---

### Functions: Packaging Scripts

#### `prepare`

This function is run to prepare a package for building. The starting location will always be `${srcdir}`.

#### `build`

This function is run to compile/build a package. Use multicore building whenever possible. You get get the amount of cores with the variable `${NCPU}`. The starting location will always be `${srcdir}`.

#### `check`

This function is run to run sanity checks on packages, typically coming from the projects testing suite. The starting location will always be `${srcdir}`.

#### `package`

This function is used to install the package to its staging area. The most important part of this function is to install to `${pkgdir}`. Check your build system for how to install to a certain root directory. The starting location will always be `${srcdir}`.

---

### Functions: Maintainer Scripts

#### `pre_remove`

This function is run before the a package is removed. It is the [Debian `prerm` script](https://www.debian.org/doc/debian-policy/ch-maintainerscripts.html).

#### `pre_install`

This function is run before the deb unpacks onto the system. It is the Debian `preinst` script.

#### `pre_upgrade`

This function works just like `pre_install`, but runs instead if the package is already on the system. If `pre_install` is provided but not `pre_upgrade`, then `pre_install` runs as `pre_upgrade`. If only `pre_upgrade` is provided, then it will not run on initial install, but will on every upgrade after.

#### `post_remove`

This function is run after the package is removed. It is the Debian `postrm` script.

#### `post_install`

This function is run after the package is installed. It is the Debian `postinst` script.

#### `post_upgrade`

This function is run after a package upgrade. The same rules from `pre_upgrade` and `pre_install` apply for `post_upgrade` and `post_install`.

---

### Pacscript Name and Formatting

You need to save your script file as `${pkgname}.pacscript`. To add a package to `pacstall-programs`, fork the repository, and create a directory `packages/${pkgname}`; then, add `${pkgname}.pacscript` inside it. You also must edit the file at the head of the repository called [packagelist](https://github.com/pacstall/pacstall-programs/blob/master/packagelist), and add your new `${pkgname}` to the list. Finally, create a pull request.

Example of script placement:

```tree
.
├── packagelist
└── packages
    └── foo-bin
        └── foo-bin.pacscript
```

### Remember to wrap everything in brackets and quotes

You can test your package by cd'ing into the directory containing `${pkgname}.pacscript` and running `pacstall -I ${pkgname}.pacscript`. If it works, good! If not, Pacstall should tell you what went wrong.

### Other

A few internal functions *may* be used, but are advised against unless absolutely necessary:

- The function [ask](https://github.com/pacstall/pacstall-programs/blob/35a956766dba8f325b24f801d80ac9733efcba70/packages/librewolf-app/librewolf-app.pacscript#L42-L44) will get user input for Y or N.

- The function [fancy_message](https://github.com/pacstall/pacstall-programs/blob/a7b865490e052e19a34865c07fa3c80c409065fd/packages/android-studio/android-studio.pacscript#L39) will print text inline with pacstall's formatted output.

- The functions `parse_source_entry` and `calc_git_pkgver`, in conjunction with each other, will calculate a commit hash from a source, and return it to `comp_git_pkgver`. Example:

```bash
parse_source_entry "${source[4]}"
calc_git_pkgver && echo "${comp_git_pkgver}"
```

If you _must_ modify the user's home directory in `post_install`, `post_upgrade`, or `post_remove`, use the `$homedir` variable provided by pacstall as a substitute for `$HOME` or `~`.

You must not use features that are not in the master branch (latest release of Pacstall).

Pacscripts should ideally be feature complete with their respective PKGBUILDs if available.

Look at other [Pacscripts](https://github.com/pacstall/pacstall-programs/tree/master/packages) for reference.

Lastly, do not ask the user for any input unless **absolutely** necessary, because we will not accept scripts otherwise. Use external variables to detect what you need to know before asking the user.

As for styling, please use 2 spaces as a tab. You should format all scripts with `shfmt -bn -ci -sr -s -i 2 -w $pkgname.pacscript`.

##### [ [Go to next section](https://github.com/pacstall/pacstall/wiki/Submitting-a-Pacscript) ]