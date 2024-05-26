### Updating your package
Use an automated tool like [Pacup](https://github.com/pacstall/pacup).

OR

Make sure you are on the latest commit (fetch upstream) and change the `pkgver`, `source`, and `*sums` (if used).


Either way, then make a PR and use the label:
```
upd(pkgname): `oldver` -> `newver`
```

#### Other

You **must** use Git (not GitHub) to manage your branch. This is due to the pre-commit hooks required when creating Pacscripts.

We have another page [here](https://github.com/pacstall/pacstall/wiki/Different-package-build-systems) about best practices for certain build tools and [here](https://github.com/pacstall/pacstall/wiki/Common-Pacscript-practices) for standard Pacscript practices.

If you join our discord, you can get the shiny <kbd>Pacscript Maintainer</kbd> role 🤩.

### Testing packages
Our CI is pretty good at replicating a real environment, but it has some issues, such as:

- Alphabetical script order breaks packages with higher alphabetized pacdeps than their parent packages
- Uninstall issue, also due to alphabetization
- systemd in numerous regards, but especially with networking
- Unprivileged user running (essentially root user privileges without being root)

Some of these we can and are fixing, but some cannot be avoided. For this situation, we have the function `pacstall -Qa`. It allows you to easily install package(s) from any open PR. If you know a certain package you are updating will have any issues in the CI, use `pacstall -Qa` and upload the terminal output in your PR description.