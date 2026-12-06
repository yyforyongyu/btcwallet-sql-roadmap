# Task 502 — measure LabelTx and DeleteUnconfirmedTx performance

Component: **wallet TxWriter benchmarks**.

Type: **Benchmark**.

Dependencies: **None**.

## Rationale

`BenchmarkLabelTxAPI` already compares legacy and maintained kvdb
`TxWriter.LabelTx`, while `TxWriter.DeleteUnconfirmedTx` has no kvdb or SQL
comparison benchmark and neither write method has SQLite or PostgreSQL
measurements under `wallet/bench`.

## Details

- Follow the [scoped benchmark exception][backend-rule],
  `wallet/bench/AGENTS.md`, and
  `docs/developer/benchmark/{methodology,reproducibility,template}.md`.
  Reuse the SQL fixtures delivered by [PR #1448][pr1448], put new SQL
  benchmarks in `wallet/bench`, and keep `wallet/bench` free of kvdb or legacy
  compile-time dependencies.
- For `TxWriter.LabelTx`, reuse `BenchmarkLabelTxAPI`
  (`wallet/tx_writer_benchmark_test.go:23`) in the comparison suite for legacy
  and maintained kvdb baselines alongside focused SQLite and PostgreSQL
  benchmarks in `wallet/bench`.
- For `TxWriter.DeleteUnconfirmedTx`, add a matched maintained-kvdb comparison
  benchmark in the comparison suite alongside its focused SQL benchmark in
  `wallet/bench`, using maintained-Wallet kvdb as the percentage baseline.
  Explicitly exclude deprecated `RemoveDescendants` because its signature and
  semantics differ.
- Match account/scope, history depth, unconfirmed tx graph shape, labels, and
  deterministic per-iteration untimed re-seeding for `DeleteUnconfirmedTx` so
  repeated deletions measure steady-state work without shrinking the dataset.
- Leave persistence correctness assertions to unit/integration tests; fail on
  setup or operation errors so failed runs never report timings.
- Start with the smallest dataset and one selected case: build the code, run
  relevant tests, smoke-run that case, and obtain explicit user approval before
  full datasets, all cases, or full profile captures.
- Collect separate unprofiled timing runs (`ns/op`, `B/op`, `allocs/op`) and
  separate CPU/memory `pprof` captures in a common Docker environment, adding
  `docs/developer/benchmark/label_tx.md` and
  `docs/developer/benchmark/delete_unconfirmed_tx.md` following `template.md`
  (`Summary`, `Benchmark Results` with ratio symbols, `Notes`, plus shared
  tables in `methodology.md` and `reproducibility.md`).
- Exclude production changes, performance tuning, concurrency benchmarks,
  fixture-correctness tests, and custom reporting frameworks.

## Suggested fix

Reuse `BenchmarkLabelTxAPI`'s workload for SQLite and PostgreSQL in
`wallet/bench`, and pair a new maintained-kvdb `DeleteUnconfirmedTx` baseline
with a matched SQL benchmark that re-seeds unconfirmed txns outside the timed
section.

## Verification

- Build, run relevant tests, and smoke-run the smallest selected case before
  seeking explicit user approval for full runs and profile captures.
- After approval, run both operations across the matching backends in Docker
  and retain separate CPU/memory `pprof` profiles.
- Verify `label_tx.md`, `delete_unconfirmed_tx.md`, and shared docs match
  `template.md`, reproduce from recorded commands, and keep `wallet/bench` free
  of kvdb/legacy dependencies.

## Definition of done

`TxWriter.LabelTx` and `TxWriter.DeleteUnconfirmedTx` have focused SQL
benchmarks in `wallet/bench`, matched comparison-suite baselines, separate
profiles, and concise method records after explicit user approval, with zero
production changes.

[backend-rule]: ../AGENTS.md#scope-rules
[pr1448]: https://github.com/btcsuite/btcwallet/pull/1448
