# Task 473 — extract legacy address and script state

Component: **Legacy migration address and script extraction**.

Type: **Migration**.

Dependencies: **[Task 373][t373]**.

## Rationale

Legacy address records contain derivation, usedness, raw-script, and secret
provenance facts that the modern kvdb public projection cannot fully expose
for an exact SQL import. This decoder boundary was split from Task 373 on
2026-09-19; it consumes that task's normalized wallet/account identities and
secret preparation rather than duplicating them.

## Details

- Read only [Task 335][t335]'s immutable source, joining derived addresses to
  Task 373's normalized account identities from that same snapshot.
- Preserve derived paths, plaintext `script_pub_key` and `pub_key` facts,
  explicitly mapped address types, ownership, and custody facts. Map raw
  imports to accountless SQL addresses without synthetic legacy IDs.
- Follow `ADR 0011` usedness semantics: SQL stores no `addresses.used` column
  and `NewAddress` (`OldestUnusedOrNewAddress`) selects the lowest-index child
  without a `utxos` row regardless of derivation cursor. Task 473 accepts
  legacy `nsUsedAddr` markers without failing and emits no used-bit fact;
  post-import `ADR 0011` UTXO-backed `IsUsed` behavior belongs to
  [Task 375][t375] and [Task 477][t477].
- Reject malformed records, contradictory ownership, unsupported custody, or
  unrepresentable address/script state rather than changing its meaning.
- Decrypt each legacy secret using its recorded key class and prepare SQL
  ciphertext via Task 373's `keyvault` secret-preparation helper under the
  mandatory non-empty destination passphrase: `encrypted_priv_key` for
  spendable keys, and `encrypted_script` for both spendable and watch-only
  scripts per SQL schema triggers. Require a private legacy credential only for
  spendable source material.
- Bound allocations and destroy plaintext on success, error, cancellation,
  and panic. Publish only a complete bounded snapshot of normalized public
  facts and ciphertext, never a partial result or plaintext.
- Keep implementation in Wallet-owned migration code and consume existing
  legacy readers and formats unchanged.
- Exclude wallet/account decoding, root/account-secret extraction, tx and sync
  extraction, SQL writes, custody transformation, public APIs, and in-place
  kvdb passphrase rotation.

## Suggested fix

Extend migration-only reading with the address/script decoder, using the
already-normalized account identities and secret preparation. Private reader
and snapshot shapes remain flexible; add no generic extraction framework.

## Verification

- Derived, imported-XPub-derived, and raw-script fixtures retain every
  supported path, ownership, plaintext `script_pub_key`/`pub_key`, explicit
  address type, and custody fact.
- Fixtures containing legacy `nsUsedAddr` markers extract cleanly without
  failing and emit no used-bit fact (`ADR 0011`), leaving post-import
  UTXO-backed `IsUsed` assertions to [Task 375][t375] and [Task 477][t477].
- Address/script key-class fixtures decrypt and re-encrypt spendable keys and
  spendable/watch-only scripts correctly for the destination credential
  without modifying the source.
- Malformed state, ownership conflicts, and unsupported custody fail before
  destination access and publish no partial snapshot.
- Cleanup probes prove bounded plaintext ownership on every exit, including
  cancellation and panic, reusing the account-stage cleanup mechanism.

## Definition of done

A supported immutable source yields a complete ciphertext-only normalized
address/script snapshot joined to Task 373's account identities that emits no
used-bit fact per `ADR 0011`, ready for [Task 374][t374] and the importers
([Task 375][t375], [Task 477][t477]) without source mutation or changed
custody semantics.

[t335]: 335-kvdb-to-sql-migration.md
[t373]: 373-extract-legacy-account-address-state.md
[t374]: 374-extract-legacy-transaction-sync-state.md
[t375]: 375-import-legacy-snapshot-sqlite.md
[t477]: 477-import-legacy-snapshot-postgres.md
