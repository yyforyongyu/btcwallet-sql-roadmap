# Task 501 — measure Signer and SignPsbt performance

Component: **wallet Signer and PsbtManager benchmarks**.

Type: **Benchmark**.

Dependencies: **None**.

## Rationale

`wallet/signer_benchmark_test.go` already measures the five maintained-Wallet
kvdb `Signer` methods (`DerivePubKey`, `ECDH`, `SignDigest`, `ComputeRawSig`,
and `ComputeUnlockingScript`), which have no legacy Wallet counterparts, while
`PsbtManager.SignPsbt` and SQLite/PostgreSQL Vault-backed signing have no
measurements under `wallet/bench`.

## Details

- Follow the [scoped benchmark exception][backend-rule],
  `wallet/bench/AGENTS.md`, and
  `docs/developer/benchmark/{methodology,reproducibility,template}.md`.
  Reuse the SQL fixtures delivered by [PR #1448][pr1448], put new SQL
  benchmarks in `wallet/bench`, and keep `wallet/bench` free of kvdb or legacy
  compile-time dependencies.
- Reuse `wallet/signer_benchmark_test.go:19-883` for maintained-kvdb `Signer`
  baselines (`DerivePubKey`, `ECDH`, `SignDigest`, `ComputeRawSig`,
  `ComputeUnlockingScript`). Add a matched maintained-kvdb `SignPsbt`
  comparison benchmark in the comparison suite alongside its focused SQL
  benchmark in `wallet/bench`.
- Use maintained-Wallet kvdb as the percentage-change baseline across all six
  signing methods (no legacy Wallet counterpart exists for `Signer`, and
  `SignPsbt` aligns with maintained-kvdb signing).
- Measure untweaked local signing with pre-seeded Vault keys and deterministic
  unsigned PSBT or digest inputs; clone mutable packets and reset any signing
  inputs outside timed regions. Explicitly exclude merged PR #1577 co-signer
  pass-through and merged PR #1585 `SignDigestIntent.Tweak` from the matched
  baseline.
- Leave signature correctness and authorization assertions to unit/integration
  tests; fail immediately on setup or signing errors.
- Start with the smallest dataset and one selected case: build the code, run
  relevant tests, smoke-run that case, and obtain explicit user approval before
  running full datasets, all cases, or full profile captures.
- Collect separate unprofiled timing runs (`ns/op`, `B/op`, `allocs/op`) and
  separate CPU/memory `pprof` captures in a common Docker environment, adding
  six concise method records (`derive_pub_key.md`, `ecdh.md`, `sign_digest.md`,
  `compute_raw_sig.md`, `compute_unlocking_script.md`, and `sign_psbt.md`)
  under `docs/developer/benchmark/` following `template.md` (`Summary`,
  `Benchmark Results` with ratio symbols, `Notes`, plus shared tables in
  `methodology.md` and `reproducibility.md`).
- Exclude production changes, performance tuning, concurrency benchmarks,
  fixture-correctness tests, and custom reporting frameworks.

## Suggested fix

Port the deterministic `Signer` workloads from `wallet/signer_benchmark_test.go`
to `wallet/bench` using the shared Vault-seeded SQL fixtures, and pair a new
maintained-kvdb `SignPsbt` case with an identical SQL loop using untimed packet
cloning.

## Verification

- Build, run relevant tests, and smoke-run the smallest signing case before
  requesting explicit user approval for all six methods and profiles.
- After approval, run all six methods across maintained kvdb, SQLite, and
  PostgreSQL in Docker and capture separate CPU/memory `pprof` profiles.
- Verify all six method records and shared docs match `template.md`, reproduce
  with recorded commands, and keep `wallet/bench` free of kvdb dependencies.

## Definition of done

The five `Signer` methods and `PsbtManager.SignPsbt` have focused SQL
benchmarks in `wallet/bench`, matched maintained-kvdb baselines, separate
CPU/memory profiles, and six template-compliant method records after explicit
user approval, with zero production changes.

[backend-rule]: ../AGENTS.md#scope-rules
[pr1448]: https://github.com/btcsuite/btcwallet/pull/1448
