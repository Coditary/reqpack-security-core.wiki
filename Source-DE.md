# Quellmaterial (Deutsch, Maintainer)

Diese Seite ist **nicht** in der Sidebar. Sie fasst alles zusammen, was beim Pflegen des englischen Wikis und der Security-Architektur relevant ist. Öffentliche Seiten: [Home](Home).

## Repos im Workspace

| Ordner | Rolle |
| --- | --- |
| `reqpack-security-core/` | Diese Bibliothek (`reqpack_security_core`) |
| `ReqPack-Core/` | Bridge, Orchestrator, Executor-Gateway, Audit/SBOM-Export |
| `reqpack/` | CLI, `wire_reqpack_security_runtime()` |
| `reqpack-security-core.wiki/` | Dieses Wiki |

Kette: `reqpack` → `ReqPack-Core` → `reqpack-security-core`.

## Was die Library kann vs. ReqPack

| Thema | Library | ReqPack |
| --- | --- | --- |
| OSV/Snyk/Trivy/GH-Sync | ja | Config/CLI |
| LMDB | ja | Pfade XDG |
| `validate` / `audit` | ja | Orchestrator ruft auf |
| SARIF, Tabellen, Exit-Codes | nein | `audit_exporter`, CLI |
| Registry Script-Hash, Thin-Layer | nein | Registry (verwandt, andere Schicht) |

## Ablauf `validate`

1. `security.enabled`? Sonst Graph unverändert.
2. `prepareSecurityData`: Sync/Gateway je nach `autoFetch`, `osvRefreshMode`, Graph-Ecosystems.
3. `scanGraph`: Matcher pro Package-Knoten.
4. Allow/Ignore-Listen.
5. Disposition: `sync_error` blockiert immer; Schwere/CVSS vs. Threshold; Prompt nur wenn interaktiv.
6. `audit` überspringt Schritt 5, liefert nur Findings.

## Backends (Gateway)

Implementiert: `osv`, `gh-advisory`, `snyk`, `trivy`. Unbekannte Namen: `sync_warning`. Gateway-Logik: `security_gateway_service.cpp`.

## Wichtige Finding-Kinds

`vulnerability`, `sync_error`, `sync_warning`, `unsupported_ecosystem`, `unresolved_version`. Policy: `validator_core.cpp`.

## Gateway-Install in ReqPack

`rqp install security apt npm …` kann zu einem Gateway-Request umgeschrieben werden, wenn erstes System Gateway ist und Folge-Requests nur Plugin-Ids als „Pakete“ liefern (`orchestrator_request_prep.cpp`).

## Config-Schwerpunkte

`enabled`, `autoFetch`, `osvFeedUrl`, `osvDatabasePath`, `osvRefreshMode`, `severityThreshold`, `onUnsafe`, `onUnresolvedVersion`, `strictEcosystemMapping`, `gateways`, `backends`, `osvEcosystemMap`.

## Tests

Unit-Tests nur in `reqpack-security-core/tests/unit/`. Bridge-Mapping in `ReqPack-Core/tests/unit/core/security/`.

## Stil fürs englische Wiki

- Keine Em-Dashes (Unicode `—`); stattdessen Komma, Klammer oder neuer Satz.
- Footer: `[Prev: …] | [Up: Home] | [Next: …]`
- Sidebar nur englische Seiten; diese Datei ausgenommen.

## Englische Seiten (Stand)

Home, Overview, Architecture, Integration-with-ReqPack, Vulnerability-Data-and-Storage, Sync-and-Backends, Security-Gateway, Validator-and-Policy, Finding-Kinds, Plugin-Metadata, Configuration-Reference, Development.

Bei Code-Änderungen zuerst `include/rqp/security/` und zugehörige `tests/unit/` prüfen, dann betroffene Wiki-Seite anpassen.
