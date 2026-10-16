# Plugin Metadata

[Prev: Finding-Kinds](Finding-Kinds) | [Up: Home](Home) | [Next: Configuration-Reference](Configuration-Reference)

Hosts implement `PluginMetadataProvider`. ReqPack's `Registry` returns `PluginSecurityMetadata` for loaded and known plugins.

## PluginSecurityMetadata fields

| Field | Audit / sync use |
| --- | --- |
| `osvEcosystem` | Preferred OSV ecosystem string (for example `npm`, `RPM`, `Maven`) |
| `versionComparator` | How to compare installed vs affected ranges |
| `ecosystemScopes` | Extra ecosystems for sync scope discovery |
| `purlType` | Optional package URL type hint |
| `role` | `package-manager` (default) or `security-provider` for gateway discovery |
| `capabilities` | Trust and policy surface in registry |
| `writeScopes`, `networkScopes`, `privilegeLevel` | Thin-layer and exec policy in ReqPack (not OSV matching) |

## Resolution order for ecosystem

1. Plugin `osvEcosystem` when set
2. `security.osvEcosystemMap[system]`
3. `security.ecosystemMap[system]`

If still empty, matcher emits `unsupported_ecosystem`.

## Security-provider plugins

When `role = security-provider`, the plugin id becomes a gateway name and backend target for sync orchestration. Use when a custom feed or scanner is packaged as a ReqPack plugin.

## Lua plugins

Wrapper plugins should set metadata in registry records and runtime `metadata.json` so registry trust and validator see the same values. See ReqPack extending docs for registry fields (`scriptSha256`, `capabilities`, etc.).

[Prev: Finding-Kinds](Finding-Kinds) | [Up: Home](Home) | [Next: Configuration-Reference](Configuration-Reference)
