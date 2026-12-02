# 013 — Orchestrator, Governor, Worker, AgentRuntime

**Status:** Reference (initial draft)
**Last updated:** 2026-07-22
**Boundary:** shared (OSS-canonical; platform extensions live at `rensei-architecture/013-orchestrator-and-governor-platform-extensions.md`)
**Related:** `001-layered-execution-model.md`, `004-sandbox-capability-matrix.md`, `015-plugin-spec.md`, `016-workflow-engine.md`, `011-local-daemon-fleet.md`, `ADR-2026-07-18-bounded-terminal-workarea-leases.md`, `ADR-2026-08-22-session-owned-multi-repository-workarea.md`.


> **Terminology note 2026-12-02** (per [`ADR-2026-12-01-session-vocabulary.md`](ADR-2026-12-01-session-vocabulary.md)): where this document uses "run" as a noun for an execution, read **session**. The prose sweep is a listed follow-up edit.
## Why this exists

The Layer 3 (Execution) abstractions in `001` are typed contracts — Sandbox, Workarea, AgentRuntime, Worker. This doc covers the **runtime that orchestrates them**: the orchestrator service that dispatches sessions, the governor scan loop that watches for work, the worker process model, and the AgentRuntime dispatch surface. The Topology view (React Flow operator dashboard) and the Donmai merge-queue specifics live on the platform side; see the platform-extensions doc.

## The orchestrator

The orchestrator is the runtime that **embeds the workflow engine** (`016`) and dispatches its actions to **workers** running in **sandboxes** with **workareas**, using a chosen **AgentRuntime** to drive the LLM process. It does not duplicate the workflow engine; it composes it.

```mermaid
graph TB
    G[Governor<br/>scan loop, claim work]
    O[Orchestrator<br/>dispatch · backstop · session lifecycle]
    W[Workflow Engine<br/>step execution, durable]
    Q[Work Queue<br/>Redis / in-memory]

    R[(Workareas)]
    S[(Sandboxes)]
    A[(AgentRuntimes)]
    Wk[Worker processes]

    G -->|claims, enqueues| Q
    Q -->|dispatched| O
    O -->|invokes verbs via| W
    O -->|provisions| S
    O -->|acquires| R
    O -->|spawns via| A
    O -->|monitors| Wk
    Wk -->|registers with| O
```

**What lives in the orchestrator (vs in plugins or workflow engine):**

- Session lifecycle: spawn, monitor, terminate, retry, backstop
- Work queue management (claim, dispatch, dedupe, idempotency)
- Cross-provider scheduling (per `004` capability flag matching)
- Worker process supervision (heartbeat, drain, reap)
- Provider capability discovery and resolver registration
- **Stability-tier-aware placement** — consults each provider's declared stability tier (`stable | beta | unstable | registration-only`, per `002`) when placing work; warns on `unstable` selection for production sessions and refuses to dispatch to `registration-only` providers unless the session is explicitly a probe / dry-run.
- Completion contract validation (per card contract, defaulting from the stage role)
- Session-end backstop (push branches, create PRs, post results)

**What does NOT live in the orchestrator:**

- Workflow grammar / compilation / step memoization → `016` workflow engine
- Plugin manifest discovery / verb resolution / signature verification → `015` plugin spec
- Filesystem state for the worker → `003` workarea provider
- Compute provisioning → `004` sandbox provider

## The governor

The governor is the **scan-and-dispatch loop** that watches external systems for new work. In the legacy donmai-libraries codebase, this is `packages/cli/src/orchestrator.ts`'s scan loop and `packages/server/src/governor*` files. It is being ported to Go in `donmai`.

```
┌──────────────────────────────────────────────────────────┐
│  Governor cycle (every N seconds, default 30)            │
├──────────────────────────────────────────────────────────┤
│  1. List issues from configured IssueTrackerProviders    │
│     in scope (project allowlist, monorepo paths)         │
│  2. Map each status to a stage through the tracker       │
│     binding; dispatch by stage and role, never by a      │
│     status name (a hold-role stage is never scheduled)   │
│  3. Filter against active fleet quota                    │
│  4. Apply failure-backoff and dispatch-cap gates         │
│  5. For each eligible issue, build a SessionSpec         │
│  6. Enqueue to the work queue                            │
└──────────────────────────────────────────────────────────┘
```

Governor cycle is **scope-bounded** — `.rensei/config.yaml` (or platform config in SaaS) declares which projects this governor handles. Multiple governors can run in parallel against different scopes; they don't fight for work because the queue claim is atomic.

Governor is **stateless across cycles** — all state lives in the work queue, the IssueTrackerProvider, and the orchestrator's session table. Restarting a governor doesn't lose work in flight; it just re-scans on the next cycle.

### Two governor loops: issue-driven and time-driven

The scan-and-dispatch loop above is the **issue-driven loop** — it watches trackers and builds `SessionSpec`s. A parallel **time-driven loop** selects due **batch** rows on a schedule and builds `BatchJobSpec`s (discriminated by `batchKind`), enqueuing to the **same** work queue. Both loops are scope-bounded, stateless across cycles, and rely on the same atomic queue claim. Batch kinds (code-survival scans, KG extraction — see `ADR-2026-06-03-batch-work-type-category.md`) ride the time-driven loop and are executed by registered batch handlers, selected by `batchKind`, that do not drive an `AgentRuntimeProvider`. Batch work carries no stage or card. The discriminant was `workType` until `ADR-2026-11-02-stages-roles-and-stage-cards.md` D9.4; both fields are sent during the 1.0 lock-step window.

## The worker

A **worker** is the OS process that runs an agent session. It registers with the orchestrator at start, claims work from the queue, executes the session (driving the AgentRuntime), and reports results. The reference implementation lives in `donmai/worker/` (Go). A worker also claims **batch work** from the same poll loop — `workType`-discriminated `BatchJobSpec`s routed to a batch handler (e.g. `donmai/codesurvival/`, `donmai/kgextract/`) instead of the AgentRuntime; unknown `workType`s are logged and skipped so stale workers degrade gracefully.

### Worker registration (the dial-out flow)

The codebase ships a working dial-out registration model. From `donmai/worker/types.go`:

```go
type RegisterRequest struct {
    Hostname         string   // identifies the machine
    Version          string   // worker binary version
    MaxAgents        int      // concurrent session capacity
    Capabilities     []string // tags: "claude", "codex", ...
    ActiveAgentCount int      // current load
    Status           string   // "idle" | "busy" | "draining"
}

type RegisterResponse struct {
    WorkerID                    string  // assigned by orchestrator
    RuntimeJWT                  string  // scoped to this worker's lifetime
    HeartbeatIntervalSeconds    int
    PollIntervalSeconds         int
}
```

> **Two heartbeat implementations, not one.** `donmai` ships two separate
> worker/heartbeat implementations: the generic `worker/` package's
> `RegisterRequest.Status` above, and the `daemon/` package's
> `HeartbeatPayload.Status` (`daemon/types.go`) used by the local-daemon fleet
> (`011-local-daemon-fleet.md`). They are unrelated structs on unrelated wire
> paths. Conflating them previously masked a real bug: the `daemon/` package
> computed its status every beat but never serialized it onto the wire — see
> `ADR-2026-08-03-daemon-host-status-signal-completion.md`. When citing "the
> worker sends its status," always name which package you mean.

The flow:

1. Worker process starts. Reads a one-time registration token from env (`rsp_live_…`-style).
2. POSTs `RegisterRequest` to the orchestrator's registration endpoint.
3. Orchestrator validates the token (SHA-256 hashed in DB, short TTL), assigns a `WorkerID`, mints a `RuntimeJWT` scoped to that worker.
4. Worker discards the registration token and uses the JWT for subsequent calls.
5. Worker polls (`PollIntervalSeconds`) for available work claims and heartbeats (`HeartbeatIntervalSeconds`) to indicate liveness.

This is the **dial-out** transport flavor (per `004`). The orchestrator does not initiate connections to workers; workers come to it. This is the right model for K8s pods, Docker containers, and the user's local Mac Studio fleet (over LAN, loopback, or VPN).

**Registration claims are renegotiable, not frozen at step 2.** Per `ADR-2026-08-07-onboarding-is-the-only-user-action.md` D3 and D9, the claims established at registration — capacity, capability tags, and above all the scope/project set the worker is authorized to serve — are runtime-mutable for the process lifetime:

- **The host reports its enabled-scope set on every beat**, not only at register time. When that set travels on the registration wire alone, the orchestrator's admission mirror — the set it consults to decide where a work item may be routed — can be moved only by re-registering, which makes every scope change a process-restart event by construction.
- **Desired state converges in both directions.** A change made on the host reaches the orchestrator's admission mirror; a change made on the orchestrator reaches the host and is ACKed as *applied* or as *failed*. A control channel written by only one of the two sides is a half-built feature: finish it or remove it.
- **An op a lane cannot apply is a failure, never a silent drop.** A mutation dispatcher that skips past an op it does not recognize — while the sender has already marked the mutation delivered and gates redelivery on undelivered — loses the user's action exactly once, with no error anywhere. Unknown ops fail loudly and stay redeliverable; this is the discipline `ADR-2026-08-03-daemon-host-status-signal-completion.md` applied to `pool.deleted`.

**Sequencing is load-bearing here.** Add the reported field and have the orchestrator consume it *before* any client stops restarting after a scope change. The reverse order yields a host that serves a scope the router will not send to — a silent failure strictly worse than the loud one it replaces.

### `Capabilities []string` — precedent for typed capability struct

The current worker capability tags (`["claude", "codex", "amp"]`) are a **lightweight precedent** for what `004` formalizes as a typed `SandboxProviderCapabilities` struct. The migration path:

1. **Today:** workers declare untyped tag list. Orchestrator matches by string membership.
2. **Migration:** workers declare both — `Capabilities []string` (legacy) and `CapabilitiesTyped SandboxCapabilitiesV1` (typed). Orchestrator prefers typed when present.
3. **Eventual:** workers declare typed-only. Tag list deprecated.

This is the same migration pattern any plugin's verb registry uses (`015`) — keep the existing field as fallback, add the typed one, eventually deprecate.

### Capability tag in the AgentRuntime sense

The current `Capabilities` tags conflate two things:
- **AgentRuntime** support (claude, codex, amp) — *which LLM dispatch protocol the worker can run*.
- **Resource** capacity (`MaxAgents`) — *how much concurrent session work the worker can handle*.

The architecture splits these. AgentRuntime support belongs on `AgentRuntimeProvider.capabilities.kind`; resource capacity belongs on the worker's declared `SandboxProviderCapabilities.maxConcurrent`. The legacy tag list maps onto AgentRuntime kinds for now.

### Foreground vs daemon mode

Two modes per `004` and `011`:

- **Foreground mode** (legacy): worker spawned per VSCode session, lifetime tied to that editor. Anti-pattern at fleet scale; deprecated as default.
- **Daemon mode** (recommended): one long-running daemon per machine, **registers as a host** and offers execution contexts, multi-project allowlist, auto-update. Detail in `011`. *(It does not register "as a worker pool" — a pool is an org-owned, single-provider source of execution contexts, per `ADR-2026-08-07-execution-context-pool-and-placement-vocabulary.md` D2.2.)*

The daemon and the worker are not the same process. The daemon is a long-running supervisor that:
- Registers the *machine's* capacity once at boot
- Creates or adopts a stable per-session shim for long-lived interactive work
- Forwards work claims and controller operations to the owning process
- Reports adopted and quarantined session state on host heartbeats

A one-shot child worker remains a short-lived process that runs one session. A
long-lived interactive session instead runs behind the per-session shim accepted
by `ADR-2026-08-17-session-shim-adoption.md`: the shim owns the harness process
group and PTY state, while the daemon is a replaceable controller. Direct
daemon-owned interactive sessions exist only during the additive migration and
drain rather than being transplanted across process boundaries.

### Per-session shim ownership and restart fencing

The daemon enters `recovering` on startup and does not advertise capacity or
claim work until it has validated every shim registry record, adopted every
compatible live shim, classified every remaining record, and charged both
adopted and quarantined shims against capacity. Adoption advances a monotonic
controller generation at each shim; no host- or fence-level generation exists.
Stale controllers cannot send input, resize, stop, terminal acknowledgement, or
tombstone-disposal operations. Duplicate lifecycle identities preserve and
charge every live shim/process correlation rather than selecting one owner by
map overwrite.

A planned restart obtains one deterministic, byte-exact durable acknowledgement
per authority scope for the exact shim-correlation set before the controller
exits. The stable host identity is distinct from the replaceable controller and
worker-registration ids. While the fence is held, no stale-claim, heartbeat,
duration, host-loss, queue-repair, or terminalization path may release or
requeue those sessions. Fence expiry is not proof of process death: without an
ordinary terminal receipt or an adopted shim tombstone proving process-group
reap for **every** covered correlation, the claim remains in visible
reconciliation quarantine. The shared predicate reads proof/fence state and
performs release, requeue, terminalization, or fence consumption under the same
transaction or revision CAS. This fence is an
optional composing callback for the single-machine OSS deployment, which has no
remote reaper; the shim-owned orphan deadline still bounds local execution.

**Headless seats** (`ADR-2026-10-07-headless-session-shim-adoption.md`,
Accepted architecture; implementation pending). A headless dispatched session
may be shim-owned as well: its `agent run` worker hosts the shim in process,
keeps refreshing its own lease and posting its own terminal status, and may
outlive its daemon. It is released only on terminal evidence, never because its
daemon restarted. A seat that cannot be adopted may instead be stopped for
resume: it exits with the local failure mode `host-restart` and posts no
session terminal, and a later incarnation of the same session, seeded from a
verified harness artifact, finishes the work and delivers the session's single
terminal status. When no resume happens the session ends as `host-restart`:
uncharged against a per-work-item budget, arming no failure backoff and,
unlike `operator-cancelled`, eligible to be dispatched again from its WIP
checkpoint. A stop for resume never resets a stage cap; the counters travel
with the session.

### Recovery mechanism and evidence (ADR-2026-08-31 D1 and D2, Accepted 2026-10-08; implementation pending)

Every recovery path declares which member of the closed taxonomy it performs
(**continue**, **rebind**, **resume**, **restart**, or *classify further*) and
records the evidence that selected it on the session record. The rebind
prohibition on registered terminal evidence belongs to the rebind transition
only; for resume, a clean terminal observation of the previous incarnation is
the ordinary precondition. Absence (no claim, an elapsed deadline, a missing
record, a dead PID without its start identity) selects nothing but *classify
further*. A resume is verified at the layer that performs it: if the harness
does not show the prior conversation loaded, the incarnation is recorded and
briefed as seeded-fresh. Completion contracts therefore distinguish a resumed
incarnation, which carries its own incarnation identity and provenance under
the same session, from a continued one, which is the same incarnation; a
resumed incarnation is never presented as the old one silently continuing.

### Session moves end a session with a successor (Accepted 2026-11-23; nothing built)

Per [`ADR-2026-11-23-session-moves-and-succession.md`](ADR-2026-11-23-session-moves-and-succession.md) D9:

- **`moved` is not a completion and not a cancellation** (D9.2). It is a non-failure end with no charge, no refund and no failure backoff. No completion contract fires and no stage moves on it.
- **Budgets belong to the chain** (D9.1). Stage budget meters, turn counters and wall-clock duration limits continue from the predecessor's readings. A move never resets a cap.
- **One outcome per chain** (D9.3). The session that finishes the work writes the outcome the work item sees. Anything waiting on a moved session's result waits on the chain's.
- **Lineage follows the chain** (D9.5). A chain is one node in the spawn lineage. A child's recorded parent is not rewritten: authority over children, child events and shared budget reservations resolve a moved parent to its live successor.

### Coordination delivery and hooks (Accepted 2026-12-01; nothing built)

Per [`ADR-2026-12-01-session-identity-and-coordination-contract.md`](ADR-2026-12-01-session-identity-and-coordination-contract.md) D4 and D10:

- **Delivery uses the harness interaction verbs.** A message to a busy session the runner started is injected with `steer`; an idle one is woken with `start` or `resume`. No new interaction verb is added.
- **Hooks come from the composing binary.** The runner writes sub-agent enrolment and wake hooks into a session's harness configuration only through a callback the composing binary supplies. A runner with no coordination service writes none.

### Rollover triggers and their typed notices (Accepted 2026-12-02; nothing built)

Per [`ADR-2026-12-01-session-moves-context-rollover-and-working-state.md`](ADR-2026-12-01-session-moves-context-rollover-and-working-state.md) D1, two triggers join the closed list: `context-policy` (the runner, at a safe point, when the context ceiling is crossed and the working-state summary is fresh) and `self` (the session's agent, through `succeed`). Every fire emits a `notice` naming the ceiling, the observed count, the level that set the ceiling and the summary revision. Every deferral emits one of `no_safe_point`, `awaiting_person`, `summary_stale`, `no_destination`, `rollover_would_loop` or `move_bound_reached`, and a dispatcher never starts the same work again into the same typed reason. A successor keeps its role; a child session is not moved with its parent.

### Claim-time observation viability (Accepted 2026-11-21)

Per [`ADR-2026-11-19-host-observation-contract.md`](ADR-2026-11-19-host-observation-contract.md) G6 and Part S, an observed kind's effects are evaluated when work is admitted and again when a host claims it, with byte-identical predicates. They are never evaluated after a session starts.

- **Viability and selection at claim.** The daemon applies the more restrictive of the control plane's pushed policy and its own local policy, in the narrow-only shape of `ADR-2026-06-06` D5. A `subscription-login` is viable when it is enabled on the tenant's host record, ready, under the tenant's own guard against the account's shared observed usage, and not past a billing boundary the tenant's policy disallows.
- **Selection order.** Among enabled, viable logins, prepaid allowance is preferred before a keyed mode, and among logins the one with the most headroom above the tenant's guard (S8.1).
- **The nack.** A claim refused under an observed-kind effect nacks with code `observation_unavailable`, the kind, a closed reason (`disabled`, `guard_reached`, `exhausted`, `billing_boundary`) and, for a usage reason, the instant it may recover (`until`). The work is re-placed under the single fallback rule.
- **Drift repair.** On `disabled` the control plane re-pushes the host record's policy. On a usage reason it requests a rescan of that kind.

## AgentRuntime dispatch

The orchestrator admits a versioned `DispatchIntent` and selects one
`ResolvedExecutionCell` per session based on:

1. **Explicit intent and config** — requested harness/model/endpoint/auth/
   placement, or documented defaults whose provenance is recorded.
2. **Declared compatibility** — the harness/endpoint matrix is the ceiling. Per
   `ADR-2026-08-13-capability-realization-registry-and-viability-of-absence.md`,
   the matrix's per-harness **capability** bits are computed from realization
   presence plus a passing fixture, on an axis distinct from its channel bits; a
   capability whose realization is unregistered on a candidate's harness adapter
   version puts that candidate below the ceiling.
3. **Live proof** — runtime inventory, auth binding, placement reachability,
   requested mode/capabilities, and evidence tier all satisfy the intent.
4. **Cost / latency hints** — routing may rank already-valid candidates but
   cannot invent an undeclared fallback.

Item 4 is the ranking stage of the placement composition law
(`ADR-2026-08-12-placement-composition-law-and-single-fallback-rule.md`, and
`001` § "How the nouns compose"), and the law makes its two limits explicit.
**Ranking orders and does nothing else:** the candidate set is the failover set,
so ranking may not add, remove or substitute a candidate — anything that can
empty a set is a gate, and gating happens in the permission, viability and
preference stages before it. **Fallback is the next candidate in the ordered
surviving set**, which is already permitted and already viable; there is no
out-of-set substitution, no ambient default and no separately authored list, and
an exhausted set is a typed failure carrying the per-candidate exclusion trace.
Reaching capacity outside the set is a permission question that re-enters at the
first stage as an entitlement grant, never a dispatch-time improvisation. The
decision itself is emitted as one record shape — candidates, per-candidate
exclusion stage and named rule, chosen target, ordering policy and scores,
ruleset revision with exposed staleness, and the receipts chain below.
Per-candidate exclusion reasons are **typed** — a closed reason enum plus a
stable rule id, with human-readable detail display-only and no consumer permitted
to branch on it. An unrealizable capability is named as such against the adapter
version it was evaluated on, so an operator's next action is legible from the
record without re-deriving the exclusion.

Before enqueue, the orchestrator persists an immutable `AdmissionReceipt` and
returns a `SessionRef`. A claim-bound pool writes a separate `ClaimReceipt`
after host selection and the narrow-only gate; neither claim nor spawn mutates
the first receipt. Secret delivery remains after admission/claim. Full contract:
`ADR-2026-08-05-versioned-execution-cell-and-session-reference.md`.

Every launch class reaches that identity through one transaction-aware admission
boundary. Per
[`ADR-2026-08-16-one-session-substrate-and-typed-event-spine.md`](ADR-2026-08-16-one-session-substrate-and-typed-event-spine.md),
the boundary atomically commits the canonical `SessionRef`, truthful typed
admission evidence, initial lifecycle event, and outbox before enqueue/spawn.
Class-specific rows and live transports are projections. The append-only typed
execution-event spine is durable before Redis/SSE/relay nudges, supports strict
session/project/workflow subjects and exclusive replay cursors, and remains
separate from agent-to-agent coordination messages.

The accepted execution-event bus sharpens this runtime boundary. Normalized
runtime facts are committed with their outbox record, then appended to the
durable event log before any live hint. The consumer evaluates only the closed
bounded predicate language after append, advances nonmatches by its exclusive
native cursor, and advances matches only with one deterministic durable target
admission receipt. Delivery is at-least-once; a handled acknowledgement is the
only evidence that may claim live delivery. Coordinators observe through the
durable consumer channel, while A2A and PTY remain separate coordination or
nudge transports. See
[`ADR-2026-08-19-durable-execution-event-bus-and-bounded-subscriptions.md`](ADR-2026-08-19-durable-execution-event-bus-and-bounded-subscriptions.md).

**The runner sequences the structured stream** (Accepted 2026-11-23; nothing
built). Per
[`ADR-2026-11-23-session-view-attach.md`](ADR-2026-11-23-session-view-attach.md)
A1, the session's runner, as the single writer, assigns each durable normalized
event a per-session `structuredSeq` that starts at 1 and increases by exactly 1.
It survives a runner restart; a new incarnation continues from the last recorded
value and never reuses or skips one. The session journal records it, and the
sequence assigned for upload is the same number. Per A2, a **durable event**
(an item started, completed, failed or was interrupted; a message completed; a
plan was replaced; a turn began or ended) carries the sequence; a **transient
update** (partial text or reasoning, a tool progress tick, running output)
carries the item id and a per-item revision, is coalesced to a bounded rate,
and is never replayed.

Admission/claim is followed by exact-harness adaptation, not immediate spawn.
Per `ADR-2026-08-06-harness-adaptation-plan-and-receipt.md`, the orchestrator
and execution host compile a versioned `HarnessAdaptationPlan`, apply every
pre-spawn entry, and persist an initial `AppliedAdaptationReceipt`. Only a
`ready` receipt permits secret delivery and spawn. A denied required entry
cannot trigger implicit cell fallback; selecting a different cell requires a
new dispatch intent and admission receipt.

For negotiated `execution-runtime-binding/v2`, a ready local receipt also
requires the admission owner's committed acknowledgement under
[controller-registered host preflight](ADR-2026-09-09-controller-registered-host-preflight.md)
before credential hooks or spawn. The host uses its trusted configured
registrar and authenticates the response on that channel; caller URLs and
correlation challenges convey no authority. Capability negotiation does not
prove runtime readiness. Missing or ambiguous acknowledgement preserves the
existing admission/claim for exact replay, without a new session or inferred
termination. V1 order is unchanged; v2 implementation/activation remain pending.

The adaptation plan covers independently owned base/role/user prompt layers,
hooks, MCP, native tool definitions, permission grammar, skills, services,
credential-reference binding, environment, config/config-home, endpoint
projection, mode adapters, and
cleanup. Runtime and cleanup outcomes append records to the initial receipt.
Role intent cannot replace the harness operating protocol, and prompt guidance
cannot stand in as evidence for a requested service.

Skills arrive on the dispatch wire with their content, already merged across the
org, project, stage-card and card attach levels, together with the project's
repository-skill policy (`ADR-2026-11-02-stages-roles-and-stage-cards.md` D8).
Each harness adapter's skill materializer delivers them natively through the
existing `skill` channel, adding no channel or delivery strategy; the plan names
the delivery per skill before spawn, and the receipt records which applied and
the repository-skill policy actually achieved. Where no native delivery exists,
the prompt-append fallback applies under a size cap.

The accepted
[`ADR-2026-09-16-refreshable-protected-http-mcp-authorization.md`](ADR-2026-09-16-refreshable-protected-http-mcp-authorization.md)
adds one fail-closed pre-spawn specialization for a runner-owned protected HTTP
MCP server. Dispatch must select the exact v2 adapter realization, retain the
actual common bearer-file materialization, join it exactly once to the protected
v2 materialization, and verify both against the immutable host acknowledgement
before attaching the private runtime helper. Rotation after spawn changes only
the managed file content. It cannot mutate admission, plan, receipt, or
acknowledgement evidence. Implementation is staged and v2 remains inactive
until the required evidence passes; current v1 dispatch is unchanged.

Where the selected harness loads host-side extensions, the pre-spawn sequence
additionally **materializes, verifies, and — on session end — removes** every
injected extension artifact, per
[`ADR-2026-08-12-pi-extension-delivery-seam-and-capability-pack-boundary.md`](ADR-2026-08-12-pi-extension-delivery-seam-and-capability-pack-boundary.md).
The host writes each delivery (inline source, or a caller-supplied absolute
path) into a runner-owned directory inside the session workarea, verifies each
artifact's digest **after** the write and against what is actually loadable, and
disables every other extension-discovery source in the same spawn invocation so
nothing in the workspace can shadow or race the harness's trust boundary. A
required delivery that cannot be materialized, verified, or loaded is a
pre-spawn denial with zero credential-delivery side effects; there is no
warn-and-strip path that starts a session having silently lost a capability its
caller was told it had.

Two lifecycle properties follow and belong to the host rather than the harness.
**Cleanup is the workarea's**: injected artifacts are removed by the same
lifecycle that owns the workarea, idempotently and with evidence, and an
unevidenced cleanup quarantines the workarea from reuse rather than assuming
it. **Resume re-verifies rather than trusts**: a resumed session inherits a
directory that has been agent-writable for the whole intervening period, so
every injected artifact's digest is checked again before the session continues.
Treating the pre-spawn verification as still valid at resume would make the
boundary a one-time formality — the same fail-closed posture the initial
receipt already takes, applied to the second entry into the session.

The offline and version-check posture for spawned sessions is part of this
sequence: the host pins the harness's state and session directories per session
and suppresses the child's catalog refresh and upstream version check, because
the binary pin and the resolved model catalog are already the spawning side's
to own. This applies to headless and interactive lanes alike, and is recorded
as an environment-binding entry rather than acquired by omission.

The orchestrator selects the runtime and initial model for the parent session.
If an agent delegates, each child is resolved independently; a parent choice is
inherited only when the edge explicitly requests it and the child receipt
records that inheritance.

### Child-agent dispatch (native and independently admitted)

Per `001` Principle 2, decomposition belongs to the session graph. Four typed
edge transports are admitted:

- **`native_harness`** — the selected harness exposes a child primitive and an
  adapter maps its identity/events/lifecycle into a logical child `SessionRef`.
- **`platform_dispatch`** — a control plane submits a new admitted child intent.
- **`a2a`** — a task is admitted through the A2A/requester seam and mapped to a
  child session; the underlying harness need not implement A2A itself.
- **`host_cli`** — a host command launches the admitted child and returns its
  receipt/session reference.

`canSpawnNativeChildren` and `canRunHeadlessly` are distinct. Native support is
an optimization; any `canRunHeadlessly` cell with at least one admitted
transport may be a child. Every child has its own intent, receipt, cell, and
`SessionRef`, plus its own harness adaptation plan and receipt. Shared workarea,
process, context, config home, tool/service bridge, auth, continuation domain,
or budget is explicit on the edge/admission/adaptation decisions; there is no
default resource inheritance by process accident. A production headless harness
proves at least one non-native child path even when it has a native child
adapter.

**Sub-agents for dispatched sessions ([`ADR-2026-10-03-sub-agents-for-dispatched-sessions-and-non-native-harnesses.md`](ADR-2026-10-03-sub-agents-for-dispatched-sessions-and-non-native-harnesses.md), Accepted 2026-10-04).**
Four rules apply on every transport:

- **Children are counted by typed event, never by tool name.** The stage cap
  (`maxSubAgents`) counts `subagent.started` events, so every harness is
  counted the same way whatever its delegation tool is called. An explicit
  `0` means no children. A harness adapter names its own native delegation
  tool; any other delegation tool is counted only when the extension delivery
  that registers it declares it as one, in a typed field that is part of the
  delivery's digest. The runner keeps no list of tool names.
- **No child tool without spawn authority.** A session is offered a
  child-dispatch tool only when it holds spawn authority. A dispatched session
  receives that authority at admission, and only when the workflow that
  launched it enables child dispatch, under a max-children cap that narrows
  from the operator's default ceiling. A session without it is not offered the
  tool, rather than offered one that always refuses (`ADR-2026-08-13` D4.6).
  A refused call returns a typed reason that names the missing grant or the
  cap that stopped it, and never waits on a UI.
- **One budget for a parent and its children.** A child's token and cost
  usage is charged to the budget its parent spends from; the child gets no
  allowance of its own, and the sharing is recorded on the edge. The side that
  admits a child enforces it, so a child requested after the shared budget is
  spent is refused with a typed reason.
- **Cost rolls up over the edges.** Each admitted child's usage is recorded
  once, on the child, and never in the parent's own usage events. The parent
  session's total and its work item's total include every descendant, derived
  over the delegation edges. A native sub-agent's usage is already the
  parent's; its `subagent` span groups that usage and adds nothing.

### The Linear sub-issue anti-pattern

Per `001` Principle 1, the system **must not create Linear sub-issues for cost-efficiency decomposition**. Linear sub-issues are reserved for human intent. Today's `backlog-writer` agent's "1-point gets 3 sub-issues" pattern is deprecated. The orchestrator surfaces this rule as a refusal: any agent attempting to create Linear sub-issues during a non-refinement session gets a hard error from the IssueTrackerProvider.

### Sibling context repos (ADR-2026-07-07)

When a work item's `env` carries `DONMAI_SIBLING_REPOS` (comma-separated `<git-url>[#ref]` entries), the runner shallow-clones each entry as a **read-only sibling of the session worktree** after workspace provisioning — so agents find their governing architecture corpus at `../<name>` exactly as repo `AGENTS.md` contracts promise. Existing siblings are freshened best-effort (`pull --ff-only`); failures are logged and never fatal to the session; agents without a pre-cloned sibling fall back to cloning it themselves. Full contract: `ADR-2026-07-07-sibling-context-repos.md`.

### The session-owned multi-repository workarea (ADR-2026-08-22, Accepted architecture)

`ADR-2026-08-22-session-owned-multi-repository-workarea.md` accepts the target
contract below as architecture. Implementation and migration remain pending; the
paragraph above describes current runner behaviour and stays correct until the
new provisioner ships.

Two names replace one overloaded path. **`workareaRoot`** is the session-owned
directory at `<worktree-root>/<root-owner-session-id>/`; a shared participant
joins it through durable `parentWorkareaId` rather than deriving a child-named
path. **`repositoryWorktreePath`** is the
selected repository's leaf inside it, and is the directory the harness is spawned
in. The orchestrator selects that repository through the ADR's closed
`RepositoryFilter` grammar; an absent filter means the `primary` repository, and
`primary` is a **default selection only** — it confers no authority, no lifetime,
and no cleanup precedence over any other repository.

Selection never degrades silently: an undeclared name, a zero-match filter, or a
multi-match filter where exactly one repository is required is a typed pre-spawn
error carrying a closed reason code and a stable rule id (the exclusion shape of
`ADR-2026-08-13` D4.1) — never a fallback to `primary`.

The orchestrator/work-item assembler is the **declaration producer** and the
exact bound executor/runner is the **consumer**. Repository intent participates
in viability before the executor payload is assembled. The producer emits
`003`'s versioned `repositoryDeclaration` or a non-default `RepositoryFilter`
only after bind/claim re-checks that the paired workarea provider attests
`session-root-v1`. An unsupported executor receives only the existing singular
primary source; any droppable read-only context is omitted from both the
declaration and `DONMAI_SIBLING_REPOS`, so the old runner is not asked to clone
an authority-constrained repository writable. If the request selects anything non-default or includes a
non-primary `mutable` repository, that executor is excluded and an empty
candidate set is a typed pre-admission refusal — the old runner is never asked
to ignore a field and silently run the primary instead.

Capability fields are additive on executor registration: absent
`multiRepositoryWorkareaProtocols` means `[]`, and absent
`repositoryAuthorityEnforcement` means `none`. Those absences preserve legacy
registration and the singular default-primary path; neither is positive
attestation at placement or the bind/claim re-check.

Read-only authority is a second viability input on the same exact cell. Any
declared `read-only` leaf requires executor attestation of
`repositoryAuthorityEnforcement: 'isolated-read-only-v1'`; without it the cell
is excluded rather than given a writable clone. This filesystem boundary is
executor-owned and non-widenable by the harness: a harness's own sandbox where
it has one, or, for a harness without one, the executor OS confinement of
`ADR-2026-10-03-executor-os-confinement.md`, attested per harness from its
manifest declaration and a passing startup self-test. Repository filters and
the completion backstop remain defense in depth, not substitutes for
enforcement.

`DONMAI_SIBLING_REPOS` entries become `context`-role repositories materialised as
per-session leaves under `workareaRoot` rather than clones in a shared parent.
Because a context leaf and the selected repository's leaf are siblings under the
same root, `../<name>` resolves exactly as before and no repo's `AGENTS.md`
changes.

## Completion contracts and backstop

**The card owns the contract (`ADR-2026-11-02-stages-roles-and-stage-cards.md` D4, Accepted 2026-11-03).** Every card carries an explicit completion contract, `{ pr, verdict, workResult }`: what a run owes, possibly nothing. A field the card leaves unset defaults from the role of the stage the run executes in, and a card's explicit value wins. The runner branches on the card's contract and, when the dispatch carries a stage, on `stage.role`; it holds no table keyed by a work-type, stage or status name. The seeded built-in stages and their system cards reproduce the outputs the retired per-work-type table required, kept here as that reference:

| Built-in stage | Required outputs |
|---|---|
| development | Commits on branch, branch pushed, PR created |
| QA | Work result (passed/failed), comment posted |
| acceptance | Work result (passed/failed) |
| refinement | Comment posted |
| research | Issue description updated |
| merge | PR merged |

No row is a coordination stage: a coordinator is a card like any other (`001` Principle 2).

**Status moves come from the wire.** A dispatch that carries a stage also carries the resolved `transitions`: for each of the four outcomes (`success`, `failure`, `blocked`, `close`), a target stage key and the write status the control plane resolved through the project's tracker binding, or `stay` for no move. The runner applies the transition matching its outcome and holds no status name (D5, D6, D9.1). Retries for provider, spawn, workarea and launch-acknowledgement errors are stage policy, and a stage emits `failure` or `blocked` only once they are exhausted. No verdict, an operator cancel and a gate timeout stay and comment; a cancel never routes to rework (D5.2). **A run with no stage moves nothing:** a dispatch with no tracker work item (an interactive dispatch, an ad-hoc agent request) carries no stage and no transitions, and the card contract alone decides completion (D9.3).

**Card dispatch (`ADR-2026-09-28-agent-request-dispatches-a-card.md`, as amended by `ADR-2026-11-02`).** For a session started by an `agent.request`, the completion contract is the dispatched card's: one member of the dispatch workflow's bounded union, declared at publication, naming an artifact kind, its required fields and its verdict vocabulary. Each verdict maps to an outcome (an approve-with-follow-ups verdict is a `success`, a request-changes verdict a `failure`), and the move is that outcome's resolved transition, never a literal tracker status; `ADR-2026-09-28` D4's `advance`, `reject` and `none` are superseded. An outcome outside the admitted contract routes to the workflow's outcome-unknown path.

The orchestrator's session-end backstop (`packages/core/src/orchestrator/session-backstop.ts`) auto-recovers missing outputs:

- Pushes unpushed branches
- Creates PRs from pushed branches that lack one
- Detects existing PRs not captured in agent output

Fields requiring agent judgment (`work_result`, `comment_posted`) cannot be backstopped — the orchestrator posts a diagnostic comment and blocks status promotion. This contract survives the architecture reframe; it's already provider-agnostic.

**The repository-shaped rows are evaluated per mutable repository (ADR-2026-08-22, Accepted architecture).** The rows above that name commits, a branch, or a pull request read in the singular because a session has exactly one repository today. Under the accepted multi-repository workarea they are evaluated **once per repository whose declared authority is `mutable`**, and the backstop's three recoveries act per mutable repository. Three rules bound that, all fail-closed:

- **A `read-only` repository is outside the completion contract, not outside
  enforcement.** It is never required to carry commits, never backstopped, and
  never a reason for a session to fail. The executor must still make its
  filesystem leaf non-writable before spawn. `context`-role repositories are
  `read-only` by default, so the reference corpora a session reads cannot fail
  completion and cannot be mutated by the harness.
- **Authority is declared, never inferred.** Absence of a declaration is `read-only`, and selecting a repository as `repositoryWorktreePath` grants no write to it. A session needing authority it was not granted fails closed with the typed error, paired with a signal per `ADR-2026-08-07` D5 — never silently.
- **The turn-result manifest extension is additive.** The agent-owned manifest gains an optional per-repository member; when it is absent the verdict applies to the selected repository, so `schemaVersion` stays `1` and an old reader keeps resolving exactly what it resolved before.

Until that ADR's provisioner ships, every session has one `mutable` repository and the per-repository evaluation collapses to the singular rows above.

**Fail-closed is paired with a signal, never with silence.** Per `ADR-2026-08-07-onboarding-is-the-only-user-action.md` D5, a pre-spawn check that refuses to start a session — an unresolvable credential, a scope the worker is not authorized for, a project it cannot route — is right to fail closed, because a wrong answer there crosses a tenant boundary. What it may not do is abort the claim quietly or loop on it. The claim is NACKed back to the queue so another host can take it, and the host reports that it cannot serve, so the condition is visible off the machine (D7). A fail-closed rail with no signal converts a routing problem into an invisible one.

**An unreachable session does not hold capacity indefinitely.** If a session's control or attach transport terminates and cannot be re-established within a bounded retry budget, the session terminates or emits a condition. For a shim-owned session, controller loss starts the shim-owned orphan deadline and preserves the external claim until terminal evidence arrives; a replacement daemon may adopt during that bound. Every quarantined or duplicate live shim remains visibly charged to capacity rather than being treated as unreachable free space. Supervising one local process is not terminal evidence for another correlation, and elapsed fence time is not release authority: bounded-retry-then-signal composes with the restart fence and per-correlation tombstone contract (D5 with D7, never D5 alone).

### The turn-result manifest is the agent-owned half of the contract (ADR-2026-06-15)

The judgment fields above (`work_result` and the summary) are **agent-owned** —
the backstop cannot synthesise them. They reach the orchestration not by
scraping a `WORK_RESULT:<verdict>` marker out of the agent's free-form final
message, but by a structured file the agent writes:
**`.agent/turn-result.json`** (the turn-result manifest). The runner reads +
schema-validates it FIRST in the verdict resolution order
(manifest → `WORK_RESULT` marker scrape → deterministic backstop); the manifest
wins when present, and the marker is retained as the back-compat fallback.

The manifest is minimal + versioned, carrying only the agent-owned half of the
completion contract:

```json
{ "schemaVersion": 1, "verdict": "passed|failed|blocked",
  "summary": "...", "blockedReason": "...",
  "pullRequestUrl": "...", "commitSha": "..." }
```

Runner-owned signals (cost, provider session id, the failure-mode
classification, the authoritative post-backstop head SHA) stay on the terminal
result envelope, never in the manifest. The runner posts the validated manifest
verbatim on the terminal status wire (additively — an old peer omits it and the
consumer falls back to the marker scan). A `blocked` verdict is the structured
form of the deliberate-decline signal and routes to needs-clarification, not a
generic failure. See `ADR-2026-06-15-turn-result-manifest.md`.

### Session chat-readiness report on the session status wire (ADR-2026-11-24)

Non-terminal status posts for interactive sessions with status `running` may
carry an optional top-level `chatReadiness` field:
`{ version, channel, state, liveSupported, queueSupported, reason, observedAt }`.
The runner sends it whenever its readiness read changes and at least every 60
seconds while the session is live, and never on terminal posts. The producer
never posts `ended`. A daemon that does not send it keeps working. The consumer ignores reports with an unknown
version or an unknown `channel` (keeping the last good one), stores the latest report per session with
the server receive time, and treats a report older than 180 seconds measured
from `observedAt`, a report with `observedAt` in the future, or a
session that is not active, as not live. Delivery is `live` only for a fresh
report with `liveSupported: true` and `state` `idle` or `busy`; otherwise it is
`queue_only` when there is no fresh report or the fresh report has `queueSupported`
true. A fresh report that is not live-eligible with `queueSupported: false`
derives `available: false`. Full contract:
`ADR-2026-11-24-session-chat-readiness-report.md`.

### Terminal workarea ownership spans durable release (ADR-2026-07-18, Accepted architecture)

`ADR-2026-07-18-bounded-terminal-workarea-leases.md` accepts an
implementation-pending, unreleased target contract for terminal settlement that
includes workarea-backed verification. Before ordinary teardown, the workarea
owner first fsyncs a guard in a separate acquisition-quarantine authority and
then persists a bounded lease on the session's exact workarea. A retry after
connection loss resolves to the same terminal-result identity only when its bytes
and invariants are equivalent. Architecture acceptance is not implementation,
released-artifact, advertisement, rollout, or activation evidence.

The common completion prefix is normative for a conforming implementation:

1. persist the quarantine guard;
2. persist and re-read the terminal workarea lease, then clear only the redundant
   guard;
3. submit the terminal result through the receiver-affine durable outbox;
4. before verification access, persist one local execution claim binding the
   invocation and claim to the exact lease, session, terminal result, and
   workarea; that Donmai transaction is the sole claim-clock origin, and exact
   replay returns its immutable canonical claim bytes, `claimNowMs`, and
   `claimedAt` without resampling; and
5. send that exact local claim tuple through the downstream idempotent
   claim-acknowledgement protocol and durably retain its exact successful receipt
   before snapshot/filesystem access, command start, or result acceptance.

Release then follows one of two separate paths:

- **Acknowledgement path:** the consumer returns the exact semantic
  acknowledgement; Donmai compares every field with the durable descriptor and
  local claim; it atomically stores the local acknowledgement outcome and moves
  `active -> release-pending`; the provider release worker applies the normal
  disposition and finally persists `released`.
- **Expiry/reaping path:** reaching `expiresAt` only makes `active` eligible; the
  reaper records expiry as the reason, moves `active -> release-pending`, invokes
  the same provider release path, and finally persists `released`. Expiry is not
  acknowledgement and does not change the terminal verdict.

Worker-process exit, transport delivery, acknowledgement, expiry, and daemon
restart do not end exclusive ownership. Ownership ends only at durable
`released`; provider failure retains `release-pending` and keeps the exact
workarea unavailable. Recovery loads quarantine records, every `active` and
`release-pending` lease, local claims, and outbox state before workarea-cache admission.
A privileged verification composition remains unavailable unless the running
released-artifact set and, when Kit commands are selected, the active package
identity and command-composition digest exactly match their approved values.
Architecture acceptance, package publication, and source conformance do not
satisfy the separate advertisement, authorization, claim-enablement, workflow/CI
activation, or rollback gates.

Lease arithmetic uses signed integer Unix milliseconds. Acquisition samples the
persisted nondecreasing clock once and sets
`expiresAtMs = acquiredAtMs + leaseDurationMs`; the immutable maximum is
`acquiredAtMs + maxLeaseDurationMs`. Enqueue and claim each sample once and use
signed `remainingMs = expiresAtMs - nowMs`, with no second rounding step. The
accepted architecture sets `settlementBudgetMs` to exactly `977000 ms`. Its
separate `60000 ms` safety margin makes claim require `remainingMs > 1037000`;
the optional separate `60000 ms` pre-claim queue makes enqueue require
`remainingMs > 1097000`. Clock
rollback is clamped to the persisted high-water mark; a forward jump can make a
lease immediately reapable. The initial lease is `1800000 ms` with a fixed
`7200000 ms` maximum. Renewal may update both the durable active lease and full
descriptor only before the terminal-status body carrying `expiresAt` is durably
saved; after that save renewal is forbidden.

For a scan snapshot of actionable count `N`, exact batch capacity `B`, provider
concurrency `K`, maximum initial/inter-batch delay `I`, and provider-attempt
timeout `R`, every non-final serial batch contains exactly `B` records and the
final batch contains the remainder. Every batch executes work-conservingly up to
`K`, immediately filling available attempt slots while an unstarted record
remains. Each snapshot record receives exactly one attempt before failed retries
move to a later scan. Subject to continuous host, process, durable-authority,
attempt-slot, and provider-call-path availability, every attempt responds or
times out within:

```text
ceil(N / B) * (I + ceil(B / K) * R)
```

Downtime has no bounded wall-clock duration. After restart or restored
availability, reconciliation creates a new recovery snapshot with a new `N` and
a new first-admission deadline no later than `I`; the exact partition,
work-conserving rule, and bound apply anew.

Every durable `release-pending` record MUST cause at least one provider release
attempt. Provider release MUST be idempotent for the same workarea and equivalent
release mode and MAY be invoked more than once after crash recovery. Full target
contract: `ADR-2026-07-18-bounded-terminal-workarea-leases.md` and
`003-workarea-provider.md` § "Terminal settlement lease".

### CI verification is orchestration-owned and durable (ADR-2026-06-10)

The `development` row above ends at "PR created" **deliberately** — remote-CI
verification is not part of the agent session's completion contract:

- The agent emits its durable `WORK_RESULT` marker as soon as the
  implementation is complete, **local** verification (tests / typecheck /
  lint) is green, and the branch is pushed (+ PR opened where the agent owns
  PR-open). It MUST NOT wait for remote CI inside the session — and more
  generally MUST NOT park on in-process harness timers (schedule-wakeup
  tools, background polls) expecting to be woken after its final message.
  The runner treats the terminal event as the end of agent activity and tears
  the runtime process down; in-process wake-up state dies with it. This does not
  authorize early workarea release: under the accepted, implementation-pending
  lease architecture, every non-released terminal lease retains the exact
  workarea through verification,
  acknowledgement or expiry eligibility, provider disposition, and durable
  `released`.
- The CI wait happens at the orchestration layer as a **durable
  suspend/resume gate** correlated on the session's head commit SHA. The
  runner captures the SHA at envelope-build time (after the backstop, which
  may add commits) into `Result.CommitSHA` and carries it on the terminal
  status post; the develop→verify hop suspends on a `workflow_run.completed`
  signal gate and resumes by webhook (pass/fail) or timer (timeout →
  reconciliation). See `ADR-2026-06-10-durable-ci-wait.md` and
  `016-workflow-engine.md` § `gate`.
- Consequence for the backstop: `work_result` remains non-backstoppable
  agent judgment, but CI outcome is **never** agent judgment — it is
  reconciled by the orchestration layer from the CI provider's events.

## macOS binary distribution — signing + notarization required

**Rule (the OSS architectural commitment):** every macOS binary published from this corpus's reference implementations MUST be Developer-ID-signed with hardened runtime enabled, notarized via Apple's `notarytool`, and have its notarization ticket stapled to the archive.

This is a reproducible-anywhere knowledge: any forked OSS deployment of `donmai` that publishes macOS binaries must follow this same signing model with its own Developer ID. The platform-side operational state (which Apple Team ID, which secret store, which cask repo) lives in the platform extensions doc.

### Why this matters

Unsigned macOS binaries trigger Gatekeeper popups in System Settings → Privacy & Security on first launch, requiring user-level approval. Worse, when an unsigned binary is registered as a launchd user-level service (e.g., via `donmai host install`), launchd may **silently** fail to spawn it — there's no popup, the daemon just never comes up. Both cases violate the binary distribution acceptance gate: a release whose install path requires user-clickthrough is not "clean" by any product standard.

CI-green is necessary but not sufficient: GitHub-Actions Linux runners don't exercise Gatekeeper, so unsigned macOS releases pass CI while breaking real users on every install.

### What the OSS commitment requires

For any forked OSS deployment shipping macOS binaries:

- The release pipeline MUST run `goreleaser` with a `notarize.macos` block (or equivalent) that signs and notarizes the binary.
- The signing identity MUST be a Developer ID Application certificate (Apple's "Developer ID Application" issuer), not an in-house cert.
- Hardened runtime MUST be enabled.
- Notarization MUST succeed and the ticket MUST be stapled to the archive.

The reference implementation in `donmai/.goreleaser.yaml` ships a working `notarize.macos` block that any fork can copy.

### Verification gate

A `spctl --assess --verbose <binary>` step in any smoke harness asserts the output contains `accepted` + `source=Notarized Developer ID`. Any release that ships unsigned or improperly-notarized binaries fails the smoke immediately. The check is a no-op on Linux.

### Future binaries

Any future binary added to the OSS distribution channel inherits this rule. Its release configuration MUST have a `notarize.macos` block; its release workflow MUST run on `macos-latest`. The smoke harness adds a corresponding `spctl --assess` step.

## OSS vs SaaS responsibilities

| Concern | OSS | SaaS |
|---|---|---|
| Orchestrator (single-tenant) | ✅ ships | inherits |
| Governor scan loop | ✅ ships | inherits |
| Worker registration + dial-out | ✅ ships | inherits |
| Work queue (Redis or in-memory) | ✅ ships | ✅ Redis |
| Completion contract + backstop | ✅ ships | inherits |
| Runtime scope-change operation ("this host serves this scope") | ✅ owns (mutation rail + hot reload) | extends with the admission mirror + multi-client fan-out |
| Execution-cell admission + local receipts | ✅ owns; implementation pending | inherits + aggregates |
| `SessionRef` lifecycle | ✅ owns; implementation pending | aggregates + extends control |
| Child delegation transports | ✅ owns contract; implementation pending | governs + extends |
| Harness adaptation plan + local applied receipt | ✅ owns; implementation pending | consumes + aggregates |
| Exact-harness adaptation/child conformance | ✅ owns platform-free suite | extends with managed-fleet smokes |
| Topology view (React Flow) | ❌ TUI equivalent | ✅ ships |
| TUI fleet view | ✅ ships | extended |
| Multi-tenant orchestrator | ❌ | ✅ owns |
| Routing Intelligence panel | ❌ | ✅ owns |
| Placement composition law + decision-record shape | ✅ owns contract + local emission | aggregates + extends |
| Ordering policies beyond the authored order | ❌ (ships `declared` only) | ✅ owns |
| Cross-machine fleet aggregation | partial (LAN) | ✅ owns (multi-tenant) |
| macOS signing rule | ✅ ships (architectural commitment) | extends with operational state |

The `Cross-machine fleet aggregation` row read `✅ owns (cloud-burst)` until 2026-08-07, and the paragraph below it listed `cloud-burst aggregation` among the hosted extensions. **Aggregation is real; the burst qualifier was not, and never was.** The hosted control plane does aggregate hosts across machines, and does so per tenant — that half stands. What it does not do is spill work from one pool to another: there is no overflow policy, no exhaustion trigger, and no schema for either. `ADR-2026-08-07` D7 records the absence as fact, and an audit of the hosted plane's dispatch history corroborated it — **no fall-back events, and no dispatch ever re-placed after its initial binding.** What does exist is a static capability-mismatch filter: it reads a provider's declared flags, and takes no capacity or availability input at all, so it cannot detect the exhaustion a burst would respond to. The same qualifier was deleted from `004-sandbox-capability-matrix.md`'s equivalent row in this ADR's accepting commit, with the epitaph *"neither side ships burst routing, and neither ever did."* This row is the second half of that deletion.

Failure-triggered routing-around — honouring a capacity profile's existing order when a dispatch *fails* — is D7's named first iteration and is not yet built. **Made normative 2026-08-12** as the single fallback rule by `ADR-2026-08-12-placement-composition-law-and-single-fallback-rule.md` D2: fallback is the next candidate in the ordered surviving set and nothing else, so the mechanism the hosted plane must build is "continue down a set that permission and viability already approved", not "spill to somewhere new". Predictive escalation remains undesigned and needs its own ADR.

OSS users get a fully working orchestrator + governor + worker fleet on their Mac Studio. The SaaS extensions (Topology view, Routing Intelligence panel, multi-tenant orchestration, multi-tenant fleet aggregation, the platform-merge-queue specifics) live in the platform-extensions doc.

**One server-side operation per user intent.** Per `ADR-2026-08-07-onboarding-is-the-only-user-action.md` D8, this table is about *who implements* a concern — never about *who can reach it*. Each state-changing intent ("this host serves this scope", "stop this session", "drain this host") is expressed once, server-side, and every client calls that same operation. Clients carry no machine-facing concepts and no client-specific write path. Two consequences bind reviewers: a capability reachable from only one client is not shipped, and physical presence at a machine is never a requirement for anything except installing the host service.

## Open questions

1. ~~**Worker draining when daemon updates.**~~ **Resolved by
   `ADR-2026-08-17-session-shim-adoption.md`.** Shim-owned interactive sessions
   survive a fenced controller update and are adopted before readiness; they do
   not wait for child completion merely to replace the daemon. Direct-owned and
   not-yet-shimmed modes still drain, with native and independently admitted
   attached children counted as in flight. A deliberately detached child keeps
   its own lifecycle identity and ownership contract.
2. **Workflow authoring surface for graph delegation.** The execution contract now admits cross-machine and cross-transport child sessions through typed edges. Whether workflow authors receive one generic delegation verb or transport-specific nodes remains an authoring decision; the runtime contract must not expose an implicit fork.
3. **Workflow-engine vs orchestrator-vs-governor boundary clarity.** Three things are involved in turning a Linear issue into a session: workflow trigger fires, governor (or workflow engine?) creates a SessionSpec, orchestrator dispatches. Today the boundary is fuzzy — the legacy SDLC YAML implements logic that arguably belongs in the governor. As workflows mature, more logic migrates from governor to workflow definition, and the governor shrinks toward "fire workflow on trigger event." Worth tracking; not blocking.

These are intentional gaps for ADRs as we get implementation experience.
