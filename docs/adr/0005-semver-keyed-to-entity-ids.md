# ADR-0005: SemVer, with the public API defined as Home Assistant entity IDs

- **Status:** Accepted
- **Date:** 2026-07-30

## Context

Sentinel needs a version scheme. ESPHome itself uses CalVer (`2026.7.0`), so
matching it would be a defensible default.

The people affected by a Sentinel release are running a working smart home. The
only question they have before flashing is: *will this break my automations?*

Automations break when entity IDs change. They also break, less visibly, when
long-term statistics restart because a `state_class` changed or an entity was
recreated under a new ID.

## Decision

Semantic Versioning, with the public API stated explicitly:

1. Home Assistant entity IDs.
2. The pin/ID substitution contract and `firmware/packages/` file paths.
3. Pinout compatibility with a released PCB revision.

MAJOR for any change to those. MINOR for additive changes. PATCH for everything
else. PCB revisions are lettered separately and tracked in a compatibility
matrix. Full rules in [releasing.md](../releasing.md).

## Consequences

Easy:

- The version number answers the only question users have.
- Naming an entity ID as public API forces the discipline that protects it.
  Careless renames become visibly expensive, which is the point.
- Downstream users consuming `firmware/packages/` remotely can pin a tag with confidence
  about what a minor bump means.

Hard:

- Entity IDs become genuinely hard to change. Fixing a badly-chosen name costs a
  major release and a migration note. This is the intended trade, but it means
  entity naming deserves real care the first time — hence the emphasis in
  [home-assistant.md](../home-assistant.md).
- Major versions will be rarer than the code churn suggests, so the version
  number will not track "how much has changed". That is fine; it is not what it
  is for.
- Requires judgement about what counts as breaking. A diagnostic entity's ID is
  technically public API; in practice nobody automates on `Uptime`. Documented
  as a judgement call rather than pretending a rule covers it.

## Alternatives rejected

**CalVer, matching ESPHome** — a date carries no information about breakage. It
would also invite confusion between the Sentinel version and the ESPHome version
it was tested against, which are separate facts users need.

**No versioning; users track `main`** — the honest hobby-project answer, and
workable for one maintainer. Rejected because the stated goal is a reusable
platform, and remote-package consumers need something to pin.

**Version the firmware and the hardware together** — makes the number lie. A
board respin is not a firmware change and vice versa.

## Revisit if

Nothing foreseeable. If the entity surface ever needs a wholesale rename, that
is a major release, not a reason to change schemes.

---

## Review note — 2026-07-30

Appended after the first architecture review. The original text above is
unchanged.

Item 1 of the public API — "Home Assistant entity IDs" — was too broad, and the
"Hard" section conceded as much by calling diagnostic entities a judgement call.
A rule with a judgement-call exemption is a rule that erodes.

The API is now **consumer entity IDs only**. Diagnostic entity IDs may change in
a minor release. This makes MAJOR rare enough to carry information, which was
the entire point of choosing SemVer over CalVer, and it is honest: nobody
automates on `Uptime`. See [releasing.md](../releasing.md).
