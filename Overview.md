# Overview

[Prev: Home](Home) | [Up: Home](Home) | [Next: Architecture](Architecture)

ReqPack Security Core is the vulnerability and policy engine extracted from ReqPack. It ships as static library target `reqpack_security_core` with public headers under `include/rqp/security/`.

## Responsibilities

| Area | Classes / entry points |
| --- | --- |
| Advisory storage | `VulnerabilityDatabase` (LMDB) |
| Feed sync | `VulnerabilitySyncService`, backend-specific sync services |
| Package matching | `VulnerabilityMatcher`, `version_compare` |
| Install gating | `Validator::validate` |
| Report-only scan | `Validator::audit` |
| Gateway orchestration | `SecurityGatewayService` |
| Host embedding | `SecuritySettings`, security log callbacks |

## Non-responsibilities (host or other repos)

- CLI parsing, `rqp audit` formatting, SARIF/CycloneDX export tables: **ReqPack-Core** `core/export/audit_exporter*`, **reqpack** CLI.
- Registry script hash / thin-layer trust at plugin load: **ReqPack-Core** registry + config `security.requireThinLayer` (related to supply chain, not OSV matching).
- Building the package graph: **ReqPack-Core** planner and executor.

## Default security posture

`SecurityConfig::enabled` defaults to **false**. ReqPack turns security on for `audit` commands or when `security.enabled = true` or `--audit` is passed. This keeps casual installs fast unless you opt in.

## Backend summary

| Backend id | Role in gateway sync |
| --- | --- |
| `osv` | Default. Google OSV bucket or local tree, delta via OSV API |
| `gh-advisory` | GitHub Advisory database ingestion |
| `snyk` | Snyk CSV style feeds (per backend config) |
| `trivy` | Trivy DB via OCI repositories and optional helper |
| Other names | `sync_warning`: backend not implemented yet |

See [Sync and Backends](Sync-and-Backends) for detail.

[Prev: Home](Home) | [Up: Home](Home) | [Next: Architecture](Architecture)
