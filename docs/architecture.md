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

Everything ESPHome builds lives under `firmware/`. Paths below are relative to
it.

```
nodes/sentinel-living-room.yaml   "living room, rev-a, everything populated"
        │
        ├── boards/esp32c6_sentinel_rev_a.yaml   pins, and only pins
        │
        ├── packages/core.yaml           baseline: wifi, api, ota, logger
        ├── packages/buses.yaml          baseline: i2c and uart
        │
        └── packages/presence.yaml       LD2410C
            packages/illuminance.yaml    BH1750
            packages/climate.yaml        BME280
            packages/status_led.yaml     WS2812
            packages/buzzer.yaml         piezo
            packages/button.yaml         push button
            packages/diagnostics.yaml    the node's own health
```

`core` and `buses` are the **baseline** — every node includes them. Everything
below is a menu.

### `firmware/boards/` — where hardware lives

A board file is a **pin table**. It contains:

- the ESPHome `esp32:` block (board, variant, `framework: esp-idf`, `min_version`),
- one substitution per pin the board actually carries.

Nothing else. No buses, no sensors, no entities, no automations. Reviewing a
board file is therefore a single question — *is every pin number right?* — which
is the only question a reviewer of a board file can usefully answer.

> **Tripwire.** One non-pin entry has already earned its way in
> (`logger_hardware_uart`, below). A second and third would mean board files have
> become "board configuration" rather than a pin table, and the review question
> above stops being answerable. If that happens, say so in an ADR rather than
> letting the framing quietly become false.

**A GPIO number appears in exactly one place in this repository: a board file.**
That single rule is the entire hardware abstraction layer.

A board defines pins for the hardware it carries, and no more. A board file
claiming radar pins on a board with no radar footprint would be stating
something false. If a node includes a package whose pins its board does not
define, validation fails and names the missing substitution — which is the
outcome we want ([principle 5](principles.md)).

### `firmware/packages/` — where behaviour lives

One file per functional concern. A package:

- references pins only through substitutions (`${led_status_pin}`),
- references buses only through reserved IDs (`i2c_id: i2c_bus`),
- declares its own entities, filters and automations,
- exposes its tunable values as substitutions with sensible defaults.

A package must work unchanged on both the C3 dev board and the C6 PCB. If it
cannot, the difference belongs in the board file or in an ADR.

Packages are flat — no subdirectories. Nine files are navigable, and these
paths become public API the moment someone consumes this repo remotely
(see [Compatibility](#compatibility-and-the-public-api)).

#### How big is a package?

**A package is a thing a node can meaningfully not have.** That is the whole
sizing rule, and it derives package boundaries from hardware rather than taste.

- `illuminance` is a package: a node might have no light sensor.
- `temperature` is **not** a package: it comes off the same chip as humidity and
  pressure, so no node can have one without the others. They are one package,
  `climate`.
- `core` and `buses` are the two exceptions. Nothing works without them, so they
  are the baseline rather than menu items — named as such, so the exception
  cannot quietly grow to three.

This rule answers the questions people actually argue about. Splitting
`climate` into three files would create options no node can exercise. Merging
`buzzer` into `status_led` would force a silent node to carry a speaker.

#### Naming the responsibility

**You must be able to state a package's responsibility in one sentence with no
"and".** If the sentence needs "and", it is two packages.

This is the rule that keeps `core.yaml` honest. Its responsibility is
*everything a node needs to be reachable on the network and updatable* — Wi-Fi,
API, OTA, logger, fallback AP. That is one sentence, no conjunction, and it
gives a sharp admission test:

> Would a node without this still be reachable and updatable?

If yes, it does not belong in `core`. A temperature offset, a buzzer default, a
status colour — all fail the test, which is exactly how a kitchen sink is
prevented. `diagnostics` gets the same treatment: *entities that report the
node's own health rather than the room's state.* Uptime, Wi-Fi signal and
version all pass; a filtered temperature does not.

#### What never belongs in a package

- **GPIO numbers.** They live in board files, always.
- **A room name, a static IP, or anything true of one installation.** Node file.
- **Decisions that could be a Home Assistant automation.** See
  [Where logic belongs](#where-logic-belongs) and
  [principle 7](principles.md).
- **`framework:` or chip-conditional configuration.** If a package needs to know
  which board it is on, the pin contract is wrong.
- **A second responsibility**, however small and however related.

### `firmware/nodes/` — where instances live

A node file is thin, and staying thin is the point. It sets its name, overrides
any package defaults it needs, and lists packages. Roughly thirty lines. Reading one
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
| `i2c_sda_pin`, `i2c_scl_pin` | I²C bus |
| `radar_tx_pin` | **ESP transmit** → radar RX |
| `radar_rx_pin` | **ESP receive** ← radar TX |
| `radar_out_pin` | LD2410C digital presence output |
| `led_status_pin` | WS2812 data |
| `buzzer_pin` | piezo drive |
| `button_pin` | push button |
| `logger_hardware_uart` | where log output goes — `USB_SERIAL_JTAG` on a board with native USB, `UART0` behind a bridge chip |

`board:` and `variant:` are written literally in the board file's `esp32:`
block, not passed as substitutions. They are consumed only by the file that
declares them, so indirection would buy nothing.

`logger_hardware_uart` is the one non-pin entry, and it earns its place: whether
log output reaches USB depends on how the board wires it. Get it wrong and
`esphome logs` is silent on a node that is working perfectly.

TX and RX are named **from the ESP's point of view**, always. This is the most
common wiring mistake in the entire project and the naming exists to prevent
it. The board file's comments should state the physical header pin too.

A board defines the pins for the hardware it carries — not the whole table. A
node that includes a package whose pins are undefined fails `esphome config`
with the missing substitution named, which is a better outcome than a board file
that describes hardware it does not have.

### Substitutions a node must define

| Substitution | Meaning |
| --- | --- |
| `node_name` | hostname, kebab-case, e.g. `sentinel-living-room` |
| `node_friendly_name` | Home Assistant device name, e.g. `Sentinel Living Room` |

A `room` substitution was specified here before the firmware existed and turned
out to be dead: `node_friendly_name` already carries the room, and entity names
are forbidden from repeating it
([home-assistant.md](home-assistant.md#the-naming-contract)). Nothing could ever
have consumed it. Removed.

### Reserved IDs

| ID | Declared by | Used by |
| --- | --- | --- |
| `i2c_bus` | `buses` | `illuminance`, `climate` |
| `uart_radar` | `buses` | `presence` |
| `buzzer_beep` | `buzzer` | `button` |

Do not invent an ID that a second package needs to know about without adding
it to this table.

`buzzer_beep` is a `script`, not a component. That is deliberate: it checks the
*Buzzer Enabled* switch before playing, so a caller cannot accidentally bypass
the user's decision to silence the room. Exporting the `rtttl` player or the
LEDC output instead would have made every caller responsible for remembering the
check.

Two IDs specified before implementation turned out not to be needed across
package boundaries: `buzzer_out` (the LEDC output, now internal to `buzzer`) and
`led_status` (used only inside `status_led`, because the connection indication
is driven by that package's own status sensor rather than by `core`). Both
remain package-local, which is the outcome the rule was trying to encourage.

## Why buses are a package, not part of a board file

Both `illuminance` and `climate` need I²C, so the bus needs exactly one owner —
two packages declaring their own `i2c:` block would make correctness depend on
ESPHome's list-merge behaviour.

The first design gave that ownership to the board file, since the pins were
already there. That was wrong, for a reason worth remembering: **board files are
per-board, so a bus declared there is duplicated once per board.** Four board
files means four copies of an identical `i2c:` block, and the frequency will
eventually be changed in one of them.

`firmware/packages/buses.yaml` declares both buses once, built from the board's pin
substitutions. Board files shrink to pure pin tables, and bus configuration
cannot drift because there is only one copy. The cost is one more baseline
package in every node file.

See [ADR 0007](adr/0007-buses-move-out-of-board-files.md), which supersedes this
part of [ADR 0003](adr/0003-board-abstraction-via-substitutions.md).

## Board abstraction strategy

Two boards, one firmware:

| | ESP32-C3 SuperMini | ESP32-C6-WROOM (PCB) |
| --- | --- | --- |
| Role | development | production |
| Framework | ESP-IDF | ESP-IDF |
| Pin source | `firmware/boards/esp32c3_supermini.yaml` | `firmware/boards/esp32c6_sentinel_rev_a.yaml` |

Both use ESP-IDF. That is not a coincidence — it is the decision that makes
board independence cheap. Driver choices in ESPHome sometimes differ by
framework (notably addressable LEDs), and standardising on one framework
removes an entire class of divergence. The C6 requires ESP-IDF regardless.
See [ADR 0002](adr/0002-esp-idf-framework-only.md).

Adding a board means adding one file to `firmware/boards/` and one row to
[parts-and-pins.md](parts-and-pins.md). It must never require editing a package. If it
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

1. **Consumer entity IDs.** Renaming one silently breaks a user's automations.
   This is the interface that matters most. Diagnostic entities are explicitly
   *not* covered — see [releasing.md](releasing.md).
2. **The pin and ID contract**, plus package file paths. Downstream users
   consume `firmware/packages/` over git.
3. **Pinout compatibility** with a released PCB revision.

## Repository shape

Three top-level directories, and the same three in ten years:

| | |
| --- | --- |
| `firmware/` | everything ESPHome builds — `boards/`, `packages/`, `nodes/` |
| `hardware/` | everything physical, one directory per PCB revision |
| `docs/` | this, plus the decision records |

Firmware is nested rather than spread across three top-level directories,
because the repository is not only firmware. `hardware/` will grow to hold
schematics, fab outputs, BOMs, enclosure models and production notes, and a
layout that gives firmware three slots and hardware one would misrepresent the
project within a year.

This costs one path segment on package includes, which are public API. That is
why it was done before the first release: the change is free today and a
breaking change after.

## What was deliberately left out

| Rejected | Why |
| --- | --- |
| Custom / external C++ components | Break on ESPHome's monthly releases, demand C++ knowledge from contributors, and every planned part is natively supported. [ADR 0001](adr/0001-yaml-only-no-external-components.md) |
| A `profiles/` or `roles/` layer bundling package sets | Saves ten duplicated lines, costs a reader an extra file hop to learn what a node contains. Downstream users can write their own. [ADR 0006](adr/0006-no-role-profiles-layer.md) |
| Subdirectories under `firmware/packages/` | Longer include paths, and those paths are public API. Nine flat files need no taxonomy; revisit past ~15. |
| A build system / Makefile / task runner wrapping ESPHome | `esphome run <file>` is already the interface. A wrapper is a second thing to learn and a second thing to break. |
| Templating YAML with Jinja, Ansible or a script | Substitutions cover every real need here. Generated YAML is unreadable in diffs and undebuggable in ESPHome's error messages. |
| MQTT alongside the native API | The native API is faster, encrypted and gives HA proper device discovery. Adding MQTT doubles the entity surface for a use case nobody has stated. |
| A shared "sensor base" abstraction | Three sensors with nothing meaningfully in common. Abstraction here would be pure ceremony. |
