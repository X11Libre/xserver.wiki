This page shall collect supported graphics devices and XLibre drivers that are supporting them.
Those that are working with several drivers shall have separate entries. If you are unsure whether to add something or make a change to this page, just [talk about it](https://github.com/orgs/X11Libre/discussions/272).

## AMD

| Model | Driver | Remarks |
|-|-|-|
| Radeon RX 5000 series | [amdgpu](https://github.com/X11Libre/xf86-video-amdgpu) ||

## Intel

| Model | Driver | Remarks |
|-|-|-|
|UHD Graphics 620|modesetting||
|HD Graphics 4000|modesetting|Performs better than the DDX intel driver below and has no tearing.|
|HD Graphics 4000|[intel](https://github.com/X11Libre/xf86-video-intel)||

## Nvidia

| Model | Kernel Driver | X Driver | Remarks |
|-|-|-|-|
| RTX 40 series | Nvidia Open Kernel Module | Nvidia | |
| | | modesetting | no acceleration (glamor) in stable, buggy in master |
| | Nvidia Proprietary | Nvidia | |
| | | modesetting | no acceleration (glamor) in stable, buggy in master |
| | nouveau | modesetting | no acceleration (glamor) |
| RTX 30 mobile series | Nvidia Proprietary | Nvidia | |
| Geforce 1050 Ti | Nvidia Proprietary | Nvidia 570-575 |
| Geforce GT 710 | nouveau | xlibre-video-nouveau | |
| Geforce GT 710 | Nvidia Proprietary | Nvidia 470 | X starts, patch not yet in master, still buggy |
| Quadro K1000m (Kepler) | Nvidia Proprietary | Nvidia 470 | X starts, patch not yet in master, still buggy |
| GTX 970 (Maxwell 2.0) | Nvidia Proprietary | Nvidia 550.144.03 | Everything works (Except LightDM, I installed gdm3 instead.), no other issues. All display outputs work. |

## Misc older onboard chips

| Model | Driver | Remarks |
|-|-|-|


## References
* [List of GPUs supported by Legacy GPU driver series - NVIDIA](https://www.nvidia.com/en-us/drivers/unix/legacy-gpu/)