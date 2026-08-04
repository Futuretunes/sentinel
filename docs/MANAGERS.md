# Managers

[ARCHITECTURE.md](ARCHITECTURE.md) names four managers and three rules: managers
contain behaviour, never know hardware details, and communicate only through
events and Sentinel State. This document defines what each one owns, what it may
not do, and how to tell whether a proposed fifth is legitimate.

---

## 1. What a manager is

A manager owns one **domain of behaviour**. It is the only component that
decides anything about that domain.

| A manager | A module ([HARDWARE_ABSTRACTION.md](HARDWARE_ABSTRACTION.md)) |
| --- | --- |
| Decides | Reports |
| Knows policy | Knows a device |
| Never touches hardware | Only touches hardware |
| Replaceable without touching hardware | Replaceable without touching policy |

### The five rules

1. **A manager never calls another manager.** No references, no shared objects,
   no "just reading" another manager's value.
2. **A manager never touches hardware**, nor a HAL facility, except through the
   one explicitly permitted gateway (§5).
3. **A manager never blocks.** Long work is chunked across loop ticks.
4. **A manager never changes Sentinel State** — only HealthManager does.
5. **A manager never reads system time directly.** Time is injected.

Rule 5 looks fussy and is not: every manager here has timing behaviour —
timeouts, hold times, hysteresis, backoff. Without an injectable clock, testing
recovery backoff means a test suite that takes minutes and passes
intermittently.

## 2. Manager lifecycle

| Phase | What happens | May it fail? |
| --- | --- | --- |
| Construct | Static allocation. No I/O, no events, no ordering assumptions. | No |
| Subscribe | Registers its subscriptions. Fixed, never changed after this. | No |
| Init | Establishes internal state, reads persisted values. | **Yes** |
| Run | Handles events; own loop tick for chunked work. | Degrades, never aborts |

**A manager that fails init does not stop the boot.** It publishes a health
event, marks itself inert, and the node continues. A Sentinel that refuses to
boot because one manager could not initialise is worse than one that boots
degraded. An inert manager must be genuinely inert: it continues to receive
events and must ignore them without side effects.

### Init ordering

Managers must be correct regardless of init order and dispatch order. The
complete list of real ordering dependencies:

| Dependency | Why |
| --- | --- |
| Event bus before all managers | Nothing can subscribe otherwise. |
| Injected clock before all managers | Rule 5. |

That list is exhaustive. **A manager introducing a third ordering dependency is
a design smell** and should be challenged in review — it usually means one
manager is reaching into another's domain at startup.

## 3. Admission test for a fifth manager

> **State the manager's responsibility in one sentence with no "and". Then
> answer: what decision does it own that nothing else does?**

If the sentence needs a conjunction, it is two managers. If it owns no decision,
it is not a manager — it is a module, a report, or nothing.

The manager set is closed at four. Adding one requires an ADR that passes the
test above. This exists to stop the natural drift toward a manager per feature,
which would leave the event bus as an expensive way to make function calls.

## 4. Why four, and not more

The set was cut from eleven during design review. The reasoning is recorded here
because it will be re-argued.

| Cut | Absorbed by | Why |
| --- | --- | --- |
| StatusManager | HealthManager | It owned a variable and a reduction function. A component with no behaviour is a function, not a manager, and the reduction it performed consumed data HealthManager already owned. |
| RecoveryManager | HealthManager | Judgement and response are the same domain. On this hardware the escalation ladder has two rungs; a policy engine for a two-branch decision is ceremony. |
| WatchdogManager | *platform code* | No subscriptions, no publications, no state. It is a hardware watchdog feed, and anything it consumed would become a dependency on the machinery it exists to catch. |
| DiagnosticsManager | HomeAssistantManager | The consumer/diagnostic split is a property of each **entity**, not a boundary of ownership. Both did the identical job. |
| AudioManager, IRManager, BLEManager | — | Their hardware cannot be attached to any board that exists. Specifying a manager for hardware that cannot be plugged in is designing against imagination. |

## 5. The gateway exception

Rule 2 forbids managers from touching HAL facilities. The Home Assistant API is
a HAL facility. Taken literally, nothing would be permitted to publish an
entity.

**HomeAssistantManager is the single exception, and it is the reason the
exception is safe:** exactly one component holds the gateway, that is its whole
stated job, and every other manager remains fully bound by rule 2. An exception
granted to one named component is a boundary; an exception granted by capability
is a loophole.

---

## 6. Manager specifications

`Subscribes` and `Publishes` must agree with the catalogue in
[EVENT_BUS.md §3](EVENT_BUS.md). An event flowing between components that does
not appear in both is a defect.

### HealthManager

> Decides whether the node is well, and what to do when it is not.

| | |
| --- | --- |
| Subscribes | `MODULE_HEALTH_CHANGED`, `OTA_STARTED`, bus and connectivity faults, heap readings |
| Publishes | `STATE_CHANGED` |
| Owns | Per-subsystem health; **Sentinel State**; hysteresis; the recovery policy |
| Never | Touches hardware; publishes to Home Assistant |
| On failure | Treat as a reboot condition. Without health judgement the node cannot know itself. |

**Sole writer of Sentinel State.** The mutating interface must be reachable only
from here, enforced by the type system rather than by review — the prototype's
equivalent rule was enforced by review, and review is not a mechanism.

Three responsibilities that read as separate and are not:

- **Judgement.** Per-subsystem `OK` / `DEGRADED` / `FAILED`, with hysteresis
  applied here so that a marginal sensor cannot flap the whole node's state.
  Asymmetric by default: quick to degrade, slow to recover.
- **Reduction.** Anything not `OK` yields `DEGRADED`; everything `OK` yields
  `READY`; `OTA_STARTED` yields `OTA`. There is no criticality matrix, because
  there is no `WARNING`/`ERROR` distinction left for one to feed. Per-subsystem
  detail survives and is reported; it is simply not collapsed into the global
  value.
- **Response.** Two rungs — re-initialise, then reboot — with a hard reboot rate
  limit. The rate limit is the safety-critical part: without it, "restart node"
  is a boot loop with extra steps.

It must distinguish a **bus fault** from a **device fault**. Reporting "BH1750
failed" when the I²C bus is down sends someone to replace a working sensor.

### IndicationManager

> Decides what the person standing in the room is told.

| | |
| --- | --- |
| Subscribes | `STATE_CHANGED`, `INDICATE_REQUESTED`, `BUTTON_PRESSED` |
| Publishes | — |
| Owns | The state-to-indication mapping; brightness; beep patterns; override timing |
| Never | Learns *why* the state is what it is |
| On failure | Node continues silently. |

The LED and the buzzer are one manager because they are one responsibility, and
because both are shared outputs that several things would otherwise fight over.
Arbitration of a scarce shared resource is the responsibility; the fact that one
is visible and one audible is not a boundary.

Indication derives from Sentinel State, except for bounded, user-initiated
transient overrides — Identify, and the button's acknowledgement beep. **An
override never persists, and never masks `DEGRADED`.**

Two constraints on the mapping, fixed regardless of what colours are chosen: an
indication must be legible at night in a bedroom, and the buzzer must be
silenceable and stay silenced across a reboot.

### PresenceManager

> Decides whether the room is occupied.

| | |
| --- | --- |
| Subscribes | `MODULE_HEALTH_CHANGED` (presence module), presence readings |
| Publishes | `PRESENCE_CHANGED` |
| Owns | The occupancy decision and its hold behaviour |
| Never | Knows that the radar is an LD2410C rather than an LD2450 |
| On failure | The node loses its primary purpose; `DEGRADED`. |

This is the manager the pivot exists for, and today it has **one source**. It
publishes binary occupancy.

Multi-source fusion, per-source trust weighting, decay and a confidence scalar
are deferred until a second presence source physically exists. Fusing one input
is passing it through, and the weighting between radar, BLE and audio is an
empirical question that cannot be answered from a document.

Because fusion is deferred, hold time remains the radar's own, and
[ADR 0008](adr/0008-peripherals-own-their-own-configuration.md) survives the
pivot unchanged rather than being reversed.

Two rules recorded now, while they are cheap, because they are the classic
errors in the work that comes later:

- **An unavailable sensor is not evidence of absence.** A source going `FAILED`
  reduces confidence in the *estimate*, not confidence in *presence*. Those are
  different quantities.
- **Hysteresis is asymmetric.** Quick to occupied, slow to vacant. Wrongly
  vacant turns the lights off on someone sitting still; wrongly occupied wastes
  a little power.

### HomeAssistantManager

> Owns the Home Assistant surface.

| | |
| --- | --- |
| Subscribes | `PRESENCE_CHANGED`, `ILLUMINANCE_CHANGED`, `CLIMATE_CHANGED`, `MODULE_HEALTH_CHANGED`, `STATE_CHANGED`, `BUTTON_PRESSED` |
| Publishes | `INDICATE_REQUESTED` |
| Owns | Entity names, units, device classes, publish rates; the inbound command path |
| Never | Decides anything about the room; filters for any reason but publish-rate hygiene |
| On failure | Node runs blind but keeps sensing and indicating. |

The **only** component permitted to use the Home Assistant gateway (§5), in both
directions. A command from Home Assistant enters here and becomes an event;
nothing else may accept external input.

It publishes both consumer entities (occupancy, temperature, humidity, pressure,
illuminance, button) and diagnostic ones (per-subsystem health, uptime, state,
dropped-event count). That split is an entity category, not a component
boundary — which is precisely why it is one manager and not two.

It therefore owns the **versioned public API**. Its consumer entity names are
the compatibility promise, and changes to them carry a major version.

---

## 7. Cross-cutting rules

### Subscribe and cache

A manager needing data from another domain subscribes and keeps the last value
**with its timestamp and validity**. It may not query.

Every cached value must represent three things distinctly: *a value*, *never
received*, and *received but stale*. Collapsing them — treating "never received"
as zero — produces the failure where a node with a dead illuminance sensor
behaves as though the room is pitch dark.

### Persistent state

Kept to the minimum that survives a reboot: the buzzer's silenced flag, user-set
configuration, and the reboot rate limiter's recent-reboot record. Each must
declare its behaviour when an OTA changes the layout of what it stored.

Sentinel State is **never** persisted. It is derived; on boot it is `DEGRADED`
and recomputed. Restoring it would assert a health claim about hardware that has
not been probed since power-on.

### Testability

Every manager is testable on a host with no hardware: feed events, step the
drain, assert on published events. This is why rule 5 mandates an injected clock
and why [EVENT_BUS.md §6](EVENT_BUS.md) forbids queries.

**A manager that cannot be tested this way has a hidden dependency**, and the
test failure is the design review.

---

## Open decisions requiring an ADR

| Decision |
| --- |
| The manager set is closed at four |
| Injected clock — no manager reads system time |
| HomeAssistantManager as the single permitted gateway holder |

## Open questions

1. **Who owns user-set configuration?** Hold time, buzzer enable and LED
   brightness arrive from Home Assistant and are consumed by different managers.
   A ConfigManager would be a fifth manager and should be resisted; distributing
   it means each manager owns its own persistence. Unresolved.
2. **What restarts a manager?** HealthManager restarts subsystems, and a manager
   is not a subsystem. A wedged manager with a working event loop is currently
   unhandled — below the watchdog's threshold and above recovery's reach.
3. **How does a module report a first reading versus a failed probe** during
   startup, given `DEGRADED` is the boot state? The node must not sit in
   `DEGRADED` forever waiting on a sensor that will never answer, nor report a
   slow-warming sensor as failed on every boot.
