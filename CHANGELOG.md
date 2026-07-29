# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning: [SemVer, with the public API defined in docs/releasing.md](docs/releasing.md).

Breaking changes get their own section stating the old and new entity IDs, and
what a user must change in Home Assistant before flashing.

## [Unreleased]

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
