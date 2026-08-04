# Event Bus

The only mechanism by which Sentinel components communicate.
[ARCHITECTURE.md](ARCHITECTURE.md) states this in a few lines; this document
makes it implementable.

Everything here is a decision about semantics, not about code.

---

## 1. What the bus is for

The bus exists to prevent one specific failure: a manager calling another
manager. That call is easy to write, invisible in review, and creates a
dependency that outlives whoever wrote it.

The bus is therefore deliberately weaker than a function call. It cannot return
a value, cannot fail visibly to the publisher, and cannot guarantee that anyone
is listening. **Those are features.** A publisher that needs to know who
listened is not publishing an event; it is making a call, and it should be
redesigned.

*Rules out:* request/response, callbacks with return values, "just this once"
direct manager references.

## 2. What an event is

An event is an **immutable statement of fact that has already happened**, with a
type, a timestamp, a source, and a small fixed-size payload.

| Property | Rule | Rationale |
| --- | --- | --- |
| Tense | Past. `PRESENCE_CHANGED`, never `SET_PRESENCE`. | An imperative name is a command, and commands recreate coupling. |
| Truth | The publisher asserts it about **itself**. | A module may not assert facts about another module. |
| Mutability | Immutable once published. | Subscribers run in sequence; a mutable event makes subscriber order load-bearing. |
| Size | Fixed and small. | No heap after init on a device that must run for years. |

### Naming

`<DOMAIN>_<PAST_TENSE_VERB>`, upper snake case. The domain is a subsystem, not
a manager — `PRESENCE_CHANGED`, not `PRESENCE_MANAGER_CHANGED`. Managers are
implementation; domains are the vocabulary.

### What is not an event

- **Anything a subscriber could read from Sentinel State.** State is a shared
  read surface; re-publishing it as events duplicates the source of truth.
- **A question.** See §6.
- **Raw sensor data at device rate.** Modules apply change detection with a
  deadband before publishing, so the bus carries changes rather than samples.

## 3. The catalogue

Closed, declared in exactly one place, fixed at build time. There is no runtime
registration and no string-keyed topic.

| Event | Published by | Consumed by |
| --- | --- | --- |
| `STATE_CHANGED` | HealthManager | IndicationManager, modules, HomeAssistantManager |
| `PRESENCE_CHANGED` | PresenceManager | HomeAssistantManager |
| `ILLUMINANCE_CHANGED` | Illuminance module | HomeAssistantManager |
| `CLIMATE_CHANGED` | Climate module | HomeAssistantManager |
| `MODULE_HEALTH_CHANGED` | any module | HealthManager, HomeAssistantManager |
| `BUTTON_PRESSED` | Button module | IndicationManager, HomeAssistantManager |
| `INDICATE_REQUESTED` | HomeAssistantManager | IndicationManager |
| `OTA_STARTED` | HAL gateway | HealthManager |

Eight, and the table above is the system's entire dependency graph. **An event
flowing between components that does not appear in both columns is a defect.**

Easy:
- The complete list of things that can happen in Sentinel is one table long.
  *Who publishes X* and *who consumes X* are both answerable by looking at it.
- A typo is a build error, not a silently undelivered message.

Hard:
- Every new event type is a build-wide change. Accepted, and arguably
  desirable: adding vocabulary to the system should be a visible act.

## 4. Delivery

Events are queued on publish and dispatched later in the same loop iteration.
They are **not** delivered synchronously inside `publish()`.

```
publish()  →  append to queue  →  return immediately
                                        ⋮
              once per loop iteration:  drain queue, dispatch each event
                                        to its subscribers in sequence
```

### Why not synchronous dispatch

Synchronous dispatch is simpler and is what most small event systems do. It is
rejected because:

1. **Unbounded recursion.** A subscriber that publishes an event triggers
   dispatch inside dispatch. Stack depth becomes a function of the event graph,
   which nobody reviews as a graph. On a device with a fixed small stack this is
   a crash, and it will be found in a hallway rather than on a laptop.
2. **Re-entrancy.** A manager can be re-entered while partway through updating
   its own state.
3. **Non-determinism in review.** With synchronous dispatch, whether B sees A's
   effect depends on registration order. With deferred dispatch it never does.

### Guarantees, stated exactly

| Guarantee | Provided? |
| --- | --- |
| Events dispatch in publish order (FIFO), globally | **Yes** |
| All subscribers of event *E* run before an event published after *E* | **Yes** |
| Events published *during* dispatch are seen in the **next** drain | **Yes** — this bounds recursion at zero |
| Subscribers of one event run in registration order | Yes, but see below |
| A subscriber sees every published event | **No** — see §5 |

**Registration order must never be load-bearing.** It is deterministic, but
relying on it is a defect: it is a hidden dependency between two components that
do not otherwise know about each other, which is the exact thing the bus exists
to prevent. If correctness depends on A handling an event before B, the design
is wrong and needs a second event, not a registration-order comment.

### Drain discipline

One drain per loop iteration, processing only the events queued at the moment it
starts. Events published during the drain wait for the next one.

*Consequence, stated honestly:* a causal chain of N events takes N loop
iterations to fully propagate. At a typical loop period this is single-digit
milliseconds per hop — irrelevant for presence, light and climate. If a future
subsystem needs sub-millisecond reaction, it does not belong on the bus.

## 5. Capacity

The queue is a **fixed size, allocated once at init**. There is no growth and no
allocation at runtime.

Size it generously and move on. With eight event types, four managers and
change-detected publication, the realistic depth is single digits; the worst
case is boot, where every module reports once within a few iterations. A queue
with an order of magnitude of headroom costs a negligible number of bytes and
removes the question entirely.

On overflow, the bus drops the event and increments a counter. **A non-zero
counter is a fault**, surfaced by HealthManager — not a condition to absorb
silently. If it is ever non-zero in practice, that is the evidence needed to
revisit the size, and until then there is nothing to tune.

The bus must not publish an event to report that it dropped an event. That
requires a queue slot, which by definition does not exist.

## 6. There is no request/response

A component that needs data it does not own must **subscribe and cache**. It may
not ask.

Every cached value must be able to represent three things: *a value*, *never
received*, and *received but stale*. Collapsing these — treating "never
received" as zero — produces the failure mode where a node with a dead
illuminance sensor behaves as though the room is pitch dark.

| Cost | Assessment |
| --- | --- |
| Each consumer duplicates a small cache | Accepted. Bytes are cheap; coupling is not. |
| A consumer starting mid-life has no value until the next publish | Accepted, and handled by the three-way representation above. |
| Two components can briefly hold different views | Accepted, bounded by one drain. Anything needing strict consistency belongs in Sentinel State. |

The alternative — a query interface — reintroduces direct calls with a different
name, and would make the dependency graph invisible again. It would also make
every manager untestable in isolation, since a manager that pulls data cannot be
driven by its inputs alone.

## 7. Subscriptions

**Static, established once at initialisation, never removed.**

| Rule | Rationale |
| --- | --- |
| Subscribe only during init | No dangling subscriptions; the wiring is fixed and reviewable. |
| No unsubscribe | Removes an entire class of lifetime bug. A component that no longer wants an event ignores it. |
| Subscriber count is bounded at build time | Static allocation, no growth. |
| A subscriber must not block | §8. |

The subscription table in §3 is authoritative and must be kept accurate.

## 8. Handler rules

1. **A handler must not block.** No delays, no busy-waits, no synchronous I/O.
   Work that takes time is recorded and continued in the component's own loop
   tick.
2. **A handler must not fail silently.** If it cannot do its job it publishes a
   health event. It does not abort, and it does not stop the drain — one broken
   subscriber must not prevent the rest of the system from seeing the event.
3. **A handler may publish**, and those events land in the next drain.
4. **A handler must not read hardware.** Managers never touch hardware; see
   [HARDWARE_ABSTRACTION.md](HARDWARE_ABSTRACTION.md).

A handler that raises or traps must not take down the drain. The bus records the
fault against that subscriber, publishes a health event on its behalf, and
continues to the next subscriber.

## 9. Publishing constraints

| Constraint | Rule |
| --- | --- |
| Interrupt context | **Publishing from an ISR is forbidden.** An ISR sets a flag; the owning module publishes from its loop tick. |
| Rate | A module must not publish an unchanged value. Change detection with a deadband belongs in the module, before the bus. |
| Boot | Publishing before the bus is initialised is a programming error and must fail loudly in a debug build. |

The no-ISR rule keeps the queue free of concurrency requirements entirely: with
a single-threaded cooperative loop and no ISR publishers, the queue needs no
locking. **This is a load-bearing simplification.** If a future requirement
forces ISR publication, the queue's concurrency model changes and that needs its
own ADR — it is not a small change.

## 10. Observability

- A build-time debug mode logs every dispatched event with type, source and
  timestamp. It must be compile-time removable, because the logging cost exceeds
  the work of most handlers.
- One counter: events dropped. Anything beyond that is instrumentation for a
  performance problem nobody has yet.

## 11. Testability

The bus is host-testable with no hardware and no ESPHome. This is a design
requirement, not an aspiration, and it constrains the design:

- The bus depends on nothing but a clock, and the clock is injected.
- A test drives it by publishing events and stepping the drain manually — so the
  drain must be callable directly, not only from a loop the framework owns.
- Every manager is testable the same way: feed events, step, assert on published
  events. This is why §6 forbids queries.

## 12. Explicit non-goals

| Not provided | Why |
| --- | --- |
| Priority levels | A priority queue makes ordering depend on a number nobody tunes correctly. If something must pre-empt the loop, it is not an event. |
| Persistence / replay | Events describe the present. State that must survive a reboot is state, and is persisted deliberately. |
| Guaranteed delivery | §5 permits drops by design. A subscriber that cannot tolerate a drop must derive its truth from Sentinel State, not from an event sequence. |
| Wildcard subscription | Requires runtime matching and makes "who consumes X" unanswerable from the table in §3. |
| Sequence numbers | Nothing acts on detecting a missed event. Added and removed during review as unused machinery. |
| Large payloads by handle | Existed only for audio frames and IR captures, both deferred. It brought the subtlest correctness hazard in the design — a buffer reused before its dispatch completed — for no current benefit. |
| Cross-node delivery | The bus stops at the node boundary. |

---

## Open decisions requiring an ADR

| Decision |
| --- |
| Deferred dispatch, one drain per loop iteration, rather than synchronous dispatch |
| No request/response; consumers subscribe and cache |
| Injected clock — no component reads system time directly |

## Open questions

1. **Does the drain run before or after module polling in the loop?** This
   determines whether a reading published this iteration is seen this iteration
   or next. A one-line decision with system-wide latency consequences,
   currently unspecified.
2. **Is `source` an enum of components or a free identifier?** It is consumed
   only by debug logging, so a free identifier may be enough; an enum is
   consistent with the closed catalogue but couples the bus to the component
   list.
3. **What is the debug logging path when the logger is a HAL facility that may
   be unavailable** — during early boot, for instance?
