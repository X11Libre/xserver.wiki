This page lists Linux and Unix-like distributions supporting XLibre and desktop environments supporting X11 so that you can make an informed choice. If you are unsure whether to add something or make a change to this page, just [talk about it](https://github.com/orgs/X11Libre/discussions/268).

## Distributions

### First-party support

The maintainers of the distribution created packages for XLibre themselves and maintain them.

| Distribution | XLibre Support | Remarks |
| - | - | - |
| Artix Linux | :white_check_mark:&nbsp;Pkgbuilds :white_check_mark:&nbsp;Binaries :white_check_mark:&nbsp;ISOs | [XlibreOnArtix - artix Wiki](https://wiki.artixlinux.org/Site/XlibreOnArtix)<br>[:speech_balloon: XLibre on Artix Linux Discussion](https://github.com/orgs/X11Libre/discussions/214) |
| Devuan | :white_check_mark: Supportive | [@DevuanOrg: "Welcome XLibre!" - XCancel](https://xcancel.com/DevuanOrg/status/1935307141511794726) |
| GhostBSD | :white_check_mark:&nbsp;Supportive | [Proposal](https://github.com/b-aaz/xlibre-ports/issues/9#issuecomment-3084730127)|
| Illumarine | :white_check_mark: Supportive | [XLibre and the future of Illumarine/illumos - Illumarine Blog ](https://blog.illumarineos.com/2025/07/xlibre-and-future-of-illumarineillumos.html) |
| OpenMandriva  |  :white_check_mark: Supportive  | [OpenMandrivaAssociation/xlibre - Github](https://github.com/OpenMandrivaAssociation/xlibre) |
| Stormux | :white_check_mark: Supportive | [Migration to Xlibre - Stormux](https://stormux.org/posts/2025-06-18-migration-to-xlibre/) |
| Vipnix Linux | :white_check_mark: ISOs | [vipnix/livecd - Github](https://github.com/vipnix/livecd)<br>[LiveCD Vipnix - VIPNIX](https://vipnix.com.br/site/livecd-vipnix/) |
| ... | :white_check_mark: Supportive | ... |


### Third-party support

There is a third-party repository hosting and maintaining XLibre packages.

| Distribution | XLibre Support | Remarks |
| - | - | - |
| Arch Based & Arch (XLibre) | :white_check_mark:&nbsp;Pkgbuilds :white_check_mark:&nbsp;Binaries | [X11Libre/pkgbuilds-arch-based - Github](https://github.com/X11Libre/pkgbuilds-arch-based)<br>[:speech_balloon: XLibre on Arch Linux Discussion](https://github.com/orgs/X11Libre/discussions/213) |
| Arch Linux (AUR) | :white_check_mark:&nbsp;Pkgbuilds | [xlibre-server - Arch User Repository (AUR)](https://aur.archlinux.org/packages/xlibre-server-common) |
| FreeBSD | :white_check_mark:&nbsp;Ports :white_check_mark:&nbsp;Packages | [b-aaz/xlibre-ports - Github](https://github.com/b-aaz/xlibre-ports)<br>[:speech_balloon: Porting X11Libre to FreeBSD - The FreeBSD Forums](https://forums.freebsd.org/threads/porting-x11libre-to-freebsd.98455/) |
| Gentoo | :white_check_mark: Overlay | [X11Libre/ports-gentoo - Github](https://github.com/X11Libre/ports-gentoo)<br>[:speech_balloon: XLibre on Gentoo Linux Discussion](https://github.com/orgs/X11Libre/discussions/216) |
| macOS | :white_check_mark:&nbsp;Builds (XQuartz) | [add macos (xquartz) build job · X11Libre/xserver@f40afc8 - Github](https://github.com/X11Libre/xserver/commit/f40afc89832d1faf19beb4d394956208a98462cc) |
| NixOS | :building_construction:&nbsp;Ongoing | There is an effort to package XLibre for NixOS:  :speech_balloon:&nbsp;[Packaging XLibre in NixOS · X11Libre · Discussion #194](https://github.com/orgs/X11Libre/discussions/194) |
| Slackware | :white_check_mark:&nbsp;SlackBuild + Sources | [ONykyf/X11Libre-SlackBuild - Github](https://github.com/ONykyf/X11Libre-SlackBuild)<br>[:speech_balloon: XLibre on Slackware Linux Discussion](https://github.com/orgs/X11Libre/discussions/217) |
| ... | :white_check_mark: Available | ... |

### No support

The maintainers of the distribution expressed concerns about packaging XLibre, do not want to add it or removed X11.

| Distribution | XLibre Support | Remarks |
| - | - | - |
| Alpine Linux | :exclamation:&nbsp;Not&nbsp;supportive | Rejected for political reasons (Sources: [1](https://irclogs.alpinelinux.org/%23alpine-devel-2025-06.log) [2](https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/86092) [3](https://social.treehouse.systems/@ariadne/114768921289154195)) |
| Bazzite | :exclamation: Not supportive | "X11 has been removed, it will not be coming back..." [(Source)](https://www.reddit.com/r/Bazzite/comments/1k069ru/comment/mncggbg/) |
| Chimera Linux | :exclamation: Not supportive | They have called XLibre maintainers names. [(Source)](https://gts.chimera-linux.org/@chimera/statuses/01JYYNAB4GFQ8Q5JZZ92TRM4WF) |
| Fedora | :exclamation: Not supportive | Rejected proposal to replace X.Org with XLibre [(Source)](https://discussion.fedoraproject.org/t/f43-change-proposal-x11libre-system-wide/156330) |
| Kubuntu | :exclamation: Not supportive | Removed X11 default session for new installs [(Source)](https://www.neowin.net/news/end-of-an-era-kubuntu-is-removing-default-support-for-x11-in-new-installs/) |
| MidnightBSD | :exclamation: Not supportive | "not gonna do it" [(Source)](https://xcancel.com/midnightbsd/status/1939122911303909876) |
| NixOS | :exclamation: Not supportive | The maintainers have little to no support for it. [(Source)](https://github.com/nixos/nixpkgs/issues/419940) |
| Ubuntu | :exclamation: Not supportive | Support for GNOME on Xorg has been dropped (Sources: [1](https://discourse.ubuntu.com/t/ubuntu-25-10-drops-support-for-gnome-on-xorg/62538) [2](https://discourse.ubuntu.com/t/x11-support-for-ubuntu-25-10/61436/15)) |
| ... | :exclamation: Not supportive | ... |

Your distribution of choice does not support XLibre? Then please have a look at our [:speech_balloon: XLibre on Other Distributions Discussion](https://github.com/orgs/X11Libre/discussions/212).

### Unclear

There has been some discussion whether to create packages for XLibre but there is no decision yet.

| Distribution | XLibre Support | Remarks |
| - | - | - |
| Debian | :question:&nbsp;Unclear | Discussions on Debian forums indicate they will take a wait and see approach, with any potential adoption not likely occurring before Debian 14 [(Source)](https://forums.debian.net/viewtopic.php?t=162963) |
| helloSystem | :question: Unclear | Consideration of XLibre requested [(Source)](https://github.com/helloSystem/iso/issues/575) |
| Linux Mint | :question: Unclear | "Let us wait and see how things will evolve." [(Source)](https://forums.linuxmint.com/viewtopic.php?t=448452) |
| MX Linux | :question: Unclear | "Topic Locked - out of control" [(Source)](https://forum.mxlinux.org/viewtopic.php?p=823169#p823169) |
| OpenBSD | :question: Unclear | They have their own version of X.Org 7.7 called Xenocara [(Source)](https://www.xenocara.org/) |
| openSUSE | :question: Unclear | There were some discussions on their forums. (Sources: [1](https://forums.opensuse.org/t/xlibre-is-a-fork-of-the-xorg-xserver-with-lots-of-code-cleanups-and-enhanced-functionality/185990) [2](https://forums.opensuse.org/t/official-stance-on-dropping-x11-from-major-release-16/182102/11)) |
| Slackware | :question: Unclear | Patrick Volkerding: "I try to keep an open mind." [(Source)](https://www.linuxquestions.org/questions/slackware-14/xlibre-xserver-4175751344/page11.html#post6579522) |
| Void Linux | :question: Unclear | "Let's wait for some dust to settle ..." [(Source)](https://github.com/void-linux/void-packages/issues/55923#issuecomment-2994251545) |
| Ubuntu MATE | :question: Unclear | "X11/Xorg will still be available for 25.10 & is expected for 26.04 LTS if you're using other desktop/WMs." [(Source)](https://ubuntu-mate.community/t/ubuntu-joins-the-movement-x11-officially-being-phased-out/29460/4) |
| ... | :question: Unclear | ... |

It is still unclear whether your distribution of choice will support XLibre? Then please have a look at our [:speech_balloon: XLibre on Other Distributions Discussion](https://github.com/orgs/X11Libre/discussions/212).

## Desktop environments

This section lists desktop environments and their support for X11.

### Current support for X11

| DE | Works on Xlibre | Remarks |
|-|-|-|
| Budgie | :question: but should | |
| Cinnamon | :white_check_mark: works | |
| Enlightenment | :question: but should | |
| GNOME | :question: but should | |
| KDE | :white_check_mark: works | KDE lists XLibre as [Packages to avoid installing](https://community.kde.org/Distributions/Packaging_Recommendations#Packages_to_avoid_installing) |
| LXQt | :question: but should | |
| MATE | :white_check_mark: works | |
| Moksha | :question: but should | |
| TDE | ✅ works | |
| XFCE | :white_check_mark: works | |
| ... | :question: but should | ... |

A side note: Please feel free to change the status accordingly if you use one of the above mentioned desktop environments with XLibre.

### Future support for X11

| DE | Remarks |
| - | - |
| :white_check_mark:&nbsp;**Cinnamon** | is X11 by default with work in progress Wayland support [(Source)](https://forums.linuxmint.com/viewtopic.php?t=411761) |
| :white_check_mark:&nbsp;**Enlightenment** | is X11 by default with work in progress Wayland support (Sources [1](https://www.enlightenment.org) [2](https://www.enlightenment.org/about-wayland)) |
| :white_check_mark: **MATE** | is X11 by default with work in progress Wayland support [(Source)](https://github.com/mate-desktop/mate-wayland-session) |
| :white_check_mark: **LXQt** | is X11 by default with work in progress Wayland support (Sources: [1](https://lxqt-project.org/blog/2024/04/15/wayland_faq/) [2](https://lxqt-project.org/release/2024/11/05/release-lxqt-2-1-0/)) |
| :white_check_mark: **Moksha** | Moksha is based on Enlightenment DR17 for X11 and supports Wayland clients [(Source)](https://github.com/JeffHoogland/moksha/blob/ccc2f64f37aad28b72aea14c14bbfdda5dd11cf1/configure.ac#L861) |
| :white_check_mark: **TDE** | is X11 only without publicly available plans for Wayland support |
| :white_check_mark: **XFCE** | is X11 by default with work in progress Wayland support [(Source)](https://wiki.xfce.org/releng/wayland_roadmap) |
| :white_check_mark: **...** | ... |

### No future support for X11

| DE | Remarks |
| - | - |
| :exclamation:&nbsp;**Budgie** | "Budgie 10.10+ will be Wayland only." [(Source)](https://github.com/BuddiesOfBudgie/budgie-desktop/discussions/733#discussioncomment-13546905) |
| :exclamation:&nbsp;**GNOME** | GNOME 50 will remove X11 support entirely [(Source)](https://blogs.gnome.org/alatiera/2025/06/08/the-x11-session-removal/) |
| :exclamation:&nbsp;**KDE** | KDE Plasma 7 will be Wayland only [(Source)](https://pointieststick.com/2025/06/21/about-plasmas-x11-session/) |
| :exclamation:&nbsp;... | ... |

### Unclear support for X11

| DE | Remarks |
|-|-|
| :question:... ||

## Display Managers

This section lists display managers and their support for X11.

### Current support for X11

| DM | DE | Works on Xlibre | Remarks |
|-|-|-|-|
| dtlogin | CDE | :question:&nbsp;but&nbsp;should | Rarely packaged by distributions, systemd logind free |
| Entrance | Enlightenment | :question: but should | systemd logind free |
| GDM | GNOME | :white_check_mark: works |  |
| LightDM | (agnostic) | :white_check_mark: works |  |
| SDDM | KDE/LXQt | :white_check_mark: works |  |
| SLiM | (agnostic) | :white_check_mark: works | systemd logind free |
| TDM | TDE |  :white_check_mark: works | Rarely packaged by distributions but third-party packages [availabe](https://wiki.trinitydesktop.org/Category:Documentation#Installing_from_a_Package_Manager), systemd logind free (though supports both systemd and elogind). |
| XDM | (agnostic) | :question: but should | |
| ... | ... | :question: but should | ... |

A side note: Please feel free to change the status accordingly if you use one of the above mentioned display managers with XLibre.

### No future support for X11

| DM | DE | Remarks |
|-|-|-|
| :exclamation: GDM | GNOME | GNOME 50 will remove X11 support entirely [Source](https://blogs.gnome.org/alatiera/2025/06/08/the-x11-session-removal/) |

### Unclear future support for X11

| DM | DE | Remarks |
|-|-|-|
| :question:&nbsp;SDDM | KDE | SDDM will be replaced by the Plasma Login Manager in KDE Plasma 7 ([Source](https://blog.davidedmundson.co.uk/blog/a-roadmap-for-a-modern-plasma-login-manager/)). But the Plasma Login Manager may still be able to start an X11 session. ([Source](https://invent.kde.org/plasma/plasma-login-manager/-/blob/752fcbd2bc8e1009601b798668ea74447b771c47/CMakeLists.txt#L127)) |


## References

* https://linuxiac.com/the-curious-case-of-xlibre-xserver/
* [XLibre: The Middle Finger to IBM That Could Save Linux](https://www.youtube.com/watch?v=rwTo6wvX768)
* [Dedoimedo: Long live Xorg, I mean Xlibre!](https://www.dedoimedo.com/computers/xlibre.html)
* [Comparison of X Window System desktop environments - Wikipedia](https://en.wikipedia.org/wiki/Comparison_of_X_Window_System_desktop_environments)
* https://en.wikipedia.org/wiki/X_display_manager
* [Display manager - ArchWiki](https://wiki.archlinux.org/title/Display_manager)
* https://github.com/orgs/X11Libre/discussions