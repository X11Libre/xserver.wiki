This page shall collect supported graphics devices and XLibre drivers that are supporting them.
Those that are working with several drivers shall have separate entries. If you are unsure whether to add something or make a change to this page, just [talk about it](https://github.com/orgs/X11Libre/discussions/272).

## AMD

| Model | Driver | Remarks |
|-|-|-|
| Radeon RX 5000 series | [amdgpu](https://github.com/X11Libre/xf86-video-amdgpu) ||
| AMD Radeon R7 Graphics (Carizzo) APU | [amdgpu](https://github.com/X11Libre/xf86-video-amdgpu) | 25.0.0.13: works |
| AMD Radeon R7 Graphics (Carizzo) APU | modesetting | 25.0.0.13: crashes, stable Xorg works |

## Intel

| Model | Driver | Remarks |
|-|-|-|
|UHD Graphics 620|modesetting||
|HD Graphics 4000|modesetting|Performs better than the DDX intel driver below and has no tearing.|
|HD Graphics 4000|[intel](https://github.com/X11Libre/xf86-video-intel)||
|HD Graphics 3000|modesetting| 25.0.0.13: works |

## Nvidia

| Model | Kernel Driver | X Driver | Remarks |
|-|-|-|-|
| RTX 40 series | Nvidia Open Kernel Module | Nvidia | |
| | | modesetting | buggy |
| | Nvidia Proprietary | Nvidia | |
| | | modesetting | buggy |
| | nouveau | modesetting | no acceleration (glamor) |
| RTX 30 mobile series | Nvidia Proprietary | Nvidia | |
| RTX 3070 | Nvidia Proprietary | Nvidia | |
| Geforce GTX 1050/1070 | Nvidia Proprietary | Nvidia 570-575 |
| Geforce GT 710 | nouveau | xlibre-video-nouveau | |
| Geforce GT 710 | Nvidia Proprietary | Nvidia 470 | works with patch (not yet merged) |
| Quadro K1000m (Kepler) | Nvidia Proprietary | Nvidia 470 | works with patch (not yet merged) |
| GTX 970 (Maxwell 2.0) | Nvidia Proprietary | Nvidia 550.144.03 | Everything works perfectly, including all display outputs. |

## Misc older onboard chips

| Model | Driver | Remarks |
|-|-|-|


## References
* [List of GPUs supported by Legacy GPU driver series - NVIDIA](https://www.nvidia.com/en-us/drivers/unix/legacy-gpu/)