# Building from Source

`scripts/setup-qemu.sh` downloads QEMU 11.1.2, adds the device and the
patches, and builds `build-qemu/qemu-11.1.2/build/qemu-system-x86_64` and
the option ROM. `snowleopard/build-ovmf.sh` builds OVMF with the card's
graphics driver into `snowleopard/work/fw/`.

## Linux (Ubuntu 24.04)

```
sudo apt install build-essential ninja-build meson python3 pkg-config libglib2.0-dev \
    libpixman-1-dev libgtk-3-dev libslirp-dev libpng-dev zlib1g-dev curl xz-utils \
    libvulkan-dev libshaderc-dev glslang-tools
sudo apt install git uuid-dev nasm acpica-tools dosfstools mtools unzip
scripts/setup-qemu.sh
snowleopard/build-ovmf.sh
```

Other distributions: the same packages by their names (Arch: `shaderc`,
`vulkan-headers`, `gtk3`, `edk2-ovmf`, and so on).

## Apple silicon Mac (Homebrew)

```
brew install ninja meson pkg-config glib pixman libslirp libpng sdl2 python@3.13 \
    molten-vk vulkan-loader vulkan-headers shaderc glslang \
    nasm acpica mtools dosfstools x86_64-elf-gcc x86_64-elf-binutils
scripts/setup-qemu.sh
snowleopard/build-ovmf.sh
```

## Intel Mac (MacPorts)

Homebrew's installer no longer runs on Intel Macs; install
[MacPorts](https://www.macports.org/install.php), then:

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

`scripts/package/build-release.sh NAME OUTDIR` builds a relocatable package
like the ones on the Releases page. Pushing a tag such as `v2026.11.02` runs
`.github/workflows/release.yml`, which builds all three and publishes a
release.
