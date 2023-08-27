### Updating your package
Use an automated tool like [Pacup](https://github.com/pacstall/pacup).

OR

Make sure you are on the latest commit (fetch upstream) and change the `pkgver`, `url`, and `hash` (if used). Then make a PR and use the label `update pkg`.

#### Other

You **must** use Git (not GitHub) to manage your branch. This is due to the pre-commit hooks required when creating Pacscripts.

We have another page [here](https://github.com/pacstall/pacstall/wiki/Different-package-build-systems) about best practices for certain build tools and [here](https://github.com/pacstall/pacstall/wiki/Common-Pacscript-practices) for standard Pacscript practices.

If you join our discord, you can get the shiny <kbd>Pacscript Maintainer</kbd> role 🤩.