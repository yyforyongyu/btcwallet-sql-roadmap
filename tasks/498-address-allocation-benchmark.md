# Task 498 — measure NewAddress and AllocateNextKey performance

Component: **wallet AddressManager benchmarks**.

Type: **Benchmark**.

Dependencies: **None**.

## Rationale

`BenchmarkNewAddressUsedRotationAPI` and `BenchmarkNewAddressAPI` compare legacy
and maintained kvdb `NewAddress`, whereas `AddressManager.AllocateNextKey` has
no kvdb or SQL comparison benchmark and neither write path is measured on
SQLite or PostgreSQL under `wallet/bench`.

## Details

- Follow the [scoped benchmark exception][backend-rule],
  `wallet/bench/AGENTS.md`, and
  `docs/developer/benchmark/{methodology,reproducibility,template}.md`.
  Reuse the SQL fixtures delivered by [PR #1448][pr1448], put new SQL
  benchmarks in `wallet/bench`, and keep `wallet/bench` free of kvdb or legacy
  compile-time dependencies.
- For `AddressManager.NewAddress`, reuse existing
  `BenchmarkNewAddressUsedRotationAPI` and `BenchmarkNewAddressAPI`
  (`wallet/address_manager_benchmark_test.go:299,405`) in the comparison suite
  for legacy and maintained kvdb baselines.
- For `AddressManager.AllocateNextKey`, add a matched maintained-kvdb comparison
  benchmark in the existing comparison suite alongside its focused SQL
  benchmark in `wallet/bench`, using maintained-Wallet kvdb as the percentage
  baseline (no legacy `AllocateNextKey` counterpart exists).
- Match account/scope, key-pool depth, address/script types, lookahead state,
  and deterministic per-iteration derivation/reset handling outside timed
  regions so sequential allocation remains valid without distorting DB scale.
- Leave correctness assertions to unit/integration tests; fail immediately on
  setup or operation errors so failed runs never report timing data.
- Start with the smallest dataset and one selected case: build, run relevant
  tests, smoke-run that case, and obtain explicit user approval before full
  datasets, all cases, or full profile captures.
- Collect separate unprofiled timing runs (`ns/op`, `B/op`, `allocs/op`) and
  separate CPU/memory `pprof` captures in a common Docker environment, adding
  two concise method records (`docs/developer/benchmark/new_address.md` and
  `docs/developer/benchmark/allocate_next_key.md`) following `template.md`
  (`Summary`, `Benchmark Results` with ratio symbols, `Notes`, plus shared
  tables in `methodology.md` and `reproducibility.md`).
- Exclude production changes, performance tuning, concurrency benchmarks,
  fixture-correctness tests, and custom reporting frameworks.

## Suggested fix

Reuse existing `NewAddress` workloads for SQLite and PostgreSQL in
`wallet/bench`, and pair a new maintained-kvdb `AllocateNextKey` case in the
comparison suite with a matched SQL loop using untimed per-iteration resets.

## Verification

- Build, run relevant tests, and smoke-run the smallest selected case before
  requesting explicit user approval for full measurements and profiles.
- After approval, run all backends in the common Docker environment and retain
  separate unprofiled runs and CPU/memory `pprof` captures.
- Verify `new_address.md`, `allocate_next_key.md`, and shared benchmark docs
  match `template.md`, reproduce with recorded commands, and keep
  `wallet/bench` independent of kvdb.

## Definition of done

`AddressManager.NewAddress` and `AllocateNextKey` have focused SQL benchmarks
in `wallet/bench`, matched comparison-suite baselines (including a new
maintained-kvdb `AllocateNextKey` baseline), separate profiles, and short
method records after explicit user approval, with zero production changes.

[backend-rule]: ../AGENTS.md#scope-rules
[pr1448]: https://github.com/btcsuite/btcwallet/pull/1448
