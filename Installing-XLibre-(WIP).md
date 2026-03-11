This page will describe how to install, configure and use XLibre on your machine.

Please bear with us that the content here is a work in progress (WIP). If you have any suggestion, advice or want to update something in this page just [talk about it](https://github.com/orgs/X11Libre/discussions/337).

## Installation
Check if your distribution provides the xlibre packages by visiting [Are We XLibre Yet?](https://github.com/X11Libre/xserver/wiki/Are-We-XLibre-Yet%3F).

If your distribution is in the **First-party support** list all you have to do is install through your package manager and head to [Configuration](https://github.com/X11Libre/xserver/wiki/Installing-XLibre#configuration)

In case it is on the **Third-party support** list, special configuration will be needed depending on your distribution. Visit the repository by clicking in the link aside your Linux distribution and follow the steps to install in your system easily.

*My Linux distro is not in any of those lists. What do I do?*

Then you will need to build it from source, installing the dependencies manually and following this guide on [Building XLibre from source](https://github.com/X11Libre/xserver/wiki/Building-XLibre).

## Configuration
After installing or building XLibre you will need to configure it.

Please check the [Arch Wiki page](https://wiki.archlinux.org/title/Xorg#Configuration) for a more detailed configuration.

### Keyboard and mouse
After installing XLibre, you will need to install the modules to use your keyboard and mouse. There are two packages for it.

- `xlibre-input-libinput`
- `xlibre-input-evdev`

`libinput` is the recommended module to be able to use your keyboard and mouse, everything should run fine after installing it.  
`evdev` is the generic module, it should work and behave in the same way as the `libinput` module.

There is also the input-mouse and input-keyboard modules, they are usually not required and are recommended to use in systems other than Linux.

**Note**: Modules without the `xlibre` prefix should be avoided since they belong to the original X server and might not work with XLibre

### Video
XLibre offers modules for a lot of graphics cards. Visit the (Graphics devices & drivers)[https://github.com/X11Libre/xserver/wiki/Graphics-devices-&-drivers] page to install the correct one for your hardware.

## Usage
### Running XLibre

There is two ways to start XLibre:
1. Xinit
2. Display manager

**Through Xinit**: Install the `xinit` package on your system and create a file in your home directory called `.xinitrc`.  
In this file you will type the software that you want to initialize with XLibre as an sh script*. From window managers to desktop environment, it all depends on what you are using and what you want to use.

*It's usually bash, as `/bin/sh` is symlinked to `/bin/bash` on most systems but for compatibility reasons, it's best to use plain Bourne shell.

Check for instructions on how to start your window manager or desktop environment, usually all that is required to `.xinitrc` to have as content is `exec your_window_manager_or_desktop_environment`

**Through a display manager**: Depending on which display manager you are using or have installed, you need to visit its configuration guide on how to properly set things up.

## Troubleshooting