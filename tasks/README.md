# Open task catalog

The next free task number is **507**.

This is a link-only catalog. Each task file owns its scope and dependencies,
[QUEUE.md](../QUEUE.md) owns delivery phases, and
[ACTIVE.md](../ACTIVE.md) owns active tasks, claims, and in-progress PRs.
Grouping here does not create dependency or scheduling authority.

Ad hoc PRs are recorded in [QUEUE.md](../QUEUE.md), not this numbered catalog.
They do not consume task numbers or require task files.

## Consumer adoption


## Creation, Manager, and storage

- [Task 329](329-atomic-wallet-account-creation.md): commit SQL wallet genesis
  atomically.
- [Task 358](358-contextual-manager-operations.md): make Manager creation
  cancellable.
- [Task 457](457-process-local-manager-lease.md): enforce one process-local
  Manager per database.

## Accounts, addresses, and recovery

- [Task 397](397-semantic-recovery-targets-adr.md): define semantic-account
  recovery targets.
- [Task 398](398-semantic-account-recovery-targets.md): validate semantic
  account recovery targets synchronously.
- [Task 505](505-remove-imported-watch-only-accounts.md): remove imported
  watch-only accounts.

## Chain and synchronization

- [Task 496](496-design-wallet-chain-notifier-reader.md): design wallet
  ChainNotifier and ChainReader contract.

## Transactions, UTXOs, and PSBTs

- [Task 411](411-terminal-parent-rejection.md): refuse stored unconfirmed
  children of terminal parents at SQL activation.
- [Task 426](426-sql-transaction-output-aggregates.md): validate persisted
  transaction output aggregates.
- [Task 493](493-distinguish-unknown-transaction-fees.md): distinguish unknown
  transaction fees from known zero fees.
- [Task 494](494-psbt-auth-decode-multisig-up-to-20.md): decode P2WSH multisig
  counts up to 20 in PSBT auth.
- [Task 495](495-design-retained-failed-tx-gc.md): design safe GC for retained
  failed transactions.

## Integration tests

Shared public contracts run on kvdb, SQLite, and PostgreSQL. A task may exclude
a backend only when that backend cannot represent the scenario, and must state
that structural exclusion explicitly.

## Integration-test scenarios


## Secrets and credentials


## Migration

- [Task 335](335-kvdb-to-sql-migration.md): validate an immutable bbolt wallet
  source.
- [Task 373](373-extract-legacy-account-address-state.md): extract legacy
  wallet, account, and secret state.
- [Task 374](374-extract-legacy-transaction-sync-state.md): extract legacy
  transaction and sync state.
- [Task 375](375-import-legacy-snapshot-sqlite.md): import one legacy snapshot
  into SQLite.
- [Task 376](376-orchestrate-legacy-conversion.md): convert a legacy wallet
  through Manager.Create.
- [Task 473](473-extract-legacy-address-script-state.md): extract legacy address
  and script state.
- [Task 476](476-read-legacy-sql-walletdb-source.md): read legacy SQLite and
  PostgreSQL walletdb sources.
- [Task 477](477-import-legacy-snapshot-postgres.md): import a legacy snapshot
  into native PostgreSQL.
- [Task 485](485-convert-legacy-sql-wallets-through-manager.md): convert legacy
  SQL wallets through Manager.

## Benchmarks

Reuse the SQL fixtures delivered by [PR #1448][pr1448]. Each benchmark owns its
data and baseline alignment. Preserve existing kvdb comparisons (and add a
matched kvdb comparison benchmark in the comparison suite when none exists yet)
under the [scoped execution exception](../AGENTS.md#scope-rules), keeping
`wallet/bench` free of kvdb or legacy compile-time dependencies. Correctness
validation belongs to unit/integration tests. Benchmarks retain setup/operation
error checks and matching workloads and timing boundaries.
Start with the smallest dataset and one selected case: build the code, run
relevant tests, and smoke-run that case. Present the code and results for user
approval before running full datasets, all cases, or full profile captures;
proceed only after explicit approval.
Keep one short file per method under btcwallet's `docs/developer/benchmark/`
following `docs/developer/benchmark/template.md` and `wallet/bench/AGENTS.md`
(compare [Task 471](../archive/tasks/471-three-backend-list-unspent-benchmark.md#benchmark-record)):
`Summary`, `Benchmark Results` (`ns/op`, `B/op`, `allocs/op` with ratio symbols
against legacy kvdb, or against maintained-Wallet kvdb when no legacy
counterpart exists), and `Notes`, plus shared methodology, Docker environment,
data, and command/reproducibility tables in `methodology.md` and
`reproducibility.md`.
New SQL benchmarks live in `wallet/bench`; all compared cases run in a common
Docker environment with separate CPU/memory pprof captures. No CPU time/RSS
reporting or new reporting framework is required.

- [Task 497](497-broadcast-benchmark.md): measure Broadcast performance.
- [Task 498](498-address-allocation-benchmark.md): measure NewAddress and
  AllocateNextKey performance.
- [Task 499](499-utxo-lease-benchmark.md): measure LeaseOutput and
  ReleaseOutput performance.
- [Task 500](500-tx-authoring-psbt-funding-benchmark.md): measure
  CreateTransaction and FundPsbt performance.
- [Task 501](501-vault-signer-psbt-signing-benchmark.md): measure Signer and
  SignPsbt performance.
- [Task 502](502-tx-writer-benchmark.md): measure LabelTx and
  DeleteUnconfirmedTx performance.
- [Task 503](503-script-for-output-benchmark.md): measure ScriptForOutput
  performance.
- [Task 504](504-account-creation-import-benchmark.md): measure NewAccount and
  ImportAccount performance.
- [Task 506](506-list-leased-outputs-benchmark.md): measure ListLeasedOutputs
  performance.

[pr1448]: https://github.com/btcsuite/btcwallet/pull/1448
