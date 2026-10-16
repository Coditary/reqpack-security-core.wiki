# Sync and Backends

[Prev: Vulnerability-Data-and-Storage](Vulnerability-Data-and-Storage) | [Up: Home](Home) | [Next: Security-Gateway](Security-Gateway)

## OSV backend (`osv`)

Default when no gateway backends are configured. Implemented by `VulnerabilitySyncService`.

### Feed sources

- **HTTP(S)** `osvFeedUrl`: full sync uses `<feed>/<ecosystem>/all.zip` or `all.zip`; delta uses `modified_id.csv` plus `https://api.osv.dev/v1/vulns/<id>`.
- **Local path**: import advisory tree from disk (common in tests).

### Refresh modes (`OsvRefreshMode`)

| Mode | Behavior |
| --- | --- |
| `manual` | Reuse local DB when data exists; validator may skip forced download |
| `periodic` | Refresh when `last_successful_sync_at` is older than interval |
| `always` | Force refresh each prepare step |

`security.autoFetch = false` limits work to readiness checks without network refresh.

### Ecosystem scope

Sync collects ecosystems from:

- Packages on the current graph
- `security.osvEcosystemMap` / `ecosystemMap`
- Plugin `ecosystemScopes` and `osvEcosystem`

Scope changes can force a full sync instead of delta.

## GitHub Advisory backend (`gh-advisory`)

`GhAdvisoryVulnerabilitySyncService` ingests advisory data using backend config under `security.backends.gh-advisory` (`feedUrl`, refresh settings). Gateway force-refresh treats it like OSV for `ALWAYS` refresh on update actions.

## Snyk backend (`snyk`)

`SnykVulnerabilitySyncService` reads configured feeds (CSV-oriented parsing, tested with fuzz corpus). Requires `security.backends.snyk` with appropriate `feedUrl` and credentials via `tokenEnv` when needed.

## Trivy backend (`trivy`)

`TrivyVulnerabilitySyncService` downloads DB layers from OCI repositories listed in `dbRepositories`, caches under `security.cachePath/trivy`, and may invoke an external helper (`helperPath`) to enumerate vulnerabilities.

## Unimplemented backend names

Unknown backend strings produce `sync_warning` findings with message `security backend not implemented yet`. They do not populate LMDB unless another backend in the same gateway succeeds.

## Backend config shape

`SecurityBackendConfig` fields (see `security_config.h`):

- `enabled`, `feedUrl`, `refreshMode`, `refreshIntervalSeconds`, `overlayPath`
- `apiBaseUrl`, `apiVersion`, `tokenEnv`, `orgId`, `groupId`, `dataset`
- `dbRepositories`, `helperPath` (Trivy)

Per-backend overrides merge in `SecurityGatewayService::ensureEcosystemsReady` before sync.

[Prev: Vulnerability-Data-and-Storage](Vulnerability-Data-and-Storage) | [Up: Home](Home) | [Next: Security-Gateway](Security-Gateway)
