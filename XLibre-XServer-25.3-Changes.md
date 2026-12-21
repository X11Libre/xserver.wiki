We released the first beta version of our 25.3 series as **25.3.0** on Dec 21, 2026. For the announcement, please see the discussion thread.

## New Features

- Rootless: improvements to top-level frame handling, frame resize deferral, and screen stacking order (rootless commits from xorg/main backport)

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