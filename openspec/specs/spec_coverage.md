# Spec Coverage Report

Date: 2026-12-22
Specs scanned: `openspec/specs/usb-mass-storage/spec.md`
Code scanned: `plugin/` (`USBMassStorage.*`, `USBMassStorageImplementation.*`, `Module.*`)

## Total Score: 86.5 / 100 (previous run: 58.6)

| Category | Weight | Previous | Score |
| :-- | --: | --: | --: |
| Code to Spec Coverage | 40 | 28.6 | 40.0 |
| Architecture HLA Specification | 10 | 6.0 | 10.0 |
| Performance Specification | 10 | 0.0 | 4.0 |
| External Interface Specification | 10 | 7.0 | 9.5 |
| Security Specification | 10 | 6.5 | 9.5 |
| Versioning & Compatibility Specification | 10 | 4.0 | 6.0 |
| Conformance Testing Automation and Validation | 10 | 6.5 | 7.5 |

## Code to Spec Coverage (40.0 / 40)

| Sub-criterion | Weight | Result | Score |
| :-- | --: | :-- | --: |
| Reference Coverage | 20 | 39 of 39 methods (100%) | 20.0 |
| Spec Existence | 10 | 1 of 1 specs exist (100%) | 10.0 |
| Spec Completeness | 5 | 1 of 1 specs have Overview, Description and Requirements | 5.0 |
| No Orphaned Code | 5 | 39 of 39 methods covered (100%) | 5.0 |

- Method inventory: 11 in `USBMassStorage.cpp`, 18 in `USBMassStorageImplementation.cpp`, and 10 inline in headers.
- All 39 methods are listed by name in `## Covered Code`, including the 10 inline header methods that were previously only covered at class level.
- No `// Spec: <spec_name>` comments exist in code, so there is no supplementary coverage.

## Architecture HLA Specification (10.0 / 10)

| Sub-criterion | Score | Note |
| :-- | --: | :-- |
| Presence of HLA Spec | 3 | `## Architecture / Design` |
| Clarity of Diagrams | 3 | ASCII component and data-flow diagram |
| Component/Module Mapping | 2 | Component table covers the front plugin, notification handler, implementation, USBDevice adapter, `Job` and configuration |
| Traceability to Code | 2 | Each component row names its source files |

## Performance Specification (4.0 / 10)

| Sub-criterion | Score | Note |
| :-- | --: | :-- |
| Presence | 3 | `## Performance` lists the 5000 ms activation timeout and the asynchronous and synchronous paths |
| Metrics | 1 | Only the activation timeout is measurable; no latency, throughput or resource targets exist |
| Test coverage | 0 | No performance tests |
| Results | 0 | None |

## External Interface Specification (9.5 / 10)

| Sub-criterion | Score | Note |
| :-- | --: | :-- |
| Presence | 3 | Method and notification requirements plus `## External Interfaces` |
| Inputs/Outputs | 3 | Data type table and a per-method input, output and error table |
| Documentation Completeness | 1.5 | Mismatches with `USBMassStorage.md` are still open |
| Validation/Examples | 2 | JSON-RPC examples for two methods and one notification, plus L1 and L2 tests |

## Security Specification (9.5 / 10)

| Sub-criterion | Score | Note |
| :-- | --: | :-- |
| Presence | 3 | `## Security` |
| Threat Model/Analysis | 2.5 | Four threats with mitigations and residual risks; no formal STRIDE-style analysis |
| Security Requirements | 2 | Mount restriction requirement with a scenario, plus the mitigations table |
| Validation/Testing | 2 | `USBMountSecurityTest` checks each mount flag |

## Versioning & Compatibility Specification (6.0 / 10)

| Sub-criterion | Score | Note |
| :-- | --: | :-- |
| Presence | 3 | `## Versioning & Compatibility` |
| Scheme Defined | 3 | MAJOR.MINOR.PATCH from `API_VERSION_NUMBER_*`, current 1.0.0 |
| Backward/Forward Compatibility | 0 | Compatibility surface and dependencies are listed, but no guarantees are defined |
| Migration/Upgrade Path | 0 | None defined |

## Conformance Testing Automation and Validation (7.5 / 10)

| Sub-criterion | Score | Note |
| :-- | --: | :-- |
| Presence | 3 | L1 (`test_USBMassStorage.cpp`) and L2 (`UsbMassStorage_L2Test.cpp`) tests |
| Test Coverage | 2.5 | Requirement-to-test table added; boot-time mounting, subscription management and deactivation have no dedicated test |
| Test Documentation | 2 | `Tests/README.md` is referenced and the pass criterion is stated |
| Validation Results | 0 | No results are tracked in the repo, and `build_tools_workflows/` is empty |

## Missing / Mismatched Specs

- No code references a missing spec.
- `Tests/L1Tests/tests/test_UtilsFile.cpp` is not referenced by the spec.

## Orphaned Code

None. Declared but never defined, so not counted: `USBMassStorageImplementation::instance`, `USBMassStorageImplementation::GetFileSystemType` (recorded in the spec's Open Queries).

## Remaining Gaps

1. Compatibility guarantees and migration path need a policy decision (up to +4).
2. Performance targets and tests need a policy decision (up to +6).
3. Add tests for boot-time mounting, subscription management and deactivation, and track CI results (up to +2.5).
4. Resolve the Open Queries on callsign, `deviceinfo` and `onDeviceUnmounted` naming (+0.5 on External Interface).
5. Remove or implement the undefined declarations `instance` and `GetFileSystemType`.
