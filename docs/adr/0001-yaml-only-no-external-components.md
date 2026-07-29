# ADR-0001: ESPHome YAML only; no external or custom C++ components

- **Status:** Accepted
- **Date:** 2026-07-30

## Context

ESPHome allows arbitrary C++ through `external_components` and lambdas, and
there is a large ecosystem of community components. Every part on Sentinel's
hardware roadmap — LD2410C, BH1750, BME280, WS2812, LEDC/RTTTL, GPIO button —
is supported by an ESPHome component maintained upstream.

ESPHome releases monthly under CalVer and does make breaking internal changes.
Community external components frequently lag or die.

## Decision

Sentinel is configured entirely in ESPHome YAML. No `external_components`, no
custom components, no C++ source files in the repository. Lambdas are permitted
but kept under ten lines ([conventions.md](../conventions.md)).

Adding an external component requires a new ADR.

## Consequences

Easy:

- A contributor needs to understand YAML and ESPHome, not C++, PlatformIO or
  ESP-IDF internals. This is the single largest factor in whether a hobby
  project attracts contributors.
- ESPHome upgrades are usually uneventful. When they break, they break in
  validation with a clear message rather than in a compiler backtrace.
- No build tooling to maintain.

Hard:

- Anything ESPHome cannot express is genuinely out of reach. Accepted: the
  hardware roadmap has no such requirement.
- Some clever behaviours will be more verbose in YAML than in C++. Verbose and
  readable beats terse and unmaintainable for a project meant to last years.

## Alternatives rejected

**Allow vetted external components** — "vetted" needs a policy, a review
process and someone to notice when an upstream repository goes quiet. The
policy would cost more than the components are worth right now.

**Write our own components for the sensors** — reimplements maintained upstream
work, and inherits the maintenance burden permanently.

**Allow C++ but keep it in one file** — the boundary would erode. "Just one
helper" is how every codebase acquires a C++ layer.

## Revisit if

A part Sentinel needs has no ESPHome component and upstream will not take one.
The correct first move then is to contribute the component to ESPHome, not to
vendor it here.
