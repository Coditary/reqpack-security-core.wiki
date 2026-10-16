# Validator and Policy

[Prev: Security-Gateway](Security-Gateway) | [Up: Home](Home) | [Next: Finding-Kinds](Finding-Kinds)

## ValidationPolicy

Built from `SecuritySettings` via `validator_policy_from_config`:

| Field | Config source |
| --- | --- |
| `promptOnUnsafe` | `security.promptOnUnsafe` or `onUnsafe = prompt` |
| `abortThreshold` | `security.severityThreshold` |
| `abortScoreThreshold` | `security.scoreThreshold` |
| `unresolvedVersionAction` | `security.onUnresolvedVersion` |
| `strictEcosystemMapping` | `security.strictEcosystemMapping` |
| `generateReport` | `reports.enabled` |

## Blocking vs threshold

`validator_is_blocking_finding` (always blocks validate when true):

| Kind | Blocks when |
| --- | --- |
| `sync_error` | Always |
| `unsupported_ecosystem` | `strictEcosystemMapping = true` |
| `unresolved_version` | `onUnresolvedVersion = abort` |

`validator_findings_exceed_threshold` also returns true when:

- Any blocking finding matches above, or
- Finding severity rank is at or above `severityThreshold`, or
- Finding `score >= scoreThreshold` when threshold is greater than zero

## Disposition

After findings are filtered by allow/ignore lists:

1. If threshold exceeded: **Prompt** when `promptOnUnsafe`, else **Abort**
2. Else if unresolved-version prompt policy matches: **Prompt**
3. Else if `promptOnUnsafe` and there are findings: **Prompt**
4. Else **Continue**

`validate` returns null graph on Abort or when the user declines a prompt. Non-interactive hosts abort prompts (`validator_prompt.cpp`).

## Audit vs validate

`audit` skips disposition and never prompts. ReqPack uses it for `rqp audit` and applies CI exit codes in the CLI layer.

## Allow and ignore lists

`ignoreVulnerabilityIds` drops findings with matching `id`. `allowVulnerabilityIds` drops findings (treat as accepted risk). Applied after scan, before disposition.

## Matcher order

Documented in ReqPack user guide, repeated here for library readers:

1. Resolve ecosystem (plugin `osvEcosystem`, then config maps)
2. Load version comparator from plugin metadata
3. Emit `unresolved_version` when version missing
4. Query LMDB for ecosystem + package name
5. Merge overlay advisories
6. Filter withdrawn unless configured
7. Emit `vulnerability` findings for matches

[Prev: Security-Gateway](Security-Gateway) | [Up: Home](Home) | [Next: Finding-Kinds](Finding-Kinds)
