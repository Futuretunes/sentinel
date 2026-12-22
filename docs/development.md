# Development

## Setup

Requires Python 3.11 or newer.

```bash
python3 -m venv .venv && source .venv/bin/activate && pip install esphome
```

A virtualenv is worth the extra step: ESPHome pins its own toolchain versions,
and a system-wide install will eventually collide with something else.

Copy the secrets template and fill it in:

```bash
cp firmware/nodes/secrets.yaml.example firmware/nodes/secrets.yaml
```

`secrets.yaml` is gitignored. It lives beside the node files because ESPHome
resolves `!secret` relative to the file using the tag and to the directory of
the config being run — never the repository root.

Generate the API encryption key with `openssl rand -base64 32`, or let ESPHome's
dashboard generate one.

## The loop

Validate first — it takes about a second and catches most mistakes:

```bash
esphome config firmware/nodes/sentinel-dev.yaml
```

This resolves every package and substitution and prints the fully merged
configuration. When you are unsure what a substitution actually expanded to,
this is the answer, and it is faster than reasoning about it.

Then flash. First time over USB:

```bash
esphome run firmware/nodes/sentinel-dev.yaml
```

After that, OTA works over the network and is much faster. `esphome run`
picks OTA automatically once the node is reachable.

Logs, without reflashing:

```bash
esphome logs firmware/nodes/sentinel-dev.yaml
```

## Working without the hardware

`esphome config` needs no hardware and no toolchain. `esphome compile` needs
the toolchain but no device, and catches the errors validation cannot —
missing pins, unsupported combinations, C++ from lambdas.

Documentation, conventions and package structure can all be reviewed with
neither. Do not let absent hardware block a docs PR.

## Working on the C6 without a PCB

An ESP32-C6 devkit plus a board file that maps the same pin contract to the
devkit's header is enough to exercise the C6 code path before the PCB exists.
That board file belongs in `firmware/boards/` like any other — a temporary bring-up
board is still a board.

## Adding a sensor

1. Read [ARCHITECTURE.md](ARCHITECTURE.md) if you have not. Check the sensor is
   genuinely a separate package — the test is whether a node could have the rest
   of Sentinel without it.
2. Add the pin(s) to the contract table in [firmware/README.md](../firmware/README.md#pin-and-id-contract),
   and to the board files whose hardware carries them.
3. Create `firmware/packages/<concern>.yaml`. Reference pins only via
   substitutions, buses only via `i2c_bus` / `uart_radar`.
4. Decide the tier for each entity — consumer, diagnostic or internal — and set
   `device_class` / `state_class` ([home-assistant.md](home-assistant.md)).
5. Add it to the example node, or explain why it is opt-in.
6. Add its traps to [parts-and-pins.md](parts-and-pins.md).
7. Validate every node file. Compile once per board.

Step 4 is the one people skip. Every entity that lands in the consumer tier is a
promise you have to keep across major versions
([releasing.md](releasing.md)) — default to diagnostic or internal, and promote
only what someone will actually automate against.

## Debugging

- **A substitution came out wrong** — `esphome config` and read the merged
  output. Remember that substitutions in the node file win over the ones in a
  package.
- **An I²C device is missing** — ESPHome logs an I²C scan at boot. If the
  address is absent, it is wiring or power, not configuration.
- **The radar reports nothing** — check TX/RX are crossed
  ([parts-and-pins.md](parts-and-pins.md#the-txrx-convention)), then the baud
  rate.
- **The node will not boot after a change** — you probably used a strapping
  pin. Check the trap list for your board.
- **OTA stopped working** — flash over USB once; that always works, and it is
  faster than diagnosing why OTA did not.

## Editor

Any editor. Two settings help:

- Two-space indent for YAML, no tab insertion.
- ESPHome ships a JSON schema; several editors can use it for completion. Handy,
  not required, and it does not understand our substitutions.
