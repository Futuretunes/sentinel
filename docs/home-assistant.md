# Home Assistant entity philosophy

Entity IDs are Sentinel's most important public interface. A user's automations,
dashboards and long-term statistics are all keyed to them. Renaming an entity
silently breaks someone's house.

This document is therefore both a design guide and a compatibility contract.

## The naming contract

```
node_name:          sentinel-living-room
node_friendly_name: Sentinel Living Room
entity name:        Temperature
entity_id:          sensor.sentinel_living_room_temperature
```

Three rules:

1. The device name carries the room. Entity names never repeat it.
2. Entity names are Title Case human words — `Occupancy`, `Illuminance`,
   `Radar Still Energy`.
3. Once released, an entity ID does not change without a major version bump and
   a migration note. See [releasing.md](releasing.md).

## Keep the entity surface small

A node with every gate-energy value from an LD2410C exposed as a normal sensor
publishes around thirty entities. That is not a feature; it is thirty rows of
noise in every entity picker in the house, forever.

Three tiers, and be honest about which one a new entity belongs in:

### Consumer entities — what users automate against

Few, stable, obvious. These are the reason the device exists.

| Entity | Type | Device class |
| --- | --- | --- |
| Occupancy | binary_sensor | `occupancy` |
| Illuminance | sensor | `illuminance` |
| Temperature | sensor | `temperature` |
| Humidity | sensor | `humidity` |
| Pressure | sensor | `pressure` |
| Status LED | light | — |

If a user has to combine two Sentinel entities in a template to get the answer
they wanted, the node should have done that work.

### Diagnostic entities — for debugging the device

Everything about the node's own health, plus raw radar internals. All carry
`entity_category: diagnostic`, which keeps them off dashboards and out of
auto-generated cards while remaining available.

Uptime, Wi-Fi signal, IP address, ESPHome version, firmware version, radar
target distance, radar still/moving energy.

### Internal values — not entities at all

Intermediate values that exist only to feed a filter or an automation get
`internal: true`. They never reach Home Assistant. Use this liberally — an
internal sensor costs nothing and an exported one costs attention.

## Mandatory attributes

Every numeric sensor sets `device_class`, `state_class` and
`unit_of_measurement`. Without `state_class` Home Assistant will not record
long-term statistics, and you only find out months later when you want a graph
of last winter.

`accuracy_decimals` should reflect the sensor, not the float. A BME280 does not
know the temperature to four decimal places; publishing them implies a
precision that does not exist and inflates the database.

## Publish rates

The default for a room node should be "as slowly as is still useful". A sensor
updating every second writes ~86 000 database rows a day per entity, for a
room whose temperature changes over minutes.

- Climate and illuminance: measure often, publish on change. `throttle` plus
  `delta` filters, or a `throttle_average`.
- Occupancy: publish immediately. This is the one signal where latency is
  visible to a human standing in a doorway.
- Diagnostics: 60 s or slower.

Getting this wrong does not break anything on day one. It degrades the
recorder database over years, which is exactly the failure mode this project
should care about.

## Controls

Tunable behaviour is exposed as Home Assistant entities with
`restore_value: true`, not as YAML constants:

| Control | Type | Why it is a control |
| --- | --- | --- |
| Presence timeout | `number` | depends on room shape and furniture |
| Radar sensitivity | `number` | depends on mounting position |
| LED brightness | `number` | depends on whether it is a bedroom |
| Buzzer enabled | `switch` | depends on whether anyone sleeps nearby |
| Identify | `button` | flash + beep, to find a node physically |

A device mounted in a wall for years must be tunable without a flash. This is
the single most valuable thing this section asks for.

`restore_value: true` means a reboot does not silently revert someone's careful
tuning back to a default that never suited their room.

## Availability

The native API connection already gives Home Assistant availability, and
ESPHome exposes a connection-status binary sensor. Do not build a heartbeat
sensor, a watchdog entity, or a "last seen" timestamp — HA does this better and
already does it.

## Automation belongs in Home Assistant

The node should not decide what a room's light level *means*. It reports lux;
HA decides that under 50 lux plus occupancy means turn on a lamp.

The exception is behaviour that must survive a network outage — the status LED
reflecting local state, the button doing something useful when the API is down.
Those are firmware. Everything else is an automation, because an automation can
be changed in a browser.

## Rejected

| Rejected | Why |
| --- | --- |
| Exposing all LD2410C gate energies as normal sensors | ~18 entities of noise. Diagnostic category, or internal. |
| On-device daily/weekly averages | Home Assistant statistics already do this, with history, and survive a reflash. |
| A `text_sensor` for every config value | Diagnostics should help you debug, not mirror the YAML. |
| MQTT discovery in parallel with the native API | Doubles the entity surface and the failure modes for no stated need. |
| Per-entity `disabled_by_default` as a tidiness tool | If an entity should be off by default, ask whether it should exist. `internal:` or diagnostic is usually the honest answer. |
