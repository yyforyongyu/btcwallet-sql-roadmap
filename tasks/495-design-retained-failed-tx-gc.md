# Task 495 — design safe GC for retained failed transactions

Component: **Wallet transaction history retention and GC policy**.

Type: **Design**.

Dependencies: **None**.

## Rationale

Merged PR [#1451][pr1451] (extended by [#1507][pr1507], [#1512][pr1512], and
[#1516][pr1516]) changed `TxPublisher.Broadcast` so failed broadcasts are
retained as `TxStatusPublished` (`ErrTxRetained`) instead of being deleted
immediately. Subsequent merged PRs [#1631][pr1631], [#1632][pr1632] (`ADR 0022`
amending `ADR 0018`), [#1655][pr1655], and [#1662][pr1662] fail unmined txns
whose inputs the chain backend reports spent during rebroadcast, watch foreign
inputs of owned unmined branches for confirmed competitors, and automatically
delete unanchored foreign-only txns (`D1`, carrying zero wallet credits or
debits). However, wallet-owned failed broadcasts whose inputs remain unspent can
still hold active input claims and rebroadcast eligibility indefinitely, and
retained terminal wallet-owned `Replaced` and `Failed` rows on SQL still lack an
accepted design for safe caller-requested garbage collection or reversible
deactivation.

## Details

- Author an accepted `btcwallet` ADR defining safe retention, reversible
  deactivation, and caller-requested garbage collection for wallet-owned
  retained failed txns and terminal unconfirmed history across `kvdb`, SQLite,
  and PostgreSQL.
- Compose with `ADR 0018`, `ADR 0022` ([#1632][pr1632]), spent-input rebroadcast
  failure transitions ([#1631][pr1631]), and automatic `D1` deletion of
  unanchored foreign-only txns ([#1655][pr1655], [#1662][pr1662]) so removing or
  deactivating a wallet-owned unmined tx cleanly releases any foreign-only
  ancestors or competitors that lose their owned anchor.
- Specify conflict eligibility versus opt-in expiry policy so wallet tx history
  is preserved by default without an arbitrary time threshold or mandatory
  background cleanup worker.
- Specify reversible deactivation versus physical deletion, separating clearing
  active input claims, foreign-input watch anchors, and rebroadcast eligibility
  from preserving historical audit records and tx metadata (such as labels and
  timestamps).
- Define caller-requested cleanup semantics across `kvdb`, SQLite, and
  PostgreSQL, including interaction with `TxWriter.DeleteUnconfirmedTx`,
  `TxStatus` transitions, and child/dependent unconfirmed txns.
- Define reorg reactivation and chain-truth rediscovery (`checkReuseCreateTx`)
  when a previously deactivated, `Replaced`, or `Failed` tx later confirms in a
  block.
- Explicitly exclude production implementation changes, mandatory background GC
  daemons, re-designing `D1` unanchored foreign-only tx deletion, and `ADR 0018`
  unconfirmed-status restoration work (Issue #39).

## Suggested fix

Write a short ADR amending or extending `ADR 0018` and `ADR 0022` with state
transitions, caller-requested cleanup boundaries, input-claim and foreign-anchor
clearing vs history retention invariants across all three backends, and concrete
reorg recovery examples.

## Verification

Audit the ADR against `TxPublisher.Broadcast`, `TxWriter.DeleteUnconfirmedTx`,
`ADR 0018`, `ADR 0022`, `D1` unanchored foreign-tx cleanup, and
`checkReuseCreateTx` across `kvdb`, SQLite, and PostgreSQL to verify that every
state transition, anchor-release rule, reorg reactivation path, and non-goal is
unambiguous and leaves no orphaned input claims, leaked foreign rows, or lost
chain-confirmed state.

## Definition of done

An accepted `btcwallet` ADR fixes the retention, reversible deactivation, and
caller-requested GC contract for wallet-owned retained failed txns and terminal
unconfirmed history across all three backends, composed with `ADR 0018` and
`ADR 0022`, with no production code changes included.

[pr1451]: https://github.com/btcsuite/btcwallet/pull/1451
[pr1507]: https://github.com/btcsuite/btcwallet/pull/1507
[pr1512]: https://github.com/btcsuite/btcwallet/pull/1512
[pr1516]: https://github.com/btcsuite/btcwallet/pull/1516
[pr1631]: https://github.com/btcsuite/btcwallet/pull/1631
[pr1632]: https://github.com/btcsuite/btcwallet/pull/1632
[pr1655]: https://github.com/btcsuite/btcwallet/pull/1655
[pr1662]: https://github.com/btcsuite/btcwallet/pull/1662
