# usbdm-cli: notes for coding agents

The Zig CLI for USBDM BDM pods. The user docs are in README.md. This file covers how to
work on the code.

## Build and check

Use Zig 0.16 (`minimum_zig_version`). Run these before every commit; they're what CI runs:

```sh
zig fmt --check build.zig build.zig.zon src
zig build test --summary all
zig build -Doptimize=ReleaseSafe && ./scripts/sim-check.sh zig-out/bin/usbdm
```

- **Cross-compiling:** `zig build -Dtarget=x86_64-linux-gnu` (or `aarch64-linux-gnu`, `x86_64-windows`, …).
- **Device table:** `tools/gen_devices.zig` builds the part table from `vendor/usbdm-devices/*.xml`
  at build time. Its `REPORT:` lines are informational, not errors.
- **Upstream code:** `vendor/` is pinned upstream code. Don't edit it; regenerate or re-vendor it.

## Where things live

- **Wire format:** `protocol.zig` (the command set) and `session.zig` (the typed commands)
  follow the USBDM firmware. To check behaviour, read the firmware source
  (`CmdProcessingHCS.c` and friends, USBDM 4.12) rather than guessing.
- **Flash programming:** `ramflash.zig` runs the vendored RAM flash routines.
  `hcs08.zig`/`clock.zig` do the HCS08/S08P bring-up. The HCS12 init is in `main.zig`.
- **`--sim`:** `sim.zig` emulates the pod and target, and `cpu08`/`cpu12`/`cfv1` run the
  real routines. A feature without a sim model must refuse `--sim`, not fake a pass.

## Hardware rules (bench pods)

- **Selecting a pod:** with more than one pod on a hub, select it with `--device <n>`, never
  `--serial`. `--serial` opens every pod and has corrupted another pod's BDM traffic.
- **Running boards:** only read. HCS12 `connect` is sync-only, and BDM reads steal bus
  cycles. Anything that resets, halts, writes or powers the target needs the owner's go.
- **S12X `--global`:** it uses BDMPPR. Each global access, and each HCS12 connect, clears it
  afterwards. If BDMPPR were left set, later local reads of the flash windows would be
  redirected, even from another process.
- **S08P:** a plain mass `erase` leaves the part secured at the next reset, so use
  `unsecure`. A blank part run with a normal reset loops on ILAD resets. To recover it,
  hold BKGD low (`pins bkgd=low`) while cycling power.
- **Bench changes:** write a plan under `docs/bench/` for any hardware-facing change, and
  record the results there.

## Repo and releases

- **Upstream:** this repo (`udv2g/usbdm-cli`) is the maintained line. The original upstream
  (`0xJustus/usbdm-cli`) is inactive, so don't open PRs there.
- **Rolling build:** a push to `main` refreshes the **Latest (main)** pre-release (tag `latest`).
- **Stable releases:** pushing a `v*` tag publishes one. Bump `build.zig.zon` `.version` and
  `tool_version` in `src/main.zig` together.
