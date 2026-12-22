This page documents the changes in the XLibre Xserver 25.3 series and its accompanying drivers. This document is currently in **DRAFT status**.

We released 25.3.0 on 2026-12-21 as the first beta of the 25.3 series. We expect two more beta releases, 25.3.1 and 25.3.2, before the first stable release, tentatively planned as version 25.3.3. This document will also be finalized with the first stable release.

## New Features

### DRI3 1.4 Explicit Synchronization

We implemented the missing bits of the DRI3 1.4 and Present 1.4 protocol extensions in the XLibre Xserver. With explicit synchronization, X11 clients and the Xserver can now coordinate when graphics buffers are ready to be displayed and when they can be reused.

We also backported explicit synchronization to our stable XLibre Xserver series with versions 25.0.0.27, 25.1.12, and 25.2.4.

Reference: [Add DRI3 1.4 explicit synchronization support to Present, glamor and modesetting · Issue #4209 · X11Libre/xserver](https://github.com/X11Libre/xserver/issues/4209).

### DRI3 without Full Hardware Acceleration

We made DRI3 work without full hardware acceleration in the modesetting driver. If you have a GPU with limited video memory or one that doesn't play well with Glamor, you can now use `Option "AccelMethod" "dri3_only"` to have your desktop rendered in software while still allowing applications to make use of GPU acceleration.

Reference: [modesetting: Add DRI3 support to modesetting driver with glamor disabled #1989](https://github.com/X11Libre/xserver/issues/1989).

### HDR Metadata and Colorimetry

We extended the EDID parser to also read the HDR static metadata and colorimetry data blocks provided by the monitor. These contain information about the color spaces, transfer functions, and luminance capabilities of the monitor.

While this doesn't give you HDR output just yet, it provides one of the building blocks needed for it.

References:

* [xfree86: ddc: parse CTA-861-G HDR static metadata + colorimetry data blocks #3216](https://github.com/X11Libre/xserver/pull/3216)
* [X11Libre/iris-proto: IRIS (color management and HDR) protocol extension](https://github.com/X11Libre/iris-proto)

### Xnamespace Protocol Extension

Until now, Xnamespaces had to be configured at Xserver startup. We added a protocol extension allowing privileged X11 clients to create, configure, and remove namespaces at runtime.

This allows desktop environments and container runtimes to provision Xnamespaces as needed. Transient namespaces can also be removed automatically once their last client disconnects.

The protocol is still in the draft stage.

References:

* [Ideas on XNamespace. #440](https://github.com/orgs/X11Libre/discussions/440)
* [Xnamespace protocol extension (prototype) #3103](https://github.com/X11Libre/xserver/pull/3103)
* [Xext/namespace: fix startup allocation crashes and runtime virtual root memory leak #3514](https://github.com/X11Libre/xserver/pull/3514)

### XFixes 6.1

We incorporated the XFixes 6.1 protocol extension from the X.Org Server. It allows privileged X11 clients to request that the Xserver terminates when they disconnect. This is particularly useful for screen lockers, as their unexpected termination could otherwise leave the desktop session unlocked.

To make use of this feature, you have to enable `Option "AllowForceTerminate" "true"` in the `ServerFlags` section of your Xserver configuration.

Reference: [Implement XFixes 6.1 #3364](https://github.com/X11Libre/xserver/pull/3364).

### Xsixel

We added a new Xserver based on Xvfb: Xsixel allows you to run X11 applications or even an entire desktop session inside a terminal supporting SIXEL graphics, including over SSH.

Xsixel also supports the SIXEL+ protocol extensions for lossless framebuffer updates, client-side cursor rendering and dynamic screen resizing via RandR.

Reference: [Xsixel puts an X11 desktop in your terminal #4256](https://github.com/X11Libre/xserver/pull/4256).

### Xmodesetting

We added a lightweight alternative to Xorg based on Kdrive that makes use of the kernel's modesetting facilities (DRM/KMS) and supports hardware acceleration via Glamor. Xmodesetting can be particularly useful for embedded systems that don't need the full Xorg driver infrastructure.

Reference: [New X server: Xmodesetting #3695](https://github.com/X11Libre/xserver/pull/3695).

### Infrastructure Improvements and Platform Support

* **CI platform support:** Added build coverage for Gentoo, OpenBSD, Solaris/Illumos, RHEL and GNU/Hurd ([#3132](https://github.com/X11Libre/xserver/pull/3132), [#3140](https://github.com/X11Libre/xserver/pull/3140), [#3152](https://github.com/X11Libre/xserver/pull/3152), [#3172](https://github.com/X11Libre/xserver/pull/3172), [#3179](https://github.com/X11Libre/xserver/pull/3179)).
* **Cross-architecture CI:** Added native build lanes for foreign architectures using QEMU user-mode emulation ([#3491](https://github.com/X11Libre/xserver/pull/3491)).
* **Driver SDK:** Introduced a dedicated Xserver SDK image and moved driver builds into that environment ([#3167](https://github.com/X11Libre/xserver/pull/3167), [#3169](https://github.com/X11Libre/xserver/pull/3170)).
* **Driver ABI:** Added ABI-checking tools to the installed SDK ([#4100](https://github.com/X11Libre/xserver/pull/4100)).
* **Driver coverage:** Expanded CI builds and tests to include Xfake, Xmodesetting and Xsixel ([#4728](https://github.com/X11Libre/xserver/pull/4728), [#4729](https://github.com/X11Libre/xserver/pull/4729), [#4744](https://github.com/X11Libre/xserver/pull/4744)).
* **Build infrastructure:** Introduced reusable, content-addressed dependency images and automated builder image refreshes ([#3180](https://github.com/X11Libre/xserver/pull/3180), [#4773](https://github.com/X11Libre/xserver/pull/4773)).
* **Test infrastructure:** Added Valgrind Memcheck testing and improved test-process failure detection ([#3225](https://github.com/X11Libre/xserver/pull/3225), [#3777](https://github.com/X11Libre/xserver/pull/3777)).
* **Build quality:** Enabled `-Werror` across Solaris, Gentoo and OpenBSD CI builds ([#3196](https://github.com/X11Libre/xserver/pull/3196)).

See also the [complete list of CI PRs assigned to the 25.3.0 milestone](https://github.com/X11Libre/xserver/pulls?q=is%3Apr+is%3Amerged+milestone%3A25.3.0+label%3ACI).

### More Features

* [xserver should correctly set DPI for screens (restore ~pre-2010 behaviour) #276](https://github.com/X11Libre/xserver/issues/276)
* [kdrive: Lift various stuff from Xfbdev into generic kdrive #3688](https://github.com/X11Libre/xserver/pull/3688)
* [xfree86: add in-tree virtual null video driver #4834](https://github.com/X11Libre/xserver/pull/4834)
* [xfree86: add null input driver #1825](https://github.com/X11Libre/xserver/pull/1825)
* [xvfb: Extend -crtcs to accept optional size (N@WxH) #3361](https://github.com/X11Libre/xserver/pull/3361)
* [kdrive: Add support for the DPMS extension #3163](https://github.com/X11Libre/xserver/pull/3163)
* [kdrive,kdrive/fbdev: Respect the user-provided refresh rate #3253](https://github.com/X11Libre/xserver/pull/3253)
* [xquartz/GL: advertise GLX_ARB_create_context and silence deprecation warnings #3219](https://github.com/X11Libre/xserver/pull/3219)

## Security Fixes

Since the release of 25.2.0, we have addressed 21 publicly identified vulnerabilities affecting components of the Xserver. These include fixes for memory corruption, buffer overflows, use-after-free conditions and information disclosure. The applicable fixes have also been backported to earlier XLibre Xserver release series.

### July 2026 Security Advisories

* [CVE-2026-55999: X Server Glamor Font Atlas Heap Buffer Overflow #4891](https://github.com/X11Libre/xserver/issues/4891)
* [CVE-2026-56000: X Server GLX ContextTags Use-After-Free in CommonMakeCurrent() #4892](https://github.com/X11Libre/xserver/issues/4892)

### October 2026 Security Advisories

* [CVE-2026-88812: X Server XKB SetGeometry TextDoodad Double Free #4893](https://github.com/X11Libre/xserver/issues/4893)
* [CVE-2026-93515: X Server Present Extension Cross-Window Notify Use-After-Free #4894](https://github.com/X11Libre/xserver/issues/4894)
* [CVE-2026-93516: X Server XInput Passive Grab Use-After-Free #4895](https://github.com/X11Libre/xserver/issues/4895)
* [CVE-2026-93517: X Server GLX RenderLarge Heap Buffer Overflow #4896](https://github.com/X11Libre/xserver/issues/4896)
* [CVE-2026-93518: X Server XKB ResizeKeyType Numeric Truncation #4897](https://github.com/X11Libre/xserver/issues/4897)
* [CVE-2026-93519: X Server XFixes Pointer Barrier Event List Buffer Overflow #4898](https://github.com/X11Libre/xserver/issues/4898)
* [CVE-2026-93520: X Server XKB ChangeKeycodeRange Heap Out-of-Bounds Write #4899](https://github.com/X11Libre/xserver/issues/4899)
* [CVE-2026-93521: X Server RandR ChangeProviderProperty Heap Buffer Overflow #4900](https://github.com/X11Libre/xserver/issues/4900)
* [CVE-2026-93522: X Server Glamor CopyArea CPU-FBO Heap Buffer Overflow #4901](https://github.com/X11Libre/xserver/issues/4901)
* [CVE-2026-93523: X Server XInput2 PassiveUngrabDevice Modifier Out-of-Bounds Write #4902](https://github.com/X11Libre/xserver/issues/4902)
* [CVE-2026-93524: X Server XKB SetMap Key Width/Action Count Desync Out-of-Bounds Read #4903](https://github.com/X11Libre/xserver/issues/4903)

### November and December 2026 Security Advisories

* [CVE-2026-109091: X Server EDID DS_RANGES Out-Of-Bounds Write #4132](https://github.com/X11Libre/xserver/issues/4132)
* [CVE-2026-109092: X Server XvShmPutImage Shared-Memory Bounds Overflow #4133](https://github.com/X11Libre/xserver/issues/4133)
* [CVE-2026-109093: X Server XTestFakeInput Valuator Stack Out-Of-Bounds Write #4134](https://github.com/X11Libre/xserver/issues/4134)
* [CVE-2026-109095: X Server glamor Xv Image Size Integer Overflow #4136](https://github.com/X11Libre/xserver/issues/4136)
* [CVE-2026-109096: X Server XvPutImage Negative Image Size Length Bypass #4137](https://github.com/X11Libre/xserver/issues/4137)
* [CVE-2026-109903: X Server XvQueryImageAttributes Negative Size Reply #4138](https://github.com/X11Libre/xserver/issues/4138)
* [CVE-2026-50264: X server out-of-bounds heap write in DRI2 #4466](https://github.com/X11Libre/xserver/issues/4466)

In addition to addressing publicly disclosed vulnerabilities, we continued our efforts to improve the security of the Xserver through stricter protocol request validation, improved memory management and the prevention of uninitialized memory disclosure.

See also the [complete list of security-fix PRs assigned to the 25.3.0 milestone](https://github.com/X11Libre/xserver/pulls?q=is%3Apr+is%3Amerged+milestone%3A25.3.0+label%3Asecurity-fix).

## Bug Fixes

Selected significant bug fixes since 25.2.0, including fixes already backported to maintenance releases.

* [Switching resolutions broken with modesetting #3766](https://github.com/X11Libre/xserver/issues/3766)
* [modesetting: fix permanent black screen after a failed EnterVT #3533](https://github.com/X11Libre/xserver/pull/3533)
* [XLibre 25.2.0 segfaults in nouveau_drv.so on Intel/NVIDIA Optimus laptop during startx #3093](https://github.com/X11Libre/xserver/issues/3093)
* [Fix GBM flag checks and fallbacks (scrambled PRIME sink output) #3916](https://github.com/X11Libre/xserver/pull/3916)
* [KDE Taskbar icons are drawn in incorrectly, problem started with changes to glamor/glamor_egl.c #3262](https://github.com/X11Libre/xserver/issues/3262)
* [modesetting on nouveau kernel driver doesn't work correctly #4761](https://github.com/X11Libre/xserver/issues/4761)
* [xfree86: set GPU screen FB/DGA defaults on runtime hotplug #3360](https://github.com/X11Libre/xserver/pull/3360)
* [xfree86: skip platform devices without a busid when scanning PCI #4217](https://github.com/X11Libre/xserver/pull/4217)
* [modesetting: Fix RandR output leasing while TearFree is enabled. #4026](https://github.com/X11Libre/xserver/pull/4026)
* [DRI3 version reporting and syncobj import failures on multi-screen configurations #4207](https://github.com/X11Libre/xserver/issues/4207)
* [xserver crash - segfault when running some program that uses X11 and GLX #1491](https://github.com/X11Libre/xserver/issues/1491)
* [xfree86: close seatd input devices after DisableDevice(), not before #3440](https://github.com/X11Libre/xserver/pull/3440)
* [xdmcp: send the address with the route to the manager first #4742](https://github.com/X11Libre/xserver/pull/4742)
* [Session freezes on Raspberry Pi 4/5 with two monitors when the pointer is near the edge of the second one #4472](https://github.com/X11Libre/xserver/issues/4472)
* [setxkbmap renders XQuartz non-functioning - XQuartz #422](https://github.com/XQuartz/XQuartz/issues/422)
* [glamor: use highp for fill_pos UVs on GLES #4032](https://github.com/X11Libre/xserver/pull/4032)
* [xfree86: don't make a failed GPU screen ScreenInit fatal #3773](https://github.com/X11Libre/xserver/pull/3773)
* [xfree86: platform bus: don't crash on an OutputClass without ModulePath #3921](https://github.com/X11Libre/xserver/pull/3921)
* [modesetting: page flips are retried after permanent errors #4535](https://github.com/X11Libre/xserver/issues/4535)
* [xrandr crashes xlibre-server 25.1.11-r3 (gentoo) running AMD RX580, W6800, Raphael 3x adapter system #4539](https://github.com/X11Libre/xserver/issues/4539)
* [os: a starting server deletes the socket of a running one on 25.x #4794](https://github.com/X11Libre/xserver/issues/4794)
* [Xephyr crashes with GLAMOR when host GLX is unavailable #4276](https://github.com/X11Libre/xserver/issues/4276)
* [xquartz: Stop drawing before handing a frame to xp_frame_draw() #3556](https://github.com/X11Libre/xserver/pull/3556)
* [xquartz: Replace assert() around side-effecting calls with unconditional error handling #3560](https://github.com/X11Libre/xserver/pull/3560)
* [include: compiler.h: restore MIPS port I/O port access (12-year-old bug) #3493](https://github.com/X11Libre/xserver/pull/3493)

See also the [complete list of bug-fix PRs assigned to the 25.3.0 milestone](https://github.com/X11Libre/xserver/pulls?q=is%3Apr+is%3Amerged+milestone%3A25.3.0+label%3Abug-fix).

## Code Cleanups

Selected code cleanups and refactorings since 25.2.0:

* [glx: migrate reply paths to the rpcbuf reply mechanism #3160](https://github.com/X11Libre/xserver/pull/3160)
* [dix: auto-swap typed rpcbuf arrays at send time #4467](https://github.com/X11Libre/xserver/pull/4467)
* [os: split WriteToClient() into exported frontend + internal dixWriteToClient() #3162](https://github.com/X11Libre/xserver/pull/3162)
* [dix: use x_rpcbuf_t for rendering the connection info block #3740](https://github.com/X11Libre/xserver/pull/3740)
* [Xext: move some calls with return on error into macros #2445](https://github.com/X11Libre/xserver/pull/2445)
* [panoramiX: use X_REQUEST_HEAD_*() macros in Xinerama request handlers #3229](https://github.com/X11Libre/xserver/pull/3229)
* Consolidation of native and byte-swapped core protocol request handlers, e.g. [dix: handle swapped SendEvent requests in Proc handler #4457](https://github.com/X11Libre/xserver/pull/4457)
* [dix: add closure parameter to Add(GPU)Screen and ScreenInitProcPtr #3711](https://github.com/X11Libre/xserver/pull/3711)
* [xnest: replace global arrays by devPrivate's #3719](https://github.com/X11Libre/xserver/pull/3719)
* [xext: panoramiX: helpers for checking wether it's enabled/disabled #3398](https://github.com/X11Libre/xserver/pull/3398)
* [dix: use xorg_list saveSet list #1639](https://github.com/X11Libre/xserver/pull/1639)
* [colormap: code refactor for loops and simplify bit shift #2046](https://github.com/X11Libre/xserver/pull/2046)
* [Xext: dpms: dont abuse resources for internal list #1834](https://github.com/X11Libre/xserver/pull/1834)
* [mi: mioverlay: turn overlay functions into dummies #1787](https://github.com/X11Libre/xserver/pull/1787)
* [xfree86: refactor BSD console setup #1865](https://github.com/X11Libre/xserver/pull/1865)
* [xfree86: x86emu: dead-code cleanup #3149](https://github.com/X11Libre/xserver/pull/3149)
* [xfree86: x86emu: drop never-built x87 FPU emulation skeleton #3151](https://github.com/X11Libre/xserver/pull/3151)
* [xfree86: int10: move private definitions out of public header #3503](https://github.com/X11Libre/xserver/pull/3503)
* [include: new header for arch specific membarrier inline functions #3485](https://github.com/X11Libre/xserver/pull/3485)
* [include: compiler.h: drop dead NDS32 support #3452](https://github.com/X11Libre/xserver/pull/3452)
* [treewide: replace min/max macros by non-exported MIN/MAX and deprecate them #1490](https://github.com/X11Libre/xserver/pull/1490)
* [xwin: parentheses around macro argument symbols #2945](https://github.com/X11Libre/xserver/pull/2945)
* [xfree86: use stdbool's 'bool' instead of 'Bool' for local variables #3429](https://github.com/X11Libre/xserver/pull/3429)
* [compiler.h: replace legacy __inline__/__inline with standard C99 inline #3447](https://github.com/X11Libre/xserver/pull/3447)
* [modesetting: track DRM fd ownership explicitly #4542](https://github.com/X11Libre/xserver/pull/4542)

See also the [complete list of code-cleanup PRs assigned to the 25.3.0 milestone](https://github.com/X11Libre/xserver/pulls?q=is%3Apr+is%3Amerged+milestone%3A25.3.0+label%3Acode-cleanup).

## Deprecations and Removals

* [Remove the XF86-BigFont extension #3208](https://github.com/X11Libre/xserver/pull/3208)
* [os: drop Linux abstract-socket support for the local transport #3199](https://github.com/X11Libre/xserver/pull/3199)
* [xfree86: remove $XORGCONFIG environment variable #3437](https://github.com/X11Libre/xserver/pull/3437)
* [xfree86: parser: drop obsolete / dead DRI section #3478](https://github.com/X11Libre/xserver/pull/3478)
* [xfree86: int10: drop obsolete vm86 backend #4052](https://github.com/X11Libre/xserver/pull/4052)
* [meson_options: disable XvMC build by default #3470](https://github.com/X11Libre/xserver/pull/3470)
* [[XORG] Disable font server connections by default #3547](https://github.com/X11Libre/xserver/pull/3547)

## Documentation Updates

* [kdrive/fbdev: Add some config examples to the man page #3088](https://github.com/X11Libre/xserver/pull/3088)
* [man: fix the xorg.conf InputClass and OutputClass text and the module path #4227](https://github.com/X11Libre/xserver/pull/4227)
* [xvfb: Extend -crtcs to accept optional size (N@WxH) #3361](https://github.com/X11Libre/xserver/pull/3361)
* [include: compiler.h: document MMIO_IS_BE and \(SPARC|PPC\)\_MMIO_IS_BE #3480](https://github.com/X11Libre/xserver/pull/3480)
* [include: xf86DDC.h: fix docs for xf86ParseEDID() #4257](https://github.com/X11Libre/xserver/pull/4257)
* [screen: document pixmap callback ownership #4749](https://github.com/X11Libre/xserver/pull/4749)

See also the [complete list of documentation PRs assigned to the 25.3.0 milestone](https://github.com/X11Libre/xserver/pulls?q=is%3Apr+is%3Amerged+milestone%3A25.3.0+label%3Adocumentation).

## Organizational Changes

### Dedicated Vulnerability Tracking

Based on the proposal [A Lightweight XLibre Security Release Process #573](https://github.com/orgs/X11Libre/discussions/573), we have established a dedicated process for tracking vulnerabilities in XLibre. The objective is to make security maintenance more transparent, consistent and accessible without introducing unnecessary administrative overhead.

The process has already been put into practice with the [Tracker: 2026-11 Security fixes #4159](https://github.com/X11Libre/xserver/issues/4159). For downstream distributions and package maintainers, this approach is intended to simplify the assessment of vulnerabilities, the identification of applicable fixes and the preparation of security updates. The process will be further refined based on practical experience and feedback.

## XLibre Drivers

The XLibre drivers have their own release cycles. Nevertheless we like to mention noteworthy changes since the last XLibre Xserver 25.2.0 release.

* DRI3 1.4 and Present 1.4 explicit synchronization in AMDGPU. ([XServer #4181](https://github.com/X11Libre/xserver/pull/4181), [AMDGPU d0f36b4](https://github.com/X11Libre/xf86-video-amdgpu/commit/d0f36b448ca7))
* Improved driver ABI verification infrastructure. ([XServer #4100](https://github.com/X11Libre/xserver/pull/4100), [AMDGPU 10b38e5](https://github.com/X11Libre/xf86-video-amdgpu/commit/10b38e5750c8))
* Improved graphics-driver reliability and compatibility, particularly for AMD, Intel, Nouveau and VMware graphics hardware. ([XServer #3165](https://github.com/X11Libre/xserver/pull/3165), [Nouveau #17](https://github.com/X11Libre/xf86-video-nouveau/pull/17), [VMware #19](https://github.com/X11Libre/xf86-video-vmware/pull/19))
* Improved input-device robustness in the Libinput, Wacom and Synaptics drivers. ([Libinput #41](https://github.com/X11Libre/xf86-input-libinput/pull/41), [Wacom #19](https://github.com/X11Libre/xf86-input-wacom/pull/19), [Synaptics #15](https://github.com/X11Libre/xf86-input-synaptics/pull/15))
* Improved cross-platform build support and harmonized dependencies. ([XServer #4211](https://github.com/X11Libre/xserver/pull/4211), [Wacom #14](https://github.com/X11Libre/xf86-input-wacom/pull/14), [AMDGPU 5641141](https://github.com/X11Libre/xf86-video-amdgpu/commit/5641141ba8bd))

