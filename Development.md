# Build, Test, and Quality

[Prev: Configuration-Reference](Configuration-Reference) | [Up: Home](Home)

## Build

```bash
cd reqpack-security-core
make build
make test-unit    # ctest -R '^security::'
make qa           # format-check + lint + test + fuzz
```

CMake option `RQP_SECURITY_CORE_BUILD_TESTS=ON` enables Catch2 tests and fuzz targets.

## Fuzz targets

| Target | Input |
| --- | --- |
| `osv_parse_fuzzer` | OSV JSON |
| `snyk_csv_fuzzer` | CSV rows |
| `trivy_helper_fuzzer` | Helper JSON lines |
| `version_compare_fuzzer` | Version range strings |

Seed corpora: `tests/fuzz/corpus/`.

## Local deterministic audit (via ReqPack)

Point ReqPack at a fixture tree:

```bash
rqp audit . --osv-feed ./test-data/osv --osv-db /tmp/reqpack-osv-dev --osv-refresh always
```

Keep databases separate from production XDG paths when developing plugins.

## Changing the library

1. Update implementation under `src/`.
2. Add or extend unit tests in `tests/unit/`.
3. If public API changes, update `include/rqp/security/*.h` and this wiki.
4. Run `make qa` before push.

ReqPack-Core `security_bridge_tests.cpp` should pass when config mapping changes.

## Coverage notes

Coverage excludes some subprocess and network glue; see `tests/coverage_summary.py` in the repo.

[Prev: Configuration-Reference](Configuration-Reference) | [Up: Home](Home)
