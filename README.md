# Ultimate Installer

One Devuan netinstall ISO that installs **Devuan** or **Debian**: pick the
branch, init, kernel and desktop, and it installs the distro they add up to,
with that distro's own packages and repositories. It is the stock
debian-installer (text mode, as Devuan ships it) with a few extra screens.

## Screenshots

| | |
|---|---|
| ![Branch](screenshots/2-branch.png) | ![Init](screenshots/3-init.png) |
| Branch: stable or testing | Init system |
| ![Kernel](screenshots/4-kernel.png) | ![Repositories](screenshots/5-repos.png) |
| Kernel | Extra repositories, and Linux Mint |
| ![Desktop](screenshots/6-desktop.png) | ![X server](screenshots/7-xserver.png) |
| Desktop | X server (X11 desktops only) |

## What gets installed

| Branch | Init | Installs |
|---|---|---|
| stable (Default) | SysV (Default), OpenRC, runit | **Devuan** |
| stable | systemd | **Debian** stable |
| testing | systemd | **Debian** testing |
| stable | s6 | Devuan base with s6 from [Genuen](https://genuen.org) (linux-libre only) |

- **Kernel**: linux-libre (Default, fully free) or linux (Recommended, so
  closed firmware for Wi-Fi or graphics works; the screen tells you if your
  hardware needs it). Change it later with `ultimate-firmware`.
- **Repositories**: `non-free-firmware`, `contrib` and `non-free`, to tick as
  you like.
- **Linux Mint** (stable only): adds Mint's repository and its Cinnamon, MATE
  or Xfce edition. The distro keeps its name and its init; Mint never brings
  systemd in. With Debian + Cinnamon you get LMDE as Mint ships it.
- **Desktop**: MATE (Default), Xfce, Cinnamon, GNOME, GNOME Flashback,
  KDE Plasma, LXDE, LXQt or none.
- **X server**: X11 (Xorg) or [XLibre](https://github.com/X11Libre/xserver).
  Plasma and GNOME use Wayland.

"Install" skips the boring questions; "Expert install" asks everything.

## Build

    ./build-iso.sh devuan_excalibur_6.1.1_amd64_netinstall.iso \
        genuen-6.0.1-netinstall-2026.10.11-amd64.iso out/ultimate-installer.iso

The Genuen ISO is only used for s6.

Versions follow Devuan: Ultimate 1.1 = Devuan 6.1; our fixes are 1.1.1,
1.1.2…

## Credits

[Devuan](https://devuan.org), [Debian](https://www.debian.org) and
debian-installer, [Linux Mint](https://linuxmint.com),
[XLibre](https://github.com/X11Libre/xserver) /
[xlibre-debian](https://xlibre-debian.github.io),
[FSFLA linux-libre](https://www.fsfla.org/ikiwiki/selibre/linux-libre/freesh),
[Debian Libre](https://libre.debian.net) and [Genuen](https://genuen.org) (s6).

## License

GPL-3.0-or-later (see `LICENSE`). debian-installer is GPL-2.0-or-later.
