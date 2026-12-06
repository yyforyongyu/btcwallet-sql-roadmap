# Task 476 — read legacy SQL walletdb sources

Component: **Legacy migration source adapter**.

Type: **Migration**.

Dependencies: **[Task 374][t374]**.

## Rationale

Existing conversion reads a bbolt source. Legacy SQLite and PostgreSQL
walletdb wallets expose the same logical buckets and can be reopened for
compatibility through [PR #1532][pr1532]'s `ManagerConfig.OpenKVDB`, but
converting them to native SQL still requires extracting a consistent, preserved
snapshot because the SQL driver's `Copy` operation is unavailable.

## Details

- Read a consistent, preserved legacy SQLite or PostgreSQL walletdb source
  into the existing normalized extraction result under `ADR 0014` namespace
  isolation: a separate SQLite source file distinct from the native destination
  (`btcwallet_database_identity`), or legacy PostgreSQL tables outside schema
  `btcwallet`.
- Reuse Tasks 373, 473, and 374; do not duplicate their fact mapping.
- Keep source access and extraction separate from destination import and lnd
  database cutover. Exclude deprecated etcd.
- Reject an unsupported source shape before claiming a complete snapshot.

## Suggested fix

Use existing walletdb readers over a stable backend-specific source view and
feed the common migration extraction boundary.

## Verification

For each SQL source, verify source preservation, a consistent complete
snapshot, and all supported keys, counters, imports, transactions, UTXOs,
leases, birthday, and sync facts. Task 485 owns conversion and reopen.

## Definition of done

Both legacy SQL source formats yield the complete normalized snapshot without
mutating the user's original database.

[t374]: 374-extract-legacy-transaction-sync-state.md
[pr1532]: https://github.com/btcsuite/btcwallet/pull/1532
