# Task 504 — measure NewAccount and ImportAccount performance

Component: **wallet AccountManager benchmarks**.

Type: **Benchmark**.

Dependencies: **None**.

## Rationale

`BenchmarkNewAccountAPI` and `BenchmarkImportAccountAPI` compare legacy and
maintained kvdb account creation and extended-key import, whereas `wallet/bench`
measures only account reads (`GetAccount` and `ListAccounts`) and has no SQL
benchmarks for account creation or import.

## Details

- Follow the [scoped benchmark exception][backend-rule],
  `wallet/bench/AGENTS.md`, and
  `docs/developer/benchmark/{methodology,reproducibility,template}.md`.
  Reuse the SQL fixtures delivered by [PR #1448][pr1448], put new SQL
  benchmarks in `wallet/bench`, and keep `wallet/bench` free of kvdb or legacy
  compile-time dependencies.
- Reuse `BenchmarkNewAccountAPI` and `BenchmarkImportAccountAPI`
  (`wallet/account_manager_benchmark_test.go:324,691`) in the comparison suite
  for legacy and maintained kvdb baselines.
- Match initial account counts, scopes, derivation/watch-only import inputs,
  lookahead window sizes, and deterministic per-iteration account names, keys
  or extended public keys, and untimed fixture reset/sizing outside timed
  regions so repeated account creations and imports maintain matched
  steady-state DB scale without timing setup.
- Leave account-creation and import validation assertions to unit/integration
  tests; fail immediately on setup or API errors so failed runs never report
  timings.
- Start with the smallest dataset and one selected case: build the code, run
  relevant tests, smoke-run that case, and obtain explicit user approval before
  full datasets, all cases, or full profile captures.
- Collect separate unprofiled timing runs (`ns/op`, `B/op`, `allocs/op`) and
  separate CPU/memory `pprof` captures in a common Docker environment, adding
  `docs/developer/benchmark/new_account.md` and
  `docs/developer/benchmark/import_account.md` following `template.md`
  (`Summary`, `Benchmark Results` with ratio symbols, `Notes`, plus shared
  tables in `methodology.md` and `reproducibility.md`).
- Exclude production changes, performance tuning, concurrency benchmarks,
  fixture-correctness tests, and custom reporting frameworks.

## Suggested fix

Port the representative `BenchmarkNewAccountAPI` and
`BenchmarkImportAccountAPI` workloads into `wallet/bench` using the shared
SQL fixtures, keeping per-iteration input preparation and steady-state cleanup
outside timed calls.

## Verification

- Build, run relevant tests, and smoke-run the smallest selected case before
  requesting explicit user approval for full datasets and profiles.
- After approval, run both operations across all four implementations in Docker
  and retain separate CPU/memory `pprof` captures.
- Verify `new_account.md`, `import_account.md`, and shared benchmark docs match
  `template.md`, reproduce from recorded commands, and keep `wallet/bench` free
  of kvdb/legacy dependencies.

## Definition of done

`AccountManager.NewAccount` and `ImportAccount` have focused SQL benchmarks in
`wallet/bench` aligned with existing kvdb baselines, separate CPU/memory
profiles, and concise method records after explicit user approval, with zero
production changes.

[backend-rule]: ../AGENTS.md#scope-rules
[pr1448]: https://github.com/btcsuite/btcwallet/pull/1448
