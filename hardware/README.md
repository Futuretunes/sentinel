# hardware/

Everything physical: PCB, enclosure, bill of materials, fabrication outputs and
production notes. Nothing here is required to build or flash the firmware.

**Status: nothing has been designed yet.** This file describes the intended
layout. The only hardware in use is an off-the-shelf ESP32-C3 SuperMini with
breakout modules; the parts list, wiring and pin traps are in
[docs/parts-and-pins.md](../docs/parts-and-pins.md).

Before starting a PCB, settle the chip family: see the
[hardware reality check](../docs/HARDWARE_ABSTRACTION.md#8-hardware-reality-check).
The C3 SuperMini has no spare pins for the deferred audio and IR hardware.

## Layout — revision first

```
hardware/
  rev-a/
    schematic.pdf        exported; reviewable without EDA software
    pcb/                 KiCad project files
    bom.csv
    fab/                 gerbers, drill, pick-and-place
    enclosure/           STEP + STL, or a pointer to the revision it reuses
    production.md        assembly, flashing and test steps for a built unit
    notes.md             what changed, what is known-wrong, what to fix next
  rev-b/
```

**Revision is the top-level key, not artefact type.** Everything here is
revision-specific: an enclosure fits one board outline, a BOM matches one
schematic, pick-and-place files match one layout. Grouping by type instead —
`pcb/`, `enclosure/`, `bom/` — would scatter one physical product across four
directories and invite the mismatch that ships a rev-b board in a rev-a case.

Where an artefact genuinely does not change between revisions, the newer
revision points at the older one in a line of `notes.md`. A pointer is cheaper
than a copy and cannot drift.

**Revisions are never deleted or edited after manufacture** — someone has that
board in a wall, and they may need to rebuild firmware for it years from now.

## Revision conventions

- Letters (`rev-a`, `rev-b`), tracked independently of firmware version numbers.
  See [docs/releasing.md](../docs/releasing.md#what-is-not-versioned-with-the-firmware).
- Each revision has a matching board file in
  [`firmware/boards/`](../firmware/README.md), kept for as long as any unit
  exists.
- Always export `schematic.pdf`. A reviewer without KiCad installed should still
  be able to check your wiring, and in ten years the PDF will open when the
  project file may not.

## `notes.md` is the important file

For each revision, record:

- what changed from the previous revision, and why
- errata — what is wrong with this board and the workaround
- measurements that inform firmware, especially **BME280 self-heating offset**,
  which the climate package needs and which is a property of the layout

That last point is the main reason firmware developers will ever open this
directory. Firmware calibration constants have their origin here.

## Layout guidance that affects firmware

- Keep the BME280 away from the regulator and the ESP32 module. Fixing
  self-heating in copper is better than calibrating it away in YAML.
- Keep the radar UART away from the switching regulator.
- Respect the strapping-pin and USB-pin constraints in
  [docs/parts-and-pins.md](../docs/parts-and-pins.md#pin-selection-rules). A pin assignment
  that boots on the bench but not from cold power-up is a board problem that
  looks like a firmware problem.
