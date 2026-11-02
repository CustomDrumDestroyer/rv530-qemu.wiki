# rv530-qemu wiki

rv530-qemu runs **Mac OS X 10.6 Snow Leopard** in QEMU with **Quartz Extreme
and Core Image enabled**, without GPU passthrough. It emulates an ATI Radeon
X1600 (RV530) closely enough that Apple's own, unmodified ATI drivers use it,
and runs the card's 3D work on your GPU through Vulkan.

![The Snow Leopard desktop on the emulated X1600](https://raw.githubusercontent.com/CustomDrumDestroyer/rv530-qemu/main/docs/img/snowleopard-desktop.png)

## Start here

1. **[[Getting Started]]**: pick a host, download a pre-built package (or
   build one), and check what you need.
2. **[[Installing Snow Leopard]]**: from your own install media to the
   accelerated desktop.
3. **[[Features]]**: what you can turn on in the VM, such as drag and drop,
   clipboard sync, resizing, and sound.
4. **[[Troubleshooting]]** and the **[[FAQ]]** when something goes wrong or
   you have a question.

For developers: **[[Building from Source]]**, and the repository's
[README](https://github.com/CustomDrumDestroyer/rv530-qemu#readme), which
documents every device property, environment variable, and test.

## Supported hosts

| Host | How the guest runs | Graphics | Stability |
| --- | --- | --- | --- |
| x86_64 Linux | KVM (fastest) | Vulkan on your GPU | **Most stable**: the reference host, where the project is developed and tested most |
| Intel Mac | Hypervisor.framework | Vulkan on MoltenVK | Newer and less tested |
| Apple silicon Mac | TCG emulation (several times slower) | Vulkan on MoltenVK | **Least stable**: the guest's CPU is emulated, and timing-sensitive problems (stalls, stale screen content) show up here first |

If you can choose, use an x86_64 Linux host.

This is a proof of concept and a work in progress, prepared with AI
assistance and provided as is, without warranty. Found a bug? Please
[open an issue](https://github.com/CustomDrumDestroyer/rv530-qemu/issues).
