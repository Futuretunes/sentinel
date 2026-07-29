# Engineering principles

Nine sentences that decide arguments. Not style rules — those are in
[conventions.md](conventions.md) — and not structure, which is in
[architecture.md](architecture.md). These are the values the structure came
from, and the tie-breaker when a review stalls.

Each one names what it rules out. A principle that forbids nothing is
decoration.

---

### 1. The node is inside a wall

Physical access is the scarcest resource in this project. A change that assumes
someone can reach the device with a USB cable has assumed away the entire
deployment.

*Rules out:* "just reflash it" as the answer to a tuning problem. Anything a
person might reasonably want to adjust is a Home Assistant control, not a
constant.

### 2. Finished is a valid state

A room node that reports its room correctly has no reason to receive an update.
The absence of releases is evidence of success, not neglect.

*Rules out:* release cadence as a goal, nightly builds, refactors whose only
justification is that the code could be nicer.

### 3. A bug ships into someone's home

There is no staged rollout and no rollback. The failure mode is a dark hallway
at 06:00, found by someone who did not choose to be a beta tester.

*Rules out:* claiming more verification than you performed. State the board you
tested on, or state that you tested nothing — both are useful, and only one of
them is a lie.

### 4. YAML is the only skill this project may require

Every technology added to the repository narrows the set of people who can
contribute. That set is already small.

*Rules out:* C++, code generators, build systems, templating layers — each of
which would buy convenience for the maintainer at the cost of everyone else.

### 5. Fail on the laptop, not in the hallway

An error `esphome config` catches costs thirty seconds. The same error found at
runtime costs a ladder.

*Rules out:* defaults that paper over missing configuration, and clever
fallbacks that let a misconfigured node boot and quietly misbehave. A missing
substitution should stop the build.

### 6. Duplication has a known price; the wrong abstraction does not

Ten duplicated lines cost exactly ten lines, visibly, forever. A bad
abstraction costs an unknown amount, invisibly, and gets more expensive the
longer it survives.

*Rules out:* abstracting on the second occurrence. Wait for the third, and for
a reader who is confused by the duplication rather than a writer annoyed by it.

### 7. Home Assistant is the brain; Sentinel is a sense organ

The node reports lux. Home Assistant decides what dim means. Firmware keeps
only what must survive a network outage.

*Rules out:* thresholds, schedules and decisions in firmware — because logic in
Home Assistant can be changed from a phone, and logic in firmware needs a
ladder. See principle 1.

### 8. The repository must outlive its tools

ESPHome, KiCad and GitHub will all change or disappear within this project's
intended lifetime. The design must remain readable when they do.

*Rules out:* information that exists only inside one tool's project file.
Schematics are exported to PDF, decisions are recorded in Markdown, and the
canonical formats are plain text.

### 9. Every decision carries its expiry condition

A decision recorded without the circumstances that would reverse it becomes
dogma the moment its author leaves.

*Rules out:* "we've always done it this way." Every
[ADR](adr/README.md) ends with the condition that would make it wrong. If you
can show that condition is met, the decision is reopened — no seniority
required.

---

These are not aspirations. If a pull request violates one, the review comment
should be its number.
