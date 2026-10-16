# Finding Kinds

[Prev: Validator-and-Policy](Validator-and-Policy) | [Up: Home](Home) | [Next: Plugin-Metadata](Plugin-Metadata)

`ValidationFinding` fields (`validator_core.h`):

| Field | Meaning |
| --- | --- |
| `id` | Advisory or synthetic id (CVE, GHSA, internal) |
| `kind` | Category below |
| `package` | Graph package context |
| `source` | Backend or subsystem name |
| `severity` | `critical`, `high`, `medium`, `low`, `unassigned` |
| `score` | CVSS-like numeric when known |
| `message` | Human readable detail |

## Kinds reference

| kind | Typical source | User impact |
| --- | --- | --- |
| `vulnerability` | Matcher | Policy and thresholds apply |
| `sync_error` | Sync services, gateway | Always blocks `validate` |
| `sync_warning` | Unknown backend name | Informational; may pair with ecosystem prep failure |
| `unsupported_ecosystem` | Matcher | Blocks only if strict mapping enabled |
| `unresolved_version` | Matcher | Abort or prompt per `onUnresolvedVersion` |

## Severity ranks

Internal ordering for thresholds (`validator_severity_rank`):

`unassigned` (0) < `low` (1) < `medium` (2) < `high` (3) < `critical` (4)

Default `severityThreshold` in config is `critical`, so only critical and blocking kinds stop installs unless you lower the threshold.

## Prompt content

Prompt paths filter vulnerability findings on remove-only graphs or remove actions (`validator_prompt.cpp`) so uninstall plans are not noisy.

[Prev: Validator-and-Policy](Validator-and-Policy) | [Up: Home](Home) | [Next: Plugin-Metadata](Plugin-Metadata)
