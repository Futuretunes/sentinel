# firmware/

Everything ESPHome builds. Three layers, and the whole map fits here.

```
firmware/
  boards/     One file per board. Pin substitutions only — nothing else.
  packages/   One file per functional concern. No GPIO numbers, ever.
  nodes/      One file per device. Substitutions + a package list. ~30 lines.
```

Directories appear as their first file is added; there is no empty scaffolding.

| Layer | Answers | Local rule |
| --- | --- | --- |
| `boards/` | "where is this pin?" | A GPIO number appears nowhere else in the repository. |
| `packages/` | "what does this node do?" | Must work unchanged on every board. |
| `nodes/` | "which device is this?" | Filename equals `node_name`, which is the hostname. |

Planned packages:

| File | Concern |
| --- | --- |
| `core.yaml` | reachability and updatability — Wi-Fi, API, OTA, logger, fallback AP |
| `buses.yaml` | the I²C and UART buses, built from board pin substitutions |
| `presence.yaml` | LD2410C radar → one `Occupancy` entity |
| `illuminance.yaml` | BH1750 |
| `climate.yaml` | BME280 |
| `status_led.yaml` | WS2812, and what its colours mean |
| `buzzer.yaml` | LEDC output + RTTTL |
| `button.yaml` | short / long / double press |
| `diagnostics.yaml` | the node's own health |

**`nodes/` holds exactly two files** — `sentinel-dev.yaml` and one reference
room node. It is not a collection of contributors' houses; see
[CONTRIBUTING.md](../CONTRIBUTING.md). Your own rooms live in your own Home
Assistant configuration, with Sentinel consumed as a remote package.

The rules that govern all of this live in one place —
[docs/architecture.md](../docs/architecture.md) — and are deliberately not
restated here.
