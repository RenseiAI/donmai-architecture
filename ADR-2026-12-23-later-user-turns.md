---
status: Accepted
boundary: shared
split: inline-addenda
date: 2026-12-23
---

# ADR-2026-12-23 — User turns after the launch

**Status:** Accepted 2026-12-23
**Date:** 2026-12-23
**Boundary:** shared (the runner contract and the heartbeat payload live here; how a
control plane queues messages and proves a sender is its own)
**Authors:** execution-layer lane

## Context

The adaptation plan (`ADR-2026-08-06-harness-adaptation-plan-and-receipt.md`) binds
the exact launch input of a session, including its user turn. A session often gets
more user turns later: a message from another agent, a recalled memory block, the
runner's own request to continue.

Some harnesses take such a turn while they run. Others, such as the Codex app-server
adapter, take it only by resuming the session. The adapter then checks the plan again,
finds another user turn than the approved one, and refuses. So the same message
reaches a session of one harness and not of another.

Messages for a headless session of such a harness are not even tried today. The runner
has no consumer for them: it leaves them unacknowledged, gets them again with every
heartbeat and reports nothing. The message expires on the server and no turn carries it.

## Decision

The plan approves the launch. A later user turn is a separate, typed input with a closed
set of kinds. It may replace the text of the user turn and nothing else.

### D1 — Kinds

| Kind | Source | State |
|---|---|---|
| `session_message` | The answer to the session's own authenticated heartbeat, with a delivery id | Accepted with this record |
| `runner_continuation` | Written by the runner: finish the work, open the pull request, wrap up | Reserved |
| `runner_retry` | Written by the runner after a provider error or a stall | Reserved |
| `host_resume` | The first turn after a stop and resume (`ADR-2026-10-07-headless-session-shim-adoption.md` D8) | Reserved |

An adapter refuses an unknown kind and a reserved one. The kinds are not part of the
plan: a worker recomputes the plan from the fields it knows, so a new field would make
older workers refuse every launch that carries it.

### D2 — The check

The adapter first verifies the approved plan against the unchanged approved input, every
field as at launch. Only then does it put the text of the later turn in the place of the
user turn. A difference in any other field is refused as before. A later turn continues
the session's own conversation, never one the session was started from.

### D3 — Delivery

1. For a harness that takes no message while it runs, the message waits for the end of
   the running turn and then starts a turn. Several may share a turn. The operator's
   messages come first, then the others; each group keeps its order.
2. A message is never acknowledged before a turn with it runs. When the server lists its
   messages (D4), it is acknowledged when that turn has ended, because a run that dies
   during the turn may lose the message with it. A turn that failed, for example on a
   provider error, does not count; the next turn of the session that ends well does, because
   it has the message in its conversation. When the server offers one message at a
   time, it is acknowledged as soon as the turn runs, because everything else waits
   behind it. Such a message is lost if the run dies during the turn.
3. A message that is not delivered is reported with a reason
   (`deadLetteredInjects`) and as a `message_delivery` notice. This covers a failed
   resume, a policy refusal, a harness that cannot resume, a wait that is too long (D4),
   and the end of the session. The reason for a delivery id never changes. If the message
   may have arrived in an earlier attempt, the reason is always `sent_not_confirmed`.
4. A run reports nothing when another run can continue its session. There are three cases:
   it lost the session to another run; it was stopped so that the session can be resumed
   (`ADR-2026-10-07-headless-session-shim-adoption.md` D8); or it failed on a refusal of
   the model provider that names a reset time (`upstreamError.resetAt` on the final
   status, always RFC 3339 in UTC). After such a refusal no message starts a turn. The
   next run is offered the messages, also one whose turn was cut off. If the server does
   not continue the session, it settles them itself and tells the senders. A refusal with
   HTTP status 429 but no readable reset time also starts no further turn. Nothing
   continues that session, so the run reports its messages. When the session itself ends
   during the turn of a message, the reason is `turn_unfinished`. The sender is then told
   that the message was delivered and that the turn did not finish, never that it was not
   delivered.
5. The runner stores the outcome by session id and delivery id, outside the run. When a
   delivered message is offered again, to the same or a later run on that host, it is
   acknowledged and starts no turn.
6. When a turn was sent and got no answer, it may have run. The runner then sends the
   message once more and tells the agent that it may be a repeat. The same applies when
   an earlier run ended before the message was settled; the stored record or `started`
   (D4) says so. If the second turn gets no answer either, the message is reported as sent
   but not confirmed. This differs from a message sent into a running turn, whose unknown
   delivery stays final.
7. A refused delivery report (HTTP 409) is not a failed heartbeat. The runner drops that
   report and refreshes again.
8. A recalled memory block starts no turn of its own. It goes out with the next message.
   If none follows until the session ends, it is reported as `session_ended`. When the
   server offers one message at a time, a memory block is reported at once as
   `no_wake_path`, so that it does not hold back the message behind it. Neither is an
   error.

### D4 — Several messages at once

A server that offers one message at a time holds every later one back until the runner
settles it, also an operator's. A runner that waits for the end of a turn therefore needs
the whole list. The heartbeat gains optional fields:

```ts
// request
maxInjects?: number         // integer >= 1: "I can hold this many and settle each alone"
ackedInjects?: string[]     // up to 128 ids, no duplicates; replaces ackedInject
startedInjects?: string[]   // up to 128 ids, no duplicates: the turn has begun

// answer
injects?: Inject[]          // every message that is not settled, in delivery order;
                            // each may carry started: true
expiredInjects?: string[]   // given up by the server
```

- **The sign.** The server puts `injects` into every 200 answer to a request with a valid
  `maxInjects`, also when it is empty or has one entry. Its presence is the only sign that
  the server supports the list. A runner never infers this from the number of messages.
  With `injects` present, `inject` is left out, and ignored if it is there.
- **The request.** The runner sends the same `maxInjects` with every heartbeat and omits
  it in the last one, when it can take nothing more. The server uses the smaller of this
  number and its own limit. The runner sends `ackedInjects` only after an answer with
  `injects`; until then it sends one `ackedInject`. An id is never in both `ackedInjects`
  and `deadLetteredInjects`. If it is, the server takes the acknowledgement and does not
  refuse the heartbeat.
- **The list.** The operator's messages come first, then other messages, the oldest first
  in each group, then at most one memory delivery. A message stays in the list until it is
  settled or expired, or the session ends. A newer one never pushes it out. A runner treats
  an id it knows as a repeat. With `refreshed: false` the list is empty and says nothing
  about messages the runner holds.
- **Started messages.** The runner names a message in `startedInjects` from the beginning
  of its turn until the server has accepted the report that settles it, and sends a
  heartbeat at once when a turn begins. It sends the field only after an answer with
  `injects`. The server reads it before it lets anything expire, and a started message no
  longer expires. An id that is settled or unknown is ignored there and does not fail the
  heartbeat. An id may be in `startedInjects` and in one of the two reports. The server
  offers a started message that is not settled with `started: true`, so that a run on
  another host knows about the earlier turn. For a started message the server takes every
  reason as `turn_unfinished`.
- **Expiry.** The runner drops a waiting message named in `expiredInjects`, starts no turn
  with it and reports nothing: the server has told the sender. The server repeats each id
  for one hour. An id in both lists is expired. If the turn is already under way, it goes
  on, and the message is acknowledged as usual; the server accepts that. A message that is
  only missing from `injects` has not expired, and the runner still delivers it.
- **The wait.** With the list, the runner sets no limit. A message waits until the running
  turn ends, the server lets it expire, or the session ends. Without the list, the runner
  gives a message up after three minutes with the reason `wait_limit`. It decides by the
  latest answer, so a server that stops listing gets the short wait.

### D5 — The sender

Each message, in `inject` and in `injects`, gains an optional object:

```ts
inject.sender?: {
  kind: 'operator' | 'agent' | 'platform' | 'user_token' | 'unknown'
  id?: string    // user id for operator and user_token, session id for agent
  name?: string  // display only, untrusted
}
```

The server sets it from the caller it authenticated. It sets `operator` only when it has
proven the person for this message; text that passed through an agent carries that
agent's kind. `user_token` means that a person's token was used, not that the person
wrote the text.

The runner heads each message with its sender and quotes its text line by line. Every
mandatory line break of Unicode (LF, VT, FF, CR, NEL, U+2028, U+2029) starts a new quoted
line. Every other control character except tab is removed. The sender's name follows the
same rule and stays on one line. The server creates the delivery id, never the sender. An
id with other characters than letters, digits and `-_.:` is quoted like a name. So no text
can pass for the heading of another message.

Only `operator` is presented as an instruction. A missing or unrecognised kind is
presented as a message from another agent. No message can approve anything or widen the
session's access.

### D6 — Policy, budget and end

A later turn can cost money. The provider policy switch `wake_inject` decides whether it
may start, also for a message from the operator. The session's token and duration caps
hold for it, and none starts once a cap or the agent's own refusal has ended the work.

The runner counts the turns that messages started and sets no limit of its own for them.
A control plane can show the number and apply a limit that people set.

### D7 — Record

The runner records each message of a later turn as a notice with the code `user_turn`:
`kind`, `deliveryId`, `textSha256`, `outcome`, `mayRepeat`, and `messageTurn`, the number
of the turn among those that messages started in this run. Messages that share a turn have
the same number. It never records the text.

The final status of a run carries the total as `messageTurns`, apart from
`turnContinuations`. A session that continued in another run has one number per run.

## Consequences

### Positive

- A message reaches a session whichever harness runs it, or its sender learns why not.
- The approved launch is still checked in full.

### Negative

- A message can wait as long as the running turn.
- With a server that offers one message at a time, a message that arrives more than three
  minutes before the end of a turn is not delivered. Its sender is told.
- With the list, a server learns of a delivery only when the turn has ended.

### Risks

- The check runs in the runner's own process. It prevents mistakes and drift, not a
  compromised runner.
- The stored outcome stays on its host. When a session continues on another host and the
  acknowledgement was lost, the message can be delivered a second time. The agent is told
  that it may be a repeat only if the server sends `started`.
- Two agents can keep each other's sessions running by answering each other. Until a
  control plane limits `messageTurns`, only the sessions' budgets and duration limits end
  that.
- A used-up quota whose reset time cannot be read ends the session and its waiting
  messages, although the provider would accept requests again later.
- The stop for a resume (D3.4) does not exist in the runner yet. Until it does, and
  reports nothing, a run that is stopped reports its waiting messages as `session_ended`,
  and the next run will not deliver them.

### Mixed versions

The plan does not change. An older daemon works with a new worker. An older worker refuses
later turns and leaves messages unacknowledged, as today. A server without `sender` is
safe: nothing it sends is presented as the operator's. A server that does not know
`maxInjects` ignores it and offers one message at a time, and the runner uses the short
wait. A server that lists its messages but does not know `startedInjects` ignores it and
sends no `started`. A message can then expire during its turn, and its sender is told that
it was not delivered although the agent has read it. The runner still acknowledges it.
Such a server also shows `turn_unfinished` like any other reason. An older runner does
not send `maxInjects` and gets `inject` as before.

The server must accept an acknowledgement for a delivery that it has already settled as
delivered. It must also settle the open messages of a session that failed with a reset time
and is not continued (D3.4), because the runner reports nothing then and nobody else tells
the sender. A runner that uses this record is released only after both of these, the list,
`startedInjects` and `sender` are available.

## Alternatives considered

- **List the allowed kinds in the plan.** This would allow limits per session, but older
  workers would refuse the launch, and `wake_inject` already switches later turns off.
- **Acknowledge on receipt and report failures later.** A run that dies in between loses
  the message without a report.
- **Send input into the running turn.** The Codex app-server lists `turn/steer` in the
  schema of version 0.179.0. It would end the wait. It is a later step: the adapter has
  to detect the method per version, and its behaviour at the end of a turn is not yet
  tested.

## Affected documents

Edited in the accepting commit:

- `ADR-2026-08-06-harness-adaptation-plan-and-receipt.md` — D5, a note that the plan
  covers the launch and points here
- `ADR-2026-10-07-headless-session-shim-adoption.md` — D8, the kind of the first turn
- `ADR-2026-12-02-provider-policy-launch-block.md` — D3, message turns under
  `wake_inject`, the operator's included
- `002-provider-base-contract.md` — resume and message delivery
