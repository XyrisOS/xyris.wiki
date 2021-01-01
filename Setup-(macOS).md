# Setup (macOS)

In order to compile and run Panix on macOS, some packages must first be installed using the [Brew](https://brew.sh/) package manager. Many of these packages likely exist for the MacPorts package manager, but Brew is recommended due to it not requiring `sudo` and having better dependency management.

## Required Packages
* dosfstools
* make (GNU make)
* mtools
* qemu
* util-linux
* xorriso

## Recommended Packages
* [scuba](https://github.com/JonathonReinhart/scuba)
* docker
* doxygen

## Non-Packaged Binaries

In order to compile Panix with GRUB support, GRUB must first be compiled for macOS. Instructions for doing so can be found on the OSDev Wiki [here](https://wiki.osdev.org/GRUB#Installing_GRUB_2_on_OS_X).
