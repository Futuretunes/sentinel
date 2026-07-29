# ADR-0007: Buses move out of board files into a package

- **Status:** Accepted
- **Date:** 2026-07-30
- **Supersedes:** the bus-ownership decision in [ADR 0003](0003-board-abstraction-via-substitutions.md). The rest of 0003 stands.

## Context

ADR 0003 put the `i2c:` and `uart:` declarations in board files, on the grounds
that a bus needs a single owner and the pins were already there. The cost
recorded at the time was an idle UART on a node with no radar.

The architecture review found a cost that was not considered: **board files are
per-board, so every board file repeats the same bus declarations.** With a C3
dev board, a C6 bring-up board, and PCB revisions kept forever, that is four or
more copies of an identical `i2c:` block differing only in pin substitutions —
which are already parameters.

Duplication that differs only in already-parameterised values is not duplication
that stays in sync. Someone will change the I²C frequency on the board they are
working on, and three other boards will silently keep the old value.

## Decision

Board files define **substitutions only**. A single `firmware/packages/buses.yaml`
declares `i2c:` and `uart:`, built from the pin substitutions, and owns the
reserved IDs `i2c_bus` and `uart_radar`.

## Consequences

Easy:

- Bus configuration exists once. Frequency, timeout and baud rate cannot drift
  between boards, because there is only one copy.
- **A board file becomes a pure pin table.** Reviewing one is now a single
  question — "is every pin number right?" — which is the only question a
  reviewer of a board file is actually qualified to answer.
- Adding a board gets cheaper, which matters because new boards are the
  contribution this project most wants.
- The claim "a GPIO number appears in exactly one place" gets stronger: board
  files now contain *nothing but* that.

Hard:

- `buses.yaml` is a package every node must include, like `core.yaml`. Two
  non-optional packages slightly weakens the "packages are a menu" framing.
  Accepted, and both are named as baseline rather than optional in
  [architecture.md](../architecture.md).
- One more line in every node file.
- A board that does not define a pin the bus package references will fail
  validation. That is the intended behaviour — see
  [principle 5](../principles.md) — but the error message names the
  substitution, not the board, so it takes a moment to read.

## Alternatives rejected

**Keep buses in board files (the ADR 0003 position)** — rejected because the
drift risk grows with every board file, and board files are the artefact this
project expects to accumulate most.

**Put buses in `core.yaml`** — core is "reachability and updatability". A bus is
neither, and merging them would make core's responsibility unnameable, which is
the first step to a kitchen sink.

**One bus package per bus (`bus_i2c.yaml`, `bus_uart.yaml`)** — the option ADR
0003 rejected for adding files. Still rejected: two files to avoid one idle
peripheral. Revisit only alongside the condition below.

## Revisit if

A hardware variant ships with genuinely no I²C or no UART devices at all. At
that point splitting `buses.yaml` per bus becomes worthwhile, and the change is
mechanical.
