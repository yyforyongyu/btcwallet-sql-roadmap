# Task 494 — decode P2WSH multisig counts up to 20 in PSBT auth

Component: **PsbtManager existing-signature validation**.

Type: **Bug fix**.

Dependencies: **None**.

## Rationale

PR [#1400][pr1400] (Task 347) introduced `authorizeSignRecords` to verify
existing partial signatures before `PsbtManager.SignPsbt` trusts or signs an
input. On maintained `sql-wallet`, its `multisigKeys` helper still decodes only
small-integer opcodes `OP_1`..`OP_16`. Because `StandardVerifyFlags` permits
P2WSH multisig scripts with up to `txscript.MaxPubKeysPerMultiSig = 20` public
keys, valid 17-of-20 and other 17–20-key P2WSH inputs carrying valid existing
partial signatures are rejected by `PsbtManager.SignPsbt` with
`ErrInvalidSignatureRecord`.

## Details

- Update P2WSH multisig count decoding inside `package wallet` so
  `PsbtManager.SignPsbt` accepts valid existing ECDSA partial signatures for
  standard minimally pushed P2WSH multisig key counts `1..20` (up to
  `txscript.MaxPubKeysPerMultiSig`).
- Preserve valid foreign signature records and base-key derivation metadata
  byte-for-byte on accepted packets, and keep suppressing duplicate wallet
  signatures when a valid own signature is already present.
- Continue rejecting non-minimal count pushes (such as `OP_PUSHDATA1` for
  small counts or single-byte data pushes for `1..16`), counts `> 20`, and
  invalid existing signatures before key lookup or caller packet mutation.
- Keep all changes within `package wallet` existing-signature authorization and
  focused tests.
- Explicitly exclude Issue #59 Items 1–5 (`scriptSigChecks` spend-type scope,
  dead-branch `OP_0 OP_IF`, `Unknowns` signature keys, and PR #1400's documented
  limits), `P2TR`/Taproot script changes, `SignDigestIntent.Tweak`, co-signer
  pass-through, finalization, and Vault changes.

## Suggested fix

Extend `multisigKeys` in `wallet/psbt_sign_auth.go` to decode minimally pushed
multisig small integers up to `txscript.MaxPubKeysPerMultiSig` (`20`)—handling
`OP_1`..`OP_16` and minimal single-byte pushes `17..20`—while preserving
rejection of non-minimal pushes and counts outside `1..20`.

## Verification

- Extend the existing multisig table in `TestAuthorizeSignRecordsWitnessKeyUse`
  (reusing its existing multisig controls) with decoder-specific rows for valid
  1-of-17 and 1-of-20 multisigs, a negative count `> 20` case, and a negative
  non-minimal count-push case.
- Reuse existing `TestSignPsbtRejectsInvalidRecordBeforeKeyLookup` for
  before-key-lookup and no-caller-mutation ordering rather than adding duplicate
  ordering tests.

## Definition of done

Valid 1–20-key minimally pushed P2WSH multisigs pass existing-signature
authorization in `PsbtManager.SignPsbt`, non-minimal pushes and counts `> 20`
still fail with `ErrInvalidSignatureRecord` before key lookup or packet
mutation, focused `package wallet` tests pass, and no out-of-scope signing or
Vault changes are included.

[pr1400]: https://github.com/btcsuite/btcwallet/pull/1400
