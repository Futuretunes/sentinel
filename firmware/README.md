# firmware/

Everything ESPHome builds. Three layers, and the whole map fits here.

```
firmware/
  boards/     One file per board. Pin substitutions only — nothing else.
  packages/   One file per functional concern. No GPIO numbers, ever.
  nodes/      One file per device. Substitutions + a package list. ~30 lines.
```

This is the firmware that exists today: plain ESPHome YAML. The planned
[Sentinel Core](../docs/ARCHITECTURE.md) redesign is not implemented. It has not
yet run on hardware.

| Layer | Answers | Local rule |
| --- | --- | --- |
| `boards/` | "where is this pin?" | A GPIO number appears nowhere else in the repository. |
| `packages/` | "what does this node do?" | Must work unchanged on every board. |
| `nodes/` | "which device is this?" | Filename equals `node_name`, which is the hostname. |

## Build

From the repository root:

```bash
pip install esphome
```

```bash
cp firmware/nodes/secrets.yaml.example firmware/nodes/secrets.yaml
```

Replace every value in `secrets.yaml`; the example keys are public.

```bash
esphome config firmware/nodes/sentinel-dev.yaml
```

```bash
esphome run firmware/nodes/sentinel-dev.yaml
```

More in [docs/development.md](../docs/development.md).

## Packages

| File | Concern | Home Assistant entities |
| --- | --- | --- |
| `core.yaml` | Wi-Fi, fallback AP, API, OTA, logger | none |
| `buses.yaml` | I²C (100 kHz) and radar UART (256000 baud) | none |
| `presence.yaml` | LD2410C | Occupancy; Presence Timeout, Max Moving Distance, Max Still Distance; three radar distances |
| `illuminance.yaml` | BH1750 | Illuminance |
| `climate.yaml` | BME280 | Temperature, Humidity, Pressure |
| `status_led.yaml` | WS2812 | Status LED, Identify |
| `buzzer.yaml` | piezo | Buzzer Enabled |
| `button.yaml` | push button | Button |
| `diagnostics.yaml` | node health | Uptime, Wi-Fi Signal, ESPHome Version, IP Address |

Every node includes `core` and `buses`. The rest is a menu.

A package is something a node can meaningfully not have, with a responsibility
you can state in one sentence without "and". Packages contain no GPIO numbers,
room names or board-specific conditions.

## Behaviour on the device

- LED red while Home Assistant is not connected (including boot), off once it is.
- Identify lights the LED blue for three seconds.
- A button click (20 ms to 1 s) beeps, unless Buzzer Enabled is off.
- Illuminance is read every 10 s and published on a change over 10 lx, or every
  300 s. Climate is read every 60 s.

**Known issue (from reading the code):** pressing Identify while disconnected
leaves the LED off afterwards instead of returning to red.

## Pin and ID contract

Boards provide these names and packages consume them.

| Substitution | Meaning | C3 SuperMini |
| --- | --- | --- |
| `i2c_sda_pin` | I²C data | GPIO5 |
| `i2c_scl_pin` | I²C clock | GPIO6 |
| `radar_tx_pin` | ESP transmit, to radar RX | GPIO4 |
| `radar_rx_pin` | ESP receive, from radar TX | GPIO3 |
| `radar_out_pin` | radar digital output (no package uses it yet) | GPIO10 |
| `led_status_pin` | WS2812 data | GPIO7 |
| `buzzer_pin` | passive piezo | GPIO1 |
| `button_pin` | button to GND | GPIO0 |
| `logger_hardware_uart` | log output | `USB_SERIAL_JTAG` |

A board defines only the pins for hardware it carries. Including a package whose
pins are missing fails validation.

| Set by the node | Default |
| --- | --- |
| `node_name`, `node_friendly_name` | required |
| `bme280_address` | `0x76` |
| `bme280_temperature_offset` | `0.0` |
| `bh1750_address` | `0x23` |
| `buzzer_gain` | `50%` |
| `led_status_indication_brightness` | `30%` |

| ID used across packages | Declared by | Used by |
| --- | --- | --- |
| `i2c_bus` | `buses` | `illuminance`, `climate` |
| `uart_radar` | `buses` | `presence` |
| `buzzer_beep` (script; checks Buzzer Enabled) | `buzzer` | `button` |

## Compatibility

Three things are breaking changes once released: renaming a consumer entity,
changing this contract or a package path, and breaking the pinout of a released
PCB. See [docs/releasing.md](../docs/releasing.md).

## Nodes

**`nodes/` holds exactly two node files**, `sentinel-dev.yaml` and one reference
room node, plus the secrets files. See [CONTRIBUTING.md](../CONTRIBUTING.md).
Your own rooms belong in your own Home Assistant configuration, with Sentinel
consumed as a remote package pinned to a tag. No tag exists yet.
