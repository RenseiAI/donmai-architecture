---
status: Accepted
date: 2026-12-01
boundary: shared
split: sibling-extensions
amends: ADR-2026-05-07-daemon-http-control-api.md, 002-provider-base-contract.md, 005-kit-manifest-spec.md, 015-plugin-spec.md, ADR-2026-06-02-oss-brand-neutral-runtime-contract.md, ADR-2026-06-21-webhook-callback-delivery.md
depends-on: ADR-2026-12-01-session-vocabulary.md
---

# ADR-2026-12-01 — Open contract names and versions before the first public release

**Status:** Accepted (2026-12-02, product-owner acceptance). The
affected-document edits landed in the accepting commit as dated amendment notes,
with the full rewrites listed under "Follow-up edits". No synchronized region
changes. Nothing here is built yet.
**Date:** 2026-12-01
**Boundary:** shared. This record is canonical for the open project's own
contracts: the local daemon API, manifest versions, the Go module and package
names, the callback signature headers, the open binary's command contract and
the brand residue still in the open binary. A composing control plane's public
API, keys, scopes, links and launch policy live in its own platform-only record,
which is this record's sibling.
**Authors:** architecture lane (contracts record, open companion), for the product owner

## Decision

Before the open project's first public release, and in the same coordinated
breaking release as the `workflow/v3` format cut, the open contracts take their
final names and versions:

1. **The local daemon API moves under `/local/v1/`.** `/api/daemon/*` is served
   as an alias for one release, then removed.
2. **Every manifest and file format is versioned by the pair `apiVersion` plus
   `kind`.** Open contracts use `donmai.dev/vN`. Each kind numbers itself.
3. **The Go module path becomes `donmai.dev/donmai`**, and the exported
   packages `afcli`, `afclient` and `afview` become `cli`, `client` and `view`.
4. **Callbacks are signed per the Standard Webhooks specification**
   (`webhook-id`, `webhook-timestamp`, `webhook-signature`).
5. **The open binary carries no closed-brand identifier** and no retired
   `AF_*` or `AGENTFACTORY_*` fallback.
6. **The open project adopts the same stability labels and compatibility
   rules** as its composing products, and promises only what its CI enforces.

## Context

- The local daemon serves `/api/daemon/*` on `127.0.0.1:7734`
  (`donmai/daemon/server.go:280-282`). `ADR-2026-05-07` D1 chose that
  unversioned namespace. A composing control plane also has an `/api/daemon/*`
  family meaning the opposite direction (routes a daemon calls), so one path
  names two different APIs.
- Manifest versions disagree. `002` keeps provider manifests on a closed-brand
  `v1` spelling "until production users"
  (`002` Decision 3, `:778-784`), and the code follows it
  (`donmai/agent/base.go:36-38`). `ADR-2026-06-02` item 3 says the open code
  carries no closed default. Kits use an `api` field and seven of eight shipped
  fixtures still carry the legacy closed spelling
  (`donmai/daemon/testdata/released-kit-packages/*/kit.toml:1`), although `005`
  calls `donmai.dev/v1` current (`005`, "Manifest `api` revisions"). Daemon
  config already uses `apiVersion: donmai.dev/v1|v2` with `kind`
  (`donmai/daemon/config.go:195-199,994-999`).
- The module path is the company's GitHub path (`donmai/go.mod:1`). Go cannot
  rename a published module; the proxy keeps the old path forever. The ruled
  copyright holder is "The Donmai Authors".
- `ADR-2026-06-21` (Proposed) designed a timestamped callback signature with its
  own header names (`X-Agent-Signature`, `X-Agent-Timestamp`). No implementation
  follows it yet.
- Closed-brand residue in the open binary: a downstream embedder's launchd
  label constant (`donmai/installer/launchd/installer.go:74-77`), a closed-brand
  event type (`donmai/internal/interview/wiretypes.go:44`), closed-brand org and
  project headers sent by the open client (`donmai/afclient/client.go:121-126`),
  a closed-brand `User-Agent` (`donmai/daemon/heartbeat.go:1036`), and retired
  `AF_*` fallbacks (`donmai/internal/envcompat/envcompat.go:27-33`).

## D1 — Local daemon API

- Every local route moves to `/local/v1/<resource>` (for example
  `/local/v1/status`, `/local/v1/sessions/{id}/stop`). `/api/workers/*` local
  mirrors move under the same prefix.
- `/api/daemon/*` is served as an alias for one `donmai` release, declared at
  creation, then removed.
- A breaking change is a new prefix (`/local/v2/`), with the previous one served
  for one release.
- The daemon reports its own version in a `Donmai-Version` response header.

## D2 — Manifest and file versions

- **The version key is the pair (`apiVersion`, `kind`).** `apiVersion` is
  `<domain>/v<N>`. Each kind numbers itself, as `005` already states for kits.
- **Open contracts use `donmai.dev`:** providers (`kind: Provider…`), kits
  (`kind: Kit`), plugins (`donmai-plugin.yaml`, `kind: Plugin`), daemon config,
  node specifications (`apiVersion: donmai.dev/v1`, `kind: NodeSpec`), and the
  portable workflow subset. A portable file declares
  `apiVersion: donmai.dev/v3`, `kind: Workflow` and `profile: portable/1`; the
  profile is versioned on its own, per the open-core line record.
- **A composing control plane** may define a superset under its own domain. It
  must read the open spelling of every open kind.
- **Kits:** the TOML `api` field becomes `apiVersion`; readers accept `api`
  during the migration window. The legacy closed spelling of `v1` is read during
  that window and never written.
- **Providers:** `002` Decision 3 ends here. The provider manifest moves to
  `donmai.dev/v1`, and later breaking changes follow the policy in D6.
- **Unknown versions are refused**, never half-applied (already the rule in `005`).
- Plugin `engines` names the open runtime; a closed runtime may add its own key.

## D3 — Go module and package names

- Module path: `donmai.dev/donmai`, served by a `go-import` meta tag on
  `donmai.dev`, so the import path survives a repository move or a hand-over to
  a foundation. Same rule for the shared TUI component library
  (`donmai.dev/tui-components`).
- Packages: `afcli` → `cli`, `afclient` → `client`, `afview` → `view`.
- Done by one scripted rewrite in one paired release with every composing
  binary. It may ship before the contract cut as its own release, and must ship
  before `donmai` v1.

## D4 — Callback signature

`ADR-2026-06-21` D2 and D3 adopt the Standard Webhooks specification in place
of `X-Agent-Signature` and `X-Agent-Timestamp`:

- `webhook-id`: a delivery id, stable across retries, for de-duplication.
- `webhook-timestamp`: Unix seconds; receivers reject outside five minutes.
- `webhook-signature`: `v1,<base64 HMAC-SHA256 over "id.timestamp.body">`,
  space-separated when several secrets are valid during rotation.
- Secrets are `whsec_`-prefixed. The one-time rotatable secret rule is unchanged.

Reason: verifiers exist in every common language, and it is already the shape
inbound webhook receivers expect.

## D5 — Brand residue and environment names

- The open binary writes and reads only `dev.donmai.*` reverse-DNS names. An
  embedder's service label is passed in by the embedder; the open installer
  holds no constant for it.
- Event types carry no brand or reverse-DNS prefix (`interview.completed`); the
  CloudEvents `source` carries the URI root.
- A2A extension URIs defined in this corpus live under
  `https://donmai.dev/a2a/…`. A composing product's closed-only extensions, if
  any, live under its own root.
- The open client sends org and project scope through headers whose names the
  embedder configures; the open default is `Donmai-Org` and `Donmai-Project`.
- `User-Agent: donmai/<version> (<os>)` from every open client and the daemon.
- `AF_*` and `AGENTFACTORY_*` fallbacks and the legacy `agentfactory` run
  directory are deleted (`ADR-2026-06-02` item 2 already forbids fallback
  aliases).
- One documented environment variable per setting, `DONMAI_*` only.

## D6 — Stability and compatibility for open contracts

- **Labels:** Stable, Beta, Experimental, Internal; unlabelled means
  Experimental. Labels live in command help, the open command ledger, manifest
  schema docs and the event catalogue.
- **Stable at the first public release:** documented `donmai` commands, flags
  and exit codes; config file locations and documented environment variables;
  provider, kit and plugin `apiVersion` values; the portable `workflow/v3`
  schema; the local daemon API under `/local/v1/`; the code-intelligence tool
  names (as renamed by the vocabulary record); the callback envelope and
  signature.
- **Exit codes:** `0` ok, `1` failure, `2` usage, `3` authentication, `4` not
  found, `5` refused by policy or a limit, `6` conflict, `7` timed out waiting.
  `--json` errors are a JSON error object on stderr.
- **Enum spelling:** every new enum list uses snake_case. Values added to an
  already accepted list keep that list's spelling until the contract cut maps
  the whole list.
- **Never breaking:** adding an optional field, an enum value, an event type, a
  command or a route. Readers ignore unknown fields where the schema allows it
  and tolerate unknown enum values.
- **Always breaking:** removing or renaming a field, path, command, flag, tool
  or event; changing a type, unit or meaning; tightening validation.
- **Enforcement first:** the alias-removal release gate (`ADR-2026-08-03` D5.4);
  a published JSON Schema per (`apiVersion`, `kind`) checked against fixtures; a
  recorded-response test for the local API; all runnable with `GOWORK=off`.

## Consequences

### Positive

- Third-party Go importers, kit and plugin authors and local scripts get names
  that do not change after the first public release.
- One URL path no longer names two APIs.
- The open binary stops carrying a closed brand.

### Negative

- A wide mechanical rename across the open binary and every composing binary,
  in lock-step.
- Every host's kit fixtures and stored plugin manifests are rewritten or read
  in two spellings during migration.

### Risks

- Local scripts and the open dashboard break if the alias release is skipped.
  The D5.4 gate makes the alias's removal version explicit.
- A vanity path depends on `donmai.dev` serving the meta tag; an outage breaks
  fresh `go get` (not builds with a module cache or proxy).

## Alternatives considered

- **Keep `/api/daemon/*` unversioned** (`ADR-2026-05-07` D1). Rejected: it
  collides with a composing control plane's route family of the same name and
  offers no way to break safely.
- **A version header on the local API.** Rejected: a localhost API read by
  scripts and a dashboard is easier to route and document by prefix.
- **`<domain>/<kind>/vN` in `apiVersion`.** Rejected: it rewrites every stored
  daemon config for no reader benefit; `kind` already names the family.
- **Keep the GitHub module path, or move to a new GitHub organization.**
  Rejected: either still ties the import path to one host.
- **Keep the `ADR-2026-06-21` header names.** Rejected for the standard, as in D4.

## Affected documents

Each received a dated amendment note in the accepting commit (2026-12-02).

- `ADR-2026-05-07-daemon-http-control-api.md` — D1: namespace `/local/v1/`,
  with the one-release alias.
- `011-local-daemon-fleet.md` — route listings follow D1.
- `002-provider-base-contract.md` — Decision 3 and 4: end of "until production
  users"; `apiVersion: donmai.dev/v1`; D6 is the deprecation policy.
- `005-kit-manifest-spec.md` — the main example uses `donmai.dev/v1`; field
  `api` → `apiVersion` with the migration window.
- `015-plugin-spec.md` — `kind`, version pair rule, `engines`.
- `ADR-2026-06-02-oss-brand-neutral-runtime-contract.md` — note: D5 completes
  it; the residue list above is the remaining work.
- `ADR-2026-06-21-webhook-callback-delivery.md` — D2 and D3 per D4 here.
- `001-layered-execution-model.md` — the "Canonical realization" paragraph names
  `cli.RegisterCommands` after the package rename (outside the synchronized
  region).
- `016-workflow-engine.md` — the portable subset's `apiVersion` and `kind`.

## Earlier records

Amends the six records and documents in the frontmatter. Depends on
`ADR-2026-12-01-session-vocabulary.md` for the words (session, the
code-intelligence tool names, `donmai session start`). Consistent with the
workflow engine contracts record (portable profile and `workflow/v3`) and the
open-core line record.

## Work it unblocks

- The D5 brand-residue clean-up and the deletion of retired environment
  fallbacks.
- The alias-removal release gate.
- The JSON Schema per manifest kind and the fixture check.
- The Go module path and package rename as one paired release.
- The local API prefix with its alias.

## Follow-up edits

- `011-local-daemon-fleet.md` "HTTP Control API": rewrite the route listings
  under `/local/v1/` when the prefix ships.
- `005-kit-manifest-spec.md`: rename the `api` field to `apiVersion` in every
  example and in the revisions table when readers accept both.
- `015-plugin-spec.md` and `016-workflow-engine.md`: the full `apiVersion` and
  `kind` examples, the `NodeSpec` kind and the `profile: portable/1` field.
- `002-provider-base-contract.md`: replace Decisions 3 and 4 with D6 of this
  record.
- `001-layered-execution-model.md` "Canonical realization": the package names
  once the rename has shipped.
