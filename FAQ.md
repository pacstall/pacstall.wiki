# FAQ
***

## What are the differences between Pacstall and Makedeb?
Pacstall and Makedeb attempt to fix the same problem: The lack of up to date packages on Ubuntu. Where Pacstall and Makedeb divert are in method of distribution, and packaging.

#### Method of distribution
Makedeb uses a [centralized service](https://mpr.hunterwittenborn.com) while Pacstall can be used without a centralized service, but defaults to our main repository.
#### Methods of packaging
The method of packaging Makedeb uses is in it’s name: it makes Deb files, which are Debian’s native packaging format. Pacstall symlinks files to the system instead of using Debs, but Pacstall does create dummy deb files, which serve for better system integration, while preventing Pacstall from spending extra time with Deb files.

## You aren't building packages with fakeroot? Isn't that insecure?
We have tried using fakeroot before, but simulating root does not matter as a rogue script can still obtain actual root permissions very easily. Adding to that, the only thing fakeroot is actually used for is packaging. Let's say you wanted to make a deb, so you start creating the directory structure, but the only problem is, the files are owned by you, not root, as they should be. You can use fakeroot to trick those files into becoming root without actual root permissions, then you can package it correctly, but this workflow does not benefit Pacstall as we are using sudo to directly install to the system, instead of a local directory used for packaging something.