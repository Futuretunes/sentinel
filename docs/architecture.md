# Architecture

This document explains how Sentinel is put together and, more importantly, why
it is not put together in more elaborate ways.

## The one idea

ESPHome offers a single abstraction mechanism worth building on: **packages
parametrised by substitutions**. Everything else — external components, code
generation, custom C++ — costs more to maintain than it returns on a device
this small.

So the architecture is not about layers of code. It is about deciding what
varies and giving those things stable names.

Three things vary:

1. **The board** — GPIO numbers, chip family.
2. **The node** — which room it is in, what it is called.
3. **The feature set** — which sensors are actually populated.

That gives three layers. There are no others.

## The three layers

```
nodes/sentinel-living-room.yaml     "I am in the living room, on rev-a, with everything"
        │
        ├── boards/esp32c6_sentinel_rev_a.yaml    pins + buses
        │
        └── packages/core.yaml                    wifi, api, ota
            packages/presence.yaml                LD2410C
            packages/illuminance.yaml             BH1750
            packages/climate.yaml                 BME280
            packages/status_led.yaml              WS2812
            packages/buzzer.yaml                  piezo
            packages/button.yaml                  push button
            packages/diagnostics.yaml             uptime, RSSI, version
```

### `boards/` — where hardware lives

A board file describes a piece of physical hardware and nothing else:

- the ESPHome `esp32:` block (board, variant, framework),
- every pin in the pin contract, as substitutions,
- the **buses** — I²C and UART — with their reserved IDs.

A board file contains no sensors, no entities, no automations. If you can
imagine two different rooms wanting it differently, it does not belong here.

**A GPIO number appears in exactly one place in this repository: a board file.**
That single rule is the entire hardware abstraction layer.

### `packages/` — where behaviour lives

One file per functional concern. A package:

- references pins only through substitutions (`${led_status_pin}`),
- references buses only through reserved IDs (`i2c_id: i2c_bus`),
- declares its own entities, filters and automations,
- exposes its tunable values as substitutions with sensible defaults.

A package must work unchanged on both the C3 dev board and the C6 PCB. If it
cannot, the difference belongs in the board file or in an ADR.

Packages are flat — no subdirectories. Eight files are navigable, and these
paths become public API the moment someone consumes this repo remotely
(see [Compatibility](#compatibility-and-the-public-api)).

### `nodes/` — where instances live

A node file is thin, and staying thin is the point. It sets substitutions
(name, room, board) and lists packages. Roughly thirty lines. Reading one
should tell you everything about that physical device without opening anything
else.

Nodes committed here are examples: one dev node, one representative room.
Your own rooms live in your own Home Assistant configuration.

## The pin and ID contract

This is the actual interface between layers. Board files **provide** these
names; packages **consume** them. Changing a name here is a breaking change.

### Substitutions a board must define

| Substitution | Meaning |
| --- | --- |
| `board_id` | value for ESPHome's `esp32: board:` |
| `board_variant` | ESP32 variant (`esp32c3`, `esp32c6`) |
| `i2c_sda_pin`, `i2c_scl_pin` | I²C bus |
| `radar_tx_pin` | **ESP transmit** → radar RX |
| `radar_rx_pin` | **ESP receive** ← radar TX |
| `radar_out_pin` | LD2410C digital presence output |
| `led_status_pin` | WS2812 data |
| `buzzer_pin` | piezo drive |
| `button_pin` | push button |

TX and RX are named **from the ESP's point of view**, always. This is the most
common wiring mistake in the entire project and the naming exists to prevent
it. The board file's comments should state the physical header pin too.

A board defines every pin in the contract even for hardware it does not carry.
Unused substitutions are free; conditional logic is not.

### Substitutions a node must define

| Substitution | Meaning |
| --- | --- |
| `node_name` | hostname, kebab-case, e.g. `sentinel-living-room` |
| `node_friendly_name` | Home Assistant device name, e.g. `Sentinel Living Room` |
| `room` | human room name used in entity naming |

### Reserved IDs

| ID | Declared by | Used by |
| --- | --- | --- |
| `i2c_bus` | board | `illuminance`, `climate` |
| `uart_radar` | board | `presence` |
| `led_status` | `status_led` | `presence`, `diagnostics` |
| `buzzer_out` | `buzzer` | `button` |

Do not invent an ID that a second package needs to know about without adding
it to this table.

## Why buses live in the board file

Both `illuminance` and `climate` need I²C. If each declared its own `i2c:`
block, two packages would co-own one piece of hardware and their merge
behaviour would depend on ESPHome internals. Putting the bus in the board file
— where the pins already are — gives it a single obvious owner.

The cost: a node with no radar still instantiates a UART. An idle peripheral is
harmless. The alternative — separate `bus_i2c.yaml` and `bus_uart.yaml`
packages — is more precise but adds two files and two include lines per node
for no functional gain. This is deliberately the simpler wrong-in-theory
option; see [ADR 0003](adr/0003-board-abstraction-via-substitutions.md).

## Board abstraction strategy

Two boards, one firmware:

| | ESP32-C3 SuperMini | ESP32-C6-WROOM (PCB) |
| --- | --- | --- |
| Role | development | production |
| Framework | ESP-IDF | ESP-IDF |
| Pin source | `boards/esp32c3_supermini.yaml` | `boards/esp32c6_sentinel_rev_a.yaml` |

Both use ESP-IDF. That is not a coincidence — it is the decision that makes
board independence cheap. Driver choices in ESPHome sometimes differ by
framework (notably addressable LEDs), and standardising on one framework
removes an entire class of divergence. The C6 requires ESP-IDF regardless.
See [ADR 0002](adr/0002-esp-idf-framework-only.md).

Adding a board means adding one file to `boards/` and one row to
[hardware.md](hardware.md). It must never require editing a package. If it
does, the pin contract is wrong — fix the contract, not the package.

## Where logic belongs

| Concern | Lives in |
| --- | --- |
| "Turn on the lamp when someone enters" | Home Assistant |
| "Occupancy is radar OR recent motion, with a hold-off" | Sentinel package |
| "Flash the LED red on API disconnect" | Sentinel package |
| "Notify me if the room is over 26 °C" | Home Assistant |
| "Debounce the button" | Sentinel package |

Rule of thumb: the node handles what must keep working when Wi-Fi is down, plus
whatever raw signal conditioning HA should not have to know about. Everything
else is an automation.

This matters for longevity. Logic in HA can be changed in a browser; logic in
firmware needs a flash.

## Compatibility and the public API

Sentinel has three public interfaces. Changing any of them is a breaking change
under [our versioning rules](releasing.md):

1. **Home Assistant entity IDs.** Renaming one silently breaks a user's
   automations. This is the interface that matters most.
2. **The pin and ID contract**, plus package file paths. Downstream users
   consume `packages/` over git.
3. **Pinout compatibility** with a released PCB revision.

## What was deliberately left out

| Rejected | Why |
| --- | --- |
| Custom / external C++ components | Break on ESPHome's monthly releases, demand C++ knowledge from contributors, and every planned part is natively supported. [ADR 0001](adr/0001-yaml-only-no-external-components.md) |
| A `profiles/` or `roles/` layer bundling package sets | Saves ten duplicated lines, costs a reader an extra file hop to learn what a node contains. Revisit past ~5 identical nodes. [ADR 0006](adr/0006-no-role-profiles-layer.md) |
| Subdirectories under `packages/` | Longer include paths, and those paths are public API. Eight flat files need no taxonomy. |
| A build system / Makefile / task runner wrapping ESPHome | `esphome run <file>` is already the interface. A wrapper is a second thing to learn and a second thing to break. |
| Templating YAML with Jinja, Ansible or a script | Substitutions cover every real need here. Generated YAML is unreadable in diffs and undebuggable in ESPHome's error messages. |
| MQTT alongside the native API | The native API is faster, encrypted and gives HA proper device discovery. Adding MQTT doubles the entity surface for a use case nobody has stated. |
| A shared "sensor base" abstraction | Three sensors with nothing meaningfully in common. Abstraction here would be pure ceremony. |
