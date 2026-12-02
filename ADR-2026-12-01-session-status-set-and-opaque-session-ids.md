---
status: Accepted
date: 2026-12-01
boundary: shared
split: sibling-extensions
---

# ADR-2026-12-01 — One session status set and opaque session ids for open clients

**Status:** Accepted 2026-12-02 by the product owner. Nothing here is built.
**Date:** 2026-12-01
**Boundary:** shared. This record covers only what the open binary sees: the session
status values a composing control plane reports to the open client, and the shape of
the session ids it carries. The control plane's storage merge, migration and
routes are in the platform corpus's companion record.
**Authors:** agent:claude (Opus 5.5)
**Decided by:** the product owner, 2026-12-02.

## Context

A composing control plane is merging its stored session records into one record, with
one session id and one status set. The open binary sees two parts of that change.

- **Status values.** The open client package declares session status constants
  (`donmai:afclient/types.go:13-24`, `donmai:afclient/session_status.go:5-6`), and the
  open `agent` command branches on them to decide whether a session is active
  (`donmai:afcli/agent.go:123`). Its detail timeline branches on them too
  (`donmai:internal/views/detail/timeline.go:108,122`). If a control plane reports a value
  outside that list, the open binary misclassifies the session.
- **Ids.** The daemon carries the session id it is given and does not mint one
  (`donmai:daemon/poll.go:47`, `donmai:daemon/types.go:129`). Shim identity requires
  only that the id be non-empty, at most 256 bytes, and free of `/`, `\` and NUL
  (`donmai:sessionshim/identity.go:18-54`). Nothing in the open daemon parses an id's
  shape.

`014-tui-operator-surfaces.md` already gives unknown states a fallback rendering.

## Decision

### D1. Session ids are opaque

1. Every session has one id. Open code never classifies, parses or validates an id
   by shape beyond the shim rule above.
2. A control plane sends only ids that are non-empty ASCII, at most 256 bytes, and
   free of `/`, `\` and NUL. Ids may come in several historical shapes. A new id
   may carry a kind prefix (for a session, `ses_`) and a body from the control
   plane's one id generator; clients must not rely on either.
3. A control plane resolves its own older identifiers (aliases) itself. It never
   sends an alias where a session id is expected.

### D2. The status set a control plane reports

This D2 is the single definition of the session status enum. A composing control
plane's public session contract, its presentation rules and its outcome record
reference it rather than defining their own list. The status and its reason are
stored on the session record, not computed at the boundary.

| Status | Meaning | Terminal |
|---|---|---|
| `queued` | Admitted; waiting for shared capacity, a limit granted to its owner, a provider login's usage limit or a schedule | no |
| `starting` | A host holds it; the cell is being prepared and the agent spawned | no |
| `running` | The agent or the workflow is advancing | no |
| `waiting` | Parked on something outside itself (approval, question, gate, child, event, timer), or paused by a person | no |
| `stalled` | Involuntary and recoverable: no progress past its threshold, or the host is not reachable | no |
| `completed` | Ended normally. Whether the work was accepted is a separate outcome, not the status | yes |
| `failed` | Ended by a fault: an error, a lost host, a provider refusal, a failed admission | yes |
| `stopped` | Ended deliberately: by a person, an agent, a move or a configured limit | yes |

**Reasons.** `statusReason` is drawn from a closed set per status. Values are added,
never renamed. It is required on `failed` and `stopped` and optional elsewhere.

| Status | `statusReason` values |
|---|---|
| `queued` | `capacity`, `entitlement`, `quota`, `schedule` |
| `starting` | `claimed`, `adapting`, `spawn_authorized`, `provisioning` |
| `running` | `finalizing`, `stopping` |
| `waiting` | `approval`, `question`, `gate`, `child`, `event`, `timer`, `paused` |
| `stalled` | `host_holding`, `host_not_holding`, `host_unreachable` |
| `completed` | none |
| `failed` | `error`, `host_lost`, `host_restart`, `provider_refused`, `admission` |
| `stopped` | `user`, `agent`, `moved`, `limit`, `policy` |

`limit` carries `limitKind` ∈ `duration`, `budget`, `tokens`, `children`,
`allowance`, `queue_wait`. A `limit` or `policy` stop may carry the control plane's
typed refusal as detail; this record does not define that object. A move or stop
that is requested but not finished shows as the current status with reason
`stopping`.

**A start that waits is a session; a refusal creates none.**

1. A control plane returns its typed refusal only when no session is created. A
   refused request has no status and no reason.
2. When admission defers a start, a session is created in `queued` and the caller
   gets its id and a queue position. The reason names what binds: `entitlement`
   (the start waits because a limit granted to its owner is reached), `capacity`
   (the operator's shared capacity is full). `quota` means a provider login's own
   usage limit, and `schedule` a planned start time.
3. A queued session still waiting when its maximum wait passes ends `stopped`,
   reason `limit`, `limitKind` `queue_wait`, and records the refusal it would have
   received at admission.

**Transitions.** A session is created in `queued`. No other move is allowed.

| From | To |
|---|---|
| `queued` | `starting`; `running` (no host needed); `waiting`; `failed`; `stopped` |
| `starting` | `running`; `queued` (claim released); `stalled`; `failed`; `stopped` |
| `running` | `waiting`; `stalled`; `completed`; `failed`; `stopped` |
| `waiting` | `running`; `queued` (the next step needs a host); `failed`; `stopped` |
| `stalled` | `running` (recovered); `queued` (resume or restart as a new incarnation); `failed`; `stopped` |
| `completed`, `failed`, `stopped` | `queued` only through an explicit reopen; the earlier end stays in the event history |

**Mapping from values open clients know today.** `pending`, `queued` and `parked`
become `queued` (`parked` with reason `quota`); `starting` stays; `working` becomes `running`; `completed`,
`failed` and `stopped` stay; `timed_out` becomes `stopped` with reason `limit` and
`limitKind` `duration`.

`stalled`, and `paused` used only as a reason for a deliberate act, follow D3 of the
Proposed `ADR-2026-10-08-session-state-vocabulary-and-recovery-migration.md`.

### D3. Clients tolerate what they do not know

An unknown status is treated as non-terminal and rendered with the neutral fallback
from `014`. An unknown reason is shown as given. A decoder never fails on either.

### D4. Release order

The open client release that decodes the eight values, the reasons and the tolerance
rule ships before any control plane emits them. The closed composing binary moves
in lock-step.

### D5. Out of scope

The local daemon's own session states (`daemon/types.go:108-116`), the local daemon
API and the worker wire are unchanged. Whether the daemon's local states adopt this
set is left to the session vocabulary record.

## Consequences

### Positive

- One status set across every client of a control plane, with typed reasons
  instead of extra statuses.
- The open binary stops depending on id shapes, so a control plane can change its
  id format without an open release.

### Negative

- One open client release is needed before the control plane switches its
  published values.

### Risks

- A client that keeps a local copy of the old list misreads `running`, `waiting`
  or `stalled` as inactive. Mitigation: D3, and the release order in D4.

## Alternatives considered

- **Keep the open client's list and let the control plane map onto it forever.**
  Rejected: `working`, `parked` and `timed_out` describe one control plane's
  internals, and the list has no state for a workflow that is waiting.
- **Import the status type from the control plane.** Rejected: the open binary must
  build and run without it (`001`, boundary rule 4).

## Affected documents

Both edits landed in the accepting commit.

- `001-layered-execution-model.md` Layer 3: one sentence stating that session ids
  are opaque to every open component (D1).
- `014-tui-operator-surfaces.md`: the eight session status values, their reasons and
  the fallback for unknown values (D2, D3).

## Affected work items

None in this corpus.
