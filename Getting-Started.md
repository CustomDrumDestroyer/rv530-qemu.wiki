# Getting Started

## What you need

- **A host:** x86_64 Linux with KVM, an Intel Mac, or an Apple silicon Mac.
  - x86_64 Linux is the most stable host. It is the reference host. We
    develop and test the project mostly on this host.
  - An Apple silicon Mac is the least stable host. On this host, TCG emulates
    the CPU of the x86 guest. TCG is slower, and problems that depend on
    timing occur first on it.
  - An Intel Mac runs the guest under Hypervisor.framework. Its stability is
    between the two other hosts.
  - 8 GB of RAM or more is satisfactory. By default, the guest uses 4 GB
    (2 GB under TCG on Apple silicon).
- **A GPU with Vulkan 1.3** (fragment shader interlock and
  `VK_EXT_external_memory_host`) for the fast path: NVIDIA and AMD on Linux,
  or any Mac GPU through MoltenVK. Without such a GPU, the 3D engine of the
  card runs on the CPU path. The CPU path works, but it is slower.
- **A Mac OS X 10.6 install DVD image** (`.iso` or `.dmg`) that you own.
  The project does not contain anything from Apple.
  - The license of the Mac OS X 10.6 client does not permit it to run in a
    virtual machine. The license of Mac OS X Server 10.6 permits this. Make
    sure that you have a license for your use.
- **The SMC key** that the QEMU `isa-applesmc` device gives to the guest. The
  key belongs to Apple. The project does not contain it. You must get it
  yourself. You can read it from the SMC of a real Mac.

## Option 1: a pre-built package

Download the package for your host from the
[Releases](https://github.com/CustomDrumDestroyer/rv530-qemu/releases) page:

| Package | Host |
| --- | --- |
| `rv530-qemu-*-linux-x86_64.tar.gz` | x86_64 Linux with glibc 2.35 or later (Ubuntu 22.04, Debian 12, Fedora, Arch, and similar), with GTK 3 and a Vulkan driver |
| `rv530-qemu-*-macos-arm64.tar.gz` | Apple silicon Macs |
| `rv530-qemu-*-macos-x86_64.tar.gz` | Intel Macs |

Unpack the package in any location. It contains QEMU with the device, OVMF
firmware with the graphics driver of the card, the option ROM, and all the
scripts. Thus you do not need to compile anything.

**On a Mac**, the packages are not notarized. Thus Gatekeeper blocks them at
first. After you unpack a package, run this command one time in Terminal:

```
xattr -dr com.apple.quarantine rv530-qemu-*-macos-*
```

To build the boot volume, you also need `dosfstools` and `mtools`:

- On Apple silicon, get them from Homebrew.
- On Intel, get them from MacPorts. Homebrew does not install on Intel Macs
  now.
- On Linux, install the `dosfstools`, `mtools`, `unzip`, and `python3`
  packages of your distribution.

## Option 2: build it yourself

See **[[Building from Source]]**.

## Next

Continue with **[[Installing Snow Leopard]]**.
