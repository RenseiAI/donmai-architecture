---
status: Accepted
date: 2026-06-06
boundary: shared
split: synchronized-mirror
---

# ADR-2026-06-06-two-axis-provider-model

**Status:** Accepted
**Date:** 2026-06-06
**Accepted:** 2026-06-06 (owner sign-off).
**Boundary:** shared (OSS-canonical here; `status: Mirrored` stub in `rensei-architecture/ADR-2026-06-06-two-axis-provider-model.md`)
**Authors:** lead architect + coordinator (Opus 4.8), provider-plugin-architecture run

> Canonical synthesis. The authoritative design is `runs/2026-06-06-provider-plugin-architecture/02-two-axis-architecture.md` (the contract), `03-capability-matrix-spec.md` (the SoT descriptor), and `04-per-machine-narrowing.md` (the fail-closed daemon-side narrow-only gate). This ADR codifies their decisions; it does not re-derive them. Where this ADR and those docs disagree, the run docs win until this ADR is `Accepted`, at which point this ADR plus the amended corpus docs become authoritative.

> **Amended 2026-08-05 by `ADR-2026-08-05-versioned-execution-cell-and-session-reference.md`.** The harness × model-endpoint matrix remains the declared compatibility ceiling, not the complete run identity or live-availability proof. Admission additionally binds auth, placement, session mode, capabilities, and evidence in an immutable pre-enqueue receipt. A claim-bound host still narrows at claim under D5 and writes a linked claim receipt rather than mutating the admission receipt.

## Context

The OSS execution layer ships seven fused agent-runtime providers (`claude`, `codex`, `gemini`, `agy-cli`, `ollama`, `opencode`, `amp`). Each one **fuses three independent facts into a single opaque id**: *which agent loop drives the turn* (the harness), *which company's model answers* (the endpoint), and *over which wire protocol / serving host / auth mode* it runs (the transport). That fusion has three concrete costs:

> **Note 2026-12-02 ([`ADR-2026-12-02-antigravity-harness-over-acp.md`](ADR-2026-12-02-antigravity-harness-over-acp.md)).** `agy-cli` was retired on 2026-10-10. The returning harness is named `antigravity` and drives the program over ACP.

1. **Adding a capability is a renegotiation, not a one-line add.** "The Google plugin gains Antigravity-CLI support" today means editing a fused provider, the `applyRuntimeProviderRewrite` special-case in the platform resolver, and several hand-maintained registry maps in lock-step. It should be one new table row.
2. **Cost and transport are per-provider defaults, not config decisions.** `claude` defaults to a host-subscription CLI; `applyRuntimeProviderRewrite` imperatively rewrites `gemini + (local|host-session) → agy-cli` *after* the access gate. The provider, not the org/project/node/machine config, decides what a run costs.
3. **The north star is inexpressible.** `harness=OpenCode × model=Google-served-by-Ollama × sandbox=E2B × tracker=Linear × vcs=GitHub` cannot be built, because OpenCode is welded to a provider id rather than to the wire protocol it actually drives.

The five owner requirements driving the redesign: (#1) a third party contributes a model or a harness via a signed manifest; (#2) models are named **by company** (Anthropic / OpenAI / Google), never by harness — `gemini-cli` stays deleted and a user choosing Google-via-Antigravity sees "Google"; (#3) config selects `(harness × endpoint × host × auth × model)` per org/project/node **and per machine + per workload**; (#4) cost/transport are resolved from scheduler config, not a provider default; (#5) one hosted capability matrix covers LLM providers **and every peer family** from a single source of truth.

The v1 design (`01-current-state-and-plan.md`) assumed a single fused provider with N transports. Its *primitives* — the signed pre-load manifest, `OneShotProvider.Complete`, `SpawnComplete`, `provider-matrix.json` codegen + CI parity, and the `OnPreSpawn` P0 credential hop — are correct and carry forward verbatim. v2 re-homes them onto a two-axis model. This ADR is `shared` because the decomposition **adds a 9th plugin family** to the OSS base contract (`002`) and **re-homes config resolution + per-machine narrowing** onto the platform's model-access matrix (`rensei-architecture/ADR-2026-06-02`), with a narrow-only enforcement read-path ported into OSS Go.

## Decision

Decompose the LLM layer into **two orthogonal plugin families** plus the unchanged peer families, bind them per-run, generate the capability matrix from one SoT, resolve cost/transport from config, narrow per-machine fail-closed in OSS Go, route the one-shot lane through the harness axis, and let third parties contribute a signed manifest row. Seven sub-decisions:

### D1 — Two axes: a renamed HARNESS family and a NEW 9th MODEL-ENDPOINT family

- **HARNESS** (the renamed `AgentRuntime` family — the family-discriminant string stays `agent-runtime`, byte-identical to `002`; only the human surface is renamed) is the agent-loop driver: **Claude Code, Codex, OpenCode, Antigravity, Amp, `raw`, `stub`**. Its manifest declares agent-loop capabilities (`inject`/`resume`/`tools`/`mcp`/`subagents`/`oneShot`/`nativeJsonMode`) **and a DRIVE surface**: `Drives []WireProtocol` (which wire protocols it can speak to a model) and `DrivesHosts []ServingHost` (which serving styles it can reach). A harness is no longer "Claude"; it is "a driver that can drive these protocols via these serving styles." `Manifest()` replaces the instance-only `Capabilities()`; `Spec` carries a resolved `EndpointBinding` instead of a fused `Model` string.
- **MODEL-ENDPOINT** (NEW, named **by company**) is **Anthropic, OpenAI, Google, Local**. Its manifest declares `Speaks []WireProtocol`, a list of `HostDesc` cells (each a `(serving-host × protocol × authModes × bringsOwnAuth × needsApiKey × costModel × envKeys)` tuple — this is where Bedrock/Vertex/direct/OAuth-CLI differ for the *same* company, and where one company carries two protocols, e.g. Google's native `gemini-generate` plus `openai-chat` via the Ollama `/v1` shim), and a `Models []ModelDesc` catalog. It never runs an agent loop. Its sole verb is `Resolve(EndpointRequest) → EndpointBinding`, turning a scheduler-chosen `(model, host, auth)` — all already resolved from config — into a concrete binding (`company, model, baseURL, protocol, host, auth, costModel, bringsOwnAuth, env`). It is consumed by a harness, or called directly by the one-shot / direct-api lane.

The AuthMode vocabulary is the canonical **5-mode** set (`byok | metered | shared | host-session | local`), OSS-canonical so the scheduler and the manifest speak one vocabulary. There is no `api-key` mode: USER-supplied keys are `byok`, platform-funded keys are `metered`.

**Accepted amendment (2026-10-01):** [Explicit endpoint protocol and Responses surface](ADR-2026-10-01-explicit-endpoint-protocol-and-responses-surface.md) permits several host/protocol tuples for one serving host, with unique pairs and source-compatible optional protocol selection. Existing endpoint request/binding layouts and actual legacy `Manifest()`/`Resolve` single-host defaults are retained; full tuple rows are exposed only by the optional protocol-aware manifest. This is accepted architecture; implementation and adoption are pending.

### D2 — Binding + validity rule

A **pairing** (called a "run" before [`ADR-2026-12-01-session-vocabulary.md`](ADR-2026-12-01-session-vocabulary.md)) is the product of **one HARNESS cell × one MODEL-ENDPOINT cell + the peer families** (sandbox, issue-tracker, version-control), with **every choice resolved from config**. A `(harness × endpoint-host)` pair is **valid iff `harness.Drives ∩ {endpoint host's Protocol} ≠ ∅` AND `host ∈ harness.DrivesHosts`** — the harness natively speaks the host's wire protocol, with **no implicit translation**. **Only same-protocol cells are valid.** A cross-protocol pairing (e.g. OpenCode's `openai-chat` against an Anthropic `anthropic-messages` host) is not emitted, because such a translation has no declared owner, host, or cost; therefore `anthropic-messages` is **not** in OpenCode's `Drives`. Cross-protocol gateways are a **future first-class ModelEndpoint host kind** (a translating-gateway host that owns the shim + its own serving host + cost attribution); until one ships, no cell crosses protocols. Validity is asserted twice (defense-in-depth, mirroring today's double `enforceAccessPolicyGate`): the platform scheduler pre-filters candidates from the matrix (fail-fast UX), and the OSS runner re-asserts `assertValid` at bind time (OSS-standalone correctness).

The two-axis product above is the compatibility core of the broader
`ResolvedExecutionCell`; it is not sufficient to enqueue. The versioned
admission contract additionally proves the exact auth binding, placement,
session mode, required capabilities, live inventory, and evidence tier. It
records every config/default/fallback decision before enqueue. No matrix row may
be interpreted as live or production-eligible solely because it exists.

**Accepted amendment (2026-10-01):** an explicit binding selects the exact `(host, protocol)` declaration. Missing, unknown, duplicate or mismatched tuples refuse; no first/last-row default or protocol rewrite is allowed. The gateway owns any translation through its canonical IR. The existing admission/evidence gates still apply; compatibility is not live eligibility. See the [protocol-selection ADR](ADR-2026-10-01-explicit-endpoint-protocol-and-responses-surface.md).

### D3 — The capability matrix is the set of valid cells, generated from one SoT

`capability-matrix.json` is the **only** hand-authored capability data, generated by `go generate` in OSS donmai from per-provider Go `Manifest` literals (`harnesses.json` ← harness manifests, `endpoints.json` ← endpoint manifests, `matrix.json` ← a hand-authored valid-cell list + denylist). It carries `harnesses[]`, `modelEndpoints[]`, `harnessEndpointCells[]` (one row per **valid** cell, each carrying resolved `protocol`/`host`/`transport`/`authModes`/`costModel`/`oneShot`/`nativeJsonMode`/`structuredVia`/`legacyProviderId`/`stability`/`smoked`), and one section per peer family (`sandbox`, `issueTracker`, `vcs`, `deployment`, `agentRegistry`, `kit`). Everything downstream is generated from it: both Go registries (killing the closed platform TUI's hand-forked daemon registry — a standing fork-rot source), the platform maps (`PROVIDER_REGISTRY`, `KIND_TO_ENV_VAR`, `detect-provider-type`, `access_policy` seed wildcards), the hosted docs page (one section per family into `donmai-site` for OSS families, `rensei-docs` for platform cells), and the editor palette. A **load-bearing CI parity gate** — a single pure test runnable with `GOWORK=off` — blocks merges on: the JSON being byte-identical to a fresh `go generate`; every `legacyProviderId` existing in both Go registries and `PROVIDER_REGISTRY`; `cell.protocol ∈ (harness.Drives ∩ {host protocol})`; `cell.authModes ⊆ host.authModes` and each declared in some `access_policy` baseline; `AGENT_ENV_BLOCKLIST` de-duplicated; and per-cell `caps` narrowings only *removing* capabilities (`cell.caps ⊆ harness.caps`). Adding `(antigravity × google)` is one new row in `matrix.json` — no edit to either axis list or any platform map. A `contractAbi` skew-tolerance window keeps an OSS-side cell add from reddening an unrelated platform PR; full lock-step applies only when the ABI moves.

**Accepted amendment (2026-10-01):** the [protocol-selection ADR](ADR-2026-10-01-explicit-endpoint-protocol-and-responses-surface.md) adds typed qualified identity and a separately versioned protocol view. One source declaration derives both that view and the retained v1 harness/endpoint/matrix projection, including each original single host default; a shadow legacy roster is forbidden. Existing three-field keys and aliases keep their semantics. New variants remain experimental and `Smoked=false` until executed proof; no new permission field is added. Implementation, release and downstream adoption are pending.

The same [protocol-selection ADR](ADR-2026-10-01-explicit-endpoint-protocol-and-responses-surface.md) permits an explicitly retired original tuple to remain legacy-only: its v1 default is preserved while active qualified cells/manifests omit it. This is a source-marked historical compatibility exception, not an active capability or a general missing-protocol filter.

### D4 — Config-resolved cost/transport (plugins declare; the scheduler selects)

Plugins **declare** cells (auth modes, cost model, host, protocol); the scheduler **selects** one from the existing two-axis cascade — **no new resolver invented**. The assignment cascade (the platform model resolver: node > project > org > system-worktype > system-default, most-specific tier wins outright, `basedOn` fills unset fields) yields the harness + endpoint (company) + model + candidate authMode set. The access-matrix cascade (`resolveEffectiveAllowedModes`, narrow-only intersection of org ∩ project `access_policy` per `(company|model, authMode)` cell) narrows it. `selectAuthMode` picks one concrete mode (fail-closed). **Transport is then derived from the chosen `(harness × host)` pair, never a provider default; cost is the chosen cell's `costModel`.** `applyRuntimeProviderRewrite` is **deleted and becomes manifest data**. Output **strictness is config-resolved per workload, not a global guarantee**: subscription / `BringsOwnAuth` cells deliver **SOFT JSON** (drive-to-terminal, append the schema instruction, validate-repair-then-drop on `!SchemaOK` — the accepted KG posture of ADR-2026-06-03); keyed (`byok`/`metered`) cells deliver **STRICT native** structured output (`json_schema` / `responseSchema` / `response_format`, server-constrained). The org/project/workflow-node config chooses the cell and therefore the strictness↔cost tradeoff. Cost is **dual-stamped**: `cost_events` records the **endpoint (company+host) as the PRIMARY attribution key** (it is what bills) **and the harness as a sibling column**. Cost honesty is structural: a `BringsOwnAuth` cell skips key injection entirely, so it cannot simultaneously receive a metered key — a provider author cannot lie about cost to get cheaper routing.

### D5 — Per-machine narrowing: HYBRID, daemon-side, narrow-only, fail-closed

Because no current dispatch shape binds the target host at resolve time (pool/unrouted *and* directed dispatch both bind the host only at claim — verified against the platform session-creation and execution-capacity paths), the platform cannot bake the machine-narrowed cell before dispatch. The machine tier is therefore enforced **daemon-side**, by a pure OSS Go package `donmai/runner/access` exposing `ResolveMachineCell`, ported from the platform narrow-only core (`mergeMatrices('narrow-only')`, `resolveAccessCell`, `resolveEffectiveAllowedModes` — ~200 lines, zero DB, zero SDK). The gate runs **one step before `OnPreSpawn`** (the credential hop): `claim → RunSpec → [NARROW-ONLY GATE] → OnPreSpawn(InjectSnapshotIntoEnv)`. On deny the daemon NACKs the claim and **never reaches key injection** — a denied keyed cell can never receive a key. The enforcement is **intersection-only and FAIL-CLOSED**:

`effective(machine, workload) = platformAllowed(org ∩ project)  ∩  machineAllowed(machine, workload)`

where `platformAllowed` is the **immutable ceiling** — a *closed, already-evaluated set*, not a raw matrix, so the `mergeMatrices` inherit-all branch cannot be exploited to broaden. A machine block can only **subtract**; the worst a buggy/stale/malicious daemon block can do is shrink the set to ∅ (over-restrict, degrading availability), **never grant a cell the org/project policy did not already allow**. A `nil` machine block ⇒ `effective = platformAllowed` (safe). The new policy rides the existing `daemonMutations` → heartbeat `pendingMutations[]` → `applyPendingMutations` sync channel as two new ops (`modelAccess.set` / `modelAccess.clear`) writing a new `ModelAccessConfig` block into `daemon.yaml` (policy/routing only — **never credentials**; keys stay on the snapshot socket). Drift between the TS writer and the Go reader is pinned by a single golden test-vector file (`narrow-only-vectors.json`) loaded by **both** the TS `mergeMatrices` tests and the Go `ResolveMachineCell` tests under one CI parity gate. This is a `shared`-boundary amendment to the platform-only ADR-2026-06-02: authoring/storage/cascade stay platform-only; only the narrow-only **enforcement read-path** moves into OSS.

The fail-closed invariant is the load-bearing security property and is byte-identical across both corpora:

<!-- BOUNDARY-SYNC-START: adr-2026-06-06-narrow-only-invariant -->
<!-- This block defines the per-machine narrow-only fail-closed invariant. It is mirrored byte-for-byte in donmai-architecture (canonical) and rensei-architecture (stub). Edit both in paired commits; run scripts/check-boundary-sync.sh. -->

**Narrow-only fail-closed invariant.** For any machine `M`, workload `W`, and cell `(company, model, authMode)`:
`effective(M, W) = platformAllowed(org, project) ∩ machineAllowed(M, W)`, where `∩` is set intersection and `platformAllowed` is the immutable ceiling. A machine block can produce a result `⊆ platformAllowed` and never `⊋ platformAllowed`. The worst a buggy, stale, or malicious daemon block can do is shrink the set to ∅ (over-restrict, degrading availability); it can never grant a cell the org/project policy did not already allow. A `nil` machine block ⇒ `effective = platformAllowed`. The ceiling is passed as a closed, already-evaluated set — not a raw matrix — so the `mergeMatrices` inherit-all branch cannot be exploited to broaden. The same golden `narrow-only-vectors.json` is honored by both the TypeScript writer and the OSS Go enforcement reader under one CI parity gate.

<!-- BOUNDARY-SYNC-END: adr-2026-06-06-narrow-only-invariant -->

### D6 — One-shot lane on the harness axis

`OneShotProvider.Complete(OneShotRequest) → OneShotResult` is the non-interactive, schema-constrained completion primitive that **both arch-intel drift and KG extraction** consume. The request carries a resolved `EndpointBinding` (same binding currency). A harness gets it **free** via `SpawnComplete` (drive an interactive session to terminal, buffer complete `AssistantTextEvent`s — never per-token deltas, preserving the anti-spam rule — and `extractAndValidate` against the schema); native-JSON harnesses (`raw` over Gemini/Ollama `/v1` with `NativeJSONMode:true`) override with a direct `Complete()`. **No vendor-SDK import on the cheap path**: arch-intel stops hard-coding `anthropic-sdk-go` as an 11th direct-LLM bypass, and KG's batch handler stops branching on provider — it requests structured completion and the cell resolves the strategy (soft under subscription, strict under a keyed cell). The KG host-session-first ladder becomes an ordering over `HostDesc.AuthModes` (BringsOwnAuth cells first, NeedsAPIKey last), not a second hand-maintained array.

### D7 — Third-party contribution via a signed manifest row

A signed `015` plugin manifest contributes `harness` and/or `model-endpoint` rows plus the valid cells against existing axes; the registry computes the `(harness × endpoint)` cells from the protocol intersection — never hand-authored. **The safest path requires zero Go and never hands the vendor a key**: `entry.kind: remote` + `protocol: openai-compat` is driven by the OSS OpenAI-compat client, and for a `remote` endpoint the platform holds the key and calls *out* to the vendor's `baseUrl`. Trust bends by entry kind (`static` = platform-authored only; `npm`/`binary` = `signed-by-allowlist` + conformance-probed, `binary` sandbox-mandatory for non-allowlisted signers; `remote` = `signed-by-anyone` acceptable). A **two-tier registry** keeps the product matrix trustworthy: `verified` (platform-probed, allowlisted, in the curated matrix) vs `community` (signed, installable, flagged unverified, excluded from the curated matrix). "The Google plugin gains Antigravity-CLI" is exactly one `harness` array entry declaring `drivesProtocols:[gemini-generate-content]`; the `(Antigravity × Google)` cell appears automatically — no renegotiation, no platform code change, no lock-step release.

## Consequences

### Positive

- **The north star is expressible by construction.** `harness=OpenCode × model=Google-served-by-Ollama × E2B × Linear × GitHub` resolves: Google's `local`/Ollama `/v1` host cell is `openai-chat`; `openai-chat ∈ opencode.Drives ∧ local ∈ opencode.DrivesHosts`; the cell binds. Nothing in OpenCode references "Gemini" — it references the protocol it drives.
- **Adding a capability is one row.** `(antigravity × google)` is a single `matrix.json` entry; the parity gate validates it, the JSON gains the row, docs and editor pick it up automatically. No edit to either axis list or any platform map.
- **Cost and transport become data.** `applyRuntimeProviderRewrite` — the only imperative provider-rewrite in the resolver — is deleted. "Subscription-cheap-first" becomes the org/project matrix preferring host-subscription cells (or a workload pinning the opposite, as KG does). Cost honesty is structural, not policy.
- **Naming-by-company is satisfied.** `gemini-cli` stays deleted; `gemini` and `agy-cli` collapse to **one company (Google)** with two host cells; the user sees "Google" + a harness, never "antigravity" as a model name.
- **One hosted matrix for every family.** "Issue-trackers aren't created equally" becomes a legible per-flag column set (Linear's all-true row vs Jira/Asana/Monday sparse rows). Docs, editor palette, and runtime resolver are the *same generated cells*, so an operator can predict exactly which cell a node+policy resolves to.
- **The closed platform TUI's forked daemon registry becomes generated**, removing a standing rot source.
- **Per-machine flips need no redeploy.** The Mac Studio runs host-session SDLC and flips, for the KG workload only, to byok → Haiku on Vertex — pushed as one synced config mutation, applied on the next heartbeat.

### Negative

- **A thin 9th family.** `ModelEndpoint`'s only verb is `Resolve`, and it is not user-facing — it does not fit `002`'s "families have user-facing verbs" assumption (provision/acquire/clone). We accept the thinness in exchange for uniform hosted-matrix treatment and a clean third-party surface.
- **A codegen tax.** `capability-matrix.json` and the registries become generated artifacts behind a load-bearing CI parity gate that spans three repos (donmai generates, the platform TUI consumes, platform consumes). An OSS cell-add reds the platform parity test until platform regenerates (mitigated by the `contractAbi` skew window).
- **An OSS mirror of narrow-only.** The platform's narrow-only logic now has a second honorer (the Go port). Two implementations of one security-critical rule is inherent logic-drift risk, paid down by the single golden `narrow-only-vectors.json` honored by both sides under one CI gate.

### Risks

- **Narrow-only drift granting a forbidden cell.** Mitigated structurally: intersection-only, the ceiling is a closed set (never a raw matrix), three independent delete-only guards in the TS original are replicated in the Go port, and the golden-vector parity gate fails CI on both sides on any divergence. Worst case is over-restriction (availability), never a confidentiality/cost escalation.
- **Cross-protocol over-advertising.** A future contributor declaring a cross-protocol cell without a translating-gateway host would advertise an impossible pairing; the parity gate (`cell.protocol ∈ intersection`) rejects it at publish.
- **`legacyProviderId` lifetime.** The OSS `ProviderName` string is a wire value in `QueuedWork`; aliases must survive until every `cost_events.provider_id`, default-SDLC reference, and `PROVIDER_REGISTRY` id migrates. Hard-delete is deferred to Phase 7 *after* the default-SDLC migration (the one deletion constraint).
- **The OSS daemon leaves `OnPreSpawn` nil today** (`worker_spawner.go`); per-machine keyed flips are not actuatable until the P0 credential hop lands. Everything in D5 rides on Phase 0.

## Alternatives considered

- **v1 fused-provider (one provider, N transports).** Rejected: it is the status quo whose three costs (renegotiation-per-capability, cost-as-default, inexpressible north star) prompted this ADR. It cannot express `OpenCode × Google-served-by-Ollama` because OpenCode is welded to a provider id, not to the `openai-chat` protocol it drives. Its primitives are kept; its fusion is not.
- **Company-plugin-owns-harness (Option A — bake the harness onto the company plugin).** Rejected: it re-fuses the two axes the moment a company ships more than one harness. Google would have to bundle both Antigravity and the `raw` direct loop into one plugin, and "Google gains Antigravity-CLI" would again be a plugin renegotiation rather than a one-cell add. It also makes `OpenCode × Google` impossible, since OpenCode is owned by no company.
- **Rename-only (Option C — keep one fused family, just rename `AgentRuntime` → `Harness`).** Rejected: a rename does not separate *which loop drives* from *which company answers*. Cost/transport stay per-provider defaults, `applyRuntimeProviderRewrite` survives, and the north star is still inexpressible. The decomposition — not the label — is what makes "OpenCode drives Ollama-served-Google" expressible without any provider knowing about another.

Each alternative fails the same test: the `OpenCode × Google × Ollama` north star is expressible only when the harness binds to a *protocol* and the company is a *separate, host-bearing axis*.

## Affected documents

Amendment timing is coupled to the phase ledger, not landed all at once. **`002` and `015` are amended NOW, at this `Accepted` flip** (see the two amended-now rows below). The remaining amendments — `ADR-2026-06-02-model-access-matrix` (§6 narrow-only OSS mirror + the endpoint dimension on the cell axis + the machine + per-workload narrowing tier), `ADR-2026-05-12`, `ADR-2026-05-17`, and `ADR-2026-06-03` — land **WITH their phases** (P3 / P5 per the phase ledger in `02-two-axis-architecture.md` §7.3), so the corpus edit ships in lock-step with the code it describes. The `002` family-enum edit is a **clean OSS-only edit**: `002` has no `BOUNDARY-SYNC` synchronized region and `rensei-architecture` carries no `002` mirror, so the `ProviderFamily` enum add ships without a paired PR and without `scripts/check-boundary-sync.sh`. The single genuine synchronized region introduced by this ADR is the **narrow-only fail-closed invariant** (D5, marked `BOUNDARY-SYNC-START/END` above) — that block *is* mirrored byte-for-byte into the `rensei-architecture` stub and lands via paired commits (OSS-side first) with `scripts/check-boundary-sync.sh` run before merge.

| Doc | Corpus | Action | What changes |
|---|---|---|---|
| **`002-provider-base-contract.md`** | donmai-architecture | **amend NOW** | Add the **9th family `model-endpoint`** to the `ProviderFamily` enum (§"The base interface", line ~51); make the v2 `Manifest()` / `Family()` verbs true for the renamed HARNESS family (§"v2 enrichments"); note the renamed HARNESS surface + its DRIVE surface / pre-load `Manifest()`; document Go-manifest hosting for the two new axes. **Clean OSS-only edit:** `002` has no `BOUNDARY-SYNC` region and there is no `002` mirror in `rensei-architecture`, so the `ProviderFamily` enum add ships with **no paired PR and no boundary-sync check**. |
| **`015-plugin-spec.md`** | donmai-architecture | **amend NOW** | Host **both** Go provider manifests (`harness` + `model-endpoint`) in the `providers` family-registration map (§"Provider Family registrations"); add the third-party LLM-provider onboarding note; confirm `ProviderEntry kind: static|npm|binary|remote` + signed-manifest + hosted-registry + two-tier (`verified`|`community`) listing for the new families. Clean OSS-only edit. |
| **`ADR-2026-06-02-model-access-matrix.md`** | rensei-architecture (platform-only → **shared**) | **amend WITH P3/P5** | Flip `boundary:` to `shared`; add §6 "Narrow-only enforcement (OSS mirror)" defining the `ResolveMachineCell` function contract + the golden `narrow-only-vectors.json` parity rule (D5); the cell axis gains the **endpoint** dimension `(company|model × auth-mode × host)`; config decides which `(harness × endpoint)` cell (Req #4); machine + per-workload narrowing tier appended to the cascade (Req #3). The cross-cutting narrow-only content becomes **canonical here (donmai-architecture)** with a `Mirrored` stub referenced from the platform ADR. |
| **`ADR-2026-05-12-model-profile-inheritance.md`** | rensei-architecture | **amend WITH P3/P5** | The resolver resolves a **harness cell *and* an endpoint cell** (the profile's single `provider` field becomes a `{harness, company}` pair on `ResolvedProfile`); a workflow-node override applies to both; `ResolvedProfile` gains `transport`/`host`/`costModel`, all resolved from `(company × authMode)` on the manifest. |
| **`ADR-2026-05-17-credential-provider-family.md`** | rensei-architecture (platform-only → **shared**) | **amend WITH P3/P5** | Snapshot env is keyed **by endpoint** (company+host+auth), driven by `HostDesc.EnvKeys`; `BringsOwnAuth` cells skip injection; finishes the OSS `OnPreSpawn → snapshot` hop (Phase 0). |
| **`ADR-2026-06-03-kg-extraction-batch-lane-runner-fleet.md`** | rensei-architecture | **amend WITH P3/P5** | The KG handler becomes a `OneShotProvider.Complete` caller; the host-session-first ladder (D3) becomes an ordering over endpoint `HostDesc.AuthModes` rather than a standalone `KG_PREFERENCE_ORDER` array; "double Zod parse → injection bounded to a junk node" maps onto `SchemaOK=false ⇒ re-prompt-repair-then-drop`. |
| **`ADR-2026-05-10-native-rich-providers.md`** | both | **honored, not amended** | `Complete` is an *internal* lane; no generic `agent.run`; the user still sees "Google" / "Claude Code". |

## Affected work items

The phase plan (Phase 0 → Phase 7), repos, gates, and per-phase ADR actions live in `runs/2026-06-06-provider-plugin-architecture/02-two-axis-architecture.md` §7 and the live tracker `runs/2026-06-06-provider-plugin-architecture/05-EXECUTION-STATUS.md`. Tracker issue IDs are assigned per-phase as work opens; this ADR is the architectural anchor each phase references.

## Implementation notes

- **Migration reference:** the conservative, minor-bump phase plan is `02-two-axis-architecture.md` §7.1 (phase table), §7.2 (release choreography — OSS-first where the wire moves; Phase 1 is the only registry-codegen-flip coordinated tag; Phase 6 donmai+platform lock-step), and §7.3 (the per-phase ADR ledger). Live status: `05-EXECUTION-STATUS.md`.
- **Phase 0 is the hard prerequisite** and ships standalone: wire the OSS donmai daemon `OnPreSpawn → snapshot` (the hook is already live closed-side in the closed platform TUI's credential-snapshot injection; only the OSS daemon leaves it nil). Nothing in D5/D6 actuates until P0 lands.
- **The narrow-only port** (D5) lives at `donmai/runner/access.ResolveMachineCell`, is read-only enforcement, and is gated to byte-agree with the platform writer via the committed `narrow-only-vectors.json`. Full contract: `04-per-machine-narrowing.md` §3–§4.
- **Detailed Go contract** (the two interfaces, `EndpointBinding`, `SpawnComplete`, the 7-provider → cell mapping, the protocol matrix): `02-two-axis-architecture.md` §2–§3. **SoT descriptor schema + codegen/doc-gen/CI-parity flow:** `03-capability-matrix-spec.md`.

---

## Addendum 2026-08-08 — the shipped consumer-side parity gate is a closed loop, not the gate specified here

Recorded by
[`ADR-2026-08-08-harness-authority-admission-plane-parked.md`](ADR-2026-08-08-harness-authority-admission-plane-parked.md)
D7, which names the vendored capability matrix as the production lane for
capability resolution and therefore cannot leave this divergence unstated.

D1 above specifies the anti-drift discipline as **a load-bearing CI parity gate
that blocks merges on "the JSON being byte-identical to a fresh `go
generate`"**. That is a *freshness* assertion: it compares the consumed copy
against the generating source.

The gate as actually shipped on the consumer side does something different. It
hashes each vendored fixture (`matrix.json`, `harnesses.json`,
`endpoints.json`) against a release manifest **committed beside those fixtures
in the same repository**. Both sides of the comparison are vendored together and
move together, so the assertion can only detect an edit to one of two
co-committed files. It cannot detect that the pin itself is stale, and it has
not: the vendored copies are pinned two minor versions behind the current tag of
this repo, both `matrix.json` and `harnesses.json` differ byte-for-byte from a
fresh `go generate` here, and the gate has stayed green throughout.

Two things follow, and neither is a change to the decision in D1:

1. **D1 is right; the code needs to align.** The consumer-side gate's
   comparison target must become the generated artifact, per the corpus rule
   that where corpus and code disagree, the code aligns or an ADR amends the
   corpus. This addendum is not that amendment — it records a defect and leaves
   D1 standing.
2. **The failure shape is worth naming**, because this corpus found the
   identical shape on the other side of the same question in the same week:
   *evidence that certifies itself*. A freshness claim whose only witness is
   committed next to the thing it witnesses is not a freshness claim. A parity
   gate must compare across the boundary it is guarding, or it is measuring one
   file against its own shadow.

The `contractAbi` skew-tolerance window described in D1 remains correct and is
unaffected — it governs how much divergence is *tolerated* once detected, which
presumes detection works.

---

## Addendum 2026-08-08 — the generated matrix gains an adapter version and a computed rung; D7's contribution path resolves into two tiers

Recorded by
[`ADR-2026-08-08-harness-as-versioned-deliverable.md`](ADR-2026-08-08-harness-as-versioned-deliverable.md),
which decides the harness axis's versioning, tiering, and conformance model on
top of the model D1/D3/D7 established. Neither decision below changes a verdict
in this ADR; both add a field or resolve an ambiguity it left open.

**1. `contractAbi` is the family ABI and stops being the harness's version.**
D1's manifest carries one `contractAbi` per harness and, as shipped, all ten
harness manifests declare the same value — so the string identifies the *family
contract*, which is correct, while the wire field derived from it is named
"version", which is not. That ADR's D1 separates four namespaces and gives each
one producer: the family ABI (this field, unchanged), a new per-harness
**adapter version**, the existing `binaryPins` triple, and a computed
conformance rung. The generated matrix gains the adapter version as a per-harness
field, and the execution cell's harness reference carries **that**, not this one.
The skew-tolerance window above continues to govern the family ABI, whose move is
lock-step by definition; an adapter version moves alone, which is the whole point
of separating them.

**2. `stability` and `smoked` become computed, not authored.** D3 makes the
generated matrix the single source of truth for capability data, and the
per-cell tier fields are part of it — but they are hand-authored Go literals in
the valid-cell list, so nothing ties `smoked: true` to a lane that passed. That
ADR's D4 replaces them with a four-rung ladder (`untested` →
`contract-conformant` → `smoke-validated` → `adaptation-verified`) that the
generator refuses to emit unless it derived the rung from a gate outcome. This
is the same rule as the addendum above, applied to a different field: a claim's
witness must sit on the other side of the boundary it is claiming across.

**3. D7's "signed manifest row" resolves into two tiers.** D7 says a third party
contributes a harness by shipping a signed manifest, with the safest path
requiring zero Go. That remains the destination, and the tier model says which
contributions can actually take it: a **declared harness** (manifest, no code,
bound to a shared in-tree driver, capabilities a strict subset of that driver's)
genuinely is a manifest row; a **native adapter** — one needing hooks, tool
registration, a native permission grammar, PTY, or delivery into a live session
— is not, and calling it one is how "adding a harness is a manifest row" became
a claim the harness-addition checklist had to walk back. The trust model, entry
kinds and two-tier `verified`/`community` listing in D7 are reused unchanged and
are the mechanism the enterprise-private case rides.

**4. Two applications of one existing rule, not new machinery.** The subset
assertion that keeps a declared harness honest (`manifest.caps ⊆ driver.caps`)
is D1's per-cell narrowing rule (`cell.caps ⊆ harness.caps`) applied one level
down, and both are the narrow-only, fail-closed shape of D5's per-machine
invariant. Nothing in the tier model needs a fourth mechanism, and anything that
appears to should be read as a design error first.

## Addendum 2026-08-13 — a manifest may not hand-declare a capability bit

[`ADR-2026-08-13-capability-realization-registry-and-viability-of-absence.md`](ADR-2026-08-13-capability-realization-registry-and-viability-of-absence.md) D6 closes the last hand-authored input to the generated matrix
D3 specifies. A harness manifest may declare the **channels** it can deliver; it
may **not** hand-author a per-harness **capability** bit. That bit is computed —
a realization registered for the capability at this adapter version, and its
fixture passing — so there is no literal for an author to set ahead of the
evidence, which is the durable form of the fix D3 reached for.

Capability bits and channel bits are **separate axes and neither derives from the
other**. A capability may be realized on a harness whose MCP channel bit is
false; that is not an anomaly but the normal case for any harness with a
host-side extension API, where the realization registers tools natively and no
MCP hop exists. Reading either axis off the other is the channel-claim error
`ADR-2026-08-06` D3 forbids in terms.

Enforcement is the matrix generator's parity gate, written on its **input**: the
gate must refuse a manifest that hand-declares a capability bit, and refuse a
capability bit whose realization has no passing fixture. Registering, changing,
or removing a realization is an **adapter-version** move; the family ABI and the
binary pin do not move.

## Addendum 2026-11-21 — the subscription axis is orthogonal to the model-endpoint axis

`ADR-2026-11-19-host-observation-contract.md` (Accepted 2026-11-21) adds a subscription provider: the company or gateway that issues and bills a login. It is not a third matrix axis. A subscription provider may serve many model providers (the MODEL-ENDPOINT companies of D1), and a login's harness compatibility is a ceiling checked with D2's validity rule. The catalog is generated with the capability matrix (D3) as a `subscriptionProviders` section, and a deployment may narrow it but never widen it.
