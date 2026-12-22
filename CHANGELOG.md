# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning: [SemVer, with the public API defined in docs/releasing.md](docs/releasing.md).

Breaking changes get their own section stating the old and new entity IDs, and
what a user must change in Home Assistant before flashing.

## [Unreleased]

### Changed — Sentinel Core

- Adopted the [Sentinel Core architecture](docs/ARCHITECTURE.md). Design only;
  the firmware is unchanged.
- READMEs rewritten to describe the current state and what is left to do. The
  pin and ID contract moved to `firmware/README.md`.

### Resolved

- [ADR 0008](docs/adr/0008-peripherals-own-their-own-configuration.md) moved
  from Proposed to Accepted. The LD2410C's `timeout` number is 1-second
  granularity across ~18 hours — finer than a hand-written firmware filter
  would realistically offer — so the concern the ADR was provisionally
  accepted against does not hold. No code change; `presence.yaml` already
  implements the decision as written.

### Added — baseline firmware

- First working firmware for the ESP32-C3 SuperMini, covering all seven baseline
  peripherals: LD2410C presence, BH1750 illuminance, BME280 climate, WS2812
  status LED, passive piezo buzzer and push button.
- `firmware/boards/esp32c3_supermini.yaml`, nine packages, and two node files.
- Verified with ESPHome 2026.7.3: both nodes pass `esphome config`, and
  `sentinel-dev` compiles — 34.4% RAM, 55.5% flash.
- **Not yet run on hardware.** The Tier 3 checklist in `docs/testing.md` is
  outstanding, including the BME280 self-heating offset, which is currently 0.0.
- Zero lambdas and zero external components, as
  [ADR 0001](docs/adr/0001-yaml-only-no-external-components.md) requires.
- [ADR 0008](docs/adr/0008-peripherals-own-their-own-configuration.md)
  (**Proposed**): a peripheral's own configuration entities are preferred over
  reimplementing its behaviour in firmware. Raised by implementation, not design.

### Changed — corrections found by implementing

- `secrets.yaml` now lives at `firmware/nodes/`. ESPHome resolves `!secret`
  relative to the file using the tag and to the directory of the config being
  run, never the repository root, so a root-level secrets file is invisible to
  packages in a subdirectory.
- Contract table: dropped `room`, which nothing could ever have consumed
  because entity names are forbidden from repeating the room. Added
  `logger_hardware_uart`, without which `esphome logs` is silent on a
  native-USB board.
- Reserved IDs: `buzzer_out` and `led_status` turned out not to be needed across
  package boundaries and are now package-local. Added the `buzzer_beep` script,
  which gates on the *Buzzer Enabled* switch so no caller can bypass it.
- `Button` added to the consumer entity tier, making it a versioned promise.
- Contributor checklist now says to *verify* `device_class` and `state_class` in
  the merged config rather than to set them, since ESPHome platforms supply them.

### Added

- Project foundation: repository layout, documentation and decision records.
- Three-layer configuration model — `firmware/boards/`, `firmware/packages/`,
  `firmware/nodes/` — with a documented pin and ID contract as the hardware
  abstraction.
- Seven seed ADRs covering framework choice, the no-C++ rule, board abstraction,
  the layer model, versioning, the rejected profiles layer, and bus ownership.
- `docs/principles.md` — nine engineering principles, each naming what it rules
  out, used as the tie-breaker in review.
- CI: `esphome config` for every node, `esphome compile` per board, `yamllint`.

### Changed — first architecture review

- Firmware moved under `firmware/`, leaving three top-level directories
  (`firmware/`, `hardware/`, `docs/`) that scale as PCB, enclosure, BOM and
  production artefacts arrive. Done pre-release, while include paths are not yet
  public API.
- **Buses moved out of board files** into `firmware/packages/buses.yaml`. Board
  files were per-board, so a bus declared there was duplicated once per board.
  Board files are now pure pin tables. [ADR 0007](docs/adr/0007-buses-move-out-of-board-files.md)
- Board files no longer declare pins for hardware they do not carry. A node
  including a package whose pins are undefined now fails validation with the
  missing substitution named.
- The versioned public API narrowed to **consumer** entity IDs. Diagnostic
  entity IDs may change in a minor release, which keeps MAJOR rare enough to
  carry information.
- Concrete package sizing and admission rules added, replacing the earlier
  concession that `diagnostics.yaml` violated the one-responsibility rule.
- `hardware/` documented revision-first, so an enclosure cannot drift from the
  board outline it fits.
- `docs/hardware.md` renamed `docs/parts-and-pins.md`, removing the collision
  with the `hardware/` directory.

### Removed

- `boards/README.md`, `packages/README.md` and `nodes/README.md` — 144 lines
  restating rules that also live in `docs/architecture.md`, i.e. three extra
  places for those rules to drift. Replaced by one `firmware/README.md` that
  maps the layers and points at the single source.

### Fixed

- `secrets.yaml.example` shipped an `api_encryption_key` that was not valid
  base64, which would have failed every CI run as soon as a node file existed.
  CI now generates a fresh key per run.

No firmware yet. Nothing to flash.
