# Radeon HD 5770 and Mavericks

The project has a second, experimental graphics device: `radeon-hd5770`. It
emulates an ATI Radeon HD 5770 (Juniper, Evergreen family). Mac OS X 10.6,
10.7, and OS X 10.9 (Mavericks) run on it with the drivers from Apple. The
vertex, pixel, and compute shaders run on your GPU through Vulkan. The device
uses a synthetic AtomBIOS, so you do not need a VBIOS dump.

Use the Radeon X1600 (the default device) for Snow Leopard. Use the HD 5770 for
Mavericks, because Mavericks does not have drivers for the X1600.

![Mission Control in Mavericks on the emulated HD 5770](https://raw.githubusercontent.com/CustomDrumDestroyer/rv530-qemu/main/docs/img/mavericks-qe-missioncontrol.png)

Mission Control in Mavericks at 1920 x 1080, with Chess and the Nexuiz
`bench1` demo open.

## What works

| Guest | Result |
| --- | --- |
| 10.6.8 (Snow Leopard) | Quartz Extreme, Core Image, Exposé, Front Row, QuickTime, Chess. Nexuiz `bench1`: 28 frames per second |
| 10.7.5 (Lion) | Quartz Extreme, Core Image, Mission Control, Launchpad. Nexuiz `bench1`: 28 frames per second |
| 10.9 (Mavericks) | Quartz Extreme, Core Image, Mission Control, Launchpad, Chess, screen savers, Nexuiz |

In Mavericks, Core Image uses OpenCL. The device runs the OpenCL kernels as
compute shaders on your GPU. A Core Image blur of 1024 x 1024 takes 10-13 ms
for each frame with 4 vCPUs.

## Set up the HD 5770

`docs/EVERGREEN.md` in the repository gives all the details. In short:

1. Build QEMU as for the X1600 (see [[Building from Source]]). The Vulkan
   backend needs the `vulkan` and `shaderc` packages.
2. Make a second boot volume with the name of the framebuffer and the model of
   the card. For Lion and Mavericks, also set `SL_KCACHE=Auto` and the
   `SystemUUID` of the boot volume of the guest:

   ```
   cd snowleopard
   SL_FBNAME=Hoolock SL_GPUMODEL="ATI Radeon HD 5770" SL_KCACHE=Auto SL_UUID=<uuid> \
       ./make-opencore.sh work/OpenCore-1.0.8-DEBUG.zip work/esp-hd5770
   ```

3. Start the VM with that boot volume:

   ```
   DISPLAY_MODE=hd5770 ESP=$PWD/work/esp-hd5770 ./sl-vm.sh
   ```

System Profiler → Graphics/Displays shows an ATI Radeon HD 5770 with 1024 MB.

## Install Mavericks

We installed Mavericks from an image that has the install packages of Apple
(`OSInstall.mpkg` and its packages) and a BaseSystem volume. We did not test
the steps below with the InstallESD.dmg of the "Install OS X Mavericks" app.

1. Start the BaseSystem volume of the installer on the HD 5770.
2. In Terminal, erase the target disk:
   `diskutil eraseDisk JHFS+ Mavericks GPT disk1` (check the disk number with
   `diskutil list`).
3. Install the packages:
   `installer -pkg /System/Installation/Packages/OSInstall.mpkg -target /Volumes/Mavericks`
4. Make sure that the new system has a complete kernel cache. If the installer
   did not make one, run `kextcache` with `-prelinked-kernel` for the target
   volume. `docs/EVERGREEN.md` tells why.

## Screenshots

![Nexuiz in Mavericks on the emulated HD 5770](https://raw.githubusercontent.com/CustomDrumDestroyer/rv530-qemu/main/docs/img/mavericks-gl-nexuiz.png)

The Nexuiz `bench1` demo in Mavericks, in a 1280 x 720 window.

![Launchpad in Mavericks on the emulated HD 5770](https://raw.githubusercontent.com/CustomDrumDestroyer/rv530-qemu/main/docs/img/mavericks-ci-launchpad.png)

Launchpad in Mavericks. Launchpad blurs the desktop behind the icons.

![The Arabesque screen saver in Mavericks on the emulated HD 5770](https://raw.githubusercontent.com/CustomDrumDestroyer/rv530-qemu/main/docs/img/mavericks-ci-arabesque.png)

The Arabesque screen saver: Quartz Composer with Core Image feedback and blur.

## Known issues

- Maps in Mavericks shows wrong pixels in its title bar and its compass.
- In Mavericks, the frame rate that Nexuiz shows is not correct. Measure the
  time of the demo with a clock.
- After an update that changes the shaders of the device, the first boot
  compiles all pipelines again. Do this boot with `SMP=1`. A guest with more
  vCPUs can panic during this time
  ([#15](https://github.com/CustomDrumDestroyer/rv530-qemu/issues/15)).
- A screenshot can show a frame while the GPU draws it (tearing,
  [#16](https://github.com/CustomDrumDestroyer/rv530-qemu/issues/16)).

See also [[Troubleshooting]].
