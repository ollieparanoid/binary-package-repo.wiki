This is postmarketOS binary package repository. We try to provide a bit more security than a standard binary packages repository by verifying each package in continuous integration before actually releasing it. Here is some theory on how this works.

### Reproducible builds
> Reproducible builds are a set of software development practices that create a **verifiable path from** human readable **source code to** the **binary** code used by computers.

Read more at [reproducible-builds.org](https://reproducible-builds.org) about the security motivation.

#### Lazy reproducible builds
The way Debian and other repositories are implementing reproducible builds, is by producing 100% reproducible binary package files (`.deb` in Debian) whenever the same source code with the same binary dependencies gets compiled. This would be a nice to have for Alpine Linux (the distribution postmarketOS is based on), but doing that isn't feasible *right now*.

As alternative to creating a fully-reproducible package, we define *lazy reproducible builds* for which **only the binaries inside the packages need to be reproducible**.

### Challenging packages
[pmbootstrap](https://github.com/postmarketOS/pmbootstrap) is the *chroot/build/flash tool to develop and install postmarketOS*. Among other features, it can
* build packages
* challenge packages (rebuild packages and compare them, to find out whether they are *lazy reproducible*)
* challenge package indexes (test if the contained package list matches the contents of the package directory. Reproducibility is *not* tested!)

### Involved parties
* Travis CI
* pmbuilder
  * dedicate PGP key
  * dedicated physical machine
  * [dedicated GitHub account](https://github.com/pmbuilder/)
* pmreleaser
  * [dedicated GitHub account](https://github.com/pmreleaser/)
  * *Account has been "flagged", so it can't be accessed by the public currently. We're working on this. Using it to push commits still works.*

### Repositories
* [staging](https://github.com/pmbuilder/pmOS-binary-packages-staging) *unverified!*
* [verified](https://github.com/postmarketOS/binary-package-repo/) *this repo!*

### Workflow for releasing one package
* pmbuilder: runs the [repo build script](https://github.com/pmbuilder/pmbuilder)
  * picks out the first package, that isn't up-to-date in the staging repository
  * builds that package, signing it with pmbuilder's key (**1. build**) *currently: test key*
  * challenges that package (**2. build**)
  * challenges the package index
  * commits the package to the staging repo
  * push that commit to the staging repo *currently: manual step!*
  * (here the next package building can begin for parallelization)
* Travis CI:
  * start the [Travis CI job](https://github.com/postmarketOS/binary-package-repo/blob/master/.travis/verify_release_package.sh) *currently: manual step*
  * challenge the staging package (**3. build**)
  * copy the staging package created by pmbuilder to the verified repository
  * challenge the package index
  * commit and push the package as pmreleaser user



### Possible problems
### Building on pmbuilder takes very long
> `gcc-armhf` for all build and verify steps took 33 min.

This is a problem, especially with an increasing amount of packages. This binary repository concept was not designed with many packages in mind, so hopefully we can resolve this by upstreaming our custom packages to Alpine Linux quickly, where it makes sense. Otherwise we need to further discuss this (use another build machine?).

### The process isn't automated yet, lots of manual steps involved.
It should be possible to resolve this.

### Android kernels are not reproducible yet (in the way we build them!)
It should be possible to resolve this.

### GitHub's traffic limitations
Not sure if this affects us - if it does, it might be enough to use [git-lfs](https://git-lfs.github.com/) (ideally with a self-hosted backend server).