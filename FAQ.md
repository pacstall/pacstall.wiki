# FAQ
***

## What are the differences between Pacstall and Makedeb?
Pacstall and Makedeb attempt to fix the same problem: The lack of up to date packages on Ubuntu. Where Pacstall and Makedeb divert are in method of distribution, and packaging.

#### Method of distribution
Makedeb uses a [centralized service](https://mpr.hunterwittenborn.com) while Pacstall can be used without a centralized service, but defaults to our main repository.
#### Methods of packaging
The method of packaging Makedeb uses is in it’s name: it makes Deb files, which are Debian’s native packaging format. Pacstall symlinks files to the system instead of using Debs, but Pacstall does create dummy deb files, which serve for better system integration, while preventing Pacstall from spending extra time with Deb files.