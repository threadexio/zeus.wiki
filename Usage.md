# Usage

All operations bellow do _**NOT**_ touch the system's packages, they just act on the package's build folder inside the build cache. The ability to automatically install/remove/upgrade packages has not been implemented, but may be if there is enough demand.

## Installing a package

```bash
$ zeus -S <package1> <package2>...
# pacman -U /var/cache/aur/<package1>/<package1>.pkg.tar.zst
# pacman -U /var/cache/aur/<package1>/<package2>.pkg.tar.zst
...
```

> NOTE: This will only clone and build the packages, not install them.

---

## Upgrading

### Specific packages

```bash
$ zeus sync -u <package1> <package2>...
# pacman -U /var/cache/aur/<package1>/<package1>.pkg.tar.zst
# pacman -U /var/cache/aur/<package1>/<package2>.pkg.tar.zst
...
```

### All packages

```bash
$ zeus sync -u
# pacman -U /var/cache/aur/<package1>/<package1>.pkg.tar.zst
...
```

> NOTE: The above operations do not upgrade the packages on the system.

---

## Removing a package

```bash
$ zeus -R <package1> <package2>...
# pacman -Rncs /var/cache/aur/<package1>/<package1>.pkg.tar.zst
# pacman -Rncs /var/cache/aur/<package1>/<package2>.pkg.tar.zst
...
```

> NOTE: This will only remove the package from the build cache, not the actual system.

---

## Querying the AUR

Getting all packages that match some keywords:
```bash
$ zeus -Q <keyword1> <keyword2>
```

> The `--by` argument can be used to specify **how** to match packages.

Getting detailed information about specific packages:
```bash
$ zeus -Q -i <package1> <package2>
```