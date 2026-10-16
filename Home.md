# ReqPack Security Core Wiki

[Next: Overview](Overview)

Standalone C++ library for vulnerability scanning, advisory sync, install-plan validation, and security gateways. ReqPack (`rqp`) links this library through **ReqPack-Core** (`security_bridge`, orchestrator, audit export).

## What this wiki covers

- Library components and how data flows from sync to validation.
- LMDB storage, OSV and alternate backends, gateway routing.
- `ValidationFinding` kinds, policy, and blocking rules.
- How hosts embed the library (ReqPack is the primary host today).
- Config keys that map into `SecuritySettings` / `SecurityConfig`.

## What lives elsewhere

| Topic | Location |
| --- | --- |
| `rqp audit`, `rqp sbom`, CLI flags, CI exit codes | [ReqPack wiki: Security, Audit, and SBOM](https://github.com/Coditary/ReqPack/wiki/User-Guide-Security-Audit-and-SBOM) |
| Registry trust, thin layer, script hashes | [ReqPack wiki: Data, State, and Trust](https://github.com/Coditary/ReqPack/wiki/Architecture-Data-State-and-Trust) |
| Source code and unit tests | [reqpack-security-core](https://github.com/Coditary/reqpack-security-core) repository |

## Recommended reading order

1. [Overview](Overview)
2. [Architecture](Architecture)
3. [Integration with ReqPack](Integration-with-ReqPack)
4. [Sync and Backends](Sync-and-Backends)
5. [Validator and Policy](Validator-and-Policy)
6. [Configuration Reference](Configuration-Reference)

Maintainer notes in German (full draft, not linked in sidebar): [Source-DE](Source-DE).

[Next: Overview](Overview)
