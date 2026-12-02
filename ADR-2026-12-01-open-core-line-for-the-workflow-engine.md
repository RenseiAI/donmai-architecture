---
status: Accepted
date: 2026-12-01
boundary: shared
split: sibling-extensions
---

# ADR-2026-12-01 — The open-core line for the workflow engine

**Status:** Accepted (2026-12-02, product-owner acceptance; the affected-document edits landed in the accepting commit; nothing built)
**Date:** 2026-12-01
**Boundary:** shared. Canonical here. The platform corpus carries a mirrored stub with the hosted plane's obligations (running the shared corpus, importing a local workflow).
**Authors:** architecture lane
**Accepted:** 2026-12-02 by the product owner
**Companion:** `ADR-2026-12-01-engine-contracts.md` defines the node specification that carries the portability class.

## Decision

The open project is the **single-player** workflow engine; a hosted control plane is the **multiplayer** one.

1. **The rule engineers apply:** a capability is open if one developer on one machine needs it to get work done. It is hosted if it exists because there are several people, agents, hosts or organisations: identity, sharing, coordination, the settings cascade, policy, audit, pooled budgets, registries, release trains, the swarm, intelligence learned across sessions, outcome data and managed capacity.
2. **What the open project ships for workflows:** the published schemas (node specification, workflow grammar, CEL conventions), an offline validator in Go, conformance kits, and a **single-player executor** in Go that runs a versioned **portable profile** of the workflow format on one host for one user. Contracts ship first; the executor is built after the next workflow grammar freezes. Beside it: the provider contracts with conformance suites (harness adapters, model endpoints, sandbox providers), and the agent messaging contract with a conformance suite and an in-memory reference service, but no mailbox.
3. **The executor is built as the first step toward "open executor, hosted control plane".** Whether a hosted plane later hands host-side steps to the same executor is decided by its own record, after the durable-runtime spike.
4. **One golden-session corpus** runs in both runtimes. A node is `portable` only when both pass its fixtures.
5. **No stewardship promise is made here.** Contribution terms are decided before the first outside contribution is merged; until then outside pull requests to the open repositories are held, not merged.

## Why

The corpus rule that the open layer ships a working implementation of every interface (`001`, synchronized boundary rule 2) and that removing the hosted plane leaves a usable single-machine product (rule 4) is false today for workflows: `016` lists a parser, validator, durable runtime, registry and migration tooling as shipped in the open layer, and none exists in `donmai` (`donmai:daemon/local_runtime.go` is a hard-coded label-to-pull-request runtime, not a workflow engine). Two ways out exist: amend the rule with a second exception like `ADR-2026-06-07-intelligence-implementation-is-platform.md`, or ship an implementation. This record ships one, sized to a single player, so rules 2 and 4 hold as written and need no synchronized edit.

## D1 — The portable profile

1. **Nodes (first version):** agent step (a local harness session; one agent per session, so further agent steps run as child sessions), command step, git checkout and commit, open a pull request, comment on or label an issue with the user's own token (every step that runs with the user's own tracker or forge token is portable; ruled 2026-12-01), approval in the terminal, wait, branch on an outcome, bounded loop, and a direct model call on the user's own key.
2. **Triggers:** manual (CLI), schedule, and a forge issue label polled for one repository. Inbound webhooks are excluded because they need a public address.
3. **Excluded by design:** cross-workflow events, keyed queues, leases, semaphores, holds, `map` across hosts, escalation tiers, an approvals queue, environments and promotion, mounted packages, the settings cascade (one local parameter file plus session flags replaces it), and every node classed `host` or `platform`. One exception: `concurrency: {limit}` on one host.
4. **Versioning.** The profile has its own version (`portable/1`). A portable workflow file declares `apiVersion: donmai.dev/v3`, `kind: Workflow` and `profile: portable/1` (names per `ADR-2026-12-01-open-contract-names-and-versions.md`). Adding a node or trigger is a minor version; removing one or changing its meaning is a major version. The validator reports, for any workflow, the profile version it needs and which steps are not portable.
5. **First workflow.** Today's local label-to-pull-request runtime is re-expressed as a shipped portable workflow file with identical behaviour, proven by the open smoke suite. That is the proof nothing was lost.

## D2 — The golden-session corpus and the portable class

1. A golden session is a workflow file, a recorded trigger, recorded responses for every external call, and the expected step journal (steps, outcomes, payload digests).
2. The corpus lives in the open repositories, so an outside node author can run it. The hosted runtime runs the same corpus in its CI.
3. A node's declared `portable` is an upper bound. Its effective class is computed: `portable` when its fixtures pass in the open executor and in every hosted runtime that also claims it, otherwise `host`. A failing check demotes it; nothing is declared by hand. This follows the "derived, never declared" rule of `ADR-2026-08-08-harness-as-versioned-deliverable.md`.
4. CEL on the host side is evaluated with the Go reference implementation, under the parity rule of the companion record.

## D3 — How rule 2 stays true for the workflow interfaces

1. The open corpus defines only interfaces the open layer implements: the grammar, the node specification, the parameter semantics, CEL, the validator, the portable executor and its journal. Coordination primitives, the approvals queue, environments and the registry are defined in the platform corpus, as hosted features, not as open interfaces with no implementation.
2. Until the executor ships, `016` marks the runtime rows "planned", not "ships". No responsibility row may claim an open implementation that does not exist.
3. The intelligence exception of `ADR-2026-06-07` is **not** extended to the workflow engine.
4. **Agent messaging.** The open side ships the messaging contract, a conformance suite and an in-memory reference service that the suite runs against. It ships no mailbox; the mailbox is hosted. The contract is owned by `ADR-2026-12-01-session-identity-and-coordination-contract.md`.
5. **Provider-terms defaults.** Standalone, the runtime ships per-provider defaults for each login type, taken only from each provider's public terms, with no judgement calls added (product-owner ruling, 2026-12-01). The switch names, their shape and every value a hosted control plane sets are owned by the platform corpus's provider policy record; the open side carries only the public-terms seed.
6. **Landing** (product-owner ruling, 2026-12-01). By default a user's checks run on the user's own CI. Standalone, the user's own forge lands the change, through its merge queue where the branch rules require one. Under a hosted control plane, the hosted lander lands where the customer's branch rules allow it, and the customer's own forge merge queue is the default lander where those rules forbid it. Either way the open executor needs no landing engine: its portable forge steps (open a pull request, enqueue it in the forge's merge queue, wait for its checks and outcome, with the user's own token) are enough. The open side keeps the single-repository landing serializer, one person landing their own changes, and may ship the check contract a user's CI implements as an open action. Landing for many authors stays hosted: the shared queue, batching, bisection and culprit finding, holds and stops, non-overlap landing, automatic revert, the hosted lander and hosted check runners.

## D4 — Convergence toward an open executor under a hosted control plane

1. **Built in from the first line:** the executor separates step execution from scheduling and state behind two interfaces, a journal store and a step source. The local journal and the local trigger loop are the open implementations. A hosted plane would add a second implementation of each, not a rewrite.
2. **Gate:** the durable-runtime spike's verdict, then a spike in which one hosted-scheduled workflow runs its host-side steps through the Go executor while the hosted plane keeps admission, state and cancellation. A separate record accepts or rejects it on latency, failure modes and fit inside a customer's network.
3. If accepted, the hosted plane keeps admission, scheduling, state, the cascade, coordination and every multiplayer feature; the executor gets a step-assignment wire beside today's session wire.

## D5 — Provider contributions

The open side ships each provider contract with a conformance suite, so an outside team can contribute an integration and test it without an account: harness adapters, model endpoints and sandbox providers. The sandbox provider contract (`004`, and Layer 3 of `001`) is kept clean and conformance-tested so a sandbox vendor can contribute its own integration through the open SDK (product-owner ruling, 2026-12-01). Choosing among providers, capacity and pooled limits are hosted.

## D6 — Contributions

No promise about what stays open is published by this record. Contribution terms (sign-off or a contributor agreement) are decided before the first outside contribution is merged; until then outside pull requests to the open repositories are held. Both wait for a separate decision.

## Consequences

**Positive.** "Open core" is true and testable: a developer can author, validate and run a workflow alone. An outside team can build and test a node on a laptop. The corpus stops claiming code that does not exist.

**Negative.** Two runtimes read the workflow format. The small profile and the shared corpus contain that cost; it is real until convergence.

**Risks.** The executor could stall the hosted engine work. Mitigation: it waits for the grammar freeze, and the contracts it needs are work the hosted engine needs anyway.

## Alternatives rejected

- **(a) Contracts and an offline validator only.** Rejected: "open core" with nothing runnable is open contracts, and it breaks rule 2 unless a second exception is written.
- **(c) now.** Rejected for now: it needs the durable-runtime verdict and a step wire. Kept as the gated next step (D4).
- **(d) Open the multiplayer engine with an enterprise licence for extras.** Rejected: it gives away the multiplayer product, which is what is sold.

## Affected documents (edits landed in the accepting commit)

- `016-workflow-engine.md` § "OSS vs SaaS responsibilities": rows become schemas and validator (open, ships); portable-profile executor and local journal (open, planned until shipped); full-profile runtime, designer, cascade, coordination primitives, environments, registry and marketplace (hosted). § "Durable execution" states that the memoized-replay guarantee is a requirement on each runtime, met by the open executor's journal for the portable profile.
- `015-plugin-spec.md` § "OSS vs SaaS responsibilities": bundled plugins and the in-process verb registry become "compiled-in nodes of the portable profile"; package mounting and signing are hosted.
- `001-layered-execution-model.md`: no change to the synchronized boundary section. The definition of "Workflow Engine" in § "The distribution and runtime model" names the single-player executor.
- `ADR-2026-06-07-intelligence-implementation-is-platform.md`: a forward note that its exception does not extend to the workflow engine, and that layer-1 code intelligence, which runs locally today, is a soldered-in local battery consistent with this rule.

**Follow-up edits:** none.

## Earlier records

Amends `016` and `015` as above and adds a note to `ADR-2026-06-07`. It replaces the earlier proposal to keep only contracts and a validator in the open layer. It does not touch `001` rules 2 and 4.

## Work this unblocks

Publishing the node specification and grammar schemas; the portability class on every node with a lint for unclassified nodes; `donmai workflow validate`; the node contract-test kit; defining the portable profile. The executor itself, the golden-session corpus and the label-to-pull-request rewrite follow the grammar freeze.

## Product-owner rulings applied (2026-12-01 and 2026-12-02)

- **Tracker and forge steps are portable** when they run with the user's own token (D1.1).
- **One agent per session**: a portable workflow with more than one agent step runs each as a child session (companion record D1.3).
- **Messaging**: the open side ships the messaging contract, a conformance suite and an in-memory reference service, and no mailbox (D3.4).
- **Provider-terms defaults** in the open runtime are per provider, from each provider's public terms only (D3.5).
- **Sandbox providers** contribute their own integrations through a clean, conformance-tested contract (D5).
- **Local configuration** (2026-12-02): one local parameter file plus session flags (D1.3). A second level would start to rebuild the cascade, which is hosted.
- **Landing**: a user's own CI runs the checks; a hosted lander lands where the customer's branch rules allow it, and the customer's forge merge queue is the default where they forbid it; multi-author landing is hosted (D3.6).
