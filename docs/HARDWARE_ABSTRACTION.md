# Hardware Abstraction

[ARCHITECTURE.md](ARCHITECTURE.md) gives the stack as Sentinel Core → Modules →
ESPHome → ESP-IDF → Hardware. This document defines the two boundaries that
carry the most weight: what a module is, and what ESPHome actually does.

---

## 1. The layers, restated precisely

| Layer | Owns | Knows about the layer above |
| --- | --- | --- |
| **Board** | Pin assignments and chip configuration | Nothing |
| **HAL** (ESPHome + ESP-IDF) | Transports, buses, radios, OTA, the Home Assistant gateway | Nothing |
| **Modules** | One physical device each | Nothing |
| **Sentinel Core** | All behaviour | — |

A module knows its device and the buses it needs; it does not know that
PresenceManager exists. A manager knows the event vocabulary; it does not know
that an LD2410C exists.

## 2. What ESPHome actually is

The pivot's framing — ESPHome provides transports and "nothing more" — states
the prohibitions correctly and the provisions incompletely.

ESPHome is three things:

| Role | Keep? |
| --- | --- |
| **Transport and bus layer** — WiFi, UART, I²C, I²S, BLE, GPIO | Yes. This is the HAL as described. |
| **Update and provisioning** — OTA, fallback AP, captive portal, secrets | Yes. Reimplementing this is months of work for no gain. |
| **Home Assistant gateway** — the native API, entity registration, device discovery, encryption | **Yes — and this is the omission.** |

The third is not a transport. It is a presentation and integration layer, and it
is the reason Sentinel appears in Home Assistant at all. Under the architecture
as originally written, **nothing was permitted to publish an entity.**

**ESPHome is the HAL *and* the Home Assistant gateway.** The architecture's real
claim — that ESPHome contains no automation, no intelligence and no decision
making — survives intact and is unaffected by this correction.

*Rules out:* an ESPHome automation, a lambda containing policy, a filter that
implements a decision, a substitution that encodes a threshold.

*Does not rule out:* ESPHome owning the wire to Home Assistant.

### The load-bearing consequence

Entity definitions live in ESPHome's configuration while their values come from
Sentinel Core. The boundary is drawn once, explicitly: **Sentinel Core publishes
values; ESPHome owns the entities that carry them; no policy exists on either
side of that line.** Exactly one component — HomeAssistantManager — touches the
gateway ([MANAGERS.md §5](MANAGERS.md)).

## 3. What a module is

A module owns **exactly one physical device** and does nothing else.

| Responsibility | Detail |
| --- | --- |
| Probe | Determine at init whether the device is present and responding |
| Poll | Read the device on its own schedule |
| Normalise | Convert vendor units and encodings into Sentinel's vocabulary |
| Timestamp | Attach acquisition time to every reading |
| Report health | Publish its own health transitions |
| Publish | Emit change events |

A module **never**:

- applies a threshold, a hold time, or a hysteresis that constitutes a decision;
- combines its reading with another module's — modules never communicate;
- retries indefinitely — it reports failure and lets HealthManager decide;
- knows which manager consumes it;
- touches an output it does not own.

### Filtering: the one genuinely ambiguous case

A module may apply **signal conditioning**; it may not apply **policy**.

| Permitted | Forbidden |
| --- | --- |
| Change detection with a deadband, so an unchanged value is not republished | "Occupied if distance < 3 m" |
| Unit conversion, calibration offset, vendor linearisation | "Ignore readings while the buzzer is sounding" |
| Discarding a reading the device flags as invalid | A hold time |
| Rate limiting its own publications | Fusing two of its own outputs into a verdict |

The test: **would a different product, with different goals, want this same
transformation?** Calibration yes. Hold time no.

## 4. Wrap, do not replace

ESPHome already contains maintained drivers for the target hardware. **A module
wraps an existing maintained driver wherever one exists. It reimplements only
where none does.**

[ADR 0001](adr/0001-yaml-only-no-external-components.md) is reversed by this
pivot, but for the wrong clause. Its conclusion — no C++ — does not survive. Its
*reasoning* — that reimplementing maintained upstream drivers inherits a
permanent maintenance burden — was correct and still is. **The pivot needs C++
for behaviour, not for drivers.**

A wrapper earns its layer by doing three things the raw driver does not:

1. Translating vendor semantics into Sentinel's event vocabulary.
2. Attaching a timestamp and validity (§5).
3. Reporting health in the form HealthManager consumes.

| Cost | Assessment |
| --- | --- |
| An indirection layer per sensor | Accepted. Thin and mechanical. |
| Bound to upstream's release cadence and breaking changes | Accepted, and unchanged from the prototype. |
| A driver whose behaviour we dislike must be lived with or forked | Accepted; forking one driver is cheaper than owning all of them. |

*Revisit if:* a device needs behaviour its upstream driver cannot express, and
upstream will not take a change. The first move is still to contribute upstream.

## 5. Reading validity

Every reading carries an **acquisition timestamp** and a **valid flag**.

Two values, not four. An earlier draft distinguished `UNKNOWN`, `VALID`, `STALE`
and `INVALID`; no consumer branches on stale differently from invalid, since
both mean "do not use". A consumer that ever needs the age of a reading computes
it from the timestamp it already has.

What must not be collapsed is the distinction between **a value** and **no value
yet** ([EVENT_BUS.md §6](EVENT_BUS.md)). A fusion or reporting path that reads an
unavailable sensor as zero concludes the room is dark and empty. That is a
representation rule for consumers, not a fourth enum value here.

## 6. Module failure

| Event | Module does | Node does |
| --- | --- | --- |
| Probe fails at init | Reports failed, becomes inert | Continues; `DEGRADED` |
| Read fails once | Marks the reading invalid; keeps its schedule | Nothing |
| Reads fail repeatedly | Reports degraded, then failed | HealthManager judges and may act |
| Bus error | Reports a **bus** fault, not a device fault | The bus is a subsystem with its own health |

**A module never retries beyond its normal schedule, and never escalates.**
Escalation is HealthManager's decision. A module that retries aggressively on a
shared I²C bus takes healthy devices down with it, and the resulting symptom —
three sensors failing when one is broken — is exactly the kind of fault that
costs a day to diagnose.

**Distinguishing a bus fault from a device fault is a hard requirement**, not a
nicety. It is the highest diagnostic value per line in the whole design.

## 7. The board layer

The prototype's rule survives the pivot unchanged:

> **A GPIO number appears in exactly one place: a board file.**

A board file is a pin table. Reviewing one is a single question — *is every pin
number right?* — which is the only question a reviewer of a board file can
usefully answer.

Two rules carried forward, both of which cost real debugging time to learn:

- **TX and RX are named from the ESP's point of view, always.** This is the most
  common wiring error in the project.
- Buses are declared once, not per board file. Board files are per-board, so a
  bus declared in one is duplicated once per board and will drift
  ([ADR 0007](adr/0007-buses-move-out-of-board-files.md)).

## 8. Hardware reality check

Two findings that constrain everything above. Both are measurements, not
opinions, and both are why several subsystems are deferred in
[ARCHITECTURE.md](ARCHITECTURE.md#deferred).

### The deferred sensors do not fit the current board

The ESP32-C3 SuperMini breaks out 13 GPIOs.
[esp32c3_supermini.yaml](../firmware/boards/esp32c3_supermini.yaml) uses 8 and
deliberately avoids three strapping pins, reserving two more as a fallback
serial console.

| Addition | Pins |
| --- | --- |
| INMP441 (I²S: SCK, WS, SD) | 3 |
| IR transmit | 1 |
| IR receive | 1 |
| **Total additional** | **5** |
| **Comfortably available** | **0** |

Fitting them requires giving up the fallback console *and* using all three
strapping pins. **Audio and IR are blocked on hardware that does not exist.**

### The chip family is unresolved, and it blocks the PCB

The ESP32-C3 and C6 are RISC-V cores without vector extensions, and these
modules carry no PSRAM. The prototype already occupies **34.4% RAM and 55.5%
flash** with configuration alone and no behaviour at all.

Sentinel Core as specified — a bus, four managers, a handful of modules — is
very likely to fit. Anything in the deferred list is not obviously so.

**This decision must be made before the PCB is designed**, and it is the single
most expensive decision in this document to get wrong.

[ADR 0002](adr/0002-esp-idf-framework-only.md) (ESP-IDF only) survives the pivot
and is strengthened by it: a C++ core wants one framework, and the divergence
that ADR exists to prevent would be far more expensive now.

## 9. What is testable without hardware

| Layer | Host-testable? |
| --- | --- |
| Sentinel Core | **Yes** — this is a design requirement |
| Modules | Partially — normalisation, validity and health logic against a simulated device |
| HAL | No |
| Board | No — validated only by flashing |

A module's logic must be separable from its device access, so that validity and
health can be tested by feeding synthetic readings. **A module that cannot be
tested without its physical device has put policy in the wrong place** —
probably by mixing device access with the logic that interprets it.

This is what makes the pivot testable at all: with the prototype, verification
required hardware. With Sentinel Core, everything above the module boundary runs
on a laptop, and the boundary is drawn here.

---

## Open decisions requiring an ADR

| Decision | Blocks |
| --- | --- |
| ESPHome is the HAL **and** the Home Assistant gateway | Everything |
| Modules wrap maintained upstream drivers rather than replacing them | The first module |
| Target chip family | **PCB design** |
| No custom C++ — supersedes [ADR 0001](adr/0001-yaml-only-no-external-components.md) | Everything |

## Open questions

1. **Where do entity definitions live?** If ESPHome owns entity registration and
   Sentinel Core owns values, definitions sit in configuration while their
   meaning sits in code. Keeping those in sync across a rename is unsolved, and
   it is the seam most likely to break a user's automations silently.
2. **What is the module→HAL interface?** Modules must reach buses without
   managers reaching hardware. Whether modules receive bus handles at
   construction or access a HAL facade is unspecified and affects every module.
3. **Can a module exist without a manager?** Illuminance and climate have no
   decision to own — they are read and reported. If a module may publish
   straight to HomeAssistantManager, that is the simplification the four-manager
   set assumes; if not, trivial pass-through managers reappear and the set grows.
4. **Does the prototype's board/package/node structure survive?** ESPHome
   configuration still exists under the pivot. Whether it keeps that shape or
   collapses to one file per node is unresolved, and it decides what `firmware/`
   looks like.
5. **The pin table has never run on hardware.** It is the one artefact that
   survives the pivot completely, and it is unverified. Flashing the current
   firmware to the C3 remains the cheapest way to validate it.
