# Hardware

Parts, the ESPHome component that owns each one, and the board-specific traps.

Pin numbers themselves live in `firmware/boards/*.yaml` — that is the only place they
appear. This document explains the *choices*; the board file is the source of
truth for the *values*.

## Parts

| Part | Bus | ESPHome component | Address / rate |
| --- | --- | --- | --- |
| HLK-LD2410C | UART | `ld2410` | 256000 baud default |
| BH1750 | I²C | `bh1750` | `0x23` (or `0x5C` if ADDR pulled high) |
| BME280 | I²C | `bme280_i2c` | `0x76` or `0x77` |
| WS2812 | RMT | `esp32_rmt_led_strip` | single LED |
| Passive piezo | LEDC | `output` + `rtttl` | needs a driven waveform |
| Push button | GPIO | `binary_sensor` (gpio) | internal pull-up |

Notes that will save you an afternoon:

- **`bme280_i2c`, not `bme280`.** ESPHome split the component into
  `bme280_i2c` and `bme280_spi`. Older examples on the internet use the old
  name and will not validate.
- **WS2812 uses `esp32_rmt_led_strip`, not `neopixelbus`.** The RMT driver is
  the one that works under ESP-IDF, which is the only framework Sentinel uses
  ([ADR 0002](adr/0002-esp-idf-framework-only.md)). Both the C3 and the C6 have
  RMT peripherals.
- **A passive piezo needs an oscillating drive signal**, not a level. That is
  why it is an LEDC output rather than a plain GPIO switch, and why `rtttl`
  works on top of it. An *active* buzzer would be a plain switch — do not
  substitute one without changing the package.
- **BME280 self-heating is real.** Expect the temperature to read high if the
  sensor sits near the regulator or the ESP32. Measure the offset on your board
  and record it in the package with a comment stating how you measured it.
  Prefer fixing it in the PCB layout over calibrating it away.
- **LD2410C exposes both UART and a digital `OUT` pin.** UART gives you
  distance and energy values; `OUT` gives you a fast presence edge with no
  parsing. Wiring both means occupancy can respond on the edge while the
  detailed values arrive over UART.

## The TX/RX convention

`radar_tx_pin` and `radar_rx_pin` are named **from the ESP's point of view**:

```
ESP  radar_tx_pin  ──────>  LD2410C RX
ESP  radar_rx_pin  <──────  LD2410C TX
```

They cross. This is the most commonly miswired connection in the project, so
board files must state the physical header position in a comment next to each
pin, not just the GPIO number.

## Boards

### ESP32-C3 SuperMini — development

Cheap, tiny, USB-C, and entirely disposable — which is exactly what a
development board should be.

Traps:

- **Strapping pins: GPIO2, GPIO8, GPIO9.** GPIO9 is the boot pin; pulling it
  low at reset enters download mode. Avoid all three for anything with a pull
  resistor or an active-at-boot device.
- **GPIO18 and GPIO19 are USB.** Using them costs you the USB serial console,
  which is how you flash and debug. Leave them alone.
- Many variants wire an onboard LED to GPIO8, which is also a strapping pin.
- Antenna performance on clones varies considerably. If Wi-Fi is marginal at
  the intended mounting position on a SuperMini, do not conclude the design is
  wrong — retest on the PCB.

### ESP32-C6-WROOM — production

The production target, on Sentinel's own PCB. Chosen for a module with a proper
RF design and long-term availability rather than for its radio features;
Home Assistant talks 2.4 GHz Wi-Fi, and Thread/Zigbee are not used.

Traps:

- **Strapping pins: GPIO8, GPIO9, GPIO15.**
- **GPIO12 and GPIO13 are USB.**
- Requires ESP-IDF. There is no Arduino path, which is one reason Sentinel
  standardised on ESP-IDF everywhere.

### Adding a board

1. Add `boards/<chip>_<name>.yaml` defining every substitution in the pin
   contract ([firmware/README.md](../firmware/README.md#pin-and-id-contract))
   for the hardware it carries. Buses live in `packages/buses.yaml`.
2. Add a row to the table above with its traps.
3. Add it to the compatibility matrix in [releasing.md](releasing.md).

If adding a board requires editing a file in `firmware/packages/`, stop. The pin
contract is incomplete — extend the contract instead, and update every board.

## Pin selection rules

When assigning pins on a new board:

1. Never use a strapping pin for a device that drives or pulls it at boot.
2. Never use the USB pins.
3. Put the button on a pin with a usable internal pull-up, and prefer one that
   is safe to short to ground at any time — including during a flash.
4. Keep the I²C pair physically adjacent on the header; it makes miswiring
   visible.
5. Keep the radar UART away from the switching regulator on the PCB.

## PCB revisions

Board revisions are lettered (`rev-a`, `rev-b`) and are **not** tied to
firmware version numbers. Each revision gets its own board file, kept forever —
a node in a wall running rev-a must still be flashable years after rev-b ships.

Layout, schematic and revision history live in [`../hardware/`](../hardware/).
