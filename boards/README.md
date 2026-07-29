# boards/

One file per physical board. **This is the only place in the repository where a
GPIO number may appear.**

A board file contains:

- the `esphome:` / `esp32:` block — board, variant, `framework: esp-idf`,
  `min_version`
- every substitution in the [pin contract](../docs/architecture.md#the-pin-and-id-contract),
  including pins for hardware this board may not carry
- the `i2c:` and `uart:` bus declarations, with the reserved IDs `i2c_bus` and
  `uart_radar`

A board file contains **no** sensors, entities, automations or logic. If two
rooms could reasonably want it different, it is not a board concern.

## Naming

`<chip>_<board>.yaml`, snake_case:

```
esp32c3_supermini.yaml
esp32c6_sentinel_rev_a.yaml
```

PCB revisions get their own file and are kept forever. A node in a wall running
rev-a must still be flashable after rev-b ships.

## Every pin needs a comment

State the physical header position, not just the GPIO:

```yaml
# GPIO5 — header pin 8, left side, third from USB
i2c_sda_pin: GPIO5
```

The GPIO number is for the compiler. The comment is for the person with a
soldering iron. Both matter, and only one of them is in the YAML.

Check the strapping-pin and USB-pin traps in
[docs/hardware.md](../docs/hardware.md#boards) before assigning anything.

## Adding a board

Adding a board must never require editing a file in `packages/`. If it does, the
pin contract is incomplete — extend the contract and update every board file.
Full steps in [docs/hardware.md](../docs/hardware.md#adding-a-board).
