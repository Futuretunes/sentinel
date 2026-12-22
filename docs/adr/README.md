# Architecture Decision Records

An ADR records a decision that was expensive to make and would be expensive to
reverse — so that in two years nobody has to reconstruct the reasoning, and
nobody re-litigates it from scratch.

> **Since the Sentinel Core redesign:** where an ADR contradicts
> [ARCHITECTURE.md](../ARCHITECTURE.md), that document wins and the ADR is due
> for supersession. This applies to 0001 and 0005. The
> [open decisions](../ARCHITECTURE.md#open-decisions) have no ADR yet. Older
> ADRs that link to `architecture.md` mean the previous document, kept in git at
> commit `740f948`.

## When to write one

Write an ADR when:

- reversing the decision would mean touching many files or reflashing devices;
- you rejected a reasonable alternative, and the rejection is not obvious;
- someone will eventually ask "why don't we just...".

Do **not** write one for: adding a sensor, picking a pin, choosing a filter, or
anything a code comment can carry. ADRs stop being read the moment they become
routine paperwork.

As a rough calibration: a project this size should accumulate a handful per
year, not one per pull request.

## Rules

- One file per decision: `NNNN-short-kebab-title.md`, numbered sequentially.
- Keep it to one page. If it needs more, the decision is not yet made.
- **The body of an ADR is never rewritten.** Not the decision, not the
  reasoning, not the consequences. The record of what you believed at the time
  is the entire value; editing it destroys exactly the thing you came for.
- Status is one of `Proposed`, `Accepted`, `Superseded by ADR-NNNN`,
  `Rejected`.
- Rejected proposals are worth keeping. "We considered it and said no" is more
  useful than silence.

### Changing an ADR without rewriting it

Two mechanisms, both additive:

**Partial supersession.** When only part of a decision changes, write a new ADR
that says which part it replaces, and amend the old ADR's *status line* to point
forward. The status line is metadata, not reasoning, so touching it is allowed.
[ADR 0003](0003-board-abstraction-via-substitutions.md) and
[ADR 0007](0007-buses-move-out-of-board-files.md) are the worked example: bus
ownership moved, the substitution contract did not.

**Review notes.** Append a dated `## Review note — YYYY-MM-DD` section stating
what did not survive and why. Never touch the text above it. This is the right
tool when the original reasoning rested on a premise that turned out to be
false — the mistaken premise is worth preserving, because whoever makes the next
decision needs to know it is a mistake people make here.

Start from [`0000-adr-template.md`](0000-adr-template.md).

No tooling. `cp` and a text editor are sufficient, and a tool would be one more
thing to install before you can think.

## Index

| # | Decision | Status |
| --- | --- | --- |
| [0001](0001-yaml-only-no-external-components.md) | ESPHome YAML only; no external or custom C++ components | Accepted |
| [0002](0002-esp-idf-framework-only.md) | ESP-IDF is the only framework | Accepted |
| [0003](0003-board-abstraction-via-substitutions.md) | Board abstraction is a substitution contract, not a code layer | Accepted |
| [0004](0004-three-layer-package-model.md) | Three layers: boards, packages, nodes | Accepted |
| [0005](0005-semver-keyed-to-entity-ids.md) | SemVer, with the public API defined as HA entity IDs | Accepted, narrowed |
| [0006](0006-no-role-profiles-layer.md) | No profiles/roles layer | Rejected |
| [0007](0007-buses-move-out-of-board-files.md) | Buses move out of board files into a package | Accepted |
| [0008](0008-peripherals-own-their-own-configuration.md) | Peripherals own their own configuration | Accepted |

Three of these carry review notes from the first architecture review, which is
the process working rather than a sign it failed. A decision that survives a
hostile read unchanged is worth more afterwards; one that does not should leave a
trail showing why.
