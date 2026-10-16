# Security Gateway

[Prev: Sync-and-Backends](Sync-and-Backends) | [Up: Home](Home) | [Next: Validator-and-Policy](Validator-and-Policy)

The gateway layer sits above raw OSV sync. It groups backends, discovers security-provider plugins, and prepares ecosystems before validation or gateway-shaped installs.

## Gateway names

| Source | Name |
| --- | --- |
| Config | Keys in `security.gateways` when non-empty |
| Default | `security.defaultGateway` (default string: `security`) |
| Discovery | Plugins whose metadata `role` is `security-provider` |

`isGatewaySystem(system)` is true when the normalized name appears in that set.

## Backend resolution

`resolveGatewayBackends(gateway)`:

1. If the gateway name matches a discovered security-provider plugin, backends are `{that plugin id}`.
2. Else if `security.gateways` is empty and no providers exist, use `{osv}`.
3. Else if gateways map is empty but providers exist, use all discovered providers.
4. Else read `gateways.<name>.backends` from config.

## ensureEcosystemsReady

Called from:

- `Validator::prepareSecurityData` (ecosystems from graph packages)
- `executeGatewayRequest` (ecosystems from gateway package names)

For each backend and ecosystem it runs the appropriate sync service, aggregates findings, and returns `sync_error` if **no** backend succeeded for a non-empty ecosystem set.

## executeGatewayRequest

Used by ReqPack executor for install-like actions on gateway systems.

- Allowed actions: `INSTALL`, `UPDATE`, `ENSURE`
- Package `name` fields often carry ecosystem identifiers (for example `npm`, `Maven`) resolved through metadata or, for single-backend `gh-advisory`, raw names
- `UPDATE` passes `forceRefresh` into ecosystem prep

## Config example

```lua
security = {
  enabled = true,
  defaultGateway = "security",
  gateways = {
    security = {
      enabled = true,
      backends = { "osv", "gh-advisory" },
    },
  },
  backends = {
    osv = {
      feedUrl = "https://storage.googleapis.com/osv-vulnerabilities",
      refreshMode = "periodic",
      refreshIntervalSeconds = 86400,
    },
    ["gh-advisory"] = {
      refreshMode = "manual",
    },
  },
}
```

[Prev: Sync-and-Backends](Sync-and-Backends) | [Up: Home](Home) | [Next: Validator-and-Policy](Validator-and-Policy)
