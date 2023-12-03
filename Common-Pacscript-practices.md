## Choosing a package type
We recommend the following order of packages:

* No-suffix (targets tagged releases, builds from source)
* `-bin/-app` (targets a precompiled binary)
* `-deb` (targets a tagged releases built deb file)
* `-git` (targets a branch)

## Handling symlinks
Symlinks cannot be installed during `{prepare,build,package}`. If we had a pacscript that looked like this:
```bash
package() {
  sudo ln -s "${pkgdir}/usr/bin/neofetch" "/usr/bin/brokenlink"
}
```

```bash
$ file /usr/bin/brokenlink
/usr/bin/brokenlink: broken symbolic link to /usr/src/pacstall/neofetch/usr/bin/neofetch
```

The reason this happens is because `${pkgdir}` is a staging area that will eventually be removed after the deb is created. You can think of `${pkgdir}` as a temporary `/` for package files.

How we handle it is to create symlinks in `post_install` and remove them in `post_remove`, like so:
```bash
post_install() {
  sudo ln -sf "/opt/mypackage/mypackage" "/usr/bin/mypackage"
}

post_remove() {
  sudo rm -f "/usr/bin/mypackage"
}
```

## Handling `$CARCH`
Handling `CARCH` should be done with a case statement:
```bash
arch=('amd64' 'arm64')
case "${CARCH}" in
  amd64)
    url="..."
    hash="..."
    ;;
  arm64)
    url="..."
    hash="..."
    ;;
  *)
    return 1
    ;;
esac
```

## Handling user files
Rarely will you ever need or want to touch the users home directory, and we encourage you to not touch it, however if you *need* to (and only as a last ditch attempt), you can handle files (such as configs, but never application data) like so:
```bash
package() {
  sudo cp -r .config/* /etc/skel/.config/
}

post_install() {
  # Note the absence of sudo
  # Use ${homedir} instead of trying to get the users home directory
  # by trying `/home/$USER` or things in that nature
  cp -r "/etc/skel/.config/foobar" "${homedir}/.config"
}
```
If a package will create a configuration file in the home directory on first run, do not manually create one in the pacscript.