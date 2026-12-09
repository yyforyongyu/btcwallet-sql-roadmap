# Active Tasks

Claim early, own the development, and ship; archive finished tasks and remove
them here. Dependencies set merge order; stacked PRs are encouraged.

## Active Tasks

All open tasks in Phases 1, 2A, 2B, and 4 appear here, including stacked work
with open dependencies.

<!-- The Task headers end in non-breaking spaces so GitHub keeps "Task NNN"
on one line in narrow layouts. Keep them when editing a header. -->

| Task             | Description | Type | Phase / track | Claimant | PR |
| --- | --- | --- | --- | --- | --- |
| [Task 497][t497] | Measure Broadcast performance | Benchmark | 2B | YY | — |
| [Task 498][t498] | Measure NewAddress and AllocateNextKey performance | Benchmark | 2B | YY | — |
| [Task 499][t499] | Measure UTXO lease lifecycle performance | Benchmark | 2B | YY | — |
| [Task 500][t500] | Measure CreateTransaction and FundPsbt performance | Benchmark | 2B | YY | — |
| [Task 501][t501] | Measure Signer and SignPsbt performance | Benchmark | 2B | YY | — |
| [Task 502][t502] | Measure LabelTx and DeleteUnconfirmedTx performance | Benchmark | 2B | YY | — |
| [Task 503][t503] | Measure ScriptForOutput performance | Benchmark | 2B | YY | — |
| [Task 504][t504] | Measure NewAccount and ImportAccount performance | Benchmark | 2B | YY | — |
| [Task 397][t397] | Define semantic-account recovery targets | Design | 4 | — | — |
| [Task 398][t398] | Accept semantic account recovery targets | Gap fix | 4 | — | — |
| [Task 411][t411] | Refuse stored unconfirmed children of terminal parents at SQL activation | Bug fix | 4 | — | — |
| [Task 426][t426] | Validate persisted transaction output aggregates | Bug fix | 4 | — | — |
| [Task 457][t457] | Fence process-local Managers | Feature | 4 | — | — |
| [Task 493][t493] | Distinguish unknown transaction fees from known zero fees | Feature | 4 | — | — |
| [Task 494][t494] | Decode P2WSH multisig counts up to 20 in PSBT auth | Bug fix | 4 | — | — |
| [Task 495][t495] | Design safe GC for retained failed transactions | Design | 4 | — | — |
| [Task 496][t496] | Design wallet ChainNotifier and ChainReader contract | Design | 4 | YY | — |
| [Task 505][t505] | Remove imported watch-only accounts | Feature | 4 | — | — |

## Remaining Later-Phase Tasks

All open Phase 3 tasks appear here, including parked claims.

| Task             | Description | Type | Phase / track | Claimant | PR |
| --- | --- | --- | --- | --- | --- |
| [Task 329][t329] | Commit SQL wallet genesis atomically | Bug fix | 3 | Abdullahi | [#1605][pr1605] |
| [Task 335][t335] | Validate an immutable bbolt wallet source | Migration | 3 | — | — |
| [Task 358][t358] | Make Manager creation cancellable | Gap fix | 3 | Abdullahi | [#1607][pr1607] |
| [Task 373][t373] | Extract legacy wallet, account, and secret state | Migration | 3 | — | — |
| [Task 374][t374] | Extract legacy transaction and sync state | Migration | 3 | — | — |
| [Task 375][t375] | Import one legacy snapshot into SQLite | Migration | 3 | — | — |
| [Task 376][t376] | Convert a legacy wallet through Manager.Create | Migration | 3 | — | — |
| [Task 473][t473] | Extract legacy address and script state | Migration | 3 | — | — |
| [Task 476][t476] | Read legacy SQL walletdb sources | Migration | 3 | — | — |
| [Task 477][t477] | Import a legacy snapshot into PostgreSQL | Migration | 3 | — | — |
| [Task 485][t485] | Convert legacy SQL wallets through Manager | Migration | 3 | — | — |

[t329]: tasks/329-atomic-wallet-account-creation.md
[t335]: tasks/335-kvdb-to-sql-migration.md
[t358]: tasks/358-contextual-manager-operations.md
[t373]: tasks/373-extract-legacy-account-address-state.md
[t374]: tasks/374-extract-legacy-transaction-sync-state.md
[t375]: tasks/375-import-legacy-snapshot-sqlite.md
[t376]: tasks/376-orchestrate-legacy-conversion.md
[t397]: tasks/397-semantic-recovery-targets-adr.md
[t398]: tasks/398-semantic-account-recovery-targets.md
[t411]: tasks/411-terminal-parent-rejection.md
[t426]: tasks/426-sql-transaction-output-aggregates.md
[t457]: tasks/457-process-local-manager-lease.md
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

[lnd82]: https://github.com/yyforyongyu/lnd/pull/82
[lnd11652]: https://github.com/lightningnetwork/lnd/pull/11652
[lnd11653]: https://github.com/lightningnetwork/lnd/pull/11653
[lnd11654]: https://github.com/lightningnetwork/lnd/pull/11654
[lnd11657]: https://github.com/lightningnetwork/lnd/pull/11657
[lnd11658]: https://github.com/lightningnetwork/lnd/pull/11658
[lnd11667]: https://github.com/lightningnetwork/lnd/pull/11667

[pr1552]: https://github.com/btcsuite/btcwallet/pull/1552
[pr1605]: https://github.com/btcsuite/btcwallet/pull/1605
[pr1607]: https://github.com/btcsuite/btcwallet/pull/1607
