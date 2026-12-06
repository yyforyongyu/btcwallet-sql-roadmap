# Task 503 — measure ScriptForOutput performance

Component: **wallet AddressManager benchmarks**.

Type: **Benchmark**.

Dependencies: **None**.

## Rationale

`BenchmarkScriptForOutputAPI` already compares legacy and maintained kvdb
`AddressManager.ScriptForOutput` across Vault-routed output script resolution,
whereas `wallet/bench` lacks SQLite and PostgreSQL measurements for this
read-only signing-preparation path.

## Details

- Follow the [scoped benchmark exception][backend-rule],
  `wallet/bench/AGENTS.md`, and
  `docs/developer/benchmark/{methodology,reproducibility,template}.md`.
  Reuse the SQL fixtures delivered by [PR #1448][pr1448], put new SQL
  benchmarks in `wallet/bench`, and keep `wallet/bench` free of kvdb or legacy
  compile-time dependencies.
- Reuse `BenchmarkScriptForOutputAPI`
  (`wallet/address_manager_benchmark_test.go:753`) in the comparison suite for
  legacy and maintained kvdb baselines across matching workloads.
- Seed once with matched accounts, address/script types (including imported or
  derived script templates resolved through Vault), and owned outputs, then
  repeatedly invoke `ScriptForOutput` on known owned outputs with matched timing
  boundaries excluding setup and teardown.
- Leave script-resolution correctness assertions to unit/integration tests; fail
  immediately on setup or `ScriptForOutput` errors.
- Start with the smallest dataset and one selected case: build the code, run
  relevant tests, smoke-run that case, and obtain explicit user approval before
  full datasets, all cases, or full profile captures.
- Collect separate unprofiled timing runs (`ns/op`, `B/op`, `allocs/op`) and
  separate CPU/memory `pprof` captures in a common Docker environment, adding
  `docs/developer/benchmark/script_for_output.md` following `template.md`
  (`Summary`, `Benchmark Results` with ratio symbols, `Notes`, plus shared
  tables in `methodology.md` and `reproducibility.md`).
- Exclude production changes, performance tuning, concurrency benchmarks,
  fixture-correctness tests, and custom reporting frameworks.

## Suggested fix

Reuse `BenchmarkScriptForOutputAPI`'s representative workload parameters in
`wallet/bench` with SQLite and PostgreSQL fixtures seeded via `Manager`,
measuring only `ScriptForOutput` after untimed setup.

## Verification

- Build, run relevant tests, and smoke-run the smallest `ScriptForOutput` case
  before seeking explicit user approval for full datasets and profiles.
- After approval, run all four implementations in the common Docker
  environment and retain separate CPU/memory `pprof` profiles.
- Verify `docs/developer/benchmark/script_for_output.md` and shared benchmark
  docs match `template.md`, reproduce from recorded commands, and keep
  `wallet/bench` free of kvdb/legacy dependencies.

## Definition of done

`AddressManager.ScriptForOutput` has focused SQL benchmarks in `wallet/bench`
aligned with `BenchmarkScriptForOutputAPI` baselines, separate CPU/memory
profiles, and a template-compliant `script_for_output.md` record after explicit
user approval, with zero production changes.

[backend-rule]: ../AGENTS.md#scope-rules
[pr1448]: https://github.com/btcsuite/btcwallet/pull/1448
