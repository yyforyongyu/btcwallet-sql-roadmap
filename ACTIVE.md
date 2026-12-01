# Active Tasks

Claim early, own the development, and ship; archive finished tasks and remove
them here. Dependencies set merge order; stacked PRs are encouraged.

## Active Tasks

All open tasks in Phases 1, 2A, 2B, and 4 and the Hardening track appear here,
including stacked work with open dependencies.

| Task | Description | Type | Phase / track | Claimant | PR |
| --- | --- | --- | --- | --- | --- |
| [Task 470][t470] | Complete lnd Wallet runtime parity | Gap fix | 2A | YY | Preparation [lnd #11652][lnd11652], [#11653][lnd11653], [#11654][lnd11654], [#11657][lnd11657], [#11658][lnd11658], [#11666][lnd11666], [#11667][lnd11667] → runtime parity [yyforyongyu/lnd #82][lnd82] |
| [Task 417][t417] | Benchmark startup synchronization | Benchmark | 2B | YY | [#1455][pr1455] |
| [Task 419][t419] | Benchmark address reads | Benchmark | 2B | YY | [#1433][pr1433] |
| [Task 420][t420] | Benchmark transaction reads | Benchmark | 2B | YY | [#1433][pr1433] |
| [Task 449][t449] | Test multi-wallet SQL isolation | Test | 2B | YY | — |
| [Task 471][t471] | Benchmark ListUnspent across backends | Benchmark | 2B | YY | [#1448][pr1448] (merged setup), [#1433][pr1433] (open ListUnspent measurement) |
| [Task 472][t472] | Test isolated wallet rescans | Test | 2B | YY | — (related production draft: [#1552][pr1552]) |
| [Task 490][t490] | Benchmark GetUtxo | Benchmark | 2B | YY | [#1433][pr1433] |
| [Task 491][t491] | Benchmark GetAccount with balances | Benchmark | 2B | YY | [#1433][pr1433] |
| [Task 492][t492] | Benchmark ListAccounts with balances | Benchmark | 2B | YY | [#1433][pr1433] |
| [Task 397][t397] | Define semantic-account recovery targets | Design | 4 | YY | — |
| [Task 398][t398] | Accept semantic account recovery targets | Gap fix | 4 | YY | — |
| [Task 411][t411] | Refuse stored unconfirmed children of terminal parents at SQL activation | Bug fix | 4 | — | — |
| [Task 426][t426] | Validate persisted transaction output aggregates | Bug fix | 4 | — | — |
| [Task 493][t493] | Distinguish unknown transaction fees from known zero fees | Feature | 4 | — | — |
| [Task 382][t382] | Move account derivation into the Vault | Refactor | Hardening | Gustavo | [#1560][pr1560] |
| [Task 385][t385] | Isolate UnsafeSigner key extraction | Refactor | Hardening | Gustavo | [#1558][pr1558] |
| [Task 457][t457] | Fence process-local Managers | Feature | Hardening | YY | — |
| [Task 460][t460] | Make sequential account allocation invalid-child safe | Bug fix | Hardening | — | — |

## Remaining Later-Phase Tasks

All open Phase 3 tasks appear here, including parked claims.

| Task | Description | Type | Phase / track | Claimant | PR |
| --- | --- | --- | --- | --- | --- |
| [Task 329][t329] | Commit SQL wallet genesis atomically | Bug fix | 3 | YY | — |
| [Task 335][t335] | Validate an immutable bbolt wallet source | Migration | 3 | — | — |
| [Task 358][t358] | Make Manager creation cancellable | Gap fix | 3 | — | — |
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
[t382]: tasks/382-vault-account-derivation.md
[t385]: tasks/385-unsafe-signer-key-extraction.md
[t397]: tasks/397-semantic-recovery-targets-adr.md
[t398]: tasks/398-semantic-account-recovery-targets.md
[t411]: tasks/411-terminal-parent-rejection.md
[t417]: tasks/417-start-to-synced-benchmark.md
[t419]: tasks/419-address-read-benchmark.md
[t420]: tasks/420-transaction-read-benchmark.md
[t426]: tasks/426-sql-transaction-output-aggregates.md
[t449]: tasks/449-multi-wallet-sql-isolation-scenario.md
[t457]: tasks/457-process-local-manager-lease.md
[t460]: tasks/460-sequential-account-invalid-children.md
[t470]: tasks/470-lnd-wallet-port.md
[t471]: tasks/471-three-backend-list-unspent-benchmark.md
[t472]: tasks/472-multi-wallet-rescan-isolation-scenario.md
[t473]: tasks/473-extract-legacy-address-script-state.md
[t476]: tasks/476-read-legacy-sql-walletdb-source.md
[t477]: tasks/477-import-legacy-snapshot-postgres.md
[t485]: tasks/485-convert-legacy-sql-wallets-through-manager.md
[t490]: tasks/490-get-utxo-benchmark.md
[t491]: tasks/491-get-account-benchmark.md
[t492]: tasks/492-list-accounts-benchmark.md
[t493]: tasks/493-distinguish-unknown-transaction-fees.md

[lnd82]: https://github.com/yyforyongyu/lnd/pull/82
[lnd11652]: https://github.com/lightningnetwork/lnd/pull/11652
[lnd11653]: https://github.com/lightningnetwork/lnd/pull/11653
[lnd11654]: https://github.com/lightningnetwork/lnd/pull/11654
[lnd11657]: https://github.com/lightningnetwork/lnd/pull/11657
[lnd11658]: https://github.com/lightningnetwork/lnd/pull/11658
[lnd11666]: https://github.com/lightningnetwork/lnd/pull/11666
[lnd11667]: https://github.com/lightningnetwork/lnd/pull/11667

[pr1433]: https://github.com/btcsuite/btcwallet/pull/1433
[pr1448]: https://github.com/btcsuite/btcwallet/pull/1448
[pr1455]: https://github.com/btcsuite/btcwallet/pull/1455
[pr1552]: https://github.com/btcsuite/btcwallet/pull/1552
[pr1558]: https://github.com/btcsuite/btcwallet/pull/1558
[pr1560]: https://github.com/btcsuite/btcwallet/pull/1560
