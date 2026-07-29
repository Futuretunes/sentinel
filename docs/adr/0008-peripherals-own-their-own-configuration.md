# ADR-0008: A peripheral's own configuration entities are preferred over reimplementing its behaviour

- **Status:** Accepted
- **Date:** 2026-07-30
- **Resolved:** 2026-07-30 — see review note

## Context

Raised by implementing the baseline firmware, not during design.

Presence needs a hold time: the room should stay "occupied" for a while after the
radar last sees someone. There are two ways to get it, and both are idiomatic
ESPHome.

**Reimplement it on the ESP.** Take the radar's instantaneous state and apply a
`delayed_off` filter, with the duration driven by a template `number` entity so
it stays tunable at runtime.

**Use the radar's own.** The LD2410C has a configurable absence delay in
firmware, and ESPHome's `ld2410` component already exposes it as a `number`
entity. Name it and it appears in Home Assistant.

The first is what most published ESPHome examples do, so it is what a
contributor will reach for. It also requires either a lambda or a templated
filter duration, which [conventions.md](../conventions.md) discourages.

## Decision

Where a peripheral can perform a behaviour itself and ESPHome already exposes the
control, Sentinel uses the peripheral's control and does not reimplement the
behaviour in firmware.

Concretely: presence hold time is the LD2410C's `timeout` number, published as
*Presence Timeout*. No `delayed_off` filter, no template number, no lambda.

## Consequences

Easy:

- No lambdas, and no state held in firmware that the peripheral already holds.
- The setting survives a reflash, because it lives in the radar's own
  non-volatile configuration rather than in ESPHome's `restore_value` store.
  For a device in a wall ([principle 1](../principles.md)) that is a real gain:
  a firmware update cannot silently discard someone's tuning.
- Fewer entities. One `number` from the component instead of a template number
  plus a filter to consume it.

Hard:

- **The entity's semantics are the vendor's, not ours.** The LD2410C's timeout
  has whatever resolution, range and rounding HLK chose, and a future radar will
  differ. We inherit behaviour we cannot change.
- Tuning is no longer visible in the YAML. Reading `presence.yaml` tells you the
  timeout is tunable but not what it currently is — that lives in the device.
  This is a genuine loss of "the config file describes the node".
- A peripheral swap becomes a breaking change in a way it otherwise would not
  be: replacing the LD2410C with a radar lacking an equivalent control would
  force *Presence Timeout* to change meaning or disappear, and it is a
  config-tier entity users will have set.

## Alternatives rejected

**`delayed_off` filter with a template number** — the common pattern, rejected
because it duplicates a capability the hardware already has, adds an entity and a
filter to do it, needs a templated duration, and loses the setting on any reflash
that clears preferences.

**Hardcode the hold time as a substitution** — simplest of all, and rejected
outright: it makes the timeout a reflash-only setting, which
[principle 1](../principles.md) exists to forbid. Room shape and furniture vary,
so this is exactly the knob that must be tunable from a phone.

**Both — radar timeout *and* a firmware filter** — two hold times in series,
each partially masking the other. The resulting behaviour would be almost
impossible to reason about from either the YAML or the Home Assistant UI.

## Revisit if

A peripheral's own control turns out to be too coarse to be usable — for
instance a timeout with 10-second granularity when a room needs 2 — or a second
supported radar has no equivalent control. In either case the firmware-side
filter comes back, and the consequence is a major version bump because
*Presence Timeout* changes meaning.

---

## Review note — 2026-07-30

This ADR was left `Proposed` pending exactly one fact: how coarse is the
LD2410C's own timeout, actually? The "Revisit if" clause above named the
failure condition — "a timeout with 10-second granularity when a room needs
2" — without knowing whether that condition held.

It does not. ESPHome's `ld2410` component
(`components/ld2410/number/__init__.py`) registers the timeout number with
`min_value=0, max_value=65535, step=1`, unit seconds — one-second resolution
across roughly eighteen hours. That is finer than a hand-tuned firmware filter
would realistically offer, and finer than any room's presence tuning needs to
be. The concern the ADR was provisionally accepted against does not apply.

The two distance-gate numbers (`max_move_distance_gate`,
`max_still_distance_gate`) are coarser — `min_value=2, max_value=8, step=1`,
addressing the radar's own 0.75 m gates rather than a continuous distance.
That coarseness is not a cost of this ADR's decision: gate granularity is a
property of the LD2410C itself, and a firmware-side filter could not have
offered finer resolution either, since the radar never reports a continuous
distance to filter. Nothing to accept or reject there.

**Status moved to Accepted.** No code changed — `firmware/packages/presence.yaml`
already implements the decision as written. This resolution closes the
corresponding line in the [v0.1 definition of done](../roadmap.md#definition-of-done--v01).
