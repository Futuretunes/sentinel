# packages/

One file per functional concern. This is where all behaviour lives.

Planned set — flat, no subdirectories:

| File | Concern |
| --- | --- |
| `core.yaml` | Wi-Fi, native API, OTA, logger, captive-portal fallback |
| `presence.yaml` | LD2410C radar → a single `Occupancy` entity |
| `illuminance.yaml` | BH1750 |
| `climate.yaml` | BME280 — temperature, humidity, pressure |
| `status_led.yaml` | WS2812 and what its colours mean |
| `buzzer.yaml` | LEDC output + RTTTL |
| `button.yaml` | short / long / double press |
| `diagnostics.yaml` | uptime, Wi-Fi signal, versions |

## Rules

1. **No GPIO numbers.** Pins come from substitutions (`${led_status_pin}`),
   buses from reserved IDs (`i2c_id: i2c_bus`).
2. **Must work unchanged on every board.** If it cannot, the difference belongs
   in a board file or in an ADR.
3. **Tunables are substitutions with defaults**, so a node can override them
   without an `!extend`. Anything a human might want to adjust at runtime should
   be a Home Assistant control instead — see
   [docs/home-assistant.md](../docs/home-assistant.md#controls).
4. **Cross-package IDs must be registered** in the reserved-ID table in
   [docs/architecture.md](../docs/architecture.md#the-pin-and-id-contract).
   IDs used only within one package need no registration.
5. **One concern per file.** If a file needs "and" to describe it, split it.
   (`diagnostics.yaml` is a knowing exception; three files would be worse.)

## These paths are public API

Downstream users consume this directory as a remote ESPHome package. Moving or
renaming a file is a breaking change under
[docs/releasing.md](../docs/releasing.md). Choose names once, carefully.

## Adding a package

See [docs/development.md](../docs/development.md#adding-a-sensor). The step
people skip is adding new pins to *every* board file — that is how board
independence quietly dies.
