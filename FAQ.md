# FAQ

**Does it need Apple software or ROM images?**
You need only your own Mac OS X install media and the SMC key. The project
makes the option ROMs of both emulated cards itself (`scripts/atombios/`).
`make-opencore.sh` downloads OpenCore from its official releases.

**Why a Radeon X1600?**
Snow Leopard supports this GPU natively. Its architecture (the R5xx family)
has good documentation. The open-source Linux `radeon` driver and Mesa also
support it. Thus it is practical to emulate.

**Do I install or patch anything in the guest?**
No. The ATI X1000 drivers from Apple bind to the emulated card through the
device properties that OpenCore adds. The guest agent (drag and drop,
clipboard, resizing) is optional.

**Does it run other versions of Mac OS X?**
Yes. We tested these versions:

| Version | Result |
| --- | --- |
| 10.5.0 (Leopard) | Quartz Extreme and Core Image work. The installation needs some manual steps |
| 10.6.7 and 10.6.8 (Snow Leopard) | The main target. All features work |
| 10.7.5 (Lion) | Quartz Extreme and Core Image work, also Mission Control and Launchpad |
| OS X 10.9 (Mavericks) | Only on the experimental HD 5770 (see below). Quartz Extreme, Core Image, and OpenCL compute work |

The README of `snowleopard/` tells how to install 10.5 and 10.7. Linux guests
with the `radeon` driver also work. They were the reference during
development.

**Does it emulate other GPUs?**
An experimental second device emulates an ATI Radeon HD 5770 (Evergreen). Mac
OS X 10.6, 10.7, and OS X 10.9 (Mavericks) run on it with Quartz Extreme and
Core Image. In 10.9, Core Image uses OpenCL. The device runs these compute
shaders on your GPU. It uses a synthetic AtomBIOS, so you do not need a VBIOS
dump. See [[Radeon HD 5770 and Mavericks]], and `docs/EVERGREEN.md` in the
repository.

**Which resolutions and refresh rates are available?**
Up to 2560x1600, from the EDID of the card. The default rate is 60 Hz. For
higher rates, use `REFRESH=`.

**Can I use it commercially or redistribute it?**
The device model, patches, and scripts use the GPL-2.0-or-later license, the
same as QEMU. See the Licensing section of the README. For the bundled
libraries, see `THIRD-PARTY-NOTICES.md` in a package.
