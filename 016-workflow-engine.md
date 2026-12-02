# 016 — Workflow Engine

**Status:** Reference (accepted grammar; implementation status is runtime-specific)
**Last updated:** 2026-12-02
**Related:** `001-layered-execution-model.md`, `015-plugin-spec.md`, `013-orchestrator-and-governor.md`, ADR-2026-04-27.

> **Amended 2026-12-02** by [`ADR-2026-12-01-engine-contracts.md`](ADR-2026-12-01-engine-contracts.md) (one node specification, one parameter system, CEL, immutable versions) and [`ADR-2026-12-01-open-core-line-for-the-workflow-engine.md`](ADR-2026-12-01-open-core-line-for-the-workflow-engine.md) (the single-player executor and the portable profile). Where this document and those records disagree, the records win. The grammar below is `workflow/v1` and `workflow/v2`; the node specification, CEL and digests arrive with the next format version (`apiVersion: donmai.dev/v3`) and are added under today's grammar first.

## Why this exists

The workflow engine is inspired by [WeaveMindAI/weft](https://github.com/WeaveMindAI/weft) (Accepted 2026-04-17). Workflows are graphs of typed nodes that compose plugin verbs into runnable processes — the SDLC dispatch, custom QA pipelines, and scheduled flows. The engine is the runtime substrate an orchestrator embeds; the corpus specifies it formally because every Plugin's verbs are invoked through it.

The engine is **versioned grammar** (`apiVersion: workflow/v1` and `apiVersion: workflow/v2`), **typed nodes**, **durable execution**, and **compile-time validation**. It inherits from WEFT's "if it compiles, it runs" property and adds domain-specific patterns (BFSI approval gates, multi-tracker scoping, agent dispatch as a first-class action class). This document defines the shared grammar and its semantics. Runtime support and release status are established by each implementation's own source and release evidence; a platform deployment does not by itself establish OSS executable support.

### What we adopted from WEFT

The W1-W5 imports from WEFT (the loop node type composes with Weft W2 groups):

- **W1: Typed ports + compile-time edge validation.** Reject type-incompatible edges at save time with actionable errors.
- **W2: Recursive groups with scoped typed interfaces.** Any subgraph collapses to a reusable node with declared inputs/outputs. Single biggest lever for workflow legibility at scale.
- **W3: AST-as-source-of-truth; bidirectional code⇄graph sync.** YAML is one projection of the AST; React Flow is another. Edits to either propagate.
- **W4: Null-propagation branching semantics.** Required ports refuse null; downstream skips; optional `?` ports absorb. Cleaner than the legacy true/false-handle ceremony.
- **W5: Per-node folder layout + auto-discovery registry.** Lowers cost-to-add-a-node; pairs with the Plugin spec's verb registry.

### What we declined from WEFT

Per the WEFT research decision:

- **Restate-based durable executor.** Our DB-memoized DAG executor + Redis pub/sub is durable-enough; Restate adds K8s coupling.
- **Compile-to-Rust standalone binary.** No customer problem this solves.
- **Custom-language syntax as primary authoring surface.** Conflicts with our React Flow canvas + YAML + AI-builder triad.
- **Breadth-first messaging catalog (Discord/Telegram/SMS).** Anti-ICP for regulated enterprise.
- **In-product K8s manifest authoring.** Targets self-hosted solo AI builders, not enterprise.

## Grammar

```yaml
apiVersion: workflow/v1
kind: WorkflowDefinition

metadata:
  name: Custom QA Pipeline
  description: Run unit tests, integration tests, and security scan in parallel.
  version: "3"
  authoredBy: did:web:tenant.example
  scope:
    project: my-project

# Required providers — refuse to deploy if not active
requires:
  - plugin: linear@1
  - plugin: donmai@1
  - plugin: vercel@1

# Triggers — entry points that fire workflow runs
triggers:
  - id: pr_opened
    kind: webhook
    config:
      eventType: github.pr.opened
  - id: cron_nightly
    kind: cron
    config:
      schedule: "0 3 * * *"
      timezone: America/Los_Angeles

# Spec — the graph
spec:
  steps:
    - id: extract_pr
      type: trigger                    # references triggers[].id
      config:
        triggerId: pr_opened
      next: [route_by_size]

    - id: route_by_size
      type: condition
      config:
        action: donmai@1:agent.size_estimate
        nodeId: agent.size_estimate
        provider: donmai
      branches:
        small: run_unit_tests
        medium: run_unit_and_integration
        large: run_full_pipeline
      defaultHandle: small
      edgeLabels:
        small: ≤ 50 LoC
        medium: 51-500 LoC
        large: > 500 LoC

    - id: run_unit_tests
      type: action
      config:
        action: donmai@1:agent.dispatch_to_queue
        provider: donmai
        stage: qa                      # a stage key; card, model and skills resolve from stage configuration
        scope: unit-tests-only
      next: [report_results]

    # ... (other branches) ...

    - id: report_results
      type: action
      config:
        action: linear@1:linear.agent_session.acknowledge
        provider: linear
```

## Node taxonomy

Five closed structural categories: `trigger`, `condition`, `action`, `gate` and `control` (parallel, loop, map, call and wait). A sixth needs a grammar major version (`ADR-2026-12-01-engine-contracts.md` D1.2). Every node, built-in or delivered by a plugin, is defined by one node specification carrying an effect class, a sensitivity class and a portability class (D1).

### `trigger`

Entry points. Externally-fired. Cannot be invoked by the engine. Subscribed to via `triggers[]` at the top of the workflow definition.

```yaml
triggers:
  - id: my_trigger
    kind: webhook | cron | signal | manual | agent.request
    config:
      eventType: ...                   # webhook: external event match
      schedule: ...                    # cron: cron expression
      signalEventType: ...             # signal: typed event subscription
      request: { project, card, goal, issue?, workflow?, params? }  # agent.request, version 2 (ADR-2026-06-19 as amended by ADR-2026-09-28; requester = deprecated alias): inbound request from a registered external principal naming an agent card. At dispatch, the engine resolves the requester_registration from the bearer's binding (ADR-2026-06-20): allowed-projects + allowed-cards (+ optional allowed-dispatch-workflows) check runs against the registration; audit attribution stamps external:<org>:<handle>. No active registration → dispatch denied (fail-closed).
      paramsSchema: ...                # agent.request: typed parameter declarations (callerSettable, tightenOnly), versioned with the workflow
```

Trigger-step nodes in `spec.steps[]` reference these by id. Multiple triggers per workflow are allowed; each fires an independent run.

**`agent.request` version 2 (`ADR-2026-09-28-agent-request-dispatches-a-card.md`).** The request names an agent card, not a work type:

- **Card resolution.** `card` is a slug, a display name or a scoped card reference, resolved by the control plane over the cards the caller may dispatch into the project (published, non-deprecated, visible to the project, inside the registration's allowed cards). The narrowest scope wins; a tie or a miss is a typed refusal whose candidates come only from that set. There is no default card, and a version-1 body (`workType`, or no `card`) is refused, never translated.
- **Card binding.** A dispatch workflow is *card-parameterised* when its invoke node binds its agent through the one exact expression naming the admitted card. Admission resolves the card before the run and stamps it (id, version, digest, completion contract, inputs), with the stage the work item is in when there is one, beside the workflow admission; the executor refuses a card binding admission did not stamp. The stage a run executes is the stage its work item is in, never a label on the card; a request with no work item runs with no stage, and its card contract alone decides completion (`ADR-2026-11-02-stages-roles-and-stage-cards.md` D9.3, D13).
- **Card versus workflow.** The card owns prompt, tool lists (tighten-only at the workflow scope), skills, capability flags, declared inputs and a completion contract; it carries no work type or stage label. The workflow owns budget, placement and delivery as visible node configuration. Model selection resolves node pin, then the stage-card selection, then the stage default, then the project, org and system defaults (`ADR-2026-11-02` D7). A workflow declares at publication the bounded union of completion contracts it handles; each maps verdicts to the four outcomes (`success`, `failure`, `blocked`, `close`), and the move for an outcome is the stage's resolved transition, never a tracker status (`ADR-2026-11-02` D5 supersedes the `advance` / `reject` / `none` stage moves). A workflow bound to one card has that card's contract as its union.
- **Parameters.** `paramsSchema` declares install parameters (stored per project) and the `callerSettable` call parameters passed in `params`, which also carries the card's declared inputs. Each parameter resolves call value → install value → node-configuration default → inherited default; the value without the call is its *base*. *Amended 2026-12-02 (`ADR-2026-12-01-engine-contracts.md` D2):* a parameter's base is its preferred value, not a ceiling. A caller may raise a quantity above the base up to the nearest ceiling set at a higher level; a quantity over the ceiling is clamped with a visible note. A capability or control beyond the ceiling is refused with a typed error, and security settings only tighten. A selection parameter chooses only within what its constraints permit. No parameter names an `executionSecurity` dimension, credentials are never parameters, and placement and stage behaviour are install-only.
- **Selection.** Every dispatch runs through an installed, active dispatch workflow; automatic provisioning installs an ordinary visible workflow, and there is no compiled-in path. A project may carry several dispatch workflows and has exactly one default. A workflow matches when it is active, card-parameterised or bound to the resolved card, selectable by the caller, has the card's contract in its union, and has no parameter keys colliding with the card's inputs. Selection: an explicit matching `workflow` (a non-matching one is refused, never falls back), else the default if it matches, else the only match, else a typed refusal listing the matches.
- **Refusals** are the closed `AgentRequestRefusalCode` enum listed in `002` § "RequesterProvider — inbound contract".

### `condition`

Branching node. Two modes.

**Boolean mode** (`branches.yes`/`no`):

```yaml
- id: project_allowed
  type: condition
  config:
    action: linear@1:linear.issue.project_allowed
    provider: linear
  branches:
    yes: continue
    no: reject
```

**Switch mode** (`mode: switch`, `cases[]`, `defaultHandle`):

```yaml
- id: route_by_size
  type: condition
  config:
    mode: switch
    action: donmai@1:agent.size_estimate
    cases: [small, medium, large]
    defaultHandle: true
  branches:
    small: unit_tests_group
    medium: integration_group
    large: full_pipeline_group
    default: unit_tests_group          # fallback when defaultHandle: true
```

The verb's output schema must declare an enum that matches `cases[]`. Compile-time validation rejects mismatches.

### `action`

Side-effect node. Invokes a plugin verb. Outputs feed downstream nodes.

```yaml
- id: dispatch_dev
  type: action
  config:
    action: donmai@1:agent.dispatch_to_queue
    provider: donmai
    stage: development                 # a stage key, never a card or a tracker status
    issueId: ${trigger.data.issueId}
  next: [await_completion]
```

The node's **effect class** (`pure`, `read`, `internal-write`, `external-write`, `agent-dispatch`, `suspend`; `ADR-2026-12-01-engine-contracts.md` D1.3) drives retries and policy hooks: `external-write` and `agent-dispatch` nodes get no automatic retry unless they declare an idempotency key, and a tenant policy may require human approval before any `external-write` node. The older `sideEffectClass` values map to it (`read-only` → `read`, `internal-only` → `internal-write`).

### `gate`

Suspends until a typed event matches. Pairs with verbs declared `kind: gate` in their plugin manifest.

```yaml
- id: await_session_complete
  type: gate
  gateConfig:
    gateType: signal
    signalEventType: com.linear.AgentSessionEvent.completed
    onTimeout: skip                   # skip | error | branch:<step-id>
    timeoutMs: 86400000               # 24h
  next: [route_by_status]
```

Durable across crashes (see "Durable execution" below).

## Verb namespacing — ownership vs domain

Verbs use `<plugin>.<resource>.<verb>` or `<plugin>.<verb>`. The first token is the **plugin id** (ownership/auth boundary, established by `015`). The second token is an **entity-domain namespace** within the plugin. The third (when present) is the operation.

Example: `linear.issue.is_terminal` decomposes as:
- `linear` — Linear plugin owns this verb; auth/credentials route through Linear's OAuth
- `issue` — operates on Linear's `Issue` entity
- `is_terminal` — predicate operation

This is meaningful: the workflow author can read the verb id and know both *who provides it* and *what entity domain it touches*. The engine doesn't enforce three-token vs two-token style; both are valid. Plugins choose based on their domain depth.

## Compilation contract

Workflow Definitions go through one validator before publish, used by the editor, the command line, CI and the runtime alike (`ADR-2026-12-01-engine-contracts.md` D1, D4). It checks:

1. **Node resolution** — every step resolves to a node specification at the pinned major, and every provider in `requires` is installed and enabled for the workflow's tenant and project (provider-enabled gating, `ADR-2026-05-10-native-rich-providers.md`).
2. **Inputs** — each input is a literal or one CEL expression, type-checked against the node's input schema, the upstream steps' outcome schemas, the trigger schema and the declared parameters. A reference to a step that is not upstream is an error.
3. **Outcomes** — switch cases and outcome ports are members of the node's declared outcomes.
4. **Topology** — no cycles, every step reachable from a trigger, no edge to a missing step.
5. **Expression cost** — the static CEL cost limit and the comprehension nesting cap; both are parameters, never constants.
6. **Scope** — provider scope (`002`) admits the workflow's tenant and project.
7. **Deprecation and portability** — a node past its `deprecatedAfter` date is refused; for a portable workflow, every step must be effectively `portable` (`ADR-2026-12-01-open-core-line-for-the-workflow-engine.md` D2).

Failed compilation produces structured errors with line numbers (when YAML) or node ids (when authored via React Flow). The "if it compiles, it runs" property is intentional inheritance from WEFT.

**Editor palette filtering.** The workflow editor (React Flow canvas + node picker) reads the active org's enabled integrations + each provider's declared capability flags (`002`) and shows only the nodes/verbs the user can actually wire up. Linear-only orgs never see GitHub-Issues nodes in the palette; orgs with no Vercel integration never see `vercel.deploy`. This is the user-visible counterpart to compile-time gating — the editor never offers a verb that compilation would later reject. Per `ADR-2026-05-10-native-rich-providers.md`, doubling node count when a second provider lands is the correct cost; palette filtering is what keeps the surface tractable.

## Durable execution

Sessions and workflows run for minutes to days. Crashes happen. Re-orchestration must not double-effect.

The engine persists **every step output** to its durable execution store, memoized by `(session, step, retry)`. The store and transport are implementation-specific. On restart, the engine resumes by replaying memoized outputs and re-invoking only steps not yet complete. This is a requirement on each runtime, not a claim that one ships: for the portable profile the open single-player executor meets it with its local journal, and a hosted runtime meets it its own way (`ADR-2026-12-01-open-core-line-for-the-workflow-engine.md` D4).

For gate nodes specifically:

- The engine stores a subscription record for the gate's `signalEventType`.
- When a matching event arrives (from any plugin's webhook handler emitting it onto the signal bus), the gate resumes and continues to its `next` step.
- Timeouts handle the no-event case: `onTimeout: skip` advances; `error` halts the run; `branch:<step-id>` reroutes.

This is durable-enough for the use cases enumerated in the WEFT research. Restate-style cluster-of-actor durability is explicitly declined per the WEFT decline list.

### Durable execution-event subscriptions

The accepted execution-event bus is the typed signal source for internal
execution facts. A workflow subscription names an exact topic and bounded
predicate over the generated, secret-free catalogue; it runs only after the
source event and outbox commit. The consumer uses an exclusive native cursor,
bounded batch and lease, and at-least-once delivery. A matching event advances
only after one deterministic durable workflow-instance admission receipt; a
nonmatch advances directly. Retries, dead-letter/pause state, and loop
suppression are visible workflow state. This does not create a hidden direct
agent sink: reactions remain visible workflow nodes, and coordinator
observation uses a separate durable consumer. Full contract:
`ADR-2026-08-19-durable-execution-event-bus-and-bounded-subscriptions.md`.

## Workflow design discipline

The legacy auto-generated SDLC YAML (the default SDLC template) is the canonical example of *what not to do*. Long flat chain of `parent? → ack → dispatch → ack → dispatch` per work type, plus an opaque `Detect Work Type` switch, with tracker status names embedded in its branches. The pathology W1.b (recursive groups) was imported to fix.

**Top-level discipline:** A workflow's root view should fit on a single screen. Detail belongs in groups.

The user's manual SDLC (the canonical pattern this engine should be capable of expressing without ceremony):

1. Write a short paragraph about the capability/problem
2. Mention research agent
3. Manual review, mention backlog-writer
4. Manual move to backlog, mention agent → dev/coordination
5. Same for QA
6. Same for acceptance

Translates to:

```yaml
spec:
  steps:
    - id: trigger
      type: trigger
      next: [classify]

    - id: classify
      type: condition
      config:
        mode: switch
        action: donmai@2:agent.classify_request
        cases: [research, refinement, development, qa, acceptance, ad-hoc]
      branches:
        research: research_group
        refinement: refinement_group
        development: development_group
        qa: qa_group
        acceptance: acceptance_group
        ad-hoc: development_group
      defaultHandle: development

    - id: research_group
      type: group                     # W2 — group with scoped typed interface
      config:
        ref: ./groups/research.yaml

    - id: refinement_group
      type: group
      config: { ref: ./groups/refinement.yaml }

    - id: development_group
      type: group
      config: { ref: ./groups/development.yaml }

    # ... etc
```

Top-level: 7 nodes (trigger + classify + 5 groups + maybe a terminal). Groups encapsulate the dispatcher gates, ack-then-queue chain, and per-stage logic. Each group internally fits its own single screen.

**The dispatch-stage node (`ADR-2026-11-02-stages-roles-and-stage-cards.md` D11, Accepted 2026-11-03).** Once stages carry their own cards and outcome transitions, the per-stage branches collapse further. The tracker SDLC template becomes two paths, "work item entered a stage" and "mention on a work item", both calling one generic **dispatch-stage** node. The card (the stage's default, or the stage card a mention names by handle or keyword), model selection, skills, credentials and the next status all come from configuration, so adding a card to a stage or a stage to a project needs no workflow edit, and the same template runs unmodified against two different status vocabularies. A shipped template holds no card ids, model or profile ids, credential ids or tracker status names, and a lint over shipped templates enforces it; node pins are a user override and never part of a template. Template size is reported before and after, not targeted.

## Locus of definition — user-visible nodes only

This is the binding architectural rule for the workflow engine and any framework that builds on top of it (templates, lifecycle configs, plugin-shipped flows):

> Every behavior that affects the user's process — transitions, conditions, agent dispatch, branching, success/failure handling — MUST live as a visible, editable node on the workflow canvas (or in a user-edited workflow YAML). The platform provides composable primitives; users wire them up. Declarative shorthands (lifecycle tables, stage lists, prompt registries) are acceptable only as **sugar that compiles into user-visible nodes** at publish or render time — never into hidden auto-generated workflows or implicit framework behavior.

The transitions themselves are not the issue. `linear.issue.update`, `linear.issue.status_equals`, `agent.session.completed`, and the rest of the action/condition/trigger taxonomy already exist as nodes a user can place. The rule constrains where and how they are *defined*, not whether they exist.

### Corollaries

1. **No hidden workflows.** Anything the engine treats as part of "the user's process" is visible at the canvas root or one group level deeper. No auto-published companion workflows that the user did not author. A template that needs to ship a multi-step flow ships it as a *published workflow the user can see and edit*, not as code-generated SQL inserts on install.

2. **No required mutations.** Schema fields that force a transition, write, or side effect to exist are anti-patterns. A stage that wants to halt without mutating tracker state must be expressible. Optional fields are fine; required-with-no-no-op-default fields are not.

3. **Sugar compiles to nodes.** If the platform offers a compact declarative shorthand for a common pattern (e.g. `spec.lifecycle: { research: { trigger: …, exit: … } }`), the result on the canvas must be inspectable as if the user had drawn it. The user can then delete, reorder, or extend it.

4. **Closed registries are deprecated.** Hardcoded lists of stage ids, work types, or prompt keys lock users out of using the platform for processes the platform's authors didn't anticipate. Users supply names; the engine treats them as opaque strings. Validation rejects unknown *structure*, not unknown *names*. Applied to stages (`ADR-2026-11-02` D3): a stage's seven **roles** are structure, a closed set the machine branches on, while stage names, card names and tracker statuses are data. Work type is retired rather than opened.

5. **The Agent Exit primitive.** Today's "Agent Session Completed" and "Agent Session Failed" exist as two separate trigger node types. They fold into a single **Agent Exit** node with `success` and `fail` output edges, so post-agent flow is one node with two branches rather than two parallel trigger chains. This is the right primitive shape for the canvas; everything downstream (the locus rule, the lifecycle-config compilation target, the cross-link to Topology view) gets cleaner with it.

6. **Node transparency — every node's logic is on its surface.** A node's behavior must be visible and configurable from the canvas, not hidden in node-implementation code or behind opaque JSON payloads. A switch-mode condition that shows a list of case labels while its routing rules live in TypeScript is a black box from the user's perspective: they see *that* a decision happens, not *how*. So is any node that requires pasting a long JSON config blob to invoke hidden code paths the user cannot inspect. If a node's decision logic is non-trivial, that logic must be exposed as named, typed, editable inputs — rules, mappings, prompts, status tables — the user reads and revises without leaving the canvas. Concretely deprecated examples in the legacy default SDLC template:

   - **`agent.work_type.detect` ("Detect Work Type")** — node surface shows the case set [development, inflight, qa, acceptance, refinement, research]; the actual decision logic (`STATUS_WORK_TYPE_MAP`, mention-keyword scan, first-touch override) lives in platform-side node implementation code. Remediation: split into composable nodes (a Linear status condition, a comment-keyword condition, an explicit routing branch) that the user wires; *or* surface the mapping table and override rules as the node's editable config. Work type is now retired (`ADR-2026-11-02`), and the dispatch-stage node takes the second remediation: the status-to-stage mapping, the stage cards with their mention keywords, and the default are its visible configuration.
   - **`linear.issue.status_switch` ("Next Station")** — same shape; routing rules between native states live in code rather than on the canvas. Remediation: replace with `Linear Status Equals` condition nodes wired to user-labelled outgoing branches.

   These are slated for removal as part of unwinding hidden SDLC auto-generation; the principle generalises beyond them. Any future node that proposes "logic in code, labels on canvas" fails this corollary.

   **Applied to stage configuration (`ADR-2026-11-02` D11.4).** Stage configuration across the system → org → project → workflow cascade supplies **inherited defaults** for cards, model selection, skills and outcome transitions. The workflow keeps final authority and may override any value. The dispatch-stage node always shows the effective values (statuses, stage, cards and default, selections, skills, transitions) and the source of each, so inherited configuration is visible and editable at the node, never hidden behaviour. Corollaries 3, 4 and 6 are applied here, not changed.

### How to apply this rule in design reviews

When reviewing a PR, ADR, or workflow template, ask:

- *Does this introduce behavior the user didn't place on the canvas?* If yes, redesign so the behavior is a node the user sees.
- *Does this require a tracker mutation, write, or side effect for the workflow to be "successful"?* If yes, make it optional and let the user wire the mutation.
- *Does this hardcode a list of names (stages, work types, profiles, prompts) that the platform's runtime accepts?* If yes, open the registry. Validate structure, not vocabulary.
- *Does this node show case labels, action names, or status pills while its actual decision logic lives in node-implementation code?* If yes, expose the logic as editable config on the node, or split into smaller composable nodes whose behavior is fully expressed by their wiring.
- *Does invoking this node require pasting an opaque JSON blob the user can't reason about line-by-line?* If yes, redesign the node's surface so its inputs are named, typed, and individually editable.
- *Does this ship a compact declarative form?* That's fine — if and only if its compile target is a user-visible node graph.

The corollaries above are the test, not the principle itself; new corollaries can be added when an unanticipated coupling pattern shows up. See `ADR-2026-05-03-locus-of-workflow-definition.md` for the full decision record and the wave-7 + legacy-SDLC inventory that motivated it.

## Templating and inter-node output piping

`apiVersion: workflow/v1` supports Handlebars-style templating against the trigger payload (`{{ trigger.data.* }}`):

```yaml
config:
  issueId: "{{ trigger.data.issueId }}"
  promptContext: "{{ trigger.data.body }}"
```

`apiVersion: workflow/v2` adds typed references to upstream node outputs. The canonical form is `{{ nodes.<id>.output.<field> }}`:

- Each node may declare an `outputSchema` describing its fields and types.
- Downstream nodes reference upstream outputs with `{{ nodes.<id>.output.<field> }}`.
- The engine validates references and declared type compatibility at compile time (W1).
- `{{ trigger.* }}` is shorthand for a trigger output and remains valid for runtime-typed trigger payloads.

The accepted canonical choice and migration guidance are recorded in `ADR-2026-04-28-workflow-piping-uses-nodes.md`.

**Next format version: CEL** (`ADR-2026-12-01-engine-contracts.md` D4). A field is a literal or `"= <cel>"` and keeps its CEL type; a string field may interpolate `"text {{ <cel> }} text"`. Namespaces are `trigger`, `event`, `steps.<id>.outputs.<outcome>`, `params`, `session`, `item` and `index` inside `map`, and `state` inside loops. There is no environment, clock or randomness, and secrets never appear in expressions. The Go reference checker is the checker of record; every evaluator passes one shared vector suite. The Handlebars forms above are converted at the format cut. The v1 form `{{ trigger.data.* }}` continues to work unchanged; it is not silently reinterpreted as an implementation-specific v1.1 carrier. Platform-specific validator and deployment details belong in the platform extension; this grammar section does not claim an OSS release from platform evidence.

## Versioning

Versions are immutable and identified by digest (`ADR-2026-12-01-engine-contracts.md` D1.1, D5).

### 1. Engine `apiVersion`

> **Amended 2026-12-02** by [`ADR-2026-12-01-open-contract-names-and-versions.md`](ADR-2026-12-01-open-contract-names-and-versions.md) D2: the `workflow/v3` cut declares `apiVersion: donmai.dev/v3`, `kind: Workflow` and, for portable files, `profile: portable/1`. A composing control plane may define a superset under its own domain and reads the open spelling.

`workflow/v1` and `workflow/v2` are today's grammars; `workflow/v2` adds inter-node output piping, declared output schemas and their validation. An implementation-specific carrier such as `v1.1` is never silently substituted for `workflow/v1`. The next format version is `apiVersion: donmai.dev/v3`, `kind: Workflow`; a portable workflow also declares `profile: portable/1`. A breaking format change runs old and new side by side for a deprecation window and ships with a converter.

### 2. Published versions and digests

A version's identity is the SHA-256 of its canonical JSON (RFC 8785), excluding layout. Drafts are mutable and never reached by a trigger or call; a published version is never edited in place. Publishing resolves node majors, sub-workflows, templates and agent cards into a lockfile stored with the version. A session pins the workflow digest and the lockfile digest, so in-flight sessions keep their version when the definition changes. A moving reference (`stable`, `latest`, an environment) is an alias resolved at admission and recorded.

### 3. Node versions

A node's identity is `publisher/package.node@major`. A minor or patch release must pass a mechanical schema diff; a new major is a new identity that runs beside the old one. Deprecation carries `successor` and `deprecatedAfter`, and `migrations` converts configuration from the previous major with a CEL expression. The validator refuses a node past its `deprecatedAfter` date. This replaces the `<plugin>@<major>:<verb>` pin.

## Topology view (cross-link)

The platform's Topology view (live, React Flow-based) renders **workflow runs in flight**, not workflow *definitions*. It shows: Issue Cluster → Sessions → Sub-agents → Satellites. Sub-agents appear from the typed `subagent.started`, `subagent.completed` and `subagent.failed` events (`ADR-2026-08-16`), never from one harness's delegation-tool events. A harness adapter emits them for its own native delegation tool and for any delegation tool an extension delivery declares, and an admitted child also appears through its delegation edge. A harness whose computed `EmitsSubagentEvents` bit is false contributes no sub-agent nodes, and the view never infers them from a tool name ([`ADR-2026-10-03-sub-agents-for-dispatched-sessions-and-non-native-harnesses.md`](ADR-2026-10-03-sub-agents-for-dispatched-sessions-and-non-native-harnesses.md)).

Detail in `013-orchestrator-and-governor.md`. Worth knowing here: the engine emits structured run events that the Topology view subscribes to via SSE; gates show as "waiting for `<eventType>`" with timeout countdown.

## OSS vs SaaS responsibilities

Per `ADR-2026-12-01-open-core-line-for-the-workflow-engine.md`: the open layer is the single-player engine; a hosted control plane is the multiplayer one.

| Concern | Open layer | Hosted control plane |
|---|---|---|
| Grammar, node specification schema, CEL conventions | ✅ owns and ships | consumes and extends |
| Offline validator (Go) and its fixtures | ✅ ships | its own validator passes the same fixtures |
| Single-player executor for the portable profile, with a local journal and local triggers | planned (after the next format version freezes) | — |
| Golden-session corpus | ✅ owns | runs it in CI |
| Full-profile runtime, designer, settings cascade, coordination primitives, approvals queue, environments and promotion | ❌ | ✅ owns |
| Node package registry, signing, mounting, marketplace, cross-tenant templates | ❌ (compiled-in nodes only) | ✅ owns |
| Migration tooling for format versions | ✅ ships the converter for portable files | ✅ converts stored workflows |

No row may claim an open implementation that does not exist. The open layer defines only interfaces it implements; hosted features are specified in the platform corpus.

## Open questions

1. **Inter-node output piping (workflow/v2).** Resolved. The canonical form is `{{ nodes.<id>.output.<field> }}`, with `{{ trigger.* }}` shorthand; `{{ trigger.data.* }}` remains the v1 form. See `ADR-2026-04-28-workflow-piping-uses-nodes.md`.
2. **Group versioning.** Groups can ship as separate files (`./groups/research.yaml`). Should groups be versionable independently of their parent workflow? Default: yes — a group is a Workflow Definition with declared interface ports; pin like a plugin.
3. **Workflow as kit contribution.** Should kits (`005`) be allowed to contribute workflow templates? Default: yes — a Spring kit might ship a "Spring-typical QA pipeline" template. Plugins (`015`) can also; kits are a sibling.
4. **Compile-time vs install-time validation cost.** Compile is fast on small workflows; on large workflows with many groups + cross-plugin dependencies, validation cost grows. Mitigation: incremental compile (only re-validate changed steps + their type-frontier).
5. **AI-builder generation conventions.** When AI generates a workflow YAML, the legacy SDLC anti-pattern (long flat chains) emerges naturally. Worth a "design lint" pass that scores generated workflows on group-density, max top-level node count, and verb-namespace cleanliness. Future tooling, post-W3.
6. **Manual designer round-trip.** Today's React Flow designer emits YAML with broken indentation (visible in the SDLC YAML file). Pre-W3 fix worth tracking, but ultimately an AST-source-of-truth refactor (W3) closes it.

These are intentional gaps for ADRs as we get implementation experience.
