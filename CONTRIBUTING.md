# Contributing to Sentinel

Sentinel is a small project meant to last a long time. That shapes what a good
contribution looks like: readable beats clever, and a change that a stranger can
understand in two years beats one that is shorter today.

Read [docs/principles.md](docs/principles.md) and then
[docs/architecture.md](docs/architecture.md). Together they are the shortest path
to a PR that will be accepted, and most review comments are really "you have not
read those yet".

## Before you open a PR

- [ ] `esphome config` passes for **every** file in `firmware/nodes/`
- [ ] `yamllint .` is clean
- [ ] `esphome compile` passes for one node per affected board
- [ ] **No GPIO numbers outside `firmware/boards/`**
- [ ] A new pin is added to the board files whose hardware actually has it, and
      to the contract table in [docs/architecture.md](docs/architecture.md)
- [ ] New entities *have* `device_class`, `state_class` and a unit — check the
      merged `esphome config` output rather than the source, since most ESPHome
      platforms supply them and restating them is noise
- [ ] The consumer / config / diagnostic / internal tier of each new entity is
      deliberate ([docs/home-assistant.md](docs/home-assistant.md))
- [ ] Docs updated in the same PR
- [ ] Comments explain *why*; magic numbers carry a unit and a source
- [ ] The change does not violate a numbered
      [engineering principle](docs/principles.md)

## Say what you tested on

For anything touching firmware behaviour, state in the PR:

- which board you flashed, and
- what you actually observed.

"Tested" without a board name is not information. "Validated only, no hardware"
is a perfectly acceptable and useful thing to say — it tells a reviewer what
still needs checking. Claiming more than you did is the one thing that will
genuinely erode trust in this project, because the failure shows up in someone's
house.

## Scope

Small PRs, one concern each. A PR that adds a sensor and refactors the status LED
is two PRs.

Some changes need an ADR before code — adding C++ or an external component,
changing the framework, adding a layer or a build step, renaming anything in the
pin/ID contract or an entity ID. See [docs/adr/README.md](docs/adr/README.md).
"It works" does not justify any of those. Writing the ADR first is faster than
writing the code twice.

## What is welcome

**New boards.** The best kind of contribution: one file in `firmware/boards/`, one row in
[docs/parts-and-pins.md](docs/parts-and-pins.md), no changes anywhere else. If your board
needs a package edited, that is a bug in the pin contract and worth reporting on
its own.

**Hardware traps.** A note in `docs/parts-and-pins.md` about a pin that does not work,
a sensor that self-heats, or a clone board that behaves oddly saves the next
person an afternoon. These are small PRs with a high return.

**Documentation fixes.** Especially where a doc says something the code does not
do. Docs drifting from reality is the main way a project like this decays.

**Bug reports with logs.** `esphome logs` output plus your board and ESPHome
version. That is usually enough to find it.

## Three directories that must not become dumping grounds

Each has a hard cap, because "one more file won't hurt" is how a tidy repository
stops being one.

**`firmware/nodes/` holds exactly two node files** — `sentinel-dev.yaml` and
`sentinel-living-room.yaml` (plus the gitignored `secrets.yaml` and its
example, which ESPHome requires to live there). A PR adding your own rooms will
be declined; your house is not a fixture this project can test or maintain. Keep node files in your own
Home Assistant configuration and consume Sentinel as a remote package.

**`docs/` has a fixed table of contents** in the [README](README.md). A new
document requires saying which existing document could not hold the content.
Nine maintained documents beat twenty that nobody trusts.

**`firmware/packages/` grows only by whole responsibilities.** A package must
pass both tests in
[architecture.md](docs/architecture.md#how-big-is-a-package): something a node
can meaningfully not have, and a one-sentence responsibility with no "and".

## What will be pushed back on

Not because the ideas are bad, but because they conflict with recorded decisions
— each has an ADR explaining why, and a documented condition for revisiting:

- External components or custom C++ ([ADR 0001](docs/adr/0001-yaml-only-no-external-components.md))
- Arduino framework support ([ADR 0002](docs/adr/0002-esp-idf-framework-only.md))
- New abstraction layers, profiles, generators ([ADR 0004](docs/adr/0004-three-layer-package-model.md), [ADR 0006](docs/adr/0006-no-role-profiles-layer.md))
- Entity renames without a migration note ([ADR 0005](docs/adr/0005-semver-keyed-to-entity-ids.md))
- Logic that belongs in a Home Assistant automation ([docs/architecture.md](docs/architecture.md#where-logic-belongs), [principle 7](docs/principles.md))
- Support for hardware not on the roadmap. Sentinel is a room node, not a
  framework. Forking for a different device is a reasonable thing to do.

If you think a recorded decision is wrong, argue with the ADR. Every one names
the condition that would change the answer — if you can show that condition is
met, that is a strong case and the decision will be revisited.

## Commits

Imperative, scoped, under ~72 characters:

```
presence: hold occupancy for 30s after last radar detection
boards: add ESP32-C6 rev-a pin map
```

No commit linting, no Conventional Commits, no DCO, no CLA. The changelog is
written by hand at release time by someone who understands the change.

## Code of conduct

Be decent. There is no separate document because there is no need for one yet;
if that changes, one will be added.
