# Features

This page tells you what you get in the Snow Leopard VM. Graphics acceleration
works without setup. The other features are optional: you turn on each one when
you start the VM. Some features also need the guest agent.

| Feature | How to turn it on | Needs the agent? |
| --- | --- | --- |
| [Graphics acceleration](#graphics-acceleration) | On by default (`DISPLAY_MODE=rv530`) | No |
| [Drag and drop](#drag-and-drop) | `DND=1` | Yes |
| [Clipboard sync](#clipboard-sync) | `CLIPBOARD=1` | Yes |
| [Resize with the window](#resize-with-the-window) | `AUTORESIZE=1`, or the View menu | Yes |
| [High refresh rates](#resolutions-and-refresh-rates) | `REFRESH=Hz` | Recommended |
| [Sound](#sound) | `AUDIO=usb` | No |
| [Mouse and cursor](#mouse-and-cursor) | On by default | No |
| [Network and ssh](#network-and-ssh) | On by default (ssh needs Remote Login) | No |

To start the VM with all features on, run this command from the `snowleopard`
folder:

```
# x86_64 Linux
DISPLAY_MODE=rv530 QDISPLAY=gtk DND=1 CLIPBOARD=1 AUTORESIZE=1 AUDIO=usb REFRESH=240 ./sl-vm.sh

# Mac (Intel or Apple silicon)
DISPLAY_MODE=rv530 QDISPLAY=cocoa DND=1 CLIPBOARD=1 AUTORESIZE=1 AUDIO=usb ./sl-vm.sh
```

## The guest agent

`RV530Agent` is a small optional helper that runs in Snow Leopard. Drag and
drop, clipboard sync, and resizing need it. Install it one time:

- **With Xcode 3.2 in the guest** (on the install DVD, under Optional
  Installs): turn on Remote Login and set up ssh. Then run
  `scripts/agent-update.sh` on the host. Alternatively, run
  `snowleopard/agent/install.sh` in the guest.
- **Without Xcode, from a Mac host:** run `snowleopard/agent/build-host.sh` on
  the Mac. Then copy the `agent` folder into the guest and run its
  `install.sh`.

The agent starts automatically at each login. If you installed it through ssh
without `sudo` without a password in the guest, it starts for the first time at
your next login.

## Graphics acceleration

The ATI drivers from Apple see an ATI Radeon X1600 with 256 MB. The 3D work of
the card runs on your GPU through Vulkan.

- **Desktop:** Quartz Extreme, with translucency, shadows, Exposé, Dashboard,
  Cover Flow, and Front Row.
- **Graphics:** OpenGL applications (Chess, Grapher, screen savers), Core Image
  filters, Quartz Composer, and QuickTime video.
- **Applications:** on an x86_64 Linux host, we checked iLife '09, and Word,
  Excel, and PowerPoint 2004 under Rosetta. They showed no graphical errors.

## Drag and drop

Drag and drop works in the two directions, in the QEMU window (GTK on Linux,
Cocoa on a Mac).

- **Host to guest:** drop files or folders on the window. They go to the
  location where you dropped them: a Finder window, the desktop, a Dock icon or
  stack, or a document. For example, TextEdit inserts a dropped image.
- **Guest to host:** drag files out of the window and drop them on the host.
  The agent copies the files to a temporary folder on the host and cancels the
  drag in the guest.

## Clipboard sync

You can paste text that you copy on the host into the guest, and the opposite.
It is for **text only**, not for images or files. For images and files, use
drag and drop.

On a Wayland host, the compositor lets QEMU get the clipboard only while the
QEMU window has focus.

## Resize with the window

The resolution of the guest follows the size of the QEMU window. **View → Resize
Guest with Window** turns this on and off while the VM runs. `AUTORESIZE=1`
sets only the initial state. When it is off, the window scales the picture of
the guest.

- Sizes are rounded to a multiple of 8 x 2, up to 2560x1600.
- On a Mac, when you turn it on, Zoom To Fit also turns on. A Retina window
  gives its size in points: a window of 1440x900 points gives a 1440x900 guest.

## Resolutions and refresh rates

The modes go up to 2560x1600. The default is 1440x900 at 60 Hz. `XRES`, `YRES`,
`XMAX`, and `YMAX` change these values.

`REFRESH=Hz` requests up to 240 Hz. For each resolution, the device decreases
the rate to the value that the 330 MHz pixel clock of dual-link DVI permits,
for example 81 Hz at 2560x1440. If the agent is installed, the guest selects
the fastest rate automatically.

## Sound

`AUDIO=usb` adds a USB audio output. The driver from Apple uses it.

- On a Mac, it plays through Core Audio.
- On Linux, it uses the first of PipeWire, PulseAudio, and ALSA that QEMU can
  load. The pre-built Linux package has PulseAudio and ALSA. PulseAudio also
  works on PipeWire desktops if the PulseAudio client library (`libpulse`) is
  installed.
- `AUDIO_BACKEND` selects a different backend.
- It is output only. There is no microphone input.

Short dropouts can occur while applications start. See
[this issue](https://github.com/CustomDrumDestroyer/rv530-qemu/issues/2).

## Mouse and cursor

The guest pointer follows your host pointer, and the window does not capture
the pointer. The device emulates the hardware cursor of the card. Both work
without setup.

## Network and ssh

The guest has an Intel e1000 network card. It has internet access through the
user-mode network of QEMU.

To use ssh, turn on Remote Login in System Preferences → Sharing. `sl-ssh.sh`
connects with the old algorithms that the OpenSSH of the guest needs. The port
on the host is `SSHPORT` (default 2222). Only the host itself can connect to
it. For a reliable sshd setup with several vCPUs, see `snowleopard/README.md`.

## What is not available

- **Sleep:** disabled. Shut down from the guest.
- **Snapshots and migration:** not supported.
- **A second display:** the card has one display that works.
- **Audio input:** see [Sound](#sound).

The [Issues](https://github.com/CustomDrumDestroyer/rv530-qemu/issues) page
lists the known bugs.
