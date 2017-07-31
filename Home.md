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
  * [repo build script wrapping pmbootstrap](https://github.com/pmbuilder/pmbuilder)
* [pmreleaser](https://github.com/pmreleaser/)
  * Dedicated GitHub account
  * *Account has been "flagged", so it can't be accessed by the public currently. We're working on this. Using it to push commits still works.*

### Workflow for releasing one package