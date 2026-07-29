# ADR-0002: ESP-IDF is the only framework

- **Status:** Accepted
- **Date:** 2026-07-30

## Context

ESPHome can build ESP32 targets against either the Arduino framework or
ESP-IDF. The choice is not cosmetic: some ESPHome platforms exist only under one
framework. Addressable LEDs are the clearest case — `esp32_rmt_led_strip` is the
ESP-IDF path, while much community material assumes `neopixelbus`.

Sentinel targets two chips: the ESP32-C3 (development), which supports both
frameworks, and the ESP32-C6 (production), which requires ESP-IDF.

## Decision

All Sentinel boards build against ESP-IDF. Board files declare it explicitly
rather than relying on ESPHome's default, which has changed before and may
change again.

## Consequences

Easy:

- One code path. A package that works on the C3 works on the C6, which is what
  makes the board-independence claim in [ADR 0003](0003-board-abstraction-via-substitutions.md)
  actually true rather than aspirational.
- No framework-conditional configuration anywhere. This is the decision that
  keeps `packages/` free of `if board == ...` reasoning, which ESPHome could not
  express cleanly anyway.
- Lower memory overhead and better long-running stability than Arduino.

Hard:

- Arduino-only external components are unavailable. Free, given
  [ADR 0001](0001-yaml-only-no-external-components.md) forbids them regardless.
- Much community ESPHome material assumes Arduino. Copy-pasted snippets may not
  validate, and the reason will not be obvious. [parts-and-pins.md](../parts-and-pins.md)
  calls out the specific traps.
- ESP-IDF builds are somewhat slower and use more disk.

## Alternatives rejected

**Arduino on the C3, ESP-IDF on the C6** — puts a framework difference at the
exact boundary the architecture exists to hide, and would force driver choices
into board files. It would mean development happens on a code path production
never runs, which defeats the purpose of a development board.

**Leave the framework unspecified** — depends on an ESPHome default that has
changed historically. A silent framework switch during a routine ESPHome upgrade
is a genuinely nasty failure mode.

## Revisit if

Sentinel needs a capability that exists only under Arduino. Given ADR 0001, this
is unlikely; the answer would probably be to do without.
