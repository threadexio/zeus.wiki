# Security

## Packages

`zeus` does not execute `pacman` commands automatically for 2 reasons:

1. It forces the user to understand what they are doing
2. It allows auditing `PKGBUILD`s and install scriptlets manually before installing

## Runtimes

With the introduction of runtimes, loadable code that runs in the package manager, there now exists a whole new attack vector. The problem resides in the fact that this code cannot be sandboxed without limiting the runtime as it may need to communicate with system services, like `docker`. The situation gets worse when you factor in that many containers backends may require root privileges to work, like `docker` (rootless containers are not yet supported but they may work). So the runtime code is also running as root.

**TL;DR**

Don't use runtimes provided by anyone. Make sure the source is trusted and/or audit the code. `zeus` cannot help you if you use it's features unsafely. Stay safe fellow archers.
