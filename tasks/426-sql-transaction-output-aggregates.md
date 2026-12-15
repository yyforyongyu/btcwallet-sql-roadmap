# Task 426 — validate SQL tx output amounts on ingestion

Component: **SQL TxStore output amount validation**.

Type: **Bug fix**.

Dependencies: **None**.

## Rationale

On `master`, `validateCreateTxParams` checks tx shape and duplicate inputs but
not output amounts. Maintained publication records txns before broadcasting
them, so authoring checks alone cannot prevent invalid individual or aggregate
outputs from becoming durable through SQL ingestion. `checkMempool` permits
publication when the chain backend lacks a mempool precheck (such as Neutrino),
and `recordTxAndCredits` commits published credits before sending the tx.
Rejecting invalid output amounts at the shared SQL ingestion boundary prevents
crafted or malformed external txns from persisting invalid credits.

## Details

- Require every decoded output and its checked cumulative total to remain in
  `0..MaxSatoshi` before tx effects are written.
- Reuse the shared direct and batch admission boundary reached by maintained
  publication and scan writes. Future migration must consume that same
  boundary; its implementation is not part of this task.
- Apply identical validation on SQLite and PostgreSQL, preserving atomic
  batch failure and useful tx and output diagnostics.
- Explicitly exclude startup-time scanning of already-persisted SQL wallets,
  amount `CHECK` constraints, schema migrations, general audit frameworks,
  input normalization, amount repair, authoring arithmetic, input-source
  totals, fees, UTXO-row amount constraints, script execution, and consensus
  redesign.

## Suggested fix

Extend the existing shared `NewCreateTxRequest`/`validateCreateTxParams`
admission with checked output bounds before either dialect mutates state.
Reuse it for direct and batch writes rather than adding another validator per
public entry point.

## Verification

- On both SQL dialects, direct and batch ingestion accept ordinary, zero, and
  exact-maximum output sets.
- Negative, individual-over-maximum, overflow, and aggregate-over-maximum
  values leave no raw tx or related row; an invalid batch member leaves no
  partial batch.
- Exercise the maintained publication path to prove invalid external input
  is rejected before durable tx effects, without a new fault seam.

## Definition of done

Maintained SQL ingestion rejects invalid individual and aggregate output
amounts through the shared admission boundary on SQLite and PostgreSQL with
identical backend behavior and focused rollback evidence. No startup scan,
schema change, audit framework, graph, policy, or authoring redesign is
included.
