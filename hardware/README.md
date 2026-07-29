# hardware/

Design files for the custom Sentinel PCB. Nothing here is required to build or
flash the firmware.

## Layout

```
hardware/
  rev-a/
    schematic.pdf        exported, reviewable without EDA software
    sentinel.kicad_pro   project files
    bom.csv
    notes.md             what changed, what is known-wrong, what to fix next
```

One directory per revision, lettered. **Revisions are never deleted or edited
after manufacture** — someone has that board in a wall, and they may need to
rebuild firmware for it years from now.

## Revision conventions

- Letters (`rev-a`, `rev-b`), tracked independently of firmware version numbers.
  See [docs/releasing.md](../docs/releasing.md#what-is-not-versioned-with-the-firmware).
- Each revision has a matching board file in [`../boards/`](../boards/), kept for
  as long as any unit exists.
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
  [docs/hardware.md](../docs/hardware.md#pin-selection-rules). A pin assignment
  that boots on the bench but not from cold power-up is a board problem that
  looks like a firmware problem.
