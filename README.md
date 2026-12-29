# IMUX Binary Repository

Official signed x86_64 binary package repository for **IMUX Linux**.

The repository distributes prebuilt binary packages through GitHub. Pakger-bin handles package discovery, dependency resolution, download, signature verification, and installation.

## Repository contents

- **150 indexed packages**.
- **146 package archives** stored in `packages/`.
- **4 large package archives** hosted through GitHub Releases.
- Detached `.sign` signatures for every package archive.
- Signed package index: `index` and `index.sign`.
- Repository public key: `keys/IMUX-REPO-KEY.asc`.

## Package storage

Normal package archives and their signatures are stored in `packages/`.

Large archives are distributed through the [IMUX binary repository release](https://github.com/imux64/bin-ports/releases/tag/v2026.12.24):

- [gcc-16.2.0-x86_64.imuxpkg](https://github.com/imux64/bin-ports/releases/download/v2026.12.24/gcc-16.2.0-x86_64.imuxpkg)
- [git-2.43.0-x86_64.imuxpkg](https://github.com/imux64/bin-ports/releases/download/v2026.12.24/git-2.43.0-x86_64.imuxpkg)
- [python-3.12.2-x86_64.imuxpkg](https://github.com/imux64/bin-ports/releases/download/v2026.12.24/python-3.12.2-x86_64.imuxpkg)
- [python3-3.14.10-x86_64.imuxpkg](https://github.com/imux64/bin-ports/releases/download/v2026.12.24/python3-3.14.10-x86_64.imuxpkg)

The archive locations are recorded in the signed `index`. Pakger-bin reads those locations automatically; users do not need to download release assets manually.

## Using the repository

Import the public signing key:

```sh
curl -fL \
  https://raw.githubusercontent.com/imux64/bin-ports/main/keys/IMUX-REPO-KEY.asc \
  -o /tmp/IMUX-REPO-KEY.asc

sudo pakger-bin trust-key /tmp/IMUX-REPO-KEY.asc
```

Add and update the repository:

```sh
sudo pakger-bin addrepo https://github.com/imux64/bin-ports.git
sudo pakger-bin update
```

Search for and install a package:

```sh
pakger-bin search dwm
pakger-bin plan dwm
sudo pakger-bin install dwm
```

## Package security

The repository index is signed with the IMUX repository GPG key. Every package archive has a detached `.sign` signature. Pakger-bin verifies the signature and SHA-256 checksum before installing an archive.

Public key:

`keys/IMUX-REPO-KEY.asc`

## Package index format

The index uses a pipe-separated format:

```text
name|version|arch|depends|sha256|archive|description
```

## Package catalogue

| Package | Version | Architecture | Description | Download |
|---|---|---|---|---|
| `autoconf` | `2.71` | `x86_64` | Generates configure scripts from templates | [packages/autoconf-2.71-x86_64.imuxpkg](packages/autoconf-2.71-x86_64.imuxpkg) |
| `automake` | `1.16.5` | `x86_64` | Generates Makefile.in files from Makefile.am | [packages/automake-1.16.5-x86_64.imuxpkg](packages/automake-1.16.5-x86_64.imuxpkg) |
| `binutils` | `2.47` | `x86_64` | GNU assembler, linker and binary utilities | [packages/binutils-2.47-x86_64.imuxpkg](packages/binutils-2.47-x86_64.imuxpkg) |
| `bison` | `3.8.2` | `x86_64` | General-purpose parser generator | [packages/bison-3.8.2-x86_64.imuxpkg](packages/bison-3.8.2-x86_64.imuxpkg) |
| `bzip2` | `1.0.8` | `x86_64` | High-quality block-sorting compressor | [packages/bzip2-1.0.8-x86_64.imuxpkg](packages/bzip2-1.0.8-x86_64.imuxpkg) |
| `ca-certificates` | `20261130` | `x86_64` | Mozilla root CA certificates and the IMUX system trust bundle | [packages/ca-certificates-20261130-x86_64.imuxpkg](packages/ca-certificates-20261130-x86_64.imuxpkg) |
| `coreutils` | `9.4` | `x86_64` | Basic file, shell and text utilities (ls, cp, cat, ...) | [packages/coreutils-9.4-x86_64.imuxpkg](packages/coreutils-9.4-x86_64.imuxpkg) |
| `curl` | `8.5.0` | `x86_64` | Command-line tool and library for transferring data with URLs | [packages/curl-8.5.0-x86_64.imuxpkg](packages/curl-8.5.0-x86_64.imuxpkg) |
| `dbus` | `1.16.6` | `x86_64` | Inter-process message bus system | [packages/dbus-1.16.6-x86_64.imuxpkg](packages/dbus-1.16.6-x86_64.imuxpkg) |
| `dhcpcd` | `10.0.6` | `x86_64` | DHCP and IPv6RA client | [packages/dhcpcd-10.0.6-x86_64.imuxpkg](packages/dhcpcd-10.0.6-x86_64.imuxpkg) |
| `dosfstools` | `4.2` | `x86_64` | Utilities for FAT filesystems | [packages/dosfstools-4.2-x86_64.imuxpkg](packages/dosfstools-4.2-x86_64.imuxpkg) |
| `dwm` | `6.8` | `x86_64` |  | [packages/dwm-6.8-x86_64.imuxpkg](packages/dwm-6.8-x86_64.imuxpkg) |
| `e2fsprogs` | `1.47.3` | `x86_64` | Utilities and libraries for ext2, ext3 and ext4 filesystems | [packages/e2fsprogs-1.47.3-x86_64.imuxpkg](packages/e2fsprogs-1.47.3-x86_64.imuxpkg) |
| `eudev` | `3.2.14` | `x86_64` | Device manager and udev-compatible daemon | [packages/eudev-3.2.14-x86_64.imuxpkg](packages/eudev-3.2.14-x86_64.imuxpkg) |
| `expat` | `2.5.0` | `x86_64` | Stream-oriented XML parser library | [packages/expat-2.5.0-x86_64.imuxpkg](packages/expat-2.5.0-x86_64.imuxpkg) |
| `fastfetch` | `2.69.0` | `x86_64` | Fast system information tool (needs GCC 13 or newer) | [packages/fastfetch-2.69.0-x86_64.imuxpkg](packages/fastfetch-2.69.0-x86_64.imuxpkg) |
| `file` | `5.45` | `x86_64` | File type identification utility and libmagic | [packages/file-5.45-x86_64.imuxpkg](packages/file-5.45-x86_64.imuxpkg) |
| `findutils` | `4.9.0` | `x86_64` | Find, locate and xargs | [packages/findutils-4.9.0-x86_64.imuxpkg](packages/findutils-4.9.0-x86_64.imuxpkg) |
| `flex` | `2.6.4` | `x86_64` | Fast lexical analyzer generator | [packages/flex-2.6.4-x86_64.imuxpkg](packages/flex-2.6.4-x86_64.imuxpkg) |
| `font-util` | `1.4.2` | `x86_64` | X.Org font package utilities and font maps | [packages/font-util-1.4.2-x86_64.imuxpkg](packages/font-util-1.4.2-x86_64.imuxpkg) |
| `fontconfig` | `2.15.0` | `x86_64` | Font configuration and lookup library | [packages/fontconfig-2.15.0-x86_64.imuxpkg](packages/fontconfig-2.15.0-x86_64.imuxpkg) |
| `freetype` | `2.13.2` | `x86_64` | Font rendering library | [packages/freetype-2.13.2-x86_64.imuxpkg](packages/freetype-2.13.2-x86_64.imuxpkg) |
| `gcc` | `16.2.0` | `x86_64` | GNU Compiler Collection with C and C++ frontends | [GitHub Release](https://github.com/imux64/bin-ports/releases/download/v2026.12.24/gcc-16.2.0-x86_64.imuxpkg) |
| `gdbm` | `1.23` | `x86_64` | GNU database library | [packages/gdbm-1.23-x86_64.imuxpkg](packages/gdbm-1.23-x86_64.imuxpkg) |
| `gettext` | `0.22.4` | `x86_64` | GNU internationalization tools and libintl | [packages/gettext-0.22.4-x86_64.imuxpkg](packages/gettext-0.22.4-x86_64.imuxpkg) |
| `git` | `2.43.0` | `x86_64` | Distributed version control system | [GitHub Release](https://github.com/imux64/bin-ports/releases/download/v2026.12.24/git-2.43.0-x86_64.imuxpkg) |
| `glib` | `2.90.3` | `x86_64` |  | [packages/glib-2.90.3-x86_64.imuxpkg](packages/glib-2.90.3-x86_64.imuxpkg) |
| `gmp` | `6.3.0` | `x86_64` | GNU multiple precision arithmetic library | [packages/gmp-6.3.0-x86_64.imuxpkg](packages/gmp-6.3.0-x86_64.imuxpkg) |
| `gobject-introspection` | `1.86.0` | `x86_64` |  | [packages/gobject-introspection-1.86.0-x86_64.imuxpkg](packages/gobject-introspection-1.86.0-x86_64.imuxpkg) |
| `gperf` | `3.1` | `x86_64` | Perfect hash function generator | [packages/gperf-3.1-x86_64.imuxpkg](packages/gperf-3.1-x86_64.imuxpkg) |
| `grep` | `3.11` | `x86_64` | Searches files for lines matching a pattern | [packages/grep-3.11-x86_64.imuxpkg](packages/grep-3.11-x86_64.imuxpkg) |
| `grub` | `2.16` | `x86_64` | GNU GRand Unified Bootloader for BIOS and x86_64 UEFI systems | [packages/grub-2.16-x86_64.imuxpkg](packages/grub-2.16-x86_64.imuxpkg) |
| `gzip` | `1.13` | `x86_64` | GNU compression utility | [packages/gzip-1.13-x86_64.imuxpkg](packages/gzip-1.13-x86_64.imuxpkg) |
| `inetutils` | `2.5` | `x86_64` | Network utilities: ping, hostname, ftp, telnet, ... | [packages/inetutils-2.5-x86_64.imuxpkg](packages/inetutils-2.5-x86_64.imuxpkg) |
| `iproute2` | `6.18.0` | `x86_64` | Linux IP routing and traffic-control utilities | [packages/iproute2-6.18.0-x86_64.imuxpkg](packages/iproute2-6.18.0-x86_64.imuxpkg) |
| `iw` | `6.17` | `x86_64` | Command-line configuration tool for nl80211 wireless devices | [packages/iw-6.17-x86_64.imuxpkg](packages/iw-6.17-x86_64.imuxpkg) |
| `kmod` | `34` | `x86_64` | Linux kernel module management tools and libraries | [packages/kmod-34-x86_64.imuxpkg](packages/kmod-34-x86_64.imuxpkg) |
| `less` | `643` | `x86_64` | Terminal pager program | [packages/less-643-x86_64.imuxpkg](packages/less-643-x86_64.imuxpkg) |
| `libICE` | `1.1.2` | `x86_64` | X11 Inter-Client Exchange library | [packages/libICE-1.1.2-x86_64.imuxpkg](packages/libICE-1.1.2-x86_64.imuxpkg) |
| `libSM` | `1.2.6` | `x86_64` | X11 Session Management library | [packages/libSM-1.2.6-x86_64.imuxpkg](packages/libSM-1.2.6-x86_64.imuxpkg) |
| `libX11` | `1.8.7` | `x86_64` | Xlib client library | [packages/libX11-1.8.7-x86_64.imuxpkg](packages/libX11-1.8.7-x86_64.imuxpkg) |
| `libXau` | `1.0.11` | `x86_64` | X authorization library | [packages/libXau-1.0.11-x86_64.imuxpkg](packages/libXau-1.0.11-x86_64.imuxpkg) |
| `libXaw` | `1.0.16` | `x86_64` | X11 Athena Widgets library | [packages/libXaw-1.0.16-x86_64.imuxpkg](packages/libXaw-1.0.16-x86_64.imuxpkg) |
| `libXcomposite` | `0.4.7` | `x86_64` | X Composite extension library | [packages/libXcomposite-0.4.7-x86_64.imuxpkg](packages/libXcomposite-0.4.7-x86_64.imuxpkg) |
| `libXcursor` | `1.2.3` | `x86_64` | Client-side cursor loading library for X | [packages/libXcursor-1.2.3-x86_64.imuxpkg](packages/libXcursor-1.2.3-x86_64.imuxpkg) |
| `libXdamage` | `1.1.7` | `x86_64` | X11 Damage extension library | [packages/libXdamage-1.1.7-x86_64.imuxpkg](packages/libXdamage-1.1.7-x86_64.imuxpkg) |
| `libXdmcp` | `1.1.5` | `x86_64` | X display manager control protocol library | [packages/libXdmcp-1.1.5-x86_64.imuxpkg](packages/libXdmcp-1.1.5-x86_64.imuxpkg) |
| `libXext` | `1.3.7` | `x86_64` | X11 miscellaneous extensions library | [packages/libXext-1.3.7-x86_64.imuxpkg](packages/libXext-1.3.7-x86_64.imuxpkg) |
| `libXfixes` | `6.0.2` | `x86_64` | X11 Fixes extension library | [packages/libXfixes-6.0.2-x86_64.imuxpkg](packages/libXfixes-6.0.2-x86_64.imuxpkg) |
| `libXfont2` | `2.0.10` | `x86_64` | X11 font rasterisation library | [packages/libXfont2-2.0.10-x86_64.imuxpkg](packages/libXfont2-2.0.10-x86_64.imuxpkg) |
| `libXft` | `2.3.9` | `x86_64` | X11 font rendering library | [packages/libXft-2.3.9-x86_64.imuxpkg](packages/libXft-2.3.9-x86_64.imuxpkg) |
| `libXi` | `1.8.4` | `x86_64` | X Input Extension library | [packages/libXi-1.8.4-x86_64.imuxpkg](packages/libXi-1.8.4-x86_64.imuxpkg) |
| `libXinerama` | `1.1.6` | `x86_64` | X11 Xinerama extension library | [packages/libXinerama-1.1.6-x86_64.imuxpkg](packages/libXinerama-1.1.6-x86_64.imuxpkg) |
| `libXmu` | `1.3.1` | `x86_64` | X11 miscellaneous utility library | [packages/libXmu-1.3.1-x86_64.imuxpkg](packages/libXmu-1.3.1-x86_64.imuxpkg) |
| `libXpm` | `3.5.19` | `x86_64` | X11 Pixmap image library | [packages/libXpm-3.5.19-x86_64.imuxpkg](packages/libXpm-3.5.19-x86_64.imuxpkg) |
| `libXrandr` | `1.5.5` | `x86_64` | X11 Resize, Rotate and Reflection extension library | [packages/libXrandr-1.5.5-x86_64.imuxpkg](packages/libXrandr-1.5.5-x86_64.imuxpkg) |
| `libXrender` | `0.9.13` | `x86_64` | X Rendering Extension client library | [packages/libXrender-0.9.13-x86_64.imuxpkg](packages/libXrender-0.9.13-x86_64.imuxpkg) |
| `libXres` | `1.2.3` | `x86_64` |  | [packages/libXres-1.2.3-x86_64.imuxpkg](packages/libXres-1.2.3-x86_64.imuxpkg) |
| `libXt` | `1.3.1` | `x86_64` | X11 Toolkit Intrinsics library | [packages/libXt-1.3.1-x86_64.imuxpkg](packages/libXt-1.3.1-x86_64.imuxpkg) |
| `libXv` | `1.0.13` | `x86_64` | X11 Video Extension library | [packages/libXv-1.0.13-x86_64.imuxpkg](packages/libXv-1.0.13-x86_64.imuxpkg) |
| `libXxf86vm` | `1.1.7` | `x86_64` | X11 XFree86 Video Mode Extension library | [packages/libXxf86vm-1.1.7-x86_64.imuxpkg](packages/libXxf86vm-1.1.7-x86_64.imuxpkg) |
| `libcap` | `2.69` | `x86_64` | POSIX capabilities library | [packages/libcap-2.69-x86_64.imuxpkg](packages/libcap-2.69-x86_64.imuxpkg) |
| `libdrm` | `2.4.134` | `x86_64` | Userspace interface to Linux Direct Rendering Manager | [packages/libdrm-2.4.134-x86_64.imuxpkg](packages/libdrm-2.4.134-x86_64.imuxpkg) |
| `libepoxy` | `1.5.10` | `x86_64` |  | [packages/libepoxy-1.5.10-x86_64.imuxpkg](packages/libepoxy-1.5.10-x86_64.imuxpkg) |
| `libevdev` | `1.14.0` | `x86_64` |  | [packages/libevdev-1.14.0-x86_64.imuxpkg](packages/libevdev-1.14.0-x86_64.imuxpkg) |
| `libffi` | `3.4.6` | `x86_64` | Portable foreign-function interface library | [packages/libffi-3.4.6-x86_64.imuxpkg](packages/libffi-3.4.6-x86_64.imuxpkg) |
| `libfontenc` | `1.1.10` | `x86_64` | X11 font encoding library | [packages/libfontenc-1.1.10-x86_64.imuxpkg](packages/libfontenc-1.1.10-x86_64.imuxpkg) |
| `libglvnd` | `1.7.0` | `x86_64` | The GL Vendor-Neutral Dispatch library | [packages/libglvnd-1.7.0-x86_64.imuxpkg](packages/libglvnd-1.7.0-x86_64.imuxpkg) |
| `libinput` | `1.33.1` | `x86_64` |  | [packages/libinput-1.33.1-x86_64.imuxpkg](packages/libinput-1.33.1-x86_64.imuxpkg) |
| `libnl3` | `3.12.0` | `x86_64` | Netlink Protocol Library Suite | [packages/libnl3-3.12.0-x86_64.imuxpkg](packages/libnl3-3.12.0-x86_64.imuxpkg) |
| `libpciaccess` | `0.19` | `x86_64` | X11 PCI access library | [packages/libpciaccess-0.19-x86_64.imuxpkg](packages/libpciaccess-0.19-x86_64.imuxpkg) |
| `libpng` | `1.6.42` | `x86_64` | Official PNG reference library | [packages/libpng-1.6.42-x86_64.imuxpkg](packages/libpng-1.6.42-x86_64.imuxpkg) |
| `libpthread-stubs` | `0.5` | `x86_64` | Pthread stubs needed by libxcb | [packages/libpthread-stubs-0.5-x86_64.imuxpkg](packages/libpthread-stubs-0.5-x86_64.imuxpkg) |
| `libtool` | `2.4.7` | `x86_64` | Generic library support script | [packages/libtool-2.4.7-x86_64.imuxpkg](packages/libtool-2.4.7-x86_64.imuxpkg) |
| `libusb` | `1.0.30` | `x86_64` | Userspace USB device access library | [packages/libusb-1.0.30-x86_64.imuxpkg](packages/libusb-1.0.30-x86_64.imuxpkg) |
| `libxcb` | `1.16` | `x86_64` | X protocol C binding | [packages/libxcb-1.16-x86_64.imuxpkg](packages/libxcb-1.16-x86_64.imuxpkg) |
| `libxcrypt` | `4.4.38` | `x86_64` | Extended crypt library with password hashing APIs | [packages/libxcrypt-4.4.38-x86_64.imuxpkg](packages/libxcrypt-4.4.38-x86_64.imuxpkg) |
| `libxcvt` | `0.1.3` | `x86_64` | VESA Coordinated Video Timing library | [packages/libxcvt-0.1.3-x86_64.imuxpkg](packages/libxcvt-0.1.3-x86_64.imuxpkg) |
| `libxkbcommon` | `1.13.3` | `x86_64` |  | [packages/libxkbcommon-1.13.3-x86_64.imuxpkg](packages/libxkbcommon-1.13.3-x86_64.imuxpkg) |
| `libxkbfile` | `1.2.0` | `x86_64` | X11 keyboard configuration file library | [packages/libxkbfile-1.2.0-x86_64.imuxpkg](packages/libxkbfile-1.2.0-x86_64.imuxpkg) |
| `libxshmfence` | `1.3.3` | `x86_64` |  | [packages/libxshmfence-1.3.3-x86_64.imuxpkg](packages/libxshmfence-1.3.3-x86_64.imuxpkg) |
| `m4` | `1.4.19` | `x86_64` | GNU macro processor | [packages/m4-1.4.19-x86_64.imuxpkg](packages/m4-1.4.19-x86_64.imuxpkg) |
| `make` | `4.4.1` | `x86_64` | Tool that controls generation of executables from sources | [packages/make-4.4.1-x86_64.imuxpkg](packages/make-4.4.1-x86_64.imuxpkg) |
| `mesa` | `25.2.8` | `x86_64` | OpenGL libraries and graphics drivers | [packages/mesa-25.2.8-x86_64.imuxpkg](packages/mesa-25.2.8-x86_64.imuxpkg) |
| `meson` | `1.12.1` | `x86_64` | High-level build system written in Python | [packages/meson-1.12.1-x86_64.imuxpkg](packages/meson-1.12.1-x86_64.imuxpkg) |
| `mpc` | `1.3.1` | `x86_64` | Multiple-precision complex number library | [packages/mpc-1.3.1-x86_64.imuxpkg](packages/mpc-1.3.1-x86_64.imuxpkg) |
| `mpfr` | `4.2.1` | `x86_64` | Multiple-precision floating-point library | [packages/mpfr-4.2.1-x86_64.imuxpkg](packages/mpfr-4.2.1-x86_64.imuxpkg) |
| `mtdev` | `1.1.7` | `x86_64` |  | [packages/mtdev-1.1.7-x86_64.imuxpkg](packages/mtdev-1.1.7-x86_64.imuxpkg) |
| `nano` | `7.2` | `x86_64` | Small, friendly text editor | [packages/nano-7.2-x86_64.imuxpkg](packages/nano-7.2-x86_64.imuxpkg) |
| `ncurses` | `6.4` | `x86_64` | Terminal-independent text UI library (wide-char build) | [packages/ncurses-6.4-x86_64.imuxpkg](packages/ncurses-6.4-x86_64.imuxpkg) |
| `ninja` | `1.11.1` | `x86_64` | Small, fast build system | [packages/ninja-1.11.1-x86_64.imuxpkg](packages/ninja-1.11.1-x86_64.imuxpkg) |
| `openssl` | `3.2.1` | `x86_64` | TLS/SSL toolkit and general-purpose crypto library | [packages/openssl-3.2.1-x86_64.imuxpkg](packages/openssl-3.2.1-x86_64.imuxpkg) |
| `parted` | `3.8` | `x86_64` |  | [packages/parted-3.8-x86_64.imuxpkg](packages/parted-3.8-x86_64.imuxpkg) |
| `pcre2` | `10.50` | `x86_64` |  | [packages/pcre2-10.50-x86_64.imuxpkg](packages/pcre2-10.50-x86_64.imuxpkg) |
| `perl` | `5.38.2` | `x86_64` | The Perl scripting language | [packages/perl-5.38.2-x86_64.imuxpkg](packages/perl-5.38.2-x86_64.imuxpkg) |
| `pixman` | `0.46.4` | `x86_64` | Low-level pixel manipulation library | [packages/pixman-0.46.4-x86_64.imuxpkg](packages/pixman-0.46.4-x86_64.imuxpkg) |
| `pkgconf` | `2.1.0` | `x86_64` | Compiler and linker flag helper (pkg-config replacement) | [packages/pkgconf-2.1.0-x86_64.imuxpkg](packages/pkgconf-2.1.0-x86_64.imuxpkg) |
| `procps-ng` | `4.0.4` | `x86_64` | Utilities for browsing /proc (ps, top, free, ...) | [packages/procps-ng-4.0.4-x86_64.imuxpkg](packages/procps-ng-4.0.4-x86_64.imuxpkg) |
| `python` | `3.12.2` | `x86_64` | The Python programming language | [GitHub Release](https://github.com/imux64/bin-ports/releases/download/v2026.12.24/python-3.12.2-x86_64.imuxpkg) |
| `python3` | `3.14.10` | `x86_64` | Python programming language runtime | [GitHub Release](https://github.com/imux64/bin-ports/releases/download/v2026.12.24/python3-3.14.10-x86_64.imuxpkg) |
| `readline` | `8.2` | `x86_64` | Command line editing library | [packages/readline-8.2-x86_64.imuxpkg](packages/readline-8.2-x86_64.imuxpkg) |
| `rsync` | `3.2.7` | `x86_64` | Fast incremental file transfer | [packages/rsync-3.2.7-x86_64.imuxpkg](packages/rsync-3.2.7-x86_64.imuxpkg) |
| `scdoc` | `1.11.4` | `x86_64` | Tool for generating roff manual pages | [packages/scdoc-1.11.4-x86_64.imuxpkg](packages/scdoc-1.11.4-x86_64.imuxpkg) |
| `sed` | `4.9` | `x86_64` | Stream editor for filtering and transforming text | [packages/sed-4.9-x86_64.imuxpkg](packages/sed-4.9-x86_64.imuxpkg) |
| `shadow` | `4.20.5` | `x86_64` | Password and user account management utilities | [packages/shadow-4.20.5-x86_64.imuxpkg](packages/shadow-4.20.5-x86_64.imuxpkg) |
| `sqlite` | `3.45.1` | `x86_64` | Self-contained SQL database engine | [packages/sqlite-3.45.1-x86_64.imuxpkg](packages/sqlite-3.45.1-x86_64.imuxpkg) |
| `squashfs-tools` | `4.7.5` | `x86_64` | Tools for creating and extracting SquashFS images | [packages/squashfs-tools-4.7.5-x86_64.imuxpkg](packages/squashfs-tools-4.7.5-x86_64.imuxpkg) |
| `sysvinit` | `3.18` | `x86_64` | System V init, shutdown, reboot and runlevel utilities | [packages/sysvinit-3.18-x86_64.imuxpkg](packages/sysvinit-3.18-x86_64.imuxpkg) |
| `tar` | `1.35` | `x86_64` | GNU tape archiver | [packages/tar-1.35-x86_64.imuxpkg](packages/tar-1.35-x86_64.imuxpkg) |
| `texinfo` | `7.3` | `x86_64` | GNU documentation system (info, makeinfo) | [packages/texinfo-7.3-x86_64.imuxpkg](packages/texinfo-7.3-x86_64.imuxpkg) |
| `tzdata` | `2026f` | `x86_64` | IANA time zone database and utilities | [packages/tzdata-2026f-x86_64.imuxpkg](packages/tzdata-2026f-x86_64.imuxpkg) |
| `util-linux` | `2.39.3` | `x86_64` | Essential system utilities (mount, lsblk, fdisk, ...) | [packages/util-linux-2.39.3-x86_64.imuxpkg](packages/util-linux-2.39.3-x86_64.imuxpkg) |
| `vim` | `9.2.1559` | `x86_64` | Highly configurable text editor | [packages/vim-9.2.1559-x86_64.imuxpkg](packages/vim-9.2.1559-x86_64.imuxpkg) |
| `wireless-regdb` | `2026.09.03` | `x86_64` | Regulatory database used by Linux wireless drivers | [packages/wireless-regdb-2026.09.03-x86_64.imuxpkg](packages/wireless-regdb-2026.09.03-x86_64.imuxpkg) |
| `wpa_supplicant` | `2.12.2` | `x86_64` | WPA/WPA2/IEEE 802.1X supplicant for wireless networks | [packages/wpa_supplicant-2.12.2-x86_64.imuxpkg](packages/wpa_supplicant-2.12.2-x86_64.imuxpkg) |
| `xauth` | `1.1.5` | `x86_64` |  | [packages/xauth-1.1.5-x86_64.imuxpkg](packages/xauth-1.1.5-x86_64.imuxpkg) |
| `xbitmaps` | `1.1.4` | `x86_64` |  | [packages/xbitmaps-1.1.4-x86_64.imuxpkg](packages/xbitmaps-1.1.4-x86_64.imuxpkg) |
| `xcb-proto` | `1.16.0` | `x86_64` | XML protocol descriptions for XCB | [packages/xcb-proto-1.16.0-x86_64.imuxpkg](packages/xcb-proto-1.16.0-x86_64.imuxpkg) |
| `xcb-proto` | `1.17.0` | `x86_64` | XML protocol descriptions for XCB | [packages/xcb-proto-1.17.0-x86_64.imuxpkg](packages/xcb-proto-1.17.0-x86_64.imuxpkg) |
| `xclipboard` | `1.1.6` | `x86_64` |  | [packages/xclipboard-1.1.6-x86_64.imuxpkg](packages/xclipboard-1.1.6-x86_64.imuxpkg) |
| `xclock` | `1.2.1` | `x86_64` |  | [packages/xclock-1.2.1-x86_64.imuxpkg](packages/xclock-1.2.1-x86_64.imuxpkg) |
| `xev` | `1.2.7` | `x86_64` |  | [packages/xev-1.2.7-x86_64.imuxpkg](packages/xev-1.2.7-x86_64.imuxpkg) |
| `xeyes` | `1.3.1` | `x86_64` |  | [packages/xeyes-1.3.1-x86_64.imuxpkg](packages/xeyes-1.3.1-x86_64.imuxpkg) |
| `xf86-input-evdev` | `2.11.0` | `x86_64` |  | [packages/xf86-input-evdev-2.11.0-x86_64.imuxpkg](packages/xf86-input-evdev-2.11.0-x86_64.imuxpkg) |
| `xf86-input-libinput` | `1.5.0` | `x86_64` |  | [packages/xf86-input-libinput-1.5.0-x86_64.imuxpkg](packages/xf86-input-libinput-1.5.0-x86_64.imuxpkg) |
| `xf86-video-intel` | `2.99.917.939` | `x86_64` |  | [packages/xf86-video-intel-2.99.917.939-x86_64.imuxpkg](packages/xf86-video-intel-2.99.917.939-x86_64.imuxpkg) |
| `xhost` | `1.0.10` | `x86_64` |  | [packages/xhost-1.0.10-x86_64.imuxpkg](packages/xhost-1.0.10-x86_64.imuxpkg) |
| `xinit` | `1.4.4` | `x86_64` |  | [packages/xinit-1.4.4-x86_64.imuxpkg](packages/xinit-1.4.4-x86_64.imuxpkg) |
| `xinput` | `1.6.4` | `x86_64` |  | [packages/xinput-1.6.4-x86_64.imuxpkg](packages/xinput-1.6.4-x86_64.imuxpkg) |
| `xkbcomp` | `1.5.0` | `x86_64` | XKB keyboard description compiler | [packages/xkbcomp-1.5.0-x86_64.imuxpkg](packages/xkbcomp-1.5.0-x86_64.imuxpkg) |
| `xkeyboard-config` | `2.49` | `x86_64` | X11 keyboard configuration database | [packages/xkeyboard-config-2.49-x86_64.imuxpkg](packages/xkeyboard-config-2.49-x86_64.imuxpkg) |
| `xkill` | `1.0.7` | `x86_64` |  | [packages/xkill-1.0.7-x86_64.imuxpkg](packages/xkill-1.0.7-x86_64.imuxpkg) |
| `xmessage` | `1.0.7` | `x86_64` |  | [packages/xmessage-1.0.7-x86_64.imuxpkg](packages/xmessage-1.0.7-x86_64.imuxpkg) |
| `xmodmap` | `1.0.12` | `x86_64` |  | [packages/xmodmap-1.0.12-x86_64.imuxpkg](packages/xmodmap-1.0.12-x86_64.imuxpkg) |
| `xorg-server` | `26.1.0` | `x86_64` | X.Org X11 display server | [packages/xorg-server-26.1.0-x86_64.imuxpkg](packages/xorg-server-26.1.0-x86_64.imuxpkg) |
| `xorg-util-macros` | `1.20.2` | `x86_64` | Autoconf macros used by modular X.org packages | [packages/xorg-util-macros-1.20.2-x86_64.imuxpkg](packages/xorg-util-macros-1.20.2-x86_64.imuxpkg) |
| `xorgproto` | `2023.2` | `x86_64` | X.Org protocol headers | [packages/xorgproto-2023.2-x86_64.imuxpkg](packages/xorgproto-2023.2-x86_64.imuxpkg) |
| `xorgproto` | `2026.1` | `x86_64` | X.Org X11 protocol headers | [packages/xorgproto-2026.1-x86_64.imuxpkg](packages/xorgproto-2026.1-x86_64.imuxpkg) |
| `xprop` | `1.2.8` | `x86_64` |  | [packages/xprop-1.2.8-x86_64.imuxpkg](packages/xprop-1.2.8-x86_64.imuxpkg) |
| `xrandr` | `1.5.4` | `x86_64` |  | [packages/xrandr-1.5.4-x86_64.imuxpkg](packages/xrandr-1.5.4-x86_64.imuxpkg) |
| `xset` | `1.2.6` | `x86_64` |  | [packages/xset-1.2.6-x86_64.imuxpkg](packages/xset-1.2.6-x86_64.imuxpkg) |
| `xsetroot` | `1.1.4` | `x86_64` |  | [packages/xsetroot-1.1.4-x86_64.imuxpkg](packages/xsetroot-1.1.4-x86_64.imuxpkg) |
| `xterm` | `415` | `x86_64` |  | [packages/xterm-415-x86_64.imuxpkg](packages/xterm-415-x86_64.imuxpkg) |
| `xtrans` | `1.5.0` | `x86_64` | X transport library | [packages/xtrans-1.5.0-x86_64.imuxpkg](packages/xtrans-1.5.0-x86_64.imuxpkg) |
| `xtrans` | `1.6.0` | `x86_64` |  | [packages/xtrans-1.6.0-x86_64.imuxpkg](packages/xtrans-1.6.0-x86_64.imuxpkg) |
| `xvinfo` | `1.1.6` | `x86_64` |  | [packages/xvinfo-1.1.6-x86_64.imuxpkg](packages/xvinfo-1.1.6-x86_64.imuxpkg) |
| `xwininfo` | `1.1.6` | `x86_64` |  | [packages/xwininfo-1.1.6-x86_64.imuxpkg](packages/xwininfo-1.1.6-x86_64.imuxpkg) |
| `xz` | `5.4.6` | `x86_64` | XZ/LZMA compression tools and library | [packages/xz-5.4.6-x86_64.imuxpkg](packages/xz-5.4.6-x86_64.imuxpkg) |
| `zlib` | `1.3.1` | `x86_64` | Compression library implementing deflate | [packages/zlib-1.3.1-x86_64.imuxpkg](packages/zlib-1.3.1-x86_64.imuxpkg) |
| `zstd` | `1.5.5` | `x86_64` | Fast real-time compression algorithm | [packages/zstd-1.5.5-x86_64.imuxpkg](packages/zstd-1.5.5-x86_64.imuxpkg) |

---

IMUX Linux — official x86_64 binary package repository.
