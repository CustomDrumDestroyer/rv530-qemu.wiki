# Troubleshooting

## macOS says the app "cannot be opened" or is from an unidentified developer

The packages are not notarized. Run `xattr -dr com.apple.quarantine` on the
unpacked folder once (see [[Getting Started]]).

## "rv530: Vulkan backend unavailable, using the CPU path: …"

QEMU prints why. The guest still works, with the card's 3D work on the CPU.

- **"no Vulkan 1.3 device with external_memory_host, pixel interlock and
  fragment stores"**: the GPU's driver lacks a feature the backend needs.
  Update the driver; NVIDIA and AMD on Linux, and Mac GPUs through MoltenVK,
  have them.
- **"Metal device … is not in MTLGPUFamilyMac2, which MoltenVK needs"**: the
  Mac's GPU cannot run MoltenVK. This happens when macOS itself runs in a
  virtual machine with a paravirtualized GPU.
- **"no Vulkan devices"**: no Vulkan driver is installed (Linux: your GPU's
  Vulkan driver package, e.g. `mesa-vulkan-drivers` or NVIDIA's).

`RV530_VK_STATS=1` prints how many draws ran on the GPU and how many on the
CPU every two seconds.

## The guest hangs on a blue screen after being left alone

A known issue: when Mac OS X puts the display to sleep, the emulated card can
leave a display interrupt pending, and the ATI driver spins in its interrupt
handler. The screen turns solid blue and the guest stops responding. Reset
the VM, then turn display sleep off in the guest:

```
sudo pmset -a sleep 0 displaysleep 0 disksleep 0
```

## Everything is slow on an Apple silicon Mac

The x86 guest runs under TCG emulation there, which is several times slower
than KVM or Hypervisor.framework. Give it more vCPUs (`SMP=N`): the card's
command processor runs in the vCPU that submits the work.

## The installer stops at "Still waiting for root device"

The install image is a bare HFS+ volume. Make a bootable disk from it with
`snowleopard/make-installer.py` first.

## ssh into the guest does not answer

With several vCPUs, Snow Leopard's on-demand sshd sometimes fails to start
early in boot. `snowleopard/README.md` ("ssh into the guest") shows how to
run sshd as a plain LaunchDaemon instead.

## Still stuck?

[Open an issue](https://github.com/CustomDrumDestroyer/rv530-qemu/issues)
with your host (OS, CPU, and GPU), the package or commit you use, the
command, and the end of `snowleopard/work/qemu.log` and
`snowleopard/work/serial.log`. Please do not attach Apple software, install
media, disk images, or your SMC key.
