Welcome to the Xyris project! This guide is will detail the software necessary to build the Xyris kernel and all related software. Fortunately, Xyris has a lot of work put into the build system which should make it easier to work with than other projects.

While it it recommended that a Linux system is used, macOS is also viable. Unfortunately Windows is not officially supported, though it should be possible to get working. If you are new to Linux and development on Linux, it is recommended that you use Virtual Machine software, like [VMWare Player](https://www.vmware.com/products/workstation-player.html) or [VMWare Fusion](https://www.vmware.com/products/fusion.html), to run Ubuntu. Both version of VMWare have free, non-commercial licenses available. While some may disagree with the decision to recommend Ubuntu, it has all of the packages needed to work on Xyris, and it is usually beginner friendly.

### Important Notes

This wiki assumes that the end user will be building Xyris on an x86(_64) machine. If this assumption is true, continue to the **Required Packages (Standard Method)** section.

While Docker will work for other architectures, such as Apple's M-series ARM processors, the performance will be significantly degraded. As such, it may be more desirable to compile the toolchain manually for non-x86(_64) host machines.

#### Apple M-series

Currently GCC does not support compiling for Apple's M-series processors. However, there is a `brew` package that uses a patched branch of GCC 11.1.0, which is one version behind the `xyris-build` Docker image's copy of GCC. There should not be any noticeable difference.

Please ensure the Xcode Command Line Tools are installed:
* `xcode-select --install`

The following packages should be installed via `brew`:
* `i686-elf-binutils`
* `i686-elf-gcc`
* `nasm`
* `qemu`
* `make`

Xyris also requires [`echfs-utils`](https://github.com/echfs/echfs). The `fuse` binary **does not work** and can cause macOS to completely freeze and require a hard restart.

Unfortunately, because `parted` is not available on macOS, it is currently impossible to build a bootable image without using `xyris-build`. It is recommended that all development and compilation be done using the native toolchain and bootable images be made with the use of the Docker image until an alternative to `parted` is found. We apologize for the inconvenience.

### Required Packages (Standard Method)
* Python 3
    * PiP 3 (Python Package Manager)
* Docker (Instructions [here](https://linuxize.com/post/how-to-install-and-use-docker-on-ubuntu-20-04/) for Ubuntu)
* `make`
* `qemu`
    * `qemu-system-i386`

That's it! Because Xyris uses Docker, very few packages need to be installed on the host system. This helps ensure that all software being used for compilation is managed by the Xyris contributors and that all software used by all contributors is of the same version and configuration.

Once Python 3 is installed along with PiP 3, install the [`scuba`](https://pypi.org/project/scuba/) package. Scuba is an easy to use Docker image wrapper that allows for easy to use compilation commands.

Details on Scuba are available on [its Github page](https://pypi.org/project/scuba/).

### Contributing (Quick Start)

If you plan on contributing to Xyris, please fork the repository so you can open Merge Requests. Once forked, replace the URLs in the following steps with the URL to the appropriate fork.

0. Install required packages (and optional packages to run Xyris using official methods)
1. Create a PAT for Docker, as described [here](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry#authenticating-to-the-container-registry). Following these steps allows `scuba` to access Github's Docker registry.
    * Create a new PAT (Personal Access Token) [here](https://github.com/settings/tokens/new?scopes=read:packages).
    * Copy the generated PAT token.
    * Login to the Github registry and enter your PAT.
2. Clone the Repo (SSH: `git clone git@github.com:XyrisOS/xyris.git` HTTPS: `https://github.com/XyrisOS/xyris.git`)
3. Update Git Submodules (`git submodule update --init`)
4. Build kernel (`scuba build`)
5. Build image (`scuba image`)
6. Run in Qemu (`make run`)

### Scuba Commands

The following scuba commands are available in order to simplify common tasks.

Execute these commands as `scuba [command]`.

#### Building
* build: Default build target
* clean: Remove all build products
* debug: Build the kernel in debug mode
* release: Build the kernel in release mode
#### Distribution
* image: Build the default Xyris image
* img:  Build a Xyris image in `.img` format
* iso: Build a Xyris image in `.iso` format
#### Testing
* test:  Build and run the unit tests (no standard output)
* test-verbose: Build and run unit tests (with standard output)

### Running

The Xyris docker image used by Scuba does not have `Qemu` installed, which is what the Xyris contributors use by default. If `make` and `qemu-system-i386` are both installed, then the `make run` command can be used to launch the Xyris `.img` image in Qemu. Otherwise, Virtual Machine software such as Virtualbox, VMWare, or Bochs should work, though they are not officially supported.

Additionally, VSCode is the IDE of choice for Xyris development, and as such, there are pre-made tasks for building, testing, and running Xyris.