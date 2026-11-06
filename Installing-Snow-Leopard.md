# Installing Snow Leopard

Run these commands from the package (or from your checkout). Do not put your
SMC key in tracked files. `snowleopard/work/` is a good location for it, for
example in `work/osk.env`.

## 1. Build the boot volume

```
cd snowleopard
SL_PICKER=1 ./make-opencore.sh     # downloads and verifies OpenCore, with a boot picker
```

If you use the source, also build QEMU and OVMF first (see
[[Building from Source]]). A package already contains them.

## 2. Install Mac OS X on the standard display

If your installer is a `.dmg`, make a disk from it that the VM can boot:

```
./make-installer.py /path/to/SnowLeopard.dmg      # writes work/installer.img
```

Then start the installer. Use `QDISPLAY=gtk` on Linux and `QDISPLAY=cocoa`
on a Mac:

```
export OSK='...'                   # the SMC key
INSTALL=1 DISPLAY_MODE=std QDISPLAY=gtk ./sl-vm.sh
```

If you have an `.iso`, add `INSTALLER=/path/to/SnowLeopard.iso`.

1. In the OpenCore picker, select **Mac OS X Install DVD**.
2. In the installer, open **Utilities → Disk Utility**. Erase the 40 GB QEMU
   disk as **Mac OS Extended (Journaled)** with a **GUID** partition map.
   - Alternative: in **Utilities → Terminal**, run `diskutil list` and find
     the 40 GB disk. Then run
     `diskutil eraseDisk JHFS+ "Macintosh HD" GPTFormat diskN`.
3. Quit Disk Utility, select the disk, and install. The installation takes
   approximately 20 minutes on KVM or Hypervisor.framework, and one to two
   hours under TCG.

## 3. Change to the emulated X1600

Build the boot volume again without the picker. Then start with the rv530 as
the only GPU:

```
./make-opencore.sh
DISPLAY_MODE=rv530 QDISPLAY=gtk ./sl-vm.sh
```

Complete Setup Assistant. System Profiler → Graphics/Displays must show an
**ATI Radeon X1600** with 256 MB.

## 4. Recommended settings in the guest

Turn off sleep and display sleep. This prevents a known hang (see
[[Troubleshooting]]). In Terminal in the guest:

```
sudo pmset -a sleep 0 displaysleep 0 disksleep 0
```

To make sure that Quartz Extreme is on, run this command. It prints `1`:

```
python -c 'import Quartz; print Quartz.CGDisplayUsesOpenGLAcceleration(Quartz.CGMainDisplayID())'
```

## More items

**[[Features]]** tells you what the VM can do and how to turn on each feature.
`snowleopard/README.md` lists the options of the launcher:

- CPUs and memory.
- Resolutions up to 2560x1600.
- Refresh rates above 60 Hz.
- USB audio.
- ssh.
- The optional guest agent for drag and drop, clipboard sync, and resizing of
  the guest with the window.
