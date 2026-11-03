# Features

What you get inside the Snow Leopard VM. Graphics acceleration works out of the
box. The other features are opt-in: you turn each one on when you start the VM,
and some also need the guest agent.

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

To start the VM with everything on, from the `snowleopard` folder:

```
# x86_64 Linux
DISPLAY_MODE=rv530 QDISPLAY=gtk DND=1 CLIPBOARD=1 AUTORESIZE=1 AUDIO=usb REFRESH=240 ./sl-vm.sh

# Mac (Intel or Apple silicon)
DISPLAY_MODE=rv530 QDISPLAY=cocoa DND=1 CLIPBOARD=1 AUTORESIZE=1 AUDIO=usb ./sl-vm.sh
```

## The guest agent

`RV530Agent` is a small optional helper that runs inside Snow Leopard. Drag and
drop, clipboard sync, and resizing need it. Install it once:

- **With Xcode 3.2 in the guest** (on the install DVD, under Optional Installs):
  turn on Remote Login and set up ssh, then run `scripts/agent-update.sh` on
  the host. Or run `snowleopard/agent/install.sh` in the guest.
- **Without Xcode, from a Mac host:** run `snowleopard/agent/build-host.sh` on
  the Mac, then copy the `agent` folder into the guest and run its `install.sh`.

The agent starts by itself at each login. If you installed it over ssh without
passwordless `sudo` in the guest, it first runs at your next login.

## Graphics acceleration

Apple's own ATI drivers see an ATI Radeon X1600 with 256 MB, and the card's 3D
work runs on your GPU through Vulkan.

- **Desktop:** Quartz Extreme, with translucency, shadows, Exposé, Dashboard,
  Cover Flow, and Front Row.
- **Graphics:** OpenGL applications (Chess, Grapher, screen savers), Core Image
  filters, Quartz Composer, and QuickTime video.
- **Applications:** on an x86_64 Linux host, iLife '09 and, under Rosetta, Word,
  Excel, and PowerPoint 2004 were checked and showed no graphical glitches.

## Drag and drop

Works in both directions, in the QEMU window (GTK on Linux, Cocoa on a Mac).

- **Host to guest:** drop files or folders on the window, and they land where you
  dropped them: in a Finder window, on the desktop, on a Dock icon or stack, or
  in a document. TextEdit, for example, inserts a dropped image.
- **Guest to host:** drag files out of the window and drop them on the host. The
  files are copied to a temporary folder on the host, and the drag inside the
  guest is canceled.

## Clipboard sync

Text you copy on the host can be pasted in the guest, and the other way round.
It covers **text only**, not images or files; use drag and drop for those.

On a Wayland host, the compositor only lets QEMU take the clipboard while its
window has focus.

## Resize with the window

The guest's resolution follows the size of the QEMU window. **View → Resize Guest
with Window** switches this on and off while the VM runs; `AUTORESIZE=1` only
sets how it starts. When it's off, the window scales the guest's picture instead.

- Sizes are rounded to a multiple of 8 x 2, up to 2560x1600.
- On a Mac, turning it on also turns on Zoom To Fit, and a Retina window asks for
  its size in points: a 1440x900-point window gives a 1440x900 guest.

## Resolutions and refresh rates

Modes go up to 2560x1600. The default is 1440x900 at 60 Hz (`XRES`, `YRES`,
`XMAX`, and `YMAX` change them).

`REFRESH=Hz` asks for up to 240 Hz. The rate is lowered per resolution to what
dual-link DVI's 330 MHz pixel clock allows, for example 81 Hz at 2560x1440. With
the agent installed, the guest picks the fastest rate by itself.

## Sound

`AUDIO=usb` adds a USB audio output, which Apple's own driver uses. On a Mac it
plays through Core Audio. On Linux it uses the first of PipeWire, PulseAudio, and
ALSA that QEMU can load. The pre-built Linux package has PulseAudio and ALSA;
PulseAudio also works on PipeWire desktops if the PulseAudio client library
(`libpulse`) is installed. `AUDIO_BACKEND` picks another one. It's output only,
with no microphone input.

Brief dropouts can happen while applications launch; see
[this issue](https://github.com/CustomDrumDestroyer/rv530-qemu/issues/2).

## Mouse and cursor

The guest pointer follows your host pointer without being captured by the
window, and the card's hardware cursor is emulated. Both work with no setup.

## Network and ssh

The guest has an Intel e1000 network card with internet access through QEMU's
user-mode network.

To ssh in, turn on Remote Login in System Preferences → Sharing. `sl-ssh.sh`
connects using the old algorithms the guest's OpenSSH needs. The port on the host
is `SSHPORT` (default 2222), reachable only from the host itself. See
`snowleopard/README.md` for a reliable sshd setup with several vCPUs.

## What's not available

- **Sleep:** disabled, so shut down from the guest instead.
- **Snapshots and migration:** not supported.
- **A second display:** the card has one working display.
- **Audio input:** see [Sound](#sound).

Known bugs are listed in
[Issues](https://github.com/CustomDrumDestroyer/rv530-qemu/issues).
