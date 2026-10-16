# Architecture

[Prev: Overview](Overview) | [Up: Home](Home) | [Next: Integration-with-ReqPack](Integration-with-ReqPack)

## Component diagram

```mermaid
flowchart TB
    subgraph host [Host e.g. ReqPack-Core]
        Bridge[security_bridge]
        Orch[Orchestrator]
        Reg[Registry as PluginMetadataProvider]
        Exp[AuditExporter / SbomExporter]
    end

    subgraph lib [reqpack_security_core]
        Val[Validator]
        GW[SecurityGatewayService]
        Sync[VulnerabilitySyncService]
        DB[(VulnerabilityDatabase LMDB)]
        Match[VulnerabilityMatcher]
        OSV[osv_core parsers]
    end

    Bridge --> Val
    Orch --> Val
    Orch --> GW
    Reg --> Val
    Reg --> GW
    Val --> GW
    Val --> Sync
    Val --> Match
    Sync --> DB
    Match --> DB
    Sync --> OSV
    Orch --> Exp
    Val --> Exp
```

## Validator pipeline

Two public entry points share most work:

| Method | When used | Blocks execution |
| --- | --- | --- |
| `validate(graph)` | Before mutating install/update/ensure | Returns `nullptr` graph on abort or declined prompt |
| `audit(graph)` | `rqp audit` and export flows | Never blocks; returns findings vector |

Shared steps when `security.enabled`:

1. **prepareSecurityData**: sync or readiness checks for ecosystems on the graph (see `validator_prepare.cpp`).
2. **scanGraph**: matcher walks graph vertices (`Package` nodes).
3. **validator_apply_rules**: drop `ignoreVulnerabilityIds`, skip allowed IDs.
4. **validate only**: disposition (continue, prompt, abort) and optional `generateReport` hook (skeleton today).

## SecuritySettings

`SecuritySettings` wraps `SecurityConfig` plus host hooks:

- Network timeouts and user agent (used by HTTP sync).
- `interaction.interactive` (prompts fail closed when false).
- `reports.enabled` (validator report hook).
- `archive.extractToTemp` callback (GH advisory tarballs in ReqPack).

ReqPack maps `ReqPackConfig` in `ReqPack-Core/src/main/cpp/core/security/security_bridge.cpp`.

## Graph type

The library uses Boost graph `Graph` with `Package` vertices (`security_types.h`). Action types include `INSTALL`, `AUDIT`, `SBOM`, etc. The host planner fills `system`, `name`, `version` before validation.

## Public header map

| Header | Purpose |
| --- | --- |
| `validator.h` | Main validate/audit API |
| `validator_core.h` | Policy, finding disposition helpers |
| `security_gateway_service.h` | Gateway systems and backend sync |
| `vulnerability_sync_service.h` | OSV feed sync |
| `vulnerability_database.h` | LMDB access |
| `vulnerability_matcher.h` | Per-package findings |
| `osv_core.h` | Parse/load advisories |
| `security_config.h` | `SecurityConfig`, gateways, backends |
| `plugin_metadata_provider.h` | Host supplies plugin security metadata |
| `*_vulnerability_sync_service.h` | gh-advisory, snyk, trivy |

[Prev: Overview](Overview) | [Up: Home](Home) | [Next: Integration-with-ReqPack](Integration-with-ReqPack)
