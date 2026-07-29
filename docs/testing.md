# Testing

## What can honestly be tested

An ESPHome project has no application code to unit test. The YAML is a
declaration; the behaviour lives in ESPHome's own components, which have their
own test suite. Pretending otherwise produces a test suite that passes while
the device does not work.

So Sentinel has three tiers, in decreasing speed and increasing confidence.
Each catches a distinct class of failure.

## Tier 1 — Validation (every change, in CI)

```bash
esphome config firmware/nodes/sentinel-dev.yaml
```

Resolves packages, applies substitutions, and validates every component's
schema. Roughly a second per node, no hardware, no toolchain.

Catches: typos, missing substitutions, broken include paths, invalid pins for a
chip, schema mistakes, renamed components. In practice this is most of the
mistakes anyone actually makes.

Run against **every** file in `firmware/nodes/`. That is the point of committing example
nodes — they are the test fixtures.

## Tier 2 — Compilation (every change, in CI, one node per board)

```bash
esphome compile firmware/nodes/sentinel-dev.yaml
```

Minutes, not seconds. Needs the toolchain, not the hardware.

Catches what validation cannot: incompatible component combinations, lambdas
that do not compile, exhausted peripherals (RMT channels, UARTs), and flash or
RAM overruns.

One node per board is enough. Compiling every node multiplies CI time to
re-verify the same code paths.

## Tier 3 — Hardware smoke test (before every release, by a human)

There is no automated substitute for this and building one — a hardware-in-the-
loop rig for a room node — would cost more than the project. So it is a written
checklist, run deliberately.

Flash a real node on real hardware and confirm:

- [ ] Boots and connects to Wi-Fi within 30 s
- [ ] Appears in Home Assistant with the expected device name
- [ ] Every expected entity exists, and no unexpected ones do
- [ ] Temperature, humidity, pressure and illuminance are plausible — compare
      against another thermometer, and cover the light sensor
- [ ] Occupancy goes true on entering and false after the configured timeout
- [ ] Status LED reflects state; confirm the API-disconnect behaviour by
      stopping Home Assistant, not by reading the code
- [ ] Button click is reported to Home Assistant and triggers a local beep.
      Long-press and double-click are not implemented in v0.1 — see
      [docs/roadmap.md](roadmap.md#v02--operational-hardening) — do not fail
      the checklist over their absence
- [ ] Buzzer sounds, and the buzzer-enabled switch actually silences it
- [ ] Tuning controls persist across a power cycle
- [ ] OTA update succeeds from the previous release
- [ ] Runs 24 hours without a reboot — check the uptime sensor

The OTA and 24-hour items are the ones that matter most for a device that is
supposed to run for years, and the ones most often skipped.

Record which board you tested on in the PR or release notes. "Tested" without a
board name is not information.

## Linting

`yamllint` covers indentation, trailing whitespace and line endings:

```bash
yamllint .
```

The config in `.yamllint` disables two checks deliberately: `line-length`,
because lambdas and long ESPHome values should not be wrapped to satisfy a
linter, and `truthy`, because ESPHome idiomatically uses `on`/`off`.

## Continuous integration

`.github/workflows/validate.yml` runs Tier 1 on every node and Tier 2 on one
node per board. It builds `secrets.yaml` from `secrets.yaml.example` with a
freshly generated API encryption key, so no key visible in CI logs or in the
repository can end up on a real device.

Note that `secrets.yaml.example` must stay *valid*, not merely descriptive —
ESPHome rejects a malformed `api_encryption_key` at validation time, which would
fail every CI run. The first draft of that file shipped an invalid placeholder;
[principle 5](principles.md) is in the list because of mistakes like it.

Tier 3 is not in CI and never will be. It is a release gate, listed in
[releasing.md](releasing.md).

## Rejected

| Rejected | Why |
| --- | --- |
| A pytest harness around the YAML | Would test our own fixtures, not the firmware. `esphome config` already validates the thing that matters. |
| Hardware-in-the-loop rig | Real value, wildly disproportionate cost for a room node. Revisit if Sentinel ever ships as a product. |
| Mocking sensors to test automations | The automations that matter live in Home Assistant, which has its own testing story. |
| Compiling every node in CI | Same code paths, several times the CI minutes. |
| Coverage metrics | Meaningless for declarative configuration. |
