# ADR-0006: No profiles/roles layer

- **Status:** Rejected
- **Date:** 2026-07-30

Recorded as a rejected proposal so it does not have to be argued from scratch
each time someone notices the duplication.

## Context

Every node file lists the packages it includes. Two fully-populated room nodes
therefore repeat the same eight-line package list. The obvious fix is a fourth
layer:

```
profiles/full-room-node.yaml    → includes the eight standard packages
nodes/sentinel-living-room.yaml → includes the profile
```

This is a well-established pattern, and it does remove real duplication.

## Decision

**Rejected for now.** Node files list their packages directly.

## Reasoning

The duplication being removed is about eight lines per node, in a file that is
edited roughly once in its lifetime.

The cost is paid on every read. Today, opening
`nodes/sentinel-living-room.yaml` tells you exactly what that device does. With
a profile layer, it tells you the device is a "full room node" and you must open
a second file to find out what that means — and a third if profiles compose.
Readability over abstraction is a stated project principle, and this is precisely
the trade it describes.

There is also a subtler cost. A profile invites drift: someone adds a package to
the profile to serve one node, and every other node silently gains an entity.
With explicit lists, that change is visible in the diff of each affected node.

At two or three nodes, the duplication is not felt. The economics invert
somewhere around five near-identical nodes, and the pattern can be introduced
then — cheaply, because node files already name their packages explicitly.
Introducing it now is speculative; introducing it later is a small mechanical
refactor.

## Consequences of rejecting

- Adding a package to every node means editing every node file. Acceptable while
  node count is small, and it forces the author to notice each device it affects.
- Nodes can drift apart unintentionally, since nothing enforces a standard set.
  Mitigated by CI validating every node file, so a broken one fails loudly.

## Revisit if

There are five or more nodes with identical package lists, **and** a package has
been added to all of them at least once. Two conditions, because the first alone
is not evidence of pain.
