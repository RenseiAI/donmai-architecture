---
status: Accepted
date: 2026-12-01
boundary: shared
split: sibling-extensions
---

# ADR-2026-12-01 — Engine contracts: one node specification, one parameter system, CEL, and immutable versions

**Status:** Accepted (2026-12-02, product-owner acceptance; the affected-document edits landed in the accepting commit; nothing built)
**Date:** 2026-12-01
**Boundary:** shared. Canonical here: the node specification, the parameter semantics, the scope chain as data, CEL conventions, the version and digest rules, and what the open validator reads. The hosted control plane's levels (including Plan and Team), its settings registry storage, settings and limits pages, plugin package mounting, model trust levels, environments and promotion, and the amendment to its spawn caps live in the platform corpus's companion (`ADR-2026-12-01-engine-contracts-platform-extensions.md`), beside a thin mirrored stub.
**Authors:** architecture lane
**Accepted:** 2026-12-02 by the product owner
**Companion:** `ADR-2026-12-01-open-core-line-for-the-workflow-engine.md` defines the portability class this record carries.

## Decision

Every workflow building block obeys one contract, and every surface is generated from it.

1. **One node specification.** A node is defined by one declarative document: identity and version, a closed structural category, typed inputs and outcomes, required providers and permissions, an **effect class**, a **sensitivity class**, a **portability class**, idempotency, retry, timeout, cost, examples and config migrations. Forms, agent tool schemas, docs, the palette, the CEL type environment, policy inputs and the validator are generated from it. Nothing about a node is hand-written twice.
2. **One parameter system.** Settings ("defaults") and session-time inputs ("parameters") are one thing: a **parameter**, with one registry entry. Each parameter has two chains. The **preference chain** picks a value: the narrowest level that sets one wins. The **constraint chain** bounds it with the existing rule of `ADR-2026-10-05-set-broad-enforce-the-minimum.md`: numbers take the minimum, lists intersect, booleans take the most restrictive value, ladders take the strongest. Quantities are clamped with a visible note; capabilities and controls are refused with a typed error. Every value carries its provenance, and one preview function, the same one admission calls, shows every effective value before a session starts.
3. **The scope chain is data.** The ordered list of levels is a registry, not code. A level can be inserted, or repeated (a nested group of projects), without changing any consumer. Each parameter declares which levels may set it.
4. **CEL is the one expression language** for values between nodes, conditions, keys and filters, checked statically at save and in CI with cost limits, and evaluated with results that the Go and TypeScript evaluators must agree on through one shared vector suite. Policy stays in the control plane's policy language; no third language is added.
5. **Versions are immutable and digest-addressed.** A published node, workflow, template package, parameter set or policy is identified by the digest of its canonical form. A session pins digests. Moving references exist only as aliases resolved at admission and recorded.

These contracts land additively under today's hosted engine first. The one breaking workflow format cut that converts everything comes later and is not decided here.

## Terms

- **Session:** one execution of a workflow (the corpus has called this a workflow run). Its types are Interactive, Headless and Agentless.
- **Level:** one position in the control plane's ordered chain of places a value can be set. A hosted control plane uses System → Plan → Org → Team → Project → Workflow → Session; a single machine uses its local configuration file and the session.
- **Parameter:** a named, typed, configurable value with one registry entry. Whether it is shown on a settings page, a node pane, a launch form or a tool schema is a property of the entry.
- **Effective value:** the preferred value bounded by the constraint chain, as admission will apply it.

## D1 — The node specification

```yaml
apiVersion: donmai.dev/v1       # per ADR-2026-12-01-open-contract-names-and-versions
kind: NodeSpec
id: example/github.pr.merge     # publisher/package.node; the major is part of identity
version: 2.1.0
category: action                # trigger | action | condition | gate | control (closed)
inputs:                         # JSON Schema 2020-12; each field is a literal or one CEL expression
  type: object
  required: [repo, number]
  properties:
    repo:   { type: string, x-ui: { widget: picker, options: forge.repos } }
    number: { type: integer, minimum: 1 }
    method: { enum: [squash, merge, rebase], default: squash, x-parameter: forge.merge.method }
outcomes:                       # typed control-flow ports; a port's runtime value is its payload
  success: { $ref: "#/defs/MergeResult" }
  failure: { $ref: "common#/defs/NodeError" }
requires: { providers: [github], permissions: [contents.write, pull_requests.write], network: [] }
effects:
  class: external-write         # pure | read | internal-write | external-write | agent-dispatch | suspend
  idempotencyKey: "= inputs.repo + '#' + string(inputs.number) + '@' + inputs.headSha"
  retry: { attempts: 2, onlyIf: idempotent }
  timeout: 60s
sensitivity: restricted         # open | internal | restricted | privileged
portability: portable           # portable | host | platform
cost: { consumes: [] }          # e.g. [tokens, usd, children] for agent nodes
resume: ~                       # gates only: event, correlation, payload schema, timeout outcomes
docs: { examples: [ { inputs: {}, outcome: success, output: {} } ] }
migrations: [ { from: "1.x", config: "= {'repo': config.owner + '/' + config.name}" } ]
implementation: { ref: opaque } # read by the runtime that binds it, never by the validator
```

1. **Identity and versions.** Identity is `publisher/package.node@major`. A minor or patch release must pass a mechanical schema diff; removing a field, adding a required field without a default, or narrowing a type is breaking and needs a new major. A new major is a new node identity and runs beside the old one. Deprecation carries `successor` and `deprecatedAfter`; `migrations` converts config from the previous major with a CEL expression, so upgrades are mechanical.
2. **Structural categories are closed:** `trigger`, `action`, `condition`, `gate`, `control` (parallel, loop, map, call and wait). Adding a category is a grammar major version. This replaces "four types" in `016`.
3. **Effect class** tells the executor how to treat a step. `external-write` and `agent-dispatch` nodes get no automatic retry unless they declare an idempotency key; the executor records intent before the effect and hands the handler a stable key `(session, step, retry)` (the retry number of that step, not an outcome attempt). `read` and `pure` nodes may retry by default. `suspend` nodes must declare `resume`; the executor never hard-codes a gate's behaviour by node id. The effect class also feeds the control plane's action classification for its autonomy policy, which is platform-defined. An `agent-dispatch` node never puts a second agent into a session: a session runs at most one agent, so a workflow with more than one agent step runs each of them as a child session (product-owner ruling, 2026-12-01). That rule and the session types are owned by the session records (`ADR-2026-12-01-session-status-set-and-opaque-session-ids.md` and the platform corpus's one-session record); no node specification field assumes several agents in one session.
4. **Sensitivity class** is an ordered ladder that says how much harm a call can do: `open` (pure or public reads), `internal` (reads tenant data, writes inside the session's own work), `restricted` (writes outside the session: trackers, forges, messages), `privileged` (credentials, production, destructive or security changes). A control plane may refuse a call whose sensitivity exceeds the trust it gives the calling model; the refusal is typed and happens even when the node is wired. A presentation layer may also read this class as a disclosure floor for tool bodies; a tool may declare a stricter disclosure class.
5. **Portability class** says where a node can run: `portable` (the single-player executor), `host` (on a host, under a control plane's scheduling), `platform` (control-plane only). The declared value is an upper bound; `portable` takes effect only when the node passes its fixtures in every runtime that claims it, as the companion record defines.
6. **Extensions** are namespaced `x-<name>` keys. The open validator checks their shape only. A control plane may require its own extensions at publish.
7. **Generated surfaces.** From the spec: the web config pane, the terminal form, the mobile form, the agent tool schema (a strict-safe projection), the MCP input and output schemas, the reference docs page, the API schema fragments, the palette entry, the CEL type environment for downstream steps, policy schema inputs (effect, sensitivity and action), and the validator. A hand-written pane is an explicit, counted escape hatch (`x-ui: custom`).

## D2 — The parameter system

**Registry entry** (the shared shape; a control plane adds storage, writers and surfaces):

```yaml
key: agent.budget.maxTokens
schema: { type: [integer, "null"], minimum: 1 }   # null = explicitly unlimited, shown as such
unit: tokens
kind: quantity          # quantity → clamp | capability | control → refuse | preference → no constraint chain
merge: min              # min | intersect | restrictive | strongest
levels:
  prefer: [org, team, project, workflow, session]
  constrain: [system, plan, org, team, project, workflow, session]
setAtSession: { user: within-constraints, agent: within-parent }
metered: false          # true: each level's bound is a budget against usage counted at that level
secret: false           # credentials are never parameters; true is refused
```

1. **Two chains.** The preference chain picks a value: the narrowest level that sets one wins. The constraint chain bounds it by `ADR-2026-10-05` R1. The effective value is the preferred value bounded by the constraints. A parameter with an empty preference chain (an execution-security dimension) is its constraint.
2. **Clamp versus refuse** follows R2 unchanged: a quantity over the bound runs at the bound with a note; a capability or control over the bound is refused with a typed error naming the binding level and a next step; exhaustion is a refusal. A concurrency quantity may instead defer the start: the session is admitted and waits in the queued status, with a queue position and a maximum wait. A deferred start is a session, not a refusal; a refusal object is returned only when no session is created. The status and its reasons are owned by `ADR-2026-12-01-session-status-set-and-opaque-session-ids.md`.
3. **Session-time rights are per parameter.** A user may move the preferred value anywhere within the constraints, which includes raising it above the workflow's default up to the nearest ceiling. An agent may set values only within its parent session's effective constraints. Install-only parameters (placement, stage behaviour) refuse session-time values. Security controls only tighten.
4. **Metered parameters.** Where `metered: true`, each level's bound is a budget against usage counted at that level, and the effective headroom is the smallest remaining budget along the chain. A tie between levels names the outer level. A parameter may also be **metered per subject**: it meters against a named subject (a program, epic, story or work item) beside the levels, with the same provenance and the same refusal. A metered bound may carry windows, with the values `hour`, `day`, `week` and `month`; each window is optional, and an absent bound or window means no limit there. Usage at a level instance is counted across everything under it, so a bound set on one level instance and shared by every tenant under it is a pooled limit. This is how pooled capacity and spend limits are expressed; which limits exist is the control plane's decision.
5. **Provenance.** Every effective value carries `{value, preferredFrom, constrainedBy, clamped, unlimited}`, where each level reference names the level and its id. The session record stores the snapshot (values without secrets, plus parameter-set digests). Every surface shows it: "inherited from project", "clamped by org", "set by caller".
6. **One preview.** A function `preview(workflow or alias, target, principal, inputs)` returns every effective value with provenance, the placement candidates and the resolved lockfile. Admission calls the same function, so preview equals execution. Every surface that starts a session calls it.
7. **One contract across every door.** Every way of starting a session renders and validates from the registry slice the preview returns. No door keeps a hand-maintained schema or copied enum.
8. **Bindings, not literals.** A workflow declares the parameters it reads (`parameters.use`) and may declare local ones. A node field binds through `x-parameter` or `= params.<key>`. A limit written as a literal in a shipped template is a lint error.

## D3 — The scope chain as data

1. The chain is an ordered registry of **level kinds**. Each kind names its parent kind, whether it may repeat (a group nested in a group), and how a context resolves its instance. Resolution walks from the session outward and produces the ordered list of level instances for that context.
2. Consumers never enumerate levels. They call `resolve(key, context)` and receive the effective value with provenance. Inserting a level kind, or allowing an existing kind to repeat, changes the registry and the resolver of that kind's parent pointer, and no consumer.
3. A parameter entry may list a level kind by name or by the class `tenant-levels` (every level between the outermost tenant level and the project). An entry that uses the class picks up an inserted tenant level with no edit.
4. The outermost level holds a value for every constrained parameter that must always exist. An absent or unreadable outermost value fails closed, as in `ADR-2026-09-27-execution-security-levels.md`.
5. A level's value for one context may itself be resolved from a record before the chain is evaluated: for example, a granted quota that replaces a level's default for one tenant, up to a maximum that level allows. The chain still sees one value per level instance, and the levels inside it only tighten.
6. A single machine has two levels: the local configuration file and the session. The same keys, the same merge rules.

## D4 — CEL

1. **One syntax rule.** A field is a literal or `"= <cel>"`, and the result keeps its CEL type. A string field may interpolate `"text {{ <cel> }} text"`. This replaces the Handlebars forms of `ADR-2026-04-28-workflow-piping-uses-nodes.md` and every other dialect at the format cut.
2. **Environment.** Namespaces `trigger`, `event`, `steps.<id>.outputs.<outcome>`, `params`, `session` (id, version, digest, parent, principal), `item` and `index` inside `map`, `state` inside loops. No environment variables, clock or randomness: time comes from `session.startedAt` or a clock node, so replay is deterministic. Secrets never appear in expressions.
3. **Static checks** at save, at publish and in CI: type-check against the upstream outcome schemas, the trigger schema, the declared parameters and the interface; reject references to steps that are not upstream; enforce a static cost limit and a nesting cap on comprehensions. A runtime cost limit stops an evaluation that exceeds it with a typed error. Both limits are parameters at the outermost level, never constants.
4. **Parity.** The Go reference implementation is the checker of record; the open validator uses it, and a TypeScript host runs the same checker compiled to WebAssembly so static diagnostics are identical by construction. Evaluation may use a native implementation in either language, provided it passes one shared vector suite (the upstream conformance vectors plus our own) in both repositories' CI. A divergence blocks release on either side.

## D5 — Immutable versions

1. **Digest rule.** A version's identity is the SHA-256 of its canonical JSON (RFC 8785), excluding layout and presentation. A human-readable number may accompany it but never identifies it.
2. **Lockfile.** Publishing a workflow resolves node majors, sub-workflows, templates and agent cards to digests and stores them with the version. A session pins the workflow digest and the lockfile digest.
3. **Drafts and published versions are separate.** Drafts are mutable and never reached by a trigger or a call. A published version is never edited in place.
4. **Aliases.** A moving reference (a channel such as `stable` or `latest`, or an environment) is an alias resolved at admission and recorded on the session. Nothing resolves a moving reference during execution.
5. **Parameter sets and policies** are versioned the same way, and a session records the digests it resolved, so two sessions' configurations can be diffed.

## D6 — What is public contract

| Public contract (this corpus) | Hosted implementation (platform corpus) |
|---|---|
| Node specification schema, categories, effect, sensitivity and portability classes, versioning and migration rules | Generators for its own surfaces; action classes; registry, signing, mounting and publisher trust |
| Parameter semantics: two chains, merge rules, clamp and refuse, session-time rights, metering, provenance shape, preview semantics | The levels it uses (including Plan and Team), registry storage, writers per level, settings and limits pages |
| The scope chain as data | Its level kinds and their resolvers |
| CEL syntax, environment, static checks, shared vectors | Its evaluator wiring |
| Digest rule, lockfile format, alias semantics | Environments, promotion and approvals |
| The open validator and its fixtures | The hosted validator, which must pass the same fixtures |

## Consequences

**Positive.**
- A node is added by writing one spec and one handler; every surface follows.
- A limit is visible everywhere with where it came from, and a value the caller raises within a ceiling is honoured instead of refused.
- A control plane can add a level, such as a group of projects, without touching its consumers.
- The open validator and the hosted validator check the same contract against the same fixtures.

**Negative.**
- Every existing node, schema carrier and parameter door migrates onto the spec and the registry. That is a large, mechanical program, done by batches.
- A WebAssembly checker adds a build artifact to the TypeScript host.
- Two evaluators of CEL exist and must be held together by vectors.

**Risks.**
- A second-system stall. Mitigation: the contracts land additively under today's engine; the format cut waits.
- Sensitivity classes assigned carelessly. Mitigation: a lint refuses an unclassified node, and `privileged` requires review.

## Alternatives rejected

- **Keep defaults and parameters as separate systems.** Rejected: it is the source of the many merge rules and the doors that disagree today.
- **Refuse every loosening of a parameter (the earlier rule).** Rejected by the product owner's ruling: users and agents may raise a value up to a ceiling set at a higher level; only security settings only tighten.
- **A code-first node definition** (a handler that exports its schema). Rejected: the validator, forms and tool schemas would depend on running code.
- **A fixed list of levels in code.** Rejected: inserting a level would touch every consumer.
- **JSONata, JavaScript or keeping the custom interpolation.** Rejected for CEL: typed, bounded, with a Go reference implementation and already used for plugin contract mapping.
- **Two independent CEL checkers.** Rejected: static diagnostics would drift; one checker compiled to WebAssembly removes that class.
- **A Rego or second policy language.** Rejected by ruling.

## Affected documents (edits landed in the accepting commit)

- `016-workflow-engine.md`: an amendment note at the top; "Node taxonomy" names the five closed categories and the node specification; the compilation contract is the validator of D1 and D4; the effect class replaces `sideEffectClass` in § `action`; § "Templating and inter-node output piping" gains the CEL rule of D4 for the next format version (the `workflow/v2` syntax stays until the cut); § "Versioning" is rewritten around digests, lockfiles, aliases and node majors; the `paramsSchema` rule at the agent-request section follows D2; durable memoization keys on `(session, step, retry)`.
- `015-plugin-spec.md`: an amendment note at the top; the verb `node` block becomes a node specification; `sideEffectClass` maps to the effect class (`read-only` → `read`, `internal-only` → `internal-write`, `external-write` unchanged); `idempotencyKey` becomes CEL; § "Versioning" takes the identity rule of D1.1.
- `001-layered-execution-model.md` § "The distribution and runtime model": the definition paragraph names the node specification and immutable versions. The synchronized section is unchanged.

## Earlier records

- **Amends** `ADR-2026-06-20-externally-delivered-nodes.md` (its node block is the node specification).
- **Supersedes the syntax of** `ADR-2026-04-28-workflow-piping-uses-nodes.md` at the format cut; its typed-reference intent stands.
- **Extends** `ADR-2026-10-05-set-broad-enforce-the-minimum.md`: adds the preference chain beside R1, metering, and the scope chain as data. **Amends** its D1 rule 7: a caller's typed parameter above the workflow default is a preference, honoured up to the nearest ceiling; a capability over the ceiling is still refused. The synchronized R1 to R4 text is unchanged.
- **Amends** `ADR-2026-09-28-agent-request-dispatches-a-card.md` D5 ("typed workflow parameters that only tighten") as above.

Each of these records carries a dated note pointing here, landed in the accepting commit.

**Follow-up edits:** none.

## Work this unblocks

Node specification with generated surfaces; the parameter system with provenance and the preview; CEL static checks and the shared vectors; content digests and version pinning; the open schemas and validator named by the companion record.
