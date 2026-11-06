# FAQ

**Does it need Apple software or ROM images?**
You need only your own Mac OS X 10.6 install media and the SMC key. The project
makes the option ROM of the card itself (`scripts/atombios/mkrom.py`).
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
We tested Snow Leopard (10.6.7 and 10.6.8). Linux guests with the `radeon`
driver also work. They were the reference during development.

**Which resolutions and refresh rates are available?**
Up to 2560x1600, from the EDID of the card. The default rate is 60 Hz. For
higher rates, use `REFRESH=`.

**Can I use it commercially or redistribute it?**
The device model, patches, and scripts use the GPL-2.0-or-later license, the
same as QEMU. See the Licensing section of the README. For the bundled
libraries, see `THIRD-PARTY-NOTICES.md` in a package.
