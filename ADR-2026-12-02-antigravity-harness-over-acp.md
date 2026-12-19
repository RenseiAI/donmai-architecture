---
status: Accepted
date: 2026-12-02
boundary: shared
split: sibling-extensions
---

# ADR-2026-12-02 — The Antigravity harness returns over the Agent Client Protocol

**Status:** Accepted 2026-12-02 by the product owner. The affected-document edits
listed below landed in the accepting commit. Nothing here is built.
**Date:** 2026-12-02
**Boundary:** shared. This file is canonical. The control plane's delta (its policy
values, its admission of the harness, its migration) lives in the sibling corpus as a
platform-extensions companion beside a mirrored stub.
**Authors:** decision-record author (agent), for the product owner.
**Amends:** [`ADR-2026-07-24-acp-posture.md`](ADR-2026-07-24-acp-posture.md) (Decisions 2
and 3, scope only; see D4).
**Builds on:** [`ADR-2026-08-08-harness-as-versioned-deliverable.md`](ADR-2026-08-08-harness-as-versioned-deliverable.md)
(D2, D4), [`ADR-2026-07-24-harness-addition-v2-checklist.md`](ADR-2026-07-24-harness-addition-v2-checklist.md),
[`ADR-2026-11-20-harness-interaction-contract.md`](ADR-2026-11-20-harness-interaction-contract.md),
[`ADR-2026-11-19-host-observation-contract.md`](ADR-2026-11-19-host-observation-contract.md),
and the provider policy shape already noted in `002`, `011` and
`ADR-2026-11-20` (amendments of 2026-12-02).

## Decision

1. **The Antigravity harness comes back as a new native adapter** (harness name
   `antigravity`), not as the old wrapper. It drives the user's own, unmodified,
   user-installed `agy` program through the Agent Client Protocol (ACP: JSON-RPC over
   the child's stdin and stdout), one `agy acp` process per session, for Interactive
   and Headless sessions alike. Headless `agy -p` is used for two things only: the
   usage report and a schema-constrained one-shot agent task. A one-shot task run
   through the program's headless mode is ordinary headless use of the program, with
   its tools and its own prompt intact; it is not a single completion (R6).
2. **Seven integration rules bind the adapter and anyone who contributes to it**
   (D2): the supported interfaces only; the unmodified user-installed program; never
   touch sign-in material; an honest client identity; no internal endpoints; never a
   raw model endpoint; no login switching or pooling by the adapter. Compliance
   invariant tests (D6) hold them in CI.
3. **Sign-in belongs to the user.** The user signs in by running `agy` in their own
   terminal. The adapter only learns whether a usable sign-in exists, through the
   supported surface, and reports a typed refusal when it does not.
4. **Usage is read with the documented command, parsed defensively;** unknown is
   never zero or unlimited. Provider refusals are typed and never retried on another
   account.
5. **The ACP posture record is amended** (D4): an adapter whose vendor permits only
   ACP is a native (Tier 1) adapter and earns its rung like any other; the
   `experimental` cap stays on cells anchored by the shared `acp-generic` driver.
6. **`supported` is a derived verdict per cell** (D5), never a stored status.

## Context

### Why the old adapter left

The open runner had a package `provider/harness/agycli/`. It ran
`agy -p "<prompt>" --dangerously-skip-permissions --add-dir <cwd>` under a
pseudo-terminal, because `agy -p` hung on pipes. The prompt was an argument, so it was
visible in the process list. Events were stdout lines plus a result envelope the
prompt asked for, enriched by reading the program's own transcript files under its
configuration folder. It could also write the program's `settings.json`
(`trustedWorkspaces`, opt-in). It had no resume, no policy rendering (a blanket bypass
flag), no model selection, no tokens and no cost. The child inherited the daemon's
environment, so an ambient Google credential variable passed through to the program.
It never opened, copied or sent the program's OAuth credentials.

The product owner decided on 2026-09-29 to retire it, and the open runner removed the
package on 2026-10-10 (commit `650797d6`, "Retire the retired subscription-CLI harness
adapter"). The control plane's record of that decision gives the reason as no
Antigravity session ever having run in production. The decision did not cite the
provider's terms, and no record in this corpus recorded the retirement until this one.
Three pin tests in the runner now fail if the harness returns. The terms in force then
read (S1-old: the Antigravity Additional Terms, archived 2026-11-26): "You must not abuse, harm,
interfere with, or disrupt the Service. This includes, but is not limited to, using the
Service in connection with products not provided by us. Using third party software,
tools, or services to access the Service (e.g. using OpenClaw with Antigravity OAuth)
is a breach of this Agreement. Such actions may be grounds for suspension or
termination of your Antigravity and/or Gemini CLI accounts."

### What changed in the provider's terms

Google replaced that paragraph on 2026-12-01. The page shows no effective date; its
HTTP `last-modified` header is `Tue, 01 Dec 2026 21:23:51 GMT`, which may be a deploy
time rather than a legal date. Quotations below were copied verbatim from pages read on
2026-12-01 (fetched about 2026-12-02 04:15-04:30 UTC) and keep their source labels:
**S1** the Antigravity Additional Terms (read in full), **S1b** the Antigravity FAQ
(read in full), **S6** Antigravity's
documentation (the relevant sections), **E1** the Gemini API Additional Terms (read in
full), **E2** the Google APIs Terms of
Service (read in part).

- **The permission sentence (S1):** "However, running the unmodified Antigravity
  harness through its supported interfaces—such as wrapping it with a third-party UI
  (e.g., via agent client protocol), calling it as a tool or subagent from another
  harness, using the Antigravity CLI in headless mode, or configuring it through
  supported customization and extension mechanisms (such as custom agents, MCP
  servers, skills, rules, hooks, plugins, or supported prompt extensions)—is
  permitted."
- **(a) (S1):** "using entitlements or credentials (such as OAuth tokens) provided by
  the Antigravity service directly within third-party software, tools, or services
  outside the official Antigravity runtime"
- **(b) (S1):** "modifying or bypassing the Antigravity runtime, or repurposing the
  Antigravity harness to act as a raw model proxy for an external agent loop or
  inference backend"
- **(c) (S1):** "sharing, pooling, or reselling individual entitlements across
  multiple users"
- **Enforcement (S1):** "Violations may result in suspension of your Antigravity
  access with an appeal path for re-enablement. This will have no impact on your
  broader Google account."
- **The FAQ (S1b):** "Yes, running the unmodified Antigravity CLI in headless mode
  (`agy -p`)—including calling it as a tool or subagent from another harness—is
  permitted under our Terms of Service."
- **The interface (S6, ACP):** "Your editor launches `agy acp` as a subprocess and
  talks to it with JSON-RPC over `stdin` and `stdout`." "`agy acp` uses the
  credentials you cached with an interactive `agy` session." The ACP sign-in method
  `gemini-api-key` "Reads `GEMINI_API_KEY` from the agent's environment". "Steering:
  Sending a prompt while a turn runs steers that turn instead of starting a new one."
- **Rules (S6):** "`always_on`… Antigravity injects the full content into the system
  prompt on every turn".
- **Models (S6, ACP):** "Gemini models are available in every client. Third-party
  models are only offered to JetBrains IDEs (including JetBrains Air), Android Studio,
  Android Performance Analyzer, Zed, and Xcode."
- **A member of Google's Antigravity developer relations team** (S3a, post on X,
  2026-12-01; **mirror text, not first-party**: x.com did not serve it and the text
  came from a third-party mirror): "Some important things to callout are required for
  using Antigravity in other tools: - Should not modify the harness or binary - Only
  use ACP or headless CLI -p method - Cannot use internal APIs - Cannot use account
  pooling". The same person, in a public GitHub comment on 2026-12-01 (S4): "It should be
  possible to use this now: ```agy -p "/usage" --output-format json``` I am on the
  Antigravity DevRel team".
- **Gemini API keys (E1):** "You will not automatically bypass any requests for human
  confirmation."

**Carried forward as unverified, and not upgraded by this record:** the legal
effective date of the new terms; the developer relations posts' text from x.com
itself; the output fields of `agy -p "/usage" --output-format json` (undocumented, and
not run); whether scheduled `/usage` reading by a third-party tool is safe; whether
"account pooling" covers one person rotating their own several subscriptions (the runner does not decide this, R7); whether
running `agy` on hosted machines is permitted (no source addresses it); which ACP
protocol version current `agy` answers (Google's page says the server "speaks ACP
protocol version 1"; a public third-party client's recorded fixture answers version
2). Not read: the Generative AI Prohibited Use Policy, the Gemini Enterprise business
terms, the "Gemini API Antigravity Agent" documentation and Antigravity's
authentication guide.

## D1 — The adapter

1. **Tier and placement.** A Tier 1 native adapter at `provider/harness/antigravity/`
   (`ADR-2026-08-08-harness-as-versioned-deliverable.md` D2), built on a reusable ACP
   client package that the planned `acp-generic` shared driver may bind to later. This
   record does not build that driver.
2. **Process.** One `agy acp` child per session, launched from the user's own install:
   the path configured on the host, else `agy` on `PATH`. The adapter checks that the
   basename is `agy` or `antigravity`, runs it as found, and never copies, patches,
   wraps, re-signs or downloads it. It reads the version from the `initialize` answer
   and enforces the binary pin (checklist row 1). JSON-RPC runs over pipes, never a
   pseudo-terminal. Flags passed: `--log-file <session directory>/agy-acp.log`,
   `--add-dir` for extra session directories, and the permission and sandbox flags of
   D1.5. Never passed: `--login`, or any flag or variable that moves where the program
   stores its sign-in.
3. **Environment, per login type.** Host sign-in: Google credential variables
   (`GEMINI_API_KEY`, `GOOGLE_API_KEY`, `GOOGLE_APPLICATION_CREDENTIALS`,
   `GOOGLE_CLOUD_PROJECT`, `GOOGLE_CLOUD_LOCATION`, `GOOGLE_GENAI_USE_VERTEXAI` and
   similar) are stripped, so an ambient key never silently replaces the user's
   sign-in. Own key: `GEMINI_API_KEY` is set from the session's credential (ACP method
   `gemini-api-key`). A key the control plane holds is handled as an own key; whether
   that cell is offered is the control plane's policy.
4. **Session lifecycle.** `initialize` (client capabilities: file reads inside the
   session workspace only, no file writes, no terminal), `session/new` in the session
   worktree with the session's MCP servers, model and mode by the options the program
   advertises, `session/prompt` for each turn, a second `session/prompt` during a turn
   to steer, `session/cancel` to stop, `session/load` or `session/resume` with the
   stored program session id where `initialize` advertises them, and exactly one
   terminal event at the end. Updates map to the `agent.Event` union of
   `ADR-2026-11-20-harness-interaction-contract.md`. The adapter declares
   `SupportsInteractivePTY: false`: running the program's own full-screen interface
   under a terminal is not one of the permitted interfaces. Interactive input arrives
   as `session/prompt` through the runner's existing ACP notice delivery kind.

   > **Amended 2026-12-19 (see [Amendment 2026-12-19](#amendment-2026-12-19--interactive-sessions-via-an-acp-console-bridge) below).**
   > Running the program's own full-screen interface under a terminal remains
   > forbidden (R1). Interactive sessions are accepted through a donmai-owned
   > console bridge that runs under the PTY host and drives `agy acp` over pipes;
   > the manifest accordingly declares `SupportsInteractivePTY: true` for that
   > console while keeping `NoticeDelivery: acp`.
5. **Policy.** A `session/request_permission` is answered from the session's resolved
   tool policy (an attended session may ask the person). The program's bypass flag is
   passed only at effective `toolApproval: bypass` (checklist row 3). `--sandbox` is
   passed where the level needs confinement and reported `approximated` until a
   fixture proves what it enforces; where no channel meets a required level, spawn is
   refused. Context goes through documented mechanisms only: MCP servers through
   `session/new`; appended instructions through a workspace rule file, written only
   into a worktree the runner or its control plane created for the session (in a
   person's own checkout it is not written and the receipt says `unsupported`). An
   undocumented ACP extension field is used only when the program advertises it at
   `initialize`, and is reported as such. Skills and hooks live under the program's
   configuration folder, which the adapter never writes; they are `unsupported` until
   Google documents a workspace or per-session form. Replacing or trimming the
   program's system prompt, and reading it, are never done.
6. **Models and effort.** The program names effort in the model name (S6 headless:
   `gemini-4-neon-xhigh`, `-high`, `-medium`, `-low`; `gemini-pro-orchestrator-neon`
   "Orchestrator (Neon)"). The adapter maps (model, effort) to a name from the values
   `session/new` offers; effort clamps to the nearest offered value and is never
   refused. A model the account is not offered is a typed refusal
   `model_not_entitled` and an observation. Non-Google models are out of scope: the
   adapter never claims to be one of the clients named in the "Models" quotation.
7. **Sub-agents.** The program's own sub-agents are projected read-only as sub-agent
   events. The adapter never spawns them itself.
8. **Tokens and cost.** Taken only from what the program sends over the protocol or in
   headless JSON. When nothing arrives, tokens and cost are `null` and the receipt
   says "not reported". Nothing is estimated.
9. **Logging.** Method names, timings, stop reasons, the program and protocol
   versions, the client identity sent, the sign-in method name the program reports
   (never a credential), and permission decisions. The program's log stays in the
   session directory on the host. Standard error is captured with redaction, and any
   line containing a Google sign-in address is dropped.

## D2 — The integration rules (binding)

Each rule is contract text. A change that breaks one is a defect, whatever else it
achieves.

| # | Rule | Basis |
|---|---|---|
| R1 | **Supported interfaces only.** The adapter talks to the program through `agy acp` (ACP over stdin and stdout) and headless `agy -p`. Nothing else: no terminal wrapper of the program's own interface, no reading or writing its databases, transcripts or settings. | The permission sentence; developer relations "Only use ACP or headless CLI -p method" (mirror text) |
| R2 | **The unmodified, user-installed program.** The adapter runs the program the user installed, as found. It never downloads, copies, patches, re-signs or freezes it, and never sets a variable that changes its update or storage behaviour. | "running the unmodified Antigravity harness"; (b) "modifying or bypassing the Antigravity runtime" |
| R3 | **Never touch sign-in material.** The adapter never opens, reads, copies, refreshes or sends the program's OAuth tokens, keyring entries, client id or secret, or any path under the program's configuration folder except the documented log pattern, and only to avoid it. It never runs `--login`, never calls logout, never relays a sign-in code and never shows a sign-in link. | (a) |
| R4 | **Honest client identity.** `initialize.clientInfo.name` and `title` come from the embedding binary; the open runner's default is its own product name. No other product's name is ever sent, and the adapter never requests models offered only to named clients. | Google APIs Terms (E2) §2c: "You will not misrepresent or mask either your identity or your API Client's identity when using the APIs"; the "Models" quotation |
| R5 | **No internal endpoints.** The adapter contains no Google host name and calls no Google endpoint. Quota comes from the documented `/usage` command, never from an internal quota endpoint. | developer relations "Cannot use internal APIs" (mirror text) |
| R6 | **Never a raw model endpoint.** Every use of the program is an agent task with its tools and its system prompt intact. The program is never used as the inference backend of a caller's own loop or pipeline: no single completions for extraction, summaries, grading or the like, no tool removal, no prompt replacement. A one-shot task through the program's headless mode is ordinary headless use, constrained only by its output schema, and is governed by the same policy as any Headless session. | (b) "repurposing the Antigravity harness to act as a raw model proxy for an external agent loop or inference backend" |
| R7 | **No login switching or pooling by the adapter.** The adapter uses whatever sign-in the program already holds on the host. It never selects, rotates or switches Google logins, never moves a session to another login, and uses no private profile folders. It does not model who owns a sign-in: whether several sign-ins belong to one person or several is outside the runner's scope, and keeping the provider's terms on sharing is the account holder's. | (c); developer relations "Cannot use account pooling" (mirror text) |

**Routing boundary (invariant).** A control plane may route work across hosts, explore,
and place work where an account has capacity or holds a model, because none of that
uses a credential outside the official runtime or modifies or proxies the runtime:
every session still runs through the unmodified program on a host where its user signed
in. Two things are never done, by the runner or a control plane: routing between several
accounts on one host (that would need proxying or switching the program's sign-in, which
R3 and R7 and invariants 1, 2 and 5 of D6 forbid), and holding or managing a
subscription credential. Routing chooses among hosts; each host's sign-in is its user's
own.

## D3 — Sign-in, usage and refusals

1. **Sign-in check.** If `session/new` fails with the program's auth-required error,
   the session ends refused with reason `host_login_missing` and the remedy "Sign in by
   running `agy` on this machine". A login check, run on demand and at session start,
   reports `signed in`, `not signed in` or `unknown`, carrying only harness, verdict
   and time (the host observation contract's rule: no tokens and no credential
   paths).
2. **Usage.** `agy -p "/usage" --output-format json`, with the host sign-in
   environment. The parser accepts only shapes it recognizes, maps known fields to
   usage windows (Google's `/usage` page, S6, describes "a weekly limit and a five-hour limit" per model
   group; groups become scoped buckets), and returns `unrecognized` for anything
   else. Unknown is never read as zero or as unlimited. The read frequency is a
   visible setting whose default is on demand and at session start, with no periodic
   reading, because scheduled reading by a third-party tool is unverified.
3. **Refusals.** Detection is text and error-code matching, kept as a pattern table
   with fixtures, because a community report (S5, not a Google source) says a suspension notice "arrives as
   normal ACP `agent_message_chunk` text followed by a regular turn end". `TOS_VIOLATION`
   ("This service has been disabled in this account for violation of Terms of
   Service") ends the session with `provider_refusal` kind `suspended` and marks the
   login refused until the user clears it; `VALIDATION_REQUIRED` and
   `SUBSCRIPTION_REQUIRED` are refusals of their own kinds; quota and rate signals are a
   typed `quota` limit with the reset time when the text carries one. None is retried,
   and none is retried on another login. Resuming after a reset is a setting, off by
   default, same login only. An unrecognized abnormal end is a failure, never success.

## D4 — Amendment to the ACP posture record

[`ADR-2026-07-24-acp-posture.md`](ADR-2026-07-24-acp-posture.md) made native adapters
the primary surface, authorized one `acp-generic` breadth driver, and capped cells
anchored by that driver at `experimental`. Its reasoning assumed a richer native
surface exists for each harness. For Antigravity the vendor permits only ACP and
headless `-p`, so ACP is the native surface. This record amends it:

- **Decision 2's cap is scoped to the shared driver.** The `experimental` cap applies
  to cells anchored by `acp-generic` (a declared harness, Tier 2), as the 2026-08-08
  addendum already reads it. A native adapter that speaks ACP because its vendor
  permits nothing richer is a Tier 1 adapter. It is held to every checklist row its
  capabilities touch and reaches its rung by the computed ladder
  (`ADR-2026-08-08-harness-as-versioned-deliverable.md` D4.5), like any other.
- **Decision 3 is unchanged in purpose.** ACP is not adopted as the general harness
  protocol, and no native adapter with a richer surface is replaced by ACP. The
  promotion criteria still gate that.
- **The protocol client is shared.** The ACP client package written for this adapter
  is the base the `acp-generic` driver binds to when it is built, so the protocol is
  implemented once.

## D5 — What `supported` means for a cell

There is no single status for "supported" today; several vocabularies exist and none
joins them. This record adds no stored status. `supported` is **derived** per cell
(harness × provider × login type), shown with the first check that fails. The open
part is checks S2, S3, S4 and S8; a control plane adds checks of its own (permission
under its policy, admission, visible limits and documentation), numbered S1, S5, S6
and S7 in its companion.

| # | Check | Passes when |
|---|---|---|
| S2 | **Built to the contract** | The harness is on the open matrix and reaches its rung on the computed ladder: `smoke-validated` for the cell, and for a native adapter `adaptation-verified` for every channel it declares (D4.5 of the versioned-deliverable record). Harness-addition checklist rows 1 to 12 hold. |
| S3 | **Proven on this login type** | The derived cell `stability` is `stable` and `smoked` is `true` (a smoke lane drove a completed turn for this exact login type), and the lane is green on its schedule. |
| S4 | **Axes** | `harness-support/v2` reads `supported` for `headless_dispatch` and/or `interactive_use` (the modes the cell claims), and for `local_auth` (host sign-in) or `credential_delivery` (keys). `token_cost_accuracy` reads `supported`, or `unsupported` with evidence that the program reports no tokens, in which case every surface says "not reported" and nothing is estimated. |
| S8 | **Compliance invariants** | For a cell whose harness has provider rules like D2, the invariant tests of D6 pass in CI. |

A cell that passes every check but is switched off by policy is shown as
"supported, switched off". Nothing about a cell is hand-edited: stability, `smoked`,
the axes and the rung stay derived as today, and the manifest provider tier is set to
`stable` only when S2 to S4 pass, checked by a parity test against the derived
values. Until a smoke lane drives a completed turn on host sign-in, every host
sign-in cell reads "not supported: not proven". **Acceptance step for host sign-in
cells:** the first live sign-in test is run by the product owner on their own account,
Interactive first. No agent runs the program against a personal sign-in.

## D6 — Compliance invariants (tests that must hold)

Each is a test in the adapter's package, run in CI, and part of check S8.

1. The package contains no Google host name, no home-directory lookup, no reference to
   the program's configuration folder except the documented log pattern, and no
   `oauth`, `token`, `keyring`, `keychain`, `client_secret` or `refresh_token`
   identifiers (R3, R5).
2. With a home directory whose program configuration folder is unreadable, a session
   still completes against the stub agent (R1, R3).
3. `clientInfo.name` equals the embedder's configured name and is never one of a
   listed set of other products' names (R4).
4. argv never carries `--dangerously-skip-permissions` unless the effective
   `toolApproval` is `bypass`, and never carries `--login`, `--gemini-dir` or
   `--app-data-dir` (R2, R3, checklist row 3).
5. The child environment never gains `SSH_CONNECTION`, `GEMINI_HOME` or any `AGY_*`
   variable from the adapter, and on host sign-in carries no Google key variable
   (R2, R3, R7).
6. The adapter never writes to, copies or changes the mode of the program's file (R2).

The three pin tests that forbid the old harness are replaced by these, and the runner
recognizes the token `antigravity` again. A stub ACP agent (a small program under
test data) makes the contract-conformant rung reachable without a Google account
(D4.4 of the versioned-deliverable record).

## Consequences

**Positive.** Users with Antigravity installed can run their sessions through it in
the way the provider now permits, interactively and headless. The retirement and its
reason are on record, so nobody restores the old wrapper or builds a token-holding
variant. Contributors get explicit rules and the tests that hold them. The ACP client
is written once.

**Negative.** A real maintenance line: a protocol client, an adapter, a refusal
pattern table that must track the provider's wording, and a smoke lane. Some features
the program has are declared `unsupported` (skills, hooks, prompt replacement)
because their only route is the program's own configuration folder. Tokens may be
"not reported".

**Risks.**
- **Many sessions on one account may look like abuse.** The terms set no number, and
  Google's plans page (S6) says rate limits "exist to prevent abuse". A control plane
  may let the account holder cap concurrent sessions per sign-in; the open runner adds
  no fan-out of its own.
- **A suspension is missed.** Text matching is fragile; an unrecognized abnormal end is
  a failure, and the pattern table is reviewed when the wording changes.
- **The program changes under us.** Pin with a verified-against version; a newer
  version runs but labels the session; unknown protocol variants are preserved and
  counted, never guessed.
- **Terms change again.** They changed on 2026-12-01 with no effective date on the
  page. The rules here cite their sources so a reviewer can re-check them.
- **Forks remove the guards.** Out of our control; the rules and invariants are public.

## Alternatives rejected

- **Restore the old terminal wrapper of `agy -p`.** Rejected: a pseudo-terminal around
  the program's own interface is not one of the two interfaces the vendor names; it put
  the prompt in argv, read the program's transcript files and wrote its settings.
- **A managed download of the program** (fetching and freezing a copy, as a public
  third-party client does). Rejected: R2. Distributing the program is a role this
  runner does not need; the user's own install is used.
- **A private profile folder per instance, or any variable that moves the program's
  sign-in storage** (for example a fabricated `SSH_CONNECTION`). Rejected: R2, R3 and
  R7. It is an environment trick that changes where the program keeps its sign-in,
  and it is how an adapter would end up switching between logins.
- **The status-line quota payload** (documented: `quota` with `remaining_fraction`,
  `reset_time`, `disabled`). Rejected unless a user configures it themselves: it is
  delivered to a script set in the program's own settings, so using it means writing
  the program's configuration, which R1 and R3 forbid.
- **Relaying sign-in codes** (pasting a device code into the client for a remote
  sign-in). Rejected: R3. The user runs `agy` on that machine.
- **The generic ACP driver for Antigravity.** Rejected for this harness: a Tier 2
  manifest cannot declare the policy rendering, steering, resume and refusal handling
  that the rules require, and its cells are capped.

## Affected documents (edits landed with acceptance)

- `ADR-2026-07-24-acp-posture.md`: a dated amendment note under Decision 2 pointing to
  D4.
- `001-layered-execution-model.md` § families: `antigravity` on the harness roster as a
  native adapter over ACP.
- `002-provider-base-contract.md`: a note that an agent-runtime adapter whose vendor
  permits only ACP is Tier 1, and the integration rules R1 to R7 as an example of
  vendor rules held by invariant tests.
- `ADR-2026-07-12-interactive-pty-session-host.md`: a dated note that the `agy` PTY
  path it cites as the only PTY-backed path was removed on 2026-10-10 and does not
  return; the returning adapter declares no PTY mode.
- `ADR-2026-08-06-harness-adaptation-plan-and-receipt.md`: the Antigravity row of its
  evidence table changes from PTY prompt behaviour to ACP channels (MCP through
  `session/new`, workspace rule file, permission answers).
- `ADR-2026-06-06-two-axis-provider-model.md`: a note that `agy-cli` was retired and
  `antigravity` is the returning harness name.
- `scripts/retired-claim-lint.sh`: rule `AGY_PTY_PATH_TODAY`, for the claim that the
  `agy` harness is a live PTY-backed execution path.
- `011-local-daemon-fleet.md` § "Provider policy file": the switch set includes
  `interactive_sessions` (a control plane's registry added it on 2026-12-02).
- `README.md` index.

## Earlier records

- **Amends** `ADR-2026-07-24-acp-posture.md` (D4 above).
- **Uses** `ADR-2026-08-08-harness-as-versioned-deliverable.md` D2 and D4,
  `ADR-2026-07-24-harness-addition-v2-checklist.md` rows 1 to 12,
  `ADR-2026-11-20-harness-interaction-contract.md` (events, instructions,
  `effective_settings`), `ADR-2026-11-19-host-observation-contract.md` (what a login
  check may report) and the provider policy block on the launch spec (`002`, `011`
  and `ADR-2026-11-20`, amended 2026-12-02), whose switches decide which cells a
  control plane offers.

## Affected work items

None cited inline, per this corpus's brand-neutral discipline.

## Rules settled at acceptance (2026-12-02)

1. **The definition of `supported` in D5 is accepted:** a checklist derived from
   existing fields, no new status, with "supported, switched off" as a display state.
2. **Human confirmation on Google keys.** E1's sentence ("You will not automatically
   bypass any requests for human confirmation.") is read as the provider's own
   confirmation requests: a request the API or the program marks as needing a person is
   never auto-answered on a Google key lane. The session's own tool-approval policy,
   including `toolApproval: bypass`, stays allowed there.
3. **A one-shot headless task is ordinary headless use** (Decision 1, R6); the
   program is never the inference backend of a caller's own loop or pipeline.
4. **The runner does not model who owns a sign-in** (R7), and routing chooses among
   hosts, never among accounts on one host (the routing boundary under D2).

## Open item

- **Usage reading frequency.** The default stays on demand and at session start, with
  no periodic reading (D3.2), until the provider's developer relations confirms a
  frequency. No ruling changed it.

  > **Amended 2026-12-03 by
  > [`ADR-2026-12-03-usage-read-interval-on-the-policy-push.md`](ADR-2026-12-03-usage-read-interval-on-the-policy-push.md).**
  > The default is unchanged: on demand and at session start, with no periodic
  > reading unless one is asked for. That record decides who may ask for a periodic
  > read (the host configuration, or a tenant through the policy push) and how several
  > asks combine. It does not settle whether scheduled reading by a third-party tool is
  > safe, so this item stays open.

## Amendment 2026-12-19 — interactive sessions via an ACP console bridge

**Status:** Accepted 2026-12-19. Implemented in
[`donmai` pull request #1288](https://github.com/RenseiAI/donmai/pull/1288).
The affected-document updates listed below land with this amendment.

### Context

Under D1.4, the `antigravity` adapter declared `SupportsInteractivePTY: false` because
wrapping the `agy` CLI or its own full-screen interface in a pseudo-terminal violates
R1 and was explicitly rejected. Because interactive admission gates on
`SupportsInteractivePTY`, requesting an interactive `antigravity` session was denied
with `capability_unsupported` on field `interactive`, and the provider's prepare path
refused interactive `Spawn` and `Resume`. Users could not attach to an `antigravity`
session, send turns interactively, answer attended permission prompts, or watch the
session in the shared interactive viewer.

### Decision

Interactive `antigravity` sessions are accepted as a **donmai-owned ACP console
bridge**, keeping `agy` itself strictly on ACP over pipes:

1. **Console process under the PTY, `agy acp` over pipes.** The PTY child is a hidden
   donmai self-exec subcommand (`donmai harness-console antigravity`), not the `agy`
   binary. That console launches `agy acp` as a child over pipes (never a terminal),
   reusing the exact same binary resolution, environment rules, flags, event mapping,
   permission evaluation, steering, cancellation, and resume/load logic as headless
   mode. `agy` never sees a TTY and its full-screen UI is never invoked; D1.4's
   prohibition on PTY-wrapping `agy` and binding rules R1 through R7 stand unchanged.
2. **Manifest and capability meaning.** The `antigravity` manifest sets
   `SupportsInteractivePTY: true` to mean that donmai hosts its own interactive
   terminal console for the harness, not that the program's own UI runs under a
   terminal. It adds `PromptModeHumanControlled` profiles for prompt delivery and tool
   lifecycle while keeping `NoticeDelivery: acp`.
3. **Turns, notices, and attended permissions.** The console presents a line-oriented
   chat interface with sanitized output rendering (program text is never written raw to
   the PTY). Submitted lines become `session/prompt` calls (steering when a turn is
   already running); Ctrl-C during a turn sends `session/cancel`; Ctrl-C at an idle
   prompt or EOF ends the session. Runner notices travel from the interactive runner
   leg to the console over a dedicated control file descriptor and are delivered as
   `session/prompt` (queued at line-composition boundaries so notices never interleave
   with human input). Structured `agent.Event` records flow back to the runner as
   NDJSON over a dedicated inherited file descriptor rather than being scraped from
   screen output. Deny-listed tool permissions are refused first from resolved policy;
   ask-listed requests prompt the person in the console, emit
   `MarkerApprovalPending` and `MarkerApprovalResolved`, and default to deny if still
   pending at stop.
4. **Compliance invariants (D6 extended).** Automated compliance tests additionally
   assert that the PTY child's `argv[0]` is the embedding binary (never the resolved
   program path), that the program is started with `acp` as its first argument, and
   that the program's stdin, stdout, and stderr are pipes rather than a terminal.

### Consequences

- **Attach, recording, and session-shim survival.** Because the console runs as a
  standard child of the interactive PTY host (`ptyhost` / `ptycli`), interactive
  `antigravity` sessions reuse `interactive-attach-v1`/`v2` viewers, VT snapshots and
  recording, and per-session shim ownership without special-casing. Replacing the
  daemon process mid-session leaves both the console and its `agy acp` child running,
  and re-attaching viewers see prior scrollback through snapshot and tail.
- **Resume semantics.** Interactive `Resume` (and `InteractiveSpec.ResumeExisting`)
  reopens the program session through `session/resume`, falling back to `session/load`
  when only load is advertised. Replayed history from `session/load` is rendered into
  console scrollback marked as history and is not re-emitted as new-turn events. A
  program advertising neither fails closed with `ErrUnsupported` and starts no new
  session. Every exit path (EOF, Stop, crash, sign-in required, quota or suspension
  refusal) emits exactly one terminal `ResultEvent`, and sign-in-required messages
  never print links or codes (R3). Cost continues to be reported only when usage is
  provided (unknown stays unknown, never zero).
- **Still unstable until live sign-in smoke.** The manifest keeps
  `Stability: unstable` and `ExplicitSelectionOnly: true` until the account holder
  completes a live sign-in smoke driving an interactive turn on their own account (D5
  acceptance step; no automated agent runs against a personal sign-in). Skills, hooks,
  workspace rule restrictions, and prompt-replacement refusals remain `unsupported`
  per D1.5.
- **Implementation.** Landed in
  [`donmai` pull request #1288](https://github.com/RenseiAI/donmai/pull/1288).

### Affected documents (updated with this amendment)

- `ADR-2026-07-12-interactive-pty-session-host.md`: dated note clarifying that `agy`
  itself remains strictly over ACP pipes and is never PTY-wrapped, while interactive
  sessions host a donmai-owned console bridge under the PTY host.
- `ADR-2026-08-06-harness-adaptation-plan-and-receipt.md`: Antigravity row updated to
  include the interactive ACP console bridge, human-controlled profiles, and attended
  permission prompts while preserving the no-PTY-wrapper rule for `agy`.
- `001-layered-execution-model.md`: dated note under the harness-family callout noting
  the ACP console bridge for interactive sessions.
- `README.md`: ADR index entry updated with the 2026-12-19 amendment.
