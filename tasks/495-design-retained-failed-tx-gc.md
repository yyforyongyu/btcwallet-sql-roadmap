# Task 495 — design safe GC for retained failed transactions

Component: **Wallet transaction history retention and GC policy**.

Type: **Design**.

Dependencies: **None**.

## Rationale

Merged PR [#1451][pr1451] (extended by [#1507][pr1507], [#1512][pr1512], and
[#1516][pr1516]) changed `TxPublisher.Broadcast` so failed broadcasts are
retained as `TxStatusPublished` (`ErrTxRetained`) instead of being deleted
immediately. Combined with terminal `Replaced` and `Failed` history stored
under ADR 0018, retained failed txns can hold active input claims and
rebroadcast eligibility indefinitely, and there is currently no accepted design
for safe garbage collection or reversible deactivation.

## Details

- Author an accepted `btcwallet` ADR defining safe retention, reversible
  deactivation, and caller-requested garbage collection for retained failed txns
  and terminal unconfirmed history across `kvdb`, SQLite, and PostgreSQL.
- Specify conflict eligibility versus opt-in expiry policy so wallet tx history
  is preserved by default without an arbitrary time threshold or mandatory
  background cleanup worker.
- Specify reversible deactivation versus physical deletion, separating clearing
  active input claims and rebroadcast eligibility from preserving historical
  audit records and tx metadata (such as labels and timestamps).
- Define caller-requested cleanup semantics across `kvdb`, SQLite, and
  PostgreSQL, including interaction with `TxWriter.DeleteUnconfirmedTx`,
  `TxStatus` transitions, and child/dependent unconfirmed txns.
- Define reorg reactivation and chain-truth rediscovery (`checkReuseCreateTx`)
  when a previously deactivated, `Replaced`, or `Failed` tx later confirms in a
  block.
- Explicitly exclude production implementation changes, mandatory background GC
  daemons, and ADR 0018 unconfirmed-status restoration work (Issue #39).

## Suggested fix

Write a short ADR amending or extending ADR 0018 with state transitions,
caller-requested cleanup boundaries, input-claim clearing vs history retention
invariants across all three backends, and concrete reorg recovery examples.

## Verification

Audit the ADR against `TxPublisher.Broadcast`, `TxWriter.DeleteUnconfirmedTx`,
ADR 0018, and `checkReuseCreateTx` across `kvdb`, SQLite, and PostgreSQL to
verify that every state transition, reorg reactivation path, and non-goal is
unambiguous and leaves no orphaned input claims or lost chain-confirmed state.

## Definition of done

An accepted `btcwallet` ADR fixes the retention, reversible deactivation, and
caller-requested GC contract for retained failed txns and terminal unconfirmed
history across all three backends with no production code changes included.

[pr1451]: https://github.com/btcsuite/btcwallet/pull/1451
[pr1507]: https://github.com/btcsuite/btcwallet/pull/1507
[pr1512]: https://github.com/btcsuite/btcwallet/pull/1512
[pr1516]: https://github.com/btcsuite/btcwallet/pull/1516
