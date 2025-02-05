## Does Pacstall work on Debian based distros?
Pacstall is designed to work on any Linux distro that uses dpkg/apt, so Debian will work. But what most people are probably asking is "does the official repo work with Debian?", and the answer is "mostly". Many pacscripts will work by default, but some may have outdated dependencies, or are strictly incompatible. You should go and check whatever packages you want yourself.

If you want to make your own repository that is specialized for Debian, you can do that. Just remember that for the official repo, everything above applies.

### Does Pacstall work on non-systemd distros, such as Devuan?
Some packages use systemd commands in their post-install hooks, so you can edit those out of the Pacscript before installing it. This will obviously mean that some packages will not function immediately after installation, but you could create the respective service files for your init system or manually run those commands.

### What should I do if I found a bug in Pacstall?
The first step is make sure if we know about it already. Check https://github.com/pacstall/pacstall/issues first. If you do not find anything related to your issue, you should run `pacstall -U pacstall:develop` in order to update Pacstall to our developer branch (think of it like Debian Sid). Test your issue again, and if it is gone, you can either notify us of the severity if we don't know already, or wait for the next release (or just keep using the developer branch). If your issue is still occurring on the developer branch, make an issue on GitHub or notify us through Discord (where we will make a public issue).

## Why can't you just contribute to Ubuntu instead of making another type of packaging system?
We've heard it a lot: Just use the official repos; why do you have to make [another standard](https://www.reddit.com/r/linux/comments/o1zys7/comment/h24p5eh/?utm_source=share&utm_medium=web2x&context=3); or even: [just use PPAs](https://www.reddit.com/r/linux/comments/o1zys7/comment/h2dr91a/?utm_source=share&utm_medium=web2x&context=3)! We believe that all these alternative methods are very lacking at the moment. The official repos don't always have your favorite software, and even if they do, it's usually not up to date. And PPAs are so atrocious, it's hard to believe they lasted so long. From Ubuntu's own [website](https://ubuntu.com/blog/snaps-how-we-got-here):
> In short, PPAs were never designed or envisaged to be a primary distribution method for software to Ubuntu and derivatives

We believe Pacstall to be complementary to the official repos of your respective distro, and we try to ensure that every package in our repo is high quality and will integrate well with your system.

## Well what about universal packaging methods like AppImages, Snaps, and Flatpaks?

[We support AppImages in Pacstall](https://pacstall.dev/packages?filter=-app&filterBy=name), as they aren’t technically an integrated packaging system, and more of just a universal method of executing software the same on all Linux distributions.

Next are Snaps.
They have many problems:
1. They create the `~/snap` directory, which is a pain to have and doesn't follow the XDG user specifications.
2. They create mount points for every snap application, which slows down startup time of your computer and clogs `lsblk`.
3. They are way slower than native applications when it comes to startup time, due to the [compression](https://snapcraft.io/blog/why-lzo-was-chosen-as-the-new-compression-method) that every snap uses, in order to minimize the software size as much as possible.
4. They have a main [proprietary store/server](https://snapcraft.io/), which means if you want to distribute your software as a snap, that is the only method of doing so.
5. They do not integrate well with your theming and look foreign in your desktop environment.
6. They are notoriously difficult to uninstall, especially the snap daemon.
7. ~~They update the applications automatically by default, and the *only* way to delay (you cannot fully prevent updates) them is to set your connection to metered, which can have other unintended side-effects.~~ Snap will soon allow packages to not be upgraded automatically (took 8 years to accomplish).
8. They require systemd to function.
9. If AppArmor is not installed on your system, snaps will run in *devel* mode, meaning they have the same system access as native packages, and will silently function like so without warning.

Flatpaks now.

Flatpaks were made as a method of solving the issue with Linux distributions different methods of packaging software. They are run in sandboxed environments, ensuring that they are reasonably safer than a native package, and that they can run on any distribution with flatpak support.

They have minimal overhead on the system, have decent theming support, are endorsed by many distributions, can have multiple “stores”, and integrate with the system way better than Snaps.

## The AUR is a security nightmare! Why should I trust you?
The AUR isn't a security nightmare if you use common sense, such as reviewing PKGBUILDs before installing them, or not installing extremely outdated packages. But unlike the AUR where anyone can push a package, we do a small review beforehand to check for any suspicious activity, and that the package is up to reasonable standards like formatting, bash safety, etc.

## Other Issues

### Pacstall is not working on WSL
This is a known "issue" and can be resolved usually by passing the `--no-sandbox` flag to pacstall ([#6497](https://github.com/pacstall/pacstall-programs/issues/6497), [#6301](https://github.com/pacstall/pacstall-programs/issues/6301)).