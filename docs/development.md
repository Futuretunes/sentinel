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
cp secrets.yaml.example secrets.yaml
```

`secrets.yaml` is gitignored. Generate the API encryption key with
`openssl rand -base64 32`, or let ESPHome's dashboard generate one.

## The loop

Validate first — it takes about a second and catches most mistakes:

```bash
esphome config nodes/sentinel-dev.yaml
```

This resolves every package and substitution and prints the fully merged
configuration. When you are unsure what a substitution actually expanded to,
this is the answer, and it is faster than reasoning about it.

Then flash. First time over USB:

```bash
esphome run nodes/sentinel-dev.yaml
```

After that, OTA works over the network and is much faster. `esphome run`
picks OTA automatically once the node is reachable.

Logs, without reflashing:

```bash
esphome logs nodes/sentinel-dev.yaml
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
That board file belongs in `boards/` like any other — a temporary bring-up
board is still a board.

## Adding a sensor

1. Read [architecture.md](architecture.md) if you have not.
2. Add the pin(s) to the contract table and to **every** board file.
3. Create `packages/<concern>.yaml`. Reference pins only via substitutions.
4. Add its entities to the tables in [home-assistant.md](home-assistant.md),
   with a device class and a state class.
5. Add it to the example node, or explain why it is opt-in.
6. Add its traps to [hardware.md](hardware.md).
7. Validate every node file. Compile once per board.

Step 2 is the one people skip. A pin that exists on one board and not another
is how board independence quietly dies.

## Debugging

- **A substitution came out wrong** — `esphome config` and read the merged
  output. Remember that substitutions in the node file win over the ones in a
  package.
- **An I²C device is missing** — ESPHome logs an I²C scan at boot. If the
  address is absent, it is wiring or power, not configuration.
- **The radar reports nothing** — check TX/RX are crossed
  ([hardware.md](hardware.md#the-txrx-convention)), then the baud rate.
- **The node will not boot after a change** — you probably used a strapping
  pin. Check the trap list for your board.
- **OTA stopped working** — flash over USB once; that always works, and it is
  faster than diagnosing why OTA did not.

## Editor

Any editor. Two settings help:

- Two-space indent for YAML, no tab insertion.
- ESPHome ships a JSON schema; several editors can use it for completion. Handy,
  not required, and it does not understand our substitutions.
