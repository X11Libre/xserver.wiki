We released the first beta version of our 25.3 series as **25.3.0** on Dec 21, 2026. For the announcement, please see the discussion thread.

## New Features

### DRI3 1.4 Explicit Synchronization

We implemented the missing bits of the DRI3 1.4 and Present 1.4 protocol extensions in the XLibre Xserver. With explicit synchronization, X11 clients and the Xserver can now coordinate when graphics buffers are ready to be displayed and when they can be reused.

We also backported explicit synchronization to our stable XLibre Xserver series with versions 25.0.0.27, 25.1.12, and 25.2.4.

Reference: [present, glamor, modesetting: explicit sync (DRI3 1.4 sync objects, PresentPixmapSynced) #4181](https://github.com/X11Libre/xserver/pull/4181).

### DRI3 without Full Hardware Acceleration

We made DRI3 work without full hardware acceleration in the modesetting driver. If you have a GPU with limited video memory or one that doesn't play well with Glamor, you can now use `Option "AccelMethod" "dri3_only"` to have your desktop rendered in software while still allowing applications to make use of GPU acceleration.

Reference: [modesetting: Add DRI3 support to modesetting driver with glamor disabled #1989](https://github.com/X11Libre/xserver/issues/1989).

### HDR Metadata and Colorimetry

We extended the EDID parser to also read the HDR static metadata and colorimetry data blocks provided by the monitor. These contain information about the color spaces, transfer functions, and luminance capabilities of the monitor.

While this doesn't give you HDR output just yet, it provides one of the building blocks needed for it.

References:

* [xfree86: ddc: parse CTA-861-G HDR static metadata + colorimetry data blocks #3216](https://github.com/X11Libre/xserver/pull/3216)
* [Iris protocol extension (X11Libre/iris-proto)](https://github.com/X11Libre/iris-proto)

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

### More Features

* [xserver should correctly set DPI for screens (restore ~pre-2010 behaviour) #276](https://github.com/X11Libre/xserver/issues/276)
* [kdrive: Lift various stuff from Xfbdev into generic kdrive #3688](https://github.com/X11Libre/xserver/pull/3688)
* [xfree86: add in-tree virtual null video driver #4834](https://github.com/X11Libre/xserver/pull/4834)
* [xfree86: add null input driver #1825](https://github.com/X11Libre/xserver/pull/1825)
* [xvfb: Extend -crtcs to accept optional size (N@WxH) #3361](https://github.com/X11Libre/xserver/pull/3361)
* [kdrive: Add support for the DPMS extension #3163](https://github.com/X11Libre/xserver/pull/3163)
* [kdrive,kdrive/fbdev: Respect the user-provided refresh rate #3253](https://github.com/X11Libre/xserver/pull/3253)
* [xquartz/GL: advertise GLX_ARB_create_context and silence deprecation warnings #3219](https://github.com/X11Libre/xserver/pull/3219)

## Bug Fixes

- **Xi**: CVE-2026-93536 — clean up gesture sprite traces in WindowGone (use-after-free), backported to release/25.2 via PR #4199 and master via #4198
- **Xi**: byte-swap DeviceChanged valuator/scroll flags (PR #3775/#3776) on release/25.2, 25.1, 25.0
- **modesetting**: UAF ms_drm_abort (PR #3777) on all three release branches
- **RegionValidate**: double free of badreg->data (PR #3779) on all three release branches
- **loader**: empty module path (PR #3919) on release/25.2
- NVIDIA ABI check completed for PR #4750 (fbGetGCPrivateKey / wfbGetGCPrivateKey) against real proprietary blobs 390.157 / 470.256.02 / 550.142 / 570.133.07

## Code Cleanups

- kdrive/ephyr: dummy refresh rate through RandR (backport from xorg/main)
- meson: various build fixes (version parsing with -rc*, Darwin support for Xwayland)
- Test suite: several tests ported to pyxtest

## Deprecations and Removals

tbd

## Documentation Updates

- XLibre release wiki pages for 25.1 / 25.2 / 25.3

## Organizational Changes

- X11Libre fleet coordination via starfleetctl comms/dashboard
- XQuartz (XL-0/XL-1/XL-2) standing release ships spawned for xlibre release lines

## XLibre Drivers

- NVIDIA ABI compatibility verified against real driver binaries (390.157 through 570.133.07)

## Further Comments

See the release issue for the full checklist.
