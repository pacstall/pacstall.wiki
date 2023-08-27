### Updating the packagelist

Before submitting a PR please update the `packagelist` inside the root of this repository. Add your package name in alphabetic order into the file. A useful command to automate this is:
```bash
ls -1 packages > packagelist
```

## Opening a PR

Before you do anything, please make sure you have all the [proper tooling](https://github.com/pacstall/pacstall-programs#how-to-setup-the-environment-for-pacscript-development), and you have read our [contributing guidelines](https://github.com/pacstall/pacstall-programs/blob/master/CONTRIBUTING.md).

### How to create a valid PR
When you complete your script, fork this repo and add your script to `packages/$name/$name.pacscript`.

Open a PR here and make the title: "add: \`$name\`", without the double quotes, and with the label `Package Add`. When updating a package, use the following commit: “upd($name): \`old-version\` -> \`new-version\`”, without the double quotes.

We use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) to bring uniformity to our commit messages, so please use this as well. Please do one PR per package to make sure the auto checker can test if the pacscript works. Use this template for your PR's body:
```markdown
## Progress 

- [x] Edit packagelist
- [x] Add initial pacscript
- [ ] Contact devs
- [ ] Add maintainer to pacscript
```
Then, if a reviewer tells you to contact the developer of the pacscript you have made, make an issue on whatever platform the developer uses, such as GitHub, or GitLab, etc. Use this template when making the issue:
```markdown
[Pacstall](https://github.com/pacstall/pacstall) is a community-driven AUR-like package manager for Ubuntu. We have an ongoing pull request to add [$name](https://github.com/pacstall/pacstall-programs/pull/$prnumber) to our repository.

We have a few questions for you:
* Would you like to maintain the pacscript (similar to a PKGBUILD) yourself? We can maintain it for you if you decide not to.
* Could you include a section in your documentation showing Pacstall as a valid method of installation for $name for Debian/Ubuntu users? We could make a pull request for that if you want.
```

#### Common PR etiquette

Please **do not** click the *Update branch* button every time your branch is out of date. This will cause unnecessary spam to our Discord, will waste the CIs time, and clutter the squash commit.

Please test your package locally on as many systems as you reasonably can before creating a PR. We are **not** your package testers, nor should you expect us to be. We may help you along the way, but do not ask us to test. That is your job.

##### [ [Go to previous section](https://github.com/pacstall/pacstall/wiki/Pacscript-101) | [Go to next section](https://github.com/pacstall/pacstall/wiki/Maintaining-a-package) ]