---
status: Accepted
date: 2026-12-01
boundary: shared
split: sibling-extensions
amends: ADR-2026-06-06-two-axis-provider-model.md, ADR-2026-07-05-self-referential-stdio-mcp-in-box-capability.md, ADR-2026-08-03-cli-noun-tree-fleet-retirement.md, ADR-2026-08-16-one-session-substrate-and-typed-event-spine.md, ADR-2026-06-03-batch-work-type-category.md, 001-layered-execution-model.md
---

# ADR-2026-12-01 — Retire `run`: one session vocabulary for every surface

**Status:** Accepted (2026-12-02, product-owner acceptance). It changes words,
not behaviour. The affected-document edits landed in the accepting commit, with
the larger prose sweeps left as dated amendment notes and listed under
"Follow-up edits". No synchronized region changes. Nothing here is built yet.
**Date:** 2026-12-01
**Boundary:** shared. This record is canonical for the words, the session type
rule, the five sources of work and the open binary's command and contract words.
The screens, routes, metering and rename order of a hosted control plane live in
the mirrored stub in the platform corpus. Wire shapes (id format, status set,
routes, scopes, event names) belong to the companion record on public contracts.
**Authors:** architecture lane (vocabulary record), for the product owner

## Decision

1. **The unit of work is a session.** A session is one execution of a workflow:
   a person steering an agent, an agent working alone, or a workflow with no
   agent. It has one id, one page and one cost line. "Run" is retired for
   anything this system executes. It stays only for third-party objects (a CI
   provider's workflow run) and as the plain verb for executing a program or
   command on a host.
2. **Every session has exactly one type, fixed at admission:** **Interactive**
   (admitted for a person to attach and steer an agent), **Headless** (an agent
   runs in the session itself and no person is attached), **Agentless** (no
   agent runs in the session itself). The type is
   derived by the control plane from admission facts, stored once on the
   session, never supplied by a caller and never recomputed.
3. **"AI steps" is a marker, not a type:** a boolean set at admission when the
   session's workflow contains a step that calls a model directly.
4. **Every session records one source of work**, also fixed at admission:
   `harness`, `chat`, `workflow`, `tracker` or `agent` (D4). A tracker is one
   source among five, not a precondition.
5. **The Inbox is the one view of sessions.** Every session a viewer may see is
   found there, narrowed by the scope the viewer has navigated to (org, team,
   project) and by session filters. There is no separate session list.
6. **Agent-to-agent mail is "messages", not an inbox.** The agent verb that
   reads what was sent to you is `messages`, not `inbox`, so "inbox" keeps one
   meaning (owner ruling, 2026-12-01).
7. **Service work** is metered platform work for one tenant that is not a
   session (the corpus's "batch work"). **Maintenance** is work for no tenant
   that spends nothing for one, never billed.
8. **The old words leave on one schedule:** all human-read text first, wire
   names once, in the single contract cut defined by the public-contracts
   record, with hidden aliases only where released binaries or stored data
   would otherwise break.

## Context

The noun "session" is ruled, but no surface says it consistently. One
execution is labelled a run, a workflow run, an instance, a dispatch, an
inference or a seat depending on the screen. The corpus itself defines "run"
twice: as one harness on one endpoint (`ADR-2026-06-06` D2) and, in prose, as an
execution (`001` Principle 2: "A run with no tracker work item has no stage").
"Inbox" names both a list of sessions and an agent's message queue. The open
binary's code-intelligence tools carry a retired prefix (`af_code_*`,
`donmai/internal/codeintelcontract/contract.go:13-19`). The three ruled session
types appear in no client.

The product is not yet public. Renaming now costs strings and one coordinated
release. Renaming after outside users arrive costs every saved script, agent
configuration and link.

## D1 — The glossary

Status: **Ruled** (an owner ruling decides it) or **Decided** (this record
decided it and the owner accepted the record on 2026-12-02).

### Units of work

| Term | Replaces | Meaning | Status |
|---|---|---|---|
| **session** | run, workflow run, instance, workflow instance, execution, execution shell, seat, agent run | One execution of a workflow, with one id, one page, one cost line | Ruled |
| **Interactive** | live session | Admitted for a person to attach and steer an agent | Ruled |
| **Headless** | dispatch (as a kind), typed dispatch, background, unattended | An agent runs in the session itself and no person is attached; includes dispatched and child sessions | Ruled |
| **Agentless** | workflow run (as a kind), inference (as a kind), automation | No agent runs in the session itself (it may start child sessions that run agents) | Ruled |
| **AI steps** | inference (as a label) | Marker: the workflow has a step that calls a model directly | Ruled (marker); name Decided |
| **child session** | spawned session | A session that another session, or its workflow, started on purpose | Decided |
| **work item** | | An agent-sized unit of a story or request; the unit of dispatch | Decided |
| **attempt** | | One session's work on one work item; the grain of outcome data | Decided |
| **sub-agent** | | A helper inside one session using the harness's own tools; not a session | Decided |
| **node** / **step** | phase, tier (as positions) | Node is the word in a workflow definition; step is what executed in a session | Decided |
| **service work** | batch work, background workload | Metered platform work for one tenant that is not a session | Ruled |
| **maintenance** | | Work for no tenant that spends nothing for one; never billed | Decided |
| **pairing** | run (`ADR-2026-06-06` D2) | One harness cell times one model-endpoint cell | Decided |
| **evaluation** | eval run | One scored execution of an evaluation suite | Decided |

### Verbs

| Verb | Use | Status |
|---|---|---|
| **start** | The human verb for any session (buttons, docs) | Decided |
| **dispatch** | The command and tool verb for starting a Headless session; never a noun or a type | Decided |
| **stop** | End a session. Replaces cancel, kill, abort and halt for sessions. The reason travels as the `statusReason` of the ended status | Decided |
| **run** | Only for executing a program or command on a host ("run the tests", `host run`) | Decided |

### Agents, messages and attention

| Term | Replaces | Meaning | Status |
|---|---|---|---|
| **agent** | seat, worker (in user text) | The coding agent inside a session: harness plus model | Decided |
| **harness** | provider (for an agent program) | The agent program a session runs | Decided |
| **message** | dispatch (A2A), mail | An A2A message between sessions, or to a person | Decided |
| **messages** (agent verb) | `inbox` (planned verb), a2a inbox, mailbox | Read the messages addressed to you | Ruled |
| **Inbox** | session list, sessions list, runs list | The one view of all sessions a viewer may see | Ruled |
| **Needs you** | needs input, blocked | The Inbox filter for sessions waiting on a person's approval or answer | Decided |
| **approval** / **question** | human query, owner decision | A person must decide (approval) or answer (question) | Decided |
| **record kinds** | | What `record` writes: `decision`, `handoff`, `checkpoint`, `note`, `working_state`, `candidate` (`working_state` goes to the session's working-state store, the rest to the program ledger) | Decided |
| **verdict** | | A judgement on a piece of work, by whoever judged it: the agent on its own turn, a reviewer, a gate. One meaning. The turn-result field keeps the name `verdict` (owner ruling, 2026-12-02) | Ruled |
| **top-level session** | root session | A session with no parent session (the session identity and coordination record, D1 rule 9) | Decided |
| **top-level actor** | | A top-level session that a control plane's autonomy policy trusts with high-risk actions on a trusted model. The policy defines it and its rights | Decided |
| **coordinator** | top-level coordinator, top coordinator | A top-level session holding a program's coordinator role. Only a top-level session may hold the role, so "top-level coordinator" is a synonym and is not used | Decided |

### Scope

| Term | Meaning | Status |
|---|---|---|
| **org** | The top container. "Organization" in headings, `org` in short labels and on the wire | Decided |
| **team** / **sub-team** | A group of people that owns projects; a sub-team is a team inside a team. How many teams and sub-teams an org may have is set by a control plane's plan and quotas | Ruled |
| **project** | A unit of work with repositories, workflows and settings | Decided |
| **settings level** | One level of the cascade System → Plan → Org → Team → Project → Workflow → Session ("scope" stays for key permissions and sharing). Account and Org are one level | Ruled (chain); word Decided |

### Limits, model access and landing

| Term | Meaning | Status |
|---|---|---|
| **limit** | The umbrella word for any bound | Decided |
| **budget** | A value a user sets for a level or a session; it only tightens what the level above allows | Decided |
| **ceiling** | The upper bound a level sets for the levels and sessions below it, for example a parent's effective constraints on a child | Decided |
| **install** | Take a pinned, versioned copy of authored content: an agent card, a skill or a workflow. Never used for models | Ruled |

The words a composing control plane uses for its commercial limits (plans,
quotas, entitlements, plan pools and their refusals), for model access
(enabling models for an organization) and for its landing trains belong to that
control plane's corpus, which keeps them consistent with this record.

The seven agent verbs keep their ruled set with one word changed (D3):
`here`, `tell`, `ask`, `messages`, `record`, `succeed`, `coordinator`.

## D2 — How a session's type is derived

The control plane derives the type once, inside the one admission boundary of
`ADR-2026-08-16`, from facts it already holds:

1. Admitted for a person to attach and steer (session mode `human_controlled`
   in the execution cell) → **Interactive**.
2. Otherwise, an agent runs in the session itself → **Headless**.
3. Otherwise → **Agentless**.

Rules that follow:

- **Fixed at admission.** A person who later attaches to a Headless session to
  steer it does not change its type; the attachment is live state, shown
  separately. Counting, filters and history never move.
- **Never caller-supplied.** A launch request cannot claim a type. A request
  that names one (for example a `type` argument on a child-dispatch tool) is a
  request for a session of that kind, which admission grants or refuses; the
  stored type is still derived.
- **The admission kind is not the type.** The admission kind union of
  `ADR-2026-08-16` D1 stays an internal storage discriminator. Many admission
  kinds map to one type.
- **One agent per session** (owner ruling, 2026-12-01). One workflow execution
  has one session, and a session runs at most one agent. A workflow's further
  agents run as child sessions of it. A workflow whose only agent runs in its
  own session is Headless; a workflow with several agent steps is an Agentless
  parent with Headless children. A child session is one that another session,
  or its workflow, started on purpose. How the stored records realize this is
  decided by the one-session record (D4); this record fixes only the words and
  the derivation.
- **Spellings shared with other records.** `type` on the wire is lowercase
  (`interactive`, `headless`, `agentless`) and Title Case on screen. The marker
  is `aiSteps` (column `ai_steps`). The session status values and their
  `statusReason` sets are owned by
  `ADR-2026-12-01-session-status-set-and-opaque-session-ids.md` D2 and are not
  restated here; the reasons a session waits use that record's words. A session
  id is `ses_` plus the generator body fixed by the public-contracts record.
  `parentSessionId` names a child's parent; a move's predecessor is a chain
  link, not a parent. Settings level kinds are `system`, `plan`, `org`, `team`,
  `project`, `workflow`, `session`; a sub-team is a repeated `team` level. New
  enum lists use snake_case.
- **Clients decode tolerantly.** A value of `type`, `source` or status a client
  does not know is shown as "Other", never a decode failure.

## D3 — The agent message queue is "messages"

"Inbox" names the one view of sessions (item 5 of the Decision). The queue of
A2A messages addressed to an agent or a person is **messages**:

- The agent verb is `messages` (read, with a cursor). `tell` and `ask` send.
- A person's messages appear in a Messages view, not in the Inbox. A session
  that has asked a person a question appears in the Inbox under **Needs you**.
- Every name follows: a command, tool, field or screen that reads the queue
  says `messages`; one that sends says `tell` or `ask`. Nothing on the wire, in
  a tool name, a command or a field uses "inbox" for the queue. The verb
  schemas belong to the session identity and coordination record.
- Retired spellings: the `inbox` verb as planned, `a2a inbox`, `mailbox`,
  `mailbox-send` (`tell`), "Dispatches" for A2A traffic.

This was ruled on 2026-12-01; the alternatives are recorded as rejected in
"Alternatives considered".

## D4 — Five sources of work

Work reaches the system from five sources. Each has a stable wire value
(lowercase) and a display label. A session records the source of the request
that admitted it.

| Value | Label | Work arrives from | Typical type |
|---|---|---|---|
| `harness` | Harness | A person working in an agent harness directly, from a terminal, web or mobile client | Interactive |
| `chat` | Chat | A message in a chat or messaging integration | Headless |
| `workflow` | Workflow | A workflow started on its own: a person filling its input parameters (which are the prompt), a schedule, or a webhook | Any |
| `tracker` | Tracker | An issue tracker: Linear, GitHub, Jira, or a spreadsheet used as one | Headless |
| `agent` | Agent | An agent or program calling the API, the MCP tools or a plugin, including another session starting a child session | Headless |

Rules: the source is the origin of the work, not the transport; a trigger
belongs to the source of the provider family that fired it (a tracker event is
`tracker`, a chat message is `chat`, a schedule is `workflow`). Sources are
an open set on the wire; a new one is an additive value. "BYOA" is not a
source name and is not used anywhere (D6).

## D5 — Words on the wire and in commands

This record fixes the words. The public-contracts record fixes the shapes.

| Today | Becomes |
|---|---|
| `instanceId`, `runId` (for a session) | `sessionId` |
| kind or class fields (`typed_dispatch`, `workflow_run`, `inference`, `peer`) as a session label | `type`: `interactive` \| `headless` \| `agentless`; `aiSteps`: boolean; `source`: D4 values. `peer` rows are messages, not sessions |
| `cancelled`, `canceled` (as a session end) | ended status `stopped`, with a `statusReason` |
| `parentSessionId` variants | `parentSessionId` |
| `--instance` (selects a local install) | `--install` |
| `donmai agent run` (one foreground agent session) | `donmai session start` |
| `workflow run`, `workflow instances` (in any composing CLI) | `workflow start`, `workflow sessions` |
| `session list` that lists one type | `session list` lists every type; `--type` and `--source` filter |
| code-intelligence server `af-code-intelligence`, tools `af_code_*` | server `donmai-code`, tools `code_get_repo_map`, `code_search_symbols`, `code_search_code`, `code_check_duplicate`, `code_find_type_usages`, `code_validate_cross_deps` |
| collection tools `record_*` | `collection_*` (frees `record` for the agent verb) |
| `parked --verdict` (a parked-state filter, not a judgement) | `parked --state` |

Internal identifiers that never reach a user or an outside integrator (for
example the `agent_sessions` table, `BatchJobSpec` and `batchKind` on the worker
protocol) keep their names until their code is touched for another reason.

## D6 — Retired names

Never introduced again on any surface: `run` (for a session), `instance` (for a
session, a host or a sandbox: use session, host, sandbox), `seat`, `execution
shell`, `inference` (as a session label), `dispatch` (as a noun or type),
`fleet` (already retired by `ADR-2026-08-03`), `af`/`agentfactory` prefixes,
and `BYOA`. Persisted enum values that carry a retired word are renamed by a data
migration in the contract cut, not by a doc edit.

## D7 — Rename order and how long old words work

1. **Human-read text first:** clients, command help, docs, agent guides and
   tool descriptions adopt D1 in a later change. No wire change.
2. **Additive wire first:** the stored `type`, `aiSteps` and `source` fields,
   the new tool names (listed beside the old ones, the old marked
   "Deprecated:" with their replacement) and the `messages` verb ship before
   the cut, so configurations move before anything is removed. The
   `collection_*` tools ship in the same release as the `record` verb, with
   `record_*` listed as "Deprecated: use `collection_*`", so agents are never
   offered `record` with two meanings without a pointer.
3. **One contract cut removes the old wire words**, with the workflow format
   cut, in one paired release of the open and composing binaries.
4. **Aliases:** only where a released binary or stored data would break. A
   hidden CLI alias lives one release and declares its removal version at
   creation (`ADR-2026-08-03` D5.4); the release gate that enforces it is built
   before the cut. Wire fields and routes get no aliases.

## Public contract and implementation

Public (this corpus): the D1 words, the D2 derivation rule, the D4 source
values, the D5 open command and tool names, the D6 retired list. Implementation
(a composing control plane): which screens and routes say what, how the Inbox
filters are spelled, metering and pricing by type and source, and the order in
which its own clients rename. Those live in the platform corpus's stub of this
record.

## Consequences

### Positive

- One word per thing across clients, commands, docs and agent text. Agents stop
  copying retired words into code and tracker text.
- Session counts by type and source become possible without guessing from
  labels.
- The `af_code_*` and `af-code-intelligence` frozen names leave before outside
  agent configurations depend on them.

### Negative

- One breaking release touches every client and every agent configuration that
  names a tool. Live coordinator configurations must move to the new tool names
  during the overlap.
- Stored session rows need their persisted labels mapped or migrated.

### Risks

- A type fixed at admission can surprise a person who attaches to a Headless
  session and expects it to show as Interactive. Mitigation: the session page
  shows "person attached" as live state.
- Aliases that outlive their declared removal version. Mitigation: the D5.4
  gate is a precondition of the cut.

## Alternatives considered

- **Rename every surface at once, wire included, now.** Rejected: iOS-style
  clients that ship through a store, released binaries on hosts and live agent
  configurations need the additive step first.
- **Rename human text only and keep old wire names forever with aliases.**
  Rejected: the wire is what outside users depend on, and the product has none
  yet; permanent aliases keep two vocabularies alive.
- **Keep "run" as an internal word.** Rejected: internal words leak into agent
  guides, help text and tracker comments, which is how the retired words
  spread today.
- **Type as caller input, or recomputed from live attachment.** Rejected:
  callers could mislabel work, and a type that changes after the fact breaks
  counts and filters.
- **Agent queue named `mail` or `mailbox`.** Rejected (ruling of 2026-12-01) for one noun:
  the glossary already calls the thing a message, and a person's view of the
  same objects is "Messages". `mailbox` also keeps the old `mailbox-send`
  spelling alive.
- **Keep `inbox` for both** (the status quo). Rejected: the ruled Inbox is the
  session view.
- **Source named `direct` instead of `workflow`.** Rejected: "direct" says
  nothing about where the work came from; a workflow started on its own inputs
  is the source.
- **One Headless session holding several agents.** Rejected (ruling of
  2026-12-01): a session's agent, harness, host and cost line would become
  plural.
- **Rename the turn-result `verdict` to `outcome`.** Rejected (ruling of
  2026-12-02): "outcome" already names the four stage outcomes the verdict is
  mapped into (see "Why `verdict` stays").

## Affected documents

Edited in the accepting commit (2026-12-02). Where an edit is a wide prose
sweep, the accepting commit landed a dated amendment note and the full edit is
listed under "Follow-up edits".

- `001-layered-execution-model.md` — Principle 2: "A run with no tracker work
  item" → "A session with no tracker work item"; Layer 3: "batch work" → "service
  work" in prose (wire names unchanged); add a short "Terminology" note pointing
  at this record and stating that the engine-level "agent session" is the agent
  inside a session.
- `ADR-2026-06-06-two-axis-provider-model.md` — D2: the product of one harness
  cell and one endpoint cell is a **pairing**, not a run.
- `ADR-2026-07-05-self-referential-stdio-mcp-in-box-capability.md` — "Frozen
  names" amended to the D5 names, with the old names listed as deprecated
  aliases until the cut.
- `007-intelligence-services.md` — the annotation naming `af-code-intelligence`
  and `af_code_*` follows the amendment above.
- `ADR-2026-08-03-cli-noun-tree-fleet-retirement.md` — note under D5.4: the
  gate is a precondition of the contract cut and covers every alias this record
  creates.
- `ADR-2026-08-16-one-session-substrate-and-typed-event-spine.md` — note under
  D1: the admission kind union is internal; the product type is D2 of this
  record. "Workflow run" → "workflow session" in prose.
- `ADR-2026-06-03-batch-work-type-category.md` — banner: the category is named
  service work in prose; `batchKind` stays on the internal worker protocol.
- `ADR-2026-06-02-interactive-agent-run-mode.md` — banner: "run mode" reads as
  "session mode"; the file name is historical.
- `011-local-daemon-fleet.md`, `013-orchestrator-and-governor.md`,
  `014-tui-operator-surfaces.md` — "run" as a noun for a session → "session"
  (prose only).
- `scripts/retired-claim-lint.sh` — a rule that flags "run" used as a noun for a
  session in new prose, quoted forms exempt.

## Follow-up edits

- `011-local-daemon-fleet.md`, `013-orchestrator-and-governor.md`,
  `014-tui-operator-surfaces.md`: the prose sweep of "run" as a noun for a
  session (a note landed at the top of each).
- `ADR-2026-07-05-self-referential-stdio-mcp-in-box-capability.md` and
  `007-intelligence-services.md`: rewrite the frozen names to the D5 names when
  the new tools ship (a note landed beside each).
- `scripts/retired-claim-lint.sh`: the rule that flags "run" as a noun for a
  session in new prose, with quoted forms exempt. Deferred because a pattern
  that tells the noun from the verb needs its own self-test.

## Earlier records

Amends the five records named in the frontmatter as listed above. Supersedes
nothing. Must stay consistent with the companion public-contracts record
(shapes and the id generator),
`ADR-2026-12-01-session-status-set-and-opaque-session-ids.md` (the status set
and opaque ids) and the platform's one-session record (one stored session,
one id, one agent per session), the
agent-identity and seven-verbs record (which must use `messages`), and the
presentation record (tolerant decoding).

## Work it unblocks

- Human-text renames on every client and in docs and agent guides.
- The stored `type`, `aiSteps` and `source` fields at admission.
- The new code-intelligence tool and server names beside the old ones.
- The `messages` verb in the seven-verb surface.
- The D5.4 alias-removal release gate.

## Owner rulings (2026-12-01 and 2026-12-02)

The product owner accepted the recommendations he did not call out: "Any of the
24 decisions I haven't called out here I agree with your recommendation." Two
of them bind this record:

- The agent message queue is called `messages`; "Inbox" means only the view
  where all sessions are found (D3).
- One agent per session; a workflow's extra agents run as child sessions (D2).

Later the same evening the owner agreed with two reviews "across the board":
for models, "install" stays only for agents, skills and workflows (D1); the
other model and landing words belong to a composing control plane's corpus.

On 2026-12-02 the owner answered the remaining question, renaming `verdict`
to `outcome`, as recommended: the word stays.

## Why `verdict` stays

The turn-result field keeps the name `verdict`, defined once as "a judgement on
a piece of work, by whoever judged it". An earlier recommendation was to rename
it so "verdict" stays a ledger word. The code argues against it: the open turn
result's `verdict` (`passed | failed | blocked`,
`donmai/runner/manifest.go:146-153`, `donmai/agent/types.go:1134-1137`) is the
input that the card's completion contract maps to one of four stage
**outcomes** (`success | failure | blocked | close`,
`ADR-2026-11-02-stages-roles-and-stage-cards.md` D1, `013` "Card dispatch").
Renaming it would make "outcome" name both the input and the output of that
mapping, and "outcome" is also the name of the outcome record. A ledger verdict
and an agent's turn verdict are the same kind of thing, so one meaning
survives. This record asks no further questions.
