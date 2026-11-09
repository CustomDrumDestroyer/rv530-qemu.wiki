# rv530-qemu wiki

rv530-qemu runs **Mac OS X 10.6 Snow Leopard** in QEMU with **Quartz Extreme
and Core Image enabled**. Mac OS X 10.5 (Leopard) and 10.7 (Lion) also run.
OS X 10.9 (Mavericks) runs on the experimental Radeon HD 5770 device (see
[[Radeon HD 5770 and Mavericks]]). You do not need GPU passthrough. The project emulates
an ATI Radeon X1600 (RV530). The emulation is sufficiently accurate for the ATI
drivers from Apple to use it, without changes to the drivers. The 3D work of
the card runs on your GPU through Vulkan.

![The Snow Leopard desktop on the emulated X1600](https://raw.githubusercontent.com/CustomDrumDestroyer/rv530-qemu/main/docs/img/snowleopard-desktop.png)

## Start here

1. **[[Getting Started]]**: select a host, download a pre-built package (or
   build one), and check what you need.
2. **[[Installing Snow Leopard]]**: from your own install media to the
   accelerated desktop.
3. **[[Features]]**: the items that you can turn on in the VM, for example drag
   and drop, clipboard sync, resizing, and sound.
4. **[[Radeon HD 5770 and Mavericks]]**: the second, experimental device, and
   OS X 10.9.
5. **[[Troubleshooting]]** and the **[[FAQ]]**: use them when something does
   not work or when you have a question.

For developers: **[[Building from Source]]**, and the
[README](https://github.com/CustomDrumDestroyer/rv530-qemu#readme) of the
repository. The README gives all the device properties, environment variables,
and tests.

## Supported hosts

| Host | How the guest runs | Graphics | Stability |
| --- | --- | --- | --- |
| x86_64 Linux | KVM (fastest) | Vulkan on your GPU | **Most stable**: the reference host. We develop and test the project mostly on this host |
| Intel Mac | Hypervisor.framework | Vulkan on MoltenVK | Newer and less tested |
| Apple silicon Mac | TCG emulation (several times slower) | Vulkan on MoltenVK | **Least stable**: TCG emulates the CPU of the guest. Problems that depend on timing (stalls, stale screen content) occur on this host first |
| x86_64 Windows 10 or 11 | TCG emulation (several times slower), in the MSYS2 shell | Vulkan on your GPU (not tested yet), or the CPU path | **Experimental**: see "Windows hosts" in the README |

If you can select the host, use an x86_64 Linux host.

This project is a proof of concept and a work in progress. We prepared it with
AI tools. We supply it as is, without warranty. If you find a bug, please
[open an issue](https://github.com/CustomDrumDestroyer/rv530-qemu/issues).
