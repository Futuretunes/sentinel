# Conventions

Naming conventions and coding standards. They are in one document because they
are one topic: making a change look like it belongs.

If you are reviewing a PR, this is the checklist.

## Naming

### Files

| Kind | Case | Example | Why |
| --- | --- | --- | --- |
| Package | `snake_case.yaml` | `status_led.yaml` | matches the IDs and substitutions inside |
| Board | `snake_case.yaml`, prefixed by chip | `esp32c6_sentinel_rev_a.yaml` | sorts by chip family |
| Node | `kebab-case.yaml` | `sentinel-living-room.yaml` | **the filename is the hostname** |
| Doc | `kebab-case.md` | `home-assistant.md` | web convention |

The node inconsistency is deliberate. A node's filename must equal its
`node_name`, which is a DNS hostname and therefore cannot contain underscores.
Making them identical means you never have to look up which node a file
flashes.

### Substitutions

`snake_case`. Pins end in `_pin`. Durations end in `_timeout`, `_interval` or
`_delay` and carry a unit in the value (`30s`, not `30`).

```
led_status_pin        good
LED_PIN               no — screaming case, no domain
statusLed             no — camelCase
pin_led               no — reads backwards; group by subject first
presence_timeout      good
timeout               no — timeout for what?
```

Group by subject, then attribute: `radar_tx_pin`, `radar_rx_pin`,
`radar_out_pin`. This makes related things sort together, which is worth more
than reading naturally.

### IDs

`snake_case`, subject-first, no `_id` suffix. Prefix with the domain when the
bare noun is ambiguous:

```
i2c_bus, uart_radar, led_status, buzzer_out, btn_action
```

Any ID referenced from a *different* package must be listed in the reserved-ID
table in [firmware/README.md](../firmware/README.md#pin-and-id-contract). IDs used only inside one package
need no registration but still follow the naming rules.

### Entity names

Entity `name:` values are Title Case human words, and **never repeat the room**.
Home Assistant already prefixes the device name.

```yaml
name: Temperature          # → sensor.sentinel_living_room_temperature
name: Living Room Temp     # → sensor.sentinel_living_room_living_room_temp
```

Full rules, including device classes and diagnostic categories, are in
[home-assistant.md](home-assistant.md).

## Coding standards

### Formatting

- Two-space indent. No tabs — YAML forbids them.
- LF line endings, UTF-8, trailing newline, no trailing whitespace.
- One blank line between top-level blocks. None inside a component.
- Wrap prose comments at 80 columns. Do not wrap YAML values to fit.

`yamllint` enforces the mechanical parts; see [testing.md](testing.md).

### Comments explain why

ESPHome YAML says what it does. Comments earn their place by saying what the
YAML cannot:

```yaml
# BME280 sits 8mm from the regulator; measured +1.4 °C self-heating at idle.
filters:
  - offset: -1.4
```

```yaml
# Sets an offset of -1.4        ← says nothing the next line does not
```

Every magic number gets a unit and a source — datasheet section, or the
measurement you took. In two years nobody will remember, including you.

### Configuration values are never bare literals

A threshold, timeout or interval belongs in one of two places:

1. A **substitution**, when it is a per-installation constant.
2. A Home Assistant `number` or `select` entity, when a user will want to tune
   it without reflashing.

Default to the second for anything a human might reasonably want to adjust —
presence timeouts, LED brightness, buzzer volume. This device lives in a wall
for years; "just reflash it" is a poor answer. See
[home-assistant.md](home-assistant.md#controls).

### Prefer filters to lambdas

ESPHome's built-in filters (`offset`, `multiply`, `throttle`, `delta`,
`median`, `sliding_window_moving_average`) cover most signal conditioning and
are far more readable than the equivalent C++.

When a lambda is genuinely needed:

- keep it under ten lines,
- no state that could be a `globals:` entry with a name,
- access components with `id(...)`, never raw pointers.

A lambda longer than ten lines is a design problem, not a formatting problem.
Stop and ask whether the logic belongs in Home Assistant instead.

### `!extend` and `!remove`

ESPHome lets an including file modify a component a package created:

```yaml
sensor:
  - id: !extend bme280_temperature
    accuracy_decimals: 2
```

Use it sparingly and only in **node** files. It is the right escape hatch for a
genuine one-off. If two nodes need the same `!extend`, the package needs a
substitution instead.

`!remove` is a smell. If a node must delete something a package created, the
package is doing two jobs — split it.

### Things that need an ADR, not a PR

- Adding an external component or any C++.
- Changing the framework, or adding a second one.
- Adding a layer, a directory, or a build step.
- Renaming anything in the pin/ID contract or an entity ID.

"It works" is not sufficient justification for any of the above. Write the ADR
first; see [adr/README.md](adr/README.md).

## Git

Small commits, one concern each. Imperative subject line under ~72 characters,
prefixed with the area touched:

```
presence: hold occupancy for 30s after last radar detection
boards: add ESP32-C6 rev-a pin map
docs: record why buses live in the board layer
```

Conventional Commits and commit linting are deliberately not enforced. The
changelog is written by hand at release time by someone who understands the
change, which produces better release notes than any tool.
