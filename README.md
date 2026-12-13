# grayjay-distraction-free

An Arch Linux PKGBUILD for my fork of
[Grayjay Desktop](https://github.com/Ferrangelo/Grayjay.Desktop), which adds options to hide
distracting parts of the interface.

## Why this repository exists

I install this package on several computers. The AUR is not accepting new packages, so I
publish the PKGBUILD here instead. paru can install and update packages from a public Git
repository of PKGBUILDs (a "PKGBUILD repository"), so this repository gives every computer
the same install and update path that an AUR package would.

## Install with paru

You need paru 2.0 or newer.

1. Add this section to `~/.config/paru/paru.conf` or `/etc/paru.conf`:

   ```ini
   [grayjay-df]
   Url = https://github.com/Ferrangelo/grayjay-distraction-free
   ```

   `grayjay-df` is the name paru uses for this repository. You can choose another.

2. Fetch the PKGBUILD repository, then build and install the package:

   ```sh
   paru -Sy
   paru -S grayjay-distraction-free
   ```

   paru shows the PKGBUILD for review before it builds. The build downloads the source
   code and compiles it, so it needs the build dependencies (`dotnet-sdk` 8.0, `git`,
   `git-lfs`, `npm`) and takes several minutes.

The package conflicts with `grayjay`, `grayjay-bin` and `grayjay-git`. paru offers to
remove an installed one.

## Update

```sh
paru -Syu
```

This downloads the latest PKGBUILDs from this repository, together with the update of your
other installed packages. paru rebuilds the package when `pkgver` or `pkgrel` in the PKGBUILD is higher than
the installed version.

## Release a new version

The PKGBUILD builds the latest commit of
[Ferrangelo/Grayjay.Desktop](https://github.com/Ferrangelo/Grayjay.Desktop), but `pkgver`
is set by hand. A new commit there reaches other computers only after `pkgver` or `pkgrel`
in this repository goes up.

1. Increase `pkgver` in `PKGBUILD`, or increase `pkgrel` if only the packaging changed.
2. Regenerate `.SRCINFO`. paru reads the package version and dependencies from it.

   ```sh
   makepkg --printsrcinfo > .SRCINFO
   ```

3. Commit `PKGBUILD` and `.SRCINFO`, then push.
