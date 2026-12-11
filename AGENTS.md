# duckyPad 2020 firmware fork: agent rules

This is fork `msetsma/duckyPad` of `dekuNukem/duckyPad`. It holds the 2020 firmware changes the [duckyPad Configurator](https://github.com/msetsma/duckyPad-Configurator) needs. The plan and status are in [`firmware/fork_plan.md`](firmware/fork_plan.md); read it before any firmware task.

## Fork

- Push to `origin` only. Never push to `upstream`. Never open PRs or issues on `dekuNukem/duckyPad`.
- The `gh` default repo is `msetsma/duckyPad`. Still pass `--repo msetsma/duckyPad` to `gh pr create`.
- Most of the repo is upstream's (hardware, docs, resources). Keep fork changes small, and list each one in `firmware/fork_plan.md`.
- Sync with upstream only when upstream moves.

## Building

- The firmware is the Keil MDK project `firmware/evo/MDK-ARM/lul.uvprojx` (ARMCLANG 6.13). Sources: `firmware/evo/Src`, `firmware/evo/Inc`.
- The free MDK-Lite limits code to 32 KB; the 3.0.4 image is about 61 KB. No free build exists yet (fork_plan section 2 has the untested gcc route).
- So an agent cannot verify a firmware change by building. Say so in the PR, and say what you checked instead.
- Flash is tight (about 3 KB free in the Keil build). Keep changes small.

## Version

- The fork numbers its own versions and does not follow upstream's (owner decision 2026-12-10, revised; `firmware/fork_plan.md` section 3). The first build that sets the fork API byte (host byte 21) is 1.0.0 (`fw_version_*` in `firmware/evo/Src/main.c`). Never add a suffix. Same scheme as the Pro fork, counted separately.
- Bump the patch for every build, the minor for a new capability bit, the major only with a new fork API version. The Configurator tells a fork build by byte 21 (`fw_window.check_device`), not by its version. A build that leaves byte 21 at 0 must keep a version inside its window (3.0.0 to 3.10.0). Raising byte 21 needs a Configurator PR that raises `fw_window.FORK_API_MAX`.

## Contracts with other repos

Check the other side on GitHub (URL and branch), never in a local path.

- **HID protocol** with [`msetsma/duckyPad-Configurator`](https://github.com/msetsma/duckyPad-Configurator) `master`: opcode numbers (`firmware/evo/Inc/hid_task.h`), the info-reply byte layout (`firmware/evo/Src/hid_task.c`; version at bytes 3-5, model 20 at byte 6), capability bits (byte 20) and fork API version (byte 21), shared with [`msetsma/duckyPad-Pro`](https://github.com/msetsma/duckyPad-Pro) `master`. A change needs a matching Configurator PR. Stock firmware (bytes 20-21 = 0) must keep working there. The firmware side lands first.
- **Bytecode VM** with the compiler [`msetsma/DuckStack`](https://github.com/msetsma/DuckStack/tree/release/2.0) `release/2.0`: `firmware/evo/Src/ds_vm.c` (opcode table, `OP_VMVER`) and `dsvm_version` in `main.c`. The opcode defines and length table must equal the C tables from `print_C_opcode_def` and `print_C_opcode_len_lookup` (`ds_compiler/dsvm_common.py`). The firmware leads; the compiler follows.
- **DFU file**: name a build `duckypad_v<version>.dfu` (DfuSe, VID 0483, PID df11, one element at 0x08000000). The Configurator's `flash --file <path> --model 2020 --dry-run` checks it; see its [`docs/firmware-update.md`](https://github.com/msetsma/duckyPad-Configurator/blob/master/docs/firmware-update.md).

## Hardware

- Updates are manual USB DFU (`dfu-util` or STM32 DfuSe), done by the owner. No HID command enters the bootloader.
- Never flash, reset or reboot the owner's pad unless the task says so.
- The owner's 2020 runs 0.19.8, below the Configurator's firmware window (3.0.0 to 3.10.0).

## Records

Cite the Configurator's F/B IDs ([`docs/roadmap.md`](https://github.com/msetsma/duckyPad-Configurator/blob/master/docs/roadmap.md), [`docs/tech-debt.md`](https://github.com/msetsma/duckyPad-Configurator/blob/master/docs/tech-debt.md)) in commits and PRs.
