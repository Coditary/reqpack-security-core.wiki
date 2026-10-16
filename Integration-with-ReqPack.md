# Integration with ReqPack

[Prev: Architecture](Architecture) | [Up: Home](Home) | [Next: Vulnerability-Data-and-Storage](Vulnerability-Data-and-Storage)

## Repository layout in the ReqPack workspace

```text
ReqPack/
  reqpack/                  CLI, wires security at startup
  ReqPack-Core/             Orchestrator, bridge, exporters
  reqpack-security-core/    This library
```

CMake in `reqpack` and `ReqPack-Core` adds `../reqpack-security-core` when present. Security unit tests run from **this** repo (`ctest -R '^security::'`), not from the parent build by default.

## Startup wiring

`reqpack/src/main/cpp/main.cpp` calls `wire_reqpack_security_runtime()` after logger setup. That registers:

- Log lines into ReqPack `Logger`
- Diagnostics for security errors
- Stdout passthrough for gateway messages
- Flush sync before exit

## Orchestrator

`Orchestrator` owns `Validator` and `AuditExporter` (`orchestrator.cpp`).

| Command path | Security behavior |
| --- | --- |
| `audit` | Build graph, `validator->audit`, export via `AuditExporter` |
| `sbom` | Graph for inventory (security scan optional via config) |
| `install` / `update` / `ensure` | After planning: `validator->validate`; null graph stops execute |
| `list` / `search` / … | Usually no validator |

`apply_request_security_policy` in `main_dispatch.cpp` enables security for `audit` requests unless `--no-security` overrides.

## Security gateway CLI pattern

When security is enabled and the user runs a **multi-system** install-like command whose **first** system is a configured gateway (default name `security`), ReqPack may rewrite requests (`rewrite_security_gateway_package_requests` in `orchestrator_request_prep.cpp`):

```bash
rqp install security apt npm pip
```

Can collapse into a single gateway request whose packages list ecosystem or provider names, then `SecurityGatewayService::executeGatewayRequest` syncs backends before ordinary packages install.

Rules (simplified):

- First request targets gateway system, empty packages, no local target.
- Following requests are one package name per system (plugin id), same action.
- Each follow-up system must expose plugin security metadata.

## Executor gateway dispatch

`Executor` treats gateway systems like plugins (`securityGateway.isGatewaySystem`). Mutating actions call `executeGatewayRequest` instead of a normal package manager. Findings surface as diagnostics (`executor_dispatch.cpp`).

## Export layer

Findings formatting (table, JSON, SARIF, CycloneDX VEX) lives in **ReqPack-Core** `core/export/audit_exporter*`. The library only produces `ValidationFinding` vectors.

## Tests split

| Location | What |
| --- | --- |
| `reqpack-security-core/tests/unit/` | Matcher, sync, policy, gateway |
| `ReqPack-Core/tests/unit/core/security/security_bridge_tests.cpp` | Config mapping into `SecuritySettings` |

## Embedding another host

1. Link `reqpack_security_core`.
2. Implement `PluginMetadataProvider` (or pass `nullptr` and rely on config maps only).
3. Fill `SecuritySettings` and optional callbacks (`security_log.h`).
4. Call `Validator::validate` or `audit` on your planned graph.

See README in the code repo for a minimal C++ snippet.

[Prev: Architecture](Architecture) | [Up: Home](Home) | [Next: Vulnerability-Data-and-Storage](Vulnerability-Data-and-Storage)
