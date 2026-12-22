# Sentinel Architecture

The source of truth for how Sentinel is built.

This document replaces the ESPHome-package architecture that preceded it. That
design is preserved in git history and in the ADRs it produced; where an ADR
contradicts this document, this document wins, and the ADR is due for
supersession.

---

# Vision

Sentinel is an embedded automation platform.

It is not an ESPHome project.

ESPHome is the hardware abstraction layer and the Home Assistant gateway.

Sentinel Core contains all behaviour.

Sentinel continues functioning when Home Assistant is offline.

---

# Design Goals

The project prioritises:

1. Maintainability
2. Replaceability
3. Readability
4. Reliability
5. Extensibility

over

- clever code
- short code
- premature optimisation

A sixth goal, added by the simplification review and ranked above all of them:

**Nothing is built before the thing that needs it exists.**

Every subsystem in this document earns its place by serving hardware that is
attached and a decision that is made. Subsystems serving imagined hardware are
listed under [Deferred](#deferred) with the condition that would build them.

---

# Layers

```
Sentinel Core
│
Modules
│
ESPHome  (HAL + Home Assistant gateway)
│
ESP-IDF
│
Hardware
```

Each layer knows only the layer below.

A module knows its device. It does not know that a manager exists.

A manager knows the event vocabulary. It does not know that an LD2410C exists.

---

# Hardware Abstraction Layer

ESPHome provides:

- WiFi
- OTA and fallback provisioning
- I²C, UART, I²S, GPIO
- BLE, ESP-NOW
- **The Home Assistant gateway** — the native API, entity registration, device
  discovery, encryption

The last item is not a transport. It is the reason Sentinel appears in Home
Assistant at all, and omitting it from this list would leave nothing in the
system permitted to publish an entity.

ESPHome contains:

- No automation.
- No intelligence.
- No decision making.

*Rules out:* an ESPHome automation, a lambda containing policy, a filter that
implements a decision, a substitution that encodes a threshold.

*Does not rule out:* ESPHome owning the wire to Home Assistant.

Full detail: [HARDWARE_ABSTRACTION.md](HARDWARE_ABSTRACTION.md).

---

# Modules

A module owns exactly one physical device.

A module wraps a maintained upstream driver. It does not reimplement one.

Modules expose data.

Modules never contain policy.

Modules never communicate with each other.

Modules never retry beyond their own schedule, and never escalate.

Currently attached:

| Module | Device |
| --- | --- |
| Presence | HLK-LD2410C |
| Illuminance | BH1750 |
| Climate | BME280 |
| Indication out | WS2812, passive piezo |
| Button | GPIO push button |

---

# Sentinel Core

Sentinel Core contains managers.

Managers contain behaviour.

Managers never know hardware details.

Managers communicate only through events and Sentinel State.

---

# Managers

Four.

| Manager | Owns |
| --- | --- |
| **HealthManager** | Whether each subsystem is healthy, what that means for Sentinel State, and what to do about it |
| **IndicationManager** | What the LED shows and what the buzzer sounds |
| **PresenceManager** | Whether the room is occupied |
| **HomeAssistantManager** | The Home Assistant surface, inbound and outbound |

The hardware watchdog feed is platform code, not a manager. It has no
subscriptions, no publications and no state, and anything it consumed would
become a dependency on the machinery it exists to catch.

**The manager set is closed.** A fifth requires an ADR that states the
manager's responsibility in one sentence with no "and", and names a decision it
owns that nothing else does.

Full specifications: [MANAGERS.md](MANAGERS.md).

---

# Sentinel State

One value. One writer. Everyone reads.

```
READY

DEGRADED

OTA
```

`READY` — everything works.

`DEGRADED` — something does not. The node keeps sensing and keeps reporting.
This is also the state a node holds while starting up.

`OTA` — a firmware update is in progress. Modules are not polled. Terminates in
a reboot; there is no exit transition.

Only HealthManager may change Sentinel State. The mutating interface must be
reachable only from HealthManager, enforced by the type system rather than by
review.

A state change publishes an event. Nothing polls the state variable to detect
change.

### Why three

Every state that was cut changed no behaviour in any consumer.

`UNKNOWN` is an uninitialised variable. `BOOTING` and `INITIALIZING` describe
code that has not run yet. `WARNING` and `ERROR` differed only in colour —
both polled, both reported, so they are one state. `SAFE_MODE` duplicated
ESPHome's own fallback-AP recovery, which already works and is already relied
on.

Per-subsystem health detail is not lost. It lives in HealthManager and reaches
Home Assistant. Sentinel State is the summary that decides behaviour, not the
diagnostic record.

---

# Event System

Everything produces events.

Managers subscribe to events.

Managers never call another manager directly.

Events are queued on publish and dispatched once per loop iteration. Events
published during dispatch are seen in the next drain, which bounds recursion at
zero.

There is no request/response. A manager needing data it does not own subscribes
and caches, with the cached value able to represent *a value*, *never received*
and *stale* as three distinct things.

The event catalogue is closed and declared in one place:

| Event |
| --- |
| `STATE_CHANGED` |
| `PRESENCE_CHANGED` |
| `ILLUMINANCE_CHANGED` |
| `CLIMATE_CHANGED` |
| `MODULE_HEALTH_CHANGED` |
| `BUTTON_PRESSED` |
| `INDICATE_REQUESTED` |
| `OTA_STARTED` |

Full semantics: [EVENT_BUS.md](EVENT_BUS.md).

---

# Indication Rules

Local feedback is centralised.

No module sets an LED colour or sounds the buzzer.

No manager except IndicationManager drives either.

Indication derives from Sentinel State, except for explicitly bounded,
user-initiated transient overrides — Identify, and the button's acknowledgement
beep. An override never persists and never masks `DEGRADED`.

The LED and the buzzer are one manager because they are one responsibility:
telling a person standing in the room something, using outputs that several
things would otherwise fight over.

---

# Presence

Presence is not equal to motion.

PresenceManager owns the decision. Today it has one source, so it applies hold
time and publishes occupancy.

Multi-source fusion and a confidence score are [deferred](#deferred). Fusing one
input is passing it through, and the weighting between radar, BLE and audio is
an empirical question that cannot be answered without a second sensor in a real
room.

Because fusion is deferred, hold time remains the radar's own
([ADR 0008](adr/0008-peripherals-own-their-own-configuration.md), which
survives this pivot unchanged).

---

# Health and Recovery

Sentinel knows its own health and acts on it. Both belong to HealthManager,
because judgement and response are the same domain.

HealthManager monitors WiFi, the API, UART, I²C, heap, and each module.

It distinguishes a **bus fault** from a **device fault**. Reporting "BH1750
failed" when the I²C bus is down sends someone to replace a working sensor.

Recovery is two rungs, rate-limited:

```
Subsystem fails

↓

Re-initialise the bus or module

↓

Reboot the node
```

Longer ladders were cut. On this hardware the real failures are a loose wire, a
dead sensor, a wedged bus or a firmware fault — and only the last two have a
software remedy. **An under-specified escalation ladder is a device that reboots
itself forever, in someone's home, at 03:00.** The reboot rate limit is not
optional.

The node continues operating whenever possible.

---

# Repository Layout

Three top-level directories:

| | |
| --- | --- |
| `firmware/` | everything that builds and runs on the device |
| `hardware/` | everything physical, one directory per PCB revision |
| `docs/` | this, plus the decision records |

Where Sentinel Core lives inside `firmware/` is **unresolved** and will be
settled by the first implementation, not by this document. Anything decided here
in advance would be a guess about a build system that does not exist yet.

---

# Coding Principles

One file.

One responsibility.

No duplicated code.

No hidden dependencies.

No magic numbers.

Document public interfaces.

Prefer explicitness over cleverness.

No component reads system time directly. Time is injected, because a component
that reads a global clock cannot be tested deterministically.

Everything above the module boundary runs on a laptop with no hardware. A
manager that cannot be tested by feeding it events has a hidden dependency, and
the test failure is the design review.

---

# Deferred

Not roadmap items. Each is out of the architecture until its condition is met,
and none has a date.

| Deferred | Build it when |
| --- | --- |
| Presence fusion and confidence scoring | A second presence source physically exists |
| Audio (INMP441) | A board with I²S pins exists |
| BLE presence | Fusion exists and the radio budget is measured |
| IR learn and replay | It is decided this is a second product rather than part of a room node |
| Node-to-node protocol | A Home Assistant outage has actually cost something |
| TinyML | A chip that can run it, and labelled data that exists |

Two of these are blocked on physical fact rather than on preference: the
ESP32-C3 SuperMini has no pins left for I²S or IR, and the chip family question
is unresolved. See
[HARDWARE_ABSTRACTION.md](HARDWARE_ABSTRACTION.md#8-hardware-reality-check).

---

# Open Decisions

Each requires an ADR before the code it governs is written. Numbers are not
assigned here; no ADR files exist for these yet.

| Decision | Blocks |
| --- | --- |
| ESPHome is HAL **and** Home Assistant gateway — supersedes the "nothing more" framing | Everything |
| No custom C++ — supersedes [ADR 0001](adr/0001-yaml-only-no-external-components.md) | Everything |
| What is versioned, now that entity IDs are not the whole public API — supersedes [ADR 0005](adr/0005-semver-keyed-to-entity-ids.md) | The first release |
| Target chip family | **PCB design** |
| Modules wrap upstream drivers rather than replacing them | The first module |
| Deferred event dispatch | The event bus |
| No request/response on the bus | The event bus |
| Injected clock | The event bus |
| The manager set is closed at four | The first manager |

[ADR 0002](adr/0002-esp-idf-framework-only.md) (ESP-IDF only) and
[ADR 0007](adr/0007-buses-move-out-of-board-files.md) (buses declared once)
survive the pivot and are strengthened by it.

---

# Long-Term Goal

Sentinel should become a reusable embedded automation platform.

Hardware should be replaceable.

Managers should be replaceable.

Modules should be replaceable.

The architecture should remain stable for years — which is why it is this small.
