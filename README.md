# Arran's Arch Linux packages

[Browse the searchable package catalogue](https://arran4.github.io/arch-packages/). The catalogue documents these recipes; it does not host a package feed.

Arch Linux PKGBUILD recipes for applications developed by Arran Ubels. Available for general use and personal development environments.

## Get the package collection

On Arch Linux, install the required build tools and Git:

```sh
sudo pacman -S --needed base-devel git
git clone https://github.com/arran4/arch-packages.git
cd arch-packages
```

Browse the [package directories](packages/). This is a PKGBUILD collection, not a signed pacman repository or an AUR mirror. Do not add a nonexistent repository to pacman.conf.

## Build and install

For example:

```sh
cd packages/pull-packager
less PKGBUILD
makepkg -si
pull-packager help
```

Review recipes before executing them. Run makepkg as a normal user; it requests elevated permissions for dependencies and installation when required. Binary recipes retrieve and verify upstream archives.

## Update or remove

From the package collection's root:

```sh
git pull --ff-only
cd packages/pull-packager
makepkg -si
```

Remove the installed package with `sudo pacman -R pull-packager`. Other packages use their respective package names.

## Package updates and support

See [update releases](https://github.com/arran4/arch-packages/releases), the [Arch makepkg guide](https://wiki.archlinux.org/title/Makepkg), and [application repositories](https://arran4.github.io/). Report packaging problems in [issues](https://github.com/arran4/arch-packages/issues).

## Maintainers

[Pull Packager](https://arran4.github.io/pull-packager/) retrieves upstream recipes. Candidate packages are built as an unprivileged user and installed in a disposable Arch environment before publication.
