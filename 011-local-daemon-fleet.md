# 011 — Local Daemon Fleet (Operations & UX)

**Status:** Reference (initial draft)
**Last updated:** 2026-07-22
**Boundary:** shared (OSS-canonical; platform extensions live at `rensei-architecture/011-local-daemon-fleet-platform-extensions.md`)
**Related:** `004-sandbox-capability-matrix.md` (architectural shape lives there), `ADR-2026-05-06-tui-noun-consolidation.md` (superseded in part), `ADR-2026-05-07-daemon-http-control-api.md`, `ADR-2026-06-03-injectable-state-dir.md` (on-disk daemon state dir + log dir are now embedder-injected; OSS default `donmai`), `ADR-2026-07-18-bounded-terminal-workarea-leases.md`, `ADR-2026-08-03-cli-noun-tree-fleet-retirement.md`, `ADR-2026-08-22-session-owned-multi-repository-workarea.md`, `ADR-2026-10-03-executor-os-confinement.md`.

> **Command surface note (2026-08-03):** `ADR-2026-05-06-tui-noun-consolidation.md` called for the daemon CLI lifecycle commands (install, status, doctor, drain, update) to be invoked as `<binary> host *` on both binaries via a shared `afcli.RegisterCommands` tree. That never shipped in the OSS binary: as verified against the code on 2026-08-03, `donmai` still exposes these under `daemon *` (`donmai daemon install`, `donmai daemon status`, …), with no exported `host` command. The example fences below use this shipped OSS form. `ADR-2026-08-03-cli-noun-tree-fleet-retirement.md` D2 commits `afcli` to exporting a real `host` parent with `daemon` demoted to a hidden deprecated alias — once that OSS release ships, `donmai host install` etc. become correct and `daemon *` becomes the alias. Until then, treat `host *` forms as the target, not the current command. (The platform binary already exposes its own hand-assembled `host` tree today; see that ADR's Finding 3.)


> **Terminology note 2026-12-02** (per [`ADR-2026-12-01-session-vocabulary.md`](ADR-2026-12-01-session-vocabulary.md)): where this document uses "run" as a noun for an execution, read **session**. The prose sweep is a listed follow-up edit.
## Why this exists

The architectural shape of the local daemon is in `004` — `SandboxProvider` running in persistent mode, registered once, serving multiple projects. This doc is the operations and UX manual for the **single-machine OSS deployment**: how a user installs it, configures it, recovers from problems. Multi-machine fleets (SaaS aggregation across machines) are a platform extension; see the platform-extensions doc.

The motivating user pain (called out during architectural review):

> I have 8 different VSCode workspaces currently open, and routinely have more than 20 open, each with their own auto-start of a worker fleet. This means I'm constantly switching windows and tabs just to update my fleet when a release ships.

The architectural answer is the daemon model from `004`. This doc makes it real for users.

## Controller-registered preflight (accepted architecture; implementation pending)

Per [controller-registered host preflight](ADR-2026-09-09-controller-registered-host-preflight.md),
an explicitly negotiated `execution-runtime-binding/v2` requires the daemon to
compile/validate and fsync its actual host-adaptation receipt, then register the
exact bytes through its trusted configured registrar before credential hooks
or spawn. The registrar is never chosen by a work-item URL, and the response
is authenticated through the existing trusted channel. A matching public
challenge is correlation, not authentication or a grant.

Both advertised v2 codec support and independently proven runtime readiness
are necessary. Missing, refused or ambiguous acknowledgement leaves zero
credential/spawn effects and a protected admission; exact retry uses the
existing stored receipt and live claim, not a new session or recompiled plan.
Already-started readback is not start permission. V1 remains unchanged; old
hosts refuse unknown versions before materialization. The OSS implementation
must ship a usable local registrar, not require a hosted controller.

### Refreshable protected HTTP MCP preflight (accepted architecture)

The accepted
[`ADR-2026-09-16-refreshable-protected-http-mcp-authorization.md`](ADR-2026-09-16-refreshable-protected-http-mcp-authorization.md)
extends this pre-spawn discipline for one runner-owned protected HTTP MCP server.
The daemon first produces the existing common private bearer-file
materialization, then the protected v2 materialization joins that exact result
with one matching file binding and one trusted helper-command digest. The actual
host receipt and acknowledgement retain the original bearer/header evidence.
Atomic replacement changes only file content behind the acknowledged immutable
reference; it never rewrites the receipt or acknowledgement.

The helper is a hidden in-box command registered through the existing command
root and is usable in the standalone OSS composition. It is a bounded local file
read with no auth, general-config, network, or ambient-credential dependency.
Implementation may proceed through the ADR's staged gates, but release,
activation, runtime readiness, and live acceptance remain pending. V1 and the
current controller-registered preflight remain unchanged.

## The user model

> "I have a Mac. I want to install Donmai once, configure it once, and have any project's work execute on this Mac as long as the project is allowed and credentials are wired up. I never want to think about the worker fleet again."

Concretely, the user's day:

1. **Once at install:** `brew install donmai && donmai daemon install` (or equivalent on Linux). Daemon starts; registers as a system service.
2. **Once per project:** `donmai project allow github.com/foo/bar`. Daemon now accepts work for that project. Credentials are picked up from system keychain or per-project config.
3. **Day-to-day:** open VSCode for any allowed project, or don't. Linear webhooks → orchestrator → daemon. The daemon clones the repo on first session, warms its workarea cache, and runs sessions. No window-switching, no per-workspace fleet management.
4. **On release:** daemon auto-updates on the configured channel. Under the
   accepted session-shim architecture, it fences the exact live session set,
   restarts only the replaceable controller, adopts the surviving shims before
   advertising capacity, and resumes attach/heartbeat carriers. Until that
   architecture ships, the current direct-owned path drains in-flight work.
   Either way the user sees one notification or nothing at all.

## Installation paths

### macOS (launchd, primary target)

```bash
# One-line install
brew install donmai
donmai daemon install          # writes ~/Library/LaunchAgents/dev.donmai.daemon.plist
                                # loads agent; survives reboots and re-logins

# Verify
donmai daemon status
# donmai-daemon: running   pid 12345   uptime 2h13m   sessions 3 / 8
```

The launchd plist is generated from a template; the user doesn't edit it directly. The daemon binary lives at `/usr/local/bin/donmai` (or `~/.donmai/bin/` for user-scoped install). Logs at `~/Library/Logs/donmai/daemon.log` per macOS convention.

### Linux (systemd)

```bash
# Distro-agnostic via the Donmai installer
curl -fsSL https://get.donmai.dev | sh

# User-scoped systemd unit (recommended)
donmai daemon install --user
systemctl --user status af-daemon

# System-scoped unit (multi-user shared machine)
sudo donmai daemon install --system
sudo systemctl status af-daemon
```

Logs to `journalctl --user -u af-daemon`. The OSS execution layer ships only the user-scoped variant by default; system-scoped is opt-in.

### Windows (service)

**OSS shipping order: deferred. Architecture: in scope.**

Initial OSS support is deferred — we don't have the user demand or the test coverage today, and the user has stated a preference against Windows-as-primary. But the architecture (`004` capability flags, `005` per-OS kit contributions) admits Windows as a first-class OS. When regulated banking customers eventually require it (and they will), the daemon port is a 4-week scoped piece of work, not an architectural rewrite.

Concretely, the Windows port consists of: a Windows Service host (replacing launchd plist / systemd unit), Windows-flavored credential helpers (Windows Credential Manager), workarea-cache directory in `%LOCALAPPDATA%\rensei`, NDJSON logs to ETW or file. Kits already declare per-OS install scripts and command overrides per `005`; the Spring kit, the TS kit, and the Rust kit all work as long as their `[provide.toolchain_install.windows]` and `[provide.commands_override.windows]` sections are populated.

### Linux ARM64

Explicitly in scope alongside x86_64. Mac Studio M-series is arm64; Graviton/Ampere on cloud is arm64; Raspberry Pi-class cloud lab boxes are arm64. The daemon binary ships in both x86_64 and arm64 builds; auto-update picks the correct one based on `uname -m` at install time.

### Docker (for self-hosted dev/test fleets)

```bash
docker run -d --name donmai-daemon \
  -v ~/.donmai:/etc/donmai \
  -v ~/.ssh:/root/.ssh:ro \
  -v /var/run/docker.sock:/var/run/docker.sock \
  donmai/daemon:latest
```

Useful for CI, ephemeral dev environments, or machines where the user doesn't want a long-running native daemon. Inherits the same config file format.

## First-run setup

On first install, an interactive wizard captures the minimum config.

```
$ donmai daemon setup

Welcome to Donmai. Let's get your machine working.

[1/5] Machine identity
  Machine ID (minted once, opaque): hst_01J9Z4T7Q2K8V3RB
  Display name (yours to change):   Mac Studio — office
  Region (helps the scheduler with latency): home-network
  Continue? [Y/n]

[2/5] Capacity
  Detected: 16 cores, 64 GB RAM
  Reserve for system (won't be used by sessions):
    cores [4]:
    memory MB [16384]:
  Max concurrent sessions [8]:
  Continue? [Y/n]

[3/5] Orchestrator
  Where do work assignments come from?
  > 1. Self-hosted (OSS only)        — point at your own webhook target
    2. Local file queue (single-user) — for solo dev, no network
    3. Hosted platform (SaaS)        — register with a hosted control plane (see platform extensions doc)
  Choice [1]:

[4/5] Project allowlist
  Allow which projects? (You can add more later with `donmai project allow`.)
  > Detected: github.com/myorg/myrepo  [add? Y/n]
  > Add another? [n]

  For each project, where are git credentials?
    github.com/myorg/myrepo:
      > 1. macOS Keychain (osxkeychain helper)
        2. SSH key  (~/.ssh/id_ed25519)
        3. Personal access token  (paste / env var)
        4. GitHub CLI (gh auth)
      Choice [1]:

[5/5] Auto-update
  Channel: [stable] / beta / main
  Schedule: [nightly] / on-release / manual
  Drain timeout: [600] seconds

✔ Setup complete. Daemon is running.
  Status: donmai daemon status
  Logs:   donmai daemon logs
  Stop:   donmai daemon stop
```

The wizard writes `~/.donmai/daemon.yaml` matching the schema in `004`. Idempotent: re-running re-prompts for changed values without resetting unchanged ones.

The Step 3 "Hosted platform (SaaS)" choice walks through registration with a hosted control plane; that branch is documented in the platform-extensions doc. (The former hosted `donmai.dev/dashboard` deployment is retired; that path now redirects to the site home page.)

### Machine identity is minted once and referenced, never derived

Per `ADR-2026-08-07-onboarding-is-the-only-user-action.md` D1, the identity Step 1 captures is **opaque, minted once at onboarding, and held in exactly one record**. It is never derived from mutable environment state — `os.Hostname()`, the DHCP-assigned name, the network the machine happens to be on — and it is never re-derived per config file or per served scope. A machine that keeps several per-scope configs reads the same identity from all of them; a host carrying two identities for two scopes is a defect, not a supported layout. The human-readable display name is separate, freely mutable, and carries no keying weight.

Rotation is an explicit, deliberately-initiated operation, never a side effect of the environment changing. Every piece of state keyed on the identity — operator pins, deletion tombstones, host↔scope bindings — survives a rotation, or the identity is not durable and D1 is not met. The record itself is a state-dir-resident artifact; see `ADR-2026-06-03-injectable-state-dir.md`.

### "Setup complete" is a post-condition, not a step count

Per the same ADR's D6, the wizard may print a readiness claim only when the end state it claims is verified: the identity record exists, a credential for every consented scope exists *and authenticates*, and the host is present in the orchestrator's admission set. "The step ran" is not "the step's post-condition holds", and a daemon that answers its own local control API while holding no registration is not ready.

The corollary matters more than the rule, because it is the common path: a step **skipped because its post-condition already holds** is complete, not incomplete. Recording a satisfied-and-skipped step as not-done drops a fully working install back into the wizard on the next bare invocation. Readiness is derived from live state, never from a persisted journal of which prompts were answered.

## Config file walkthrough

The full schema is in `004`. Key knobs and when to use them:

### `capacity.maxConcurrentSessions`

How many sessions the daemon will run in parallel. Default: 8 on a Mac Studio, 4 on a MacBook Pro. Hard ceiling enforced by the scheduler.

If sessions are heavy (Cargo builds, large test suites), drop this. If sessions are light (TS typecheck only), raise it. Watch `donmai daemon stats` for per-session resource usage.

### `capacity.reservedForSystem`

Cores and memory the daemon will *not* touch. The user is still using their machine; sessions can't starve macOS or VSCode. Default is conservative (4 cores, 16 GB RAM); tune down if you want more session throughput.

### `projects[].cloneStrategy` (retired)

> **Retired 2026-10-08 by
> [`ADR-2026-10-08-per-host-repository-keeper.md`](ADR-2026-10-08-per-host-repository-keeper.md)
> D10.** The setting was parsed, defaulted and validated, but nothing ever
> passed it to provisioning. Every session cloned in full whatever the setting
> said. Its values (`shallow`, `full`, `reference-clone`) lose their meaning,
> because full history from the host's repository keeper costs about what a
> shallow clone did, and seeding from a local mirror is now the default. See
> § "Per-host repository keeper". A config file that still carries the key
> keeps loading. The key is ignored, and the daemon logs a deprecation warning.

### `projects[].git.credentialHelper`

Per-project credential source. Common options:

- `osxkeychain` — macOS Keychain. Set via `git credential-osxkeychain store`.
- `manager` — Git Credential Manager (cross-platform).
- `cache` — in-memory cache (short-lived).
- File path to a custom helper script.

For SSH-based remotes, set `sshKey` instead of `credentialHelper`.

### `autoUpdate.channel`

- `stable` (default) — production-grade releases only.
- `beta` — release candidates.
- `main` — every commit on `main`. Don't use unless you're a contributor or running a dev fleet.

### `autoUpdate.schedule`

- `nightly` — check for updates at 03:00 local time. Drains and restarts if an update is available. Recommended.
- `on-release` — checks immediately when a release notification arrives (requires SaaS or webhook). Lower latency for fixes.
- `manual` — never auto-updates; you run `donmai daemon update` when ready.

### `orchestrator.url`

Where the daemon receives work assignments.

- `file:///$HOME/.rensei/queue` — local file queue. Solo dev, no network. The OSS layer ships a minimal queue runner that delivers work from local Linear webhooks or CLI dispatch.
- `https://your-deployed-orchestrator.example.com` — self-hosted orchestrator endpoint.
- a hosted control-plane URL — the SaaS control plane (platform-extension; see the platform-extensions doc for setup).

### `sessionConversation.retentionDays`

How long, in days, the host keeps an ended session's harness conversation state, so that the session can be continued by a successor that resumes it natively. Default: 30. After the period the state is deleted, with a receipt. Credentials are never retained: credential files and credential links in a per-session harness home are deleted at session end. Accepted 2026-12-17 ([`ADR-2026-11-23-session-moves-and-succession.md`](ADR-2026-11-23-session-moves-and-succession.md) D11.3); not built.

### Which keys are hot-reloadable

This is contract, not commentary. Per `ADR-2026-08-07-onboarding-is-the-only-user-action.md` D3, anything captured at process start that can legitimately change during the process lifetime is a defect. Registration claims, the served-scope set, project→scope routing maps, per-project allowlists, and per-scope credential contexts are all **runtime-mutable**: editing them takes effect on the running daemon with no restart, no re-pairing, and no re-authentication.

Two constraints bind the watcher that implements this:

- **Watch the directory, not one basename.** A multi-scope host keeps one config file per served scope. A watcher bound to the primary file leaves every other scope frozen at boot — which is the frozen-state defect wearing a hot-reload badge.
- **Merge per scope; never replace globally.** The reload composes each scope's project set into the shared spawner. A replace-shaped reload evicts the other scopes' projects and trades a frozen-state bug for a destructive one.

`capacity.*`, `repoKeeper.*`, `dependencyKeeper.*`, `autoUpdate.*`, and `orchestrator.url` are the deliberate exceptions: they describe the process itself rather than what it serves, so a change to them may require a drain-aware restart. Everything describing *what the host serves* may not.

## Session-shim adoption (Accepted architecture; implementation pending)

Per `ADR-2026-08-17-session-shim-adoption.md`, one stable process owns each
long-lived interactive harness process group, PTY master, VT/snapshot state,
recorder, output sequence, replay ring, and final exit observation. The daemon
is the replaceable controller and carrier. On startup it enters `recovering`.
An externally composed daemon first uses the additive typed registration/
refresh seam to acquire auth-only credentials and exact stable-host/adoption-
revision receipts for every served scope. It does not start heartbeat, capacity
publication, poll, claim, or spawner admission. It then validates every bounded
secret-free registry record, adopts every compatible shim, classifies stale or
incompatible records, and charges both adopted and quarantined shims against
capacity before activation, `ready`, or work claiming.
Duplicate lifecycle identities preserve every shim/process correlation; none is
overwritten merely because its session identity collides.

The daemon resolves one opaque controller id before this startup pass. An
embedding binary may provide it through the additive session-shim configuration;
otherwise the OSS daemon generates it once. The value is immutable for the
process and shared by every shim and served scope, but rotates when the daemon
process is replaced. It never derives from a worker registration, runtime-token
jti, stable host id, mutable hostname, or a literal fallback. Credential refresh
therefore cannot look like controller replacement, and controller replacement
cannot hide behind credential continuity.

The typed registration and every runtime-token refresh carry the complete exact
controller/protocol-range/capability tuple. Their response must echo that tuple,
the stable scope-local host authority, and the current adoption revision before
the credential may be installed or cached. A fresh-by-expiry cache from the
prior controller, another scope, or another tuple is stale and triggers the
authoritative auth-only round trip; unavailability leaves the daemon recovering.
The first heartbeat starts only after adoption publication and carrier
activation, carries one coherent host/controller/revision/quarantine projection,
and must receive the exact server acceptance before poll/claim starts.

After an authenticated shim `Hello`, an optional composing carrier receives the
exact live correlation and resolves its own durable preparation state. The
replacement daemon never supplies or reconstructs a remote fence id/revision or
host-adoption revision from local files. A planned restart receipt authorizes
the old controller's stop; it is not required recovery state. No applicable
fence is the ordinary unplanned-crash case, while any conflicting host or
shim/process/controller correlation keeps startup fail-closed. For selected v3,
a strict mode-`0600` ACK sidecar gives the local resume floor and
`Hello.LastSeq` gives the shim-authenticated live tail. Neither is the external
carrier cursor. A proof-bound composition resolves and reserves the carrier
journal's own content-addressed durable boundary after `Hello` and before
`Welcome`; a daemon cursor, prior adoption cursor, zero fallback, or silent
maximum cannot substitute.

Local-wire v1 remains sufficient to adopt and conserve an older live shim, but
its closed vocabulary cannot proxy a fresh relay snapshot request. Selected v2
adds that exact inspect/emit proxy but omits applied Resize/Marker and lacks one
complete raw event for every host sequence. Selected v3 adds the one exact
`HostFrame` rail for Output, applied Resize, Marker, Snapshot, and Exit. Durable
external attach requires selected v3 plus `full_host_frame_v3` and the exact
attested `durable_carrier_proof_v2`; this token replaces v1 in the exact
five-token set while frozen v1 decode/same-handoff replay/drain remains required.
Legacy action additionally requires one live untombstoned entry in the immutable
store-authority-bound v1 cutover manifest. Both v1 writers close before its
fsync-backed freeze; eligibility only shrinks through tombstones and restart/
rollback never resnapshot or reopen it. Advertising v1 or both proof tokens
authorizes no new carrier. V1 reports
`authoritative_snapshot_unsupported`, v2 reports
`durable_host_frame_unsupported`, and both stay alive/capacity-charged. The
daemon never fabricates a screen or missing frame.

External takeover uses the correctly versioned
`protocol/interactive-attach-v2.md`: a higher carrier is a non-authoritative
candidate through snapshot-receipt storage, per-session adoption commit, every
scope's batch commit, and Donmai's local publication. Only the post-publication
`carrier_activate`/`carrier_active` exchange makes it active. Before that, the
relay may send only the mandatory authoritative Snapshot request; viewer Input,
authoritative Resize, and Kill are neither forwarded nor acknowledged.
When the shim-authenticated tail K exceeds carrier boundary N, the only
additional pre-active disposition is the proof-bound
`controller_unforwarded` Gap N+1..K immediately before Snapshot K+1/atSeq K.
The proof/reservation, signed carrier credential, atomic admission recheck,
Gap/Snapshot receipt, and adoption consume bind the exact N/K transition.

An exact retained `receipt_stored` handoff replays only under the same controller.
A changed controller for that state, or any admitted `preparing` candidate before
reprepare, first commits the carrier's authenticated abandonment request/result:
existing high-water remains (zero is valid), any staged Gap/Snapshot is preserved,
current active/pending authority clears without incumbent rebind, and an all-time
carrier-epoch floor plus single-use predecessor forces the proof-v2 successor
strictly higher. The exact carrier readiness field is
`durable_carrier_proof_v2_ready`. Missing/false readiness, the old unversioned
`durable_carrier_proof_ready`, a missing/unverified cutover manifest/write-close/
acknowledgement/tombstone set, ACK-bearing schema-2 cutover disk, inherited
`minimumWriterSchema="3"` marker, any acknowledgement fact not literally true,
or a v1-only reader keeps credential mint,
candidate admission, heartbeat, capacity, poll, claim, and `Ready` disabled.
The cutover response's exact schema-2 minimum is pre-ACK evidence, not the live
opener floor. Zero manifest entries take the identical four-fact ACK and schema-3
marker/reload path. An ACK-aware opener may repair only verified ACK-bytes-
present/marker-not-yet-bound state forward under lock; an ACK-unaware schema-2
artifact or marker-at-3 without matching current/historical ACK refuses before
writer/readiness.

Once proof/receipt adoption consumes, that candidate is no longer abandonable.
A replacement controller server-resolves the consumed adoption and receives the
exact original still-valid bearer/epoch, N, H, and ResumeFrom H+1 from retained
encrypted authority-scoped storage. Relay same-token reconnect requires the old
candidate transport absent/closed and sends no new Snapshot/append; exact
adoption/batch/local replay then activates C. A live same-jti transport refuses
without eviction. Credential validity is gated before consume; insufficient
margin abandons pre-consume, while post-consume loss/expiry reconciles without
remint. Already-active changed-controller recovery allocates higher B through the
full candidate pipeline and never equal-active rebinds A.

Ordinary host output has the same durable boundary. Every sequence-bearing raw
frame arrives once from selected local-v3 `HostFrame` and is committed byte-for-
byte in the carrier before ring insertion or
viewer fan-out. The carrier reloads its contiguous high-water after restart and
returns `host_ack`; only that ack lets the generic client return durable success,
the daemon advance its forwarded cursor, and the shim heartbeat advance. A
socket write or in-memory ring append is not durability.

The local status/doctor surfaces and every host heartbeat expose the same
bounded quarantine projection: session identity, shim/process correlation,
protocol range, typed reason, age, and `consumes_capacity:true`. An incompatible
shim is never killed merely to make an upgrade fit; it drains under a compatible
controller or reaches its shim-owned orphan deadline. A controller loss starts
that deadline, after which the shim owns process-group termination and persists
a terminal tombstone. Missing contact or elapsed time alone never proves a
terminal session.

Architecture acceptance does not claim this path is shipped. Activation waits
for the real installed-service survival smoke, old-controller fencing, gap and
snapshot honesty, no-secret registry proof, quarantine visibility, and orphan
bound required by the ADR. External-carrier activation also waits for immutable
process-scoped controller identity and the installed v2 authoritative-snapshot
round trip **plus** selected local-v3 full-host-frame coverage, ACK-sidecar
crash recovery, carrier proof reservation/admission drift refusal, and both
immutable max-2 overlap directions; source compatibility or a green v1/v2
adoption test does not satisfy it.

### Headless seats (Accepted architecture; implementation pending)

Per `ADR-2026-10-07-headless-session-shim-adoption.md`, a headless dispatched
session can be shim-owned too. The daemon launches the `agent run` worker
exactly as it launches an interactive shim, and the worker hosts the shim in
process under the headless workload profile of selected wire v6
(`protocol/session-shim-v6.md`): no PTY and no output stream, ownership,
generation fencing, stop, liveness, a pushed `CredentialUpdate` and one
`HeadlessExit`. A headless shim advertises only version 6, so an older daemon
quarantines it rather than adopting it as a terminal. The runner keeps its own
lease refresh and terminal post, and writes its terminal status to the
durable outbox before the first send; an adopting daemon replays a pending
record with fresh credentials. On systemd every shim-owned session,
interactive or headless, starts in its own transient scope, which is both what
keeps it out of the daemon unit's control-group kill and its seat-budget
cgroup; a host that cannot create the scope does not launch shims. Selection
is gated per host and is off until the host's service-manager survival
fixture passes.

## Drain and restart semantics

When the daemon needs to stop or restart (auto-update, manual stop, system
reboot scheduled), it drains or fences according to the intended outcome:

1. **Stop accepting new work.** Daemon updates its registered status to `draining` and reports it on the next heartbeat; a compliant orchestrator reads it and stops routing new sessions to the host. This depends on the heartbeat request actually carrying the status field on the wire, not just computing it internally — see `ADR-2026-08-03-daemon-host-status-signal-completion.md`, which closes a prior gap where the daemon computed this status every beat and silently dropped it before serialization. Until a daemon build including that fix is in use, treat "the orchestrator routes new sessions elsewhere" as aspirational rather than guaranteed.
2. **Conserve in-flight ownership.** Under `ADR-2026-10-07-headless-session-shim-adoption.md`
   (accepted architecture; implementation pending) the preflight takes each
   seat's first applicable path: a shim-owned seat is fenced and adopted; a
   seat that cannot be adopted but whose harness is resume-qualified is stopped
   for resume and fenced as a parked row (its D8); any other seat refuses the
   planned restart with the closed cause `direct_owned_sessions`, and
   `POST /api/daemon/drain` gains a mode that waits only for those seats. Until
   that ships, a direct-owned seat gets only the short window of a service stop;
   see [Service stop window](#service-stop-window). On a shim-enabled
   upgrade/restart, every installed caller first invokes
   `POST /api/daemon/restart/prepare`. That daemon-owned edge enters `draining`,
   prevents new claims, and takes one deterministic snapshot of adopted and
   quarantined shim correlations, partitions it by authority scope, and obtains
   the optional
   composing plane's byte-exact durable acknowledgement for **every** partition,
   then stops only after all partitions acknowledge with non-empty revisions.
   One physical multi-organization host therefore performs one authenticated
   fence operation per organization; a partial success refuses the restart.
   The caller invokes the service manager only after preflight success; a
   timeout, connection failure, or non-success response refuses the planned
   action. A direct signal or service-manager stop that skipped preflight has
   unplanned-crash semantics and may not be reported as restart-fenced.
   The stable host id never falls back to a replaceable controller/worker id,
   and `controller_generation` appears only on each shim row, never as a fence
   scalar. The restart does not SIGTERM an
   adopted shim. A true stop with no replacement sends a generation-fenced
   `Stop` to every adopted shim and waits for terminal observations; a
   quarantined shim remains under its orphan deadline. An unleased workarea
   follows the configured post-mortem release
   policy. Under the accepted, implementation-pending terminal-lease
   architecture, every `active` or `release-pending` workarea remains
   unavailable until provider disposition is complete and `released` is
   durably saved; acknowledgement and expiry only select a release path.
3. **Release eligible workarea-cache entries.** Cache entries in `ready` or `warming` state are torn down; `acquired` entries follow the policy above. Drain never overrides a non-released terminal workarea lease or acquisition-quarantine guard.
4. **Restart and adopt.** The new controller boots in `recovering`, obtains only
   the typed auth credentials and stable host/revision receipts it needs for
   every scope, while heartbeat/poll/claim remain stopped. It adopts live shims
   and terminal tombstones, restores external carriers through the
   prepare-before-`Welcome`/commit-after-`Adopted` sequence, commits every
   per-scope batch, publishes locally, explicitly activates each v2 candidate,
   and resumes parked sessions (`ADR-2026-10-07` D8) in the same phase,
   and then sends the first exact heartbeat before it may become `ready` or
   claim. Preparation is resolved from each authenticated
   live correlation, not from an inherited local fence ledger. Fence expiry
   without terminal proof for every
   covered shim/process correlation changes the
   external state to reconciliation quarantine; it never releases or requeues a
   possibly live session.

For graceful planned restarts (e.g., a reboot), `donmai host drain` returns when drain completes. CI scripts or shutdown hooks can wait on it.

### Service stop window

A long wait for running sessions happens **before** the stop, with
`donmai host drain`. Without `--timeout` it waits as long as the sessions need and
ends none. The stop itself is short, because the service manager limits it:

- **macOS.** launchd sends SIGTERM and kills the daemon at the job's exit
  timeout, which is at most 60 seconds. It cuts a longer `ExitTimeOut` in the
  service definition to 60, and `0` (no limit) can stall a system shutdown.
- **Linux.** Stopping the systemd unit sends SIGTERM to the daemon and to every
  direct-owned seat in its control group at once, so those seats get no wait.

The daemon therefore ends its own stop first. This holds for a signal from the
service manager and for `donmai host stop` alike:

| Time from the start of the stop | Direct-owned seats |
|---|---|
| 0 to 45 s | No new sessions. The daemon waits for running seats to finish. A shorter `drainTimeoutSeconds` shortens this step; a longer one does not extend it. |
| at 45 s | SIGTERM to the seats that still run. |
| up to 55 s | The seats record their final state. The daemon's HTTP control API stays up for them. |
| at 55 s | SIGKILL to what still runs. The daemon exits once the seats are gone, within 59 s. |

A shim-owned seat is not waited for and not signalled; it keeps running and the
next daemon adopts it. A self-update never reaches this window with
direct-owned seats: its preflight refuses (`direct_owned_sessions`), and the
daemon tries again when they have finished. Reinstalling the service is a service
stop.

**Session moves in the preflight (Accepted 2026-11-23; nothing built).** Per
[`ADR-2026-11-23-session-moves-and-succession.md`](ADR-2026-11-23-session-moves-and-succession.md)
D7.4, the restart preflight's order becomes: adopt a live process, stop for
resume, propose a session move where a destination can be reserved, then wait.
A move proposed here has the trigger `host-drain`, one move per session, and
excludes the draining host. A daemon restart alone never moves a PTY session,
because its process is adopted; a planned reboot or a decommission does.

**Rollover settings (Accepted 2026-12-02; nothing built).** Per
[`ADR-2026-12-01-session-moves-context-rollover-and-working-state.md`](ADR-2026-12-01-session-moves-context-rollover-and-working-state.md),
the standalone daemon's configuration carries the rollover ceiling (default 600,000
tokens; a value of off disables `context-policy`), the summary refresh mark, the reply
timeout for an attached person (default 15 minutes), the working-state summary size
bound (default 8,000 tokens), and a local provider policy file that may only narrow the
open seed. The effective values are shown on each session.

**A scope change is not on this list.** Per `ADR-2026-08-07-onboarding-is-the-only-user-action.md` D3, adding or removing a project or an organization on a host is a runtime operation, so no user-facing instruction is ever "restart the service." The stops/restarts that remain — auto-update, an operator stop, a reboot — always enter the drain-or-fence protocol first, because a configuration change must never cost in-flight work.

## Recovery from crash

If the daemon process dies unexpectedly:

1. **System service auto-restart.** launchd / systemd brings it back. Default backoff: immediate, then 30s, 5m for repeated crashes.
2. **Shim-owned sessions enter bounded orphaning.** Their harness and PTY keep
   running while the shim waits for adoption; output accumulates in its bounded
   ring. A replacement daemon adopts before advertising capacity even though an
   unplanned crash created no restart fence and left no local fence receipt to
   inherit. Its composing carrier resolves any durable obligations from the
   authenticated post-`Hello` correlation; the daemon does not guess them. If no
   controller returns before the orphan deadline, the shim terminates and reaps
   its own process group and persists a terminal tombstone. Shim-owned
   headless seats behave the same way (`ADR-2026-10-07`). A replacement daemon
   holds every orphaned shim before its first control-plane call and retries
   readiness inside the remaining orphan budget; a held deadline re-arms
   instead of reaping, up to a ceiling inside the external release threshold,
   so a slow control plane does not cost a harness its work
   (`ADR-2026-08-17` § "Amended 2026-12-17 — successor holds"). Direct-owned legacy
   sessions, including every headless seat launched before its host's gate is
   on, still become ordinary orphans during migration; resume after an
   unplanned crash is not defined for the same session, though once the session
   has ended a new successor may resume its conversation (§ "Harness session
   state"). Workareas remain on
   disk. Under the accepted, implementation-pending terminal-lease architecture,
   the new daemon loads the separate acquisition-quarantine journal first, then
   every durable `active` and `release-pending` lease, before classifying orphan
   workareas. Any guarded, quarantined, non-released, or unreconciled exact
   workarea remains unavailable under its originating session identity; only an
   unleased, unguarded orphan follows the ordinary post-mortem policy. Under the
   accepted, implementation-pending multi-repository layout the unit classified
   here is the session's `workareaRoot`, not a repository directory: the root is
   computed from the session identity, so adoption needs no filesystem walk, and
   its declaration record — never the directory listing — says what the session
   had. See § "Session-owned multi-repository workarea".
3. **Workarea-cache state survives.** Cache entries are filesystem state; they are rediscovered only after quarantine, lease, session, and cache-catalog reconciliation. An entry with a quarantine record or non-released lease cannot be admitted to an available state.
4. **Logs preserve crash context.** macOS: `~/Library/Logs/donmai/daemon.log`; Linux: `journalctl --user -u donmai-daemon`. The daemon emits a final crash dump to the same path before exiting (when possible).

If the daemon refuses to start, common causes:

- **Bad credentials** for a configured project. Daemon logs the project ID and exits. Fix via `donmai project credentials github.com/foo/bar`.
- **Port collision** for the local exec endpoint. Daemon picks a free port by default; explicit `localExecPort` in config can hit collisions. Run `donmai daemon doctor` to detect.
- **Disk full** in the workarea-cache directory. Cache entries are scratch FS; running out of disk halts acquires. Default cleanup: warn at 80%, refuse new cache entries at 90%. The configured envelope is the daemon setting `capacity.poolMaxDiskGb` — a `pool`-spelled key for a workarea-cache concern; see § "The `pool` wire spellings on this surface". Under the accepted, implementation-pending multi-repository layout a live session's charge against that envelope is its whole `workareaRoot`, every repository leaf included; see § "Session-owned multi-repository workarea".

`donmai daemon doctor` runs a scripted health check (config valid, credentials work, orchestrator reachable, disk available, workarea cache sane) and prints the failing condition.

Every remediation string above is an admission that the daemon could not heal itself. Per `ADR-2026-08-07-onboarding-is-the-only-user-action.md` D4 each one is therefore a work item rather than a UX affordance: a hint may not name an action whose inputs the daemon or its orchestrator already holds. Two rules follow, and both are cheap to enforce.

- **A hint naming a command the binary does not register is a gate failure, not a typo.** Assert every user-facing remediation string against the registered command set.
- **A condition that stops the host from serving does not live only in this log file.** It rides the host-status signal outward so it is visible wherever the user actually is — D7, on the signal completed by `ADR-2026-08-03-daemon-host-status-signal-completion.md`.

## Harness session state (Accepted architecture; implementation pending)

Per `ADR-2026-08-31-session-recovery-taxonomy-and-state-vocabulary.md` D2, the
state a harness keeps for its conversation (the artifact resume is keyed on) is
session state, not process scratch. It lives at a declared, session-owned
location under the session's workarea root that a replacement controller can
resolve without the process that wrote it; never inside a repository checkout
and never in a system temporary directory. Its lifetime follows the session's
data lifecycle: deletion is an explicit transition with a resolved policy and
a receipt, and a cleanup path deletes only what a manifest declares deletable.
No sweep may use "the process that made this is gone", "this looks orphaned" or
"nothing touched this recently" as its criterion, because process death is the
precondition for resume.

**Retention after the session ends (Accepted 2026-12-17; nothing built).** Per
[`ADR-2026-11-23-session-moves-and-succession.md`](ADR-2026-11-23-session-moves-and-succession.md)
D11, the runner records each session's harness conversation id and state location
in a durable per-session conversation record. After the session ends, the host
keeps that state for `sessionConversation.retentionDays` (default 30), then
deletes it with a receipt; the workarea root's terminal release does not delete
it. Credential files, credential links and bearer fallbacks are deleted at
session end and never retained. An ended session, including one whose harness
was killed by a crash or a restart, may then be continued on this host by a new
successor session that resumes the conversation natively from a copy of that
state. This is not `ADR-2026-10-07` D8's stop and resume, which still covers
planned restarts only.

## Session-owned multi-repository workarea (Accepted architecture; implementation and migration pending)

`ADR-2026-08-22-session-owned-multi-repository-workarea.md` accepts the layout
and ownership contract below as architecture. Implementation and migration
remain pending: the daemon still provisions one repository per session, and
every other section of this doc describes that shipped behaviour truthfully.

**The layout.** A session owns one directory, and repositories live inside it:

```
<worktree-root>/                 host-owned, under the injectable state home; unchanged
  <root-owner-session-id>/       = workareaRoot   (session-owned)
    .workarea/                   reserved metadata leaf: the declaration record
    <repo-leaf>/                 one repository   (= repositoryWorktreePath when selected)
    <repo-leaf>/
```

`workareaRoot` is the session-owned directory. An exclusive session's id names
the root; a shared participant follows its durable `parentWorkareaId` to the
parent-owned root rather than substituting the child id. `repositoryWorktreePath` is the
selected repository's leaf and the harness working directory. Where a host serves
more than one scope, the scope qualifies `<worktree-root>`; it never becomes a
fourth path segment.

**What binds the root, and what does not.** Every lifecycle authority this daemon
holds binds `workareaRoot`; none binds a repository leaf:

| Authority | Unit | Consequence |
|---|---|---|
| Cleanup / release | `workareaRoot` | One disposition covers every leaf. Destroy/return ends the session generation; pause/archive preserve it only for the same session identity. |
| Terminal lease | `workareaRoot` | The exact-identity invariant of `ADR-2026-07-18` reads on the root. A per-leaf lease is not defined and must not be introduced. |
| Archive / restore | `workareaRoot` | The capture includes every leaf and the declaration record. A single-leaf capture is not a workarea archive. |
| Disk accounting | cache seed + `workareaRoot` generation | Reusable seed storage and the session-attributable root allocation have different owners. One physical allocation is never charged twice. |
| Restart adoption | `workareaRoot` | The owner root is computed from `(org_id, session_id)`; shared participants follow durable `parentWorkareaId`. Neither path searches or reconciles leaf-by-leaf. |

**Ownership decisions read the declaration record, never a directory listing.**
The reserved `.workarea/` leaf records each repository's leaf name, role
(`primary` / `secondary` / `context`), declared authority (`mutable` /
`read-only`, defaulting closed), and resolved ref. A directory present but
undeclared is an inventory finding, not a repository.

**The record holds no repository URL.** `ADR-2026-07-07` permits a sibling URL to
carry embedded auth, which makes such a URL a bearer secret. Neither the
declaration record nor the shim discovery record persists one; URLs are
re-supplied at provision and freshen time from where credentials already live.
That is what keeps `ADR-2026-08-17` D6's secret-free registry true once adoption
needs to know about repositories at all.

**Warm cache seeds never become live session identity.** A ready cache object is
a base clone, prepared dependency tree, snapshot, or copy-on-write seed outside
every `<session-id>` root. Acquire materialises it into a fresh root with a new
`Workarea.id`, declaration, lease generation, accounting record, and observation
cursor. `return-to-pool` may validate/update or publish a separate seed and then
removes the session generation; it never marks the old session root ready for a
new owner. A seed is not a harness CWD, is not adopted as a session, and carries
no session cursor. This preserves warm acquisition without making a prior
session's path or lease identity reusable.

**Repository authority is an executor admission gate, not a convention.** The
exact bound cell must attest both the versioned `session-root-v1` workarea
protocol and, whenever any leaf is declared `read-only`,
`repositoryAuthorityEnforcement: 'isolated-read-only-v1'`. The latter means the
harness cannot write, rename, remove, change permissions on, or remount that
leaf while a mutable sibling remains writable. Same-uid `chmod`, prompt policy,
and post-hoc dirty checks do not qualify. A daemon that cannot prove the
boundary excludes the cell with a typed viability reason before claim; it never
materialises the requested read-only repository as writable.

**Operator-visible consequences.**

- `GET /api/daemon/workareas` and `…/<id>` address a **root**. Root and per-leaf
  detail are additive optional fields; no existing field is renamed and none
  changes meaning.
- `SessionHandle.worktreePath` keeps both its meaning and its value — the harness
  working directory, now `repositoryWorktreePath`. An optional `workareaRoot`
  sits beside it. Existing readers, including anything deriving `projectName`
  from it, are unaffected.
- A retained **legacy flat workarea** (a repository checkout directly at
  `<worktree-root>/<leaf>`) is adopted in place as a one-repository workarea
  whose root and repository path coincide. It is never moved and never extended;
  a multi-repository item provisions a new-layout root beside it. Migration is by
  natural turnover.
- Context clones already sitting in a shared parent from the pre-migration
  placement are **not** adopted, charged, or deleted — deleting one could delete
  another live session's context. They surface as an **unowned-legacy** condition
  in host disk accounting and ride the host-status signal outward per
  `ADR-2026-08-07-onboarding-is-the-only-user-action.md` D7, rather than living
  only in `daemon.log`, and are reclaimed by explicit operator action.

## Terminal workarea lease recovery and reaping (Accepted architecture; implementation and release pending)

`ADR-2026-07-18-bounded-terminal-workarea-leases.md` accepts the target daemon
contract below as architecture only. Implementation and release remain pending:
the daemon must not advertise a consumer capability that depends on it until the
lease, quarantine, outbox, recovery, and provider-release fixtures pass against
the exact approved released artifacts.

Before attempting to persist a terminal lease, the daemon writes and fsyncs a
record in a separate acquisition-quarantine journal. A durable lease supersedes
the guard only after it is re-read and associated with the cache entry. If lease
persistence fails, the guard remains: terminal success is not posted, the exact
workarea is excluded at boot, and automatic cleanup may only destroy it. If the
quarantine authority is unavailable, the affected provider root remains
unready; absence of a record after an I/O failure is never evidence of safety.

The lease keeps the exact workarea under the originating session's exclusive
ownership through the final durable `released` state. Before verification
access, one durable local execution claim binds the invocation and claim to the
lease, session, terminal result, and workarea. That Donmai transaction is the
sole claim-clock origin: its canonical claim bytes, returned `claimNowMs`, and
canonical `claimedAt` form one immutable tuple that byte-identical replay returns
without resampling after restart or ambiguous transport. The downstream consumer
must durably retain the exact successful claim-acknowledgement receipt before
any command starts or result is accepted. A byte-exact semantic acknowledgement
for the local claim moves `active -> release-pending`. Expiry is a separate path:
it only makes `active` eligible, after which the reaper records the expiry reason
and moves it to `release-pending`. Worker exit, drain, restart, acknowledgement,
and expiry do not themselves make the workarea reusable. Only a successful
provider disposition followed by durable `released` does so.

Recovery order is quarantine journal, leases and local claims, terminal-status
outbox, downstream receipt/result outbox state when configured,
session/catalog reconciliation, actionable indexes, repository-keeper catalog
reconciliation, dependency-keeper catalog reconciliation, then workarea-cache
admission.
Duplicate terminal submissions reuse a record only for the same terminal-result
identity and canonical-byte-equivalent Donmai invariants. A configured privileged
consumer remains disabled unless the running released-artifact set and, when Kit
commands are selected, the active package identity and command-composition
digest exactly match their approved values. Package publication, architecture
acceptance, and source conformance do not by themselves authorize capability
advertisement, claim enablement, or workflow/CI activation.

Lease time uses signed integer Unix milliseconds. Acquisition samples the
persisted nondecreasing clock once and sets
`expiresAtMs = acquiredAtMs + leaseDurationMs`; the immutable maximum is
`acquiredAtMs + maxLeaseDurationMs`. Enqueue and claim each sample once and use
signed `remainingMs = expiresAtMs - nowMs`, with no second rounding step. The
accepted architecture sets `settlementBudgetMs` to `977000 ms`; its separate
`60000 ms` safety margin makes claim require `remainingMs > 1037000`, and the
optional separate `60000 ms` pre-claim queue makes enqueue require
`remainingMs > 1097000`.
Rollback is clamped to the persisted high-water mark and cannot increase
remaining time; a forward jump may make the lease immediately reapable. Renewal
may extend the same active lease only up to the acquisition-fixed `7200000 ms`
maximum and only before the terminal-status body carrying `expiresAt` is durably
saved. Before that save, renewal atomically updates both the durable lease and
full descriptor; afterward it is forbidden.

For a scan snapshot of actionable count `N`, exact batch capacity `B`, provider
concurrency `K`, maximum initial/inter-batch delay `I`, and provider-attempt
timeout `R`, every non-final serial batch contains exactly `B` records and the
final batch contains the remainder. Each admitted batch is work-conserving up to
`K`: it fills available attempt slots while an unstarted record remains. Each
snapshot record receives exactly one attempt before a failed attempt moves to a
later scan. Subject to continuous host, process, durable-authority, attempt-slot,
and provider-call-path availability, every attempt responds or times out within:

```text
ceil(N / B) * (I + ceil(B / K) * R)
```

Downtime has no bounded wall-clock duration. After restart or restored
availability, reconciliation creates a new recovery snapshot with a new `N` and
a new first-admission deadline no later than `I`; the exact partition,
work-conserving rule, and bound then apply anew.

Every durable `release-pending` record MUST cause at least one provider release
attempt. The callback MUST be idempotent for the same workarea and equivalent
disposition and MAY be invoked more than once. Failure keeps the record
`release-pending`, retains the workarea, retries with capped backoff and the same
timeout, and emits an operator-visible error. Expiry never counts as a
successful terminal acknowledgement.

## Per-session cancel-wire

Beyond drain (whole-daemon) and crash recovery, the daemon can stop **one**
in-flight session via the per-session cancel-wire. `WorkerSpawner.StopSession`
is the single in-process choke point; the localhost-only
`POST /api/daemon/sessions/<id>/stop` edge and the idle/no-progress watchdog both
drive it. A cancel rides the existing lock-refresh heartbeat (the refresh response
gains a `stop` field) for a fast cooperative in-band stop, escalating to
SIGTERM→SIGKILL only if the child does not exit. An unleased workarea follows the
post-mortem release policy. Under the accepted, implementation-pending
terminal-lease architecture, a non-released lease retains the exact workarea
through `release-pending` until
provider disposition is durably `released`; acknowledgement and expiry are only
separate eligibility reasons.

Two new terminal classifications carry distinct re-dispatch postures:

- **`FailureOperatorCancelled`** — an operator/orchestrator asked to stop. The
  orchestrator backstop MUST NOT re-dispatch it. The classification is set *before*
  the child's exit is observed, so an intentional cancel is never laundered into a
  crash (the bug this fixes: a killed child read as a crash and re-dispatched).
- **`FailureNoProgress`** — the no-progress watchdog self-cancelled a session that
  emitted no observable progress (tokens/turns/session-handle updates per
  `ADR-2026-06-13-daemon-sessionhandle-enrichment.md`) for a configured idle
  window. Its own mode (not folded into crash or operator-cancel) so the backstop
  can apply a bounded-retry policy specific to hangs.

The deferred-exit-trigger path is excluded from the multi-root case: a deferred
exit is scoped to the single root that armed it and never cascades to sibling
roots, and the no-progress watchdog does not count a sibling root's still-running
work as the deferred root's "no progress." Full contract:
`ADR-2026-06-22-daemon-per-session-cancel-wire.md`.

## Logs and observability

Three observability surfaces:

- **`donmai daemon logs`** — tail the daemon log. NDJSON by default. Pretty-printed when stdout is a TTY.
- **`donmai daemon stats`** — current capacity, sessions in flight, workarea-cache state per (repo, toolchain), recent acquire/release latencies.
- **`donmai daemon status` / `doctor`** — adopted and quarantined shim counts,
  typed quarantine reasons, each shim's controller generation, duplicate
  shim/process correlations, stable-host versus controller ids, and the capacity
  charge for every quarantined session.
- **Prometheus metrics** at `http://localhost:9101/metrics` (configurable). Scrape into your own monitoring if running multi-machine.

Key NDJSON fields the daemon emits (consumed by Layer 6 observability per `006`):

```
{ "time": "...", "level": "info", "event": "session-accepted",   "session_id": "...", "project": "...", "kit_set": [...], "estimated_duration_s": 600 }
{ "time": "...", "level": "info", "event": "workarea-acquired",  "session_id": "...", "workarea_id": "...", "acquire_path": "pool-warm", "duration_ms": 4200 }
{ "time": "...", "level": "info", "event": "session-completed",  "session_id": "...", "result": "delivered", "wall_clock_s": 580, "active_cpu_s": 312 }
{ "time": "...", "level": "warn", "event": "pool-invalidated",   "repo": "...", "reason": "lockfile-changed" }
{ "time": "...", "level": "info", "event": "auto-update-applied","from_version": "0.8.59", "to_version": "0.8.60", "drain_duration_s": 47 }
```

## Host observations (Accepted 2026-11-21; implementation pending)

Per [`ADR-2026-11-19-host-observation-contract.md`](ADR-2026-11-19-host-observation-contract.md) Part G, the daemon reports observed host state with its heartbeat and enforces the tenant's pushed policy at claim. The ADR is normative; this section is the operational summary.

- **The observation report.** The heartbeat carries an `observations` report: the items of each registered kind, each encoded through its kind's closed schema, with `scannedAt` and whether the report is a full scan of the kinds it lists. Secrets, credential paths and raw account ids are never encoded (G2). A full scan of a kind marks that kind's unreported items gone.
- **When the daemon scans.** It runs a full scan at daemon start, when the host joins a tenant's pool, and on a rescan. One scan is in flight per host, at most one a minute, with a timeout per kind; a kind that times out reports `readiness: unknown` and does not vanish (G4.5).
- **`donmai host observations [--kind <k>] [--rescan]`.** Lists the host's observed items with their readiness. `--rescan` runs a scan and marks newly discovered items.
- **The scan operation.** The control API serves `POST /api/daemon/observations/scan`, with an optional `kinds` filter. A control plane requests the same scan over the host-mutation channel as operation `observations.scan`. The daemon acknowledges that mutation as applied only in the heartbeat that carries that scan's full report. It never acknowledges it on receipt, and never on the strength of a scan that was already running or completed earlier. A control plane may therefore treat an acknowledged scan, plus a report ingested at or after the acknowledgement, as the answer to its request. A scan that cannot run is reported as a mutation failure.
- **The host-mutation policy operation.** A control plane pushes the claiming tenant's effective policy for a registration as operation `observations.policy`. A push replaces the registration's whole policy. The daemon persists the last applied push per registration, so a restart never runs ungated: an ever-governed registration is enforced from its last-known policy at boot, a never-governed registration passes claims through, and an unreadable persisted file fails closed for that registration (G6).

> **Amended 2026-12-03 by [`ADR-2026-12-03-usage-read-interval-on-the-policy-push.md`](ADR-2026-12-03-usage-read-interval-on-the-policy-push.md).**
> The push may carry `usageReadIntervalSeconds` on the Antigravity sign-in's policy item, and it is persisted with the rest of the policy. The periodic usage read then runs at the longest interval among the registrations that enable the item; `harness.antigravity.usageReadIntervalSeconds` in the host configuration may lengthen it or switch it off, never shorten it. When every registration is governed and none states an interval, there is no periodic read, even with the host value set. With no registration, or a never-governed one, the host value alone decides, as before. `donmai host observations` shows the interval in force and whether `policy` or `host` decided it. Not built yet.

## HTTP Control API

> **Amended 2026-12-02** by [`ADR-2026-12-01-open-contract-names-and-versions.md`](ADR-2026-12-01-open-contract-names-and-versions.md) D1: these routes move under `/local/v1/`, with `/api/daemon/*` kept as a one-release alias. Not yet done.

The daemon binds to `127.0.0.1:7734` (configurable) and exposes a JSON HTTP
control API used by the `donmai daemon *` CLI surface (the platform binary's
already-shipped `host *` tree drives the same API downstream; see
`ADR-2026-08-03-cli-noun-tree-fleet-retirement.md`), by per-session
worker children, and by integration tooling. The contract is locked in
`ADR-2026-05-07-daemon-http-control-api.md`; this section is the
operations-facing reference.

**Auth model.** Localhost-only. The daemon binds to the loopback interface
exclusively and silently ignores any `Authorization: Bearer …` header.
Sending a platform user-JWT to this service expands the trust boundary for
no gain and the daemon's command-side clients (`afclient.Client`'s
daemon-targeted methods) MUST NOT attach one.

**Endpoint inventory.** Lifecycle (pre-existing seven, shipped before Wave 9):

```
GET    /api/daemon/status
GET    /api/daemon/stats
POST   /api/daemon/pause
POST   /api/daemon/resume
POST   /api/daemon/stop
POST   /api/daemon/drain
POST   /api/daemon/restart/prepare
POST   /api/daemon/update
POST   /api/daemon/capacity
GET    /api/daemon/pool/stats
POST   /api/daemon/pool/evict
GET    /api/daemon/sessions
GET    /api/daemon/sessions/<id>
POST   /api/daemon/sessions/<id>/stop
GET    /api/daemon/sessions/<id>/conversation
POST   /api/daemon/sessions/<id>/conversation
POST   /api/daemon/sessions/<id>/resume
GET    /api/daemon/heartbeat
GET    /api/daemon/doctor
GET    /healthz
```

`POST /api/daemon/sessions/<id>/stop` is the **per-session** cancel edge (distinct
from the daemon-wide `POST /api/daemon/stop`, which drains and stops the whole
process). It stops one in-flight session and leaves the rest of the fleet running.
It is localhost-only / no-bearer like the rest of the API, and drives the
in-process `WorkerSpawner.StopSession` primitive. Full contract — the in-band stop
signal, the `FailureOperatorCancelled` / `FailureNoProgress` terminal modes, and
the no-progress watchdog — is in
`ADR-2026-06-22-daemon-per-session-cancel-wire.md`.

**Session view reads (Accepted 2026-11-23; implementation pending).** Per
[`ADR-2026-11-23-session-view-attach.md`](ADR-2026-11-23-session-view-attach.md)
A9, the daemon keeps a session view per live session and serves three reads under
its existing localhost surface: the view, the events after a position as a
stream, and a history page. The paths are fixed by the implementing change; they
follow the localhost-only, no-bearer rules above. The host watch attaches through
those reads: it no longer tails the journal by byte offset, it shows the current
view when it starts, and it survives a truncated or rotated journal. A journal
written before the ADR has no sequence; the daemon assigns one in file order when
it first reads it and records that it did (A9.4).

**Presentation in the daemon's view (Accepted 2026-12-02; implementation pending).** Per
[`ADR-2026-12-01-presentation-computed-once.md`](ADR-2026-12-01-presentation-computed-once.md)
P1 and P5, the items in the daemon's view carry the `present` block the runner
recorded. The daemon builds groups, turn folds and each session's row with Go code
generated from the open presentation spec, and serves them in the view. On one
machine the journal keeps `raw`, and the daemon serves it to the machine's user in
the Inspect lens on explicit expand (P6.5).

**Session move verb (Accepted 2026-11-23; implementation pending).** Per
[`ADR-2026-11-23-session-moves-and-succession.md`](ADR-2026-11-23-session-moves-and-succession.md)
D10, the standalone daemon ships a working move on one machine: a session moves
to another harness or another login on the same host, with the daemon as the
authority and the session journal as the record. The move verb is served on the
existing localhost surface; its path and CLI spelling are fixed by the
implementing change and follow the localhost-only, no-bearer rules above. A move
between hosts needs a control plane that both hosts report to.

**Native resume of an ended session (Accepted 2026-12-17; implementation pending).** Per
[`ADR-2026-11-23-session-moves-and-succession.md`](ADR-2026-11-23-session-moves-and-succession.md)
D11.8:

- `GET /api/daemon/sessions/<id>/conversation` returns the session's conversation
  record: harness key and adapter version, harness conversation id, state
  location, credential evidence (a key digest, or a digest of the observed account
  identity, never credential contents; the credential fingerprint is the account
  identity, never the login path), the harness process identity, and when the
  retained state expires.
- `POST /api/daemon/sessions/<id>/conversation` is the runner's capture. It carries
  the session's own runtime credential, the one the daemon issued to that session,
  so one session cannot write another's record. It is not a platform credential, and the
  no-bearer rule above is unchanged.
- A successor is launched by the ordinary claim path: a claimed work item or session
  spec carrying a resume directive (`predecessorSessionId`, `mode` — `auto`, the
  default, `native` or `lossy` — and optional `conversationId`, `retentionDays`,
  `prompt`, `briefing`, the initial prompt of a successor the host runs lossy (on an
  interactive successor its first user turn, written to the session's runner state with
  a pointer when larger than the launch input), and
  `requireSameAccount`, which refuses every mode on another account), applied in that one admission with the claim's own credentials, at most
  once per predecessor. The outcome is reported as `resumeOutcome: {mode,
  reasons[{code, message}], conversationId?}` on every status post of the session
  until it ends. A work item's `targetWorkerHostId` pins the claim to one host, and its
  `harnessStateRetentionDays` sets the retention for a session with no directive.
- `POST /api/daemon/sessions/<id>/resume` is the read-only preflight (`dryRun: true`):
  it answers what a successor claimed now would get and launches nothing. The body
  carries `mode`, optionally the successor's `harness`, `conversationId`,
  `credential` (absent, the host compares its own current credential) and `adopt`:
  the state location and conversation id of a session that ended before its host
  recorded conversations, accepted only while that location is present and readable
  (D11.10). The answer carries the `mode`, `refused`, `reasons[]`, and `predecessor`
  (`running`, `ended` or `unknown`) with `predecessorEvidence`: only a recorded end, the
  harness process gone, its pid reused, or a shim record proving it reaped is `ended`; a
  session the host never saw, holds no record of, adopted, or cannot prove gone is
  `unknown`, which a caller treats as unproven. The reasons are a closed list:
  `state_missing`, `state_expired`, `unsupported_harness`, `harness_mismatch`,
  `credential_mismatch`, `credential_unverified`, `predecessor_running`,
  `predecessor_liveness_unproven`, `predecessor_already_resumed`,
  `harness_resume_unconfirmed`. Under `auto` a
  failed precondition starts a `briefed` successor and reports why; under `native`
  it refuses. `harness_resume_unconfirmed` is recorded on the successor when its
  harness does not confirm the resume after start.

A session with no recorded end is resumed only after the host proves its harness
process dead (the recorded process identity is gone) and closes it as `failed`.
A composing control plane calls the same API.

`POST /api/daemon/restart/prepare` is the mandatory preflight for a planned
service-manager restart or update while shim ownership is active. It enters
`draining`, prevents new claims, and returns success only after every authority
scope has durably acknowledged the exact immutable correlation snapshot. It is
idempotent for the same prepared state. Any non-success response prohibits the
caller from invoking the service manager. It does not itself terminate the
daemon; a signal or service-manager action that arrives without a successful
preflight is classified as an unplanned crash.

#### The `pool` wire spellings on this surface: what they mean, and the rename that is authorized but not yet shipped

`GET /api/daemon/pool/stats` and `POST /api/daemon/pool/evict` report on and
evict from the machine-local **workarea cache**
(`003-workarea-provider.md` § "The workarea cache") — never from an org capacity
pool, which the daemon has no authority over. The same referent mismatch runs
through the rest of this daemon's `pool` spellings: the `?pool=true` query
parameter on `GET /api/daemon/stats`, the `pool` object in that endpoint's
response, the `<binary> host stats --pool` flag, the `capacity.poolMaxDiskGb`
config key, and the `pool-invalidated` log event listed under § "Logging and
observability". **Every one of those spellings above is current and correct as
written — this section is describing shipped behaviour, not a target state.**

`ADR-2026-08-07-execution-context-pool-and-placement-vocabulary.md` D2.3/D2.4
**authorizes** renaming that whole set to the `workarea`/`workarea-cache`
vocabulary under `ADR-2026-08-03` D5.4's alias discipline. **It is not
implemented.** No `workarea`-spelled endpoint, query parameter, response field,
flag, or config key exists in any released build, and none is aliased. The
rename ships as its own lock-step doc-and-code change; until that change lands,
a client or operator should read every `pool` spelling on this API at face
value.

Three constraints that change carries, recorded here because they are properties
of *this* surface rather than of the ADR:

- **The `?pool=true` query parameter and the `pool` response field must be
  aliased, not just the paths.** An unrecognised query parameter is *ignored*,
  not rejected, and the response field is `omitempty` — so an un-aliased rename
  degrades silently (an older client asks for cache stats and gets a response
  with the section missing) rather than failing cleanly. Silent degradation is
  the worse failure and the one the alias exists to prevent.
- **`capacity.poolMaxDiskGb` needs a read alias on the config struct, not just
  in the CLI key allowlist, and the config *writer* must keep emitting the old
  key until the alias is retired.** The daemon's YAML load is non-strict, so an
  unrecognised key is dropped silently; the field's `0` means **no limit**; and
  the config writer replaces the whole `capacity` mapping, so an unmodelled key
  inside it is erased by the next unrelated `set`. A CLI-only or write-only
  rename would therefore turn an operator's existing disk cap into "no limit" on
  the first version-skewed read — LRU eviction off, disk fills — and that fires
  on the ordinary skew case, not an exotic one.
- **`/api/daemon/workarea/*` (singular) would sit one character from the
  already-shipped `/api/daemon/workareas/*` (plural — individual workareas and
  their archives, listed below), which is a different referent.** That adjacency
  is uncomfortable for a rename whose whole subject is one noun per referent.
  `ADR-2026-08-07` § "One risk carried forward" records it and names
  `/api/daemon/workarea-cache/*` as the unambiguous spelling the follow-up
  should take.

Provider/Kit/Workarea/Routing operator surfaces (Wave 9):

```
GET    /api/daemon/providers
GET    /api/daemon/providers/<id>

GET    /api/daemon/kits
GET    /api/daemon/kits/<id>
GET    /api/daemon/kits/<id>/verify-signature
POST   /api/daemon/kits/<id>/install
POST   /api/daemon/kits/<id>/enable
POST   /api/daemon/kits/<id>/disable
GET    /api/daemon/kit-sources
POST   /api/daemon/kit-sources/<name>/enable
POST   /api/daemon/kit-sources/<name>/disable

GET    /api/daemon/workareas
GET    /api/daemon/workareas/<id>
POST   /api/daemon/workareas/<archiveID>/restore
GET    /api/daemon/workareas/<archiveIDA>/diff/<archiveIDB>

GET    /api/daemon/routing/config
GET    /api/daemon/routing/explain/<sessionID>
```

The Workarea diff endpoint switches between a single JSON envelope and
NDJSON streaming based on entry count; the cutover threshold is configurable
via `daemon.yaml` key `workarea.diffStreamingThreshold` (default 1000).
Consumers MUST handle both shapes via `Content-Type` discrimination
(`application/json` vs `application/x-ndjson`). Full protocol detail in
`ADR-2026-05-07-daemon-http-control-api.md` § D4a.

The `/api/daemon/providers` response in the Wave 9 ship includes a
top-level `partialCoverage: true` flag and a `coveredFamilies:
["agent-runtime"]` array — the runner.Registry currently exposes only
AgentRuntime providers. The remaining seven Provider Families (Sandbox,
Workarea, VCS, IssueTracker, Deployment, AgentRegistry, Kit) return as
empty until per-family registries land in a future wave; consumers render
the caveat from the flag rather than sniffing for emptiness.

## Common operational patterns

### "I want to test a beta release on one machine"

```bash
donmai daemon set autoUpdate.channel beta
donmai daemon update                 # force-pull now
donmai daemon status                 # confirm new version
# revert later:
donmai daemon set autoUpdate.channel stable
```

### "I want to pause work for an hour without uninstalling"

```bash
donmai daemon pause                  # stops accepting new work; existing finishes
# ... do something ...
donmai daemon resume
```

### "I want to add a project I haven't wired credentials for yet"

```bash
donmai project allow github.com/newco/newrepo --no-credentials
# Daemon will refuse work for this project until credentials configured.
# Add credentials when ready:
donmai project credentials github.com/newco/newrepo
```

### "The workarea cache is getting big, disk is filling"

```bash
donmai daemon stats --pool           # see usage by (repo, toolchain)
donmai daemon evict --repo github.com/old/project --older-than 7d
# or
donmai daemon set capacity.poolMaxDiskGb 100
# the daemon will LRU-evict to fit
```

The flag and the config key are spelled `pool`; the thing they address is the
machine-local workarea cache. That mismatch is `ADR-2026-08-07` D2.3/D2.4's
authorized-but-unimplemented rename — see § "The `pool` wire spellings on this
surface". Setting the disk envelope to `0` means *no limit*, which disables LRU
eviction entirely.

### "I need to inspect a workarea after a session failed"

```bash
donmai session list --status failed --limit 10
donmai session inspect <session-id>
# Workarea was archived on failure (default); restore for inspection:
donmai session restore-workarea <session-id> --to ~/debug/sess-XYZ
```

## Open questions

1. **Per-machine vs per-user install on shared machines.** A workstation shared by two users: do they share one daemon (system-scoped) or each get their own (user-scoped)? Default user-scoped because credentials/policy diverge per user; system-scoped for hosted-team-machine scenarios. Tenant config selects.
2. ~~**GUI status surface.**~~ **Resolved.** The TUI's `daemon status` view (rendered via Bubble Tea v2) IS the GUI surface — `host status` once `ADR-2026-08-03-cli-noun-tree-fleet-retirement.md` D2 ships. A separate menu-bar / system-tray app would duplicate the same data and create a third surface to keep in sync.
3. **Self-update verification.** The daemon must verify its own update binary before swapping. Sigstore verification on the binary; reject if signature fails. Concrete impl ties to provider signing & trust verification.
4. **Daemon-to-daemon delegation.** Two daemons on the same LAN: should one delegate work to the other when overloaded? Or always go through the orchestrator? Default: through the orchestrator (preserves audit chain, scope resolution, cost attribution). Direct delegation is a P3 optimization.

These are intentional gaps for ADRs after operational experience.

## Per-host repository keeper (Accepted architecture; implementation pending)

`ADR-2026-10-08-per-host-repository-keeper.md` gives each host's daemon one
**repository keeper**. None of it ships yet. Today every session still clones
its repository from the remote. This section records what the daemon will do
and what an operator will see.

- **Storage.** The keeper lives at `<state-dir>/repo-keeper/`, mode `0700`,
  owned by the daemon's user, on the same filesystem as `<worktree-root>`. It
  holds:
  - `mirrors/`: one bare mirror per (canonical remote, credential scope),
    named by a digest of both;
  - `checkouts/`: immutable pinned checkouts per (mirror, commit);
  - `locks/`;
  - a secret-free catalog.

  It is never inside a session root, never a harness working directory, and
  never bound writable into a seat. Its bytes are charged to the keeper, never
  to a session.
- **Settings.**
  - `repoKeeper.enabled`: off until the rollout enables it.
  - `repoKeeper.maxDiskGb`: `0` means no limit.
  - `repoKeeper.fetchIntervalSeconds`: default 30.
  - `repoKeeper.authorizationWindowSeconds`: default 600.

  Like `capacity.*`, these describe the process, so a change may need a
  drain-aware restart. The credential scope comes from the embedding binary,
  never from this file. A single-tenant host has exactly one scope.
- **Fetching.** Only the keeper fetches. A fetch is single-flight per mirror,
  runs at most once per interval, and runs once more when a pinned commit is
  missing. The credential is resolved per invocation and never written to the
  mirror. An authorization refusal marks the mirror `revoked`.
- **Seeding.** A mutable repository is cloned with
  `git clone --reference <mirror> --dissociate <remote>`, under the session's
  own credential. A read-only context repository is a pinned checkout, exposed
  read-only per executor class: a read-only bind on the Linux mount-namespace
  backend, or a per-session copy-on-write clone under the macOS profile.
- **Failure is never fatal.** A missing, busy, revoked, over-budget or still
  reconciling keeper degrades to a plain clone. With the keeper disabled,
  provisioning is byte-for-byte unchanged.
- **Maintenance.** The keeper runs maintenance itself (`gc.auto=0`) under the
  mirror's exclusive lock. Mutable seeds are dissociated, so maintenance never
  breaks a session.
- **Eviction.** A pinned checkout is live while any root that references it is
  not durably `released`, including roots that are leased, quarantined or
  parked for resume. Idle time only orders eviction among unreferenced
  checkouts. Within the budget, unreferenced checkouts are evicted first, then
  mirrors with no in-flight seed. The warn-at-80% and refuse-at-90% disk
  thresholds apply to the keeper's directory too.
- **Recovery.** On start, the keeper reconciles its catalog after the session
  and catalog reconciliation and before workarea-cache admission (see
  § "Terminal workarea lease recovery and reaping").
- **Observability.** Daemon stats gain keeper fields: mirror count, last fetch
  per mirror, revoked count, bytes, and live checkouts. They carry no scope
  values and no credential-bearing URLs. The keeper emits `repo-keeper.fetch`,
  `repo-keeper.seed`, `repo-keeper.bind` and `repo-keeper.evict` events, with
  duration and bytes. It adds no new HTTP route.
- **Out of scope.** Dependency stores and toolchain caches (the pnpm, bun and
  npm stores, Go modules, cargo, uv) are not the keeper's. See § "Kit
  dependency stores".

## Kit dependency stores (Accepted architecture; implementation pending)

`ADR-2026-10-08-kit-dependency-stores.md` gives each host's daemon a
**dependency keeper**, and kits declare each package manager's store. None of
it ships yet:

- the runner installs pnpm and Go dependencies with hard-coded commands against
  the operator's own stores;
- a confined harness gets empty per-session caches.

This section records what the daemon will do and what an operator will see.

- **Storage.** The keeper lives at `<state-dir>/dep-keeper/`, mode `0700`,
  owned by the daemon's user, on the same filesystem as `<worktree-root>`. It
  holds:
  - `stores/<scope-digest>/<manager>/<layout>/generations/<n>/`, with a
    `current` pointer;
  - `snapshots/<scope-digest>/<manager>/<install-key>/`;
  - `locks/`;
  - a secret-free catalog.

  It is never inside a session root, and never bound writable into a seat. Its
  bytes are charged to the keeper.
- **Settings.**
  - `dependencyKeeper.enabled`: off until the rollout enables it.
  - `dependencyKeeper.maxDiskGb`: one budget for stores, generations and
    snapshots. `0` means no limit.
  - `dependencyKeeper.compactionWindowDays`: default 14.
  - `retention.dehydrateAfterHours` (24), `retention.maxAgeDays` (14),
    `retention.maxDiskGb` (0, no limit) and `retention.archiveMaxAgeDays`
    (30). `0` disables each rule.

  The credential scope and the filler's registry credentials come from the
  embedding binary, never from this file. A single-tenant host has exactly one
  scope.
- **Filling.** Only the keeper's filler writes a store. It runs the kit
  entry's fetch command, which runs no package code, into a new generation,
  confined, with the scope's credentials in memory. Fills are single-flight
  per (scope, manager, lockfile digest). Nothing a session downloads is
  promoted.
- **Never blocking.** A session whose lockfile the store does not cover
  installs online at once, and the fill runs in the background for later
  sessions. A disabled, reconciling or over-budget keeper means today's
  install.
- **Views.** The same view is bound for the install step and the harness:
  - an overlay at a stable path on the Linux mount-namespace backend;
  - a copy-on-write seed on macOS or a reflink filesystem;
  - a read-only view or a proxy where the manager's fixture passes;
  - otherwise, an empty per-session cache.
- **Snapshots.** A snapshot is captured only from a clean offline install
  before the harness spawns. It is restored by copy-on-write clone and
  reconciled by the manager's own offline install. A failed reconcile
  quarantines it.
- **Eviction.** Under budget pressure the keeper evicts, in order:
  1. quarantined snapshots;
  2. other snapshots, least recently used first;
  3. generations that no live root binds;
  4. then it compacts a store, refetching only the lockfiles used within the
     window.

  A generation stays live while any root that binds it is not durably
  `released`. The warn-at-80% and refuse-at-90% disk thresholds apply.
- **Retention of retained work areas.** Retention applies only to roots that
  are durably terminal and were retained by preservation
  (`PreserveWorktreeAlways`, `PreserveWorktreeOnFailure`). It never applies to
  a root that is leased, release-pending, quarantined, parked for resume,
  adopted or unreconciled.
  - **Dehydrate** after 24 hours. Remove exactly the installed paths in the
    root's install record. Roots retained before install records existed are
    classified first, and only git-ignored paths that match a kit's declared
    installed paths qualify.
  - **Expire** after 14 days, or least recently used first over
    `retention.maxDiskGb`. A root is archived if any mutable leaf holds
    unpushed work:
    - commits unreachable from its remote-tracking refs;
    - uncommitted changes to tracked files;
    - untracked files that git does not ignore.

    Otherwise it is destroyed.
  - **Drop an archive** after 30 days. This is the only path by which unpushed
    work leaves the host.
  - Every dehydrate, expire and archive drop is an explicit transition with a
    receipt naming the policy and the bytes reclaimed. None is a "looks
    orphaned" sweep.
- **Recovery.** The dependency keeper reconciles its catalog after the
  repository keeper and before workarea-cache admission.
- **Observability.**
  - Daemon stats gain dependency fields: hit and miss counts and rates per
    manager and path (1 h, 24 h, 7 d); miss reasons; estimated time saved,
    with the baseline's sample count; keeper bytes and budget pressure;
    retained roots by state; and bytes reclaimed.
  - The keeper emits `dependency.install.*`, `dependency.fill.*`,
    `dependency.snapshot.*`, `dependency.store.compacted`,
    `retention.dehydrated` and `retention.expired`.
  - None of these carry a scope value, a registry URL or a credential. The
    keeper adds no HTTP route.
- **Embedded baseline (added 2026-11-11 by
  [`ADR-2026-11-11-session-independent-dependency-preparation.md`](ADR-2026-11-11-session-independent-dependency-preparation.md),
  Accepted; implementation pending).** The daemon binary carries the official
  kits' signed dependency entries for pnpm and Go, verified against the
  embedded trust root. They apply only to a leaf for which no installed,
  enabled kit declares that manager, so an installed kit always wins. An
  operator setting disables the baseline. It lets the runner drop its
  hard-coded install commands without a regression on a host that has no
  official kit installed.
- **Out of scope.** Build caches (`GOCACHE`, cargo's `target/`, `.next/cache`)
  stay per session.

## Executor OS confinement (Accepted architecture; implementation pending)

`ADR-2026-10-03-executor-os-confinement.md` lets the daemon confine a harness
that has no sandbox of its own, `pi` first. None of it ships yet; this section
records what the daemon will do and what an operator will see.

- **Startup self-test.** Before publishing any confinement attestation, the
  daemon runs a fixed probe set through the production spawn path, once per
  session mode: writes inside the writable set succeed, writes outside it and on
  a read-only repository fail, attempts to widen the boundary fail, and
  replacing the backend with nothing turns the test red. It re-runs when the
  daemon binary, the OS build or the backend version changes. The backend is a
  macOS profile or, on Linux, a mount namespace; inside a container that refuses
  namespaces the test fails and nothing is attested.
- **Per-harness publication.** A passing self-test is published only in the
  entries of harnesses whose adaptation manifest declares the
  `executor_os_sandbox` layer, in the per-harness executor attestation list sent
  at registration and refresh. The host-wide `executionSecurityEnforcement` and
  the generic sandbox tag do not change.
- **Confinement wraps the harness, not the worker.** The headless child and the
  interactive child under the session shim are each spawned inside the
  boundary; the worker, the shim and the daemon keep writing their own state
  outside it. A confined session's temporary directory and toolchain caches are
  per session.
- **Requiring it on one host.** Daemon configuration can require confinement
  for a harness; that only tightens. If the backend is unavailable, the daemon
  still starts, refuses each affected session with a typed
  `ConfinementUnavailableReason` before spawn and before any secret is
  delivered, and raises the condition on the host-status signal rather than
  only in `daemon.log`.

## Retired carrier recovery profile

The [retired-source reconciliation ADR](ADR-2026-09-11-retired-carrier-source-reconciliation.md) permits one independently fenced current-authority reconciliation and higher successor while retaining a retired prefix anchor. It never treats a missing stream as non-admission, lowers a live shim resume floor or manufactures terminal proof. Hosted retry grants belong to the companion extension; actual old/current daemon and shim compatibility must precede use.

## Responses gateway protocol prerequisite

[ADR-2026-10-01](ADR-2026-10-01-explicit-endpoint-protocol-and-responses-surface.md) accepts a real Responses HTTP/SSE surface through the existing loopback gateway and canonical IR. It preserves per-session bearer routing, policy, credential pooling, cancellation, cleanup and cost attribution. The explicit opt-in binding returns the actual selected protocol; legacy gateway `Bind` remains Chat-only, and client configuration cannot relabel a Chat endpoint. Endpoint and generated-view consumers must adopt exact protocol selection before using new variants. **Implementation, conformance promotion, release and consumer adoption are pending**; this reference does not advertise a currently available command, endpoint or live capability.

## Provider policy file (Accepted 2026-12-02)

The daemon keeps a local provider policy file: the key provider × harness × login type (`subscription`, `own_key`, `metered`,
`local`); per switch, three states `forbidden`, `allowed_off`, `allowed_on`, with a
terms part and a platform-support part, the stricter of which binds. Standalone, it is the
user's own and ships with per-provider defaults taken from each provider's public
terms only. Under a control plane, pushed values are a ceiling the file may only
narrow; the last push is persisted like observation policy, so a restart never runs
ungoverned, and an unreadable file fails closed. Behaviour that continues during a
session (cache keep-alive, wake injection) stops within one heartbeat of a tightening.

> **Amended 2026-12-02 by [`ADR-2026-12-02-provider-policy-launch-block.md`](ADR-2026-12-02-provider-policy-launch-block.md)**
> (the pushed values reach the runner as the `providerPolicy` launch block,
> `provider-policy/v1`, one block per launch, nothing stored between launches) **and
> [`ADR-2026-12-02-antigravity-harness-over-acp.md`](ADR-2026-12-02-antigravity-harness-over-acp.md)**
> (a control plane's switch set includes `interactive_sessions`, for Interactive
> sessions beside `headless_sessions`). The local file and the open per-provider
> defaults described in this section are not built yet; until they are, a launch with
> no block is ungoverned.
