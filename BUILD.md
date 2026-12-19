# Build Atari 800 XL

## On your machine

Linux on x86-64, docker, and your own `vivado-env:2024.1` image (Vivado 2024.1 is not redistributable:
[docs/upstream/runner-local.md](docs/upstream/runner-local.md#the-vivado-env-image)).

```
tools/build_local.sh atari800
```

builds the bitstream, the app and `build/atari800/atari800.cor`, and prints WNS, the size and the SHA-256 of the `.cor`.
`--publish` (with `GITHUB_TOKEN`) also publishes the bitstream under its key, so the pipeline finds it. Details:
[docs/upstream/build-local.md](docs/upstream/build-local.md).

On macOS (arm64) without docker run only the lint (`ci/lint.sh tree`, `ci/lint.sh core:atari800`) and `tools/sdk_pin.py --fetch`; the app link
needs a RISC-V GCC with newlib or docker, Vivado needs Linux x86-64 ([docs/upstream/build-local.md](docs/upstream/build-local.md#what-runs-on-which-machine)).

## In the pipeline

Every push runs lint, the app, the `.cor` and the emulator round ([docs/upstream/pipeline.md](docs/upstream/pipeline.md)). Where
Vivado runs is `trx64.toml` `[vivado] host`: `none`, `local`, `ephemeral`, or `builder` (the maintainer's builder, for a repository it has a row for).

The pipeline runs on GitHub only ([docs/upstream/fork.md](docs/upstream/fork.md)).

## Without Vivado

`tools/pack_core.sh atari800 --app-only` links the app. `ci/lint.sh core:atari800` checks the ports, the stage and the app against
the pinned SDK.

## Gateware notes

The core's VHDL is read as VHDL-2008 (`vhdl2008 = true` in `cores/atari800/core.toml`; the build must know this key). Its 63 files are listed in `core.toml`
`rtl` in the order MultiCore read them: the packages of `rtl/6502n/` first.

## Benches

`cores/atari800/sim/` holds the GHDL benches of MultiCore (`machine`, `atari`, `cpu`, `gate`, `led`, `synth`, `disk`). They run in the container `vc20-ghdl`
and are not part of this repository's pipeline. `sim/disk/` and `sim/cpu/synth_lut.sh` read files of MultiCore's tree that are not copied here. The
machine bench boots with `cores/atari800/roms/atarixl.rom` and `ataribas.rom` when you put them there; the other cases use the test OS.
