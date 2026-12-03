---
status: Accepted
date: 2026-12-03
boundary: shared
split: sibling-extensions
---

# ADR-2026-12-03 — The usage read interval of the Antigravity sign-in travels on the policy push

**Status:** Accepted 2026-12-03 as a maintainer decision that applies rules the
contract already carries: local configuration may only narrow a pushed policy
(`ADR-2026-11-19-host-observation-contract.md` G6, in the narrow-only shape of
`ADR-2026-06-06-two-axis-provider-model.md` D5), a registration that never
received a push passes through (G6), tenants sharing a host share observations
of a host-independent subject but never configuration (G5.1, G7), and a host
with no control plane works alone (G8). The amendment notes listed under
"Affected documents" landed with acceptance. Nothing here is built.
**Date:** 2026-12-03
**Boundary:** shared. This file is the canonical ADR. `rensei-architecture`
carries a `status: Mirrored` stub, and the platform delta lives in its
platform-extensions companion of `ADR-2026-11-19-host-observation-contract.md`.
**Authors:** agent:claude (Opus 5.5), for the maintainers

## Context

- **The read frequency is a visible tenant setting.**
  `ADR-2026-12-02-antigravity-harness-over-acp.md` D3.2 makes the frequency of
  the Antigravity sign-in and usage read a visible setting whose default is on
  demand and at session start, with no periodic reading. A tenant that changes
  the setting expects the hosts it governs to follow it.
- **Today the daemon takes the interval only from host configuration.** The
  host value `harness.antigravity.usageReadIntervalSeconds` is the only input:
  absent or `0` means no periodic read, and otherwise it is at least 300
  seconds. The policy push of `011-local-daemon-fleet.md`
  (`observations.policy`) carries no such field, so a tenant's setting has no
  path to the host.
- **The sign-in is one account per host.** The program signs in once on the
  host, and every registration on that host that uses the item reads the same
  account through the same program. A schedule is therefore a fact of the host,
  not of a tenant.

## Decision

The policy item of the Antigravity sign-in gains one field,
`usageReadIntervalSeconds`, and the daemon computes one interval for the host
from the pushed values and the host value. Terms used below:

- **The item**: the observed item (kind `subscription-login`, slot default,
  harness `antigravity`).
- **The host value** `H`: `harness.antigravity.usageReadIntervalSeconds` in the
  host configuration.
- **A governed registration**: a registration that has an applied
  `observations.policy` push (the last one is persisted, G6). A registration
  that never received one is **never-governed**.
- **An enabling registration**: a governed registration whose applied policy
  has the item enabled.

### D1 — The field

The policy item for the item may carry `usageReadIntervalSeconds` (integer).
It asks the daemon for a periodic sign-in and usage read at that interval.
Absent or `0` means the tenant states no interval. The field has no meaning on
any other policy item; a daemon ignores it there.

### D2 — Range

Valid values are `0`, or `300` up to the daemon's maximum: the same bounds as
the host value. A value outside the range is never rounded: the daemon treats
it as absent for that item, logs it, and applies the rest of the push. (A push
replaces the registration's whole policy, so refusing the push would leave an
older policy in force.)

### D3 — A disabled item contributes nothing

A control plane sends no interval for an item its tenant has disabled, and a
daemon ignores one that arrives on a disabled item.

### D4 — Several tenants on one host

The sign-in is one account on the host, so the schedule is a host fact and
cannot be per tenant. The **pushed interval** `P` is the longest valid non-zero
interval among the enabling registrations. If none states one, there is no
pushed interval.

**What this means for G7.** G7.1 says one tenant's policy never gates another
tenant's dispatch. This rule gates no dispatch: it changes no viability,
selection, preference or warning. It does have an effect across tenants: one
tenant's longer interval makes the shared reading older for every other tenant
on that host. That is accepted, for three reasons. There is one account and
one program on the host, so a per-tenant schedule would read the same account
several times over. The read rate is kept conservative on purpose (D3.2 of the
2026-12-02 record). And G7.2 already accepts that a shared reading may be one
refresh interval old. No tenant learns another tenant's value from this rule
(D9).

### D5 — The host can slow the read or switch it off, never speed it up

- host key absent: no local opinion; `P` applies;
- host key written as `0`: no periodic read;
- `H` of 300 or more: the interval is the longer of `P` and `H`.

### D6 — No pushed interval

- **Every registration governed:** no periodic read. The host value alone does
  not start one.
- **No registration at all, or at least one never-governed registration:** the
  host value is the only authority, as before this amendment (absent or `0`:
  none; 300 or more: `H`). This is standalone behaviour (G8) and the
  never-governed pass-through of `011`.

### D7 — Persistence

The field is part of the persisted last-applied policy of a registration.
After a restart the daemon computes the interval from the persisted policies;
it does not wait for a new push.

### D8 — Bounds that do not change

- The floor is 300 seconds whatever is sent.
- At most one program start per five minutes across all triggers.
- A refused account is never read again without a local retry.
- Where reads are disabled (host configuration, or every registration governed
  and none enabling), there is no periodic read whatever the interval.
- A change of the interval in force applies from the next scheduled read and
  never causes a read by itself.

### D9 — Reporting

The daemon's local observation listing reports, for the item, the interval in
force in seconds (`0`: no periodic read) and its source:

- `policy`: a pushed value decided;
- `host`: the host value decided, including an explicit `0` and a host value
  longer than the pushed one;
- empty: nobody asked for one.

It never names a tenant. A control plane is not told the interval in force and
must not present one as in force.

### D10 — Compatibility

A daemon older than this amendment ignores the field and keeps the host value.
A daemon with this amendment and no push behaves as before on a standalone or
never-governed host.

## Consequences

### Positive

- A tenant's visible read-frequency setting reaches the hosts it governs,
  through the push that already carries the item's policy, is already persisted
  per registration and is already re-pushed on registration.
- The host keeps the last word in one direction only: it can slow the read or
  switch it off, never speed it up, as G6 already requires of local policy.
- Standalone and never-governed hosts behave exactly as before.

### Negative

- **A behaviour change on governed hosts.** On a host where every registration
  is governed, a host value alone no longer starts a periodic read (D6). Before
  this amendment it did. An operator who set the host value and joined the host
  to a tenant's pool must now have the tenant ask for an interval, or the host
  reads only on demand and at session start. Reads on demand and at session
  start are unchanged.
- One tenant's longer interval makes the shared reading older for the other
  tenants on the host (D4).
- A control plane cannot show the interval in force, only the value it sent
  (D9).

### Risks

- **An older daemon ignores the field** (D10). A tenant's setting then has no
  effect on that host, and nothing tells the tenant. D9 is the control: a
  control plane never presents the value it sent as the one in force.
- **Scheduled reading by a third-party tool is still unverified** (the open
  item of `ADR-2026-12-02-antigravity-harness-over-acp.md`). This record does
  not settle that question. It decides who may ask for a periodic read and how
  the asks combine; the floor and the program-start bound of D8 are unchanged.

## Alternatives considered

- **A separate host-mutation operation for the interval.** Rejected. The
  interval is policy of the item, and the policy push already has persistence,
  re-push on registration and the ever-governed and never-governed rules. A
  second operation would need all of these again.
- **A per-tenant schedule.** Rejected. The sign-in is one account and one
  program on the host, so a schedule per tenant would read the same account
  once per tenant and break the conservative read rate.
- **Rounding an out-of-range value up to the floor.** Rejected. It would
  silently run a schedule the tenant did not ask for. The value is treated as
  absent and logged (D2).
- **Refusing the whole push when the value is out of range.** Rejected. A push
  replaces the registration's whole policy, so a refusal would leave an older
  policy in force for every item (D2).

## Affected documents

These notes landed with acceptance:

- `ADR-2026-11-19-host-observation-contract.md`: an amendment note on S4 (the
  new field) and on G7 (the cross-tenant effect of D4).
- `011-local-daemon-fleet.md`: an amendment note on the `observations.policy`
  bullet of § "Host observations".
- `ADR-2026-12-02-antigravity-harness-over-acp.md`: an amendment note on its
  open item (usage reading frequency), which stays open.

No `BOUNDARY-SYNC` region changes.

## Affected work items

This corpus carries no tracker identifiers. The platform corpus's companion
carries the control-plane delta. By shape, the work is:

- **The daemon:** decode and persist the field, compute the interval (D4 to
  D8), and report it locally (D9).
- **The client:** show the interval in force and its source in the local
  observation listing.

## Implementation notes

- Implementation pending.
- The daemon decodes `usageReadIntervalSeconds` on the item's policy item of
  each `observations.policy` push, persists it with the last-applied policy of
  the registration, computes the interval from the persisted policies and the
  host value at boot and after every push, and reports the interval in force
  and its source on its local observation listing.
- The client (`donmai host observations`) shows the interval in force and its
  source for the item. It never shows a tenant.
