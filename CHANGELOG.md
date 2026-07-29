# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning: [SemVer, with the public API defined in docs/releasing.md](docs/releasing.md).

Breaking changes get their own section stating the old and new entity IDs, and
what a user must change in Home Assistant before flashing.

## [Unreleased]

### Added

- Project foundation: repository layout, documentation and decision records.
- Three-layer configuration model — `boards/`, `packages/`, `nodes/` — with a
  documented pin and ID contract as the hardware abstraction.
- Six seed ADRs covering framework choice, the no-C++ rule, board abstraction,
  the layer model, versioning, and the rejected profiles layer.
- CI: `esphome config` for every node, `esphome compile` per board, `yamllint`.

No firmware yet. Nothing to flash.
