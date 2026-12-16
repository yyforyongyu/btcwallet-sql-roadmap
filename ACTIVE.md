# Active Tasks

Claim early, own the development, and ship; archive finished tasks and remove
them here. Dependencies set merge order; stacked PRs are encouraged.

## Active Tasks

All open Phase 4 tasks—every open numbered task in the roadmap—appear across
the three tables below, including stacked work with open dependencies.

<!-- The Task headers end in non-breaking spaces so GitHub keeps "Task NNN"
on one line in narrow layouts. Keep them when editing a header. -->

### Bug and Gap Fixes

Bug fixes, gap fixes, features, and supporting design contracts.

| Task             | Description | Type | Phase / track | Claimant | PR |
| --- | --- | --- | --- | --- | --- |
| [Task 358][t358] | Make Manager creation cancellable | Gap fix | 4 | Abdullahi | [#1607][pr1607] |
| [Task 398][t398] | Validate semantic account recovery targets synchronously | Gap fix | 4 | Abdullahi | [#1671][pr1671] |
| [Task 426][t426] | Validate SQL tx output amounts on ingestion | Bug fix | 4 | Abdullahi | [#1670][pr1670] |
| [Task 493][t493] | Distinguish unknown transaction fees from known zero fees | Feature | 4 | — | — |
| [Task 494][t494] | Decode P2WSH multisig counts up to 20 in PSBT auth | Bug fix | 4 | — | — |
| [Task 495][t495] | Design safe GC for retained failed transactions | Design | 4 | — | — |
| [Task 496][t496] | Design wallet ChainNotifier and ChainReader contract | Design | 4 | YY | — |
| [Task 505][t505] | Remove imported watch-only accounts | Feature | 4 | — | — |

### Migration

Legacy bbolt and SQL walletdb to native SQL migration work.

| Task             | Description | Type | Phase / track | Claimant | PR |
| --- | --- | --- | --- | --- | --- |
| [Task 335][t335] | Validate an immutable bbolt wallet source | Migration | 4 | — | — |
| [Task 373][t373] | Extract legacy wallet, account, and secret state | Migration | 4 | — | — |
| [Task 374][t374] | Extract legacy transaction and sync state | Migration | 4 | — | — |
| [Task 375][t375] | Import one legacy snapshot into SQLite | Migration | 4 | — | — |
| [Task 376][t376] | Convert a legacy wallet through Manager.Create | Migration | 4 | — | — |
| [Task 473][t473] | Extract legacy address and script state | Migration | 4 | — | — |
| [Task 476][t476] | Read legacy SQL walletdb sources | Migration | 4 | — | — |
| [Task 477][t477] | Import a legacy snapshot into PostgreSQL | Migration | 4 | — | — |
| [Task 485][t485] | Convert legacy SQL wallets through Manager | Migration | 4 | — | — |

### Benchmarks

SQLite and PostgreSQL performance benchmarks against kvdb baselines.

| Task             | Description | Type | Phase / track | Claimant | PR |
| --- | --- | --- | --- | --- | --- |
| [Task 497][t497] | Measure Broadcast performance | Benchmark | 4 | YY | [#1609][pr1609] |
| [Task 498][t498] | Measure NewAddress and AllocateNextKey performance | Benchmark | 4 | YY | [#1609][pr1609] |
| [Task 499][t499] | Measure LeaseOutput and ReleaseOutput performance | Benchmark | 4 | YY | [#1609][pr1609] |
| [Task 500][t500] | Measure CreateTransaction and FundPsbt performance | Benchmark | 4 | YY | [#1609][pr1609] |
| [Task 501][t501] | Measure Signer and SignPsbt performance | Benchmark | 4 | YY | — |
| [Task 502][t502] | Measure LabelTx and DeleteUnconfirmedTx performance | Benchmark | 4 | YY | [#1609][pr1609] |
| [Task 503][t503] | Measure ScriptForOutput performance | Benchmark | 4 | YY | — |
| [Task 504][t504] | Measure NewAccount and ImportAccount performance | Benchmark | 4 | YY | [#1609][pr1609] |
| [Task 506][t506] | Measure ListLeasedOutputs performance | Benchmark | 4 | YY | — |

[t335]: tasks/335-kvdb-to-sql-migration.md
[t358]: tasks/358-contextual-manager-operations.md
[t373]: tasks/373-extract-legacy-account-address-state.md
[t374]: tasks/374-extract-legacy-transaction-sync-state.md
[t375]: tasks/375-import-legacy-snapshot-sqlite.md
[t376]: tasks/376-orchestrate-legacy-conversion.md
[t398]: tasks/398-semantic-account-recovery-targets.md
[t426]: tasks/426-sql-transaction-output-aggregates.md
[t473]: tasks/473-extract-legacy-address-script-state.md
[t476]: tasks/476-read-legacy-sql-walletdb-source.md
[t477]: tasks/477-import-legacy-snapshot-postgres.md
[t485]: tasks/485-convert-legacy-sql-wallets-through-manager.md
[t493]: tasks/493-distinguish-unknown-transaction-fees.md
[t494]: tasks/494-psbt-auth-decode-multisig-up-to-20.md
[t495]: tasks/495-design-retained-failed-tx-gc.md
[t496]: tasks/496-design-wallet-chain-notifier-reader.md
[t497]: tasks/497-broadcast-benchmark.md
[t498]: tasks/498-address-allocation-benchmark.md
[t499]: tasks/499-utxo-lease-benchmark.md
[t500]: tasks/500-tx-authoring-psbt-funding-benchmark.md
[t501]: tasks/501-vault-signer-psbt-signing-benchmark.md
[t502]: tasks/502-tx-writer-benchmark.md
[t503]: tasks/503-script-for-output-benchmark.md
[t504]: tasks/504-account-creation-import-benchmark.md
[t505]: tasks/505-remove-imported-watch-only-accounts.md
[t506]: tasks/506-list-leased-outputs-benchmark.md

[pr1607]: https://github.com/btcsuite/btcwallet/pull/1607
[pr1609]: https://github.com/btcsuite/btcwallet/pull/1609
[pr1671]: https://github.com/btcsuite/btcwallet/pull/1671
[pr1670]: https://github.com/btcsuite/btcwallet/pull/1670
