# Task 420 — measure transaction-read performance

Component: **wallet TxReader benchmarks**.

Type: **Benchmark**.

Dependencies: **None**.

## Rationale

GetTx and ListTxns measure point and range reads over transaction history.
Preserve their existing legacy/new kvdb comparisons and reuse selected cases
for SQL. Existing growth labels alone do not establish matching history or
transaction complexity.

## Details

- Follow the [scoped benchmark exception][backend-rule]. Reuse the SQL
  fixtures from [PR #1448][pr1448].
- Put new SQL benchmarks in `wallet/bench` and use public `wallet` APIs.
  Run all four implementations in a common Docker environment.
- Start with the smallest dataset and one selected case. Build the code, run
  relevant tests, and smoke-run that case. Present the code and results for
  user approval; run full datasets, all cases, and full profile captures only
  after explicit approval.
- Measure each method separately with one representative existing workload.
  Match actual persisted history count, account/address state, input/output
  shape, confirmed/unmined mix, point selection, and ListTxns filters.
  Include the whole seeded history in the list request.
  A few explicit sizes may vary history count alone, keeping complexity fixed.
- Seed once per case, then repeatedly call the selected method
  on the same active Wallet. Do not reopen or reset between reads.
- Leave fixture-state and result-content validation to unit/integration
  tests. Fail on setup or operation errors.
- Use the same timing boundaries for a fair comparison in both suites.
  Exclude Docker/environment setup, database startup/readiness, initial
  connections, schema/data creation, and teardown; normal API database I/O
  remains measured. Keep any selected baseline alignment local.
- Capture separate CPU and memory `pprof` profiles under Task 471's profile
  rules; exclude preparation and teardown and keep profiling out of timing runs.
- Add one short file per method under btcwallet's `docs/developer/benchmark/`:
  start with the method title and succinct description of how it is run, then
  `### Benchmark Results`, `### Data`, and `### Commands`, in that order, as in
  [Task 471's example][t471]. Include method/commit SHA(s),
  methodology/Docker environment, a data table, and one
  unprofiled ns/op, B/op, allocs/op results table. Include
  legacy kvdb, modern kvdb, PostgreSQL, and SQLite, with percentage changes
  against legacy kvdb. Reuse the existing suite's kvdb measurements;
  record profile locations and exact benchmark/capture/analysis commands,
  including Docker invocation and working directories. No CPU time/RSS
  reporting or new profiling/reporting framework is required.
- Exclude cold/warm modes, broad legacy cleanup, labels, writes,
  invalidation, concurrency, tuning, and production changes.

## Suggested fix

Reuse selected serial `BenchmarkGetTxAPI` and `BenchmarkListTxnsAPI` workloads
with focused SQL loops, preserving both existing kvdb measurements. Keep any
alignment local to the selected cases and their actual data and requests;
concurrent variants and unrelated benchmarks remain out of scope.

## Verification

- After user approval, run each selected SQL method/case and record performance
  against separately obtained existing kvdb measurements using the documented
  workload.
- Confirm only the selected operation is timed, each result names its workload,
  and every fixture is cleaned up.
- Verify environment and database setup are untimed in both suites and the
  method records include the data table, one results table with percentage
  changes, and usable CPU/memory profiles captured separately in Docker.
- Reproduce the recorded benchmark and profile runs using `Commands`.

## Definition of done

Both public transaction reads have focused SQL measurements matched to
selected existing workloads, with short records under
`docs/developer/benchmark/`, CPU/memory profiles, preserved kvdb comparisons,
and no production changes.

[backend-rule]: ../AGENTS.md#scope-rules
[t471]: ../archive/tasks/471-three-backend-list-unspent-benchmark.md
[pr1448]: https://github.com/btcsuite/btcwallet/pull/1448
