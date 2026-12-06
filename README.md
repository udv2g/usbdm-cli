# usbdm-cli

A Zig command-line tool for **USBDM** BDM programmer/debuggers (developed on the
JS16CWJ-based **FZ0622C**): connect, read/write memory and registers, program flash and
EEPROM, and serve GDB, for HCS08/RS08, HCS12/S12X and ColdFire V1 targets.

This is the maintained continuation of
[0xJustus/usbdm-cli](https://github.com/0xJustus/usbdm-cli), which has been inactive since
August 2026. It adds S12G and S12XE/XS/XF flash, S08P flash and EEPROM, HCS08 oscillator
trim, S12X global-address access and more. Bug reports and pull requests are welcome
[here](https://github.com/udv2g/usbdm-cli/issues).

## Install

Download a binary from [Releases](https://github.com/udv2g/usbdm-cli/releases): the newest
`v*` release is the stable one; **Latest (main)** is a rolling pre-release built from every
push to `main`.

| Platform | File |
| --- | --- |
| Linux x86-64 / ARM64 (e.g. Raspberry Pi 64-bit) | `usbdm-x86_64-linux-gnu`, `usbdm-aarch64-linux-gnu` |
| macOS Apple silicon / Intel | `usbdm-aarch64-macos`, `usbdm-x86_64-macos` |
| Windows x86-64 / ARM64 | `usbdm-x86_64-windows.exe`, `usbdm-aarch64-windows.exe` |

Each is a single self-contained executable (libusb is linked in). Rename it to `usbdm`,
put it on your `PATH`, and check with `usbdm list`.

- **Linux:** `chmod +x usbdm`. To use the pod without root, add a udev rule, e.g.
  `/etc/udev/rules.d/70-usbdm.rules`:
  ```
  SUBSYSTEM=="usb", ATTR{idVendor}=="16d0", ATTR{idProduct}=="0567", MODE="0666"
  SUBSYSTEM=="usb", ATTR{idVendor}=="16d0", ATTR{idProduct}=="06a5", MODE="0666"
  ```
  then `sudo udevadm control --reload-rules` and replug the pod.
- **macOS:** `chmod +x usbdm`. The binary isn't signed, so clear the download quarantine
  once: `xattr -d com.apple.quarantine usbdm`.
- **Windows:** the tool talks to the pod through WinUSB. If `usbdm list` doesn't see it,
  install the USBDM drivers or bind WinUSB to the pod with a tool such as Zadig.

Or build from source (see [Build](#build)).

## Commands

```text
usbdm list [--all]                        # enumerate BDM interfaces
usbdm version | probe | status            # firmware / capabilities / connection
usbdm connect --target hcs08              # bring up the target (retry ladder)
usbdm identify --target hcs12             # read the SDID, name the part(s)
usbdm reset [--normal|--special] [--hardware|--software|--power]
usbdm halt | go | step
usbdm regs | reg pc [0x1234]              # read/write core registers
usbdm read 0x1000 0x100 | write 0x80 aa bb | fill 0x80 0x40 0xff
usbdm dump 0x8000 0x4000 -o fw.s19        # bin/srec/ihex by --format or suffix
usbdm read 0x100000 0x100 --global --target hcs12   # S12X 23-bit global address
usbdm load image.s19                      # write an image into RAM (not flash)
usbdm pins bkgd=low reset=3state | release

usbdm program app.s19 --part mc9s08jm60   # erase affected sectors, program, verify
usbdm verify | erase [0xADDR] | blank-check --part ...
usbdm program app.s19 --part mc9s08sh16 --trim 33.6   # HCS08: re-trim the oscillator
usbdm unsecure | secure --part ...        # clear / set flash security
usbdm eeprom img.s19 --part mc9s12g240    # EEPROM/data-flash (S12G GMMC, S08P PA8..PA60)
usbdm gdb --port 1234                     # GDB remote stub over TCP
```

Exit codes: `0` ok, `2` usage, `3` no device, `4` BDM/target, `5` flash,
`6` verify mismatch, `7` file I/O.

## Build

Requires **Zig 0.16**.

```sh
zig build                              # -> zig-out/bin/usbdm
zig build test                         # run tests
zig build -Dtarget=x86_64-linux-gnu    # cross-compile
zig build -Dsystem-libusb              # link system libusb
```

Builds natively on Linux/macOS/Windows. Windows uses WinUSB.

## `--sim`

Runs any command against a software virtual target. A CPU emulator
executes the real vendored flash routines, so `program` and `gdb` single-step
behave as on-target. USB-only commands (`probe`/`version`/`list`) are declined.

## Flash programming

Reference RAM flash-routine method: vendored routines run on the target CPU.
Geometry (`--part`) comes from a build-time table of 215 parts (vendored USBDM
device DB), which also backs `identify`. Families: HCS08/RS08 (classic and the S08P
PA/PT/PL/PB parts), HCS12 (classic S12, S12G, and S12XE/XS/XF on the paged map), CFV1,
plus S12G and S08P EEPROM. Destructive
commands confirm unless `--force`. HCS12 flash operations start with a
special-mode reset, so the target does not need to be halted first.

### HCS12 flash

Three flash modules are covered, each by its vendored USBDM routine:

| Family | Routine | Parts |
| --- | --- | --- |
| Classic S12 | FTS | e.g. MC9S12DP256 |
| S12G (FTMRG) | GMMC | G48..G240, GA240, VR48/64 (G96 verified) |
| S12XE/XS/XF (XFTMRK) | XMMC | XEP100 family, XS64/128/256, XF512 (XET256 verified) |

Every HCS12 flash command starts with a special-mode hardware reset and a reconnect, so
a board running its own code can be flashed without halting it first (a running target
acks memory access but not the PC write that starts the routine). The FTMRG and XFTMRK
routines report an invalid divider unless `FCLKDIV` is already loaded, so the tool does
what the reference script does before running them: COP off, `FCLKDIV` from the measured
bus clock, `FPROT`/`EPROT` unprotected.

**Paged flash.** The S12G and S12X parts are programmed through the PPAGE window.
`pages`/`pageEnd` come from the device DB: G96 is pages 0x0A-0x0F (96K), and the flat
sliver below 0x4000 is left out because the pages already cover the whole flash. XMMC
entries size the window from the page count (1024K starts at page 0xC0).

**Image handling for FTMRG.**

- `program` and `verify` merge records that share one 8-byte write unit. FTMRG refuses a
  second write to a phrase, which sparse vector records (two vectors in one phrase) hit.
- If the image erases the security sector without defining the security byte, `program`
  writes the unsecured value (`FSEC` = 0xFE). An erased 0xFF reads as secured.

`--sim` refuses XFTMRK parts: there is no S12XE flash model, and the FTS one would report
a meaningless pass.

Verified on hardware: MC9S12XET256 (61 KB across both fixed windows and four PPAGE pages,
read back through the raw BDM) and MC9S12G96 (all segments of an EVSE image verified,
`FSEC` 0xFE, reset vector 0xC000). Not covered: neither image has been tested running on
the G96, and the other S12G parts use the same routine but are untested.

### HCS08 flash bring-up and oscillator trim

Before the routine runs, an HCS08 flash command does what `UsbdmFlashProgrammer` does:
a software special reset and halt (the device DB's default), COP off (`SOPT`), the ICS
clock set to a known speed, and `FCDIV` loaded from the *measured* bus clock (the BDC is
switched to the bus clock, `CLKSW=1`, so the pod's speed reading is the bus). `FCDIV` is
write-once per reset, which is why this has to come first.

The oscillator trim (`NVFTRIM`/`NVTRIM`, 0xFFAE/0xFFAF on ICS parts) lives in the same
sector as the vectors, so programming a normal image erases it and the part then runs
~30 % slow. Two ways to keep it:

- by default the chip's own trim bytes are copied into the image before the erase
  (only where the image leaves them unset);
- `--trim <kHz>` re-trims: the BDM clock is measured at a low speed while the trim is
  searched (binary search, then a +/-8 sweep with a least-squares fit), and the result is
  written into the image. `--part` is required. The frequency is the *internal reference*
  (e.g. 33.6 for an 8.6016 MHz bus on an ICSV2 part); `--nvloc <addr>` overrides where the
  two bytes go (default by clock type, from USBDM's DeviceData.cpp).

```
usbdm program app.s19 --part mc9s08sh16 --trim 33.6
```

Trim is implemented for the ICS clock variants (tested on ICSV2, MC9S08SH16); ICG and MCG
parts get the preserve-by-default behaviour only. A mass erase (`erase`, `unsecure`)
removes the trim and says so.

### S08P flash (PA/PT/PL/PB)

The S08P parts (the device DB's "HCS08Plus") are HCS08 cores with a different register
map (0x30xx) and an FCCOB command-queue flash controller at 0x3020, closer to the S12G one
than to the classic HCS08 controller. Each family has its own vendored USBDM routine:

| Parts | Routine | Notes |
| --- | --- | --- |
| PA8..PA60, PT8..PT60, PL8..PL60 | PTxx (large code) | flash + EEPROM (0x3100) |
| PA2, PA4 | PAxx-small (small code) | flash only (their EEPROM routine is not vendored) |
| PB8, PB16 | PBxx (large code) | no verify op: verify is a BDM readback |

What differs from a classic HCS08 flash operation (refs: `HCS08-PTxx-flash-scripts.tcl`,
MC9S08PA60RM):

- The software special reset goes through `SBDFR` at 0x3001, not 0x1801. `--part`
  selects it for every command, `reset` included.
- No `SOPT` write. The device DB's `soptAddress` (0x3030) is `WDOG_CS1` on these parts.
  The watchdog is off in active background mode and the routines refresh it while they
  run. PB has a classic COP in `SOPT5` (0x3008), which is cleared, as the reference
  script does.
- `FCLKDIV` = (bus kHz + 399) / 1000 - 1 for a ~1 MHz flash clock (RM Table 4-7, 1-20
  MHz bus). Then `FPROT`/`EEPROT` are opened. Without the divider the controller refuses
  every command.
- Flash is programmed in 4-byte phrases. Records are padded with 0xFF and merged where
  they share a phrase.
- If an image rewrites the 0xFE00 sector without defining `NV_FSEC` (0xFF7F), `program`
  writes 0xFE (unsecured), as for S12G.
- `program` and `verify` route records at the EEPROM's CPU address (0x3100..0x31FF) to
  the EEPROM commands. `eeprom` takes either those addresses or 0-based offsets.
- `erase` (mass) and `unsecure` run *Erase All Blocks* from the host through the NVM
  registers, which also clears the EEPROM. On a secured part RAM is closed to BDM, so the
  routine can't run until that command has unsecured the part (RM 4.5.2.7.2). `unsecure`
  then programs `NV_FSEC` with the routine. A plain `erase` leaves `NV_FSEC` erased
  (0xFF), so the part comes up secured at the next reset, including the special reset
  that `program` starts with. Run `unsecure` instead before programming an image.
- `identify` reads the SDID at 0x3002. PA32/PA60/PT32/PT60/PL32/PL60 share one SDID, as
  do the 8K/16K parts, so `--part` is still needed.
- `--trim` works on ICSV4 (bus = reference × 512 / BDIV, no /2). The trim bytes go to
  0xFF6E/0xFF6F.

The upstream PTxx/PBxx routines test `FSTAT` with `BIT $05` (a direct read of port
register 0x0005) where `BIT #` was meant, so they don't reliably report `ACCERR` or
`FPVIOL`. The program op's built-in blank check and verify catch a failed program or
erase anyway. With `--no-verify` on a PB part, nothing would catch it.

`--sim` emulates S08P parts: a full HCS08 core runs the real routines against an FCCOB
model (FCLKDIV gating, phrase alignment, security, Erase All Blocks). It also models the
illegal-address reset (ILAD), so a routine that strays outside the memory map fails in
the simulator, as it would on the part.

Bench-tested on an MC9S08PA32 (SDID 0x6040) through a JS16 pod. These all worked:
`identify`, `connect`, `program`/`verify` (flash and EEPROM), sector `erase`, mass
`erase`, and `unsecure`, both unsecured and on a secured part. A 32 KB firmware image
round-tripped through all of them. PT, PL, PB and PA2/PA4 have only run in the simulator.

Several programs driving pods on one USB hub? Pick each pod with `--device <n>`, not
`--serial`. `--serial` opens every pod to read its serial number, and on a busy bench
that disturbed BDM traffic on another pod. Every routine download is now read back
before it runs, so a corrupted download fails cleanly ("read back wrong twice") instead
of executing.

## S12X global addresses (`--global`)

`read`, `dump`, `write`, `fill` and `load` take `--global` on `--target hcs12` for
S12XE/XS/XF parts: `<addr>` is then a 23-bit global address (0x000000..0x7FFFFF), e.g.
D-flash at 0x100000 or the fixed P-flash page at 0x7FC000. The firmware loads the BDM's
own `BDMPPR` with the page (`MS_Global`), so the CPU's PPAGE/EPAGE/RPAGE are never
touched, and transfers are split at 64 KiB page boundaries. `--part` naming a non-S12X
part (classic S12, S12G) is refused, since `BDMPPR` there only remaps the 0x8000 window.

Reads don't halt the target: `connect` on HCS12 only syncs (no reset), and BDM memory
reads steal single bus cycles from a running CPU. Avoid peripheral registers with
read side effects, and don't read D-flash while the application is erasing or
programming it. Every `--global` access ends by clearing `BDMPPR`, and every HCS12 connect
clears it too. Verified on an MC9S12XEP100 running its application: global reads match the
local windows and the image, and the target was not disturbed (`docs/bench/s12x-global-read.md`).

## GDB remote stub

`usbdm gdb` serves the GDB remote protocol over TCP: registers, memory,
single-step, `continue`/`vCont`, flash `load` (`vFlash*`), `monitor reset`/`halt`.
Hardware breakpoints on HCS08, classic-S12 HCS12, and CFV1; S12G, S12X and
watchpoints use GDB software breakpoints.

## Layout

- `usb` / `protocol` / `transport` / `session` - libusb wrapper, command set,
  bulk framing, typed commands
- `target` / `device` - register/status decode; per-device flash+RAM geometry + SDID map
- `ramflash` / `flash` - RAM flash-routine engine; BDM byte access
- `hwbreak` / `gdb` / `gdbstub` - hardware breakpoints; GDB RSP dispatch + framing
- `hexfile` / `hexdump` / `tty` - S-record/IHEX codec; output formatting
- `hcs08` / `clock` - HCS08 flash bring-up (reset, COP, ICS clock, FCDIV; S08P SBDFR,
  FCLKDIV, Erase All Blocks); oscillator trim search
- `sim` - software virtual dongle+target (`--sim`)
- `cpu08` / `cfv1` / `cpu12` - functional CPU + flash-module emulators (`cpu08`: the
  full HCS08 instruction set, classic FCMD and S08P FCCOB controllers)
- `main` - CLI + GDB TCP server
- `vendor/` - pinned upstream: libusb, `Commands.h`, flash-routine blobs, device XML

## Known issues

- **S12G EEPROM erase sector is hardcoded to 4 bytes.** `tools/gen_devices.zig` sets
  `ee_sector = 4` for every GMMC (S12G, GA, VR) EEPROM block. The vendored XML gives
  `sectorSize="4"` for all 11 of those entries, so the table is right today. TODO: read
  `sectorSize` from the XML (default 4), as the PTxx branch does, so the table follows the
  vendored device database. Verified on an MC9S12G96 only; G128, G192, G240, GA and VR are
  not yet tested on silicon.

## License

usbdm-cli - a CLI for FZ0622C USBDM/OSBDM BDM programmer-debugger interfaces.
Copyright (C) 2026 Justus Johnson and the usbdm-cli contributors.

This program is free software; you can redistribute it and/or modify it under the terms
of the GNU General Public License as published by the Free Software Foundation; either
version 2 of the License, or (at your option) any later version. The full GPL-2.0 text
is in [`LICENSE`](LICENSE).

This licensing follows from the project's derivation of the GPL-licensed USBDM
firmware/host sources and its static linking of libusb (LGPL-2.1); see
[`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md).
