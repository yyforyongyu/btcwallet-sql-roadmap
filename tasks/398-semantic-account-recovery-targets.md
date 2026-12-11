# Task 398 — validate semantic account recovery targets synchronously

Component: **Controller and Syncer recovery account selection**.

Type: **Gap fix**.

Dependencies: **[Task 341][t341], [Task 345][t345], [Task 397][t397],
[Task 399][t399], and [Task 452][t452]**.

## Rationale

Merged [PR #1603][pr1603] migrated `Controller.Rescan` from
`[]waddrmgr.AccountScope` to `[]AccountSelector` and restricted `ByNumber` to
wallet-derived accounts, while [PR #1372][pr1372], `ADR 0005`, and `ADR 0019`
execute targeted rescans asynchronously with wallet-wide persisted watches and
account-scoped derivation horizons. On `master`, however, `Controller.Rescan`
checks only selector syntax synchronously and defers account lookup to the
background rescan worker: unknown selectors and explicit `NoChainSync` targets
return `nil` from `Controller.Rescan` and fail only in background logs,
`ChainSyncOnly` account listing misclassifies explicit `NoChainSync` targets as
`ErrAccountNotFound` instead of `wallet.ErrNoChainSyncRecoveryTarget`, duplicate
selectors resolving to one durable account are not deduplicated, and an
unreachable `ImportedAddrAccount` branch remains in target selection.

## Details

- Resolve and validate non-empty `[]AccountSelector` targets synchronously
  before `Controller.Rescan` accepts or enqueues an async rescan request across
  SQLite, PostgreSQL, and maintained kvdb.
- Reject malformed scopes, neither/both-set selectors, unknown names or
  numbers, and imported-only numbers passed via `ByNumber` before starting a
  scan, returning `ErrAccountNotFound` for missing targets.
- Inspect `NoChainSync` accounts during target admission so explicit
  `NoChainSync` selectors fail synchronously with
  `wallet.ErrNoChainSyncRecoveryTarget` instead of being hidden by
  `ChainSyncOnly` filtering and misreported as `ErrAccountNotFound`.
- Deduplicate selectors that resolve to the same internal durable account
  identity (including matching `ByName` and `ByNumber` selectors for the same
  derived account) once at admission, preserving rename-safe horizon updates
  without exposing backend row or adapter IDs.
- Reject keyless raw-import pseudo-account aliases (`ImportedAddrAccount` /
  `"imported"`) as `AccountSelector` targets and remove unreachable keyless
  target branches from targeted horizon selection.
- Preserve Task 452's full-scan `NoChainSync` exclusion and Task 399 /
  `ADR 0005`'s wallet-wide persisted address and outpoint watch retention during
  targeted rescans while scoping derivation horizons strictly to the admitted
  durable accounts.
- Update maintained `Controller.Rescan` unit and integration tests where
  assertions observe synchronous target-admission errors; add no new recovery
  API or durable rescan job machinery.

## Suggested fix

Resolve `[]AccountSelector` against durable accounts (including `NoChainSync`
rows) at `Controller.Rescan` admission, enforce `ErrNoChainSyncRecoveryTarget`
and deduplication into a unique durable target set, and pass those resolved
targets into the async rescan worker (`ADR 0019`) so background horizon loading
operates on pre-admitted accounts while keeping wallet-wide persisted watches.

## Verification

- SQLite, PostgreSQL, and maintained kvdb tests cover derived `ByNumber` and
  `ByName` targets, numberless and depth-3-numbered imported XPub `ByName`
  targets, imported `ByNumber` rejection, renamed accounts, duplicate selectors
  resolving to one account, unknown targets, explicit `NoChainSync` targets, and
  raw-import alias rejection at `Controller.Rescan` call time.
- Regression coverage proves `Controller.Rescan` synchronously returns
  `errors.Is(err, wallet.ErrNoChainSyncRecoveryTarget)` for `NoChainSync`
  targets without launching a background scan, while full scans still exclude
  `NoChainSync` accounts and targeted scans keep wallet-wide persisted watches.

## Definition of done

`Controller.Rescan` validates and deduplicates `[]AccountSelector` targets
synchronously across SQLite, PostgreSQL, and maintained kvdb per Task 397's
amended `ADR 0004`, returning `ErrAccountNotFound` and
`wallet.ErrNoChainSyncRecoveryTarget` at call time while preserving `ADR 0005`
wallet-wide persisted watches and `ADR 0019` async scan execution.

[t341]: ../archive/tasks/341-public-role-contract.md
[t345]: ../archive/tasks/345-durable-watch-registration.md
[t397]: 397-semantic-recovery-targets-adr.md
[t399]: ../archive/tasks/399-zero-lookahead-persisted-targets.md
[t452]: ../archive/tasks/452-key-only-recovery-derivation.md
[pr1372]: https://github.com/btcsuite/btcwallet/pull/1372
[pr1603]: https://github.com/btcsuite/btcwallet/pull/1603
