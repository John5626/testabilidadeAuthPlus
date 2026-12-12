# Anonymous research artifact — Flutter authentication testing

Evaluation package for cumulative Flutter authentication test configurations. It contains executable code, tests, protocols, and copies of the collected results.

## Repository structure

| Directory or file | Contents |
| --- | --- |
| `frontend/` | Nominal baseline for the new fault set and S0/S1/S2 tests; separate baseline conformance test |
| `research/estudo_regressoes/` | Protocol, N1–N8 catalog, deviations, scripts, CSV files, logs, patches, restorations, and gate results |
| `research/evidencias/` | Historical F1–F8 matrices and records, kept separate from the new set |
| `research/experimento/frontend-historico/` | Historical baseline with the temporal guard, before the persistence correction |
| `research/experimento/executar_mutacoes.ps1` | Historical F1–F8 mutation runner for the historical baseline, **not** the current nominal baseline |
| `workflow-reference/` | Inspected reference workflow; it was not executed in hosted CI |
| `provenance/` | Hash mapping between private source artifacts and the export; anonymization rules |
| `scripts/` | Local integrity and results verification |
| `outputs/` | Results recomputed from the exported CSV files |

## Verify the results without running Flutter

Requires Python 3.10 or later, with no additional packages. From the repository root:

```powershell
python scripts/verify_artifact.py
python research/estudo_regressoes/scripts/analyze-results.py --tables-only --output-dir outputs/recomputed
```

Expected results: 33 nominal executions (three warm-up runs and 30 measured runs), 11 valid variant–configuration pairings with three repetitions each, one invalid variant (N3), and eight restorations. S0 and S1 detect 2/2 valid applicable variants; S2 detects 7/7, adding N1, N2, N6, N7, and N8. The local gate blocked all seven valid variants. Detection opportunities differ between configurations, so these are **not percentages computed over a common denominator**.

Median external execution times: 9,298 / 9,327.5 / 9,345 ms. Historical results: 8/12 → 12/12 observable effects and 3/8 → 8/8 detected faults. **Do not combine the two fault sets.**

## Run the exported nominal baseline

Environment recorded during data collection: Windows 10.0.26300, Flutter 3.47.0, and Dart 3.13.0. Requires Flutter and access to the dependencies recorded in `pubspec.lock` (or a local dependency cache).

```powershell
cd frontend
flutter pub get
flutter test --no-pub test/studyapp_flow_controller_test.dart test/cotb_authentication_testability_test.dart test/cotb_obsolete_response_conformance_test.dart test/cotb_widget_regression_test.dart --reporter expanded
```

Expected: 27 passing tests. `cotb_persistence_failure_conformance_test.dart` is a separate baseline conformance check and is **not** part of these 27 tests.

## Repeat the campaign in a working copy

Requires PowerShell 7, Flutter/Dart, and Git for `git diff --no-index`; the original Git history is not required. Prepare dependencies in `frontend/` first. The following commands temporarily modify files in the working copy and then restore them. Run them in a disposable copy of the package and use new run identifiers:

```powershell
pwsh -File research/estudo_regressoes/scripts/run-nominal.ps1 -RunId replication-001
pwsh -File research/estudo_regressoes/scripts/run-variants.ps1 -RunId replication-001
pwsh -File research/estudo_regressoes/scripts/run-gate.ps1 -RunId replication-001
python research/estudo_regressoes/scripts/analyze-results.py --run-id replication-001 --tables-only --output-dir outputs/replication-001
```

N3 must remain invalid; do not retroactively correct its transformation. A reproduction may reveal environmental, timing, or classification differences: preserve those differences and document them in an addendum. Do not overwrite the original records in `p1p3-20261103`.

To reproduce the historical campaign, prepare dependencies in `research/experimento/frontend-historico/` and execute from the repository root:

```powershell
pwsh -File research/experimento/executar_mutacoes.ps1 -Worktree ./research/experimento/frontend-historico
```

The historical runner writes to `research/evidencias/mutacoes/`; use a disposable copy to preserve the supplied records. This baseline differs from the nominal baseline used for N1–N8.

## Limitations and provenance

The exported copies were anonymized: paths, product identifiers, private revisions, and example data were replaced. The logo was replaced with a neutral image, and the external font was removed. These changes alter the bytes and may affect presentation and execution time. A passing nominal run of the export, when available, checks the package rather than constituting a new measurement for the paper. For available provenance data, see [source-to-export hash mappings](provenance/source-export-hashes.json). For recorded verification outputs, see [nominal test validation](provenance/validation-nominal.txt), [historical test validation](provenance/validation-historical.txt), and [static analysis validation](provenance/validation-analyze.txt).

Hashes in the CSV files and protocol describe the original collected sources. [`provenance/source-export-hashes.json`](provenance/source-export-hashes.json) distinguishes the original hashes from the exported bytes. No repository-wide `SHA256SUMS` manifest is included in this export. The anonymized protocol is **not byte-for-byte identical** to the originally frozen document.

Shared storage is an in-memory fake. The gate was run locally, and the workflow is a reference only. The evaluation did not use physical devices, native secure storage, real services, hosted CI, or deployment. It does not establish a causal superiority of widget tests or the application's general security.
