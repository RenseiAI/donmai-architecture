---
status: Accepted
date: 2026-12-02
boundary: shared
split: sibling-extensions
---

# ADR-2026-12-02 — The provider policy block on the session launch input

**Status:** Accepted 2026-12-02 by the product owner. The runner change that implements
it is in review in the open runner (pull request 1215). The affected-document edits
listed below landed in the accepting commit.
**Date:** 2026-12-02
**Boundary:** shared. This file is canonical for the wire shape and the runner's
behaviour. The sender's side (how a server evaluates its policy registry, stamps the
block and enforces at admission) is the server's, recorded in the sibling corpus.
**Authors:** decision-record author (agent), for the product owner.
**Defines the block named by:** the 2026-12-02 provider-policy notes in
[`002-provider-base-contract.md`](002-provider-base-contract.md),
[`011-local-daemon-fleet.md`](011-local-daemon-fleet.md) § "Provider policy file",
[`ADR-2026-11-20-harness-interaction-contract.md`](ADR-2026-11-20-harness-interaction-contract.md) D2,
[`ADR-2026-08-06-harness-adaptation-plan-and-receipt.md`](ADR-2026-08-06-harness-adaptation-plan-and-receipt.md)
and [`ADR-2026-07-24-translating-gateway-model-endpoint-host.md`](ADR-2026-07-24-translating-gateway-model-endpoint-host.md) D4,
none of which cites a record for it.

## Context

A server that runs sessions on a provider's harness decides, per provider, harness and
login type, which optional behaviours a session may use (appending to the system
prompt, replacing it, starting a turn in an idle session, and so on). Those decisions
live in the server's policy registry. The open corpus already says the runner applies
only what a `providerPolicy` block on the launch spec allows, but no record defines the
block. This corpus's rule is that anything changing a contract needs a record, so the
runner change cannot land first. This record defines the block, version 1, as built
and reviewed.

[`ADR-2026-12-01-open-core-line-for-the-workflow-engine.md`](ADR-2026-12-01-open-core-line-for-the-workflow-engine.md)
point 5 says the switch names, their shape and every value a hosted control plane sets
are owned by the server's provider policy record; the open side carries only the
public-terms seed. This record keeps that line: it defines the carrier and the runner's
behaviour, and lists the names the runner knows, without owning them.

## Decision

1. **An optional block on the launch input.** A session's launch input may carry a
   JSON member `providerPolicy`. Without it the runner behaves exactly as before: the
   session is ungoverned by design. With it, a behaviour the runner governs is allowed
   only if its switch is `"on"`.
2. **The runner is a second line of defence.** The server is the authority: it
   evaluates its registry, enforces at admission, and sends the block. The runner never
   reads a registry, never decides policy and never widens a block. It refuses locally
   what the block does not allow and reports each refusal.
3. **Fail closed.** A malformed block, or a block for a different cell than the session
   being launched, fails the launch.
4. **Scope in time is one launch.** The policy for a launch is exactly the block on that
   launch input. The runner stores nothing between launches.

## D1 — Wire shape, version `provider-policy/v1`

| Member | Type | Rule |
|---|---|---|
| `contractVersion` | string | Must equal `provider-policy/v1`. Any other value, including a later version, is malformed. |
| `digest` | string, non-empty | The sender's identifier for the policy version it evaluated. Opaque to the runner, which verifies it against nothing and echoes it in refusals. Integrity comes from the launch input that carries the block (its receipted payload, where there is one), not from the digest. |
| `provider` | string, non-empty | The model company of the cell the values are for. |
| `harness` | string, non-empty | The harness name of that cell. |
| `loginType` | string, non-empty | `subscription`, `own_key` or `metered`. |
| `switches` | object | Switch name to `"on"` or `"off"`. May be empty (every governed behaviour refused). |

Parsing rules:

- An absent member, an empty value or JSON `null` means no block.
- Member names match exactly and case-sensitively. A required member spelled in another
  case is missing, so the block is malformed.
- Malformed, and the launch fails with failure mode `provider-policy-invalid`: invalid
  JSON; not an object; a duplicate key anywhere in the block; trailing data after it; a
  block larger than 64 KiB (after surrounding whitespace is trimmed); a wrong or future
  `contractVersion`; a missing or blank required member; a switch value that is not the
  string `"on"` or `"off"`.
- Unknown top-level members are ignored, for forward compatibility.
- A switch name the runner does not know is ignored for behaviour and logged once per
  launch. Switch names are case-sensitive: a name in another case is an unknown name,
  so the switch it resembles counts as not named, which refuses it.

## D2 — The cell check

After the runner selects the harness, it compares the block's cell with the session,
exactly and case-sensitively:

- `harness` must equal the selected harness's name.
- `provider` must equal the model company of the bound endpoint; with no endpoint
  binding, the harness's own company (the Claude harness is `anthropic`, Codex is
  `openai`, the Gemini loop and the Antigravity harness are `google`).
- `loginType` must equal the login type derived from the session's resolved auth mode
  (`host-session` is `subscription`, `byok` is `own_key`, `metered` is `metered`).

A mismatch fails the launch (`provider-policy-invalid`). So does a session whose
provider or login type cannot be established (for example a harness with no endpoint
binding and no company of its own, or an auth mode outside the three), because a
block that cannot be checked against its session is not applied blind.

**Amendment 2026-12-03 — the Antigravity harness has a company of its own.** The
Antigravity harness joins the list above as `google`. Its only cell is the Google host
sign-in, and
[`ADR-2026-12-02-antigravity-harness-over-acp.md`](ADR-2026-12-02-antigravity-harness-over-acp.md)
puts models of other companies out of scope for it. As first accepted, the list named
three harnesses, so an Antigravity launch that carried a block and no endpoint binding
could not establish a provider and was always refused. A block for this cell names
provider `google` (the model company, not the subscription the sign-in uses), harness
`antigravity` and the login type of the session. A bound endpoint's company still
wins. The runner change is pull request 1250 in the open runner.

## D3 — Behaviour

1. **Allowed only when on.** For a governed behaviour, `"on"` allows it; `"off"`, or a
   known switch the block does not name, refuses it.
2. **Switch names are an open enumeration owned by the server's policy registry.** The
   runner knows eighteen: `headless_sessions`, `completion_lane`, `background_use`,
   `cache_keepalive`, `cross_account_move`, `transcript_synthesis`, `wake_inject`,
   `hook_context`, `append`, `lean_trim`, `lean_profile`, `capture`,
   `idle_exploration`, `replay_on_login`, `program_routing`, `hosted_login`,
   `managed_subscription`, `gateway_passthrough`. The server may add names; a runner
   that does not know a name ignores it (D1). Meanings are the registry's; this record
   fixes only the four the runner enforces today:

| Switch | What the runner gates | When refused |
|---|---|---|
| `append` | Anything that ends in the system prompt: system and base-instruction append deliveries, and context delivered that way | The content moves to the user turn where the runner's prompt plan already authorizes that; otherwise the launch is denied naming the switch |
| `lean_profile` | Replacing the base instructions | The launch is denied naming the switch |
| `wake_inject` | Turns the platform or runner originates: a follow-up prompt into an idle session, a steering prompt, a memory inject, interactive notices, and a stall retry or any stop-and-resume | Not delivered: tail recovery ends as for an undelivered prompt; steering falls back to the deterministic backstop; the memory block is not sent; a notice is dead-lettered to its producer with reason `provider-policy-refused`; a stalled session fails as a typed provider stall |
| `hook_context` | The launch-context file a harness's session-start hook re-injects, and skills (native and prompt) | The file is not staged and a stale one is removed; skills are not delivered, though their tool restrictions still apply |

   A message the sender marks as typed by a person is the person's own turn and is not
   gated by `wake_inject`, on the sender's word (the mark is trusted like the block).
   Interactive notices cannot be told apart from a person's input at the runner, so all
   of them are gated. A wrap-up message sent into a running turn starts no turn and is
   not gated.

   *Amended 2026-12-23* ([`ADR-2026-12-23-later-user-turns.md`](ADR-2026-12-23-later-user-turns.md)
   D6): a turn that a message starts in a headless session through stop-and-resume is
   gated by `wake_inject`, whoever sent the message. That includes the operator's: a
   person did not type it into this session, it came through the heartbeat. When the
   switch refuses it, the message is reported as not delivered with the reason
   `provider-policy-refused`.
3. **Known, with no runner behaviour yet:** `cache_keepalive`, `transcript_synthesis`,
   `completion_lane`, `lean_trim`, `headless_sessions`, `background_use`,
   `cross_account_move`, `capture`, `idle_exploration`, `replay_on_login`,
   `program_routing`, `hosted_login`, `managed_subscription`, `gateway_passthrough`.
   The server enforces them at admission or placement. When the runner gains a
   behaviour one of them governs, the record that adds the behaviour names the gate.
4. **Not governed by the runner; the sender's job:** MCP servers and their
   instructions (they arrive in the launch input and the runner never sees their
   text); single-completion use of a harness outside a session (no block reaches it;
   `completion_lane`, and `lean_profile` and `lean_trim` for its prompt replacement and
   tool removal, would govern it once a block is carried on that request); and whether
   a turn marked as typed by a person was.

## D4 — Refusals

Every refusal is logged and reported as a session `notice` event with severity
`blocked` and code `provider_policy_refused`, carrying the switch name and the block's
digest, never content. Refusals that happen before the session's event sink exists are
buffered and sent when it attaches; any still buffered when a launch fails early are
sent through a short-lived sink, so a refused launch is visible too.

## D5 — Carrying the block

- **One launch, one block.** The runner keeps no policy between launches. On an
  unsandboxed host there is no place the governed program cannot reach (a session state
  file is writable by it), so a stored copy could be edited by the session it governs.
  An earlier draft persisted the block in session state; that was removed.
- **The sender's obligation:** include the block on every launch, relaunch and resume
  of a governed session, on the poll item and in the receipted operational payload,
  identical. A launch input without a block is ungoverned.
- **Dropping it is detectable.** The block is part of the operational payload
  projection, so every digest over the launch input covers it. When the session detail
  names a block, the runner refuses the launch unless the receipted payload carries the
  same block (compared as JSON values).

## D6 — The local narrowing file

`ADR-2026-11-20-harness-interaction-contract.md` D2 (amended 2026-12-02) and `011`
§ "Provider policy file" say the runner narrows the block with a local policy file,
and that standalone the user's file governs. This record does not build that file, and
the runner change does not either. The launch block is the server's channel; the local
file stays future work under those notes, and when it is built it may only narrow a
block (never widen one), as they already say. Until then, a standalone runner with no
block is ungoverned, as before.

The open per-provider defaults taken from public terms
(`ADR-2026-12-01-open-core-line-for-the-workflow-engine.md` point 5) are future work
with the local file. The record that builds them states how they apply when a launch
carries no block, and amends D3.1 here if that changes "no block is ungoverned".

## Consequences

**Positive.** The runner can land the field with a contract behind it. A governed
session's optional behaviours are refused at the runner even if a server's admission
missed one, and every refusal names its switch. Older runners accept newer switch
names without breaking.

**Negative.** Governance holds only while the sender includes the block on every
launch; the runner cannot tell a governed session whose block was dropped from an
ungoverned one, except where the session detail names a block (D5). Most switches have
no runner behaviour yet.

**Risks.**
- *A person's turn is mis-marked by the sender.* The runner trusts the mark; a sender
  bug could let a platform turn through `wake_inject`. Mitigation: the server is the
  authority and enforces at admission.
- *Name drift between server and runner.* A misspelt name is ignored and so refuses
  its behaviour; the once-per-launch log shows it.

## Alternatives rejected

- **The runner reads the registry itself.** Rejected: the registry is the server's, and
  the open runner must work standalone.
- **Persist the block across launches.** Rejected: the governed program can reach any
  file on an unsandboxed host (D5).
- **Treat a malformed block as no block.** Rejected: a silent default would run a
  governed session ungoverned.
- **Refuse unknown switch names.** Rejected: every new server-side name would break
  every older runner.
- **Verify the digest in the runner.** Rejected: the runner has nothing to verify it
  against; integrity comes from the receipted launch input.

## Affected documents (edits landed with acceptance)

- `002-provider-base-contract.md`, the 2026-12-02 provider-policy note: the block's
  shape and runner behaviour are this record's.
- `011-local-daemon-fleet.md` § "Provider policy file": the launch block is this
  record's; the local narrowing file and open defaults are not built (D6).
- `ADR-2026-11-20-harness-interaction-contract.md` D2, the 2026-12-02 note: the block
  carries `contractVersion`, `digest`, the cell and `switches`; the narrowing file is
  future work.
- `README.md` index.

## Earlier records

- **Defines** the `providerPolicy` block named in the 2026-12-02 notes listed under
  "Defines the block named by".
- **Consistent with** `ADR-2026-12-01-open-core-line-for-the-workflow-engine.md` point 5
  (names and values are the server's; the open side carries the carrier and the
  public-terms seed).
- **Uses** `ADR-2026-11-20-harness-interaction-contract.md` (the `notice` event) and
  `ADR-2026-08-06-harness-adaptation-plan-and-receipt.md` (the prompt plan that decides
  where appended content may move).

## Affected work items

None cited inline, per this corpus's brand-neutral discipline.

## Rule settled at acceptance (2026-12-02)

**Switch names are an open enumeration.** The names ride an open wire while their
authority is the server's policy registry. This record lists the names the runner
knows; the server may add names, and a runner that does not know a name ignores it
(D1, D3.2). Meanings stay with the registry; this record fixes only what the runner
does for the names it enforces.
