# ADR-0004: Three layers — boards, packages, nodes

- **Status:** Accepted
- **Date:** 2026-07-30

## Context

Sentinel is intended as a reusable room-node platform: several physical nodes,
two boards, a set of optional sensors, and downstream users who want to consume
it without forking.

ESPHome supports arbitrarily nested packages, which makes it easy to build a
deep hierarchy that is very hard to read.

## Decision

Exactly three layers, matching the three things that actually vary:

| Layer | Varies with | Contains |
| --- | --- | --- |
| `boards/` | the board | pins, chip config, buses |
| `packages/` | the feature set | one functional concern per file |
| `nodes/` | the installation | substitutions and a package list |

`packages/` is flat — no subdirectories. Node files are thin, ideally around
thirty lines, and are the single place to look to know what a physical device
does.

## Consequences

Easy:

- Reading one node file tells you everything about that device.
- One functional concern per file means a change has one obvious home, and a
  PR touching one sensor touches one file.
- Flat package paths stay short, which matters because those paths become public
  API for downstream users consuming this repository over git.

Hard:

- Package lists are duplicated across similar nodes. Accepted — see
  [ADR 0006](0006-no-role-profiles-layer.md).
- Some things do not fit cleanly into one concern. `diagnostics` is a grab bag
  of uptime, RSSI and version by pragmatic choice rather than principle;
  splitting it into three files would be worse.
- Three layers means a reader must understand three ideas before contributing.
  That is the floor, not a tax — two layers cannot express board independence.

## Alternatives rejected

**Two layers (boards + nodes, no packages)** — every feature duplicated per
node. Guaranteed divergence.

**Four or more layers (adding profiles, or splitting packages into
core/features/optional)** — each layer added is another file a reader must open
to answer "what does this node do". [ADR 0006](0006-no-role-profiles-layer.md)
covers the specific case.

**Subdirectories under `packages/`** — a taxonomy for eight files, at the cost
of longer public-API paths. Revisit past roughly fifteen packages.

**One monolithic `sentinel.yaml` with everything, gated by substitutions** —
ESPHome cannot conditionally include based on a substitution, so this does not
actually work. Worth recording because it is the first thing people try.

## Revisit if

`packages/` exceeds roughly fifteen files, at which point grouping earns its
keep, or if node count grows enough that duplicated package lists become a real
maintenance cost.
