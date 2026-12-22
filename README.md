# Sentinel

A reusable **room node** for Home Assistant, built on ESPHome.

One small device per room that reports presence, light level and climate, and
gives local feedback through a status LED and a buzzer. Designed to be flashed
once and then left in a wall for years.

> **Status (December 2026): v0.1 firmware builds, but has never run on
> hardware.** A redesign, *Sentinel Core*, is adopted on paper and has no code
> yet. Read [Picking this project up](#picking-this-project-up) before changing
> anything.

---

## Picking this project up

For a new maintainer, human or AI agent.

### Two architectures, one of them built

| | What exists in `firmware/` today | Where the project is heading |
| --- | --- | --- |
| Design | ESPHome YAML packages | Sentinel Core: modules, four managers, an event bus |
| Behaviour lives in | ESPHome components and a few automations | C++ in Sentinel Core |
| ESPHome's role | the whole firmware | hardware abstraction and Home Assistant gateway |
| Described in | [firmware/README.md](firmware/README.md) | [ARCHITECTURE.md](docs/ARCHITECTURE.md), [MANAGERS.md](docs/MANAGERS.md), [EVENT_BUS.md](docs/EVENT_BUS.md), [HARDWARE_ABSTRACTION.md](docs/HARDWARE_ABSTRACTION.md) |

[ARCHITECTURE.md](docs/ARCHITECTURE.md) is the source of truth. Where an older
document or ADR contradicts it, it wins. These have **not** been updated for the
redesign yet:

- [principles.md](docs/principles.md) (no C++, YAML only, decisions in Home
  Assistant), [CONTRIBUTING.md](CONTRIBUTING.md) and
  [conventions.md](docs/conventions.md)
- [ADR 0001](docs/adr/0001-yaml-only-no-external-components.md) (no custom C++)
  and [ADR 0005](docs/adr/0005-semver-keyed-to-entity-ids.md) (what is versioned)
- [testing.md](docs/testing.md) (assumes there is no code to unit test)
- [roadmap.md](docs/roadmap.md) (milestones and the v0.1 definition of done)

### What is done

- Board file, nine packages and two node files for the ESP32-C3 SuperMini
- CI: `yamllint`, `esphome config` for every node, `esphome compile` for the dev node
- Last compile recorded in the changelog: ESPHome 2026.7.3, 34.4% RAM, 55.5% flash
- Design documents for Sentinel Core

### What is not done

1. **Flash a real C3** and run the
   [hardware smoke test](docs/testing.md#tier-3--hardware-smoke-test-before-every-release-by-a-human).
   The pin table has never been verified. This is the cheapest next step.
2. Measure the BME280 temperature offset. The package default `0.0` is a
   placeholder, and the `-0.8` in the living room node has no hardware behind it.
3. 24-hour run, one OTA update, entity check in Home Assistant.
4. Write the ADRs listed under
   [Open Decisions](docs/ARCHITECTURE.md#open-decisions) before any Sentinel Core code.
5. **Choose the chip family before designing a PCB.** C6 is the intended
   production chip, but this is formally still open.
6. Choose a license. The repository is public and has none.

Open design questions are at the end of
[MANAGERS.md](docs/MANAGERS.md#open-questions),
[EVENT_BUS.md](docs/EVENT_BUS.md#open-questions) and
[HARDWARE_ABSTRACTION.md](docs/HARDWARE_ABSTRACTION.md#open-questions).

### What is not in this repository

- `firmware/nodes/secrets.yaml` is gitignored. Recreate it from the
  [example](firmware/nodes/secrets.yaml.example) with freshly generated keys.
- No PCB, schematic, BOM or enclosure files exist yet.
- CI installs the latest ESPHome, not a pinned version, so a build can start
  failing without any change here.

---

## What Sentinel is

- Built on **ESPHome**. Today it is YAML only; Sentinel Core will add C++.
- **Home Assistant native.** Entities, device classes and tuning controls are
  designed for HA, not for a generic MQTT consumer.
- **Board independent.** GPIO numbers live in exactly one place. Moving from a
  dev board to a custom PCB is a one-line change in a node file.
- **Boring on purpose.** If something does not need abstraction, it is not
  abstracted.

## What Sentinel is not

- Not a framework for arbitrary hardware projects.
- Not a platform for arbitrary hardware. It supports the parts listed in
  [docs/parts-and-pins.md](docs/parts-and-pins.md) and welcomes new *boards*, not new
  architectures.
- Not a Home Assistant replacement. Automation logic belongs in HA. The node
  reports state and handles only what must survive a network outage.

---

## Hardware

| Function | Part | Notes |
| --- | --- | --- |
| Presence | HLK-LD2410C | 24 GHz mmWave radar, UART |
| Illuminance | BH1750 | I²C |
| Climate | BME280 | I²C — temperature, humidity, pressure |
| Status | WS2812 | single addressable LED |
| Audio | passive piezo buzzer | driven by LEDC + RTTTL |
| Input | push button | reported to HA; beeps locally when offline |

Development board: **ESP32-C3 SuperMini**.
Production target: **custom PCB with ESP32-C6-WROOM**.

Firmware never depends on the development board — see
[firmware/README.md](firmware/README.md). Wiring and pin traps are in
[docs/parts-and-pins.md](docs/parts-and-pins.md).

---

## Repository layout

Three directories, and the same three in ten years:

```
firmware/    Everything ESPHome builds: boards/, packages/, nodes/
hardware/    Everything physical: one directory per PCB revision
docs/        Architecture, conventions and decision records
```

Sentinel is not only firmware, so firmware does not sprawl across the top level.
`hardware/` grows to hold schematics, fab outputs, BOMs, enclosure models and
production notes as the PCB progresses. It holds only a README today.

Start with [docs/principles.md](docs/principles.md) — three minutes — then
[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the why.

---

## Quick start

Requires Python 3.11+ and an ESP32-C3 SuperMini connected over USB.

```bash
pip install esphome
```

```bash
cp firmware/nodes/secrets.yaml.example firmware/nodes/secrets.yaml
```

Fill in your Wi-Fi credentials and API key, then flash the dev node:

```bash
esphome run firmware/nodes/sentinel-dev.yaml
```

Full setup, including the edit-validate-flash loop, is in
[docs/development.md](docs/development.md).

---

## Documentation

A new document has to justify why no existing one could hold the content.

| Document | Read it when |
| --- | --- |
| [principles.md](docs/principles.md) | **Start here.** Three minutes, and it decides most arguments |
| [roadmap.md](docs/roadmap.md) | Asking what v0.1 actually includes, or what ships next |
| [ARCHITECTURE.md](docs/ARCHITECTURE.md) | You want the target design (Sentinel Core) |
| [MANAGERS.md](docs/MANAGERS.md) | Working on behaviour |
| [EVENT_BUS.md](docs/EVENT_BUS.md) | Working on communication between components |
| [HARDWARE_ABSTRACTION.md](docs/HARDWARE_ABSTRACTION.md) | Working on modules, boards or chip choice |
| [firmware/README.md](firmware/README.md) | Working on the firmware that exists today |
| [hardware/README.md](hardware/README.md) | Working on the PCB or enclosure |
| [parts-and-pins.md](docs/parts-and-pins.md) | Wiring a board, adding a sensor, checking a pin |
| [conventions.md](docs/conventions.md) | Writing or reviewing a change |
| [home-assistant.md](docs/home-assistant.md) | Adding an entity, or automating against one |
| [development.md](docs/development.md) | Setting up a working environment |
| [testing.md](docs/testing.md) | Verifying a change before you push it |
| [releasing.md](docs/releasing.md) | Cutting a version, or deciding what breaks |
| [adr/](docs/adr/) | Asking "why on earth was it done this way?" |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Opening a pull request |
| [CHANGELOG.md](CHANGELOG.md) | Asking what changed, and why |

---

## Using Sentinel in your own Home Assistant setup

You do not need to fork this repository. Keep your own node file in your HA
configuration and consume Sentinel as a remote ESPHome package pinned to a
release tag. Pinning matters — `main` is allowed to break entity IDs between
releases, tags are not. See [docs/releasing.md](docs/releasing.md).

---

## Roadmap

| | Theme |
| --- | --- |
| **v0.1** — in progress | One room, fully sensed |
| v0.2 | Operational hardening |
| v0.3 | Second board family (ESP32-C6) |
| v0.5 | Production hardware (custom PCB) |
| v1.0 | Ready to recommend |

Full scope, definition of done, and what each milestone deliberately excludes:
[docs/roadmap.md](docs/roadmap.md).

## License

Not yet chosen. This must be settled before the first public release; the
firmware and the hardware design may warrant different licenses.
