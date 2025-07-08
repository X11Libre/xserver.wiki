This page shall collect supported graphics devices and XLibre drivers that are supporting them.
Those that are working with several drivers shall have separate entries.

## AMD

| Model | Driver | Remarks |
|-|-|-|
| Radeon RX 5000 series | amdgpu ||

## Intel

| Model | Driver | Remarks |
|-|-|-|
|UHD Graphics 620|modesetting||
|HD Graphics 4000|modesetting|Performs better than the DDX intel driver and has no tearing.|
|HD Graphics 4000|intel||

## Nvidia

| Model | Kernel Driver | X Driver | Remarks |
|-|-|-|-|
| RTX 40 series | Nvidia Open Kernel Module | Nvidia | |
| | | modesetting | no acceleration (glamor) |
| | Nvidia Proprietary | Nvidia | |
| | | modesetting | no acceleration (glamor) |
| | nouveau | modesetting | no acceleration (glamor) |


## Misc older onboard chips

| Model | Driver | Remarks |
|-|-|-|
