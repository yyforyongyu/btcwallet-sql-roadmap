# Task 374 — extract legacy transaction and sync state

Component: **Legacy migration transaction and sync extraction**.

Type: **Migration**.

Dependencies: **[Task 473][t473]**.

## Rationale

Legacy transaction state is spread across primary records and mined, unmined,
credit, debit, lease, and synchronization indexes. The modern kvdb projection
does not expose enough information to prove that an SQL import is complete and
internally consistent. [ADR 0018][adr18] defines retained inputs for
competing transactions. Both SQL backends [write and validate retained
inputs][pr1512]. Representability depends on what the destination can store
and read when importing the snapshot.

## Details

- Read only [Task 335][t335]'s immutable source and join ownership through Task
  473's normalized address identities.
- Extract raw txns, block membership, status, labels, credits, debits, UTXOs,
  spends, supported conflict and `tx_replacements` facts ([PR #1512][pr1512]),
  active `utxo_leases` with nullable permanent `expires_at`, birthday, sync tip,
  and the `wallet_blocks` history ([PR #1527][pr1527]) synthesized consistently
  from both `waddrmgr` sync state and `wtxmgr` mined blocks, rejecting
  contradictions.
- Compute deterministic non-null monotonic `confirmed_order` for confirmed
  txns, extract `tx_inputs`, and validate checked `0..MaxSatoshi`
  output-aggregate bounds per [Task 426][t426].
- Decode each tx, verify its identity, use checked monetary arithmetic, and
  derive the graph and balance facts required by the import.
- Validate indexes and pointers that supply or contradict imported facts.
  Preserve competing inputs when their retained status, ownership and spend
  facts are representable. Refuse contradictory or unrepresentable history
  instead of selecting one version, dropping it, or substituting a rescan.
  Do not audit unrelated indexes or add a tx-graph subsystem.
- Bound allocations and publish no partial snapshot on error or cancellation.
- Keep implementation in Wallet-owned migration code and legacy packages
  unchanged.
- Exclude destination mutation, public APIs, tx-policy redesign, and
  normalization of unsupported history.

## Suggested fix

Decode the required legacy records and cross-check their ownership, spending,
and balance relationships using existing readers. Private intermediate shapes
remain flexible; no standalone graph or general database auditor is required.

## Verification

- Representative mined, unmined, spent, conflicted, replaced, labeled, leased
  (both bounded and permanent `expires_at`), and reorg-retained histories
  preserve exact tx, `tx_inputs`, `tx_replacements`, `confirmed_order`,
  output-aggregate, `wallet_blocks`, and sync facts.
- Corrupt imported identities, indexes, pointers, amounts, out-of-range output
  aggregates, contradictory `waddrmgr`/`wtxmgr` block records, statuses, and
  UTXO-backed usedness facts (`ADR 0011`) fail before destination access.
- Representable competing inputs retain their distinct status and spend
  facts. Refuse unsupported histories or lease shapes without source
  mutation.
- Cancellation and resource limits retain no partial published snapshot.

## Definition of done

A supported legacy history yields one internally consistent normalized tx,
UTXO, lease, block, and synchronization snapshot without source or destination
mutation.

[t335]: 335-kvdb-to-sql-migration.md
[t426]: 426-sql-transaction-output-aggregates.md
[t473]: 473-extract-legacy-address-script-state.md
[adr18]: https://github.com/btcsuite/btcwallet/blob/70f5629b6f5a75b29582eac9251c804d61bd7b20/docs/developer/adr/0018-unconfirmed-transaction-candidates.md#L5
[pr1512]: https://github.com/btcsuite/btcwallet/pull/1512
[pr1527]: https://github.com/btcsuite/btcwallet/pull/1527
