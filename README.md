# grayjay-distraction-free

An Arch Linux PKGBUILD for my fork of
[Grayjay Desktop](https://github.com/Ferrangelo/Grayjay.Desktop). The fork adds distraction-free settings for youtube videos, allowing to hide comments and recommendations.

I use this package on several computers. The AUR is not accepting registrations for new accounts, so I publish the PKGBUILD here and use paru to install and update it. 

## Install with paru

Needs paru 2.0 or newer.

1. Add this section to paru's config file:

   ```ini
   [grayjay-df]
   Url = https://github.com/Ferrangelo/grayjay-distraction-free
   ```

   `grayjay-df` is the name paru uses for this repository.

   paru reads only one config file: `~/.config/paru/paru.conf` if it exists, otherwise `/etc/paru.conf`. Add the section to the file paru uses. If you have no `~/.config/paru/paru.conf`, append the section to `/etc/paru.conf`:

   ```sh
   printf '\n[grayjay-df]\nUrl = https://github.com/Ferrangelo/grayjay-distraction-free\n' | sudo tee -a /etc/paru.conf
   ```

   Do not create `~/.config/paru/paru.conf` with only this section, because paru would then ignore the settings in `/etc/paru.conf`.

2. Fetch the PKGBUILD repository, then build and install the package:

   ```sh
   paru -Sy
   paru -S grayjay-distraction-free
   ```

paru shows the PKGBUILD for review before it builds. The build downloads the source code and compiles it, so it needs the build dependencies (`dotnet-sdk` 8.0, `git`, `git-lfs`, `npm`) and takes several minutes.

The package conflicts with `grayjay`, `grayjay-bin` and `grayjay-git`. paru offers to remove an installed one.

## Update

```sh
paru -Syu
```

This downloads the latest PKGBUILDs from this repository, together with the update of your other installed packages. paru rebuilds the package when `pkgver` or `pkgrel` in the PKGBUILD is higher than the installed version.
