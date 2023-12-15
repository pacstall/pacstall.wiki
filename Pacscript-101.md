## Creating a pacscript
### This is an example of pacscript with every key shown
```bash
name="foo"
repology=("project: bar")
arch=('any' 'amd64' 'arm64')
pkgver="1.0"
pkgrel="3"
epoch="1"
homepage='https://foo.com/bar'
url="https://github.com/Elsie19/foo/archive/refs/tags/${pkgver}.zip"
makedepends=("vim" "gcc")
depends=("neofetch" "plasma")
breaks=("libfoo-git" "libfoo-bin" "libfoo-app")
replace=("alacritty")
gives="libfoo"
pkgdesc="Ultimate program capable of foo and bar!
Long description for foo."
hash="2c26b46b68ffc68ff99b453c1d30413413422d706483bfa0f98a5e886266e7ae"
backup=('usr/share/pacstall/repo/pacstallrepo')
priority='essential'
optdepends=("bar: not foo"
            "alacritty: a blazing fast terminal")
ppa=("graphics-drivers/ppa"
     "webupd8team/y-ppa-manager")
maintainer="Mr. Person <mr.person@protonmail.com>"
pacdeps=("dmenu" "tuner")
mask=('fizzle')
patch=("https://dwm.suckless.org/patches/anybar/dwm-anybar-20200810-bb2e722.diff")
provides=('baz' 'bar')
incompatible=('debian:stretch' 'debian:sid' '*:jammy' '*:20.04')
compatible=('debian:stretch' 'debian:sid' '*:jammy' '*:20.04')
pkgver() {
  # Retrieve the new package version here.
  # Should be used for -git packages and
  # packages that supply the hash of the
  # newer version.
  # Usually `git ls-remote "${url}" master | cut -f1 | cut -c1-8` works
}

prepare() {
  ./autogen.sh
  case "${CARCH}" in
    amd64) ;;
    arm64) ;;
    *) ;;
  esac
  case "${DISTRO}" in
    ubuntu:*) ;;
    debian:sid) ;;
    *) ;;
  esac
}

build() {
  ./configure
  make -j"${NCPU}" # Use this wherever you'd usually use $(nproc)
}

package() {
  # It is recommended for paths to be condensed with
  # variables and to be wrapped by double quotes
  sudo make install DESTDIR="${pkgdir}"

  # If the package comes already compiled, use 'install'
  sudo install -Dm755 "${name}" -t "${pkgdir}/usr/bin"
}

post_install() {
  echo "Do post-install stuff here"
}

post_remove() {
  # remove directories that are not removed during removal
  rm -rf somedir
}

pre_install() {
  echo "Do pre-unpacking stuff here"
}
```
### Built-in variables
```bash
LOGDIR="/var/log/pacstall/metadata" # Package log file directory
SRCDIR="/tmp/pacstall" # Package installation temporary directory, automatically cleared at the end of install
STGDIR="/usr/share/pacstall" # Pacstall scripts directory
STOWDIR="/usr/src/pacstall" # General staging directory.
pkgdir="/usr/src/pacstall/$name" # Staging area for your Pacscript.
```

#### `name`

It is what Pacstall records and is the most important. The contents of `name`, (`pkgname` is the auxiliary name) will be in `/usr/src/pacstall/$name` (where Pacstall stages files to be turned into a Deb later) and `/var/lib/pacstall/metadata/$name` (a file which holds metadata like version number, date installed, description, etc). Use the following naming schema for `$name`:
- Keep it lowercase
- Pacscripts that install from a `deb` file should be called `pkgname-deb`
- Pacscripts that install from a git repository should be called `pkgname-git`
- Pacscripts that install an appimage should be called `pkgname-app`
- Pacscripts that install the binary of the package should be called `pkgname-bin`
- If a Pacscript does not fall under any of the categories above, use `pkgname`

##### Important ❗
The package suffix (`-deb`, `-git`, etc) must match the filename. If `name="foo-deb"`, you must name the file `foo-deb.pacscript`.

#### `repology`

This is what [Pacup](https://github.com/pacstall/pacup) uses to get the latest version of your packaged program for updating the pacscript.
Read [this](https://github.com/pacstall/pacup/wiki/Wiki) to know how to add it to your repository.

If the `repology` variable isn't present in the pacscript, Pacup will refuse to update it.

#### `arch`

This array is used to define what architectures your Pacscript will work on. If it will work on any architecture, leave it out, as `arch=('any')` is implicit if left out. The variable `$CARCH` is now available and linked to the current running architecture. You can get your architecture by running `dpkg --print-architecture`.

#### `pkgver`

It's the version number (obviously). It should ideally (but not required) be using [SemVer](https://semver.org). As long as the version number can be incremented, it works. When you change this version to a higher number, it will trigger an upgrade when you run `pacstall -Up`.

#### `pkgrel`

This is a variable when you want to update a pacscript and trigger an update on users computers but without updating `pkgver`. It is implicitly set to `1` if not included.

#### `epoch`

It's a variable used to forcibly upgrade a package. If it is included, the version will end up looking like this: `$epoch:$pkgver`. If you do not need it, leave it out.

#### `homepage`

This is a variable used to show the packages main website (if any).

#### `pkgver()`

It's a function that retrieves the new version of the package for autoupdates. `pkgver()` should only be used for git packages. The hash should be 8 characters long.

#### `url`

It's the url of the package. It can generally end in `.tar.xz`, `tar.gz`, `.zip`,`.deb`, `.app`, or `.git`, or be an executable or a binary, like `.sh` or`.jar`. When using github, use releases or tags (but try in that order). In the same way, executables are only recommended if that's the **only** form of release of the package. Remember that having multiple types of installation methods for a program can help many users, as some may want a quick and easy to install binary, while others might prefer it to be compiled, however that is up to you. If you are given the choice between a `zip` and a `tar.gz` for example, always choose the smaller download size.

#### `pkgdesc`

It's a description of the package. Try to keep the description as close to the original as possible (e.g neofetch’s is `Command-line system information tool`.). Do not mention the name of the program in the description, along with any features the program provides. This variable can be multi-lined for extended descriptions. Do not end with a period.

#### `maintainer`

It's where you put yourself in the format shown above: `gh_username <email@example.com>`. This makes it easy for people to contact maintainers about issues.

#### `makedepends`

They are the packages needed to compile the package. They must be Ubuntu apt package names.

#### `depends`
`depends` are packages that are required to run, but not to compile. If a github page just says ‘here are the dependencies’, try to sort them first, but if not, put them in `depends`.

#### `pacdeps`

It's an array of pacscripts dependencies. Should be used when the Pacscript needs a package that is not present in the `apt`repositories (see [linux-kernel](https://github.com/pacstall/pacstall-programs/blob/c16add069146f1431881d61b356318d4737f342f/packages/linux-kernel/linux-kernel.pacscript#L4)). The keys in the `pacdeps` array must be valid package names in the the [main repository](https://github.com/pacstall/pacstall-programs).

#### `mask`

Mask is a very powerful array that should be used with *extreme* discretion. It takes in pacstall package names, and when the package is installed, it will prevent anything in `mask` from showing up in searches or being able to be installed. Once removed, the effect reverses.

#### `ppa`

It's an array that you can use to install ppa's. It is highly discouraged to use ppa's as they are fundamentaly broken. Consider making a pacscript instead and putting it in `pacdeps`. Only use one if it's absolutely necessary. You should not include `ppa:` in the array as Pacstall does that for you and it's less redundant.

#### `optdepends`

It's where you put optional dependencies. Pacstall will ask the user if they want to install them before the package starts installing. Each key must include a short description of what that package will do.

#### `breaks` 

This is where you put the packages that would break if you install this package. An example would be `foo` and `foo-git`. They both install to the same files, but different sources. It is not needed unless you are making a `-git`, `-bin` or `-deb` package.

#### `replace` 

It's the name of apt packages that this package replaces. The user will be asked to continue before the apt package is removed. Often useful for `-deb` packages. You cannot have the same key in `replace` as you have in `breaks`, so you can't have, let's say:
```bash
replace=("foo")
breaks=("foo" "foo-git" "foo-bin" "foo-app" "foo-deb")
```
You can still have something like:
```bash
replace=("foo")
breaks=("foo-git" "foo-bin" "foo-app" "foo-deb")
```

#### `gives` 

The name of the apt dependency which this package provides for. Often used in tandem with `replace`. Generally this is what `name` is, minus the suffix. For instance if `name="foo-bin"`, `gives` would be `gives="foo"`.

#### `backup`

An array that takes in file paths without a starting `/`. Those files will now follow [this](https://www.man7.org/linux/man-pages/man5/deb-conffiles.5.html) behavior. You can prefix a path with `r:` to remove a config file before the package installs. Paths with `r:` must not be in the deb file.

#### `priority`

This variable should be used *only* when you know exactly what you're doing. This will tell `apt` that once installed, it cannot be removed.

#### `hash`

It's the output of running `sha256sum 1.0.zip` (from the example above). You just need the checksum and not the number + file name.

#### `patch`

It's an array that contains urls to patches you may need. Pacstall will download patches to `PACSTALL_patchesdir` in the root of your source (eg if you have the directory `kvantum/build`, Pacstall will make a directory like this: `kvantum/PACSTALL_patchesdir`). You can run the patches in the `prepare` function. Pacstall does not automatically patch files.

#### `provides`
This is an array that will make the Deb provide multiple packages. For instance the package [Elvis](https://en.wikipedia.org/wiki/Elvis_(text_editor)), which is an enhanced Vi, provides `vi`, which means that if some other package depends on `vi` and Elvis is installed, that packages dependency on `vi` will be satisfied.

#### `incompatible`

This array is used to prevent certain distros and versions from being able to run your script. This could be used for a variety of reasons, but the most common are missing or outdated dependencies on those distros (maybe make a Pacscript for those!). You may specify a glob (`*`) for a catch all selection, or the full name. Lowercase distro names go on the lefthand side of the colon, while codenames and version numbers go on the righthand side. Identifiers such as `stable`, `lts`, and `testing` do not work, however an exception was made to allow `sid` as an identifier. Using a glob for both sides (`*:*`) is invalid. The variable `${DISTRO}` is available which takes the form: `${distro_name}:${version_name}`.

#### `compatible`

This array functions inversely to `incompatible`. It will restrict *every* system except for the ones listed in the array. You cannot have both `compatible` and `incompatible` at the same time.

#### `prepare`

The `prepare` function is what you run to prepare a package. You don’t need to cd into the package source directory because Pacstall will do that already. If nothing needs to be prepared, remove the function.

#### `build`

The `build` function is what compiles the package. Use multicore as much as possible. To get the number of cores in a system, run `nproc`. You can use that in combination with `-j"${NCPU}"` to compile on multicore (`make -j"${NCPU}"`). If the package does not need to be compiled, remove the function. `${NCPU}` will be set to `nproc` unless the user sets `PACSTALL_BUILD_CORES` to something else.

#### `package`

The `package` function is what installs the package. The most important thing is to install to `${pkgdir}`. An example with make would be `sudo make install DESTDIR="${pkgdir}"`. If a package does not have an automated method to install such as `make`, you should instead use the `install` command. An example to install a binary could look like this:
```bash
sudo install -Dm755 path/to/binary -t "${pkgdir}/usr/bin"
```

#### `post_install` 

It's a series of commands that should be run after pkg is installed. If you don't need it, leave it out.

#### `post_remove`

It's a series of commands that should be run after pkg is uninstalled. The contents will be sourced when you trigger a `-R pkg` flag. This is NOT a script uninstalls the package, just what should be run to clean up possible leftovers of the package. [Here's an example](https://github.com/pacstall/pacstall-programs/blob/master/packages/tuner/tuner.pacscript) of how that would be done.

#### `pre_install`
This function will be run before the Deb unpacks, **not** right after Pacstall sources the Pacscript.

### Pacscript name

You need to save your script file as `$name.pacscript`. To add a package to `pacstall-programs`, fork it and create a directory in packages named whatever `name` is and add the `$name.pacscript` inside it. Then Create a pull request.

Example of script placement:
```tree
.
├── packagelist
└── packages
    └── foo
        └── foo.pacscript
```

### Remember to wrap everything in double quotes

You can test it by cd'ing into the directory holding `$name.pacscript` and running `pacstall -I $name.pacscript`. If it works, good! If not, Pacstall should tell you what went wrong.

### Other

You can use the function [ask](https://github.com/pacstall/pacstall-programs/blob/35a956766dba8f325b24f801d80ac9733efcba70/packages/librewolf-app/librewolf-app.pacscript#L42-L44) to get user input.

Try not to use the `fancy_message` function.

If you *must* modify the user's home directory in `postinst` or `removescript`, use the `$homedir` variable as a substitute for `$HOME` or `~`.

You must not use features that are not in the master branch (latest release of Pacstall).

Pacscripts should ideally be feature complete with their respective PKGBUILDs if available.

Look at other [Pacscripts](https://github.com/pacstall/pacstall-programs/tree/master/packages) for reference.

If you need (for some reason) to download files that aren't part of the package (if it didn't ship a `.desktop`, for example), we suggest putting files in the directory containing `$name.pacscript`, and using `wget -q <file>` so there is no output. If you need to upload an image, please upload that image to a personal GitHub repo.

Lastly, do not ask the user for any input unless **absolutely** necessary, because we will not accept scripts otherwise. Use external variables to detect what you need to know before asking the user.

As for styling, please use 2 spaces as a tab. You should format all scripts with `shfmt -bn -ci -sr -s -i 2 -w $name.pacscript`.

##### [ [Go to next section](https://github.com/pacstall/pacstall/wiki/Submitting-a-Pacscript) ]