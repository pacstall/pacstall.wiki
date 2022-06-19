```md
---
title: Pacstall
section: 8
header: General Commands Manual
footer: Pacstall 1.8.0 Apricot
date: June 19, 2022
---

# NAME
Pacstall - The AUR for Ubuntu

# SYNOPSIS
**pacstall** [**-h** | **-P** **-K -V**] *argument* ...

**pacstall** [**-P -K**] **-I** *package* ...

**pacstall** [**-P -K**] **-Il** *package* ...

**pacstall -S** *term*

**pacstall** [**-P**] **-R** *package* ...

**pacstall -D** *package* ...

**pacstall -A** *repository*

**pacstall -U** [**username branch**]

**pacstall -L**

**pacstall** [**-P -K**] **-Up**

**pacstall -Qi** *package*

# DESCRIPTION
Pacstall is the AUR Ubuntu wishes it had. It takes the AUR and puts a spin on it, making it easier to install programs without scouring github repositories and the likes.

# OPTIONS
**-h**, **\--help**
: Show the help message and exit.

**-I**, **\--install**
: Installs a given package from a repository. The **-I** flag has the ability to install packages from an arbitrary repository, defaulting to GitHub. For example, this will install the package **alacritty** from the repository <**https://github.com/user/reponame**>:

>> $ **pacstall -I** "**alacritty**@*user*/*reponame*"

**-R**, **\--remove**
: Removes a given package from system. For example:

>> $ **pacstall -R** *neofetch*

**-S**, **\--search**
: Searches for a given package from all avaiable repositories. A link to the the repository **pacstall** finds given packages from will be displayed with a clickable link on VTE terminals. Other repositories can be added using the **-A** flag.

>> $ **pacstall -S** *-git* # search for all git packages

>> $ **pacstall -S** *-bin* # search for all binary packages

**-A**, **\--add-repo**
: Add a given repository to **pacstall**. If a plain GitHub or GitLab link is given, **pacstall** will default to **master** as the default branch, whereas if the raw link is given, you can choose the branch. Local repositories are also supported, which can be useful for testing pacscripts without pushing remotely, having a portable repository on a USB stick, custom/private applications, etc. The following commands are valid ways to add a repository:

>> $ **pacstall -A https://github.com**/*user*/*repo*

>> $ **pacstall -A https://gitlab.com**/*user*/*repo*

>> $ **pacstall -A https://raw.githubusercontent.com**/*user*/*repo*/*master*

>> $ **pacstall -A https://gitlab.com**/*user*/*repo*/-/raw/*master*

>> $ **pacstall -A file:///home/user/local-repository**

>> $ **pacstall -A /home/user/local-repository**

>> $ **pacstall -A https://myonlinerepository.com/directory_containing_packagelist**

**-U**, **\--update**
: Updates **pacstall** and needed scripts. Arguments to this flag are as follows: The *first* flag is the *username*, while the *second* flag is the *branch*. The second argument is optional as long as the first argument is given, however both the first and second arguments are optional together. If no argument for the *branch* is given, it will default to **master**.
When updating to a specific repository, the arguments used will be saved so that the next time the **-U** flag is used, if no arguments are given, **pacstall** will update through the same user and branch. If there is a typo in *username* or *branch*, **pacstall** will not update, and your current state will not be touched.
The following are valid examples:

>> $ **pacstall -U** *pacstall* *develop* # This will update pacstall from <**https://github.com/pacstall/pacstall/tree/develop**>

>> $ **pacstall -U** # This will update pacstall from <**https://github.com/pacstall/pacstall/tree/develop**>, because the previous arguments were saved

>> $ **pacstall -U** *user* # This will update pacstall from <**https://github.com/user/pacstall/tree/master**>

**-Up**, **\--upgrade**
: Upgrade packages that have a newer version.

**-L**, **\--list**
: List installed packages.

**-V**, **\--version**
: Lists **pacstall** version and name. Supply a package name to display it's version. The following examples are valid:

>> $ **pacstall -V** *neofetch*

>> $ **pacstall -V**

**-D**, **\--download**
: Download pacscript to current directory. You can specify an arbitrary repository like so:

>> $ **pacstall -D neofetch**@*user*/*reponame* # This downloads the neofetch pacscript from <**https://github.com/user/reponame**>

**-Qi**, **\--query-info**
: Display metadata of an installed package.

**-T**, **\--tree**
: Display a directory tree of a given package.

**-P**, **\--disable-prompts**
: Add this flag alongside other commands to disable prompts and accept all defaults. For example:

>> $ **pacstall -PR** *neofetch*

**-K**, **\--keep**
: Add this flag alongside **-I** and **-Il** to keep the build of a package if the build process fails or succeeds.

# ENVIRONMENT
**DISABLE_PROMPTS**
: Equivalent of the **-P** flag.

# FILES
**/usr/share/pacstall/repo/pacstallrepo.txt**
: Repository database.

**/usr/share/pacstall/repo/update**
: Saved arguments used by the **-U** flag.

**/usr/share/pacstall/scripts**
: Assorted scripts used by **pacstall** to operate.

# BUGS
If you find any bugs in Pacstall itself, please submit a bug request at <**https://github.com/pacstall/pacstall/issues**>.

If you find any bugs in a Pacscript, please submit a bug request at <**https://github.com/pacstall/pacstall-programs/issues**>.

The main method Pacstall developers and users uses to communicate with each other is through Discord (<**https://discord.gg/yzrjXJV6K8**>), but we provide a Matrix instance as well (<**https://matrix.to/#/#pacstall:matrix.org**>).

# AUTHORS
The Pacstall team (pacstall@pm.me)

- Henryws

- wizard-28

- D-Brox

- saenai255

- NarutoXY
```

Run
```bash
pandoc --standalone --to man pacstall.md -o pacstall.8 && gzip -9n pacstall.8 && rm pacstall.md
```
to create the man page and then gzip it