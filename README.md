# arch-packages

**Bootstrap only — unverified; no scheduled CI or publication enabled.**

Arch Linux binary PKGBUILD collection. Each package directory contains PKGBUILD and optionally .SRCINFO. Clone and run makepkg -si as a non-root user after reviewing the recipe. Native pacman repository publication and AUR submission are separate future steps.

## Synchronisation

The manual Pull workflow uses [Pull Packager](https://github.com/arran4/pull-packager) once public and accessible. Edit `.pull-packaging.txtar` to list trusted producer repositories. The workflow stages files and uploads a candidate artifact, without committing or publishing. Review the candidate before enabling a permanent publishing pipeline. No changes to source repositories are needed until explicitly approved.

## Verification

Manual Verify workflow is a starter; native end-to-end verification and publication are tracked in Issues. No automatic jobs while private.
