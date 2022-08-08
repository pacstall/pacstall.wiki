## Does Pacstall work on Debian based distros?
Pacstall is intended for use on Ubuntu based distributions, however most packages in our repository work on Debian. A couple Pacscripts may not work as they might have outdated dependencies or a dependency name change, but for the most part, Pacstall does work fine on Debian.

### Does Pacstall work on non-systemd distros, such as Devuan?
Some packages use systemd commands in their post-install hooks, so you can edit those out of the Pacscript before installing it. This will obviously mean that some packages will not function immediately after installation, but you could create the respective service files for your init system.

## What are the differences between Pacstall and Makedeb?
Pacstall and makedeb attempt to fix the same problem: The lack of up to date packages on Ubuntu/Debian. Where Pacstall and makedeb divert are in method of distribution, and package installation.

#### Method of distribution
Makedeb uses a [centralized service](https://mpr.hunterwittenborn.com) while Pacstall can be used without a centralized service, but defaults to [our main repository](https://github.com/pacstall/pacstall-programs).
#### Methods of package installation
The method of packaging Makedeb uses is in it’s name: it makes Deb files, which are Debian’s native packaging format. Pacstall [symlinks](https://en.wikipedia.org/wiki/Symbolic_link) files to the system instead of using Debs, but Pacstall does create dummy deb files, which serve for better system integration.

## You aren't building packages with fakeroot? Isn't that insecure?

We have tried using fakeroot before, but faking root privileges does not prevent a rogue script from causing harm as it still can obtain real root permissions very easily (using `sudo`).

Adding to that, the only thing `fakeroot` is used for is building. Let's say you wanted to make a `.deb`, when you do so you encounter a problem: the files are owned by you, not the root user, as they should be. You can use `fakeroot` to trick those files into being owned by root without using `sudo` (or root privileges) , then you can package it correctly.

This workflow does not benefit Pacstall as we are using `sudo` to directly install to the system, instead of using an intermediate `.deb` building stage. Ultimately the script gets root permissions, even when using fakeroot (during the actual installation, not building). So no security is lost by not using it in Pacstall.

## Why can't you just contribute to Ubuntu instead of making another type of packaging system?
We've heard it a lot: Just use the official repos; why do you have to make [another standard](https://www.reddit.com/r/linux/comments/o1zys7/comment/h24p5eh/?utm_source=share&utm_medium=web2x&context=3); or even: [just use PPAs](https://www.reddit.com/r/linux/comments/o1zys7/comment/h2dr91a/?utm_source=share&utm_medium=web2x&context=3)! We believe that all these alternative methods are very lacking at the moment. The official repos don't always have your favorite software, and even if they do, it's usually not up to date. And PPAs are so atrocious, it's not even a joke. From Ubuntu's own [website](https://ubuntu.com/blog/snaps-how-we-got-here):
> In short, PPAs were never designed or envisaged to be a primary distribution method for software to Ubuntu and derivatives

## Well what about universal packaging methods like AppImages, Snaps, and Flatpaks?

We support AppImages in Pacstall, as they aren’t technically a packaging system, and more of just a universal method of executing software the same on all Linux distributions.

Next are Snaps.
They have many problems:
1. They create `~/snap`, which is a pain and doesn't follow the XDG user specifications.
2. They create mount points for every snap application, which slows down startup time of your computer.
3. They are way slower than native applications when it comes to startup time, due to the [compression](https://snapcraft.io/blog/why-lzo-was-chosen-as-the-new-compression-method) that every snap uses, in order to minimize the software size as much as possible.
4. They have a main [proprietary store/server](https://snapcraft.io/), which means if you want to distribute your software as a snap, that is the only method of doing so.
5. They do not integrate well with your theming and look foreign in your desktop environment.
6. They are notoriously difficult to uninstall, especially the snap daemon.
7. They update the applications automatically by default, and the *only* way to delay (you cannot fully prevent updates) them is to set your connection to metered, which can have other unintended side-effects.

Flatpaks now.

Flatpaks were made as a method of solving the issue with Linux distributions different methods of packaging software. They are run in sandboxed environments, ensuring that they are reasonably safer than a native package, and that they can run on any distribution with flatpak support.

They have minimal overhead on the system, have decent theming support, are endorsed by many distributions, can have multiple “stores”, and integrate with the system way better than Snaps.

The final point is that Flatpaks and Snaps are not native packages. They both run in a sandboxed environment, which makes them by definition slower than native packages, like anything installed with Pacstall.

## The AUR is a security nightmare! Why should I trust you?
The AUR isn't a security nightmare if you use common sense, such as reviewing PKGBUILDs before installing them, or not installing from shady sources. But unlike the AUR where anyone can submit something, we do a small review before hand to check for any suspicious activity. And if you're using the AUR, you already trust them enough, so if you use Pacstall, you trust us just the same.

We review packages before they get merged into the official repository, meaning that instead of having to trust both us and the maintainer to not sneak in malicious code, you only have to trust us, whereas on a platform like the AUR/MPR, you must trust that the site hasn't been hijacked by a malicious actor, _and_ that the PKGBUILD maintainer has not snuck in malicious code.