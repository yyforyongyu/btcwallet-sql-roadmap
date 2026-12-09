# Task 505 — remove imported watch-only accounts

Component: **AccountManager imported-account removal**.

Type: **Feature**.

Dependencies: **None**.

## Rationale

`AccountManager.ImportAccount` registers watch-only extended-public-key accounts
alongside local signing or watch-only accounts, but `AccountManager` provides no
method to remove an imported account once tracking is no longer wanted. Imported
accounts remain in `ListAccounts`, `ListAccountsByScope`, `ListAccountsByName`,
and `GetAccount` results indefinitely, occupy their scope-local names and
normalized XPub identities (`ErrAccountIdentityCollision`), and keep their
derived addresses and credits in wallet balances and UTXO sets. Legacy
[PR #1352][pr1352] (for [lnd #8654][lnd8654]) targeted pre-SQL `waddrmgr`,
`wtxmgr`, and deprecated `Wallet` methods before `sql-wallet` merged into
`master`; the maintained `AccountManager` API needs this capability across
SQLite, PostgreSQL, and kvdb inside the Wallet-owned boundary.

## Details

- Add `RemoveAccount(ctx context.Context, scope waddrmgr.KeyScope, name string)
  error` to `AccountManager` in `package wallet` to atomically delete an
  imported watch-only account (`IsImported == true`), every address derived from
  it, and its wallet-owned credits in one atomic database write across SQLite,
  PostgreSQL, and kvdb.
- Permit removal on both locked and unlocked signing wallets and on watch-only
  wallets because imported accounts hold no private keys. Reject root-derived
  accounts (`IsImported == false`, including `"default"`, renamed default
  accounts, and accounts created via `NewAccount` or `NewBatchAccounts`) with
  `ErrAccountOperationUnsupported`, reject invalid or reserved `"imported"`
  names with `ErrInvalidParam`, and return `ErrAccountNotFound` when the key
  scope or account name is absent.
- Refuse removal with zero partial mutation when the wallet is stopped
  (`ErrWalletStopped`), not started or actively syncing or rescanning
  (`ErrStateForbidden`), when any output of the account has an active lease
  (`ErrOutputAlreadyLocked`; expired timed leases do not block removal), when
  any output of the account is spent by an active unconfirmed tx, or when a
  pre-existing kvdb account shares derived addresses with another account in the
  same scope. Preserve `ErrIndeterminateCommit` on ambiguous commit failures.
- Retain stored tx records (`GetTx` and unfiltered `ListTxns` history) and any
  sibling credits or cross-scope scripts still owned by another remaining wallet
  account. Withdraw all credits exclusively owned by the removed account (plus
  any linked kvdb spend-debit entries so block disconnects cannot resurrect
  withdrawn credits) so `GetAccount`, `ListAccounts*`, `GetAddressInfo`,
  `ListAddresses`, `GetUtxo`, `ListUnspent`, `GetBalance`, and account-filtered
  `ListTxns` neither report the removed account's addresses or outputs nor
  misattribute them to another account.
- Update native SQL in-memory account and UTXO/balance views and evict live kvdb
  scoped-manager caches atomically with commit. Release the removed account's
  name and normalized XPub identity for future imports in the same scope without
  rolling back or reusing sequential derived account numbers.
- Document on `AccountManager.RemoveAccount` that additive chain-notification
  filters may retain already-registered scripts until restart, while incoming tx
  notifications paying only to removed addresses resolve no owned wallet address
  and record no credit.
- Keep all production changes in `package wallet` and directly owned
  `wallet/internal` packages using the existing SQL schema (no SQL migration).
  Update maintained mocks and tests in the same PR. Explicitly exclude
  `waddrmgr`, `wtxmgr`, `walletdb`, deprecated `Wallet` methods, CLI/RPC, `lnd`,
  and individual raw key or script deletion under `"imported"`.

## Suggested fix

Add an atomic imported-account removal method to `wallet/internal/db`
implemented across SQLite, PostgreSQL (refreshing `db.Cache` account and UTXO
views under the commit lock), and `wallet/internal/db/kvdb` (updating the
`waddrmgr`, `wtxmgr`, and kvdb side buckets in one `walletdb.Update` and
evicting live `waddrmgr.AccountStore` state through existing
`EvictDerivedAddresses` and `InvalidateAccountCache` calls without modifying
`waddrmgr` or `wtxmgr`), admitted through `Wallet` while synchronized.

## Verification

- Add focused `package wallet` and `wallet/internal/db` tests covering locked
  and unlocked imported-account removal, mined and unmined credits, sibling
  outputs in shared txns, active versus expired leases, active unconfirmed
  spends, derived/default/reserved/unknown account rejections, syncing or
  rescanning and stopped-wallet guards, kvdb same-scope and cross-scope shared
  addresses, in-memory cache updates, and block-disconnect non-resurrection.
- Extend `itest/account_manager_test.go` across kvdb, SQLite, and PostgreSQL to
  verify importing an account, funding mined and unmined outputs alongside a
  local account, refusing removal while leased or unconfirmed-spent, removing
  the account after clearing those blockers, asserting postconditions across
  account, address, UTXO, balance, and tx readers, reloading the wallet, and
  re-importing the same XPub and name without reusing derived account numbers.

## Definition of done

- `AccountManager.RemoveAccount` atomically removes imported watch-only
  accounts, their derived addresses, and their owned credits across SQLite,
  PostgreSQL, and kvdb while enforcing all refusal guards with wallet-owned
  error sentinels.
- Focused unit tests and shared three-backend integration tests pass on kvdb,
  SQLite, and PostgreSQL.
- `AccountManager` documentation and mocks are updated, and no changes touch
  `waddrmgr`, `wtxmgr`, `walletdb`, deprecated `Wallet` methods, or `lnd`.

[lnd8654]: https://github.com/lightningnetwork/lnd/issues/8654
[pr1352]: https://github.com/btcsuite/btcwallet/pull/1352
