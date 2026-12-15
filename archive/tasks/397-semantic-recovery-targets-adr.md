# Task 397 — define semantic-account recovery targets

Component: **ADR 0004 targeted-recovery contract**.

Type: **Design**.

Dependencies: **[Task 341][t341], [Task 387][t387], and [Task 400][t400]**.

## Supersession decision

Superseded on 2026-12-15: [PR #1603][pr1603], `ADR 0005`, and `ADR 0019`
already established the `AccountSelector` contract and async targeted rescan
architecture, eliminating the standalone Design gate. [Task 398][t398] owns
synchronous pre-scan target admission and folds the brief `ADR 0004`
documentation update directly into its implementation PR; this adds no
completion credit.

## Rationale

Merged [PR #1603][pr1603] switched `Controller.Rescan` to `[]AccountSelector`
(`ByName` for derived and imported XPub accounts; `ByNumber` for wallet-derived
accounts only), while [PR #1372][pr1372], `ADR 0005`, and `ADR 0019`
established asynchronous targeted rescans that retain wallet-wide persisted
address and UTXO watches and scope derivation horizons to the requested
accounts. However, `ADR 0004` still describes pre-`#1603` numeric scope targets
and individual address/script import targets rather than synchronous
`AccountSelector` admission rules.

## Details

- Amend `ADR 0004` (aligning with `ADR 0005` and `ADR 0019`) to specify
  `AccountSelector` targeted recovery: `ByName` selects derived or imported XPub
  accounts within a scope, and `ByNumber` selects wallet-derived accounts only
  per [#1603][pr1603].
- Reject SQL row IDs and kvdb adapter IDs as public identity.
- Specify synchronous pre-scan target resolution and admission at
  `Controller.Rescan` before an async rescan job is accepted, including target
  deduplication, `ErrAccountNotFound` on missing or imported-only numeric
  targets, `wallet.ErrNoChainSyncRecoveryTarget` on SQL `NoChainSync` accounts
  (with kvdb structurally excluded because it ignores `NoChainSync`), and
  accountless raw-import exclusion.
- State that accountless raw imports cannot be selected via `AccountSelector`;
  their already-persisted watches remain active during targeted scans per
  `ADR 0005`, while historical discovery of newly imported raw scripts uses an
  explicit full-wallet scan.
- Keep live-watch semantics delegated to `ADR 0005` and async rescan execution
  delegated to `ADR 0019`; leave durable rescan jobs out of scope.
- Reuse Task 341's `AccountSelector` and the existing `Controller.Rescan`
  request. This decision adds no recovery service; full-wallet recovery remains
  the existing fallback.

## Suggested fix

Amend `ADR 0004` with a synchronous `AccountSelector` admission table covering
derived numbered/named accounts, numberless and depth-3-numbered imported XPub
accounts, duplicate selectors for one durable account, `NoChainSync` rejection,
renamed accounts, and keyless raw imports.

## Verification

Compare the amended `ADR 0004` text against `ADR 0005`, `ADR 0019`,
[#1603][pr1603]'s `AccountSelector` rules, and current SQL and kvdb account
identities; prove every supported target is nameable without backend IDs and
every excluded shape fails synchronously with a deterministic error identity.

## Definition of done

Accepted `ADR 0004` text specifies synchronous `AccountSelector` targeted-rescan
admission aligned with [#1603][pr1603], `ADR 0005`, and `ADR 0019`, with no
production implementation changes included.

[t341]: 341-public-role-contract.md
[t387]: 387-account-creation-identity-adr.md
[t398]: ../../tasks/398-semantic-account-recovery-targets.md
[t400]: 400-live-watch-semantics-adr.md
[pr1372]: https://github.com/btcsuite/btcwallet/pull/1372
[pr1603]: https://github.com/btcsuite/btcwallet/pull/1603
