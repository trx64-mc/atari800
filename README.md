# Atari 800 XL

A core for TRX64U MultiCore on the C64 Ultimate and the Ultimate 64 Elite II (XC7A50T). The core is `cores/atari800/`; its ID register
reads `A8XL`.

## What it is

An Atari 800 XL (XL/XE machine) made of Mark Watson's Atari800 core (ANTIC, GTIA, POKEY, PIA) with a 6502 on Gideon's 6502n sub-units. The machine
runs on the host's clock with a clock enable. RAM above 64 KB and the cartridge image live in the DDR2. The picture goes to HDMI and to the A/V port
through the host's frame buffer. The disk drives are SIO drives served by the app; there is no tape.

**State: experimental.** In MultiCore the core ran as a partial core. As a large core in this repository it has no bitstream build and no board test yet.

## ROMs

Not in this repository, not in the `.cor`. Put them in `cores/atari800/roms/` on the stick or the SD card. Upper or lower case does not matter.

| Role | File names the core accepts | Size |
|---|---|---|
| XL OS (required) | `ATARIXL.ROM` | 16,384 bytes |
| BASIC (required) | `BASIC.ROM`, `ATARIBAS.ROM` | 8,192 bytes |

The core checks the size, not the content. The free AltirraOS and AltirraBASIC of the [Altirra](https://www.virtualdub.org/altirra.html) emulator work as
the XL OS and BASIC when saved under these names.

## Media and keys

- Disks: `.atr` and `.xfd` into `D1:` to `D4:`. `Create blank ATR` makes a new one.
- Programs: `.xex`, `.obx`, `.com` run from a boot stub on `D1:`.
- Cartridges: `.car`, `.rom`, `.bin`.
- Settings (F5): `RAM size`, `Video standard`, `BASIC`, `Joystick ports`, `CPU speed`, `LED Load Indicator`. Hotkeys come from the base.
- The keyboard is read from the C64U matrix (`trx/a8_keys.vhd`); the setting `Joystick ports` swaps the two ports.

## Issues

Report problems with this core in the [issues of TRX64U MultiCore](https://github.com/Jondalar/TRX64U-MultiCore/issues), not in this repository.

## Get it

The pipeline publishes `atari800.cor` as the pre-release `atari800-<sha8>` of every push to `main`
([releases](https://github.com/trx64-mc/atari800/releases)). Copy it to `cores/` on the USB stick or the SD card and start it from the MultiCore
host menu. `manifest.json` and `SHA256SUMS` beside it give its SHA-256.

## Build

[BUILD.md](BUILD.md).

## Contribute

[CONTRIBUTING.md](CONTRIBUTING.md).

## Based on

Made from [trx64-mc/core-example](https://github.com/trx64-mc/core-example). Its guides are in [docs/upstream/](docs/upstream/); this repository takes its
updates by merging its release tags ([docs/upstream/updates.md](docs/upstream/updates.md)).

## Licence

GPL-3.0 ([LICENSE](LICENSE)). Files copied from elsewhere keep their own notices ([LICENSING.md](LICENSING.md),
[PROVENANCE.md](PROVENANCE.md)).
