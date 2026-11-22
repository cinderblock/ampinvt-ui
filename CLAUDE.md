# ampinvt-ui: agent notes

Read [README.md](README.md) first. It covers the link parameters, the sparse 256-aligned address space, function `0x03`
only, the inter-frame gap, the safety model and the USB isolator. The register map and its notes live in
[`src/registers.ts`](src/registers.ts).

## Traps

- **Voltage scale.** Voltage *settings* are 12 V-equivalent tenths (`raw × 0.4`); voltage *readings* are plain tenths
  (`raw ÷ 10`). Check which one a register is before converting.
- **Re-test any single-hit response before believing it.** Rapid baud and slave-address scans have produced
  non-reproducible "responses" (e.g. a lone frame at 115200, a slave-4 hit at 19200) that were artifacts of switching
  baud mid-scan. The real link is 9600 8N1, slave 1.
- **Use the tools, not hand-rolled frames.** `tools/scan_*.py` probe the map and `tools/set_reg.py` writes. Writes use
  function `0x06` and must keep the read-before-write `expect` guard.
- **USB faults are electrical.** "Enumerates on Windows" proves nothing about whether a host pairing is sane: the
  inverter's CH340 sits on the battery bank's ground. On Linux, `can't create /dev/ttyUSB0: Read-only file system`
  means the device vanished from the bus, not a permissions problem.

## Releases and the signing key

Releases go through CI only (`.github/workflows/release.yml`, tag `v*`); don't build or publish from the CLI. The
updater's private signing key lives on the maintainer's workstation at `~/.tauri/ampinvt-ui.key` (keep a backup), and
CI holds it as the `TAURI_SIGNING_PRIVATE_KEY` secret. Never copy it into the repo.
