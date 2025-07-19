## X Window System Protocol Version 11

XLibre is a display server implementation of the [X Window System Protocol Version 11 - Wikipedia](https://en.wikipedia.org/wiki/X_Window_System_core_protocol) (X11). One of the project's main goals is to stay backwards compatible with the [API - Wikipedia](https://en.wikipedia.org/wiki/API) of the X11 protocol. So all existing X11 clients implementing this protocol are supposed to work with XLibre the same way as before.

## Xlib a.k.a. libX11 

Right now, the [X Window System protocol client library - Wikipedia](https://en.wikipedia.org/wiki/Xlib) (Xlib) is still maintained by Xorg and they'll probably continue to do so. There is no desire by the XLibre maintainers to add anything new to Xlib. It's just for legacy applications that haven't been migrated to [XCB - Wikipedia](https://en.wikipedia.org/wiki/XCB) yet.

If Xorg decides to stop maintaining XLib, the XLibre project will consider forking it as well.

## Device Dependent X (DDX) Drivers

For each type of graphics card or input device there usually is a Device Dependent X (DDX) driver. In XLibre, these drivers have been forked from the X.org drivers to further improve and adapt them to the changes in the XLibre [ABI - Wikipedia](https://en.wikipedia.org/wiki/Application_binary_interface). Please always use the XLibre drivers from the [XLibre Github repositories](https://github.com/orgs/X11Libre/repositories?q=xf86-) to ensure compatibility with the XLibre Xserver.

The ABIs of the XLibre Xserver are versioned and loadable modules such as the DDX drivers will not be loaded by default if the version number is found to be incompatible with the Xserver. This version number will be increased by every major release of the XLibre Xserver.

## Nvidia proprietary driver

Even when changing the ABI of XLibre, the project strives to keep the [proprietary Nvidia driver](https://www.nvidia.com/en-us/drivers/) working. To use the proprietary driver, please add the following to your X configuration, e.g. `xorg.conf`:

```conf
Section "ServerFlags"
    Option "IgnoreABI" "1"
EndSection
```

This forces the Nvidia driver to be loaded, even if it was compiled for a different ABI version, which is the case with XLibre.

### A note from the XLibre developers

Maintaining compatibility with the proprietary Nvidia driver is double-edged. On the one hand, it would be desirable from a software architecture and FOSS approach perspective to replace this driver with an open source driver like [nouveau - Wikipedia](https://en.wikipedia.org/wiki/Nouveau_(software)). On the other hand, the XLibre project does not want to scare people away or force them to spend a lot of money on new hardware. And XLibre doesn't see it as a "feature" to break existing functionality like some other projects do.

The whole situation would be *much* better if the Nvidia folks would just start cleaning up their code, split their big driver [blob - Wikipedia](https://en.wikipedia.org/wiki/Binary_blob) into different modules per ABI, stop doing questionable hacks and use the driver API as it was designed (e.g. not highjacking the protocol dispatcher, doing their own RANDR implementation, etc, etc). Given Nvidia's resources, this should be perfectly feasible. If you like to tell Nvidia what you think about the situation, feel free to do so at [575 release feedback & discussion - Graphics / Linux / Linux - NVIDIA Developer Forums](https://forums.developer.nvidia.com/t/575-release-feedback-discussion/330513).

There is also an intentionally large warning in the `Xorg.{n}.log` when loading the proprietary Nvidia driver reminding you of this very fact.

### Reporting success with Nvidia and XLibre

If the proprietary Nvidia drivers work for you with XLibre then please consider to update the Nvidia-specific [Graphics devices & drivers section · X11Libre/xserver Wiki](https://github.com/X11Libre/xserver/wiki/Graphics-devices-&-drivers#nvidia) to help other users.

### Reporting problems with Nvidia and XLibre

If you run into trouble using the proprietary Nvida driver with XLibre, please see the [list of known Nvidia related issues](https://github.com/X11Libre/xserver/issues?q=is%3Aissue%20label%3Anvidia) and report any new issues to [Issues · X11Libre/xserver](https://github.com/X11Libre/xserver/issues). Members of our community use the Nvidia drivers themselves and will do their best to solve any problems.

## Open source drivers for Nvidia

There are two open source drivers for Nvidia grapic cards: [X11Libre/xf86-video-nouveau - Github](https://github.com/X11Libre/xf86-video-nouveau) and the older deprecated [X11Libre/xf86-video-nv - Github](https://github.com/X11Libre/xf86-video-nv).

### nouveau driver for Nvidia cards

Quoting the [project page of nouveau](https://nouveau.freedesktop.org/):

> The nouveau project aims to build high-quality, free/libre software drivers for [NVIDIA GPUs](https://nouveau.freedesktop.org/CodeNames.html). “Nouveau” [nuvo] is the French word for “new”. Nouveau is composed of a Linux kernel driver (nouveau) and OpenGL and Vulkan drivers in [Mesa](https://mesa3d.org/).

Please refer to the [nouveau CodeNames · freedesktop.org](https://nouveau.freedesktop.org/CodeNames.html) to get a rough idea of the Nvidia graphics cards supported by this driver.

The XLibre project is constantly tracking and integrating changes of the upstream nouveau project. Effectivly all improvements made there will be available for the XLibre users too.

### Deprecated nv driver for Nvidia cards

Quoting the [nv - X.org wiki](https://www.x.org/wiki/nv/):

> Driver for NVIDIA based video chips
> 
> Status
> 
> [Deprecated in 2010](http://lists.x.org/archives/xorg-announce/2010-March/001286.html) See [nouveau](http://nouveau.freedesktop.org/wiki/) instead.

Please refer to the [NV man page - X.org](https://www.x.org/releases/current/doc/man/man4/nv.4.xhtml) to get a list of Nvidia graphics cards supported by this driver.

The XLibre project questions whether this driver should remain in the source tree. Please join the discussion at [Is xfree86-video-nv driver really still needed ? · X11Libre · Discussion #193](https://github.com/orgs/X11Libre/discussions/193) if you use one of the graphics cards supported by this driver and still need it.

## References

* [What about libX11-xcb.so? · Issue #368 · X11Libre/xserver](https://github.com/X11Libre/xserver/issues/368)
* [Project Direction: Maintenance, Breaking Evolution, or Both? · X11Libre · Discussion #80](https://github.com/orgs/X11Libre/discussions/80)
* [Graphics devices & drivers · X11Libre/xserver Wiki](https://github.com/X11Libre/xserver/wiki/Graphics-devices-&-drivers)
* [[xlibre] Re: Hardware / Software Interface - xlibre - FreeLists](https://www.freelists.org/post/xlibre/Hardware-Software-Interface,9)
* [Support for Xlibre - Graphics / Linux / Linux - NVIDIA Developer Forums](https://forums.developer.nvidia.com/t/support-for-xlibre/336200/2)
* [Gentoo Forums :: View topic - Installed "Xlibre" and it doesn't work with Nvidia driver [Solved]](https://forums.gentoo.org/viewtopic-p-8866382.html)
* [Nouveau vs Nvidia driver : r/kde - Reddit](https://www.reddit.com/r/kde/comments/1b1te9q/nouveau_vs_nvidia_driver/)