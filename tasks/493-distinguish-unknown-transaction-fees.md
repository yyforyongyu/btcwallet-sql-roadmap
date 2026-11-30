# Task 493 — distinguish unknown transaction fees from known zero fees

Component: **TxReader public fee contract**.

Type: **Feature**.

Dependencies: **None**.

## Rationale

`TxReader.GetTx` and `TxReader.ListTxns` populate `TxDetail` through
`calculateValueAndFeeFromStore`. When not all transaction inputs are owned by
the wallet, the helper returns early and leaves `Fee` and `FeeRate` as zero,
matching the current documented `TxDetail` comments. That zero value is
indistinguishable from a transaction whose inputs are all known and whose actual
fee is zero (for example, BIP 431/TRUC zero-fee parent transactions). Callers
therefore cannot separate unavailable fee information from a verified zero fee
without external heuristics. See [issue #18][issue18] and [PR #1346][pr1346].

## Details

- Update the maintained `TxReader` public result contract in `package wallet` so
  callers can distinguish an unavailable fee from a known zero fee and a known
  positive fee in both `GetTx` and `ListTxns`.
- Compute fee availability strictly from information the Wallet already stores
  (all inputs owned and known versus at least one unknown input). Do not add new
  `chain.Interface` raw-transaction RPC lookups or external chain fetches.
- Document and enforce consistent `Fee`, `FeeRate`, and fee-availability
  semantics across both `GetTx` and `ListTxns` on kvdb, SQLite, and PostgreSQL.
- Update maintained callers, mocks, and `itest/tx_reader_test.go` in the same PR
  rather than preserving a parallel compatibility API.
- Keep production changes inside `package wallet` and directly owned
  `wallet/internal` code; leave deprecated Wallet methods, legacy packages, and
  `lnd` unchanged.

## Suggested fix

Expose an explicit fee-availability representation on `TxDetail` (for example,
an explicit boolean indicator or optional fee fields) populated in
`calculateValueAndFeeFromStore` when all transaction inputs are known, and
propagate the contract through `GetTx` and `ListTxns` across all maintained
backends.

## Verification

- Add focused `package wallet` tests covering unknown fee (external/unknown
  input), known zero fee (all inputs known with zero fee), and known positive
  fee across both `GetTx` and `ListTxns`.
- Update shared `itest/tx_reader_test.go` assertions across kvdb, SQLite, and
  PostgreSQL to verify identical public fee-availability behavior for received
  (unknown-input) transactions, known zero-fee transactions, and fee-paying
  transactions.

## Definition of done

- `TxReader.GetTx` and `TxReader.ListTxns` unambiguously distinguish unknown
  fees from known zero fees and known positive fees using stored Wallet data.
- Focused unit and three-backend integration tests pass on kvdb, SQLite, and
  PostgreSQL.
- Public `TxDetail` documentation is updated and no new chain RPC dependencies
  are added.

[issue18]: https://github.com/yyforyongyu/btcwallet-sql-roadmap/issues/18
[pr1346]: https://github.com/btcsuite/btcwallet/pull/1346
