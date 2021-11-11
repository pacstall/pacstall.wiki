```md
% Pacstall(8) v1.6.1 Cerise | General Commands Manual

NAME
====

Pacstall - The AUR for Ubuntu

SYNOPSIS
========

`pacstall [-h] [-P] [FLAG] OPTION`

DESCRIPTION
===========

Pacstall will attempt to become the AUR Ubuntu wishes it had. It takes the AUR and puts a spin on it, making it easier to install programs without scouring github repos and the likes

OPTIONS
=======

`-h, --help`

: Show the help message and exit

: Installs a package from repository

`-R, --remove`

: Removes package from system

`-S, --search`

: Searches for package from repository. Other repositories can be added using the **-A** flag

`-A, --add-repo`

: Add a repository to Pacstall

`-U, --update`

: Update pacstall. This does not update your packages

`-Up, --upgrade`

: Installs available upgrades of all packages currently installed

`-L, --list`

: Lists installed packages

`-V, --version`

: Lists Pacstall version. Supply a package name to display it's version

`-D, --download`

: Download pacscript to current directory

`-Qi, --query-info`

: Display metadata of an intalled package

`-T, --tree`

: Display a directory tree of an installed package

`-P, --disable-prompts`

: Add this flag alongside other commands do to disable prompts and accept all defaults

EXAMPLES
========

To install a package without user input, run
  **pacstall -PI alacritty**

To install a package from a target repo, run
  **pacstall -I "package@user/reponame"** or **pacstall -I "package/repourl"** for other git-like repos

To add another repo, run
  **pacstall -A https://github.com/user/repo** or another git repo, or a non-git repo as long as the file structure follows Pacstall's standards

To update to a custom branch, run
  **pacstall -U user branch**

The branch argument is optional and will default to master. If you update to a custom branch, Pacstall will log those arguments, so when you update with no arguments, it will stay tracking your custom settings

BUGS
====
If you find any bugs, please submit a bug request at <https://github.com/pacstall/pacstall/issues>

AUTHORS
=======
The Pacstall team (pacstall@me.me)
```

Run
```bash
pandoc --standalone --to man pacstall.md -o pacstall.8 && gzip pacstall.8
```
to create the man page and then gzip it