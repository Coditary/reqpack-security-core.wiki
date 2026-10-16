# Configuration Reference

[Prev: Plugin-Metadata](Plugin-Metadata) | [Up: Home](Home) | [Next: Development](Development)

ReqPack loads these keys from `config.lua`. They map into `SecurityConfig` inside `SecuritySettings`. CLI flags in ReqPack override the same fields (`configuration_cli_overrides.cpp`).

## Core toggles

| Key | Type | Default | Notes |
| --- | --- | --- | --- |
| `security.enabled` | bool | `false` | Master switch in library |
| `security.autoFetch` | bool | `true` | When false, limited readiness without fetch |
| `security.requireThinLayer` | bool | `false` | ReqPack registry trust (host), not matcher |

## Policy

| Key | Values | Default |
| --- | --- | --- |
| `security.severityThreshold` | low, medium, high, critical | critical |
| `security.scoreThreshold` | double | 0.0 (disabled) |
| `security.onUnsafe` | continue, prompt, abort | continue |
| `security.promptOnUnsafe` | bool | false |
| `security.onUnresolvedVersion` | continue, prompt, abort | continue |
| `security.strictEcosystemMapping` | bool | false |
| `security.includeWithdrawnInReport` | bool | false |
| `security.ignoreVulnerabilityIds` | string array | {} |
| `security.allowVulnerabilityIds` | string array | {} |

## Paths and feeds

| Key | Purpose |
| --- | --- |
| `security.osvDatabasePath` | LMDB root |
| `security.indexPath` | Package index root |
| `security.cachePath` | Backend cache (Trivy, etc.) |
| `security.osvFeedUrl` | HTTP(S) or local OSV tree |
| `security.osvOverlayPath` | Overlay advisories |
| `security.osvRefreshMode` | manual, periodic, always |
| `security.osvRefreshIntervalSeconds` | long, default 86400 |

## Maps

| Key | Purpose |
| --- | --- |
| `security.ecosystemMap` | system name to ecosystem |
| `security.osvEcosystemMap` | preferred OSV naming |
| `security.gateways` | map of gateway name to `{ enabled, backends[] }` |
| `security.backends` | map of backend id to `SecurityBackendConfig` |
| `security.defaultGateway` | string, default `security` |

## CLI equivalents (ReqPack)

Common overrides: `--audit`, `--no-security`, `--prompt-on-unsafe`, `--abort-on-unsafe`, `--severity-threshold`, `--score-threshold`, `--osv-db`, `--osv-feed`, `--osv-refresh`, `--osv-overlay`, `--ignore-vuln`, `--allow-vuln`, `--fail-on-unresolved-version`, `--strict-ecosystem-mapping`.

Full list: ReqPack [Command Reference](https://github.com/Coditary/ReqPack/wiki/User-Guide-Command-Reference) and [Security user guide](https://github.com/Coditary/ReqPack/wiki/User-Guide-Security-Audit-and-SBOM).

## Reports hook

| Key | Notes |
| --- | --- |
| `reports.enabled` | Sets validator `generateReport` (skeleton in library) |
| `reports.format`, `reports.outputPath` | ReqPack export surface, partial integration |

Audit file export is implemented in ReqPack-Core exporters, not in `Validator::generateReport`.

[Prev: Plugin-Metadata](Plugin-Metadata) | [Up: Home](Home) | [Next: Development](Development)
