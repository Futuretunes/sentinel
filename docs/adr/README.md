# Architecture Decision Records

An ADR records a decision that was expensive to make and would be expensive to
reverse — so that in two years nobody has to reconstruct the reasoning, and
nobody re-litigates it from scratch.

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
- **Accepted ADRs are immutable.** Never edit the decision or the reasoning of
  an accepted ADR. To change course, write a new one and mark the old one
  `Superseded by ADR-NNNN`. The record of what you believed at the time is the
  entire value.
- Status is one of `Proposed`, `Accepted`, `Superseded by ADR-NNNN`,
  `Rejected`.
- Rejected proposals are worth keeping. "We considered it and said no" is more
  useful than silence.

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
| [0005](0005-semver-keyed-to-entity-ids.md) | SemVer, with the public API defined as HA entity IDs | Accepted |
| [0006](0006-no-role-profiles-layer.md) | No profiles/roles layer | Rejected |
