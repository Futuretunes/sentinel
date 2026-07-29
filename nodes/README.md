# nodes/

One file per physical device. These are the files you pass to `esphome run`.

A node file is thin and staying thin is the point. It sets substitutions and
lists packages — roughly thirty lines. Reading one should tell you everything
about that device without opening anything else.

```
substitutions:   node_name, node_friendly_name, room
packages:        one board file + the packages this device actually has
```

## Naming

`kebab-case.yaml`, and **the filename equals `node_name`**, which is the
device's hostname:

```
sentinel-dev.yaml          → sentinel-dev.local
sentinel-living-room.yaml  → sentinel-living-room.local
```

Underscores are not valid in hostnames, which is why nodes use kebab-case while
packages and boards use snake_case. Keeping filename and hostname identical means
you never have to look up which file flashes which device.

## Nodes committed here are examples

`sentinel-dev.yaml` is the development node and doubles as the primary CI
fixture. One representative room node shows the intended shape.

**Your own rooms do not belong here.** Keep your node files in your own Home
Assistant configuration and consume Sentinel as a remote ESPHome package pinned
to a release tag — see the [README](../README.md#using-sentinel-in-your-own-home-assistant-setup).
No fork required, and upgrades stay a one-line change.

## Overrides

A node may override any substitution a package or board defines; substitutions in
the including file win. Prefer that over `!extend`, and see
[docs/conventions.md](../docs/conventions.md#extend-and-remove) for when
`!extend` is legitimate.

If two nodes need the same override, the package needs a substitution instead.

## Every node is validated in CI

Every file here is checked by `esphome config` on every change. That is
deliberate: these files are the test fixtures for the whole package layer, which
is most of the value of committing them.
