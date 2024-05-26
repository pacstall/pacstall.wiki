## Styling

### Pacscript Name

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

### [ [Next Section: Submitting a Pacscript](https://github.com/pacstall/pacstall/wiki/Submitting-a-Pacscript) ]