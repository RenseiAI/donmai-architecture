# 014 — TUI Operator Surfaces

**Status:** Reference (initial draft)
**Last updated:** 2026-08-03
**Boundary:** shared (OSS-canonical; platform extensions live at `rensei-architecture/014-tui-operator-surfaces-platform-extensions.md`)
**Related:** `001-layered-execution-model.md`, `002-provider-base-contract.md`, `004-sandbox-capability-matrix.md`, `011-local-daemon-fleet.md`, `013-orchestrator-and-governor.md`, `ADR-2026-05-06-tui-noun-consolidation.md` (superseded in part), `ADR-2026-08-03-cli-noun-tree-fleet-retirement.md`.


> **Terminology note 2026-12-02** (per [`ADR-2026-12-01-session-vocabulary.md`](ADR-2026-12-01-session-vocabulary.md)): where this document uses "run" as a noun for an execution, read **session**. The prose sweep is a listed follow-up edit.
## Noun model

`ADR-2026-08-03-cli-noun-tree-fleet-retirement.md` retired `fleet` as a top-level noun, superseding in part the three-noun table `ADR-2026-05-06-tui-noun-consolidation.md` established here. The TUI's top-level nouns now map to two concept layers:

| Top-level | Concept layer | Owns | Implemented in |
|---|---|---|---|
| `host` | This machine | Daemon lifecycle (install / status / doctor / drain / update), capacity envelope, local workarea cache, installed providers and kits, project admission, the local live-session dashboard | OSS; composed downstream unchanged |
| `capacity` | The org's execution capacity | Execution providers, pools, live instances (persistent hosts and on-demand sandboxes), project→pool routing, cost rollups | Downstream only; name reserved (not implemented) in OSS |

`fleet` is retired as a top-level noun. Downstream, its leaves move under `capacity` (e.g. `fleet route set` becomes `capacity route set`). In OSS, `fleet` keeps its pre-existing single-machine meaning (the worker processes supervised on this host) but is now deprecated in favor of `host`/`daemon` and scheduled for removal, per that ADR's D3/D5. The previous top-levels (`worker`, `machine`, `execution`, `workarea`, top-level `provider`, `route`, `routing`) ship as **hidden deprecated aliases** that print a one-line deprecation notice and forward to the new command; per D5.4, every alias now declares its removal version at creation rather than an unbound "one release."

This means TUI primitives in this doc render under their owning top-level: `WorkerRow` and `WorkareaPoolPanel` are surfaced inside `host`; `FleetGrid` and `MachinePivot` are re-homed from `fleet` to `capacity` (a multi-machine/multi-instance breakdown is an org-capacity concern, not a per-host one); capacity-shaped panels (provider lists, pool config) live under `capacity`. The widgets are unchanged — only the command-tree under which they render moved.

As verified against the code on 2026-08-03, only the downstream/platform binary assembles a `host` parent command today, and it does so by hand in its own `main` — not via a shared factory. The OSS `donmai` binary still exposes daemon lifecycle under `daemon *`, with no exported `host` command. `ADR-2026-08-03-cli-noun-tree-fleet-retirement.md` D2 commits `afcli` to exporting a real `host` parent (with `daemon` demoted to a hidden deprecated alias) so both binaries genuinely share the noun-tree factory via `afcli.RegisterCommands`; until that OSS release ships, "both binaries speak the noun model via `afcli.RegisterCommands`" is the target, not the current state. See `011-local-daemon-fleet.md`'s command-surface note for the OSS-side detail.

## Why this exists

Surfaced during the `tui-components` exploration: the architecture corpus is contract-shaped, but every capability flag, plugin manifest, and workflow event ultimately needs to render to an operator. Without a corpus-level "operator surface" contract, three different TUI consumers (`donmai`, the closed-source TUI client, future SaaS dashboard) reinvent the same display primitives independently, each with subtly different vocabulary. We've already seen drift — `tui-components/theme/worktype.go` hardcodes a closed switch of work types while the architecture treats work types as an extensible registry.

This doc is the contract between the architecture corpus and the TUI consumers. It defines the canonical display vocabulary for architectural concepts: capability flags as chips, scope as pills, attestation as fingerprint chips, audit chains as composed rows.

The dual-surface discipline (every SaaS panel ships a TUI counterpart) is a platform commitment; see the platform-extensions doc for that obligation and its enforcement rules.

## Capability flag → typed chip is the killer pattern

Throughout the corpus, capability flags are typed enums (`'wall-clock' | 'active-cpu' | 'invocation' | 'fixed'`). The TUI corollary is **one chip primitive that renders any typed flag with consistent visual grammar**:

```
┌───────────────────────────────┐
│ ◷ active-cpu                  │   ← chip
│   Billed for active CPU only  │   ← humanLabel from 002
└───────────────────────────────┘
```

The chip widget consumes a `(value, label)` pair. The label comes from the capability's `humanLabel` registry in `002`. This means rendering a SandboxProvider's billing model in `donmai`'s local fleet view, in the closed-source TUI client's multi-machine dashboard, and in the SaaS dashboard's routing intelligence panel **always uses the same chip + same label** — drift is impossible because the source of truth is the architecture corpus, not the TUI code.

The chip widget is generic over the flag's enum type. A toolchain chip (`java=17`) is the same shape as a transport-model chip (`dial-in`). Same generic primitive, different inputs.

## Required primitives

The `tui-components` library v0.2.0 ships these primitives. Each is generic over the architecture concept it renders.

### Provider Base Contract (`002`)

| Primitive | Renders | Used in |
|---|---|---|
| `CapabilityChip` | Typed flag + human label | Every provider view, every capability matrix |
| `ScopePill` | `project | org | tenant | global` indicator | Provider lists, plugin installs, workflow scope |
| `AttestationChip` | Signed/unsigned/verified state with key fingerprint truncation | Plugin install confirmation, audit chain entries, VCS provenance |
| `ProviderHealthDot` | Ready / degraded / unhealthy | Provider lists, machine status |

### Plugin (`015`)

| Primitive | Renders |
|---|---|
| `PluginCard` | Plugin metadata + capability summary + install state |
| `VerbBadge` | `<plugin>.<verb>` chip with side-effect class indicator |
| `PluginCapabilitySummary` | Compact list of declared providers + verb count |

### Sandbox + Workarea (`003`, `004`)

| Primitive | Renders |
|---|---|
| `SandboxCapacityGauge` | Concurrent / max with utilization bar; degenerates to "unlimited" for `maxConcurrent: null` |
| `RegionList` | Compact region chip list with truncation overflow |
| `TransportModelIndicator` | dial-in / dial-out / either with tooltip |
| `WorkareaPoolPanel` | Warm / cold / in-use slots per (repo, toolchain) key |
| `ToolchainChip` | `java=17`, `node=20.x` — kit demand or workarea state |

### Worker + Fleet + AgentRuntime (`013`)

| Primitive | Renders |
|---|---|
| `WorkerRow` | Single worker with status, region, load, billing model |
| `FleetGrid` | Grid of WorkerRows grouped by machine / daemon |
| `MachinePivot` | Multi-machine breakdown (relevant when SaaS aggregates daemons) |
| `AgentRuntimeIndicator` | Which runtime (claude/codex/etc.) drove a session |
| `SubAgentNode` | Compact sub-agent rendering for the operator-surface views |

### Kit (`005`)

| Primitive | Renders |
|---|---|
| `KitDetectResult` | List of kits matched, ordering, conflicts |
| `KitContributionDiff` | What this kit added to the session (commands, MCP, prompt fragments) |

### VCS (`008`)

| Primitive | Renders |
|---|---|
| `MergeStrategyBadge` | three-way / patch-theory / crdt / last-write-wins / cell-merge |
| `ConflictGranularityChip` | line / token / object / cell / none |
| `MergeResultRow` | clean / auto-resolved (with N resolutions) / conflict |

### Layer 6 (Policy, Security, Observability)

| Primitive | Renders |
|---|---|
| `AuditEntry` | Signed event row with attestation + timestamp |
| `AuditChain` | Composed AuditEntry list with chain integrity indicator |
| `PolicyDecisionBanner` | allowed / blocked / needs-approval with override actor + reason |
| `CostPanel` | Per-session / per-issue / per-tenant breakdown with trend; tap `idleCostModel` and `billingModel` per `006` Seam 4 |

### Format helpers

| Helper | Renders |
|---|---|
| `format.CapacityRatio` | "5 / 8" or "5 / ∞" |
| `format.AttestationFingerprint` | "ed25519:abc1234…d4f2" |
| `format.RegionList` | "iad1, +3 more" with hover |
| `format.ToolchainSpec` | Multi-toolchain rendering ("java=17, node=20") |
| `format.HumanLabel<T>` | Generic typed-flag → human-readable string lookup |

## Theme swappability

The legacy `tui-components/theme/palette.go` has hardcoded `var BgPrimary color.Color = …` style declarations. To support theme variants (default, dark, high-contrast) and downstream extensions (multi-tenant brand themes on the platform side), this must move to a swappable `Theme` struct.

```go
type Theme struct {
    BgPrimary    color.Color
    BgSurface    color.Color
    Accent       color.Color
    StatusReady  color.Color
    StatusActive color.Color
    StatusError  color.Color
    Header       Style
    TableHeader  Style
    // ... etc
}

func DefaultTheme() Theme { /* current palette */ }
func DarkTheme() Theme    { /* explicit dark variant */ }
func HighContrastTheme() Theme

// Widgets accept a Theme via option:
spinner := widget.NewSpinner(widget.WithTheme(t))
```

This is a v0.2.0 breaking change for `tui-components` (every widget today reads `theme.Accent` directly). Worth landing in one coordinated push rather than gradually. OSS users get default + dark + high-contrast; platform tenants extend with brand themes (see platform-extensions doc).

## Accessibility

Status already pairs color with Unicode symbol (`tui-components/theme/status.go` has `(label, color, symbol, animate)` tuples). The architecture commitment:

1. **Honor `NO_COLOR` env var** — when set, force symbol-first rendering through `StatusStyle.Symbol` with no color.
2. **Explicit a11y mode** — `DONMAI_A11Y=true` env var or `--a11y` flag forces high-contrast theme + symbol-first rendering + verbose-label-only-no-icon variants.
3. **Document non-color signaling** — every status/stage-role/activity primitive's documentation states the non-color disambiguator (Unicode symbol).
4. **Screen-reader-friendly labels** — every primitive declares an `accessibleLabel: string` field that screen readers can consume.

For regulated environments (banking, defense), a11y mode may be a tenant-policy default. The architecture admits this; the policy layer enforces it.

## Open registries (status, stage role, activity)

The legacy `tui-components/theme/` hardcodes closed switch statements for status, work type, and activity. The architecture introduces new lifecycle states (workarea acquire/release, sandbox warming, kit-applying); switches don't extend.

The fix: **register-style API**. Plugins and architecture docs add new states by registering them with the theme:

```go
// Plugin registration
themeRegistry.RegisterStatus(StatusEntry{
    Kind:    "workarea-warming",
    Label:   "Warming pool",
    Symbol:  "↻",
    Color:   theme.StatusInfo,
    Animate: true,
})
```

Generic states ship in `tui-components` core; domain-specific states ship via plugins/kits. The `theme.GetStatusStyle(kind)` lookup queries the registry; unknown states get a fallback rendering with a "?" symbol and a registration-warning emit.

**Session status values** (`ADR-2026-12-01-session-status-set-and-opaque-session-ids.md` D2, Accepted 2026-12-02). A control plane reports one session status from eight: `queued`, `starting`, `running`, `waiting`, `stalled`, and the terminal `completed`, `failed` and `stopped`, each with an optional typed `statusReason` from a closed set per status (required on `failed` and `stopped`). A surface renders the status and shows the reason as detail. An unknown status is non-terminal and gets the fallback rendering above; an unknown reason is shown as given. Neither ever fails decoding.

Same shape for activity types. Closes the drift described in the `tui-components` exploration ("`theme/worktype.go` hardcodes work types in the OSS shared lib, but the architecture treats work-type as orchestrator-internal").

**Work types give way to stage roles and stage names** (`ADR-2026-11-02-stages-roles-and-stage-cards.md`, Accepted 2026-11-03). Work type is retired, so there is no work-type registry to open. Two things replace it:

- **Stage roles** are a closed set of seven (`hold`, `intake`, `inflight`, `review`, `rework`, `done`, `closed`) shipped in `tui-components` core, each with its style and non-color symbol. Roles are structure the machine branches on, so they are not registrable; an unknown role is a structural error, not a fallback rendering (`016` corollary 4 rejects unknown structure, not unknown names).
- **Stage names** are opaque labels a deployment defines at any scope. They are never registered: a surface renders a stage name with the style of its role.

A surface that shows a stage's effective configuration (cards and default, model selection, skills, outcome targets) shows the scope each value came from, because the effective table is computed across scopes and a value without its source is hidden logic (`ADR-2026-11-02` D11.4).

### Harness output renders the present block

Per [`ADR-2026-11-20-harness-interaction-contract.md`](ADR-2026-11-20-harness-interaction-contract.md) D5, as amended by [`ADR-2026-12-01-presentation-computed-once.md`](ADR-2026-12-01-presentation-computed-once.md) (Accepted 2026-12-02), every surface that renders harness output follows the same rules: the TUI host watch, session views, inboxes and any web client. A surface renders the `present` block each item carries (title, one-line summary, icon token, tone, emphasis, collapse default, group key, fold role, formatted meta, spoken form) and the groups, turn folds and rows the view serves. It never derives a label, pairs a call, folds a group or classifies a tool itself, and it carries no tool table. Numbers use the record's one formatting rule (`850 ms`, `1.2 s`, `+A −D`); a surface may change only digit grouping and separators for locale. A surface decodes tolerantly: an unknown kind, enum value or field never fails a page. A session has one page with four lenses, Conversation, Terminal, Inspect and Recording, all projected from one durable event stream.

1. A call and its result are one row, paired by item id only, never by name or adjacency.
2. Progress never creates a row. It advances the item's activity indicator, one spinner frame per fresh tick. The indicator freezes when ticks stop, never animates on replay, and names the running tool. Plain output stays stable across ticks.
3. Two or more adjacent tool rows fold into one expandable group with a plain-language summary, for example `4 tool events · Bash ×3, Read`. A failure, an interactive request or a notice breaks the run and stands alone.
4. Reasoning renders de-emphasised and distinct from the final message.
5. Raw JSON appears only on explicit expand.
6. Diffs render with `+`/`−` tint and `+A −D` counts.

### Every surface attaches through the session view contract

Per [`ADR-2026-11-23-session-view-attach.md`](ADR-2026-11-23-session-view-attach.md) A7 (Accepted 2026-11-23; nothing built), every operator surface, the TUI host watch included, attaches to a session through one contract: a bounded session view with a position, then the durable events after it. A surface never replays a session from its first event, and it renders the view with the presentation rules above. The window is not the whole session: a surface offers "load earlier", which reads the history page before its oldest item (A6). After a `resync` it keeps the items it already has and shows a visible gap between them and the new window, filled from history on demand (A5, A6.4).

### A moved session renders as one chain

Per [`ADR-2026-11-23-session-moves-and-succession.md`](ADR-2026-11-23-session-moves-and-succession.md) D9.4 (Accepted 2026-11-23; nothing built), operator surfaces present a chain of moved sessions as one timeline and follow the live successor without operator action. A verb addressed to a moved session answers with a typed redirect naming the successor. The move briefing is a visible item in the successor's record, naming the predecessor, its harness, and how much was carried (D4).

### Host conditions are registry entries, not log lines

Per `ADR-2026-08-07-onboarding-is-the-only-user-action.md` D7, anything that makes a host unable to serve — a failed scope registration, an unresolvable allowlist entry, a dead credential socket, an abandoned attach leg — registers as a condition and rides the host-status signal outward, so it renders in every client rather than being observable only in a local log file. The registry is what makes that affordable: a new condition is one `RegisterStatus` call, not a switch-statement edit in three surfaces.

Conditions clear when they clear. An entry that latches on first occurrence and never resets records the worst moment a host or session ever had, which is not a health signal — it is noise that teaches operators to ignore the surface. Every registered condition therefore declares how it is cleared (superseded by a later beat, resolved by its own post-condition, or expired), and renderers show current state rather than high-water marks.

## OSS vs SaaS responsibilities

| Concern | OSS | SaaS |
|---|---|---|
| `tui-components` library (Go, Charm v2) | ✅ owns | consumes |
| Capability primitives + chip widget | ✅ ships | consumes |
| Theme system + swap mechanism | ✅ ships | extends with tenant brand themes |
| Default + dark + high-contrast themes | ✅ ships | inherits |
| `donmai` (OSS binary surface) | ✅ ships | consumed via `afcli.RegisterCommands` |
| Architecture-concept registries (status, activity) and stage-role styles | ✅ ships generic | extends domain-specific |
| Host-condition registry entries (unable-to-serve conditions) | ✅ ships generic | extends + aggregates cross-machine |

The OSS layer ships a complete TUI for the local-daemon flow (per `011`). The platform extensions doc carries the SaaS-distinct surfaces — multi-tenant brand theme administration, the Live capacity contract, the dual-surface discipline obligation, the routing-intelligence/audit-chain TUI counterparts.

**Readiness is derived from live state.** Per `ADR-2026-08-07-onboarding-is-the-only-user-action.md` D6, no surface on either side of this table may render "ready" from a persisted journal of completed setup steps. A daemon answering its own local control API while holding no registration is not ready, and a setup step skipped because its post-condition already held is complete rather than pending. Every surface reads the same live predicates — identity record present, credential authenticating, host present in the orchestrator's admission set — so two surfaces can never disagree about whether a machine is working.

## Open questions

1. **React ↔ TUI primitive parity.** Should the SaaS dashboard's React components share a name and shape with `tui-components`' Go widgets (e.g., `<CapabilityChip />` and `widget.NewCapabilityChip()`)? Default: yes — coupled API surfaces with separate implementations. Two-way prop-shape parity catches drift at code review.
2. **Theme manifest format.** Tenants will want to author themes in YAML/JSON (not Go code). Schema and registration mechanism live in a future ADR.
3. **Animation discipline.** Bubble Tea v2 has rich animation support. Some indicators benefit from animation (warming, in-flight); some shouldn't (terminal status). Worth a per-primitive declared "animate?" attribute.
4. **Capability chip color discipline.** A `'wall-clock'` billing chip and a `'metered'` idle-cost-model chip may need distinct colors to disambiguate at a glance. Theme registry encodes this.

These ship as defaults-and-document in v0.2.0; ADRs lock as we get user feedback.
