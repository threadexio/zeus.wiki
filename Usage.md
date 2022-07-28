# Usage

All operations bellow do _**NOT**_ touch the system's packages, they just act on the package's build folder inside the build cache. The ability to automatically install/remove/upgrade packages has not been implemented, but may be if there is enough demand.

## Building the builder

Before you do anything with `zeus`, you will have to create the builder, with:
```bash
$ zeus -B
```

It is recommended to re-run this command only after system upgrades. Because otherwise there might be missing versions of packages on the system. This can happen since the builder is running a completely different system with it's own packages and an AUR package might need `libfoo v2.3` which is available in the builder but the host has `libfoo v1.1` installed. So it is vital to keep these 2 systems up-to-date with each other.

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