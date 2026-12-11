# Fork plan: duckyPad 2020 firmware changes for the duckyPad Configurator

This fork (`msetsma/duckyPad`, at upstream `dekuNukem/duckyPad` `46dffb3`, firmware 3.0.4 in `firmware/evo/Src/main.c`) holds the duckyPad 2020 firmware work that the [duckyPad Configurator fork](https://github.com/msetsma/duckyPad-Configurator) needs. The owner maintains it and writes its changes, and may later offer them upstream as a pull request; link that pull request here when it exists.

The Pro's changes are in [msetsma/duckyPad-Pro `doc/fork_plan.md`](https://github.com/msetsma/duckyPad-Pro/blob/master/doc/fork_plan.md). Both forks use the same version scheme and the same capability bytes, so the Configurator detects both the same way. The app side of each change stays in the Configurator's [roadmap](https://github.com/msetsma/duckyPad-Configurator/blob/master/docs/roadmap.md) (rows F14, F3, F17).

Status: plan written 2026-12-10. No code yet. Nothing from this fork has run on a pad. The owner's 2020 runs 0.19.8, below the Configurator's firmware window (3.0.0 to 3.10.0), so it needs the manual DFU update to 3.0.4 first.

## 1. What differs from the Pro

- The 2020 already has the HID file opcodes (11, 14 to 19, 32, 33), and the Configurator's Save already uses them: a 2020 Save never uses USB storage mode.
- After the first file command the pad enters File Access Mode (`enter_file_access_mode` in `Src/hid_task.c`: white LEDs, "File Access Mode" on the screen, no keys run) and leaves it only by a reset. So every Save ends with a reset (opcode 20, `NVIC_SystemReset`), and the Configurator then waits for the pad to come back and switches the profile (opcode 23).
- Connect reads the card over HID with `DUMP_SD` (32) and only fetches files whose MD5 it lacks.
- Firmware updates are USB DFU only (STM32 ROM bootloader, DFU button held at plug-in). No host can start them, and the Configurator's `flash` only prints the steps. There is no unattended install for the 2020.
- Not measured yet: a `push` to a 2020 (the Configurator's device-test-session step D9). Measure it after the DFU update, to know how much the reset costs.

## 2. Building

Open, to settle first:

- Upstream builds with Keil MDK (`firmware/evo/MDK-ARM/lul.uvprojx`, compiler ARMCLANG 6.13). The free MDK-Lite edition limits code to 32 KB, and the 3.0.4 image is about 61 KB (62,488 bytes in `duckypad_v3.0.4.dfu`), so Keil needs a paid licence for this build.
- Free route to try: generate a Makefile or CMake project from `firmware/evo/lul.ioc` with STM32CubeMX (free), build with `arm-none-eabi-gcc`, and redo the manual steps in `firmware/evo/todo_after_code_generation.txt` (custom HID buffer and endpoint sizes 63 and 64, 1 kHz polling, the RTC prescalers, the replaced customHID class files). Check that the gcc image still fits the 64 KB of flash (STM32F072C8) with room to spare; the Keil image leaves about 3 KB.
- Package the image as a DfuSe file named `duckypad_v<version>.dfu` (VID 0483, PID df11, one element at 0x08000000). The Configurator's `flash --file <path> --model 2020 --dry-run` checks the file (prefix, suffix, DFU CRC, element bounds) and prints the DFU steps; it writes nothing.
- Flash by hand: hold DFU while plugging in, then `dfu-util --device ,0483:df11 -a 0 -D duckypad_v<version>.dfu` (or ST's DfuSe on Windows), then RESET. Back up the card first.

## 3. Version scheme

Same as the Pro fork ([msetsma/duckyPad-Pro `doc/fork_plan.md` §3](https://github.com/msetsma/duckyPad-Pro/blob/master/doc/fork_plan.md#3-version-scheme); owner decision 2026-12-10, revised the same day): the fork numbers its builds on its own and does not follow upstream's version; the first plan (the patch from 101) is dropped. The Configurator tells a fork build by the info reply's fork API byte (host byte 21, section 4), not by its version ([msetsma/duckyPad-Configurator#191](https://github.com/msetsma/duckyPad-Configurator/pull/191), B187).

- Proposal: the fork's own version (`fw_version_*` in `Src/main.c`, three bytes, 0 to 255 each) starts at **1.0.0** with the first build that sets byte 21. Bump the patch for every build, the minor for a new capability bit, the major only with a new fork API version. Counted separately from the Pro fork.
- **Order:** the own numbers start only in the build that sets byte 21 to 1. The Configurator checks a pad with byte 21 = 0 against the stock window (3.0.0 to 3.10.0), so a build without the marker must keep a version inside it.
- The DfuSe file is named after the version as before: `duckypad_v1.0.0.dfu`.

## 4. Change 1: capability bits and a fork marker in the info reply

The 2020's info reply (opcode 0, `Src/hid_task.c`) fills bytes 0 to 19 as the host sees them (`hid_tx_buf[0]` is the report ID 4; version at 3 to 5, model 20 at 6, UUID 7 to 10, profile 11, sleeping 12, RTC valid 13, UTC offset 14 and 15, time 16 to 19). Bytes 20 to 63 are zero on stock firmware.

Shared layout with the Pro fork (host byte numbers):

| Byte | Meaning |
|---|---|
| 20 | Capability bits. Bit 0: HID file opcodes (stock on the 2020, so set it). Bit 1: `RELOAD_PROFILES`. Bit 2: unattended install (never on the 2020). Bit 3: SD listing with MD5 (stock on the 2020, set it). Bit 4: LED control (change 3). Bit 5: run a key's macro (change 3). Other bits 0. |
| 21 | Fork API version, 1 for the first fork build that sets byte 20. 0 on stock firmware. |

## 5. Change 2: `RELOAD_PROFILES` instead of the reset

The same opcode as the Pro fork, proposed 27 (`0x1B`; check that neither upstream has taken it before fixing the number).

- Request `[2]=27`, `[3..]` optional profile name, NUL-terminated (empty: stay on the current profile number if it still exists, else the first).
- The firmware closes any open file, leaves File Access Mode (`is_in_file_access_mode = 0`, restore the LEDs and the screen), rescans the profiles (`scan_profiles`), clears the bytecode cache (`Src/dsb_cache.c`), reloads the keymap and settings a Save can change, and goes to the profile, with no reset.
- Reply `[2]`: 0 done, 4 `NO_PROFILE`, 5 `INVALID_ARG` (no profile with that name).
- Then a Configurator Save on a fork 2020 ends with one `RELOAD_PROFILES` instead of the reset, the wait for the pad and opcode 23.

## 6. Change 3: host-to-pad control (Configurator F3)

Stock state on the 2020: opcode 4 (set one LED) is defined in `Inc/hid_task.h` but has no handler, so the pad answers `UNKNOWN_CMD`; nothing flashes an LED or runs a macro; a running script can read a global variable the host wrote with opcode 25.

- Opcode 4 with the Pro's layout (`[3]` key index 0 to 14, `[4..6]` RGB), plus a way to keep it until cleared or for a given time, and a blink pattern. Use the same opcodes and layout as the Pro fork's F3 commands, so the Configurator sends one form to both.
- A "run the macro of key N in the current profile" command, refused with BUSY while another macro runs or in File Access Mode.
- Flash is tight (about 3 KB free in the Keil build): measure the size of each change.

## 7. Notes

- Bytecode compatibility: the 2020 runs the same DSVM bytecode version as the Pro; none of these changes touch the VM. The Configurator's compiler pin must keep producing bytecode this firmware runs.
- The DFU bootloader is in ROM, so a bad build cannot remove it: hold DFU at plug-in and flash a good `.dfu`.
