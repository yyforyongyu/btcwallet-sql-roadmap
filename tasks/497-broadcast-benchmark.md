# Task 497 — measure Broadcast performance

Component: **wallet TxPublisher benchmarks**.

Type: **Benchmark**.

Dependencies: **None**.

## Rationale

`BenchmarkBroadcastAPI` compares legacy `PublishTransaction` and maintained
Wallet kvdb `TxPublisher.Broadcast`, while existing SQL benchmarks under
`wallet/bench` cover only startup sync and read APIs. `TxPublisher.Broadcast`
has no focused SQLite or PostgreSQL performance measurements against that
kvdb baseline.

## Details

- Follow the [scoped benchmark exception][backend-rule],
  `wallet/bench/AGENTS.md`, and
  `docs/developer/benchmark/{methodology,reproducibility,template}.md`.
  Reuse the SQL fixtures delivered by [PR #1448][pr1448], put new SQL
  benchmarks in `wallet/bench`, and keep `wallet/bench` free of kvdb or legacy
  compile-time dependencies.
- Reuse `BenchmarkBroadcastAPI` (`wallet/tx_publisher_benchmark_test.go:46`)
  for legacy `PublishTransaction` and maintained kvdb baselines in the existing
  comparison suite; the focused SQL suite runs SQLite and PostgreSQL
  independently.
- Match account/scope, UTXO/history size, signed valid tx shape, confirmed vs
  unconfirmed inputs, lock/sync state, and timed completion boundary across
  all four implementations. Use a deterministic stub chain client so network
  RPC latency does not dominate timing.
- Keep setup, database readiness, fixture seeding, per-iteration untimed tx
  or state preparation, and teardown outside timed regions so repeated
  `Broadcast` calls remain valid without distorting steady-state DB size.
- Leave fixture-state and result-content validation to unit/integration tests;
  fail immediately on setup or `Broadcast` errors so failed runs never report
  timing data.
- Start with the smallest dataset and one selected case: build the code, run
  relevant tests, smoke-run that case, and obtain explicit user approval before
  running full datasets, all cases, or full profile captures.
- Collect separate unprofiled timing runs (`ns/op`, `B/op`, `allocs/op`) and
  separate CPU/memory `pprof` captures in a common Docker environment, and add
  one short method record at `docs/developer/benchmark/broadcast.md` matching
  `docs/developer/benchmark/template.md` (`Summary`, `Benchmark Results` with
  ratio symbols, `Notes`, plus shared methodology and run/environment tables
  in `methodology.md` and `reproducibility.md`).
- Exclude production changes, performance tuning, concurrency benchmarks,
  fixture-correctness tests, and custom reporting frameworks.

## Suggested fix

Reuse `BenchmarkBroadcastAPI`'s workload parameters and deterministic stub
chain client in `wallet/bench` using the shared SQL fixtures, keeping tx
preparation and any per-iteration state reset untimed before `Broadcast`.

## Verification

- Build, run relevant tests, and smoke-run the smallest `Broadcast` case
  before requesting explicit user approval for full runs and `pprof` captures.
- After approval, run all four implementations in the common Docker
  environment and retain separate unprofiled runs and CPU/memory `pprof`
  artifacts.
- Verify `docs/developer/benchmark/broadcast.md` and shared benchmark index
  updates match `template.md`, reproduce with exact recorded commands, and keep
  `wallet/bench` free of kvdb/legacy dependencies.

## Definition of done

`TxPublisher.Broadcast` has focused SQLite and PostgreSQL benchmarks in
`wallet/bench` aligned with legacy and maintained kvdb baselines, separate
CPU/memory profiles, and a template-compliant `broadcast.md` record after
explicit user approval, with zero production code changes.

[backend-rule]: ../AGENTS.md#scope-rules
[pr1448]: https://github.com/btcsuite/btcwallet/pull/1448
