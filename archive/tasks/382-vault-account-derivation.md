# Task 382 — move account derivation into the Vault

Component: **AccountManager and account-derivation Vault operation**.

Type: **Refactor**.

Dependencies: **[Task 354][t354] and [Task 390][t390]**.

## Rationale

The [SQL AccountManager][derive] captures encrypted root material and
decrypts and derives inside the account-creation Store transaction.
[ADR 0010][adr10] assigns that secret work to Vault.

That path takes a Store write transaction before Vault's lock, while passphrase
rotation holds the Vault lock across Store access. Under default SQLite
settings (`busy_timeout=5000`, no write retry), concurrent account creation and
passphrase rotation can cause a bounded ~5s stall and a spurious rotation
failure; PostgreSQL locks disjoint rows unless constrained to a one-connection
pool, where a true deadlock occurs. A minimal fix need not wait for this
ownership refactor.

## Details

- Scope this refactor to SQL. Keep the existing kvdb derivation and credential
  path unchanged; its containment work remains deferred in [Task 352][t352].
- Add only the typed Vault preparation operation needed by the existing
  root-derived AccountManager paths from Tasks 343 and 390. It receives an
  already validated scope and account number without deciding whether
  allocation was sequential, exact, or in a custom scope.
- Let WalletVault resolve its encrypted root/account material and cipher
  provenance without changing LegacyWalletVault.
- Replace the raw maintained decrypt, derivation, and encryption preparation
  used by sequential, exact, and custom-scope callers with Vault-owned secret
  use. Return only ciphertext and public facts to SQL AccountManager.
- Preserve atomic allocation and account creation under concurrent callers.
  Do not assume an existing short CAS or require a new allocation protocol.
  Keep Store/Vault ordering deadlock-free across concurrent account creation,
  lock, and passphrase rotation. (Under [ADR 0010][adr10], passphrase rotation
  re-wraps encryption keys without changing the private encryption key, so
  account ciphertext does not become obsolete across rotation.)
- Zero master, account, branch, serialization, and other task-owned temporary
  material on success, error, and panic. Apply the ADR's immutable-string rule.
- Preserve lock, watch-only, invalid-child, fingerprint, and legacy behavior.
  Migrate the sequential and exact callers from [Task 343][t343] and the
  validated custom-scope caller from [Task 390][t390] without adding a second
  preparation workflow.
- Preserve kvdb's existing sequential, exact and custom account creation.
  [PR #1454][pr1454] delivers these kvdb paths with their existing chain
  activation behavior. Keep kvdb secret handling outside this refactor.
- Remove helpers and secret-access seams made unused by this consumer move,
  with their required test/mock updates. Retain any shared seam still needed
  by other consumers or unchanged kvdb behavior; add no legacy adapter.
- Exclude account-number allocation and exact-account CAS policy from Task 343,
  sequential invalid-child allocation from [Task 460][t460], custom-scope
  schema admission from Task 390,
  supplied XPub/path-bound creation from [Task 391][t391], initial SQL genesis
  from Tasks 329 and 367, and creation validation from Task 365.

## Suggested fix

Move the existing secret-use helper behind a narrow Vault operation under Task
354 so SQL AccountManager receives only ciphertext and public facts; leave kvdb
unchanged. To eliminate the Store/Vault lock-order inversion without adding a
new mutex, leverage `Wallet.mainLoop` (which already serializes unlock, lock,
and passphrase rotation on that Wallet): either stop holding the Vault mutex
across Store calls during passphrase rotation (since rotation does not mutate
unlocked key state), or handle account creation inline on `Wallet.mainLoop`
alongside unlock, lock, and passphrase rotation. Preparation outside a write is
also an option if allocation atomicity remains intact.

## Verification

- Public AccountManager itests create sequential, exact, and custom-scope
  accounts on SQLite and PostgreSQL with unchanged exported results.
  Preserve existing kvdb coverage for its supported account requests and
  activation behavior.
- Spies prove SQL AccountManager never calls Store secret reads or raw `Decrypt`
  and receives no plaintext key material.
- Concurrency tests cover Lock and combined passphrase rotation against account
  creation on SQLite and PostgreSQL (including a one-connection SQL pool),
  without deadlock or spurious lock-timeout rotation failure. Concurrent
  creation preserves allocation and identity.
- Zeroing probes cover success, derivation/encryption error, commit failure,
  and panic. Remove only tests/mocks made obsolete by this consumer move.

## Definition of done

- SQL root-derived account creation obtains prepared secret material through
  one wallet-scoped Vault operation. Sequential, exact, and custom-scope
  callers use it; kvdb's existing implementation and behavior are unchanged.
- SQL AccountManager receives ciphertext and public facts only; creation and
  passphrase rotation remain atomic without Store/Vault lock-order inversion.
- No exact/custom, genesis, validation, reconciliation, or PSBT behavior is
  included.

[t352]: ../archive/tasks/352-kvdb-combined-passphrase-rotation.md
[t354]: ../archive/tasks/354-vault-owned-secret-resolution.md
[t343]: ../archive/tasks/343-exact-account-creation.md
[t390]: ../archive/tasks/390-custom-scope-account-creation.md
[t391]: ../archive/tasks/391-path-bound-watch-only-xpub-accounts.md
[t460]: 460-sequential-account-invalid-children.md
[derive]: https://github.com/btcsuite/btcwallet/blob/70f5629b6f5a75b29582eac9251c804d61bd7b20/wallet/account_manager.go#L228
[adr10]: https://github.com/btcsuite/btcwallet/blob/70f5629b6f5a75b29582eac9251c804d61bd7b20/docs/developer/adr/0010-keyvault-encryption-layer.md#L43
[pr1454]: https://github.com/btcsuite/btcwallet/pull/1454
