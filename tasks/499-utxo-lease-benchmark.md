# Task 499 — measure UTXO lease lifecycle performance

Component: **wallet UtxoManager benchmarks**.

Type: **Benchmark**.

Dependencies: **None**.

## Rationale

`BenchmarkLeaseOutputAPI`, `BenchmarkReleaseOutputAPI`, and
`BenchmarkListLeasedOutputsAPI` already compare legacy and maintained kvdb
UTXO lease operations, while `wallet/bench` measures only `ListUnspent` and
`GetUtxo`. Focused SQLite and PostgreSQL measurements for lease acquisition,
release, and listing remain missing.

## Details

- Follow the [scoped benchmark exception][backend-rule],
  `wallet/bench/AGENTS.md`, and
  `docs/developer/benchmark/{methodology,reproducibility,template}.md`.
  Reuse the SQL fixtures delivered by [PR #1448][pr1448], put new SQL
  benchmarks in `wallet/bench`, and keep `wallet/bench` free of kvdb or legacy
  compile-time dependencies.
- Reuse `BenchmarkLeaseOutputAPI`, `BenchmarkReleaseOutputAPI`, and
  `BenchmarkListLeasedOutputsAPI`
  (`wallet/utxo_manager_benchmark_test.go:352,460,578`) in the comparison suite
  for legacy and maintained kvdb baselines across all three operations.
- Match account/scope, UTXO counts, leased vs unleased mix, lock IDs,
  expirations, and timed completion boundaries across all four
  implementations. Keep setup, teardown, and deterministic per-iteration
  lease/release preparation untimed so `LeaseOutput` and `ReleaseOutput` act on
  valid matched outpoints without distorting UTXO or lease table sizes.
- Leave fixture and result assertions to unit/integration tests; fail on setup
  or API errors so failed runs never report performance numbers.
- Start with the smallest dataset and one selected case: build, run relevant
  tests, smoke-run that case, and obtain explicit user approval before full
  datasets, all cases, or full profile captures.
- Collect separate unprofiled timing runs (`ns/op`, `B/op`, `allocs/op`) and
  separate CPU/memory `pprof` captures in a common Docker environment, adding
  three short method records (`docs/developer/benchmark/lease_output.md`,
  `docs/developer/benchmark/release_output.md`, and
  `docs/developer/benchmark/list_leased_outputs.md`) following `template.md`
  (`Summary`, `Benchmark Results` with ratio symbols, `Notes`, plus shared
  tables in `methodology.md` and `reproducibility.md`).
- Exclude production changes, performance tuning, concurrency benchmarks,
  fixture-correctness tests, and custom reporting frameworks.

## Suggested fix

Port the existing UTXO lease workload parameters from
`wallet/utxo_manager_benchmark_test.go` to shared fixture descriptions in
`wallet/bench`, keeping untimed lease/release state toggling separate from timed
calls.

## Verification

- Build, run relevant tests, and smoke-run the smallest selected lease case
  before seeking explicit user approval for full datasets and profiles.
- After approval, run all three operations across all four implementations in
  Docker and capture separate CPU/memory `pprof` profiles.
- Confirm `lease_output.md`, `release_output.md`, `list_leased_outputs.md`,
  and shared docs match `template.md`, reproduce from recorded commands, and
  keep `wallet/bench` free of kvdb/legacy dependencies.

## Definition of done

`LeaseOutput`, `ReleaseOutput`, and `ListLeasedOutputs` have focused SQL
benchmarks in `wallet/bench` matched to existing kvdb baselines, separate
profiles, and three concise method records after user approval, with zero
production changes.

[backend-rule]: ../AGENTS.md#scope-rules
[pr1448]: https://github.com/btcsuite/btcwallet/pull/1448
