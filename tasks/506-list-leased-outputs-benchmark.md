# Task 506 — measure ListLeasedOutputs performance

Component: **wallet UtxoManager benchmarks**.

Type: **Benchmark**.

Dependencies: **None**.

## Rationale

`BenchmarkListLeasedOutputsAPI` already compares legacy and maintained kvdb
active-lease enumeration, while `wallet/bench` covers `ListUnspent` and
`GetUtxo` for UTXO reads and [Task 499][t499] covers write lease acquisition and
release (`LeaseOutput` and `ReleaseOutput`). Focused SQLite and PostgreSQL
measurements for `UtxoManager.ListLeasedOutputs` remain missing.

## Details

- Follow the [scoped benchmark exception][backend-rule],
  `wallet/bench/AGENTS.md`, and
  `docs/developer/benchmark/{methodology,reproducibility,template}.md`.
  Reuse the SQL fixtures delivered by [PR #1448][pr1448], put new SQL
  benchmarks in `wallet/bench`, and keep `wallet/bench` free of kvdb or legacy
  compile-time dependencies.
- Reuse `BenchmarkListLeasedOutputsAPI`
  (`wallet/utxo_manager_benchmark_test.go:578`) in the comparison suite for
  legacy and maintained kvdb baselines.
- Match account/scope, UTXO counts, active vs expired lease mix, lock IDs,
  expirations, and timed completion boundaries across all four implementations.
  Keep setup, fixture seeding, lease population, and teardown outside timed
  regions.
- Leave fixture and result assertions to unit/integration tests; fail on setup
  or API errors so failed runs never report performance numbers.
- Start with the smallest dataset and one selected case: build, run relevant
  tests, smoke-run that case, and obtain explicit user approval before full
  datasets, all cases, or full profile captures.
- Collect separate unprofiled timing runs (`ns/op`, `B/op`, `allocs/op`) and
  separate CPU/memory `pprof` captures in a common Docker environment, adding
  one short method record at `docs/developer/benchmark/list_leased_outputs.md`
  following `template.md` (`Summary`, `Benchmark Results` with ratio symbols,
  `Notes`, plus shared tables in `methodology.md` and `reproducibility.md`).
- Exclude write lease operations (`LeaseOutput` and `ReleaseOutput`, owned by
  [Task 499][t499]), production changes, performance tuning, concurrency
  benchmarks, fixture-correctness tests, and custom reporting frameworks.

## Suggested fix

Port the existing `BenchmarkListLeasedOutputsAPI` workload parameters from
`wallet/utxo_manager_benchmark_test.go` to shared fixture descriptions in
`wallet/bench`, seeding matched active and expired leases during untimed setup.

## Verification

- Build, run relevant tests, and smoke-run the smallest selected
  `ListLeasedOutputs` case before seeking explicit user approval for full
  datasets and profiles.
- After approval, run `ListLeasedOutputs` across all four implementations in
  Docker and capture separate CPU/memory `pprof` profiles.
- Confirm `list_leased_outputs.md` and shared docs match `template.md`,
  reproduce from recorded commands, and keep `wallet/bench` free of kvdb/legacy
  dependencies.

## Definition of done

`UtxoManager.ListLeasedOutputs` has focused SQL benchmarks in `wallet/bench`
matched to existing kvdb baselines, separate CPU/memory profiles, and a concise
`list_leased_outputs.md` record after user approval, with zero production
changes.

[backend-rule]: ../AGENTS.md#scope-rules
[pr1448]: https://github.com/btcsuite/btcwallet/pull/1448
[t499]: 499-utxo-lease-benchmark.md
