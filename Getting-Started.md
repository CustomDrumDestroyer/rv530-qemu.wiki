# Getting Started

## What you need

- **A host:** x86_64 Linux with KVM, an Intel Mac, or an Apple silicon Mac.
  x86_64 Linux is the most stable: it is the reference host, where the
  project is developed and tested most. An Apple silicon Mac is the least
  stable, because the x86 guest's CPU is emulated there (TCG), which is
  slower and brings out timing-sensitive problems first; an Intel Mac, which
  runs the guest under Hypervisor.framework, is in between.
  8 GB of RAM or more is comfortable; the guest uses 4 GB by default (2 GB
  under TCG on Apple silicon).
- **A GPU with Vulkan 1.3** (fragment shader interlock and
  `VK_EXT_external_memory_host`) for the fast path: NVIDIA and AMD on Linux,
  or any Mac GPU through MoltenVK. Without one, the card's 3D engine runs on
  the CPU path, which works but is slower.
- **A Mac OS X 10.6 install DVD image** (`.iso` or `.dmg`) that you own.
  Nothing from Apple is included. The Mac OS X 10.6 client license does not
  permit running it in a virtual machine; Mac OS X Server 10.6's license
  does, so make sure your use is licensed.
- **The SMC key** that QEMU's `isa-applesmc` presents to the guest. It is
  Apple's, it is not included, and you must obtain it yourself (it can be
  read from a real Mac's SMC).

## Option 1: a pre-built package

Download the package for your host from the
[Releases](https://github.com/CustomDrumDestroyer/rv530-qemu/releases) page:

| Package | Host |
| --- | --- |
| `rv530-qemu-*-linux-x86_64.tar.gz` | x86_64 Linux with glibc 2.35 or later (Ubuntu 22.04, Debian 12, Fedora, Arch, and similar), with GTK 3 and a Vulkan driver |
| `rv530-qemu-*-macos-arm64.tar.gz` | Apple silicon Macs |
| `rv530-qemu-*-macos-x86_64.tar.gz` | Intel Macs |

Unpack it anywhere. It contains QEMU with the device, OVMF firmware with the
card's graphics driver, the option ROM, and all the scripts, so there is
nothing to compile.

**On a Mac**, the packages are not notarized, so Gatekeeper blocks them at
first. After unpacking, run this once in Terminal:

```
xattr -dr com.apple.quarantine rv530-qemu-*-macos-*
```

You also need `dosfstools` and `mtools` to build the boot volume, from
Homebrew (Apple silicon) or MacPorts (Intel; Homebrew no longer installs on
Intel Macs). On Linux, install your distribution's `dosfstools`, `mtools`,
`unzip`, and `python3`.

## Option 2: build it yourself

See **[[Building from Source]]**.

## Next

Continue with **[[Installing Snow Leopard]]**.
