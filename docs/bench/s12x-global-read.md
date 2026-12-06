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
   matches step 2's local data.
6. **Still undisturbed**: repeat step 1. `TCNT` still advancing, no new reset flags,
   console unchanged throughout.

Pass = every comparison matches and step 6 shows no disturbance. Record the part
(SDID via `$U identify`), pod, firmware version, and results under this file's
"Results" heading, then report.

## Results

_Not run yet._
