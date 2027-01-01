# Atari 800 XL

A core for TRX64U MultiCore on the C64 Ultimate and the Ultimate 64 Elite II (XC7A50T or XC7A100T). The core is `cores/atari800/`; its ID register
reads `A8XL`.

## What it is

An Atari 800 XL (XL/XE machine) made of Mark Watson's Atari800 core (ANTIC, GTIA, POKEY, PIA) with a 6502 on Gideon's 6502n sub-units. The machine
runs on the host's clock with a clock enable. RAM above 64 KB and the cartridge image live in the DDR2. The picture goes to HDMI and to the A/V port
through the host's frame buffer. The disk drives are SIO drives served by the app; there is no tape.

**State: experimental.** In MultiCore the core ran as a partial core. As a large core in this repository it builds and passes the emulator round; no board test is recorded yet.

## New in 0.6.0

- **Apps on F6**: the core's menu has the page `Apps` as soon as an application with a page of its own is installed, for example the terminal (`terminal.u2a`). You add one in the File Browser of the host with **A** (MultiCore 0.4.1).
- **A USB stick comes back** after a failed transfer. Before, one failed read or write gave the stick up until a restart ([#575](https://github.com/Jondalar/TRX64U-MultiCore/issues/575)).
- **`SD` is on the screen only while an SD card is in.**
- Built with SDK 0.13.0. The bitstreams are those of 0.5.0.

## New in 0.5.0

- **LEDs of the case**: what `LED 1`, `LED 2` and `LED 3` show is chosen in F8 of the host menu (host 0.4.1). `Drive` lights while a disk drive on the SIO bus is working.
- **Optical sound**: the sound also comes out of the 3.5 mm audio jack as S/PDIF (48 kHz). You need an optical cable with a 3.5 mm mini-TOSLINK plug.
- **Steadier picture for capture devices**: the vertical sync now starts together with the horizontal one. At a picture change, the pause and the time of the question follow the host's
  `Sync pause` and `Confirm time` (F8, host 0.4.1).
- **Bug report** in the core's F8 writes the report now. Before, it did nothing ([#563](https://github.com/Jondalar/TRX64U-MultiCore/issues/563)).
- **ROM versions**: the menu names a known dump of the XL OS (rev 2, rev 3) and of BASIC (rev B, rev C), and the host's ROM import (F8 System > `Cores and ROMs`, key **I**) finds such a dump
  under any file name. No file is refused for its checksum.
- Built with SDK 0.11.0.

## New in 0.4.0

- **For both FPGAs**: a release holds one file for a board with the XC7A50T (`atari800.cor`) and one for a board with the XC7A100T (`atari800_100T.cor`), with the same version. F8 System of host 0.4.0 shows the board's FPGA. On the card the name is always `atari800.cor`.
- **`Reset` and `Restart Core`** are the first two rows of F1. `Reset` resets the machine. `Restart Core` starts the core completely new, as from the host's menu: the core, the ROMs and the settings. The files in the media slots stay in. This needs MultiCore 0.4.0; an older host loads the ROMs again and resets the machine. `Cold start` stays. The rows `Reload ROMs, cold start` and `Restart core` in F8 are gone.
- **A web page for the running core**: open the board's address in a browser and enter the PIN of the host's page. The page shows the core's menu, media and settings. The PIN and the access key for scripts are the host's, one for all cores built with this change; host 0.4.0 sets them (F8, tab Network).
- **One MultiCore folder**: the core finds the library of the network drives in the MultiCore folder of host 0.4.0, no longer only in the flash.

## ROMs

Not in this repository, not in the `.cor`. Put them in `cores/atari800/roms/` on the stick or the SD card. Upper or lower case does not matter.

| Role | File names the core accepts | Size |
|---|---|---|
| XL OS (required) | `ATARIXL.ROM` | 16,384 bytes |
| BASIC (required) | `BASIC.ROM`, `ATARIBAS.ROM` | 8,192 bytes |

The core takes a file by its size, also one whose content it does not know. The free AltirraOS and AltirraBASIC of the [Altirra](https://www.virtualdub.org/altirra.html) emulator work as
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

Made from [trx64-mc/core-example](https://github.com/trx64-mc/core-example). Its guides are in [docs/upstream/](docs/upstream/); nothing is merged from it
any more. `cores/<core>/stage.toml` lists every file a bitstream is built from, `trx64.sources.toml` names the source of each; newer blocks, scripts and SDKs come
with `trx64mc-cli` ([docs/upstream/both-parts.md](docs/upstream/both-parts.md)).

## Licence

GPL-3.0 ([LICENSE](LICENSE)). Files copied from elsewhere keep their own notices ([LICENSING.md](LICENSING.md),
[PROVENANCE.md](PROVENANCE.md)).
