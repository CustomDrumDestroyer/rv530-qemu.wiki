# Building from Source

`scripts/setup-qemu.sh` downloads QEMU 11.1.3 and adds the device and the
patches. Then it builds `build-qemu/qemu-11.1.3/build/qemu-system-x86_64` and
the option ROM. `snowleopard/build-ovmf.sh` builds OVMF with the graphics
driver of the card into `snowleopard/work/fw/`.

## Linux (Ubuntu 24.04)

```
sudo apt install build-essential ninja-build meson python3 pkg-config libglib2.0-dev \
    libpixman-1-dev libgtk-3-dev libslirp-dev libpng-dev zlib1g-dev curl xz-utils \
    libvulkan-dev libshaderc-dev glslang-tools
sudo apt install git uuid-dev nasm acpica-tools dosfstools mtools unzip
scripts/setup-qemu.sh
snowleopard/build-ovmf.sh
```

Other distributions: install the same packages with their names in that
distribution (Arch: `shaderc`, `vulkan-headers`, `gtk3`, `edk2-ovmf`, and
more).

## Apple silicon Mac (Homebrew)

```
brew install ninja meson pkg-config glib pixman libslirp libpng sdl2 python@3.13 \
    molten-vk vulkan-loader vulkan-headers shaderc glslang \
    nasm acpica mtools dosfstools x86_64-elf-gcc x86_64-elf-binutils
scripts/setup-qemu.sh
snowleopard/build-ovmf.sh
```

## Intel Mac (MacPorts)

The Homebrew installer does not run on Intel Macs now. Install
[MacPorts](https://www.macports.org/install.php). Then run:

```
sudo port install ninja meson pkgconfig glib2 libpixman libslirp libpng libsdl2 python313 \
    MoltenVK vulkan-loader vulkan-headers shaderc glslang \
    nasm acpica mtools dosfstools x86_64-elf-gcc x86_64-elf-binutils
scripts/setup-qemu.sh
snowleopard/build-ovmf.sh
```

## Tests

```
make -C qemu/hw/display/rv530/tests/pvs check
make -C qemu/hw/display/rv530/tests/us check
make -C qemu/hw/display/rv530/tests/raster check
make -C qemu/hw/display/rv530/tests/tex check
make -C qemu/hw/display/rv530/tests/vk && RV530_VK_SYNC_COMPILE=1 qemu/hw/display/rv530/tests/vk/test_vk
```

On macOS, add `CC=clang`.

## Making a package

`scripts/package/build-release.sh NAME OUTDIR` builds a relocatable package,
the same as the packages on the Releases page. When you push a tag such as
`v2026.11.02`, `.github/workflows/release.yml` runs. It builds all three
packages and publishes a release.
