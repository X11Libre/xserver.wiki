We released the stable version of our 25.1 series as [25.1.6](https://github.com/X11Libre/xserver/releases/tag/xlibre-xserver-25.1.6) on Jun 5, 2026. Please see the announcement at [XLibre's first anniversary, Xserver version 25.1.6 stabilized, 25.0.0.22 and 25.1.6 released containing security fixes · X11Libre · Discussion #513](https://github.com/orgs/X11Libre/discussions/513). This document is final as of Jun 6, 2026, besides corrections.


## New Features


### Added Support for seatd

[seatd](https://sr.ht/~kennylevinsen/seatd) is a minimal seat management daemon, and libseat is a universal seat management library for Linux and FreeBSD. It provides a systemd-free alternative for seat management. Libseat also supports the logind daemon alongside its own seatd.

We upstreamed the patches the Devuan devs made to the X.Org Server and now seatd is supported by the XLibre Xserver too.

Reference: [Add seatd/libseat support · Issue #202 · X11Libre/xserver](https://github.com/X11Libre/xserver/issues/202)


### Improved Support for the Proprietary Nvidia Drivers

The XLibre Xserver 25.0 series already supports the Nvidia v570 and newer drivers. Since version 25.0.0.16, you can just use these drivers without configuring the Xserver `ServerFlags` to `IgnoreABI`.

In the new 25.1 series, we added optional support for the legacy proprietary Nvidia drivers v340, v390, and v470 too. To generally enable it, you have to pass the `legacy_nvidia_padding` flag to the Xserver build to re-add a struct field that is long gone. As a consequence, you may need to recompile other XLibre DDX drivers as well. No fear, your distribution of choice will very likely take care of this. For the support of the Nvidia v340 driver, you'll also have to pass the `legacy_nvidia_340x` build time option, which readds two internal functions used by this driver. Again, these steps are optional and only needed for the legacy Nvidia drivers.

For those interested in using the legacy proprietary Nvidia drivers on Linux, we recommend having a look at [the patches to newer Linux kernels](https://aur.archlinux.org/packages?O=0&SeB=nd&K=nvidia+dkms) living in the Arch Linux User Repository (AUR). These patches are also available in the third-party [XLibre Overlay for Gentoo](https://github.com/X11Libre/ports-gentoo) and [ONykyf/nvidia-340-390-470-slackbuilds](https://github.com/ONykyf/nvidia-340-390-470-slackbuilds) repositories.

Besides all that, we also enabled glamor with modesetting on Nvidia cards.

References:

* [Readd support for proprietary Nvidia driver v340 · Issue #1330 · X11Libre/xserver](https://github.com/X11Libre/xserver/issues/1330)
* [Fix support for proprietary Nvidia driver v390 · Issue #311 · X11Libre/xserver](https://github.com/X11Libre/xserver/issues/311)
* [Fix support for proprietary Nvidia driver v470 · Issue #310 · X11Libre/xserver](https://github.com/X11Libre/xserver/issues/310)
* [Fix support for proprietary Nvidia driver v57x · Issue #158 · X11Libre/xserver](https://github.com/X11Libre/xserver/issues/158)
* [glamor: enable glamor with modesetting on Nvidia by stefan11111 · Pull Request #373 · X11Libre/xserver](https://github.com/X11Libre/xserver/pull/373)
* [Implicitly ignore ABI when using the Nvidia proprietary DDX driver · Issue #1720 · X11Libre/xserver](https://github.com/X11Libre/xserver/issues/1720)


### Bring back Xfbdev

Xfbdev is a kdrive-based generic framebuffer Xserver for Linux. Its main purpose is providing an X server on embedded or otherwise resource-restricted systems. Xfbdev uses the framebuffer provided by the Linux framebuffer device and therefore doesn't need any particular drivers.

Reference: [Bring back Xfbdev · Issue #19 · X11Libre/xserver](https://github.com/X11Libre/xserver/issues/19)


### Infrastructure Improvements and Platform Support

* [Check for availability of the udev library at build time #478](https://github.com/X11Libre/xserver/issues/478)
* [sdk: install xlibre-server.pc in addition to xorg-server.pc #1591](https://github.com/X11Libre/xserver/pull/1591)
* [glx: include: meson\_options.txt: Allow disabling DRI glx backends by stefan11111 · Pull Request #1661 · X11Libre/xserver](https://github.com/X11Libre/xserver/pull/1661)
* [Add Cygwin support #1590](https://github.com/X11Libre/xserver/pull/1590)
* CI: added DragonFLy BSD, FreeBSD, NetBSD, Win32 (mingw32) and Cygwin (x86-64) builds
  * [Add DragonFly BSD to the Xserver CI build pipeline · Issue #945 · X11Libre/xserver](https://github.com/X11Libre/xserver/issues/945)
  * [.github: add FreeBSD build by metux · Pull Request #544 · X11Libre/xserver](https://github.com/X11Libre/xserver/pull/544)
  * [Add NetBSD to the Xserver CI build pipeline #936](https://github.com/X11Libre/xserver/issues/936)
  * [CI: add windows / mingw support #479](https://github.com/X11Libre/xserver/pull/479)
  * [CI: add Cygwin support #1590](https://github.com/X11Libre/xserver/pull/1590)
* CI: build with `-Werror` on DragonFly BSD, FreeBSD, NetBSD, mingw32, and Ubuntu
  * [.github: enable -Werror on Dragonfly BSD #1647](https://github.com/X11Libre/xserver/pull/1647)
  * [.github: enable -Werror on FreeBSD #1646](https://github.com/X11Libre/xserver/pull/1646)
  * [.gitub: add NetBSD 10.1 build #1670](https://github.com/X11Libre/xserver/pull/1670)
  * [.github: enable -Werror on mingw32 #1648](https://github.com/X11Libre/xserver/pull/1648)
  * [.github: enable -Werror on Ubuntu #1600](https://github.com/X11Libre/xserver/pull/1600)
* various WIN32/MINGW build fixes
* building all drivers in CI (except NetBSD-only wsfb)
* mirror our build dependencies on GitHub
* enabled tests on CI builds


### More Features

* [Add per-monitor DPI property · Issue #208 · X11Libre/xserver](https://github.com/X11Libre/xserver/issues/208)
* [hw/xfree86/parser: Refactor InputClass/OutputClass matching code and allow regular expressions by ONykyf · Pull Request #440 · X11Libre/xserver](https://github.com/X11Libre/xserver/pull/440)
* [Run-time configurable module search paths for Nvidia and others by ONykyf · Pull Request #658 · X11Libre/xserver](https://github.com/X11Libre/xserver/pull/658)


## Bug Fixes

* various bugfixes (also in 25.0.x)
* modesetting: fixed cursor size probing
* fbdev module fixes and improved probing


## Code Cleanups

* xfree86: cleaned more unused exported SDK functions
* incorporated xtrans and heavily trimmed it down
* replaced XACE hooks by simple callbacks
* many, many code cleanups again (eg. reducing ifdef-zoo)
* simplified (most of) reply send pathes to new rpcbuf helpers
* added x_rpcbuf_t for easier RPC reply payload assembly -- now used in most places
* simplified huge part of the request handlers, eg. macros for common simple things
* incorporate and radically simplify (formerly external) Xtrans
* several fixes of code quality alerts
* various WIN32/MINGW build fixes
* compile-time asserts for reply struct size checking
* moved in-tree drivers to separate directories (video vs input), and moved meson logic there
* several CI improvements, eg. garbage collection on old build jobs
* inlined many SProc*() functions, simplifying request parsing
* cleaned lots of int-signess issues
* simplified lots of Xinerama-related code pathes
* simplified screen interation by lambda-esque macros
* simplified Xkb code flow
* move more extensions to use screen hooks instead of wrapping screen procs directly
* various code formatting cleanups and using C99 style declarations
* simplifications ins reply/event write paths
* dropped lots of dead code


## Deprecations and Removals

* [xfree86: dga: drop support for old DGA 1.0 protocol by metux · Pull Request #842 · X11Libre/xserver](https://github.com/X11Libre/xserver/pull/842)
* [Drop server generations · X11Libre · Discussion #424](https://github.com/orgs/X11Libre/discussions/424)

## Documentation Updates

* [Add mission statement and other good things to the README · Issue #148 · X11Libre/misc](https://github.com/X11Libre/misc/issues/148)
* [Add a Compatibility page to the wiki · Issue #436 · X11Libre/xserver](https://github.com/X11Libre/xserver/issues/436)
* [Add overview of the distributions supporting XLibre to the wiki · Issue #301 · X11Libre/xserver](https://github.com/X11Libre/xserver/issues/301)
* Improved Xi documentation [`d71ca037`](https://github.com/X11Libre/xserver/commit/d71ca0375698cfdcd3c93463fa5d9f5180c4eb88)


## Organizational Changes

* [Use Semantic Versioning instead of 25.0.x.x · Issue #646 · X11Libre/xserver](https://github.com/X11Libre/xserver/issues/646)
* [Rename maint-25.0 branch to release/25.0 · Issue #1722 · X11Libre/xserver](https://github.com/X11Libre/xserver/issues/1722)

## XLibre Drivers

The XLibre drivers have their own release cycles. Nevertheless we like to mention noteworthy changes since the last XLibre Xserver 25.0.0.0 release.

* Adoption of [X11Libre/xf86-video-openchrome](https://github.com/X11Libre/xf86-video-openchrome)
* [Adopt the SCFB and eGalax drivers · Issue #447 · X11Libre/misc](https://github.com/X11Libre/misc/issues/447#issuecomment-3697231369)
* [Release all XLibre drivers as version 25.0.0 · Issue #442 · X11Libre/misc](https://github.com/X11Libre/misc/issues/442)
* armsoc [README: retire the driver · X11Libre/xf86-video-armsoc@2ad1472](https://github.com/X11Libre/xf86-video-armsoc/commit/2ad14728c069c391fba12f1f6a4fb5e020d030ac)

## Further Comments

If you compile XLibre yourself, you may also want to see [XLibre Xserver 25.1.0 released, first beta of the 25.1 series · X11Libre/packaging · Discussion #59](https://github.com/X11Libre/packaging/discussions/59).