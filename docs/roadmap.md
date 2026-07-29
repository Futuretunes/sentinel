# Product roadmap and definition of done

[architecture.md](architecture.md) explains how Sentinel is built.
[principles.md](principles.md) explains why. This document answers a different
question: **what ships, in what order, and how do we know a given milestone is
actually finished** rather than merely started.

It is one file across every milestone rather than one file per version. A
`v0.1.md`, `v0.2.md`, `v0.3.md` set would violate the same rule that keeps
`docs/` from becoming a dumping ground
([CONTRIBUTING.md](../CONTRIBUTING.md#three-directories-that-must-not-become-dumping-grounds)),
and it would scatter the one thing a reader actually wants — how the product's
scope has moved — across N files instead of one table.

## v0.1 — Baseline node

**Theme: one room, fully sensed, nothing invented yet.**

The reference build implemented in
[the baseline firmware commit](../CHANGELOG.md): every peripheral on the
hardware roadmap, wired to one board, reporting to Home Assistant, with no
custom C++ and no capability the hardware cannot back up.

### Required hardware

| | |
| --- | --- |
| Board | ESP32-C3 SuperMini |
| Presence | HLK-LD2410C |
| Illuminance | BH1750 |
| Climate | BME280 |
| Status | WS2812, single LED |
| Audio | passive piezo buzzer |
| Input | push button |

All six peripherals. A node missing one of them is not a v0.1 node — see
[Mandatory vs. optional](#mandatory-vs-optional), below.

### What v0.1 includes

Every package in `firmware/packages/`: `core`, `buses`, `presence`,
`illuminance`, `climate`, `status_led`, `buzzer`, `button`, `diagnostics`. Wi-Fi
with a fallback AP, the native API, OTA updates, and a status LED that shows
connection state even when Home Assistant is unreachable.

### Mandatory vs. optional

**Nothing in v0.1 is optional.** Every package above is mandatory, on every
node that calls itself a v0.1 Sentinel. This is a deliberate choice, not an
oversight: "baseline" means fully populated, and a half-populated node is a
different product that has not been designed yet.

The architecture already supports a node omitting any package
([architecture.md](architecture.md#how-big-is-a-package) — "a package is a
thing a node can meaningfully not have"). That capability is real and will
matter once Sentinel has more than one hardware configuration to choose
between. It is **not exercised by v0.1**, because v0.1 has exactly one
configuration: the reference build above. A presence-only or sensor-only
variant is a future product decision, not a v0.1 feature — see
[v0.2](#v02--operational-hardening).

### Explicitly out of scope for v0.1

- ESP32-C6 and the custom PCB. Firmware targets the C3 dev board only; see
  [v0.3](#v03--second-board-family) and [v0.5](#v05--production-hardware).
- An enclosure of any kind.
- LD2410C gate-energy sensors beyond the three diagnostic distances already
  exposed. Publishing all of them is ~18 entities of noise — rejected in
  [home-assistant.md](home-assistant.md#keep-the-entity-surface-small).
- Button gestures beyond a single short click. `firmware/packages/button.yaml`
  reports one click, 20ms–1s, and beeps. Long-press and double-click are
  real candidates, deferred to [v0.2](#v02--operational-hardening).
- Status LED states beyond two: red while the API is disconnected, off once
  connected, blue for three seconds on Identify. No boot-in-progress color, no
  Wi-Fi-lost-but-API-up distinction.
- Fleet or profile tooling for managing many nodes at once — rejected for now
  in [ADR 0006](adr/0006-no-role-profiles-layer.md).
- MQTT, external components, custom C++ — all rejected in
  [ADR 0001](adr/0001-yaml-only-no-external-components.md) and
  [architecture.md](architecture.md), not specific to v0.1.
- A chosen license. Tracked separately in the [README](../README.md#license);
  it blocks v1.0, not the firmware DoD below.

### Expected Home Assistant entities

The **consumer** row is the versioned public API
([releasing.md](releasing.md)); the rest may change in a minor release.

| Tier | Entities |
| --- | --- |
| Consumer | Occupancy, Illuminance, Temperature, Humidity, Pressure, Status LED, Button |
| Config | Presence Timeout, Presence Max Moving Distance, Presence Max Still Distance, Buzzer Enabled |
| Diagnostic | Radar Moving Distance, Radar Still Distance, Radar Detection Distance, Uptime, Wi-Fi Signal, ESPHome Version, IP Address, Identify |
| Internal (not in HA) | API-connected status, used only to drive the LED |

A node exposing fewer than these, or more, is not v0.1-compliant — see the DoD
checklist below.

### What must be configurable

**From Home Assistant, at runtime, no reflash** — the config tier above:
presence timeout and distance gates, and whether the buzzer may sound. This is
[principle 1](principles.md): the node is inside a wall, so anything a person
might reasonably retune must not require a ladder.

**At build time, per node** — a substitution override, not a firmware change:
`node_name`, `node_friendly_name`, sensor I²C addresses, the BME280 temperature
offset, and the buzzer's gain. `firmware/nodes/sentinel-living-room.yaml` is the
worked example.

### What must remain fixed

Deliberately not exposed as a control, each for a stated reason:

| Fixed | Why |
| --- | --- |
| Sensor poll intervals (10s illuminance, 60s climate) | Tuned for recorder-database hygiene, not per-room preference — [home-assistant.md](home-assistant.md#publish-rates) |
| I²C bus frequency, UART baud rate | Physical bus parameters, not user preference |
| One `Occupancy` entity rather than raw radar state | Home Assistant should not need to reconstruct presence from primitives — [home-assistant.md](home-assistant.md) |
| The buzzer's tone (a single fixed beep) | A sound *pattern* language is a real feature, not yet designed — [v0.2](#v02--operational-hardening) |
| Status LED colour meanings (red = offline, blue = identify) | Firmware-owned local feedback must work without Home Assistant — [principle 7](principles.md) |

### Definition of done — v0.1

A Sentinel node either satisfies every line below, or it is not a v0.1 node.
There is no partial credit and no "mostly done."

- [x] Tier 1 (`esphome config`) and Tier 2 (`esphome compile`) pass for both
      committed node files — verified in CI against ESPHome 2026.7.3
- [ ] Tier 3 hardware smoke test
      ([testing.md](testing.md#tier-3--hardware-smoke-test-before-every-release-by-a-human))
      passed on a physically flashed ESP32-C3 SuperMini, with the board
      recorded
- [ ] BME280 self-heating offset measured against a reference thermometer and
      set in the node file — currently `0.0`, which is a placeholder, not a
      measurement
- [ ] Every entity in the table above is present in Home Assistant after
      adoption, and no entity outside it is
- [ ] Runs 24 hours continuously with no reboot
- [ ] An OTA update has been exercised at least once, old build to new
- [x] Zero lambdas, zero external components, zero custom C++
- [x] [ADR 0008](adr/0008-peripherals-own-their-own-configuration.md) resolved
      to Accepted or Rejected — resolved Accepted: the LD2410C's timeout number
      is 1-second granularity across ~18 hours, finer than any firmware filter
      would realistically offer

v0.1 is validated and compiled but **not yet done** — the four remaining
unchecked items all require a physically flashed board and a Home Assistant
instance to adopt it into. None of them can be closed from this repository;
they are the next work, not a new milestone, and they are exactly the reason
[testing.md](testing.md) calls Tier 3 a human checklist rather than a CI job.

## Roadmap

Each milestone is a theme, not a feature list. A candidate feature earns a slot
by serving that milestone's theme; anything else waits.

| | Theme | Ships |
| --- | --- | --- |
| **v0.1** | One room, fully sensed | The reference build above, hardware-verified |
| **v0.2** | Operational hardening | Living with a real node long enough to find what breaks |
| **v0.3** | Second board family | Same firmware, a genuinely different chip |
| **v0.5** | Production hardware | The custom PCB exists and has been assembled |
| **v1.0** | Ready to recommend | Confident enough to tell someone else to build one |

### v0.2 — Operational hardening

Not new hardware, not new sensors. This milestone exists to find out what a
finished-looking node still gets wrong once it has run in a real room for
weeks, not minutes — the gap [testing.md](testing.md) Tier 3 cannot close
because a 24-hour bench test is not the same as a season.

Candidates, sourced from what v0.1 deliberately deferred rather than invented
for this document:

- Button gestures: long-press and double-click, most plausibly for a local
  factory-reset/re-provision path.
- Retuning the default presence and publish-rate constants against how the
  reference node actually behaves in a lived-in room, not a bench guess.
- A richer status LED vocabulary if — and only if — living with the two-state
  version in v0.1 shows it is genuinely not enough information.

This milestone is done when a node has run unattended through at least one
full OTA cycle and one power outage, in an actual room, for a stated number of
weeks — not when a feature list is exhausted.

### v0.3 — Second board family

Bring up the ESP32-C6 on a devkit — no custom PCB yet, just a different chip
with different pins. This is where
[ADR 0002](adr/0002-esp-idf-framework-only.md) and
[ADR 0003](adr/0003-board-abstraction-via-substitutions.md) get tested against
something other than "the same board twice": if adding this board forces a
change to any file in `firmware/packages/`, that is a bug in the pin contract,
not a footnote.

Done when a C6 devkit runs the same package set as the C3, unmodified, and the
[hardware.md](../hardware/README.md) traps table has a C6 entry with real
strapping-pin and USB-pin findings rather than datasheet guesses.

### v0.5 — Production hardware

The custom PCB: schematic, fab outputs, BOM, `hardware/rev-a/` populated per
its own [README](../hardware/README.md), and at least one assembled unit. The
jump from v0.3 skips a v0.4 on purpose — this is a materially bigger step than
a firmware milestone, going from "code that could run on real hardware" to
"hardware that exists."

This is also the milestone that finally produces a real BME280 self-heating
measurement tied to a specific board layout, closing the placeholder in the
v0.1 DoD for good rather than per-node.

Done when a rev-a unit passes the same Tier 3 checklist v0.1 required of the
dev board, and the compatibility matrix in
[releasing.md](releasing.md#what-is-not-versioned-with-the-firmware) has its
first real row.

### v1.0 — Ready to recommend

Not a feature milestone at all. v1.0 is the point where recommending this
project to someone else — asking them to build one, wire it up, and trust it in
their home — is something to stand behind rather than caveat.

Requirements: a license chosen for both firmware and hardware, the rev-a PCB
proven across more than one assembled unit, a soak period measured in months
rather than weeks with no unexplained failure, and documentation complete
enough that a stranger with no prior context can go from BOM to a working node
without asking a question this repository should already have answered.

### Non-goals through v1.0

Boundaries, not just additions — a roadmap that only lists what is coming says
nothing about what is deliberately not:

- **No cloud or relay dependency, ever.** Home Assistant is the brain
  ([principle 7](principles.md)); Sentinel does not get a second one.
- **No fleet-management layer** until [ADR 0006](adr/0006-no-role-profiles-layer.md)'s
  revisit condition is actually met — evidence of real duplication pain, not
  node count alone.
- **No hardware beyond the stated roadmap** without an ADR. Sentinel is a room
  node, not a platform for arbitrary peripherals —
  [CONTRIBUTING.md](../CONTRIBUTING.md#what-will-be-pushed-back-on).
- **No app, and no custom UI.** Home Assistant's own UI is the interface, on
  every milestone through v1.0 and past it.
