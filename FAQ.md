# FAQ

**Does it need any Apple software or ROM images?**
Only your own Mac OS X 10.6 install media and the SMC key. The card's option
ROM is generated from scratch (`scripts/atombios/mkrom.py`), and OpenCore is
downloaded from its official releases by `make-opencore.sh`.

**Why a Radeon X1600?**
It is a GPU Snow Leopard supports natively, with a well-documented
architecture (the R5xx family, which the open-source Linux `radeon` driver
and Mesa also drive), which makes it practical to emulate.

**Is anything installed or patched in the guest?**
No. Apple's own ATI X1000 drivers bind to the emulated card through the
device properties OpenCore injects. The guest agent (drag and drop,
clipboard, resizing) is optional.

**Does it run other versions of Mac OS X?**
Snow Leopard (10.6.7 and 10.6.8) is what is tested. Linux guests with the
`radeon` driver also work, and were the reference during development.

**Which resolutions and refresh rates?**
Up to 2560x1600, from the card's EDID, at 60 Hz by default and higher with
`REFRESH=`.

**Can I use it commercially or redistribute it?**
The device model, patches, and scripts are GPL-2.0-or-later, like QEMU. See
the README's Licensing section, and `THIRD-PARTY-NOTICES.md` in a package
for the bundled libraries.
