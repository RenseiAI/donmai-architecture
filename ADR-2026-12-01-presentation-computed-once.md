---
status: Accepted
date: 2026-12-01
boundary: shared
split: inline-addenda
amends: ADR-2026-11-20-harness-interaction-contract.md, ADR-2026-11-23-session-view-attach.md
---

# ADR-2026-12-01 — Presentation computed once: a `present` block on every session item, and an open adapter conformance kit

**Status:** Accepted (2026-12-02, product-owner acceptance). The affected-document edits landed in the accepting commit. Nothing here is built yet.
**Date:** 2026-12-01
**Boundary:** shared. Canonical here: where presentation is computed, the `present` block, the item status set, the session row and lenses, forward-compatible decoding, the sensitivity rules for tool bodies, the access levels a composing control plane must honour, and the adapter conformance kit. The platform corpus carries a mirrored stub with the hosted delta inline: which client is the reference, storage and serving of raw payloads, where the access levels are set, and the order in which hosted clients move.
**Authors:** architecture lane, for the product owner
**Code cited:** `donmai` at `57387f15`; t3code at `4328d9c95c` (read only).

## Decision

1. **Presentation is computed once, where the item is produced, and sent with every item.** The title, one-line summary, icon token, tone, emphasis, collapse default, grouping key and fold role of each item the runner records are computed in Go by `agent/present` beside the normalizer, recorded with the item, and served by every view. Clients lay out and draw. They never derive a label, pair a call, fold a group or classify a tool.
2. **One spec, generated native code, never a hand-kept twin.** Everything in presentation that is a table or a template (tool families and name lists, the input key shown per family, title forms, status words, tones, icons, the row, group and turn-fold titles, number formats, the presentation version) is one **presentation spec** in the open repository. A generator turns it into a native Go file and a native TypeScript file, which each consuming repository commits and checks for drift. The few procedures a table cannot express (P10.3) are a named Go library used only by the runner, because only the runner presents tool items. Items only a control plane originates are presented by that control plane with its generated code. Stored items are never re-presented. No WebAssembly, no JavaScript engine inside Go, no run-time interpretation. This replaces the "two implementations" of `ADR-2026-11-20` D5 (P1).
3. **The contract is neutral and open.** The item and present-block schema, the rule table, the input-to-output vectors and the generator live in one versioned directory of the open runtime repository. Every implementation runs the vectors that apply to it (P10).
4. **The vectors are the conformance surface.** Where existing renderers disagree, the reference client's behaviour is written into the vectors, and the vectors win over every client.
5. **Item statuses gain `waiting` and `cancelled`, and a separate `nonExecution` reason** says why an item never ran. This amends `ADR-2026-11-20` D4 in this record.
6. **Every decoder tolerates what it does not know.** An unknown kind, enum value or field never fails a decode. Because the producer sends presentation, an old client can still show a new kind.
7. **The adapter conformance kit is an open deliverable**, documented well enough that a team outside the project can write an adapter and prove it, seeded from t3code's replay transcripts (MIT).
8. **Content and raw payloads are shown according to two access levels and the tool's sensitivity class.**

## Terms

- **Item:** one unit of a session's record in its latest state (`ADR-2026-11-23-session-view-attach` A3): a message, a tool call with its result, a plan, a request.
- **Present block:** the presentation fields attached to an item (P2).
- **Vectors:** the checked-in input and expected-output cases that every presentation implementation must pass (P10).
- **Presentation spec:** the schema of the presentation shapes, the rule table (mappings and templates, no logic) and the vectors, from which native code is generated (P10).
- **Control-plane item:** an item no runner records, which only a control plane creates: a workflow gate and its decision, an admission, move or capacity notice, a workflow step's own item.
- **Lens:** one way of showing a session on its single page: Conversation, Terminal, Inspect, Recording (P5).
- **Row:** a session's line in a session list such as an Inbox (P5).
- **Raw payload:** the harness's own message, before normalization (`raw` in D4).
- **Sensitivity class:** the ladder `open`, `internal`, `restricted`, `privileged` defined for nodes by `ADR-2026-12-01-engine-contracts` D1.4.

## Context

Each harness emits its own shapes. The accepted contract (`ADR-2026-11-20`) normalizes them once, in the adapter, into event model v2. It then keeps two copies of the presentation rules: Go `agent/present` (`agent/present/tool.go:13-44`) and a second implementation in another language pinned by a copied vector file. In practice every consumer drifted:

- the runner's activity poster flattens v2 into a coarser shape before it leaves the host, so every downstream reader rebuilds labels from that shape;
- the tool-family table exists in four copies that disagree (web search is `search` in one, `web` in another);
- the two local host watches have separate summarizers;
- durations, group summaries, titles and status words differ by client;
- one client's decoder fails the whole page on an unknown enum value.

A third language (Swift) has become a third implementation. Each new harness or tool name needs an edit in every client. Pinning more twins with more vectors bounds this but never ends it: vectors only cover what they encode, and an old client cannot learn a new kind.

The harness set this record must serve: full parity first for Claude Code, Codex, Pi (the catch-all for models without a native harness) and Muse (Meta's harness, which carries Meta's model); best-effort opencode, Gemini and Ollama; the `acp-generic` driver for the long tail (`ADR-2026-07-24-acp-posture`). Model providers are expected, in time, to contribute adapters for their own harnesses. That only works if the adapter contract is clean, documented and tested by a kit an outside team can run alone.

Prior art is t3code (MIT, © 2026 T3 Tools Inc.), which already normalizes Claude, Codex, Pi, Muse, opencode and the ACP family into typed turn items with recorded replay transcripts. P9 says what this record takes from it and where it differs.

## P1 — Where presentation is computed

1. **Runner items: code, in Go, once.** `agent/present` presents every item the runner records: everything an adapter normalizes, and every message the runner delivers to the harness (an operator's steer or follow-up, a message from another agent), because the runner is the single writer of the record (`ADR-2026-11-23-session-view-attach` A1). That is nearly every item a session has. `agent/present` is pure Go: standard library only, no I/O, no clock (a caller passes `now`), deterministic. The block is recorded with the durable event; the journal, the local daemon's view and a control plane's stored view carry it as received. Transient updates carry no block.
2. **Shared rules: one spec, generated into native code.** The tables and templates of presentation are the rule table of the presentation spec: tool families, their name lists, the input key shown per family and title forms; session status and reason to word, tone, icon and emphasis; `waitingOn` kinds to text templates; the group-title and turn-fold templates with their ranking rule; the formatting rule; item status and `nonExecution` to tone, standalone and fold role; a workflow step item's title and icon from its node specification; and the presentation version. The generator emits a Go file (used by `agent/present`, the runner and the local daemon) and a TypeScript file (used by a control plane to build groups, turn folds and rows in its stored view and to present its own items). Generated code is native: no data file is parsed and nothing is interpreted at run time.
3. **Control-plane items: presented by the control plane, natively.** Each item kind has one producer, named in the kind registry, so it has one presenter. Control-plane items are always `standalone`, so they never join a group of runner items. Their wording comes from the generated code. A control plane keeps vectors for kinds that exist only in its own product, in the same format, in its own repository.
4. **No re-presentation.** A stored item keeps the block it was recorded with; `present.v` says which version made it. Improved labels apply to new items, and old ones age out with retention. A fix that must reach stored items, such as a summary that showed too much, is applied as a redaction: the summary or bodies are cleared and `redacted` is set. A redaction needs no presentation code.
5. **Clients own layout, glyphs mapped from icon tokens, colours mapped from tone and emphasis, locale formatting of numbers, and accessibility traits. Nothing else.** No client carries a tool-name table, a pairing rule, a folding rule or a summary template.

**What a control plane gains and gives up.**

- **Performance.** Its read path does no presentation work: blocks arrive presented, and rows, groups and folds are stored when written. Writing a row or a group is generated native code in its own language, in process, with no module to load and no cold-start cost.
- **Iteration.** A change to tool presentation ships with the next runner release and needs no control-plane deploy. A change to the rule table reaches the control plane with one version pin bump and one generator run; its drift check and the vectors confirm it. A change to its own items' wording, or a new kind only it produces, is its own change, tested by its own vectors.
- **Given up.** Stored items keep their old labels until they age out; a better label cannot be applied backwards, only a redaction. A new runner item kind is a change in the open repository first. A control plane cannot reshape the shared rules alone; it proposes the change to the spec. It cannot present a tool item, because the procedures behind tool items exist only in Go.

**If a control plane ever must present tool items** (for example, if re-presenting stored items is later required), it adds a native library of the named procedures in its own language, held to three rules: the vectors cover every branch of every procedure; a procedure change and its new vectors land in the same change; and its CI fails when the vectors' hash differs from the pinned spec. That library would be a second hand-written implementation, kept in step only by the vectors. Today's procedures are about 140 lines of Go, small enough for that. The planned command classifier (P10.3) is not: a port of it would be two large implementations, so command items would then be re-presented by a Go worker off the request path, or not at all.

## P2 — The present block

| Field | Meaning |
|---|---|
| `v` | `presentVersion`. Bumped by any change to an expected output in the vectors. |
| `title` | Short name: `Bash`, `Read`, `linear › create_issue` (MCP as `server › tool`). |
| `summary` | One line, at most 160 characters: the command with its shell wrapper removed, the path, pattern, URL or description. Never contains a field the tool marks secret (P7). |
| `icon` | A token from a registry: `command`, `read`, `edit`, `search`, `web`, `agent`, `plan`, `mcp`, `message`, `reasoning`, `question`, `approval`, `notice`, `error`, `compaction`, `file_change`, `turn`, `other`. A client maps tokens to glyphs. |
| `tone` | `neutral`, `success`, `warning`, `danger`, `muted`. |
| `emphasis` | `primary` (prose, your messages, decisions), `attention` (open asks, failures, errors), `secondary` (peer messages), `quiet` (tools, status). |
| `collapse` | `collapsed`, `expanded` or `hidden` by default. |
| `groupKey` | Adjacent items with the same key fold into one group. Empty means the item never groups. |
| `standalone` | True for items that break a group and stand alone: open approvals and questions, failures and errors, notices, plans, answered questions, and every item of a turn that failed other than on a usage limit. |
| `foldRole` | In a finished turn: `answer` stays visible, `work` folds into the turn's summary, `keep` never folds (failures, open requests, running sub-agents). |
| `meta` | Short display strings in order, already formatted: `1.2 s`, `+12 −3`, `exit 1`. The numbers stay in the item's own fields. |
| `a11y` | The spoken form, when it differs from title and summary. |
| `sensitivity`, `disclosure`, `redacted` | The tool's sensitivity class, its disclosure class when it declares one, and whether anything was withheld (P7). |

**Groups and turn folds are served, not built by clients.** The view's writer (the local daemon, or a control plane's stored-view writer) builds them from the present blocks with the spec's generated templates, and the view serves each group as `{groupKey, count, title, a11y, firstItemId, lastItemId}` and each finished turn as `{turnId, title, durationMs}`.

- **Group title:** `N tool events · Bash ×2, Read ×1`. At most two names, ranked by count then first seen, then `, +K more`. The count is always printed, including `×1`. The spoken form is `3 tool events: Bash, 2 times; Read, 1 time`.
- **Turn fold title:** `Worked for {duration}`; `You stopped after {duration}` for an interrupted turn; a turn split by a steer shows `Continued for {duration}` per segment. The active turn, failed and interrupted turns, and turns with live sub-agents never fold. Folded turns are collapsed by default.
- **Sub-agents:** adjacent sub-agent items fold into one group row with a status summary. The delegation tool row is hidden once its child item exists. A parent idle on children shows `Waiting on N sub-agents`.

**Formatting rule** (fixed in the vectors; clients may change only digit grouping and separators for locale):

| Value | Format |
|---|---|
| Duration below 1 s | `850 ms` |
| Below 60 s | `1.2 s` (at most one decimal) |
| Below 1 h | `2 m 14 s` |
| From 1 h | `1 h 3 m` |
| Diff counts | `+A −D` (U+2212 minus) |
| Counts | integers; a count that is a floor is written `≥ N` |
| Money | decimal amount with currency; unknown is `—`, never `$0.00`; partial is `≥ $1.24` |
| Age | relative to `now`, computed by the client with the rule `now`, `42 s ago`, `5 m ago`, `3 h ago`, `2 d ago` |

## P3 — Item statuses and kinds (amends D4)

**Item statuses.** `started` (known, not yet running), `running`, `waiting` (blocked on an approval, a question or a child), `completed`, `failed`, `cancelled`, `interrupted`. `started` keeps its shipped wire value. The two new values are additive. These are statuses of one item inside a session; the session's own status is the eight-value set of `ADR-2026-12-01-session-status-set-and-opaque-session-ids`, which this record does not redefine.

**`nonExecution`**, on an item that never ran: `user_rejected`, `policy_denied`, `cancelled`, `interrupted`, `timed_out`. The status stays `cancelled` or `failed`; the reason says why. This replaces separate `denied` and `timed_out` statuses, which would have grown the closed set.

**Kinds and fields adopted at item level** (additive to D4, names and shapes from t3code where we had no reason to differ):

- `compaction`: token counts before and after.
- `error` as its own kind: `failure{class, code, retryable, resetAt}` with classes `usage_limit`, `provider_error`, `transport_error`, `permission_error`, `validation_error`, `unknown`, and `retry{attempt, maxAttempts, retryDelayMs}`. Presentation: `Retrying provider (n/max)`, and `Resets {time}` for a usage limit.
- `plan` gains `form: steps | document` (a markdown plan for plan mode).
- `interactive_request` gains `requestKind` (`command`, `file-read`, `file-change`, `mcp-elicitation`, `permission`, `dynamic_tool_call`, `user_input`, `auth_refresh`), the decisions `accept`, `acceptForSession`, `acceptAlways`, `decline`, `cancel`, and a `questions[]` list (options, multi-select, free answer).
- `subagent` gains `origin: provider_native | dispatched`.
- `file_change` files gain `operation` and `oldPath`; command items gain `exitCode`, `outputOmitted` and `outputIndicatesFailure`.
- Assistant messages keep `phase: commentary | final` plus a `streaming` flag.
- The runner records each message it delivers to the harness as a `message` item with `role: operator | peer`, the `sender`, and `inputIntent: turn_start | queued | steer` (t3code's `user_message` with `senderThreadId` and `inputIntent`), so steers and messages from other agents are runner items presented in Go.

## P4 — Forward-compatible decoding

1. One JSON Schema in the open repository is the source for events, items, present blocks, groups, turn folds and rows. The Go sealed union stays hand-written, with a test that proves it matches the schema. TypeScript and Swift types are generated.
2. Every decoder in every language: an unknown kind decodes to a notice that keeps its present block; an unknown enum value decodes to an explicit unknown case; an unknown field is ignored. Rendering defaults for the unknown: icon `other`, tone `neutral`, emphasis `quiet`, collapse `collapsed`. A decode never fails a page.
3. Each generated client is tested with recorded responses that carry injected unknown kinds and values.
4. The schema carries `eventModel: 2` and `presentVersion`. A breaking change needs a record and a lock-step release of the open binary and every binary that embeds it.

## P5 — The session row and the session lenses

**The row** is built by the view's writer with code generated from the spec (the local daemon in Go; a control plane in TypeScript or its own language) from the session view (`session` and `live` parts) plus facts a composing layer supplies (status, recorded cost, a tracker title). It is a mapping and a few templates, so it is all generated. Every client shows the same row.

| Field | Meaning |
|---|---|
| `title` | The session's title, else the first line of the first operator message, else the workflow name. |
| `state`, `statusReason`, `stateText`, `tone`, `icon` | One of the eight session statuses with its `statusReason`, exactly as `ADR-2026-12-01-session-status-set-and-opaque-session-ids` defines them; this record does not redefine them. Plus the display word, tone and icon. An unknown status is shown as non-terminal and neutral. A row that waits on a person has tone `warning`. A terminal row that waits on nobody recedes (`emphasis: quiet`). |
| `waitingOn` | `{kind, count, text}`. `kind` is a `waiting` reason of that record (`approval`, `question`, `gate`, `child`, `event`, `timer`, `paused`), or, when the status is `queued`, `capacity` (reason `capacity`: shared capacity is full) or `entitlement` (reason `entitlement`: the org's own limit binds), or `none`. A request for free-text input is a `question`. Example texts: `Approval: run rm -rf build`, `Waiting on 3 sub-agents`. Derived from the status, the open request, `waiting` items and running children in `live`. |
| `cost` | `{amount, currency, provenance: recorded | estimated | partial, text}` under the money rule. Never a sum of mixed provenance. |
| `harness`, `model`, `type` | Labels as recorded; `type` is the session type of the vocabulary record, `interactive`, `headless` or `agentless` on the wire and Title Case on screen. |
| `lastActivityAt` | A timestamp; the client formats the age. |
| `a11y` | One spoken line. |

A session list's "Needs you" filter is `waitingOn.kind` in `approval`, `question`. An admission refusal is not a row state: a refusal means no session was created, so there is no row, and a client presents it from the composing layer's refusal object, which this record does not define. A start that waits is not a refusal: it is an admitted session in `queued` with its reason, shown as a row. The row is recomputed on every durable event and on every status or cost change, and stored with the session, so a list read costs one stored row per session.

**The lenses.** A session has one page. Its lenses are projections of one record, the durable event stream ordered by `structuredSeq`:

- **Conversation:** the view's window rendered by the present blocks, with groups and turn folds.
- **Inspect:** the same items unfolded, with every normalized field, bodies by reference, the translation report and latest `effective_settings`, and the raw payload where the viewer's access allows.
- **Terminal:** for a session in a pseudo-terminal, the terminal byte channel (`protocol/interactive-attach-v1.md`). For any other session, its command items shown as a terminal transcript (command line, then streamed output) from the same view.
- **Recording:** the durable events replayed in sequence with their timestamps through history reads, and, for a pseudo-terminal session, its recorded byte channel aligned by time. No separate store of presentation exists for it.

The view's `session` part lists the lenses available for this session and a closed reason for each that is not (`not_pty`, `expired`, `no_access`).

## P6 — Content and raw payload access

1. Two access levels govern what a viewer sees. **Content** covers message text, reasoning text and tool input and output bodies. **Raw** covers native payloads. Each is a ladder `members`, `admins`, `none`, resolved through the composing layer's scope chain with the rule of `ADR-2026-10-05-set-broad-enforce-the-minimum` (the strongest restriction wins). Each has a System default (`members` on a hosted control plane, by the product owner's ruling of 2026-12-02); an org, and below it a project, may restrict further; no level widens what a broader level restricted.
2. A viewer without content access still gets every item's `title`, `icon`, `tone`, status and `meta`, and the full row, but no `summary` and no bodies. Items are never dropped, so counts and folds stay honest.
3. Raw payloads are kept by reference, redacted of secret-marked fields and credential patterns before storage, never filterable, and shown only in Inspect on explicit expand.
4. Reasoning text is shown when the provider's terms allow it for that provider and login type; otherwise the item carries the summary and `textWithheld: provider`.
5. On one machine, the journal keeps `raw` as today, and the local daemon serves it in Inspect to the machine's user.

## P7 — Sensitivity of tool input and output

1. Every tool item carries a **sensitivity class** (the harm ladder of `ADR-2026-12-01-engine-contracts` D1.4) and may carry a stricter **disclosure class** (`x-present.disclosure` on the tool's schema, same four values). A harmless call can return sensitive text, which is why the two are separate. **Bodies follow the stricter of the two**, called the effective class below.
2. The sensitivity class comes from the node specification when the tool is a node; else from the MCP server's declared class; else from a family default table in `agent/present`, pinned by vectors: `read`, `search`, `plan`, `agent`, `edit`, `command` → `internal`; `web` → `open`; a command whose classifier finds a network program → `restricted`; any MCP tool without a declared class → `restricted`. An unknown tool never defaults below `restricted`.
3. **Fields marked secret** (JSON Schema `writeOnly: true` or `x-secret`) are removed by the adapter before the event is journaled. They appear in no lens and no raw payload.
4. **Effective class `open` or `internal`:** the ordinary rules.
5. **`restricted`:** the summary uses only fields the tool's schema allows in summaries (`x-present.summary`); bodies travel by reference and are never inlined in a view.
6. **`privileged`:** the summary is the title plus allowed fields only, `redacted` is true, and bodies are served only in Inspect to a viewer who holds raw access.

## P8 — The vectors and the reference behaviour

1. The vectors cover every kind, status and `nonExecution` reason, the group and turn-fold templates, the formatting rule, the row, the sensitivity rules, and unknown kinds and values.
2. Where existing renderers disagree, the reference client's behaviour (named by the composing layer) is encoded. Where the reference client has no rule and t3code has one, t3code's is adopted. Once encoded, the vectors govern, and the client deletes its own rule.
3. Every client tests its renderer with snapshot tests over the corpus's `view.golden.json` files (P9), not against its own rules.

## P9 — The adapter conformance kit (open deliverable)

1. **What it is.** A versioned package in `donmai` (`agent/conformance`) with a documented entry point, `donmai conformance run --adapter <name>`, that runs without credentials or network against recorded transcripts. It checks input translation against vendored protocol schemas (D7), output mapping, the view built from the events, and the translation-report golden.
2. **Corpus layout:** `<harness>/<scenario>/native.jsonl` (recorded native output), `events.golden.jsonl` (expected v2 events), `view.golden.json` (expected view, with present blocks, groups and folds).
3. **Native format:** t3code's replay transcript format, unchanged: a `transcript_start` header `{provider, protocol, version, scenario, metadata}`, then `expect_outbound`, `emit_inbound` and `runtime_exit` records (t3code `packages/contracts/src/orchestrationV2.ts:4840-4885`). A Go replayer reads it.
4. **Minimum scenarios per adapter:** text only; a tool call with progress and result; a failed tool; a denied tool; an MCP tool; a file edit with diff; plan updates; an approval and its answer; a question; a sub-agent; reasoning; compaction; an error and a rate limit; an interrupt; a resume or move.
5. **Recorder:** `donmai agent record` captures a live session and normalizes session ids, workspace paths and the home directory, then redacts. Our own recordings are synthetic or redacted.
6. **The rung.** Passing the kit at a kit version is how an adapter earns its computed conformance rung (`ADR-2026-08-08-harness-as-versioned-deliverable` D4). Nothing is declared.
7. **For outside teams.** A "write an adapter" guide on the project site, the kit's contribution notes, and a worked example adapter. An outside adapter is accepted on a passing kit run plus the harness-addition checklist (`ADR-2026-07-24-harness-addition-v2-checklist`). The contribution terms are set by the project, not here.
8. **Seeding.** t3code's transcripts (about 104 scenarios, 174 NDJSON files at `4328d9c95c`) are vendored for Claude, Codex, opencode, Pi, Muse and the ACP family. Gemini and Ollama need recordings of our own.

**Licence and attribution.** Each vendored file lives under a `testdata/t3code/` directory with t3code's MIT `LICENSE` and a `README.md` naming the t3code commit, the source path and any edits, as `donmai` already does (`agent/LICENSE-t3code`, `provider/harness/{claude,codex}/testdata/t3code/`). Ported logic carries a one-line header naming its source path and commit. The repository `NOTICE` lists t3code. t3code's generated ACP and Codex schema code is not copied; it derives from Apache-2.0 upstreams, so we generate our own from those upstreams with their attribution.

**What is reused from t3code, and what differs.**

| Reused | Differs, and why |
|---|---|
| Replay transcript format and transcripts (data) | — |
| Item statuses `waiting`, `cancelled`; `nonExecution` reasons | `idle` is a thread state, not an item state; not adopted. `pending` stays `started`, our shipped value. |
| Item-level names and shapes in P3 | Product kinds (secret, link and feedback requests; checkpoint; fork) not adopted. `partial_answer` is a streaming state, carried as a flag. |
| Deterministic item ids from native ids | — |
| Delta coalescing intervals (50 ms text, 400 ms plans) | — |
| Standalone set, turn folds, live work row, sub-agent group row | — |
| Command-label tokenizer tables | Our tool families are finer than t3code's, which files Read, Grep and Glob under one dynamic-tool kind. |
| — | **Where presentation runs.** t3code computes it in a shared TypeScript library (`packages/client-runtime/src/work-log/presentation.ts`) that its web, desktop and mobile clients all import, with only a few hints on the wire (`toolIcon`, `toolSurface`, `toolSource`, `orchestrationV2.ts:1777-1780`). Our clients are written in Go, TypeScript and Swift and cannot share one library, so presentation travels on the wire. |
| — | **Orchestration.** t3code's thread → run → attempt → node hierarchy is not adopted. Identity and durability come from the session, the event spine and the session view. |
| — | Deduplicating expanded detail by equal text is not adopted; equal results stay visible. |

## P10 — The neutral open contract: one spec, generated code

1. **Where it lives.** One versioned directory of the open runtime repository, `contract/presentation/`, Apache-2.0, brand-neutral, released with the runtime's version tags:
   - `schema/`: JSON Schema (2020-12) for items, present blocks, groups, turn folds and rows. Types for Go, TypeScript and, when wanted, Swift are generated from it.
   - `rules.yaml`: the rule table, itself validated by a JSON Schema, carrying the presentation version.
   - `vectors/`: inputs and expected outputs, covering every table entry and every branch of every procedure.
   - `gen/`: the generator, a small Go program with one output target per language (Go and TypeScript now; Swift added when a client needs more than types).
   It sits beside the Go implementation so that a change to the spec and to the procedures that meet it land together; a separate repository would only add a version handshake. Outside teams consume a tagged release.
2. **Who runs what.**
   - The open repository's CI regenerates the Go file and fails on any difference, runs `agent/present` and the generated Go against every vector, and runs the conformance kit over the corpus.
   - A control plane pins a spec release, commits the generated TypeScript, and its CI fails when the committed file is stale against the pinned spec or when the vectors' hash differs. It runs the generated code and its own items' presenters against the vectors that apply to them, and its decoders against the schema with injected unknown values.
   - A client's CI (any language, including Swift) runs decoders generated from the schema against injected unknown values, and snapshot-tests its renderer over the corpus's `view.golden.json` files. A client implements no presentation, so it runs no presentation vectors.
3. **Which parts are table and which are procedures.** Measured on the open runtime today, the Go presentation is about 275 lines (`agent/present/tool.go` 235, `output.go` 40); about half is table, and moves into the spec. The rest are named procedures, written once in Go and pinned by the vectors:
   - `unwrapShell`, with `unwrapArgv` and `unquote`: strip a `bash -lc` style wrapper from a command (about 70 lines);
   - `mcpTitle`: split an MCP tool name into `server › tool` (about 20 lines);
   - `argString`: turn one input value into display text (about 18 lines);
   - `outputText`: decode content-part tool output into text (about 30 lines);
   - `collapseWhitespace` (one line).
   Codex-specific shaping (`provider/harness/codex/presentation.go`, about 130 lines: file-change kinds, moderation blocks) is normalization inside the Codex adapter, not presentation, and stays there. Planned additions are procedures too: the command classifier (a port of t3code's tokenizer and tables, about 1,450 lines of TypeScript upstream; its program tables go into the spec, its tokenizer stays code), choosing a summary field per tool input shape, and removing secret-marked fields by schema.

## Consequences

### Positive

- A new harness or tool name is one Go change and one vector, and every client shows it the same way, including clients already released.
- Clients shrink: no tool tables, pairing, folding or summary code.
- The local host watch and every hosted client show the same words.
- An outside team can write and prove an adapter alone.

### Negative

- Present blocks add bytes to every item. They are small strings, and bodies stay by reference.
- Labels recorded by an old runner stay as recorded until they age out; only a redaction reaches them.
- Each consuming repository carries a generated file and a drift check, and runs the generator when it bumps the spec.
- Pixel-level differences between clients remain by design; only words, order and grouping are shared.

### Risks

- **The rule table grows into logic.** Mitigation: it holds mappings and templates only; anything that needs a condition beyond a lookup becomes a named Go procedure.
- **A control-plane item and a runner item of one kind.** Mitigation: the kind registry names one producer per kind, and a schema check refuses a second.
- **A wrong family default** exposes or hides too much. Mitigation: unknown never falls below `restricted`; the table is vector-tested.
- **Secrets in transcripts.** Mitigation: secret-marked fields never reach the journal; redaction before raw storage; synthetic or redacted recordings.

## Alternatives considered

- **Presentation in each client (today).** Rejected: it is the drift this record ends.
- **D5 as written: Go plus pinned twins in other languages.** Rejected: three implementations already exist and disagree, each new tool needs an edit per client, and an old client cannot show a new kind.
- **Go for the local watch, server-side presentation in the control plane's language.** Rejected: two implementations, and the open host watch would differ from hosted clients.
- **A shared client library generated from Go for each client language.** Rejected: still one runtime per client language, and released clients cannot learn new kinds.
- **Where the shared rules come from: three options compared.**

  | | Generated native code from one spec (chosen) | Go compiled to WebAssembly on the control plane | An expression language (for example CEL) interpreted on both sides |
  |---|---|---|---|
  | Control-plane iteration | Items only the control plane produces are native code; a shared-rule change is one spec edit, one pin bump, one generator run | Every change, even wording, is an open-repository change, a module build and a pin bump; nothing is editable natively | A data edit with no generator, but rules are written and debugged as expressions |
  | Run-time cost | None beyond native code | A Go module of megabytes, its cold start, and a copy across the boundary on every call | Expressions compiled at start-up and evaluated per item |
  | Drift | The table cannot drift (generated, drift-checked); procedures exist only in Go | None (one implementation) | Two evaluators of one language can disagree, and the TypeScript evaluators are less mature than the Go one |
  | Build coupling | A pinned spec release and a committed generated file | A binary artifact built in one repository and loaded by another | A pinned data file and two evaluator libraries |
  | Third client (Swift) | One more generator target, and only if the client ever needs more than types | Needs a WebAssembly runtime inside the app | Needs a Swift evaluator, of which none is mature |

  WebAssembly was this record's earlier answer. It would load a Go module of megabytes to replace about 180 lines of TypeScript, and once tool items are presented only by the runner, nothing on a control plane needs Go at all. The engine-contracts record may run its CEL checker as WebAssembly; that does not change the arithmetic. That checker runs when a workflow is saved, not on every item, and each Go module carries its own runtime, so presentation would gain nothing by sharing it.
- **Interpret the rule table at run time** (this record's previous draft). Rejected in favour of generation: generated code is typed, reviewable as an ordinary diff, needs no parser at start-up, and is what the product owner asked for.
- **TypeScript as the source, run inside Go through an embedded JavaScript engine** (the product owner's 2026-12-02 question). Rejected: the open runner must present with no server; it would carry a JavaScript engine (megabytes, and a C engine would break the static cross-compiled binary) and interpret on every item; the Swift client still could not share it; and the open runtime would depend on a build artifact of another language.
- **A TypeScript twin of the Go logic, kept by hand.** Rejected: this is how today's four disagreeing tool tables came about.
- **A purely declarative table for all presentation.** Rejected: the procedures in P10.3 are not expressible as a table without inventing a programming language. The table half is adopted, as the spec.
- **A separate repository for the contract.** Rejected: the contract and the Go code that meets it change together; a directory with tagged releases gives outside teams the same neutral artifact.
- **Re-present stored items on read, or in a background job.** Rejected: labels age out with retention, and the case that must reach stored items is a redaction, which needs no presentation code.
- **Adopt t3code's model or ACP wholesale.** Rejected again, more narrowly: names and shapes at item level are taken; orchestration and live-only protocols are not.
- **`denied` and `timed_out` as statuses.** Rejected for `nonExecution`, which keeps the status set small.
- **Rename `started` to `pending`.** Rejected: it is a shipped wire value, and the rename buys nothing.
- **A single boolean for transcript visibility.** Rejected: content and raw payloads carry different risk, and a ladder lets a scope restrict to admins without hiding everything.

## Affected documents

Landed in the accepting commit (2026-12-02):

- `001-layered-execution-model.md`, the harness interaction paragraph: "one presentation model" becomes presentation computed once where an item is produced, from one generated spec.
- `002-provider-base-contract.md` § "Agent Runtime providers": the status set and `nonExecution`; the P3 kinds and fields; the runner attaches present blocks; secret-marked fields removed before the journal; the conformance kit replaces D7's output suite.
- `011-local-daemon-fleet.md`: the daemon's view carries present blocks, groups, turn folds and the row; Inspect serves `raw` locally.
- `014-tui-operator-surfaces.md`: the D5 rendering rules restated as "render the present block"; the formatting rule; lenses; tolerant decoding.
- `ADR-2026-11-20-harness-interaction-contract.md`: amendment notes on D4, D5 and D7.
- `ADR-2026-11-23-session-view-attach.md`: amendment note; the view serves groups and turn folds, and its `session` part gains `row` and `lenses`.
- `README.md`: index entry.
- `scripts/retired-claim-lint.sh`: rule `PRESENT_SECOND_IMPL` retires the claim that a second-language implementation copies the vector file; the accepted `ADR-2026-11-20` decision text now quotes it in a code span.

## Earlier records

- **Amends** `ADR-2026-11-20-harness-interaction-contract`: D4 (status set, kinds and fields), D5 (supersedes "two implementations"; rendering rules 1 to 6 stand and are now properties of the present block), D7 (output conformance becomes the kit).
- **Extends** `ADR-2026-11-23-session-view-attach` A3 and A7.
- **Depends on** `ADR-2026-12-01-engine-contracts` for the sensitivity class, which presentation reads as a disclosure floor. If that record changes the ladder, P7 follows it.
- **Depends on** `ADR-2026-12-01-session-status-set-and-opaque-session-ids`, the single owner of the session status set, its `statusReason` values and opaque session ids. P5 references it and defines none of them.
- **Consistent with** `ADR-2026-07-24-acp-posture`, `ADR-2026-08-08-harness-as-versioned-deliverable` D4, `ADR-2026-10-05-set-broad-enforce-the-minimum`, `ADR-2026-11-23-session-moves-and-succession` (a move shows as a chain item).

## Work it unblocks

- Finish event model v2 in the Claude, Codex, Pi and Muse adapters, with the P3 statuses and kinds.
- The `present` block in `agent/present`; the contract directory with its schema, rule table, vectors and generator; the generated Go and TypeScript files with their drift checks.
- The command classifier.
- One JSON Schema generating TypeScript and Swift types, and tolerant decoders.
- The conformance kit, the corpus seeded from t3code, the recorder and the "write an adapter" guide.
- The daemon view and one host watch on it.
- Later, every client rendering only.

## Product owner's rulings (2026-12-02; record accepted the same day)

- **Q13 (where presentation code runs).** He asked: "is this a best practice? Have we considered having it flow the other direction where it exists in TS and gets imported into Golang projects? Thinking an OSS neutral repo. If not that's fine, I just want to make sure the platform can iterate quickly and be performant." His follow-up: "is there a robust documentation format that we could use to generate native golang and typescript output when changed?" Yes. Decided as P1 and P10: one presentation spec in a neutral open directory (JSON Schema for shapes, a schema-validated rule table, vectors), generated into native Go and TypeScript and drift-checked in each repository; the few procedures stay in Go in the runner, which alone presents tool items; a control plane presents its own items with its generated code; no re-presentation; no WebAssembly.
- **Q14 (two access ladders):** decided: two ladders, both `members` by default (P6).
- **Q15 (admin-only `privileged` tool bodies):** decided: no extra rule (P7.6).
- **Q16 (Terminal lens with no terminal):** decided: command items are shown as a terminal transcript (P5).

The record asks the product owner nothing further.
