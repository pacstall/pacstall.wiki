```md
---
title: Pacstall
section: 8
header: General Commands Manual
footer: Pacstall 5.3.1 Skobeloff
date: July 7, 2024
---

# NAME
Pacstall - The AUR for Ubuntu

# SYNOPSIS
**pacstall -V**

**pacstall** [**-P -K -B -Q -Nc -Ns**] **-I** *package* ...

**pacstall -S** *term*

**pacstall** [**-P**] **-R** *package* ...

**pacstall -D** *package* ...

**pacstall -A** *repository*

**pacstall -Rr** *repository*

**pacstall -U** [*username branch*]

**pacstall -L**

**pacstall** [**-P -K**] **-Up**

**pacstall -Qi** *package* [*key*]

**pacstall -Qa** *package*#*number*(@*metalink*)

**pacstall -T** *package*

# DESCRIPTION
Pacstall is the AUR Ubuntu wishes it had. It takes the AUR and puts a spin on it, making it easier to install programs without scouring github repositories and the likes.

# OPTIONS
**-h**, **\--help**
: Show the help message and exit.

**-I**, **\--install**
: Installs a given package from a repository, or a pacscript. The **-I** flag has the ability to install packages from an arbitrary repository, defaulting to GitHub. If multiple repositories are enabled, **pacstall** will default to **pacstall/pacstall-programs**, but you can still choose to install from another repository. You can also specify a local pacscript by including the '.pacscript' suffix. The following are valid examples of the **-I** flag:

>> $ **pacstall -I neofetch** # Install **neofetch**

>> $ **pacstall -I** "**alacritty**@*user*/*reponame*" # Install **alacritty** from <**https://github.com/user/reponame**>

>> $ **pacstall -I neofetch.pacscript** # Install **neofetch** from local pacscript

>> $ **pacstall -I ${parent}:pkgbase** # Install all pkgnames in the pkgbase named **parent**

>> $ **pacstall -I ${parent}:${child}** # Install only the pkgname **child** from the pkgbase **parent**

>> $ **pacstall -I package.pacscript:${child}** # Install only the pkgname **child** from a local split package

**-R**, **\--remove**
: Removes a given package from system. For example:

>> $ **pacstall -R** *neofetch*

**-S**, **\--search**
: Searches for a given package from all available repositories. A clickable hyperlink to the repositories containing the packages are displayed in VTE terminals. Other repositories can be added using the **-A** flag.

>> $ **pacstall -S** *-git* # search for all git packages

>> $ **pacstall -S** *-bin* # search for all binary packages

**-A**, **\--add-repo**
: Add a given repository to **pacstall**. If a plain GitHub or GitLab link is given without a *branch*, **pacstall** will default to **master**, but you can specify a *branch*. Local repositories are also supported, which can be useful for testing pacscripts without pushing remotely, having a portable repository on a USB stick, custom/private applications, etc. The following commands are valid ways to add a repository:

>> $ **pacstall -A https://github.com**/*user*/*repo*

>> $ **pacstall -A https://github.com**/*user*/*repo*/**tree**/*branch*

>> $ **pacstall -A github:user/repo**

>> $ **pacstall -A github:user/repo#branch**

>> $ **pacstall -A https://gitlab.com**/*user*/*repo*

>> $ **pacstall -A https://gitlab.com**/*user*/*repo*/**-**/**tree**/*branch*

>> $ **pacstall -A https://raw.githubusercontent.com**/*user*/*repo*/*master*

>> $ **pacstall -A https://gitlab.com**/*user*/*repo*/**-**/**raw**/*master*

>> $ **pacstall -A gitlab:user/repo**

>> $ **pacstall -A gitlab:user/repo#branch**

>> $ **pacstall -A file:///home/user/local-repository**

>> $ **pacstall -A /home/user/local-repository**

>> $ **pacstall -A local:/home/user/local-repository**

>> $ **pacstall -A https://myonlinerepository.com/directory_containing_packagelist**

**-Rr**, **\--remove-repo**
: Remove a given repository from **pacstall**. See *-A*, *\--add-repo* for syntax usage, swapping *-A* with *-Rr*.

**-U**, **\--update**
: Updates **pacstall** and needed scripts. Arguments to this flag are as follows: The *first* flag is the *username*, while the *second* flag is the *branch*. The second argument is optional as long as the first argument is given, however both the first and second arguments are optional together. If no argument for the *branch* is given, it will default to **master**.
When updating to a specific repository, the arguments used will be saved so that the next time the **-U** flag is used, if no arguments are given, **pacstall** will update through the same user and branch. If there is a typo in *username* or *branch*, **pacstall** will not update, and your current state will not be touched. You may also replace the *username* and *branch* arguments with a *.*, which will update from a local Pacstall repository.
The following are valid examples:

>> $ **pacstall -U** *pacstall* *develop* # This will update pacstall from <**https://github.com/pacstall/pacstall/tree/develop**>

>> $ **pacstall -U** *pacstall*:*develop* # This will update pacstall from <**https://github.com/pacstall/pacstall/tree/develop**>

>> $ **pacstall -U** # This will update pacstall from <**https://github.com/pacstall/pacstall/tree/develop**>, because the previous arguments were saved

>> $ **pacstall -U** *user* # This will update pacstall from <**https://github.com/user/pacstall/tree/master**>

>> $ **pacstall -U .** # This will update pacstall from a local Pacstall repository

**-Up**, **\--upgrade**
: Upgrade packages that have a newer version.

**-L**, **\--list**
: List installed packages.

**-T**, **\--tree**
: Display a tree graph of a package.

**-V**, **\--version**
: Lists **pacstall** version and name.

**-D**, **\--download**
: Download pacscript to current directory. You can specify an arbitrary repository like so:

>> $ **pacstall -D neofetch**@*user*/*reponame* # This downloads the neofetch pacscript from <**https://github.com/user/reponame**>

**-Qi**, **\--query-info**
: Display metadata of an installed package. Supply a key from the output to get it's value. If a key has spaces in it, replace them with an underscore. For example:

>> $ **pacstall -Qi** *neofetch* *install_type*

**-Qa**, **\--quality-assurance**
: Test a package from a PR downstream, before it is merged. Used like:

>> $ **pacstall -Qa** *firefox-bin*#*5853*
>> $ **pacstall -Qa** *firefox-bin*#*5853*@*github:pacstall/pacstall-programs*
>> $ **pacstall -Qa** *firefox-bin*@*github:pacstall/pacstall-programs*#*5853*

: Where the *package* is given first, followed by the pull request *NUM*, separated by a *#*.
: Optionally, a *metalink* separated by a *@* may be provided before or after the *#NUM*.
: The *metalink* is broken down into 3 parts: *provider*, *owner*, and *repo*.
: The *owner* should be the owner of the repository the PR is being merged into, *not* the user who created the PR.
: No other flags should be provided to this command.

**-P**, **\--disable-prompts**
: Add this flag alongside other commands to disable prompts and accept all defaults. For example:

>> $ **pacstall -PR** *neofetch*

**-K**, **\--keep**
: Add this flag alongside **-I** and **-Up** to keep the build of a package if the build process fails or succeeds.

**-B**, **\--build-only**
: Add this flag alongside **-I** and **-Up** to just build the deb, and not install.

**-Q**, **\--quiet**
: Add this flag alongside **-I** and **-Up** to silence downloading.

**-Nc**, **\--nocheck**
: Add this flag alongside **-I** and **-Up** to skip the check() function when building.

**-Ns**, **\--nosandbox**
: Add this flag alongside **-I** and **-Up** to build without bwrap. This flag should be used with caution, and can lead to potential unwanted harm on a system. It is intended for use in environments such as chroot which have other levels of isolation.

# ENVIRONMENT
**DISABLE_PROMPTS**
: Equivalent of the **-P** flag.

**PACSTALL_SUPPRESS_SOLUTIONS**
: Set this to remove suggestions given by Pacstall to fix problems.

**PACSTALL_BUILD_CORES**
: Set this to an integer to override the `nproc` command and `${NCPU}` variable in any Pacscript.

**PACSTALL_EDITOR**
: Sets the editor used by pacstall.

**PACSTALL_DOWNLOADER**
: Sets the downloading tool used. Can be set to `axel`, `wget`, `quiet-wget`, or `curl`.

**PACSTALL_PAYLOAD**
: Sets the path to a pre-downloaded package archive.

**NO_COLOR**
: Turns off all colors.

# FILES
**/usr/share/pacstall/repo/pacstallrepo**
: Repository database.

**/usr/share/pacstall/repo/update**
: Saved arguments used by the **-U** flag.

**/usr/share/pacstall/scripts**
: Assorted scripts used by **pacstall** to operate.

# BUGS
If you find any bugs in Pacstall itself, please submit a bug request at <**https://github.com/pacstall/pacstall/issues**>.

If you find any bugs in a Pacscript, please submit a bug request at <**https://github.com/pacstall/pacstall-programs/issues**>.

The main method Pacstall developers and users uses to communicate with each other is through Discord, but you may also communicate through GitHub issues.

# AUTHORS
The Pacstall team (pacstall@pm.me)

- Elsie19

- wizard-28

- D-Brox

- saenai255

- oklopfer

- 0oAstro
```

Write this to `misc/pacstall.md`. Then run:
```bash
pandoc --standalone --to man pacstall.md -o pacstall.8 && rm pacstall.md
```