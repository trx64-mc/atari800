# Provenance of Atari 800 XL

Where the files of [trx64-mc/atari800](https://github.com/trx64-mc/atari800) come from.

| Path | Source |
|---|---|
| `cores/atari800/` | this repository, started from `cores/example/` of [trx64-mc/core-example](https://github.com/trx64-mc/core-example) by `tools/new_core.py` |
| `host/`, `cores/common/`, `vendor/`, `contract/`, `tools/vivado_lib.tcl` | copies of gateware blocks of [trx64-mc/sdk-foundation](https://github.com/trx64-mc/sdk-foundation) (`trx64mc-cli adopt`, 2026-12-27), not edited; `trx64.sources.toml` names block, original path, SHA-256 and kit release of every file (the large-core host and the SD card block `sd-slow` are of kit-0.3.0). `vendor/gideon/`: Gideon Zweijtzer's [1541ultimate](https://github.com/GideonZ/1541ultimate) (`vendor/gideon/VENDOR.md`); `vendor/icepi/`: `vendor/icepi/ORIGIN.md` |
| `ci/`, `tools/`, `tests/`, `vivado/`, `.github/`, `docs/upstream/` | [trx64-mc/sdk-foundation](https://github.com/trx64-mc/sdk-foundation) `platform/repo` with `trx64mc-cli` 0.3.0, before that core-example; `trx64.sources.toml` names the version of each file |
| `runners/`, `.claude/skills/`, `cores/example/` | [trx64-mc/core-example](https://github.com/trx64-mc/core-example) |
| the SDK | not in git: `sdk.pin` names the release of TRX64U MultiCore and its SHA-256 |
| the build, simulation and emulator images | not in git: `ci/images.env` names them by digest |

## Files of `cores/atari800/` from elsewhere

All of it comes from [Jondalar/TRX64U-MultiCore](https://github.com/Jondalar/TRX64U-MultiCore) at `origin/integration` of 2026-12-19, where the core ran as a
partial core (MultiCore `PROVENANCE.md`, row `atari800`). Copies, not links; the files the core read outside its folder are in `rtl/6502n/`.

| Path | Origin | Licence | Edits |
|---|---|---|---|
| `gen/a8core/`, `gen/components/`, `gen/sioemu/` | Mark Watson's Atari800 core, [MiSTer-devel/Atari800_MiSTer](https://github.com/MiSTer-devel/Atari800_MiSTer), commit 1440e41 | Watson's headers: "happy for anyone to use this for non-commercial use ... contact me for explicit permission"; `cart_logic`, `pbi_rom`, `freezer_logic` are LGPL. See `rtl/NOTICE` | The four patches in `patches/` (conversions, VHDL-2008), and a clock enable (MultiCore `tools/atari800_gen.sh`). Only the result is here, not the pristine files; Watson's `.vhdl` files are named `.vhd` here (the build reads `.vhd` as VHDL) |
| `rtl/6502n/` | Gideon Zweijtzer, [1541ultimate](https://github.com/GideonZ/1541ultimate) `fpga/6502n/vhdl_source`, by way of icepi-zero-c64 (a50750d) | No header in the VHDL; upstream is GPL-3, `rtl/6502n/LICENSE` is the licence file of the icepi tree it was copied from | Ours (MultiCore): `proc_control`, `proc_registers` (state bus and load ports). The 10 files `layer2` reads are copied; the three packages are renamed `a8_pkg_6502_defs`, `a8_pkg_6502_opcodes`, `a8_pkg_6502_decode` (Gideon's same-named ones sit in library `work` of the flat host build; file names kept); `proc_core.vhd` and `proc_interrupt.vhd` are not read (the core has its own, below) |
| `proc_core_a8.vhd`, `proc_interrupt_a8.vhd`, `cpu.vhd` | ours; the first two are copies of 6502n's `proc_core` and `proc_interrupt` | GPL-3.0-or-later | direct NMI; `cpu.vhd` is the 6502 of the machine |
| `trx/*.vhd` | ours (`pokeymax.vhd` is a one-POKEY replacement of the module of that name) | GPL-3.0-or-later | |
| `layer2_atari800.v` | ours | GPL-3.0-or-later | the unused parameter `REU_BASE` is removed for this repository, the header text is new |
| `app/` | ours (the libraries `newfile` and `newdisk` come from the SDK, `base/src/coreapp/src`) | GPL-3.0-or-later | none |
| `sim/` | ours (MultiCore benches) | GPL-3.0-or-later | the path of `6502n` follows `rtl/6502n/`. Not run here: the GHDL benches need the container `vc20-ghdl`; `sim/disk/` needs MultiCore's `coreapp/src` and `tests/coreapp`; `sim/cpu/synth_lut.sh` needs MultiCore's `vendor/icepi/T65` |
| `logo/` | ours | GPL-3.0-or-later | |
| `roms/README.md` | ours | GPL-3.0-or-later | names the ROM files; the ROMs themselves are not here |

No ROM, disk image or firmware image is in this repository or in a `.cor` it publishes.
