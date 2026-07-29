# Versioning and releasing

## Why SemVer, and what it means here

Sentinel uses **Semantic Versioning** (`MAJOR.MINOR.PATCH`), which is only
meaningful if the public API is defined. Sentinel's public API is:

1. **Home Assistant entity IDs.** Renaming one breaks a user's automations.
2. **The pin and ID contract**, plus `packages/` file paths — downstream users
   consume this repository as a remote ESPHome package.
3. **Pinout compatibility** with a released PCB revision.

| Bump | When |
| --- | --- |
| **MAJOR** | An entity ID changes or disappears. A substitution or reserved ID is renamed or removed. A package file moves. A pinout stops being compatible. |
| **MINOR** | New entities, new packages, new boards, new tuning controls. Anything additive. |
| **PATCH** | Fixes, calibration changes, documentation, dependency bumps. No interface change. |

ESPHome itself uses CalVer. Sentinel deliberately does not follow it: a date
tells a user nothing about whether upgrading will break their automations, and
that is the only question they have. SemVer answers it.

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

Downstream users consuming `packages/` remotely must pin a **tag**, not `main`.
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
