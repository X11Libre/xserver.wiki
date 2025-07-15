This page lists Linux and Unix-like distributions supporting XLibre and desktop environments supporting X11 so that you can make an informed choice. 

## Distributions

### First-party support

The maintainers of the distribution created packages for XLibre themselves and maintain them.

| Distribution | XLibre Support | Links |
|-|-|-|
|Artix Linux|:white_check_mark:&nbsp;Pkgbuilds :white_check_mark:&nbsp;Binaries :white_check_mark:&nbsp;ISOs|https://wiki.artixlinux.org/Site/XlibreOnArtix|
|Devuan|:white_check_mark: Supportive|https://xcancel.com/DevuanOrg/status/1935307141511794726|
|Illumarine|:white_check_mark: Supportive|https://blog.illumarineos.com/2025/07/xlibre-and-future-of-illumarineillumos.html|
|OpenMandriva|:white_check_mark: Supportive|https://github.com/OpenMandrivaAssociation/xlibre/tree/master|
|Stormux|:white_check_mark: Supportive|https://stormux.org/posts/2025-06-18-migration-to-xlibre/|
|Vipnix Linux|:white_check_mark: ISOs|https://github.com/vipnix/livecd https://vipnix.com.br/site/livecd-vipnix/|
|...|:white_check_mark: Supportive|...|

### Third-party support

There is a third-party repository hosting and maintaining XLibre packages.

| Distribution | XLibre Support | Links |
|-|-|-|
|Arch Based & Arch (XLibre)|:white_check_mark:&nbsp;Pkgbuilds :white_check_mark:&nbsp;Binaries|https://github.com/X11Libre/pkgbuilds-arch-based|
|Arch Linux (AUR)|:white_check_mark:&nbsp;Pkgbuilds|https://aur.archlinux.org/packages/xlibre-server-common|
|FreeBSD|:white_check_mark:&nbsp;Ports :white_check_mark:&nbsp;Packages|https://github.com/b-aaz/xlibre-ports<br> https://forums.freebsd.org/threads/porting-x11libre-to-freebsd.98455/|
|Gentoo|:white_check_mark: Overlays|https://github.com/X11Libre/ports-gentoo|
|macOS|:white_check_mark:&nbsp;Builds (XQuartz)|https://github.com/X11Libre/xserver/commit/f40afc89832d1faf19beb4d394956208a98462cc|
|...|:white_check_mark: Available|...|

### No support

The maintainers of the distribution expressed concerns about packaging XLibre, do not want to add it or removed X11.

| Distribution | XLibre Support | Links |
|-|-|-|
|Alpine Linux|:exclamation:&nbsp;Not&nbsp;supportive|https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/86092 (but developing a [X11 compatibility layer](https://gitlab.freedesktop.org/wayback/wayback))|
|Bazzite|:exclamation: Removed X11|"X11 has been removed, it will not be coming back and no support will be provided if it is somehow re-added." https://www.reddit.com/r/Bazzite/comments/1k069ru/comment/mncggbg/|
|Chimera Linux|:exclamation: Not supportive|https://gts.chimera-linux.org/@chimera/statuses/01JYYNAB4GFQ8Q5JZZ92TRM4WF|
|Fedora|:exclamation: Not supportive|[Discussion](https://discussion.fedoraproject.org/t/f43-change-proposal-x11libre-system-wide/156330), [X11 removal](https://pagure.io/fesco/issue/3408)
|Kubuntu|:exclamation: Removed X11 default session for new installs|https://www.neowin.net/news/end-of-an-era-kubuntu-is-removing-default-support-for-x11-in-new-installs/|
|MidnightBSD|:exclamation: "not gonna do it"|https://x.com/midnightbsd/status/1939122911303909876|
|NixOS|:exclamation: Not supportive|Some discussions are available [here](https://github.com/nixos/nixpkgs/issues/419940) and the conversation has been locked. The maintainers there have little to no support for it.|
|Ubuntu|:exclamation: Removed X11 (had no choice since Gnome removed X11)|https://discourse.ubuntu.com/t/ubuntu-25-10-drops-support-for-gnome-on-xorg/62538|
|Void Linux|:exclamation: Not supportive|https://github.com/void-linux/void-packages/issues/55923#issuecomment-2994252667|
|...|:exclamation: Not supportive|...|

### Unclear

There has been some discussion whether to create packages for XLibre but there is no decision yet.

| Distribution | XLibre Support | Links |
|-|-|-|
|Debian|:question:&nbsp;Unclear|Despite uncited edits by users not verified as representatives of the Debian project there has been no official statement on the matter. Discussion on Debian forums indicate they will take a wait and see approach, with any potential adoption not likely occurring before Debian 14 https://forums.debian.net/viewtopic.php?t=162963|
|helloSystem|:question: Unclear|https://github.com/helloSystem/iso/issues/575|
|Linux Mint|:question: Unclear|https://forums.linuxmint.com/viewtopic.php?t=448452 ("Let us wait and see how things will evolve")|
|MX Linux|:question: Unclear|https://forum.mxlinux.org/viewtopic.php?p=823169#p823169 ("Topic Locked - out of control")|
|OpenBSD|:question: Unclear|They have their own build infrastructure called [Xenocara](https://en.wikipedia.org/wiki/Xenocara) that tracks X.Org. https://www.xenocara.org/.|
|openSUSE|:question: Unclear|https://forums.opensuse.org/t/xlibre-is-a-fork-of-the-xorg-xserver-with-lots-of-code-cleanups-and-enhanced-functionality/185990 https://forums.opensuse.org/t/official-stance-on-dropping-x11-from-major-release-16/182102/11|
|Slackware|:question: Unclear|https://www.linuxquestions.org/questions/slackware-14/xlibre-xserver-4175751344/page11.html#post6579522|
|...|:question: Unclear|...|

## Display Managers

This section will cover display managers.   Long time ago X11 DE use to make their own display managers but this has mostly ceased so making quite a short list.

### Current support for X11
| DM | DE | Works on Xlibre | Remarks |
|-|-|-|-|
| xdm | ...| :question: but should | https://gitlab.freedesktop.org/xorg/app/xdm of course there is a problem here the only has 1 current developer being the lead developer of x.org xserver so fixes for xlibre are not likely to happen. |
| TDM | TDE |  :question: but should | Most distributions do not have TDE as install option so don't have TDM |
| dtlogin | CDE | :question: but should | Most distributions have not been shipping CDE yes this is even less than TDE |
| ... | ... | :question: but should | ... |

### Current support for X11 but roadmap to disappear.

| DM | DE | Works on Xlibre | Remarks |
|-|-|-|-|
| LightDM | ... | :question: but should for now | Was developed by Cannonical/Ubuntu but since the switch to gdm in 2022 development has ceased |
| ... | ... | :question: but should for now | ... |

### No future support for X11
| DM | DE | Works on Xlibre | Remarks |
|-|-|-|-|
| GDM | GNOME | :exclamation: Not supportive | GNOME 50 will remove X11 support entirely: https://blogs.gnome.org/alatiera/2025/06/08/the-x11-session-removal/ |
| SDDM | KDE |  :exclamation: Not supportive | KDE Plasma 7 will be Wayland only: https://pointieststick.com/2025/06/21/about-plasmas-x11-session/ also it planed for Plasma 7 for SDDM to be replaced with new Plasma Display Manager.  The development version of Plasma Display manager has no X11 session support |
| ... | ... | :exclamation: Not supportive | ... |

If you look at distribution stats.  sddm is the most dominate,  gdm and lightdm are about the same amount used and the others are rounding errors.
https://pkgstats.archlinux.de/packages?query=sddm 
Please note that even on arch.

Xlibre in for a hard road if cannot match wayback https://gitlab.freedesktop.org/wayback/wayback ability to start as Wayland session so be able to use Wayland Display Managers.   Other wise the barrier to users and distributions to take onboard Xlibre will be very high due to having to change their display manager from distribution default to use a Xlibre session going forwards.

The important question is how are users going to be able to login in to use a X11 session using Xlibre?   Next question how hard is this?

Lot of ways this is more important question that what X11 desktop environments will support Xlibre.

## Desktop environments

This section lists desktop environments and their support for X11.

### Current support for X11

| DE | Works on Xlibre | Remarks |
|-|-|-|
| Budgie | :question: but should | |
| Cinnamon | :question: but should | |
| Enlightenment | :question: but should | |
| GNOME | :question: but should | |
| KDE | :white_check_mark: works | KDE lists XLibre as [Packages to avoid installing](https://community.kde.org/Distributions/Packaging_Recommendations#Packages_to_avoid_installing) |
| LXQt | :question: but should | |
| MATE | :white_check_mark: works | |
| Moksha | :question: but should | |
| TDE | :question: but should | |
| XFCE | :question: but should | |

### Future support for X11

| DE | Remarks |
|-|-|
| :white_check_mark:&nbsp;**Cinnamon** | Cinnamon is X11 by default, with Cinnamon on wayland at an alpha stage and still a work in progress: https://forums.linuxmint.com/viewtopic.php?t=411761 |
| :white_check_mark:&nbsp;**Enlightenment** | Enlightenment is a Window Manager, Compositor and Minimal Desktop for Linux (the primary platform), BSD and any other compatible UNIX system : https://www.enlightenment.org/ |
| :white_check_mark: **MATE** | Similar to Cinnamon, MATE is X11 by default and has a WIP wayland session: https://github.com/mate-desktop/mate-wayland-session. |
| :white_check_mark: **LXQt** | LXQt is is X11 by default and has a WIP wayland session. Sources: [1](https://lxqt-project.org/blog/2024/04/15/wayland_faq/) [2](https://lxqt-project.org/release/2024/11/05/release-lxqt-2-1-0/) |
| :white_check_mark: **Moksha** | Moksha is a fork of Enlightenment release E17, and focuses on stability and low resource usage.: https://www.bodhilinux.com/w/moksha-guide/. |
| :white_check_mark: **TDE** | The Trinity Desktop Environment (TDE) is X11 only and there are no publicly available plans to implement Wayland support |
| :white_check_mark: **XFCE** | Similar to Cinnamon, XFCE is X11 by default and has a WIP wayland session: https://wiki.xfce.org/releng/wayland_roadmap. |

### No future support for X11

| DE | Remarks |
|-|-|
| :exclamation:&nbsp;**Budgie** | "Budgie 10.10 will be Wayland only. All of the x11 code has been removed from the main branch." https://github.com/BuddiesOfBudgie/budgie-desktop/discussions/733#discussioncomment-13546905 |
| :exclamation:&nbsp;**GNOME** | GNOME 50 will remove X11 support entirely: https://blogs.gnome.org/alatiera/2025/06/08/the-x11-session-removal/ |
| :exclamation:&nbsp;**KDE** | KDE Plasma 7 will be Wayland only: https://pointieststick.com/2025/06/21/about-plasmas-x11-session/. |

### Unclear support for X11

| DE | Remarks |
|-|-|
| :question:... ||

## References

* https://linuxiac.com/the-curious-case-of-xlibre-xserver/
* [XLibre: The Middle Finger to IBM That Could Save Linux](https://www.youtube.com/watch?v=rwTo6wvX768)
* [Dedoimedo: Long live Xorg, I mean Xlibre!](https://www.dedoimedo.com/computers/xlibre.html)
* [Comparison of X Window System desktop environments - Wikipedia](https://en.wikipedia.org/wiki/Comparison_of_X_Window_System_desktop_environments)
* https://github.com/orgs/X11Libre/discussions
Display Managers
* https://en.wikipedia.org/wiki/X_display_manager