---
status: Accepted
date: 2026-12-01
boundary: shared
split: sibling-extensions
---

# ADR-2026-12-01 — Session moves: context rollover, the self trigger and the agent-written working state

**Status:** Accepted (2026-12-02, product-owner acceptance). The affected-document edits landed in the accepting commit. Nothing here is built yet.
**Date:** 2026-12-01
**Boundary:** shared. This file is canonical and amends the accepted
`ADR-2026-11-23-session-moves-and-succession.md` (cited as `M-Dn`). A hosted control
plane's settings, stores and pilot live in its own companion record. Written brand-neutral.
**Authors:** agent (Claude Opus 5.5), architecture lane, for the product owner.

## Decision

1. **Two new move triggers.** `context-policy`: a session whose context crosses a set
   ceiling is moved to a fresh successor at the next safe point. `self`: a session asks to
   be succeeded (the `succeed` verb of
   `ADR-2026-12-01-session-identity-and-coordination-contract.md`). A move that continues
   the same work in a fresh context is called a **rollover**. The ceiling is a visible
   setting with a default of 600,000 tokens, which an org and a project may change.
2. **The agent-written working-state summary rides in the briefing** as an attributed
   attachment beside the deterministic selection. It has a fixed, versioned shape. Its
   `constraints` are never shortened. A rollover requires a fresh summary.
3. **Rollover keeps the harness and prefers headroom.** By default the successor runs the
   same harness and model. Among the logins placement permits, it prefers the one with the
   most observed headroom. It never widens placement, and every move behaviour that touches
   a provider's terms reads a per-provider, per-harness, per-login-type switch. The
   successor keeps its role, and a change of model or provider can only narrow what it
   may do.
4. **A warm cache is a cost, never a block.** Every move proposal and move record carries
   the cache cost of the move in weighted tokens.
5. **The protocol is model-checked before more of it is built.** Section D7 lists what the
   model must prove.

## Context

The accepted move record lets only an explicit act or a provider refusal start a move
(M-D7.1), and says the briefing is "a selection, never a model-written summary" (M-D4). On
2026-11-30 the product owner ruled both open:

- "Context pressure may trigger a session move ... a ceiling crossed at a safe moment is a
  valid trigger, governed by a cascade setting."
- "The agent-written working-state summary may ride in the move briefing, as an attributed
  attachment beside the platform-built briefing."
- The ceiling is set from a pilot, "leaning bigger": hidden limits have cost many lost
  turns, with the same work repeated into the same failure. Every limit is visible and says
  why it fired.
- Rollover moves to the login with the most headroom by default, subject to a central
  registry of per-provider switches. No provider's terms are broken, and the strictest
  provider's rule is not applied to everyone.
- A warm cache is weighed as a cost and does not block a move.
- The move protocol is modelled in a model checker before more of it is built.

What the open runtime has today:

- Each harness reports context pressure as a typed `ContextUsageEvent`, `compaction` or
  `threshold`, with absent values left absent (`agent/context_usage.go:76`). Nothing acts
  on it: every harness compacts itself at its own limit.
- The Claude adapter re-injects launch context after a compaction
  (`provider/harness/claude/stophook.go:182-192`). It does not carry working state.
- No adapter is resume-qualified (`matrix/capability-matrix.json`, 15 of 15
  `resumeQualified: false`), so every move is `briefed` (M-D4).
- Usage events carry cache reads and cache writes separately (`agent/event.go:312-315`).
  The runner's token cap counts cache reads at one tenth and does not count cache writes
  (`runner/budget.go:322-330`).

Research shows why rollover is worth having. Rewriting a 900k-token context into a fresh
60k start pays back its cold first call in about two calls, while small trims rarely pay.
Compaction silently drops about a third of explicit rules at the first boundary, and "how
to work" rules more often than "what to build" (arXiv 2610.31778). A briefing that is a pure selection cannot
carry those rules; the agent that holds them can.

**Vocabulary.**

| Term | Meaning |
|---|---|
| rollover | a session move whose purpose is a fresh context, not a new host or login |
| context ceiling | the token count at which `context-policy` arms |
| working-state summary | the agent-written record of its own working state (D2); one per chain, versioned |
| safe point | the moment M-D2 step 3 already defines for a stop, plus the conditions in D1.2 |
| weighted tokens | input + output + cache write × `w` + cache read × `r`; `w` = 1 and `r` = 0.1 unless the session's configuration supplies other weights |

## D1 — The trigger list (replaces the M-D7 table)

This record is the single statement of the amended trigger list. The coordination
contract's `self` trigger is defined here, not in that record. The list stays closed:

| Trigger | Who | Notes |
|---|---|---|
| `operator` | a person with authority over the session | unchanged |
| `coordinator` | an agent principal with authority over the session | unchanged |
| `host-drain` | the host's operator, through the restart or drain preflight | unchanged |
| `provider-refusal` | the session's own runner, on the provider's typed refusal | unchanged; `onRefusal` governs it |
| `context-policy` | the session's own runner, when the context ceiling is crossed | new; fires only at a safe point, with a fresh summary (below) |
| `self` | the session's agent, through the handover verb `succeed` | new; the summary is the `succeed` call's `brief`; `succeed` is never auto-approved in a harness's automatic-approval mode |

The values keep the accepted list's spelling until a later contract change maps the
whole list.

1. **The ceiling.** A token count, compared against the input tokens of the session's
   latest call as its `ContextUsageEvent` reports them. It is a setting resolved by the
   composing control plane's settings (a System default of 600,000 tokens that an org and
   a project may change), or the local daemon's configuration, with the same default,
   when standalone. The default is a visible setting, not a value hidden in code. A level
   may also set it off. The effective value, or "off", is shown on the session with the
   level that set it. The ceiling is a count, not a
   share of the window, because the right ceiling differs by role, not by model.
2. **Safe point.** `context-policy` fires only when all of these hold:
   - M-D2 step 3's stop condition: a turn has completed and no tool call is in flight, or
     the harness is waiting for input;
   - no `interactive_request` is open, so no person is asked to answer twice (M-D9.7);
   - for a pseudo-terminal session with a person attached, the person is asked first:
     "context ceiling reached; roll over now or later". "Later" re-asks at the next safe
     point. With no answer within the reply timeout (a setting, default 15 minutes, that
     an org and a project may change; zero means do not ask), the rollover proceeds, so a
     person who is away never holds the session at the ceiling.

   A turn in progress is never cut. This keeps `ADR-2026-11-19-host-observation-contract.md`
   G6: no healthy session is preempted mid-turn.
3. **Freshness.** When the context reaches a refresh mark below the ceiling (a setting,
   expressed as a share of the ceiling), the runner asks the agent, once, to write its
   summary. It uses the harness's `steer` verb (`ADR-2026-11-20-harness-interaction-contract.md`
   D1), never a system-prompt edit. At the ceiling, a summary is fresh when this session
   wrote it after the latest ask. If it is not fresh, the runner asks once more and waits
   for the next safe point. If two safe points pass without a fresh summary, the rollover
   proceeds without one, and the briefing says that the agent wrote no summary and gives the
   age of the latest revision, if any.
4. **Same harness by default.** A `context-policy` move narrows the destination to the
   predecessor's harness and model. Placement still selects the login (D3). A setting may
   widen the default narrowing to the same provider or to anything the work may be
   dispatched to. It never reaches beyond the predecessor's permitted set (M-D6.1).
5. **No loops.** A successor whose first-turn context already exceeds half its ceiling is
   not armed for `context-policy`. It emits the notice `rollover_would_loop` instead. The
   move bound of M-D7.5 applies to both new triggers unchanged.
6. **Every outcome is typed and visible.** A fire emits a `notice` item naming the
   ceiling, the observed count, the scope that set the ceiling and the summary revision. A
   deferral emits one of `no_safe_point`, `awaiting_person`, `summary_stale`,
   `no_destination` (with each candidate's typed reason), `rollover_would_loop` or
   `move_bound_reached`. A dispatcher must not start the same work again into the same
   typed reason. The harness's own compaction stays the backstop, and is recorded as it is
   today.
7. **Other triggers.** `operator`, `coordinator` and `host-drain` moves attach the latest
   summary revision with its age, and may ask for a refresh first when the session is idle.
   A `provider-refusal` move cannot ask: the provider is refusing model calls. It attaches
   what exists.
8. **M-D7.1 is restated:** a healthy session is moved only by an explicit act, by its own
   request, or by its own context ceiling at a safe point. A guard, a warning, a policy
   change, a host observation, a heartbeat gap or elapsed time still never starts a move.

## D2 — The working-state summary (amends M-D4)

1. **Shape** (`format: working-state/v1`):

   | Section | Required | Content |
   |---|---|---|
   | `mission` | yes | what the work is for, in the agent's words |
   | `constraints` | yes | rules on how to work and what not to do; **never shortened** |
   | `now` | yes | what the agent was doing and its next step |
   | `openThreads` | no | unfinished lines of work |
   | `inFlight` | no | children, pull requests and asks outstanding, as references |
   | `decisions` | no | references to decision records, never copies |
   | `waitingOnPerson` | no | what a person has been asked and not answered |
   | `doNotRedo` | no | work already done or ruled out |
   | `keyFiles` | no | paths only |
   | `cursors` | no | named positions the agent was tracking |
   | `toolHealth` | no | tools that failed and how to work round them |

2. **Versioning.** One summary per chain. Each write is a new `revision`, an integer that
   increases along the chain, written with compare-and-set against the revision the writer
   last read. A stale write is refused with the current revision. A change to the shape
   raises `format`; readers ignore unknown sections.
3. **Attribution.** Each revision names the writing session, its harness and model, the
   time, and the record position (`structuredSeq`) at which it was written. It also says
   why it was written: `refresh-ask`, `succeed` or the agent's own checkpoint. It carries
   the digest of its bytes.
4. **Writing.** The agent writes it with the coordination contract's `record` verb (kind
   `working_state`, which writes the working-state summary, not the program log) or as
   `succeed`'s `brief`. A revision over the size bound (a setting, default 8,000 tokens,
   that an org and a project may change) is
   refused with the bound, the scope that set it and the size; it is never truncated.
5. **Place in the briefing.** The briefing (M-D4) gains one part, after Goal and before
   History:

   | Part | Content | Rule |
   |---|---|---|
   | Working state | the latest revision, marked as written by the named predecessor agent, with its age in turns | `mission`, `constraints` and `now` always included; other sections until their share of the budget is spent, then referenced |

   The rest of the briefing is unchanged. Where the summary and typed state from the record
   disagree, the briefing says the record wins.
6. **Determinism holds.** The briefing's bytes are a function of the record, the summary
   revision and the budget. The summary is written before the move, not by a model call at
   the stop. M-D4's sentence "a selection, never a model-written summary" becomes: "a
   selection, plus at most one attributed agent-written summary revision".
7. **Not a store of its own in the contract.** Standalone, the summary lives beside the
   session journal. A composing control plane keeps it in its own store and decides
   retention. A handoff record that `succeed` writes references the revision by id and
   digest rather than copying it, so the summary reaches the successor once.

## D3 — Placement at rollover (amends M-D6)

1. **Headroom preference.** Among the logins that survive permission and viability, a
   rollover orders candidates by observed allowance headroom
   (`ADR-2026-11-19-host-observation-contract.md` S5). This is a stage-4 preference under
   `ADR-2026-08-12-placement-composition-law-and-single-fallback-rule.md`: it orders and
   never gates or widens. A successor `briefed` into a fresh conversation pays a cold cache
   whichever login it lands on, so rollover is the cheapest moment to rebalance.
2. **Provider-terms switches.** A move reads the provider policy switches, keyed by
   provider, harness and login type (`subscription`, `own_key`, `metered`, `local`), with
   the states `forbidden`, `allowed_off` and `allowed_on`. The names and meanings are the
   provider policy shape's. Each switch the move reads is evaluated per candidate at
   reserve (M-D2 step 2) and again at activation (step 5) with the same predicate:

   | Switch | Governs | When its effective value is off |
   |---|---|---|
   | `cross_account_move` | a successor, or a rollover, on another login of the same provider than its predecessor's | the successor stays on the predecessor's login; other logins are excluded with `provider_policy_forbids{switch, entry}` |
   | `transcript_synthesis` | delivering the briefing as synthesized history (`SupportsHistoryImport`) in the target harness | the briefing is a context block |
   | `append`, `hook_context` | the channel that carries the briefing to the successor | the briefing is a context block in the first input |
   | `lean_profile` | a replace option the predecessor's launch carried, re-evaluated for the successor's candidate | the successor launches without it, and its receipt says so |

   A move between two logins of one provider is part of the protocol and is built. Whether
   it is allowed is `cross_account_move`: the composing control plane sets it per provider
   at System (allowed or not, and a default), and an org may change the default but never
   allow what System forbids. A move reads no keep-alive switch. No path rewrites a system prompt; that is absent by
   construction, not a switch. A switch that excludes every candidate refuses the move
   with the reason; it never relaxes. A switch flipped after the predecessor ended (step 4)
   applies to re-placement under the single fallback rule.
3. **Where the values come from.** A composing control plane supplies the switch values
   from its own policy registry. Standalone, the runtime uses the open seed of the provider
   policy shape: per provider and login type, holding only what each provider's public
   terms state. A local file may only narrow it. A user without a control plane is held to
   each provider's own rule, not the strictest one. This record carries no values of its
   own; the provider policy shape owns the seed.
4. **Consequence for `onRefusal: move`.** Where `cross_account_move` is off, a refused
   subscription login cannot move to a second subscription account of the same provider.
   It may move to another provider, or to a key or metered login where the billing
   boundary allows, or it waits.

5. **Role and trust cross the move.** A move or rollover moves one agent's session; a
   session holds one agent. The successor keeps the predecessor's role (a top-level
   session, such as the holder of a program's coordinator role, or a child) and its
   lineage. What it may do, including whether it counts as a top-level actor for high-risk
   actions, is evaluated again for the successor's own model and provider under the
   composing control plane's trust rule, and intersected with what the predecessor could
   do. A move to a different provider or model
   can therefore narrow what the session may do, never widen it. Child sessions are
   separate sessions: they are not moved with their parent, and each is moved by its own
   trigger (M-D9.5 resolves their parent through the chain).
6. **A pinned model across a move.** A successor keeps the predecessor's model pin,
   including the same-model narrowing of a rollover. A pinned model that its provider or
   the composing control plane marks Superseded keeps serving pinned work until it is
   Retired or a grace period ends, so a move or rollover during that time keeps the pin.
   Once the model is Retired, or its grace period has ended, a move or rollover does not
   carry the pin: the successor's model is resolved again from the work's own model
   setting against the models enabled for it, and D3.5 applies to the result. If nothing
   resolves, the move is refused with a typed reason before the predecessor is touched
   (M-D2), and the predecessor runs on until its provider stops serving it. The model
   lifecycle and the refusal shape belong to the composing control plane.

## D4 — Cache warmth as a move cost (extends M-D2, M-D6)

1. The predecessor's runner reports its **cache state** at the stop: cached prefix tokens
   `S_old`, whether the cache is warm (its expiry is in the future), and the weights in
   force. Standalone, this is the runner's own observation.
2. The move's **cache delta**, in weighted tokens, is
   `S_new × w − S_old × (warm ? r : w)`. `S_new` is the successor's expected first-call
   prefix: its stable prompt plus the briefing. A negative delta means the move is cheaper
   than the predecessor's next call.
3. The delta is shown on every proposal before an operator, coordinator or agent confirms
   it, recorded on the move record, and offered to ranking as a cost. It never gates. It is
   not weighed for `provider-refusal` or `host-drain`, where the move is forced.

## D5 — `succeed` is a move with trigger `self` (agrees with the coordination contract)

For a predecessor its runner controls, the move protocol's order governs, so two
sessions never write to one branch:

| `succeed` step (coordination contract D5) | Move protocol step |
|---|---|
| reserve the successor | M-D2 step 2: held successor |
| write the handoff record, with the summary by reference | before step 3 |
| stop and end the predecessor; fence its role holder generation | steps 3 and 4 |
| start the successor with continuity and point it at the handoff record | step 5 |
| hand over the role on the successor's first heartbeat | step 6, the start acknowledgement |

A failure before step 4 refuses the move, and the predecessor keeps its role. After step 4
the predecessor cannot take the role back: a successor that fails to start is placed again
by the single fallback rule, and if nothing survives the move is `stranded` (M-D2) with the
role held for the chain until a successor heartbeats or a person acts. For a predecessor no
runner controls (a session on a person's own machine), the coordination contract's saga
applies as written there.

## D6 — One session record

These amendments add no record kind. A predecessor and a successor are two sessions of
whatever single session model the composing control plane keeps. The session status set,
its reasons and the id format belong to
`ADR-2026-12-01-session-status-set-and-opaque-session-ids.md`: a moved predecessor is
`stopped` with status reason `moved`, which replaces M's "end reason `moved`" in a paired
edit. The trigger is a field of the move record. The chain is a link between sessions, not
a parent link. A chain is addressed by any of its session ids, which resolve to the live
successor (M-D9.4).

## D7 — What the protocol model must prove

The move protocol is not yet modelled. Before the build of `context-policy`, `self` or the
summary attachment, a bounded model of M-D2 with these amendments must pass these checks:

1. **One live session per chain.** A held successor is never live. Activation follows the
   predecessor's recorded end and its process-gone proof.
2. **No preemption.** `context-policy` and `self` fire only in a state where no turn or
   tool call is in flight.
3. **No widening.** A successor's candidate set is a subset of the predecessor's permitted
   set intersected with the switch set, at both evaluation points, and what the successor
   may do is a subset of what the predecessor could do (D3.5).
4. **Summary integrity.** A rollover attaches at most one revision; it is the latest at
   proposal time; compare-and-set refuses a stale write; a `context-policy` move without a
   fresh revision occurs only after the freshness rule's second missed safe point.
5. **Role safety.** At most one live role holder. A refused move leaves the predecessor
   holding. A stranded move leaves no holder active and admits no second claim.
6. **Boundedness.** No path performs more than the move bound of consecutive moves without
   a completed turn, and an armed successor never fires on its first turn.
7. **Liveness, under fair safe points.** A crossed ceiling ends in a move, a typed
   deferral, or a refused move. It never ends silently.

The model abstracts away harness internals and host process truth. A trace check ties it
to recorded move events once moves run.

## Consequences

### Positive

- Long sessions, coordinators first, stay at a bounded context instead of compacting
  repeatedly at the harness's limit.
- The successor learns how to work, not only what was done.
- Rollover becomes the routine moment to move onto a login with headroom.
- Every ceiling, deferral and terms switch is visible and typed.

### Negative

- Session identity changes at every rollover. Surfaces must follow chains, which M-D9.4
  already requires.
- The first turns after a rollover cost more and may re-read files.
- A wrong summary can mislead a successor. It is attributed, versioned and subordinate to
  the record, but it is not verified.
- An interactive session with a person attached waits for that person, up to the reply
  timeout.

### Risks

- **Rollover thrash.** Bounded by the half-ceiling arming rule, the move bound and a
  ceiling tuned from the pilot.
- **Terms drift.** A provider changes its terms. The switch set is central and flips
  without a release; the standalone default updates with the binary.
- **A summary that leaks a secret.** It is session data and is held to the same storage
  and redaction rules as the session record.

## Alternatives considered

- **Rollover as a coordinator's self-request only.** Agents rarely notice their own
  context pressure until quality has fallen, and it leaves non-coordinator sessions with
  nothing. Kept as the `self` trigger, alongside the policy trigger.
- **A ceiling as a share of the window.** A 1M window does not mean 1M is a good working
  size. A token count per setting scope lets a coordinator and a short task differ.
- **A model-written summary at the stop.** It costs a model call at the worst moment, the
  call is unavailable on a provider refusal, and it is not reproducible. The agent writes
  its own summary earlier, while it still holds the context.
- **Proxying the harness to compact on our own policy.** It breaks subscription
  conversations, thinking signatures and cache keys. Rejected for native harnesses.
- **A default ceiling hidden in code.** Hidden defaults are what the product owner ruled
  out. The default is a visible System setting, and the pilot tunes it.
- **Blocking a move while the cache is warm.** Ruled out by the product owner. The delta
  is shown and ranked instead.
- **One strict terms rule for every provider.** Ruled out by the product owner.

## Affected documents

Edited in the commit that accepted this record (2026-12-02):

- `ADR-2026-11-23-session-moves-and-succession.md`: an amendment note under the header;
  the D7 trigger table gains `context-policy` and `self` (this record is the one owner of
  that list) and D7.1 is restated; the D4 sentence and a Working state row in the briefing
  table; D6 item 8 (headroom, switches, role and trust); a forward note on the
  alternative "a model-written summary as the briefing".
- `ADR-2026-11-19-host-observation-contract.md` G6: an amendment note on the two new
  triggers and the safe-point rule.
- `ADR-2026-11-20-harness-interaction-contract.md`: an amendment note that the summary ask
  uses `steer` and that a move reads `append`, `hook_context` and `lean_profile`.
- `001-layered-execution-model.md`: a paragraph on rollover and the summary after the
  session-move paragraph.
- `002-provider-base-contract.md`: the move fixture also checks the Working state part.
- `011-local-daemon-fleet.md`: the standalone rollover settings.
- `013-orchestrator-and-governor.md`: the two triggers and their typed notices.
- `README.md` and `AGENTS.md`: the ADR index.

**Follow-up edits (owned by other records, not made here):**

- `ADR-2026-12-01-session-status-set-and-opaque-session-ids.md` renames "end reason
  `moved`" to status reason `moved` in `ADR-2026-11-23-session-moves-and-succession.md`
  (D1.1, D2 step 4, D9.2), as that record's own accepting edit.
- `ADR-2026-12-01-session-identity-and-coordination-contract.md` carries its own side:
  it cites D1 for `self`, adds `record` kind `working_state`, orders `succeed` for a
  runner-controlled predecessor as D5's table does, and holds the summary by reference.

No `BOUNDARY-SYNC` region changes.

## Affected work items

Tracked in the hosted control plane's companion record.

## Implementation notes

Order: the protocol model (D7); the summary format and `record` kind; the refresh ask on
the existing context events; then `context-policy` as a same-host, same-harness move in
the standalone runtime, after M phases 1 to 3.

## Product-owner rulings recorded

- 2026-12-01: the standalone provider-terms default is per provider, from each provider's
  public terms only ("Any of the 24 decisions I haven't called out here I agree with your
  recommendation"). D3.3 states it.
- 2026-12-02: the rollover ceiling (600,000 tokens), the summary size bound (8,000 tokens)
  and the reply timeout for an attached person are visible defaults an org and a project
  may change; a move between two logins of one provider is built and allowed per provider
  by `cross_account_move` (D1, D2, D3).
- 2026-12-02: the record is accepted.

The companion record carries the hosted settings and the pilot.
