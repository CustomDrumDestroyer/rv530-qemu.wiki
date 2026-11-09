# Troubleshooting

## macOS says that the app "cannot be opened" or is from an unidentified developer

The packages are not notarized. Run `xattr -dr com.apple.quarantine` one time
on the unpacked folder (see [[Getting Started]]).

## "rv530: Vulkan backend unavailable, using the CPU path: …"

QEMU prints the reason. The guest still works, but the CPU does the 3D work of
the card.

- **"no Vulkan 1.3 device with external_memory_host, pixel interlock and
  fragment stores"**: the driver of the GPU does not have a feature that the
  backend needs. Update the driver. NVIDIA and AMD on Linux, and Mac GPUs
  through MoltenVK, have these features.
- **"Metal device … is not in MTLGPUFamilyMac2, which MoltenVK needs"**: the
  GPU of the Mac cannot run MoltenVK. This occurs when macOS itself runs in a
  virtual machine with a paravirtualized GPU.
- **"no Vulkan devices"**: no Vulkan driver is installed. On Linux, install
  the Vulkan driver package for your GPU, for example `mesa-vulkan-drivers` or
  the NVIDIA driver.

`RV530_VK_STATS=1` prints the number of draws on the GPU and on the CPU every
two seconds.

## The guest stops on a blue screen after a period without use

This is a known issue. When Mac OS X puts the display to sleep, the emulated
card can leave a display interrupt pending. Then the ATI driver loops in its
interrupt handler. The screen becomes solid blue, and the guest does not
respond.

Reset the VM. Then turn off display sleep in the guest:

```
sudo pmset -a sleep 0 displaysleep 0 disksleep 0
```

## All operations are slow on an Apple silicon Mac

On this host, the x86 guest runs under TCG emulation. TCG is several times
slower than KVM or Hypervisor.framework. Give the guest more vCPUs (`SMP=N`):
the command processor of the card runs in the vCPU that sends the work.

## The installer stops at "Still waiting for root device"

The install image is a bare HFS+ volume. First, make a bootable disk from it
with `snowleopard/make-installer.py`.

## ssh into the guest does not answer

With several vCPUs, the on-demand sshd of Snow Leopard sometimes does not
start early in the boot. `snowleopard/README.md` ("ssh into the guest") shows
how to run sshd as a plain LaunchDaemon.

## Mavericks stops before the Apple logo, with no message

The kernel cache of the Mavericks volume is missing or incomplete. The
`boot.efi` of 10.9 then stops with no message. Start the installer again, and
run `kextcache` with `-prelinked-kernel` for the Mavericks volume (see
[[Radeon HD 5770 and Mavericks]]).

## ssh into Mavericks closes at once

The sshd of 10.9 offers the AES-GCM ciphers, but it fails when a client selects
one. Select another cipher, and allow the RSA host key:

```
ssh -c aes128-ctr -o HostKeyAlgorithms=+ssh-rsa -p <port> <user>@127.0.0.1
```

## The Escape key does not work in Mavericks

When Speakable Items is on, Escape is its listening key. A round window with
"Esc" then shows on the screen. Turn off Speakable Items in System Preferences
→ Accessibility.

## The first boot after an update is slow, or the guest panics

An update can change the shaders of the device. Then the first boot compiles
all pipelines again. Do this boot with `SMP=1`. Later boots use the cache in
`~/.cache/rv530/evergreen`.

## Do you still have a problem?

[Open an issue](https://github.com/CustomDrumDestroyer/rv530-qemu/issues).
Include these items:

- Your host (OS, CPU, and GPU).
- The package or commit that you use.
- The command.
- The last part of `snowleopard/work/qemu.log` and
  `snowleopard/work/serial.log`.

Please do not attach Apple software, install media, disk images, or your SMC
key.
