# Installing Snow Leopard

Run these from the package (or your checkout). Keep your SMC key out of
tracked files; `snowleopard/work/` is a good place for it, e.g. in
`work/osk.env`.

## 1. Build the boot volume

```
cd snowleopard
SL_PICKER=1 ./make-opencore.sh     # downloads and verifies OpenCore, with a boot picker
```

From source, also build QEMU and OVMF first (see [[Building from Source]]);
a package already has them.

## 2. Install Mac OS X on the standard display

If your installer is a `.dmg`, turn it into a disk the VM can boot from:

```
./make-installer.py /path/to/SnowLeopard.dmg      # writes work/installer.img
```

Then start the installer. Use `QDISPLAY=gtk` on Linux and `QDISPLAY=cocoa`
on a Mac:

```
export OSK='...'                   # the SMC key
INSTALL=1 DISPLAY_MODE=std QDISPLAY=gtk ./sl-vm.sh
```

(With an `.iso`, add `INSTALLER=/path/to/SnowLeopard.iso`.)

- In the OpenCore picker, choose **Mac OS X Install DVD**.
- In the installer, open **Utilities → Disk Utility** and erase the 40 GB
  QEMU disk as **Mac OS Extended (Journaled)** with a **GUID** partition
  map. (Or, in **Utilities → Terminal**, run `diskutil list`, find the 40 GB
  disk, and run `diskutil eraseDisk JHFS+ "Macintosh HD" GPTFormat diskN`.)
- Quit Disk Utility, choose the disk, and install. It takes about 20 minutes
  on KVM or Hypervisor.framework, and one to two hours under TCG.

## 3. Switch to the emulated X1600

Rebuild the boot volume without the picker and start with the rv530 as the
only GPU:

```
./make-opencore.sh
DISPLAY_MODE=rv530 QDISPLAY=gtk ./sl-vm.sh
```

Finish Setup Assistant. In System Profiler → Graphics/Displays you should
see an **ATI Radeon X1600** with 256 MB.

## 4. Recommended settings in the guest

Turn off sleep and display sleep, which avoids a known hang (see
[[Troubleshooting]]). In the guest's Terminal:

```
sudo pmset -a sleep 0 displaysleep 0 disksleep 0
```

To check that Quartz Extreme is on, run this; it prints `1`:

```
python -c 'import Quartz; print Quartz.CGDisplayUsesOpenGLAcceleration(Quartz.CGMainDisplayID())'
```

## Extras

**[[Features]]** describes what the VM can do and how to turn each feature on.
`snowleopard/README.md` lists the launcher's options: CPUs and memory,
resolutions up to 2560x1600, refresh rates above 60 Hz, USB audio, ssh, and
the optional guest agent for drag and drop, clipboard sync, and resizing the
guest with the window.
