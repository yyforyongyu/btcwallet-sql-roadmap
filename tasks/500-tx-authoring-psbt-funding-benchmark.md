# Task 500 — measure CreateTransaction and FundPsbt performance

Component: **wallet TxCreator and PsbtManager benchmarks**.

Type: **Benchmark**.

Dependencies: **None**.

## Rationale

Spend authoring (`TxCreator.CreateTransaction`) and PSBT funding
(`PsbtManager.FundPsbt`) combine UTXO queries, coin selection, change-address
derivation, and lease or unconfirmed-tx writes on hot `lnd` and wallet paths.
Neither operation currently has a kvdb comparison benchmark or a focused
SQLite/PostgreSQL benchmark under `wallet/bench`.

## Details

- Follow the [scoped benchmark exception][backend-rule],
  `wallet/bench/AGENTS.md`, and
  `docs/developer/benchmark/{methodology,reproducibility,template}.md`.
  Reuse the SQL fixtures delivered by [PR #1448][pr1448], put new SQL
  benchmarks in `wallet/bench`, and keep `wallet/bench` free of kvdb or legacy
  compile-time dependencies.
- Add matched comparison benchmarks in the existing kvdb comparison suite for
  both operations (`CreateSimpleTx` legacy + `CreateTransaction` maintained
  kvdb; `FundPsbtDeprecated` legacy + `FundPsbt` maintained kvdb) alongside
  their focused SQLite and PostgreSQL benchmarks in `wallet/bench`.
- Measure persistent authoring and funding matching legacy semantics; explicitly
  exclude `CreateTransaction` dry-run mode and `FundIntent.NoLease` from the
  matched baseline comparison.
- Match account/scope, spendable UTXO count and script mix, fee rate,
  target output counts, change derivation state, and deterministic
  per-iteration UTXO/lease reset outside timed regions so repeated iterations
  see identical spendable state without shrinking the UTXO set.
- Leave coin-selection and packet correctness checks to unit/integration tests;
  fail immediately on setup or API errors so failed iterations are excluded.
- Start with the smallest dataset and one selected case: build, run relevant
  tests, smoke-run that case, and obtain explicit user approval before full
  datasets, all cases, or full profile captures.
- Collect separate unprofiled timing runs (`ns/op`, `B/op`, `allocs/op`) and
  separate CPU/memory `pprof` captures in a common Docker environment, adding
  `docs/developer/benchmark/create_transaction.md` and
  `docs/developer/benchmark/fund_psbt.md` following `template.md` (`Summary`,
  `Benchmark Results` with ratio symbols, `Notes`, plus shared tables in
  `methodology.md` and `reproducibility.md`).
- Exclude production changes, performance tuning, concurrency benchmarks,
  fixture-correctness tests, and custom reporting frameworks.

## Suggested fix

Add matched legacy and maintained-kvdb benchmarks for persistent
`CreateSimpleTx`/`CreateTransaction` and `FundPsbtDeprecated`/`FundPsbt` in the
comparison suite, and reuse identical deterministic spend fixtures in
`wallet/bench` with untimed per-iteration lease/UTXO resets.

## Verification

- Build, run relevant tests, and smoke-run the smallest case before requesting
  explicit user approval for full datasets and profile captures.
- After approval, run all four implementations in Docker and retain separate
  unprofiled results and CPU/memory `pprof` profiles.
- Verify `create_transaction.md`, `fund_psbt.md`, and shared benchmark docs
  match `template.md`, reproduce from recorded commands, and keep
  `wallet/bench` independent of kvdb/legacy code.

## Definition of done

`TxCreator.CreateTransaction` and `PsbtManager.FundPsbt` have matched kvdb
comparison benchmarks, focused SQL benchmarks in `wallet/bench`, separate
CPU/memory profiles, and concise method records after explicit user approval,
with zero production changes.

[backend-rule]: ../AGENTS.md#scope-rules
[pr1448]: https://github.com/btcsuite/btcwallet/pull/1448
