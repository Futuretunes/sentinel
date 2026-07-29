# Versioning and releasing

## Why SemVer, and what it means here

Sentinel uses **Semantic Versioning** (`MAJOR.MINOR.PATCH`), which is only
meaningful if the public API is defined. Sentinel's public API is:

1. **Consumer entity IDs** — the small set in
   [home-assistant.md](home-assistant.md#consumer-entities--what-users-automate-against).
   Renaming one breaks a user's automations.
2. **The pin and ID contract**, plus `firmware/packages/` file paths —
   downstream users consume this repository as a remote ESPHome package.
3. **Pinout compatibility** with a released PCB revision.

**Diagnostic entities are deliberately excluded.** Their IDs may change in a
minor release. Nobody's lights depend on `Uptime`, and including them would make
almost every release a major one — at which point the version number stops
carrying information, which is the only reason it exists. This was a judgement
call in the first draft; making it a rule removes an escape hatch that would
have eroded.

| Bump | When |
| --- | --- |
| **MAJOR** | A consumer entity ID changes or disappears. A substitution or reserved ID is renamed or removed. A package file moves. A pinout stops being compatible. |
| **MINOR** | New entities, new packages, new boards, new tuning controls, diagnostic renames. Anything additive to the consumer surface. |
| **PATCH** | Fixes, calibration changes, documentation, dependency bumps. No interface change. |

### Why not CalVer, given ESPHome uses it

Two reasons, and the second is the stronger one.

A date carries no information about whether upgrading will break your
automations, which is the only question a user has before flashing.

More importantly, **Sentinel's release cadence is meant to be irregular and
slow.** A room node that works needs no updates
([principle 2](principles.md)). Under CalVer, a healthy finished project
publishing `2027.3.0` and nothing since reads as abandoned. Under SemVer,
`2.1.0` reads as stable. The scheme should not punish the project for reaching
its goal.

## What is *not* versioned with the firmware

**PCB revisions** are lettered (`rev-a`, `rev-b`) on their own track. Hardware
and firmware advance at completely different rates, and folding a board respin
into a firmware major bump would make the version number lie.

Compatibility is expressed as a matrix instead:

| Firmware | ESP32-C3 SuperMini | PCB rev-a |
| --- | --- | --- |
| _unreleased_ | — | — |

Add a row per release. Never delete one — someone has that board in a wall.

## ESPHome version pinning

ESPHome ships monthly and does break things (`bme280` → `bme280_i2c` is the
canonical example). Therefore:

- Every release records the ESPHome version it was **tested** against, in the
  release notes and the changelog.
- Board files declare a `min_version`, so a too-old ESPHome fails loudly at
  validation instead of subtly at runtime.
- Upgrading the tested ESPHome version is at minimum a PATCH release with a
  full Tier 3 smoke test. It is not a silent dependency bump.

Downstream users consuming `firmware/packages/` remotely must pin a **tag**, not `main`.
`main` may change entity IDs between releases; a tag may not.

## Release philosophy

Release when something is worth flashing — not on a schedule. A room node that
works has no reason to receive an update, and every OTA is a small risk of
bricking something in a wall. Nightly builds and release channels are
deliberately rejected: they optimise for delivery speed, and this project should
optimise for not breaking a working house.

Every release is a full release. There are no betas, no `-rc` tags, and no
staged rollout. With one maintainer and a handful of nodes, that machinery costs
more than it protects.

## Release checklist

1. Tier 1 and Tier 2 pass in CI for every node ([testing.md](testing.md)).
2. Tier 3 smoke test run on real hardware, including an OTA from the previous
   release and a 24-hour uptime check. Record the board.
3. `CHANGELOG.md` updated. Breaking changes get their own section stating the
   old and new entity IDs, and what a user must change in Home Assistant.
4. Compatibility matrix above updated with a new row.
5. Tested ESPHome version recorded.
6. Tag `vX.Y.Z` and open a GitHub Release using the changelog entry.

## Writing release notes for a house

Assume the reader is a person with a working smart home, deciding whether to
touch it. Lead with what breaks, in their language:

> **Breaking:** `binary_sensor.sentinel_living_room_presence` is now
> `binary_sensor.sentinel_living_room_occupancy`. Update any automation
> referencing the old ID before flashing; Home Assistant will show the old
> entity as unavailable.

Not:

> Refactored presence detection entity naming for consistency.

The first sentence tells someone whether their lights will stop working. The
second does not.

## Changelog format

[Keep a Changelog](https://keepachangelog.com/) — `Added`, `Changed`,
`Deprecated`, `Removed`, `Fixed`, `Security`, plus an `Unreleased` section.
Written by hand at release time, because a human summarising a release produces
better notes than any commit-message parser.
