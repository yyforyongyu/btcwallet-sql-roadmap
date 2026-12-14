# Task 496 — design wallet ChainNotifier and ChainReader contract

Component: **Wallet ChainNotifier and ChainReader contract**.

Type: **Design**.

Dependencies: **None**.

## Rationale

Native SQL wallets (`Wallet.Database() == nil`) combined with per-wallet async
chain event delivery (merged [#1541][pr1541], [#1543][pr1543], and
[#1555][pr1555]) exposed a block-lag race during the `lnd` port
([yyforyongyu/lnd #82][lnd82], merged into `lnd` `master` via
[lnd #11717][lnd11717]–[#11719][lnd11719]): `lnd`'s `BlockbeatDispatcher` wakes
`UtxoSweeper` at height `H` before `btcwallet` commits `H`, missing newly
confirmed UTXOs unless callers coordinate tip sync manually, while `lnd` also
calls `chain.Interface` directly for block epochs, spend/confirmation watches,
and chain reads. Existing `TxSubscriber` (ADR 0016) uses drop-oldest bounded
queues and omits empty block epochs, while local vs live-tip polling snapshots
alone force callers to poll `SyncedTo` and split wallet state across two
uncoordinated chain streams.

## Details

- Author an accepted `btcwallet` ADR defining two maintained `Wallet` role
  interfaces across `kvdb`, SQLite, and PostgreSQL so `lnd` holds zero direct
  references to `chain.Interface`:
  - **`ChainNotifier`** (push): ordered post-commit `BlockConnected` and
    `BlockDisconnected` block epochs, wallet-relevant mempool and tx events
    (explicitly specifying composition with or supersession of ADR 0016
    `TxSubscriber` and ADR 0018 unconfirmed candidate state), arbitrary outpoint
    spend watches with height hints, and arbitrary tx/script confirmation
    watches with confirmation targets and height hints.
  - **`ChainReader`** (read-only queries): blocks, block headers, block hashes,
    best chain tip, and mempool queries.
- Specify unified post-commit ordering (block epochs and wallet/spend/conf
  notifications observe committed wallet state at height `H`) and deterministic
  reorg re-arming and invalidation semantics.
- Specify gap-free height-hint historical catch-up across `btcd`, `bitcoind`,
  and `neutrino` without stalling live sync or sibling Wallets (preserving
  ADR 0015 and ADR 0017 isolation).
- Specify atomic subscription registration returning an initial `SyncedTo`
  snapshot so consumers bridge historical queries and live events without gaps.
- Specify lossless delivery, backpressure handling, and shutdown/cancellation
  semantics, while preserving `Controller.Info`/`SyncInfo` snapshots without
  forcing consumers to poll `Controller.SyncedTo`.
- Specify a minimum multi-backend (`kvdb`, SQLite, PostgreSQL) regression matrix
  and downstream `lnd` cutover steps removing `waitForChainTip` workarounds and
  all direct `chain.Interface` calls.
- Explicitly exclude `btcwallet` and `lnd` production implementation from this
  Design task.

## Suggested fix

Write one cohesive ADR extending the role-interface architecture (ADR 0001,
ADR 0015, ADR 0016, ADR 0017, ADR 0018) with exact `ChainNotifier` and
`ChainReader` method contracts, post-commit publication rules, height-hint
backfill isolation, reorg state transitions, and atomic implementation split.

## Verification

Cross-check the ADR against `lnd` `master`'s `chain.Interface` and `chainntnfs`
call sites (landed via [lnd #11717][lnd11717]–[#11719][lnd11719]),
`wallet/tx_subscriber.go`, `wallet/wallet_syncer.go`, and `chain/interface.go`
to prove every `lnd` notification and read requirement is covered across `btcd`,
`bitcoind`, and `neutrino` and all three storage backends with no direct
`chain.Interface` escape hatch.

## Definition of done

An accepted `btcwallet` ADR specifies wallet-owned `ChainNotifier` and
`ChainReader` contracts, post-commit ordering, height-hint catch-up, reorg and
backpressure semantics, a three-backend verification matrix, and an `lnd`
cutover plan with no production code included.

[pr1541]: https://github.com/btcsuite/btcwallet/pull/1541
[pr1543]: https://github.com/btcsuite/btcwallet/pull/1543
[pr1555]: https://github.com/btcsuite/btcwallet/pull/1555
[lnd82]: https://github.com/yyforyongyu/lnd/pull/82
[lnd11717]: https://github.com/lightningnetwork/lnd/pull/11717
[lnd11719]: https://github.com/lightningnetwork/lnd/pull/11719
