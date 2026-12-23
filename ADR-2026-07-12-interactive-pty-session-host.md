---
status: Accepted
date: 2026-07-12
boundary: shared
split: synchronized-mirror
---

# ADR-2026-07-12-interactive-pty-session-host

**Status:** Accepted
**Date:** 2026-07-12
**Boundary:** shared (cross-cutting; canonical here, mirrored stub in `rensei-architecture`)
**Authors:** Claude (Opus 4.8) — W1 foundations/contracts author

> Normative wire protocols:
> [`protocol/interactive-attach-v1.md`](protocol/interactive-attach-v1.md) for
> the frozen original protocol and
> [`protocol/interactive-attach-v2.md`](protocol/interactive-attach-v2.md) for
> durable carrier takeover activation (this corpus).
> Platform extensions (relay service, control plane, session/quota policy, iOS client):
> `rensei-architecture/ADR-2026-07-12-interactive-sessions-platform.md`.
> Driving program: `runs/2026-07-11-ios-interactive-sessions-program/` (W1 — Foundations & contracts).

> **Implementation status — Accepted / shipped (2026-07-24).** All three OSS
> primitives this ADR mandates have landed in the `donmai` binary (PR #182):
> the **PTY session host** as package `ptyhost/` (`session.go`, `ring.go`
> seq-numbered ring buffer, `snapshot.go`/`vt.go` host-side headless-VT snapshot
> authority, `local.go` standalone `LocalAttach`); the brand-neutral **framing
> library** as package `attachwire/` (implements `protocol/interactive-attach-v1.md`);
> and the **generic outbound attach client** as package `attachclient/`
> (dial-out with a bearer token, reconnect discipline, no inbound listener). The
> interactive runner mode lives in `runner/interactive_loop.go`. Status flips
> Proposed → Accepted to match this shipped reality; the synchronized
> outbound-stream mandate in § 4 (marker `adr-2026-07-12-interactive-outbound-mandate`)
> is unchanged by this flip.

> **Amended by ADR-2026-08-07 (Accepted 2026-08-07) — attach reconnect is
> bounded-retry, not best-effort.** D5 and D6 of
> [`ADR-2026-08-07-onboarding-is-the-only-user-action.md`](ADR-2026-08-07-onboarding-is-the-only-user-action.md)
> apply to the attach leg. A close the peer marks **retryable** is retried: the
> client consults that flag *before* branching on the close code, never after —
> a stale-epoch close is the peer's documented way of saying "the prior leg has
> not been collapsed yet, come back", and treating it as terminal turns a
> transient handover into a permanent disconnect. A genuinely terminal close is
> re-minted and re-dialed under a bounded budget; exhausting the budget emits a
> condition (D7) and terminates or releases the session rather than leaving it
> alive, holding a capacity slot, accruing wall-clock, and unreachable from every
> client. D6 governs the kill path in the same breath: a kill is reported
> delivered only when a live peer leg received the frame — the room existing is
> not the frame arriving. None of this touches the synchronized region in § 4.

> **Amended by ADR-2026-08-17 (Accepted 2026-08-18) — the PTY host lives in a
> stable per-session shim.** The PTY-owning shim process, not the replaceable
> daemon/controller or attach carrier, owns the host stream epoch, output
> sequence, ring, VT, recorder, and terminal observation. A daemon restart,
> controller adoption, relay-generation change, or carrier reconnect preserves
> the epoch while that shim process remains live. Replacing the PTY-owning shim
> advances it. The frozen attach wire gains no unversioned gap event; a local
> shimwire ring miss maps to the existing resynchronization/snapshot behavior,
> and any new viewer-visible gap representation requires a new protocol version.
> The shimwire name for a distinct carrier generation is the generic
> `carrier_epoch`. It is prepared before `Welcome` and committed only after the
> shim echoes it in `Adopted`; it never replaces the PTY-host epoch. Because v1's
> exact host-token claim set has no carrier epoch, authenticated same-PTY-epoch
> takeover requires a versioned attach successor rather than a same-epoch
> eviction heuristic.

> **Amended by the ADR-2026-08-17 activation correction (2026-08-23) — v2 is
> an actual protocol successor, not a `/v2` path speaking v1.** The host leg
> negotiates `interactive-attach-v2`, uses its independent strict host claim and
> control registry, remains a non-authoritative candidate until the daemon's
> post-publication activation exchange completes, and receives durable
> contiguous `host_ack` only after exact raw-frame persistence. The generic
> attach client does not report a durable send to the daemon on socket write;
> it waits for that ack. V1 bytes, claims, and controls remain unchanged.

> **Forward note, 2026-11-23.** `ADR-2026-11-23-session-moves-and-succession.md`
> (Accepted 2026-11-23) D2 step 3: a stop for a session move is not the kill
> path. It waits for the harness to be idle, tells attached viewers and freezes
> input, and asks the harness to exit by its own path; it signals only at the
> stop bound. None of this touches the synchronized region in § 4.

> **Amended 2026-12-23 (Accepted 2026-12-23) — a work item says whether a person
> can answer the terminal.** A session under a PTY can stop at a question that its
> harness asks before the first turn, such as a workspace trust question. Nobody
> notices when nobody watches. The host cannot tell the two cases apart, because
> it does not know how the session was requested.
>
> - The work item may carry the optional member `attendance`, with the value
>   `"attended"` or `"unattended"`. Only the sender of the work item knows it, so
>   only the sender sets it. "Unattended" means that nobody is expected to answer
>   questions in that terminal. A sender that does not know leaves the member out.
> - No member, and any value a host does not know, mean attended. A host never
>   refuses a work item because it does not know the value.
> - The runner hands the value to the harness adapter as its own field on the
>   launch spec. It is not a session mode: an unattended terminal session keeps
>   the human-controlled mode, its prompt, its permissions and its tools.
> - When an adapter knows that a session would stop at such a question, it fails
>   the start of an unattended session with the reason. An attended session
>   starts, with a warning, and the person answers. The first case is an entry in
>   the harness's trust record that could not be written.
> - A failed start is tried again only under the work item's `retry` member. The
>   last failure is reported with its reason. A sender that marks a session
>   unattended should therefore send `retry` as well.
> - `retry` does not repeat an attempt to resume an earlier conversation. When
>   that attempt fails, a strict resume fails the session at once. Any other
>   resume starts a fresh conversation instead, and that start falls under
>   `retry`.
>
> Related reading:
> [`ADR-2026-10-19-registration-principal-for-unattended-runs.md`](ADR-2026-10-19-registration-principal-for-unattended-runs.md),
> on who an unattended run acts as. None of this touches the synchronized region
> in § 4.

## Context

The OSS `donmai` runtime is **headless by design**. A session clones a repo, spawns
the provider over pipes, consumes events to a terminal status, and tears down. Two
facts from the current code frame this decision:

1. **At the time of writing there was exactly one PTY-backed execution path — the `agy` harness**
   (`provider/harness/agycli`): it calls `pty.Start`, holds the master fd, and
   drains it in a read loop. It also **forbids injection** and exposes no stdin or
   resize sink. Every other provider (claude, codex) runs over pipes. There is no
   byte-accurate terminal stream shipped anywhere — only normalized semantic
   activity events — and there is no live stdin rail into a running agent.

   > **Note 2026-12-02 ([`ADR-2026-12-02-antigravity-harness-over-acp.md`](ADR-2026-12-02-antigravity-harness-over-acp.md)).**
   > The `agy` PTY path was removed on 2026-10-10 and does not return. The returning
   > `antigravity` adapter drives the program over ACP pipes and declares no PTY mode.
   >
   > **Note 2026-12-19 (amendment to [`ADR-2026-12-02-antigravity-harness-over-acp.md`](ADR-2026-12-02-antigravity-harness-over-acp.md)).**
   > The `agy` program itself is still never PTY-wrapped and runs strictly as `agy acp`
   > over pipes. Interactive `antigravity` sessions run a donmai-owned console bridge
   > (`donmai harness-console antigravity`) under the PTY host, which speaks ACP to
   > `agy acp`; `SupportsInteractivePTY: true` refers to that console bridge, not the
   > program's own interface.
2. **The daemon is outbound-only by explicit code, not just doctrine.** It opens no
   inbound listener for work; it polls and posts. The one persistent connection it
   already holds is an **outbound SSE client** (credential rotate-stream) with
   reconnect-with-reset-on-success discipline — the direct precedent for a
   persistent relay connection.

A new product class — **platform-managed interactive terminal sessions** (attach
from another device to a live PTY running the harness's own interactive UI) —
needs three primitives the OSS layer does not yet ship: a real **PTY session host**
that exposes a byte stream plus stdin/resize sinks and a late-joiner snapshot; a
**framing library** for the attach wire; and a **generic outbound attach client**.
A live terminal cannot ride a 1–5 s poll (keystroke echo needs a live channel), so
the session host must hold a persistent **outbound** stream to a relay.

Per the corpus-wins rule and the `001` boundary discipline, softening the headless
posture and adding a persistent outbound stream requires an ADR before code. This
ADR is the **OSS-substance execution-layer contract**. The relay service,
arbitration/policy engine, control plane, quotas, and iOS client are the
platform-extension delta (mirrored ADR in `rensei-architecture`).

## Decision

Establish, in the OSS `donmai` binary, a **PTY session host**, a **framing
library**, and a **generic outbound attach client**, and amend the outbound-only
mandate to admit a persistent outbound attach stream. Concretely:

### 1. PTY session host (OSS)

A session host that runs the harness (or a shell) **under a real PTY**, extending
the `agy` PTY precedent and generalizing it to `claude`/`codex`/shell:

- **Spawn-under-PTY.** Own the PTY master; the child's stdio is the PTY slave.
  This reuses the `agycli` mechanics (`pty.Start`, master fd, read loop) but
  generalizes them into an interactive host rather than an ANSI-stripping
  event source. Under `ADR-2026-08-17-session-shim-adoption.md`, this host runs
  inside the stable per-session shim rather than the replaceable daemon.
- **Ring buffer.** Maintain a bounded, sequence-numbered ring buffer of output
  frames so late/multiple viewers and reconnects are served without replaying
  history from byte zero.
- **Resize application.** Apply the geometry the host is told (`TIOCSWINSZ`)
  **verbatim** — resize is a policy hook (the clamp policy lives upstream, in the
  relay); see the protocol spec § 8.
- **Stdin sink.** Write inbound keystroke bytes to the PTY master. This is the
  live stdin rail that does not exist today.
- **Headless VT as snapshot authority — and terminal-query responder.** Consume
  the PTY output into a host-side headless terminal emulator that can serialize
  the current screen; the host is the **single snapshot authority** (decision
  D3). A relay requests a snapshot via a Control frame on the host's outbound
  stream — never via a host-side listener. The same VT is the **terminal-query
  responder**: queries the PTY child emits that a real terminal would answer on
  stdin (CPR `CSI 6n`, DA `CSI c`, DECRQSS, color/title queries) are answered by
  the host VT directly to the PTY master and never reach the wire — otherwise
  any TUI that probes its terminal hangs (protocol spec § 12; W4 scope with a
  CPR conformance fixture).
  When the PTY host is owned by a per-session shim, a relay-originated
  `snapshot_request` still terminates at this VT. The replaceable daemon forwards
  it through selected local-wire version 2 and returns the exact shim-produced
  frame; it never answers from a second VT or relabels a cached screen as fresh.
  A selected v1 shim remains adoptable but cannot back an external carrier that
  requires this on-demand operation.
- **`sessionClass` on the host `SessionState`.** The host `SessionState` struct
  carries a `sessionClass` discriminator (e.g. `"interactive"`). This is a
  **named cross-repo dependency**: the reaper / idle-watchdog exemptions key off
  it, so both the OSS `SessionState` struct **and** the platform's session-state
  store must stamp `sessionClass:"interactive"`, or the activity-stall reaper
  evicts an interactive session during human think-time. The exemption is
  meaningless if either side fails to stamp it.

The host contract extends the existing `agent.Handle` seam (`SessionID`,
`Events`, `Stop`) with the interactive methods it lacks — a stdin write sink, a
resize sink, and a snapshot request — or adds a sibling `InteractiveHost`
interface alongside it. Either shape is acceptable; the requirement is that the
OSS layer ships a **working standalone** interactive host with no control-plane
dependency (a local dashboard could attach to it directly).

### 2. Framing library (OSS, brand-neutral)

A single Go framing library implements the normative v1 base and the separately
versioned v2 successor in
[`protocol/interactive-attach-v1.md`](protocol/interactive-attach-v1.md) and
[`protocol/interactive-attach-v2.md`](protocol/interactive-attach-v2.md). The
v2 codec reuses v1 frame bytes by explicit inheritance while selecting its own
subprotocol, strict host claim, and control registry; it never adds controls to
a v1 selection. The library is the shared codec for the host and the (closed) relay
— the relay consumes the same OSS-published, brand-neutral framing rather than
re-implementing it, so host and relay cannot drift. The protocol is derived from
asciinema's ALiS shape but is **not** byte-compatible with it (see the spec's
Derivation section).

### 3. Generic outbound attach client (OSS)

A generic client that **dials OUT** to an attach URL with a bearer token and
speaks the framing library:

- **`ATTACH_URL` + bearer env precedent**, mirroring the existing
  `DONMAI_DAEMON_URL` convention: the composing binary supplies the relay URL and
  the per-session token; the OSS client is brand-neutral and points at no default
  endpoint.
- **Dial-out only.** The client opens a persistent outbound connection and holds
  it; it **never** opens an inbound listener. Reconnect follows the shipped
  reset-on-success backoff discipline (the rotate-stream template): re-resolve the
  bearer per attempt, reset backoff after any successful frame, cancel-aware.
- **Both carriers behind one interface.** The client implements the WSS lane
  **and** the degraded SSE-down + POST-up host lane (protocol spec § 14,
  host-leg shape) behind the same attach interface — carrier fallback and
  upgrade-back are invisible to the PTY host core. The degraded host lane is
  what keeps the outbound attach working on WSS-hostile networks.
- **Durable completion is application-level.** On a v2 host leg, writing a WSS
  frame is not delivery success. The client waits for the exact current-leg
  contiguous `host_ack`; only then may the daemon advance its shim heartbeat.
  Carrier activation likewise waits for `carrier_active` after the daemon's
  local adoption publication. A v1 or unacknowledged leg cannot satisfy those
  callbacks.
- The client is standalone-usable (donmai without the platform can attach a local
  viewer to a local host over this client) — satisfying the OSS boundary rule that
  the layer never ships a half-working, platform-dependent client.

### 4. OSS / closed split (decision D7)

<!-- BOUNDARY-SYNC-START: adr-2026-07-12-interactive-outbound-mandate -->
<!-- Mirrored verbatim across
     donmai-architecture/ADR-2026-07-12-interactive-pty-session-host.md and
     rensei-architecture/ADR-2026-07-12-interactive-sessions-platform.md.
     Any change MUST land simultaneously in both corpora via paired commits,
     OSS-side first. See BOUNDARY.md § "Mechanism 3: synchronized verbatim mirror"
     and § "BOUNDARY-SYNC inline marker syntax". -->

**Interactive-session boundary + outbound-stream mandate.**

Layer ownership:

- **OSS (the execution layer):** the PTY session host (spawn-under-PTY, ring
  buffer, resize application, stdin sink, headless-VT snapshot authority), the
  framing library that implements the interactive-attach wire protocol, and the
  generic outbound attach client (dial-out with a bearer token, reconnect
  discipline, no inbound listener). All three ship working standalone, with no
  dependency on the control plane.
- **Closed (the platform):** the relay service, the multi-writer arbitration and
  session-policy engine, and the session control plane (lifecycle, grants,
  presence, quotas, admin). These extend the OSS layer; they are never required
  for the OSS layer to run.

Outbound-stream mandate (amends the 2026-06-22 pull-model decision):

1. A session host MAY open and hold **one persistent outbound stream per
   interactive session**, dialed OUT from the host to the relay over TLS, for the
   lifetime of that session. This is a third category of persistent outbound
   connection, alongside the worker poll and the verb poll.
2. The host opens **no inbound listener** for session attach. Everything the relay
   needs from the host — snapshot requests, authoritative resize, driver/pen
   effects — arrives as control frames on the connection the **host dialed out**,
   and is answered on that same outbound connection. The relay never dials into the
   host.
3. Viewers never connect to the host. Viewers dial IN to the relay; the host dials
   OUT to the relay; the relay is the only component reachable by both.
4. The stream carries only framed session bytes and the control frames the
   interactive-attach protocol defines. It is authenticated by a short-lived,
   per-session token carrying a dedicated **host role** and a monotonic
   **PTY-host process epoch** claim, verified by the relay against a dedicated
   asymmetric key. The token's nonce is single-use for initial room admission;
   a reconnect-with-resume within the token's lifetime may re-present it, so
   the data path touches the control plane only at fresh admission or token
   expiry. Daemon/controller and carrier restarts preserve this epoch while the
   PTY-owning process remains live. The stream is torn down when the session
   ends.
5. Removing the relay leaves the host with no inbound surface and no live attach —
   the single-machine product is unchanged and the outbound-only posture is
   preserved. Inbound listeners remain forbidden.

<!-- BOUNDARY-SYNC-END: adr-2026-07-12-interactive-outbound-mandate -->

## Consequences

### Positive

- Interactive terminal streaming becomes an **OSS capability** with a working
  standalone implementation, not a platform-only bolt-on — and `claude`/`codex`
  gain an interactive PTY mode as a byproduct of generalizing the `agy` path.
- Host and relay **share one Go framing library**, so the two ends of the wire
  cannot drift; the protocol spec is the single source of truth.
- The persistent outbound stream reuses shipped rails (the rotate-stream reconnect
  discipline, the bounded fan-out/drop-on-full backpressure precedent), so the
  net-new is a byte-accurate PTY host + a framing codec, not a runtime rewrite.
- The outbound-only posture — the load-bearing property behind the 2026-06-22
  mandate — is preserved intact; this ADR extends "poll" to "daemon-initiated
  outbound stream," never to an inbound listener.

### Negative

- A second, long-lived, byte-accurate execution path to maintain alongside the
  one-shot headless path and the interview streaming path.
- The `sessionClass` reaper-exemption is a **cross-repo coupling**: the OSS
  `SessionState` struct and the platform session-state store must both stamp it or
  interactive sessions are silently reaped during think-time. This is a named W4
  dependency precisely because it fails quietly.
- Raw terminal bytes now transit a relay — a new data-egress path the original
  outbound-only mandate never contemplated. The residency posture is a platform
  ruling (D13); the OSS layer keeps the relay client portable (no control-plane
  dependency in the data path) so a self-hosted relay stays possible. That
  claim holds under the v1.0-draft2 auth design: the attach token's nonce is
  single-use for **initial admission** only, and a reconnect-with-resume within
  the token's lifetime re-presents the cached token (protocol spec § 15) — so a
  transient network blip never forces a control-plane round-trip; only fresh
  joins and token expiry do, and minting is a control-plane concern by design.

### Risks

- **Snapshot fidelity on alt-screen TUIs** (vim/htop): the headless VT must
  reproduce alt-screen + scrollback correctly or late joiners see a corrupt
  screen. Gated by the W4 vim/htop go/no-go spike before the host lands.
- **Reconnect/idle bounds**: a long interactive session can exceed provider/sandbox
  idle timeouts; the host's idle-grace and the reaper `sessionClass` exemption
  bound the worst case, but both must be wired together.

## Alternatives considered

- **Relay-side headless VT** (relay consumes bytes into its own VT per session):
  rejected per D3 — pushes a VT dependency and per-session CPU into the relay and
  splits snapshot logic away from the PTY. Host-side keeps snapshot logic once, in
  Go, beside the PTY, identical for local and sandbox hosts.
- **Client-side raw byte replay** (broadcast the byte stream; joiners replay
  history): rejected — O(history) join cost and breaks on alt-screen. Prior art
  (asciinema, VibeTunnel) converged away from it.
- **A host-side inbound listener to serve snapshots/attach**: rejected — violates
  the outbound-only mandate. Snapshots are served on the host's own outbound stream.
- **TypeScript framing in the relay** (no Go reuse): rejected — the daemon,
  in-sandbox runner, and relay all speak Go; a shared framing library is the
  decisive reason the relay is Go.
- **Extending the deprecating TS libraries** for any of this: rejected — the Go
  binaries cannot import the TS libraries, and client-side execution is Go-native.

## Affected documents

- `001-layered-execution-model.md` — a new long-lived, byte-accurate interactive
  PTY host variant of the execution loop; the daemon posture gains a persistent
  outbound attach stream (the synchronized outbound-stream mandate above).
- `011-local-daemon-fleet.md` — the daemon gains a third persistent outbound loop
  (the attach stream) and a per-session `sessionClass`.
- `ADR-2026-06-02-interactive-agent-run-mode.md` — interactive PTY sessions are a
  byte-accurate sibling to the interview streaming mode (both are long-lived,
  non-terminating run paths); this ADR adds the terminal-byte transport the
  interview mode deliberately did not.
- `ADR-2026-06-22-daemon-per-session-cancel-wire.md` — the idle/no-progress
  watchdog gains a `sessionClass:"interactive"` exemption so human think-time is
  not read as a stall.
- `protocol/interactive-attach-v1.md` — the normative wire protocol (new; this
  ADR is its owning decision). Revision v1.0-draft2 (2026-07-12) folds the W4/W5
  implementer-review findings; the spec's changelog section is the ledger.
- `protocol/interactive-attach-v2.md` — the host-carrier successor for strict
  generation takeover, explicit post-publication activation, durable raw-frame
  acknowledgement/high-water reload, and versioned gap disposition. It inherits
  the v1 data-frame grammar without modifying v1's selection or registry.
- Platform extensions: `rensei-architecture/ADR-2026-07-12-interactive-sessions-platform.md`.
  Multi-writer arbitration **semantics** (pen policy, grab eligibility,
  cooldown, auto-release, presence derivation) are platform-defined in
  `rensei-architecture/protocol/interactive-attach-v1-arbitration.md`; the OSS
  spec carries only the wire encoding, the wire-visible security invariants,
  and the standalone single-local-driver minimum (decision D7).

## Affected work items

Program `runs/2026-07-11-ios-interactive-sessions-program/` — W1 foundations
(this ADR + the protocol spec), consumed by W3 (session core), W4 (PTY host +
attach client), W5 (relay), W7 (web viewer), W11 (iOS viewer). Tracker IDs live in
the platform corpus, not here.

## Implementation notes

- Generalize the `agycli` PTY handle (`pty.Start`, master fd, read loop,
  process-group teardown) into an interactive host package; do not fork a second
  PTY mechanism.
- The framing library is a new brand-neutral OSS Go package implementing the
  protocol spec; the generic attach client wraps it with the rotate-stream
  reconnect template and the `ATTACH_URL` + bearer convention.
- The `sessionClass` stamp is the one cross-repo item that must land on both sides
  in the same wave (W4) — treat it as a contract, not a follow-up.

## Proposed complete continuation extension

[Complete terminal continuation](ADR-2026-09-28-interactive-vt-continuation.md)
defines a separate, explicitly selected complete-state checkpoint and raw-tail
facility. It preserves this ADR's legacy picture and sanitized viewer behavior.
The proposal is not a claim of released support or production activation.
