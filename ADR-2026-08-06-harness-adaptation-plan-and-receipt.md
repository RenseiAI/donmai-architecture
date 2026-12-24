---
status: Accepted
boundary: shared
split: inline-addenda
date: 2026-08-06
---

# ADR-2026-08-06 — Harness adaptation plan and applied receipt

**Status:** Accepted (architecture; implementation and promotion evidence pending)
**Date:** 2026-08-06
**Boundary:** shared (OSS-canonical contract here; the platform corpus carries a
thin mirrored stub and control-plane implications)
**Authors:** mixed-agent execution architecture lane

## Context

An admitted execution cell proves that one harness, model, endpoint, auth
binding, placement, session mode, and capability set may run together. It does
not yet prove that the selected harness has received the instructions, hooks,
tools, services, files, environment, and lifecycle adapters required for that
specific session.

Those concerns are currently projected through provider-specific code paths.
Some harnesses accept native system instructions, some expose only an append
flag, and some PTY paths receive only a seeded user turn. MCP may be a native
configuration, a temporary file, a gateway, or a runner-authored in-box stdio
server. Tool policy may be a native allow/deny grammar or a handshake-verified
injected boundary. Skills and intelligence services may become prompt text,
tools, environment, or files. Unsupported fields are sometimes stripped with a
warning. A role card can currently become a whole-system-prompt override and
therefore displace the harness operating protocol.

That last behavior conflates two different authorities:

- the **harness operating protocol** says how this harness works safely and how
  it participates in the execution layer; and
- **role intent** says what role the agent performs and what output it owes.

The same separation is required for child work. A harness-native child can
inherit mechanics from its parent process, while any headlessly drivable
harness can also be invoked as a child through an orchestrated, A2A, or host-CLI
edge. Neither path may bypass adaptation or evidence.

## Decision

After execution-cell admission (and after the claim gate for a claim-bound
placement) but before credential delivery and process spawn, the execution
layer MUST compute and apply a closed, versioned `HarnessAdaptationPlan`. It
MUST persist an initial `AppliedAdaptationReceipt` before spawn and append
runtime/cleanup outcome records as the session proceeds.

The plan is selected by the exact harness manifest, pinned harness version,
session mode, admitted capability grants, and operational-payload digest. It is
never inferred from a vendor/provider family name. Required entries that cannot
be applied deny spawn. An alternate delivery is legal only when the caller or
policy explicitly authorized that named downgrade before admission.

### D1 — Layered instruction authority

Instruction composition has four separately owned layers:

1. **Harness operating protocol** — harness/version-owned safety, lifecycle,
   control, and tool-use instructions. It is always preserved. No role card,
   kit, capability, model profile, or ordinary caller prompt may replace it.
2. **Base instructions** — execution-policy and session-mode instructions. The
   plan names `preserve`, `append`, or `replace`. `replace` requires an explicit
   `ReplacementAuthorizationRef` from the mode/policy authority and still does
   not replace the harness operating protocol.
3. **Role intent** — purpose, responsibilities, output contract, and behavioral
   emphasis, carried by `RoleIntentRef`. It is structured context or an ordered
   append, never implicit replacement authority.
4. **User turn** — the task prompt plus ordered prepend/append amendments. A
   user-turn amendment cannot be silently promoted into system/base authority.

> **Amended 2026-12-02 (provider policy).** When the base layer is replaced by a lean
> prompt profile, the `ReplacementAuthorizationRef` names the provider policy version
> digest and entry that allowed it. Each harness declares its prompt deliveries
> (append, replace) per login type, with fixture evidence; a replace with no declared
> delivery for the session's login type is refused before spawn.

```ts
type BaseInstructionStrategy = 'preserve' | 'append' | 'replace'
type UserPromptPosition = 'prepend' | 'append'

interface ContentRef {
  ref: string
  digest: string
  mediaType: 'text/plain' | 'text/markdown' | 'application/json'
}

interface ReplacementAuthorizationRef {
  id: string
  authority: 'session_mode' | 'execution_policy'
  scopeDigest: string
}

interface RoleIntentRef {
  id: string
  version: string
  purposeDigest: string
  responsibilityDigest?: string
  outputContractDigest?: string
}

interface BaseInstructionAdaptation {
  entryId: string
  strategy: BaseInstructionStrategy
  contentRef?: ContentRef
  replacementAuthorizationRef?: ReplacementAuthorizationRef
}

interface UserPromptAmendment {
  entryId: string
  amendmentId: string
  position: UserPromptPosition
  order: number
  contentRef: ContentRef
}
```

`preserve` means use the harness/version baseline unchanged. `append` preserves
that baseline and adds content after it. `replace` replaces only the replaceable
base-instruction layer and is invalid without explicit authorization. Content is
referenced by stable ref and digest; receipts do not copy prompt bodies.
`append` and `replace` require `contentRef`; `preserve` forbids it. A role-intent
ref names digests of role-owned content, not a rendered prompt or replacement
authorization.
The matching base entry uses `preserve_existing` only for `preserve`; append or
replace name the exact native API/config/CLI/prompt delivery used by the
harness profile.

Ordering is deterministic: ascending `order`, then `amendmentId` as a stable
tie-break. The receipt records the ordered digests actually applied.

### D2 — Closed adaptation plan

```ts
type AdaptationChannel =
  | 'base_instruction'
  | 'role_intent'
  | 'user_prompt_amendment'
  | 'lifecycle_hook'
  | 'mcp_server'
  | 'native_tool_definition'
  | 'tool_permission'
  | 'skill'
  | 'prompt_partial'
  | 'service'
  | 'credential_binding'
  | 'environment_binding'
  | 'config_file'
  | 'config_home'
  | 'endpoint_binding'
  | 'interactive_input'
  | 'event_normalization'
  | 'replay'
  | 'resume'
  | 'approval'
  | 'child_adapter'
  | 'cleanup'

type DeliveryStrategy =
  | 'preserve_existing'
  | 'native_api'
  | 'native_config'
  | 'cli_flag'
  | 'config_file'
  | 'environment'
  | 'gateway'
  | 'runner_in_box_stdio'
  | 'prompt_append'
  | 'injected_boundary'
  | 'host_adapter'

type AdaptationPhase =
  | 'pre_spawn'
  | 'spawn'
  | 'runtime'
  | 'shutdown'
  | 'cleanup'

interface AdaptationPlanEntry {
  entryId: string
  channel: AdaptationChannel
  required: boolean
  phase: AdaptationPhase
  delivery: DeliveryStrategy
  sourceRefs: string[]
  contentDigest?: string
  capabilityRef?: string
  permissionGrammarId?: string
  hookLocus?: 'host' | 'runner' | 'harness'
  cleanupEntryId?: string
  downgradeAlternatives?: string[]
  parametersDigest?: string
}

interface HarnessAdaptationProfileRef {
  id: string
  version: string
  manifestDigest: string
  wireProtocol: string
  transport: string
}

interface HarnessAdaptationPlan {
  contractVersion: 'donmai.harness-adaptation/v1alpha1'
  planId: string
  admissionReceiptId: string
  claimReceiptId?: string
  operationalPayloadDigest: string
  harness: HarnessRef
  harnessVersion: string
  upstreamBinaryVersion?: string
  adaptationProfile: HarnessAdaptationProfileRef
  sessionMode: SessionMode
  roleIntentEntryId?: string
  roleIntentRef?: RoleIntentRef
  baseInstructions: BaseInstructionAdaptation
  userPromptAmendments: UserPromptAmendment[]
  entries: AdaptationPlanEntry[]
  planDigest: string
  createdAt: string
}
```

`planDigest` is the lowercase SHA-256 digest of the canonical closed-plan
serialization with the `planDigest` field itself omitted. The generated
contract owns the canonical serialization; implementations may not hash a
partial projection or rendered prompt/config payload instead.

The schema is closed. Unknown `contractVersion`, channel, delivery strategy,
phase, or field is a typed pre-spawn denial. Every entry has a stable identity
so application and cleanup are idempotent.

The specialized instruction fields are closed projections of `entries`, not a
second source of truth: `baseInstructions.entryId` matches exactly one
`base_instruction` entry; every amendment `entryId` matches one
`user_prompt_amendment` entry; and `roleIntentEntryId` plus `roleIntentRef` are
both present or both absent and match one `role_intent` entry. Any digest,
required flag, source, or delivery mismatch is a malformed plan denial.

An adaptation manifest attached to the exact harness/version contains one or
more profiles keyed by wire protocol, transport, session mode, endpoint/auth
mechanism constraints, and observed evidence. This is what keeps a shared raw
loop, multi-protocol harness, local subscription, API key, optional-key local
endpoint, and gateway path from collapsing into one provider-name guess. Each
profile declares:

- supported instruction strategies by headless and interactive mode;
- hook loci and lifecycle phases;
- MCP delivery strategies;
- native tool-definition and permission grammars;
- skill, partial, and service delivery strategies;
- credential-reference binding plus environment, config-file, config-home,
  endpoint, and cleanup behavior;
- interactive input, event, replay, resume, approval, and child adapters; and
- the evidence tier for each claim.

The plan compiler intersects that profile with the admitted cell, grants, and
operational payload. A generic harness or provider-family default may narrow
behavior, but may not create a capability absent from the exact profile. Raw
Gemini, raw Ollama, and an OpenAI-compatible local endpoint therefore use
different profile refs even when they share implementation machinery.
Commercial mode and auth mechanism come from the admitted `AuthBindingRef`:
harness-bound subscription/local OAuth, portable API key, self-hosted optional
key, and no-auth bindings remain distinct even when a product or harness offers
more than one of them.

### D3 — Services, skills, tools, and MCP are separate channels

The plan preserves the distinction between:

- a **service grant** (Memory, Code Intelligence, Architectural Intelligence,
  A2A, Kits, SCM, or another typed service), plus any separate credential
  binding that authorizes it;
- its **delivery mechanism** (native tool, MCP, gateway, CLI/config, in-box
  server, environment, file, or prompt amendment); and
- **usage guidance** explaining when the agent should call it.

Prompt guidance never proves that a service or tool is active. For example, a
required MCP-delivered capability cannot be replaced with “run this CLI” text
unless that exact CLI downgrade was named in advance, admitted, applied, and
recorded. A capability partial is attached automatically when its capability is
granted; users do not need to select a second magic partial to make the service
work. Optional explanatory partials may remain separately selectable.

Tool definitions and permissions are also independent. A harness can know a
tool exists while lacking a deny-preserving policy grammar. Autonomous spawn is
denied when the admitted policy cannot be enforced through a native grammar or
a handshake-verified injected boundary. Broad bypass flags are not an
adaptation strategy.

Secret material is delivered only after a successful initial receipt. Plans and
receipts contain secret/resource references and non-secret parameter digests,
never keys, tokens, credential payloads, auth headers, or rendered secret files.

**Addendum 2026-08-12 — host-side extension delivery adds no channel name.**
[`ADR-2026-08-12-pi-extension-delivery-seam-and-capability-pack-boundary.md`](ADR-2026-08-12-pi-extension-delivery-seam-and-capability-pack-boundary.md)
D1.1 places injected extensions inside the vocabularies above rather than beside
them: an injected pack's tools are `native_tool_definition` entries, its hooks
are `lifecycle_hook` entries, both delivered as a materialized artifact selected
by an explicit load path, while a handshake-verified policy extension keeps
`injected_boundary`. No `AdaptationChannel` and no `DeliveryStrategy` is added.
This is the closed schema doing its job: a delivery mechanism that needed a new
channel name would be a capability arriving without passing the parity gate,
and the seam is deliberately a plural on an existing channel rather than a new
one.

**Addendum 2026-08-13 — the capability→channel binding is a registry lookup, and
the receipt attests the delivered surface.**
[`ADR-2026-08-13-capability-realization-registry-and-viability-of-absence.md`](ADR-2026-08-13-capability-realization-registry-and-viability-of-absence.md)
names the object this decision's three-way distinction has always been about. The
binding from a granted capability to the channel entries that deliver it is a
**realization**, looked up in a registry keyed on capability × harness adapter
version — never assembled by whichever caller built the spec, which is a fact
with more than one producer. A realization composes only from the channel and
delivery vocabularies of D2, so it adds no name here either.

That ADR also strengthens D4's `installed` outcome for entries a realization
produced: `installed` requires the surface **observed** after application to
contain every identity the recipe declared, drawn from the artifact the executor
itself reads rather than from the runner's record of what it wrote. A short
surface is `required_entry_denied`, never `downgraded` — `downgraded` keeps
exactly the meaning D4 gives it, a pre-authorized named alternative present in the
plan. No channel, delivery strategy, phase, outcome, or denial code is added; the
attestation is additional evidence on existing entries.

**Amendment 2026-09-27 — the bypass rule applies to every session mode and is
keyed to a level.**
[`ADR-2026-09-27-execution-security-levels.md`](ADR-2026-09-27-execution-security-levels.md)
extends this decision's rule — broad bypass flags are not an adaptation
strategy — from autonomous spawn to **every session mode**. Autonomous,
human-controlled and interactive sessions resolve the same effective
`executionSecurity` levels and receive the same rendering, including the
always-on tool deny baseline. **The level is decided by proof, not by the
flag:** a no-prompt mode whose deny rules hold, proven by the exact version's
negative fixture, may render `deny-list`; a flag that disables policy
enforcement itself, not just prompts, may be rendered **only** where the
effective `toolApproval` level is `bypass`; and a full-filesystem or
full-network grant only where every dimension it opens is at index 0 — never
because a mode, a harness default or a missing grammar makes it convenient.
Where the effective level is above `bypass` and the exact
harness/version has neither a native grammar nor a handshake-verified injected
boundary for it, the plan is denied with `execution_security_unrenderable`; it
is never rendered weaker. Rendering uses the channel and delivery vocabularies
of D2 (`tool_permission`, `config_file`, `config_home`, `environment_binding`,
`injected_boundary`, `host_adapter`); no channel or delivery strategy is added.

### D4 — Applied receipt and truthful denial

```ts
type AdaptationOutcome =
  | 'installed'
  | 'preserved'
  | 'amended'
  | 'denied'
  | 'downgraded'
  | 'pending_runtime'
  | 'pending_cleanup'
  | 'cleaned'

type AdaptationDenialCode =
  | 'unsupported_contract_version'
  | 'unknown_harness_adaptation_manifest'
  | 'unsupported_harness_version'
  | 'unsupported_instruction_strategy'
  | 'replacement_not_authorized'
  | 'delivery_unsupported'
  | 'permission_boundary_unavailable'
  | 'required_entry_denied'
  | 'downgrade_not_authorized'
  | 'application_failed'
  | 'secret_material_detected'

interface AppliedAdaptationEntry {
  entryId: string
  outcome: AdaptationOutcome
  appliedDelivery?: DeliveryStrategy
  artifactRefs?: string[]
  evidenceDigest?: string
  downgradeToEntryId?: string
  denialCode?: AdaptationDenialCode
  detail?: string
}

interface AppliedAdaptationReceipt {
  contractVersion: 'donmai.harness-adaptation/v1alpha1'
  receiptId: string
  planId: string
  admissionReceiptId: string
  claimReceiptId?: string
  planDigest: string
  decision: 'ready' | 'denied'
  entries: AppliedAdaptationEntry[]
  recordedAt: string
}

interface AdaptationOutcomeRecord {
  contractVersion: 'donmai.harness-adaptation/v1alpha1'
  outcomeRecordId: string
  receiptId: string
  entryId: string
  outcome: Extract<AdaptationOutcome, 'installed' | 'denied' | 'cleaned'>
  evidenceDigest?: string
  denialCode?: AdaptationDenialCode
  recordedAt: string
}
```

The initial receipt is immutable and is persisted before credential delivery
and spawn. Pre-spawn entries must already be terminal (`installed`, `preserved`,
`amended`, `downgraded`, or `denied`). Runtime and cleanup entries may be
`pending_runtime` or `pending_cleanup`; their transitions are append-only
`AdaptationOutcomeRecord`s, never mutations to the initial receipt.

The initial `entries` array is a total, closed projection of the plan: every
plan entry appears exactly once, no unknown or duplicate `entryId` is allowed,
and omission of either a required or optional entry is a malformed-receipt
denial. Each outcome must be valid for the entry's channel, phase, and selected
delivery. `decision='ready'` is valid only when every required pre-spawn/spawn
entry has a successful terminal outcome (including an authorized downgrade),
every required runtime/cleanup entry is explicitly pending or already
successful, and no required entry is denied. Receipt validation fails closed;
it never repairs missing evidence by inference from process state.

A `ready` receipt contains no denied required entry. Any required entry denial
produces `decision='denied'` and zero credential-delivery/spawn side effects.
Optional denial is truthful and visible. `downgraded` is valid only when it
names the original entry, selected alternative, and pre-authorized alternative
from the plan. There is no warn-and-strip path for a required entry.

If a required runtime entry later records `denied` (for example, a verified
policy boundary or hook bridge loses integrity), the host stops the session and
records a typed terminal failure. If required cleanup cannot be evidenced, the
affected process/config-home/workarea resource is quarantined from reuse and
the cleanup retry remains bounded and idempotent. Optional runtime/cleanup
failures remain visible but follow the caller's admitted continuation policy.

**Amendment 2026-09-27 — the receipt reports execution-security levels, and
secrets wait for them.**
[`ADR-2026-09-27-execution-security-levels.md`](ADR-2026-09-27-execution-security-levels.md)
D4 adds two fields to `AppliedAdaptationReceipt`: `executionSecurity`, the
per-dimension `required`, `achievedLevel` and `enforcingLayers` report, with a
required `denyBaseline` on `toolApproval` and `network`, and an
optional `provisioningRecordId` referencing the record written by a control
plane that provisioned the execution context. `AdaptationDenialCode` gains
`execution_security_unrenderable`. The D5 condition "if ready: deliver secrets"
now also requires the report and, **when the control plane provisioned the
context**, its provisioning record to meet every level on the control plane's
own stamp — never the `required` value the report echoes. Otherwise the secret
release is refused with `execution_security_receipt_unmet` (a code of that
ADR's closed `ExecutionSecurityRefusalCode`, not of `AdaptationDenialCode`),
with zero credential-delivery and zero spawn side effects. A missing
provisioning record for a provisioned context and a session with no stamp are
refused at any level. Only a legacy runner's absent report is read as a level,
and it achieves exactly index 0.

### D5 — Orchestration order

```text
DispatchIntent
  → execution-cell admission and immutable AdmissionReceipt
  → [claim-bound] narrow-only host claim and immutable ClaimReceipt
  → resolve exact harness/version adaptation manifest
  → compile HarnessAdaptationPlan
  → apply pre-spawn entries
  → persist initial AppliedAdaptationReceipt
  → if ready: deliver secrets and spawn exact admitted cell
  → append runtime and cleanup outcome records
```

Admission proves the requested capability can exist in the cell. Adaptation
proves how this harness instance received it. The adaptation plan cannot change
the admitted harness, model, endpoint, auth binding, placement, session mode,
capability grants, or fallback result. A required adaptation failure requires a
new dispatch/admission attempt if a different cell is desired.

**Amendment 2026-09-09:**
[controller-registered host preflight](ADR-2026-09-09-controller-registered-host-preflight.md)
adds an order constraint for negotiated `execution-runtime-binding/v2` only:
after the actual host receipt is validated/fsynced and before credential hooks
or spawn, register its exact bytes and receive the admission owner's committed,
authenticated acknowledgement. The host selects the registrar from trusted
configuration, never caller work-item URLs; a challenge only correlates the
context. Missing/refused/ambiguous acknowledgement permits no materialization
or spawn. V1 plan/receipt vocabulary and ordering remain unchanged. This
accepted amendment is not evidence of v2 implementation or runtime readiness.

**Amendment 2026-09-16:**
[`ADR-2026-09-16-refreshable-protected-http-mcp-authorization.md`](ADR-2026-09-16-refreshable-protected-http-mcp-authorization.md)
adds `execution-preflight-protected-mcp-config/v2` as a closed
materialization beneath the existing `mcp_server`, `credential_binding`,
`config_file`, and `host_adapter` vocabulary. It adds no channel, delivery
strategy, outcome, or denial code here. Its protected materialization joins one
actual common bearer-file materialization and carries only digests and
references; the executable helper remains private runtime state and never an
authored plan field. The initial receipt and host acknowledgement remain
immutable when file content rotates. V1 bytes and semantics remain unchanged;
v2 release, activation, runtime readiness, and live acceptance require the
accepted ADR's staged evidence.

**Amendment 2026-12-23:**
[`ADR-2026-12-23-later-user-turns.md`](ADR-2026-12-23-later-user-turns.md)
D1 and D2: the plan covers the launch, including the first user turn. A later user
turn is a separate, typed input. The adapter verifies the plan against the
unchanged launch input, every field as at launch, and only then lets the text of
the later turn take the place of the user turn. The plan does not list the allowed
kinds, and its bytes do not change.

### D6 — Interactive, replay, and approval adapters

Headless and interactive execution are modes of the same admitted harness, but
may require different adaptation entries. A PTY path that cannot carry the same
base instructions, policy boundary, tools, services, events, or endpoint pin as
the headless path must declare that gap. It may not inherit headless evidence.

`interactive_input`, `event_normalization`, `replay`, `resume`, and `approval`
entries bind the selected mode to the common `SessionRef` lifecycle. A session
is watchable/replayable only when the exact mode has evidence for the relevant
adapter. Terminal byte capture does not by itself prove structured-event,
resume, or approval fidelity.

### D7 — Native and non-native children

Every child execution cell gets its own adaptation plan and receipt. The
parent/child edge still owns the delegation transport:

- `native_harness` adds a native-child adapter entry that maps child identity,
  events, cancel, and terminal state onto the child `SessionRef`;
- `platform_dispatch`, `a2a`, and `host_cli` run the ordinary pre-spawn
  adaptation sequence for the independently admitted child.

A native child may explicitly reuse a parent process, config home, tool bridge,
or service connection. Each reuse is a referenced adaptation entry and resolver
decision, not inheritance by process accident. Native support remains an
optimization. Every production headless harness must prove at least one
non-native child path even if it also supports native children.

### D8 — Normative conformance fixtures

The generated conformance suite MUST include positive and negative fixtures for
each pinned harness/version and each supported session mode. Current
implementation work must cover at least these fixture families without treating
the list as a capability claim:

| Fixture family | Required proof |
|---|---|
| Claude Code | append/base behavior, CLI tool allow/deny, MCP config, endpoint env, headless and PTY differences, native-child event mapping |
| Codex | base-instruction/app-server behavior, approval bridge, MCP config, output/event mapping, headless and PTY differences |
| Amp | user/base instruction truth, MCP config, deny-preserving policy or typed denial, endpoint lockout, event/teardown behavior |
| Antigravity | ACP channels (MCP through `session/new`, workspace rule file, permission answers by policy), local-auth isolation, unsupported channel denials (skills, hooks, prompt replace), teardown; amended 2026-12-02 by `ADR-2026-12-02-antigravity-harness-over-acp.md` (the PTY wrapper was retired) and 2026-12-19 (interactive sessions via a donmai-owned ACP console bridge under the PTY host with human-controlled profiles and attended permissions; `agy` itself remains over ACP pipes and is never PTY-wrapped) |
| OpenCode | config-home isolation, native permission map, MCP/config path truth, endpoint lockout, event/replay behavior |
| pi | RPC policy-handshake boundary, config-home isolation, tool registration, no-MCP truth, replay/resume |
| Raw API | native system/user/tool projection per exact protocol; Ollama and Gemini remain separate exact endpoint/protocol fixtures |
| Shell | interactive-only truth, no model/tool/service claims, terminal lifecycle |
| OpenAI-compatible local endpoint | exact harness × openai-compatible protocol × optional-key endpoint binding, including LM-Studio-shaped local inventory; never a provider-name shortcut |

The deterministic stub adapter may serve as a schema/conformance oracle but is
never production eligible and does not satisfy any real-harness fixture.

For every fixture family, tests assert:

1. preserve/append/authorized-replace instruction outcomes and an unauthorized
   replacement denial;
2. ordered user-prompt amendments;
3. each declared hook, MCP, tool, permission, skill, service, credential,
   environment, config, endpoint, and cleanup channel;
4. required-channel denial has zero spawn and secret-delivery side effects;
5. optional denial and authorized downgrade appear in the receipt;
6. secret-bearing fields cannot serialize into plan/receipt evidence;
7. cleanup is idempotent and evidenced; and
8. native-child conformance where claimed plus at least one non-native child
   smoke for every headlessly drivable production harness.

Fixtures must be generated from the exact adaptation manifest and pinned
binary, then checked against observed behavior. A fixture may lower evidence or
deny a channel; it may not edit the manifest into truth after the fact.

## Consequences

### Positive

- The admitted cell and the applied harness configuration become separate,
  auditable facts.
- Role cards can express rich role intent without replacing harness safety and
  operating protocol.
- Harness asymmetry is explicit without forcing a lowest-common-denominator
  abstraction.
- Interactive and child sessions use the same lifecycle while retaining
  mode-specific proof.
- “Service requested” can no longer silently mean “prompt mentioned a CLI.”

### Negative

- Each harness/version needs another manifest surface and more conformance
  fixtures.
- Plans and append-only receipts add durable records and cleanup bookkeeping.
- Existing warn-and-strip behavior must migrate behind the legacy adapter until
  all callers express required versus optional intent.

### Risks

- A manifest may overstate delivery until observed conformance gates it; routing
  therefore continues to use the evidence ladder, not declarations alone.
- Prompt layering can still duplicate instructions if content identities are
  not stable; digest-based fixtures and deterministic ordering are mandatory.
- Native-child adapters may lack upstream correlation fidelity. Such harnesses
  remain eligible through a non-native child path but cannot claim native-child
  lifecycle support.

## Alternatives considered

- **Continue translating a single generic spawn spec.** Rejected: omission and
  silent stripping hide real harness differences and cannot evidence cleanup.
- **Treat role-card system prompt as the whole harness prompt.** Rejected: role
  intent does not own the harness operating protocol or safety boundary.
- **Make every capability MCP.** Rejected: some services are native tools,
  gateways, hooks, files, or in-box processes, and some harnesses lack MCP.
- **Require native child support.** Rejected: any headlessly drivable harness
  can be a child through another admitted transport.
- **Put adaptation fields into `ResolvedExecutionCell`.** Rejected: the cell is
  identity/admission truth. Application is a later side effect with its own
  evidence and failure modes.

## Affected documents

- `002-provider-base-contract.md` — adds the harness adaptation surface and
  removes required-field warn-and-strip as a valid v1alpha1 outcome.
- `005-kit-manifest-spec.md` — kit contributions become source-addressed plan
  entries with deterministic prompt order and explicit failure semantics.
- `006-cross-provider-interactions.md` — adds the admission → adaptation → spawn
  seam.
- `007-intelligence-services.md` — service activation and usage guidance become
  separate, receipted channels.
- `013-orchestrator-and-governor.md` — inserts adaptation between claim/admission
  and credential delivery/spawn.
- `ADR-2026-06-15-kit-session-start-context.md` — amends graceful fragment loss
  when a required contribution was admitted.
- `ADR-2026-07-05-self-referential-stdio-mcp-in-box-capability.md` — amends
  prompt-only fallback and version-skew behavior to require explicit downgrade.
- `ADR-2026-07-24-harness-addition-v2-checklist.md` — adds adaptation manifest,
  fixture, receipt, and child gates.
- `ADR-2026-08-05-versioned-execution-cell-and-session-reference.md` — binds the
  post-admission adaptation record before spawn.

No synchronized `BOUNDARY-SYNC` section changes.

## Affected work items

The mixed-agent execution program tracks implementation by execution layer,
control plane, and smoke suite. Tracker identifiers remain in the project
tracker rather than the brand-neutral OSS corpus.

## Implementation notes

The current `Spec`, prompt builder, harness manifests, kit loader, MCP builder,
and per-harness spawn adapters become legacy inputs to the first plan compiler.
Migration should preserve old payload bytes while emitting `legacy_inference`
and optional-denial evidence. The control plane resolves role intent, explicit
required/optional capability intent, and authorized alternatives; the OSS
execution layer owns exact-harness application, pre-spawn denial, lifecycle
records, and platform-free conformance fixtures.

Current implementation deltas that the first compiler must close include the
whole-baseline `SystemPromptOverride`, headless/PTY prompt asymmetry, coarse
boolean manifest claims, warn-and-strip spec translation, and harness-specific
temporary config/config-home cleanup. Existing read sites are evidence inputs,
not proof that a channel is supported in every mode.
