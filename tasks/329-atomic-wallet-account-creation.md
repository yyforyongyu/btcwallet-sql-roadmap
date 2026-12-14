# Task 329 — commit SQL wallet genesis atomically

Component: **Manager SQL genesis and SQL Store**.

Type: **Bug fix**.

Dependencies: **[Task 332][t332], [Task 337][t337], [Task 345][t345],
[Task 391][t391], and [Task 481][t481]**.

## Rationale

SQL wallet rows, encrypted secrets, sync state, and canonical default
private-root account-zero creation commit atomically via
`keyvault.CreateWalletSecrets` and `CreateWalletWithOps`. On `master`, merged
[PR #1610][pr1610] batches `ModeShell` `InitialAccounts` into one
`CreateImportedAccounts` write, yet `Manager.Create` still invokes
`importInitialAccounts` as a separate SQL operation after `createWallet` and
`CreateWalletWithOps` commit. A definite account-creation failure during shell
genesis therefore leaves a committed wallet without the initial accounts its
create request promised.

## Details

- Cover the shared SQLite and PostgreSQL create path only.
- Prepare the supported request's ciphertext and public genesis facts before
  opening the SQL write tx. Consume the accepted watch-only policy,
  wallet-owned selector, and persisted `NoChainSync` state from dependencies;
  do not redesign them here.
- Extend `CreateWalletWithOps` and its backend queries so `ModeShell`
  `InitialAccounts` insert inside the same atomic SQL tx as the wallet,
  encrypted wallet secrets, sync state, key scopes, encrypted account secrets,
  immutable `NoChainSync` values, and derived-only `next_account_number`
  cursors.
- Retain atomic canonical default account-zero creation (`NoChainSync=false`,
  `next_account_number=1`) for supported private-root requests in that same
  SQL genesis boundary.
- Preserve the current `master` `ImportAccountParams` semantics for shell
  initial accounts established by PRs #1408, #1409, and [#1603][pr1603],
  including `MasterKeyFingerprint`, hardened depth-3 BIP-44 child account
  numbers (or numberless `NULL` when no hardened depth-3 index exists),
  per-account schemas, and SQL `NoChainSync`. Under [#1603][pr1603],
  `key_scopes.next_account_number` tracks wallet-derived accounts only, so
  imported shell accounts never advance `next_account_number`. Atomic genesis
  must not narrow these request shapes or add another public import input.
- Keep derivation and encryption outside the SQL write tx. The write tx
  receives only prepared ciphertext and public persistence facts.
- Treat every definite insertion or commit failure as failure of the complete
  genesis operation. It must leave no wallet, secret, sync, scope, account, or
  cursor artifact.
- Assemble and publish the Wallet in `Manager.wallets` only after the complete
  write tx commits and runtime assembly succeeds. A definite genesis
  failure must leave no cached Wallet.
- Keep modern-kvdb creation parity outside this SQL genesis task. Preserve its
  maintained behavior; deferred [Task 353][t353] does not authorize its removal.
- Keep enhanced key-identity validation in
  [Task 365](../archive/tasks/365-validate-wallet-genesis-keys.md) and
  secret-lifetime hardening in
  [Task 367](../archive/tasks/367-bound-sql-genesis-secrets.md).
- Lost commit confirmation must not publish a Wallet, trigger an automatic
  retry, or imply rollback. Task 358 owns the shared indeterminate-error
  mapping; add no genesis-plan readback or reconciliation.
- Keep duplicate-create policy in [Task 330][t330], public cancellation in
  [Task 358][t358], numbered root-derived account creation in
  [Task 343][t343], custom-scope creation in [Task 390][t390], and path-bound
  watch-only XPub creation in [Task 391][t391].
- Preserve [Task 468][t468]'s separate root-derived runtime account behavior;
  this task only makes the existing genesis request atomic.
- Do not add a create manifest, replay state, generic write lock, Store
  callback, or cross-process coordination.

## Suggested fix

Extend `CreateWalletWithOps` and its backend queries to persist `ModeShell`
`InitialAccounts` inside the same SQL tx as wallet and default account-zero
genesis using prepared ciphertext and public facts. Return committed facts to
Manager for runtime assembly and cache publication after the tx succeeds.

## Verification

- Inject a definite account-insertion failure during `ModeShell`
  `InitialAccounts` genesis after wallet insertion and prove the
  complete genesis rolls back on both SQL dialects. Keep existing
  `TestCreateWalletWithInitialAccountsRollback` passing as the
  default private-root rollback coverage across SQLite and PostgreSQL.
- The same Store conformance runs on SQLite and PostgreSQL and reopens the
  wallet to prove the promised account set, `NoChainSync` values, and cursors.
- Retain private-root fixtures proving each canonical scope contains account
  zero with cursor one and `NoChainSync=false`. Shell fixtures cover both
  numberless and depth-3 hardened BIP-44 numbered imports, master key
  fingerprints, per-account schema overrides, and both SQL `NoChainSync`
  values. Reopen preserves every accepted identity and policy, with
  `next_account_number` remaining derived-only (`0` on fresh shell scopes).
- Manager fault injection proves no Wallet is cached after a definite backend
  failure and publication occurs only after committed genesis and successful
  runtime assembly.
- The PR adds no kvdb parity, reconciliation policy, key-validation policy,
  secret-lifetime cleanup, duplicate-create behavior, or contextual API.

## Definition of done

- One SQLite or PostgreSQL tx commits every wallet, default private-root
  account zero, and requested `ModeShell` initial-account fact for a
  supported create request.
- A definite failure leaves no SQL artifact and publishes no Wallet.
- Reopened wallets expose the exact promised account set, schemas, policies,
  and derived-only scope cursors on both SQL dialects. Atomic genesis preserves
  the current accepted initial-import request shapes.
- The PR contains no modern-kvdb, manifest, replay, generic-lock, or unrelated
  public API work.

[t330]: ../archive/tasks/330-duplicate-wallet-create.md
[t332]: ../archive/tasks/332-watch-only-script-policy.md
[t337]: ../archive/tasks/337-imported-xpub-derivation.md
[t343]: ../archive/tasks/343-exact-account-creation.md
[t345]: ../archive/tasks/345-durable-watch-registration.md
[t353]: ../archive/tasks/353-retire-modern-kvdb-backend.md
[t358]: 358-contextual-manager-operations.md
[t390]: ../archive/tasks/390-custom-scope-account-creation.md
[t391]: ../archive/tasks/391-path-bound-watch-only-xpub-accounts.md
[t468]: ../archive/tasks/468-activate-no-chain-sync-account-creation.md
[t481]: ../archive/tasks/481-persist-imported-account-address-schema.md
[pr1603]: https://github.com/btcsuite/btcwallet/pull/1603
[pr1610]: https://github.com/btcsuite/btcwallet/pull/1610
