# Bench test: S12X `--global` reads (read-only, non-intrusive)

Branch `s12x-global-read`. Target: an S12XE-class board left **running** its
application. Nothing here resets, halts, powers, or writes the target.

## Rules

- Take the bench lock first; run only after the bench's current run has passed.
- Address the pod with `--device <n>`, never `--serial` (it disturbs other pods).
- No `--vdd`, no `reset`/`halt`/`go`, no `write`/`fill`/`load`, no flash commands.
- Add `--part <xep100-family part>` if known: the tool then refuses a non-S12X part.

Build the branch binary for the bench host, e.g.
`zig build -Dtarget=aarch64-linux-gnu -Doptimize=ReleaseSafe` (or `x86_64-linux-gnu`).

`U="usbdm --target hcs12 --device <n>"` below.

## Steps

1. **Baseline (still running?)** Read the free-running timer and reset flags:
   `$U read 0x0044 2` twice a second apart (ECT `TCNT` must change), and
   `$U read 0x0037 1` (`CRGFLG`: note PORF/LVRF). Note the console is live.
2. **Addressing cross-check vs. the fixed local windows** (P-flash doesn't change):
   - `$U read 0x7FC000 0x4000 --global` == `$U read 0xC000 0x4000` (page 0xFF)
   - `$U read 0x7F4000 0x4000 --global` == `$U read 0x4000 0x4000` (page 0xFD)
   Compare with `--json` or `dump -o` + `cmp`.
3. **64 KiB split**: `$U read 0x7EFFF0 0x20 --global` must equal
   `$U read 0x7EFFF0 0x10 --global` followed by `$U read 0x7F0000 0x10 --global`.
4. **D-flash**: `$U dump 0x100000 0x8000 --global -o dflash.bin`, twice; files match
   (unless the app is writing D-flash). With EEE enabled, also dump the EEE buffer
   RAM `0x13F000 0x1000 --global`.
5. **BDMPPR released**: a plain local read right after (`$U read 0xC000 0x10`)
   matches step 2's local data, and run as its own process (a new process must
   not inherit a redirected BDMPPR).
6. **Still undisturbed**: repeat step 1. `TCNT` still advancing, no new reset flags,
   console unchanged throughout.

Pass = every comparison matches and step 6 shows no disturbance. Record the part
(SDID via `$U identify`), pod, firmware version, and results under this file's
"Results" heading, then report.

## Results

### Run 1 - 94e02c0, bench B, 2026-12-06 09:26-09:28: FAIL at step 5

Run by the bench-B coordinator (full write-up:
`~/Claude/ItsElectric/evcc-g2-and-global-read-test-2026-12-06.md`; raw files on bench B
in `~/bench-b-flash/evcc-ev53-20261206/global-test/`). Pod `--device 0`, BDM firmware
4.12 (hw 0x8d), SDID 0xC082 (`mc9s12xep100-family`, the EVCC running f977bd2), bench
B's read-only build (command whitelist, no reset), so dumps were `read --json`.

| Step | Result |
|---|---|
| 1 baseline | PASS: TCNT advancing, CRGFLG 0x08 |
| 2 global 0x7FC000 / 0x7F4000 vs local 0xC000 / 0x4000 | PASS, 0 differ |
| 3 read across 0x7F0000 | PASS |
| 4 D-flash 0x100000+0x8000, EEE RAM 0x13F000+0x1000, twice | PASS, identical |
| extra: P-flash 0x7C0000+0x40000 vs the f977bd2 S19 | PASS, 0 of 71,136 differ |
| 5 local 0xC000 after the global reads | **FAIL**: 16 x 0x00 |
| 6 TCNT/CRGFLG | FAIL as measured, but artefacts of step 5 (see below) |

Cause: BDMPPR was left at BPAE | last page, so every later *local* BDM read - even from
a new process - was redirected to that global page (step 6's "TCNT" and "CRGFLG" were
the P-flash bytes at 0x7F0044/0x7F0037). The firmware clears BDMPPR only when its
cached copy is non-zero, and `set_target` at the start of every process zeroes that
cache. The board was not disturbed: TCNT read via `--global` at 0x000044 kept
advancing, CRGFLG stayed 0x08, and the app still answered as f977bd2.

Fix (next commit): every `--global` access ends with a WRITE_BD of 0x00 to BDMPPR
(0xFF08), also on error, and every HCS12 connect clears it (best-effort), which also
repairs a BDMPPR left set by an older build. Re-run steps 5-6 to confirm.

### Run 2 - 169c8f6, bench B, 2026-12-06 09:38:42-09:38:56: PASS (8/8)

Same pod, part, and read-only build patch (the BDMPPR clear runs inside `read`/connect,
so the command whitelist allows it). Witness: the old e9fd3db read-only build, which
never touches BDMPPR, read alongside, so a correct read from it proves BDMPPR was really
released on the target. Log on bench B: `~/bench-b-flash/evcc-ev53-20261206/global-test-2/rerun-169c8f6.log`.

| Step | Result |
|---|---|
| 0 state left by run 1 | old tool's local 0xC000 read redirected (BPAE still set) - bug confirmed persistent |
| 1 baseline (new tool; connect cleared BDMPPR) | PASS: TCNT 1173 -> dba9, CRGFLG 0x08 |
| 2 global 0x7FC000 / 0x7F4000 vs local 0xC000 / 0x4000 | PASS, 0 differ, match the morning's local reads |
| 5 local 0xC000 right after a global read of 0x7FFFF0 | PASS from both the new tool and the old witness |
| 6 TCNT advancing | PASS from both tools |
| 6 reset flags | PASS: CRGFLG 0x08 -> 0x08 (0x88 once: bit 7 RTIF, not a reset flag) |

The app still answered as f977bd2 / EV / 5.3c afterwards, and pod 0's BDMPPR is clear.
