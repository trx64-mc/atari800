# Licensing of Atari 800 XL

This repository is licensed under the GNU General Public License version 3 ([LICENSE](LICENSE)), as TRX64U MultiCore and
[trx64-mc/core-example](https://github.com/trx64-mc/core-example) are.

Files copied from elsewhere keep their own notices:

| Files | Licence |
|---|---|
| staged at `vendor/gideon/` (the foundation's `gideon-*` blocks, `blocks.lock`) | Gideon Zweijtzer's 1541ultimate: GPL-3.0 |
| staged at `host/hdmi_enc/`, `vendor/icepi/` | hdl-util/hdmi: MIT or Apache-2.0 (the licence files beside them) |
| the other files staged from the foundation ([trx64-mc/sdk-foundation](https://github.com/trx64-mc/sdk-foundation) by `blocks.pin` and `cores/<id>/blocks.lock`), `ci/`, `tools/`, `tests/` | TRX64U MultiCore and [trx64-mc/core-example](https://github.com/trx64-mc/core-example): GPL-3.0 |
| `cores/atari800/` | GPL-3.0 unless a file says otherwise |

Rows for `cores/atari800/` under other licences (details: [PROVENANCE.md](PROVENANCE.md), `cores/atari800/rtl/NOTICE`):

| Files | Licence |
|---|---|
| `cores/atari800/gen/` | Mark Watson's Atari800 core: for non-commercial use, other use only with their permission (the file headers); `cart_logic.vhd`, `pbi_rom.vhdl`, `freezer_logic.vhd` are LGPL |
| `cores/atari800/rtl/6502n/` | Gideon Zweijtzer's 6502n: GPL-3 upstream, no header in the files |

A `.cor` holds a bitstream made with AMD Vivado from these sources and an app linked from the SDK of TRX64U MultiCore.
