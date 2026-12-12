---
status: Accepted
date: 2026-12-11
boundary: shared
split: sibling-extensions
---

# ADR-2026-12-11 — A subscription limit may act on a running session, only at a safe point and only through its own runner

**Status:** Accepted 2026-12-11. The product owner ruled on the questions this
record answers:
- a tenant's subscription limit may act on a running session, as best faith;
- it acts only at a safe point, and only through the session's own runner;
- it never interrupts a running turn, and a person's stop is unchanged;
- acting by a session move waits until session moves are built.

The amendment notes listed under "Affected documents" landed with acceptance.
Nothing here is built.
**Date:** 2026-12-11
**Boundary:** shared. This file is the canonical ADR. `rensei-architecture`
carries a `status: Mirrored` stub, and the platform delta lives in its
platform-extensions companion of `ADR-2026-11-19-host-observation-contract.md`.
**Authors:** agent:claude (Opus 5.5), for the product owner

## Context

- **Today a limit gates only admission and claim.** The host observation
  contract evaluates every effect "when work is admitted, and again when a host
  claims it … never after the session starts" (G6). S7.4 adds that "a boundary
  crossed inside a running session warns and is recorded. It does not stop the
  session." A session admitted with headroom therefore runs on the login until
  it ends, however far past the tenant's guard it goes.
- **Tenants asked for the limit to hold while work runs.** A tenant that keeps
  part of an account for people (a `guardPercent` above zero) sees unattended
  work eat into that share. A tenant that refuses billing past the allowance
  sees a long session cross into it anyway.
- **The runner already sees usage while a turn runs.** Harnesses report usage
  for each model call as it completes, and providers report rate-limit state
  during a turn. The daemon already folds both into the login's observation
  between its periodic reads.
- **A safe point already exists.** The budget enforcer stops a session at the
  model-call boundary where a cap was crossed, and the `context-policy` trigger
  (`ADR-2026-12-01-session-moves-context-rollover-and-working-state.md` D1.2)
  fires only when no turn or tool call is in flight. Neither cuts a model call.
- **This is best faith, not account management.** This system does not manage
  subscriptions; the provider does. A reading may be minutes old (G7.2), and
  usage from outside this system arrives only with the next reading. A limit
  applied mid-session narrows the overrun; it never promises an account stays
  under it.

## Decision

Terms used below:

- **The login**: the `subscription-login` item the session was admitted and
  claimed on.
- **The limit**: the tenant's guard for the login (S6.1): any included window
  at or above `(100 − guardPercent)%` with a reset still ahead. With
  `guardPercent = 0` the limit is exhaustion.
- **The runner**: the session's own runner on the host that claimed it.

### D1 — A runner-raised event, `subscription-limit`

1. The runner raises `subscription-limit` when the newest reading of the login
   shows the limit reached for the tenant that claimed the session. The reading
   may come from the periodic read, an on-demand read, or a usage or rate-limit
   event the harness reported during the turn.
2. **Only the runner raises it.** No job, reaper, heartbeat handler, policy
   change or control-plane decision raises it, and nothing raises it for a
   session on another login or another host.
3. **Unknown usage never raises it.** No reading, or only a stale one, is not
   a crossing. Admission decides what unknown usage means (S5); a running
   session is never stopped for want of a reading.
4. It is raised once per window per reset, as warnings are (S7.1). A session
   that resumes after the reset may raise it again in the next window.

### D2 — The safe point

The event never interrupts a running turn. Its action takes effect at the
**next model-call boundary**: the model call in progress completes, no tool
call is in flight, and the next model call has not been sent. A harness waiting
for input is at a safe point.

- A harness that reports usage for each model call is acted on at the boundary
  after the call that showed the crossing, the same boundary the budget
  enforcer stops at.
- A harness that reports usage only at the end of a turn is acted on at that
  turn's end.
- An open interactive request is answered first, so no person is asked twice.

### D3 — The action

A new kind-1 policy field, `onLimit`, says what the event does:

| Value | Effect |
|---|---|
| `warn` (built-in default) | the session continues; the crossing is warned and recorded, as S7.4 says today |
| `wait` | the session stops for resume on its host with stop reason `allowance_wait`, and continues after the reset |
| `stop` | the session ends at the safe point with end reason `subscription_limit` |

- `wait` reuses the stop-for-resume path that `onRefusal: wait` uses
  (`ADR-2026-11-23-session-moves-and-succession.md` D7.3). A harness that is
  not resume-qualified continues `seeded_fresh` from a briefing.
- **`move` is not a value yet.** Acting by a session move waits until session
  moves are built. Adding it then adds `subscription-limit` to the closed move
  trigger list (D7 of that record, as amended).
- `onLimit` is separate from `onRefusal`. A refusal means the session cannot
  continue, so its default stops and asks. A limit means the tenant's own share
  is used up while the session could go on, so its default changes nothing.
- The runner applies the action from the applied policy of the registration
  that claimed the session (G6). Local configuration may only narrow it, in the
  narrow-only shape of `ADR-2026-06-06-two-axis-provider-model.md` D5: `stop`
  is narrower than `wait`, which is narrower than `warn`. A standalone host
  takes it from host configuration (G8).

### D4 — A person's stop is never delayed

An operator stop, a tracker stop or a workflow stop is not a limit and is not
held for a safe point: it stops the session when asked, as before. When a
person's stop and a limit action meet, the person's stop wins and the limit
action is dropped. Nothing in this record adds a wait to any stop a person
requests.

### D5 — The record

Every raised event is reported on the session with:
- the login by its tenant-visible reference;
- the window, its used share, the limit and the reset;
- the action taken and the safe point it took effect at;
- whether the reading came from a periodic read or a mid-turn event.

The report names no other tenant and carries no other tenant's policy (G7).

### D6 — Tenants sharing a host

Each tenant's limit and action govern only that tenant's sessions (S6.4). Two
tenants' sessions on one login may see the same reading and act differently:
one continues, the other waits. No tenant learns the other's choice.

### D7 — What this amends

- **G6.** Effects are still evaluated at admission and claim only. One event
  is evaluated after the session starts: `subscription-limit`, by the
  session's own runner, acting only at a safe point. A policy change or an
  observation still never stops, pauses or preempts running work by itself.
- **S4.** `onLimit` joins the policy fields, built-in default `warn`.
- **S7.4.** A boundary crossed inside a running session warns and is recorded.
  It stops or pauses the session only through `subscription-limit`, at a safe
  point, when the tenant chose `wait` or `stop`.
- **Session moves, D7.1.** A guard still never starts a move. The limit may
  stop or pause a session through `subscription-limit`; it moves none until
  `move` exists.

## Consequences

### Positive

- A tenant's limit holds while work runs, to within one model call and the age
  of the reading.
- Nothing changes until a tenant chooses `wait` or `stop`: the default is
  today's warning.
- The event follows the shape the corpus already uses for a running session:
  raised by the runner, acted on at a safe point, never by a job.

### Negative

- **Best faith only.** A reading minutes old, or usage from outside this
  system, lets a session run past the limit until the next reading. The
  record says which reading triggered the action, so the overrun is visible.
- A `stop` loses whatever the session had not delivered. `wait` keeps the work
  but holds the host's slot only as long as the stop-for-resume path does.
- A harness that reports usage only at turn end overruns by up to a turn.

### Risks

- **An older daemon ignores `onLimit`.** Its sessions keep today's behaviour
  (warn and record). A control plane must not present `wait` or `stop` as in
  force on a host that has not reported support for it.
- **A wrong reading stops healthy work.** A provider event misread as a
  crossing stops a session the tenant meant to keep. D1.3 limits this to real
  readings, and D5 makes every action traceable to its reading.

## Alternatives considered

- **Keep G6 and S7.4 as written (warn and record only).** Rejected by the
  product owner: the limit would hold only at admission.
- **Let a control-plane job stop sessions when a heartbeat shows the crossing.**
  Rejected. It acts at an arbitrary point, may cut a model call, and breaks
  G6's rule that no job stops running work.
- **Stop immediately at the crossing.** Rejected. It cuts a model call and a
  tool call in flight, and wastes the call that was already paid for.
- **One field shared with `onRefusal`.** Rejected. The two events need
  different defaults: a refusal cannot continue, a limit can.
- **`move` now.** Deferred until session moves are built.

## Affected documents

These notes landed with acceptance:

- `ADR-2026-11-19-host-observation-contract.md`: amendment notes on G6, S4 and
  S7.
- `ADR-2026-11-23-session-moves-and-succession.md`: an amendment note on D7.1.

No `BOUNDARY-SYNC` region changes.

## Affected work items

This corpus carries no tracker identifiers. The platform corpus's companion
carries the control-plane delta. By shape, the work is:

- **The daemon:** decode and persist `onLimit` with the applied policy;
  evaluate the limit on each reading of a login with a running session; raise
  `subscription-limit` and apply the action at the next safe point; report the
  event (D5) and support for the field.
- **The runner:** expose the model-call boundary to the action, as the budget
  enforcer already uses it.

## Implementation notes

- Implementation pending.
