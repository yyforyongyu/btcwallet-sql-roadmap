# Task 373 — extract legacy wallet, account, and secret state

Component: **Legacy migration wallet, account, and secret extraction**.

Type: **Migration**.

Dependencies: **[Task 332][t332], [Task 335][t335], and
[Task 387][t387]**.

## Rationale

The modern kvdb adapter omits legacy identity and encryption facts needed for
an exact SQL import. Imported XPub identity and per-record root/account
secret provenance cannot be reconstructed safely from its public projection.

On 2026-09-19, address and raw-script decoding moved to [Task 473][t473]. This
task retains wallet/account identity and secret preparation as an independently
reviewable extraction stage.

## Details

- Read only Task 335's immutable snapshot and produce one bounded internal
  wallet/account snapshot.
- Preserve wallet identity, scopes, ordinary accounts, names, schemas, counters,
  imported XPub identity, and custody facts.
- Map true imported XPub accounts to numberless SQL accounts. Do not persist
  synthetic legacy identifiers; Task 473 owns address paths and raw imports.
- Preserve explicit scope/account-number identity for path-bound watch-only
  accounts using the declared-import support delivered by [Task 391][t391]
  in PR #1408. Preserve genuine declared numbers separately from synthetic
  legacy account IDs; never flatten a known path or invent one. Mixed local
  and external custody is supported by PR #1411 and is not itself a refusal.
- Default extracted accounts to `NoChainSync=false` because legacy kvdb stores
  no chain-sync policy flag, and accept an optional caller-supplied
  `NoChainSync` scope selector threaded from [Task 376][t376] and
  [Task 485][t485] so callers such as `lnd` can preserve immutable
  `NoChainSync=true` on custom scopes without hardcoding consumer scopes in
  `btcwallet`.
- Preserve `ADR 0009` plaintext extended pubkeys (`xpub`/`zpub`) on key scopes
  and accounts, and map `waddrmgr.AddressType` via explicit conversion rather
  than integer casting.
- Reject identity collisions, unsupported custody, or another legacy shape
  that cannot be represented without changing meaning.
- Require a non-empty destination SQL passphrase for every migrated wallet,
  including watch-only wallets per SQL schema invariants. Decrypt each
  spendable root/account secret using its recorded legacy key class and
  prepare ciphertext (`key_scope_secrets.encrypted_coin_priv_key` for
  spendable roots) via `keyvault` secret preparation. Require a private legacy
  credential only for spendable source material.
- Bound and destroy migration plaintext on success, error, cancellation, and
  panic. Return only ciphertext and normalized public facts.
- Keep implementation in Wallet-owned migration code and legacy packages
  unchanged.
- Exclude address/script decoding and their secrets, tx and sync extraction,
  SQL writes, custody transformation, public APIs, and in-place kvdb
  passphrase rotation.

## Suggested fix

Use a migration-specific raw legacy reader and a narrow Wallet-owned secret
preparation boundary over `keyvault`, reusable by Task 473. Consume existing
legacy readers and Wallet cryptography without prescribing private
snapshot/decoder types or prebuilding a generic extraction framework.

## Verification

- Spendable, watch-only, and imported-XPub fixtures preserve every supported
  wallet/account identity, schema, plaintext pubkey, counter, and custody fact.
- Root/account key-class fixtures decrypt and re-encrypt spendable secrets
  with the destination credential, and watch-only migrations enforce a
  non-empty destination passphrase.
- Caller-supplied `NoChainSync` selector fixtures mark matching scopes
  `NoChainSync=true` while non-matching scopes default to `false`.
- Unsupported custody, empty destination passphrase, identity collisions, and
  malformed state fail before destination access.
- Path-bound watch-only fixtures retain their real account number. Mixed
  signing/imported-account fixtures retain custody; refuse only malformed or
  genuinely unrepresentable source facts without destination mutation.
- Cleanup probes demonstrate bounded plaintext ownership on every exit.

## Definition of done

A supported legacy source yields one ciphertext-only normalized wallet and
account snapshot without mutating the source or changing identity and custody
semantics. Address/script extraction remains independently owned by Task 473.

[t332]: ../archive/tasks/332-watch-only-script-policy.md
[t335]: 335-kvdb-to-sql-migration.md
[t376]: 376-orchestrate-legacy-conversion.md
[t387]: ../archive/tasks/387-account-creation-identity-adr.md
[t391]: ../archive/tasks/391-path-bound-watch-only-xpub-accounts.md
[t473]: 473-extract-legacy-address-script-state.md
[t485]: 485-convert-legacy-sql-wallets-through-manager.md
