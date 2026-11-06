This page will describe how to obtain the XLibre Xserver from your distribution and how to build it from source. If you are unsure whether to add something or make a change to this page, just [talk about it](https://github.com/orgs/X11Libre/discussions/269).

Please bear with us that the content here is a **work in progress (WIP)**. If you already built the XLibre Xserver from source then please feel free to add the missing parts.

## Preparing The Build

To build XLibre, you need some free space on your disk to store the source files, the temporary build files, and the binary files we are about to install. For the sake of simplicity, we assume these are all located below one root directory. The location is up to you. Please change into this directory and export some variables we need later on:

```shell
export XLIBRE_SRC="$(pwd)"
export XLIBRE_BUILD="${XLIBRE_SRC}/build"
export XLIBRE_PREFIX="${XLIBRE_SRC}/image"
```

You could also opt to install the built binaries to a different `XLIBRE_PREFIX` like `/usr`, `/usr/local` or `/opt/xlibre`. In this case override the `XLIBRE_PREFIX` like so:

```shell
export XLIBRE_PREFIX="/usr"
```

## Building the XLibre Xserver

### Getting the Source

You can download a release from [Releases · X11Libre/xserver](https://github.com/X11Libre/xserver/releases). After the download, extract the archive to `${XLIBRE_SRC}/xserver`. You can also use [Git](https://git-scm.com) to clone the project sources:

```shell
git clone https://github.com/X11Libre/xserver.git "${XLIBRE_SRC}/xserver"
```

### Getting the Build Time Dependencies

There are quite a few dependencies that must be available before building the XLibre Xserver. These vary by the distribution you use, as shown below. Right now, only the Debian/Devuan dependencies are explicitly known.

#### Dependencies for XLibre Xserver on Debian/Devuan

```shell
apt-get install x11proto-dev xtrans-dev libpixman-1-dev libxkbcommon-x11-dev \
libxfont-dev libxcvt-dev libdrm-dev libepoxy-dev \
x11proto-present-dev x11proto-dev libxkbfile-dev libudev-dev libxshmfence-dev \
libbsd-dev x11proto-xf86dri-dev libgl1-mesa-dev libglu1-mesa-dev \
libglu1-mesa-dev libgl-dev libdrm-dev xutils-dev mesa-common-dev libgbm-dev \
libxcb-shape0-dev libxcb-util-dev libxcb-icccm4-dev meson pkg-config
```

One some older Debian versions you need to build `xorgproto` from source as well.

#### Dependencies for XLibre Xserver on Void Linux

Build tools:
```shell
xbps-install -S \
  meson ninja gcc pkg-config
```

X11 development libraries and headers:
```shell
xbps-install -S \
  xorgproto xtrans pixman-devel libX11-devel \
  libxkbcommon-devel libXfont2-devel libxcvt-devel libdrm-devel \
  libepoxy-devel libxkbfile-devel eudev-libudev-devel libxshmfence-devel \
  libbsd-devel MesaLib-devel libgbm-devel libpciaccess-devel \
  libXau-devel libXdmcp-devel xcb-util-devel xcb-util-wm-devel \
  nettle-devel font-util libXext-devel libXrender-devel \
  libXrandr-devel libXi-devel libXtst-devel libXt-devel \
  libXmu-devel libXpm-devel libXaw-devel libXres-devel \
  libXv-devel libXinerama-devel libdmx-devel libXfixes-devel
```

xf86-input-libinput and xf86-video-intel drivers:
```shell
xbps-install -S \
  libinput-devel \
  libXvMC-devel valgrind-devel libXdamage-devel \
  libXcursor-devel libXScrnSaver-devel libXxf86vm-devel
```


### Building and Installing

After cloning the [Xserver repository](https://github.com/X11Libre/xserver.git) or unpacking the sources, change into the Xserver source directory and run [Meson](https://mesonbuild.com) to configure the build:

```shell
cd "${XLIBRE_SRC}/xserver"
meson setup --prefix "$XLIBRE_PREFIX" "$XLIBRE_BUILD" <buildtype> <meson_options>
```

You may want to specify the [`<buildtype>`](https://mesonbuild.com/Builtin-options.html#details-for-buildtype) like so: `--buildtype debugoptimized` or `--buildtype release`. You may also specify the [`<meson_options>`](https://github.com/X11Libre/xserver/blob/master/meson_options.txt) like so: `-Dxnest=false`.

If you decided to set `XLIBRE_PREFIX` to something like `/usr` or `/opt/xlibre`, you may want to specify the [Directories - Built-in options - Meson](https://mesonbuild.com/Builtin-options.html#directories) as well. These usually are, e.g., `--localstatedir /var` and `--sysconfdir /etc/X11` for the `/usr` prefix and `--localstatedir /var` and `--sysconfdir "${XLIBRE_PREFIX}/etc/X11"` for other prefixes.

Now run the build and install the resulting files:

```shell
ninja -C "$XLIBRE_BUILD"
sudo ninja -C "$XLIBRE_BUILD" install
```

After the successful installation, you can find a symlink to the XLibre Xserver at `${XLIBRE_PREFIX}/bin/X`.

## Building the XLibre Drivers

You for sure want to install some [XLibre Drivers](https://github.com/orgs/X11Libre/repositories?q=xf86-) before running the Xserver.

On a more modern Linux system you'll probably need `xf86-input-libinput` to use your mouse and keyboard. On other systems the recommendation is to either go with `xf86-input-evdev` or the `xf86-input-keyboard` and `xf86-input-mouse` combination.

Regarding support for graphics cards, XLibre comes with the `xf86-video-modesetting` driver built-in. That one works for the most modern graphics cards on, for example, Linux. Please look up the appropriate video driver if you have a more specialized setup, e.g. when using Nvidia cards or older cards or other operating systems.

### Getting the Source

You can download a release from the "Releases" section of the respective driver. After the download, extract the archive to `${XLIBRE_SRC}/<drivername>`. You can also use [Git](https://git-scm.com) to clone the driver sources. Using the example of `xf86-input-libinput](https://github.com/X11Libre/xf86-input-libinput)`:

```shell
cd "${XLIBRE_SRC}/.."
git clone https://github.com/X11Libre/xf86-input-libinput.git
cd xf86-input-libinput
```

### Building And Installing 

The XLibre drivers use either [GNU Autotools](https://www.gnu.org/software/automake/manual/html_node/Autotools-Introduction.html) or [Meson](https://mesonbuild.com). You can tell them apart by the existence of either a `autogen.sh` or `meson.build` file in the top source directory. If both files exist, we recommend using Meson.

The next two sections explain how to deal with these build systems.

#### Building An XLibre Driver with GNU autotools

To use this method, you need to have [GNU Autoconf](https://www.gnu.org/software/autoconf/autoconf.html), [GNU Libtool](https://www.gnu.org/software/libtool/libtool.html) and [GNU Make](https://www.gnu.org/software/make/) installed.

After cloning or unpacking the sources, change into the driver source directory, run `autogen.sh` and configure the build:

```shell
NOCONFIGURE=1 ./autogen.sh
PKG_CONFIG_PATH="${XLIBRE_PREFIX}/lib/pkgconfig" \
    ./configure --prefix="$XLIBRE_PREFIX" <configure_options>
```

You can list the available `<configure_options>` by running `./configure --help`. Please see [How to Use the Autotools configure Command to Build Software from Source](https://www.fosslife.org/how-use-autotools-configure-command-build-software-source.html) for how to enable and disable these options.

Now run the build and install the resulting files into the drivers directory of `XLIBRE_PREFIX`:

```shell
make
sudo make install
```

#### Building An XLibre Driver with Meson

To use this method, you need to have [Meson](https://mesonbuild.com) installed.

After cloning or unpacking the sources, change into the driver source directory and run Meson to configure the build:

```shell
PKG_CONFIG_PATH="${XLIBRE_PREFIX}/lib/pkgconfig" \
    meson setup --prefix="$XLIBRE_PREFIX" build <meson_options>
```

You can find a list of the available `<meson_options>` in the file `meson_options.txt` and specify them like so: `-Dname=value`.

Now run the build and install the resulting files into the drivers directory of `XLIBRE_PREFIX`:

```shell
ninja -C build
sudo ninja -C build install
```

## Running the X Server

Shutdown other Xservers, change into the `<prefix>` directory and create a simple `testx.sh` file with the following contents:

```shell
#!/bin/sh
./bin/X :1 vt8 -logfile /dev/stdout &
_pid=$!
sleep 10 && kill $_pid
```

You can adjust the `:1 vt8`, `-logfile`, and other options in the `testx.sh` file as detailed in [`man Xorg`](https://linux.die.net/man/1/xorg). Make the `testx.sh` executable and run it:

```shell
chmod 0770 testx.sh
./testx.sh
```

This should give you glorious 10 seconds of a black and beautyful and empty screen. Afterwards the Xserver complains about being killed but there should be no other critical errors for a "test passed".

Installing xorgproto
====

(WIP)

Depends on your distribution (for example using linux mint mate 22.1), it could be necessary to install `xorgproto`:

```
$ git clone --depth 2 https://github.com/X11Libre/xorgproto.git
$ cd xorgproto
$ meson setup build --prefix <xorgproto_prefix>
$ cd build
$ ninja install
```

The software won't be available automatically, for use you need include installed *.pc files in PKG_CONFIG_PATH envirionment variable, for example `PKG_CONFIG_PATH=<xorgproto_prefix>/share/pkgconfig`



(WIP) example, if you set `xorgproto_prefix` to `/usr/local/xlibre`, your X server configuration will be:
```
PKG_CONFIG_PATH=/usr/local/xlibre/share/pkgconfig meson setup build --buildtype debugoptimized --prefix /usr/local/xlibre
```


## References

* [How I compile and run software (e.g. XLibre) - Felipe Contreras](https://felipec.wordpress.com/2025/07/12/compilation/)
* [How to build and test Xlibre on Debian Sid : r/debian](https://www.reddit.com/r/debian/comments/1lmvtkb/comment/n0ao9ms/)
* [Xorg-Server-21.1.18 - Linux From Scratch](https://www.linuxfromscratch.org/blfs/view/svn/x/xorg-server.html)