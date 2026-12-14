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

## Optional native binary repository

Run the **Stage Arch binary repository** workflow from the reviewed default branch. It builds and lints every x86_64 recipe, indexes native packages using repo-add, and verifies installation through a local pacman repository. Output is the `arch-repository-x86_64` Actions artifact, not a public package feed. GitHub Pages remains a recipe catalogue only.

Signing is off by default: the workflow's `environment: arch-signing` line and four `ARCH_SIGNING_*` settings are commented out. Uncomment all five lines to enable signing, or hydrate with `--arch-signing required`. This checkout was generated with signing disabled; no signing environment or secrets are needed.

For the complete copyable commands to create a dedicated GPG key and passphrase, export its fingerprint and CI signing subkey, store/select it in Bitwarden, and configure the protected environment and secrets with gh, see the [Arch repository signing setup](https://arran4.github.io/pull-packager/docs/arch-signing/). Do not use a personal primary secret key.

~~~sh
gh workflow run arch-repository.yml -R arran4/arch-packages --ref main
~~~

When enabled, signing requires a key and pinned fingerprint; invalid or incomplete configuration fails closed. Disabled mode only stages unsigned local artifacts. No public feed is published. Keep the verified public key and fingerprint for users; configure hosting and rotation separately. Generated workflow headers distinguish the hydration schema and the CLI release from the Action pin.

