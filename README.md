# Sentinel

A reusable **room node** for Home Assistant, built on ESPHome.

One small device per room that reports presence, light level and climate, and
gives local feedback through a status LED and a buzzer. Designed to be flashed
once and then left in a wall for years.

> **Status: v0.1 in progress.** A complete node builds for the ESP32-C3
> SuperMini with every baseline peripheral: presence, illuminance, climate,
> status LED, buzzer and button. Validated and compiled; not yet verified on
> hardware. See [docs/roadmap.md](docs/roadmap.md) for the exact definition of
> done and what ships after it.

---

## What Sentinel is

- An **ESPHome-first** project. Configuration is YAML; there is no custom C++.
- **Home Assistant native.** Entities, device classes and tuning controls are
  designed for HA, not for a generic MQTT consumer.
- **Board independent.** GPIO numbers live in exactly one place. Moving from a
  dev board to a custom PCB is a one-line change in a node file.
- **Boring on purpose.** If something does not need abstraction, it is not
  abstracted.

## What Sentinel is not

- Not a generic IoT framework.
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
[docs/architecture.md](docs/architecture.md).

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
production notes as the PCB progresses.

Start with [docs/principles.md](docs/principles.md) — three minutes — then
[docs/architecture.md](docs/architecture.md) for the why.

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

Ten documents, deliberately. A new one has to justify why no existing document
could hold the content.

| Document | Read it when |
| --- | --- |
| [principles.md](docs/principles.md) | **Start here.** Three minutes, and it decides most arguments |
| [roadmap.md](docs/roadmap.md) | Asking what v0.1 actually includes, or what ships next |
| [architecture.md](docs/architecture.md) | You want to understand how the pieces fit |
| [parts-and-pins.md](docs/parts-and-pins.md) | Wiring a board, adding a sensor, checking a pin |
| [conventions.md](docs/conventions.md) | Writing or reviewing a change |
| [home-assistant.md](docs/home-assistant.md) | Adding an entity, or automating against one |
| [development.md](docs/development.md) | Setting up a working environment |
| [testing.md](docs/testing.md) | Verifying a change before you push it |
| [releasing.md](docs/releasing.md) | Cutting a version, or deciding what breaks |
| [adr/](docs/adr/) | Asking "why on earth was it done this way?" |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Opening a pull request |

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
