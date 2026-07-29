# ADR-0003: Board abstraction is a substitution contract, not a code layer

- **Status:** Accepted; bus ownership superseded in part by [ADR 0007](0007-buses-move-out-of-board-files.md)
- **Date:** 2026-07-30

## Context

Sentinel must run on an ESP32-C3 SuperMini during development and an ESP32-C6
custom PCB in production, with different pinouts. The firmware must never depend
on the development board.

ESPHome has no conditionals, no functions and no board-detection mechanism
usable from YAML. Its only parametrisation tool is textual substitution, where
substitutions declared in the including file override those in a package.

## Decision

Board abstraction is a **documented naming contract**, not code.

- Board files define every pin in the contract as a substitution, and own the
  `i2c:` and `uart:` bus declarations with reserved IDs.
- Packages reference pins only as `${..._pin}` and buses only by reserved ID.
- A GPIO number appears in exactly one place in the repository: a board file.

The contract is tabulated in
[architecture.md](../architecture.md#the-pin-and-id-contract). Changing a name
in it is a breaking change.

## Consequences

Easy:

- Board independence with zero machinery. There is no abstraction layer to
  learn, debug or outgrow — just a table of names.
- Adding a board is one new file. Adding a bring-up board for a chip that has no
  PCB yet costs nothing.
- Because every board defines every pin whether or not the hardware is present,
  packages need no conditionals — nodes simply do not include packages for
  hardware they lack.

Hard:

- The contract is only enforced by review. Nothing stops a package hardcoding
  `GPIO8`, and `esphome config` will happily accept it. This is the real cost,
  and it is why it appears on the PR checklist in
  [CONTRIBUTING.md](../../CONTRIBUTING.md).
- Substitutions are flat and global, so the contract is effectively one
  namespace. Naming discipline is doing load-bearing work.
- A board file lists pins for hardware that board may not carry, which looks
  slightly odd until you know why.

## Alternatives rejected

**Separate bus packages (`bus_i2c.yaml`, `bus_uart_radar.yaml`)** — more
correct: a node without a radar would not instantiate a UART. Rejected because
it adds two files and two include lines per node to avoid an idle peripheral,
which costs nothing functionally. Deliberately choosing the simpler option that
is slightly wrong in theory. This is the most plausible thing on this list to
change later.

**Buses declared by the feature packages that use them** — two packages would
co-own one bus, and correctness would depend on ESPHome's list-merge behaviour.
Fragile in a way that would fail confusingly.

**One complete YAML file per board, duplicating all features** — no shared
packages at all. Simple to read, but every feature change must be made twice
and will eventually be made once. Divergence is guaranteed.

**A generator script producing per-board YAML** — introduces a build step, makes
diffs unreadable, and makes ESPHome's error line numbers point at generated
files. Rejected firmly.

## Revisit if

A third board appears whose hardware differs enough that "every board defines
every pin" becomes dishonest — for example a variant with no radar at all. At
that point separate bus packages become the better trade.

---

## Review note — 2026-07-30

Appended after the first architecture review. The original text above is
unchanged.

Two parts of this ADR did not survive:

1. **Bus ownership.** Superseded by
   [ADR 0007](0007-buses-move-out-of-board-files.md). The consequence analysis
   above missed that board files are per-board, so putting buses in them
   duplicates the bus declaration once per board.
2. **"A board defines every pin in the contract even for hardware it does not
   carry."** Dropped. A board file that declares radar pins for a board with no
   radar footprint states something false, and the rule existed only to avoid
   conditionals that were never needed. A board now defines pins for the
   hardware it carries; a node including a package whose pins are undefined
   fails validation with a clear message, which is the better outcome
   ([principle 5](../principles.md)).

The core decision — that board abstraction is a documented substitution
contract rather than a code layer — survived review unchanged, and the change
in (1) strengthens it: board files are now pure pin tables.
