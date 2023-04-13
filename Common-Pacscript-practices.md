## Handling symlinks
Symlinks cannot be installed during `{prepare,build,install}`. If we did that, it would leave an error like this:
![Example of broken symlink](https://user-images.githubusercontent.com/58742515/221713977-f5bb1662-a6ca-4d47-b5d8-455549fbfcda.png)

How we handle it is to create symlinks in `postinst` and remove them in `removescript`, like so:
```bash
postinst() {
  sudo ln -sf "/opt/mypackage/mypackage" "/usr/bin/mypackage"
}

removescript() {
  sudo rm -f "/usr/bin/mypackage"
}
```

## Handling `$CARCH`
Handling `CARCH` should be done with a case statement:
```bash
case "${CARCH}" in
    amd64)
        url="..."
        hash="..."
        arch=("amd64")
        ;;
    arm64)
        url="..."
        hash="..."
        arch=("arm64")
        ;;
    *)
        return 1 ;;
esac
```