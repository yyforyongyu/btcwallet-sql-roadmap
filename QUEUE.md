# Task delivery phases

The numbered roadmap contains **178 tasks**: **26 open**, **123 done**,
**27 superseded**, and **2 deferred**. With **260 ad hoc tasks**, that is
**438 tracked tasks** and **383 completed** overall.

Task files own scope and dependencies; [ACTIVE.md](ACTIVE.md) owns claims and
PRs. Tables show open dependencies only. See [AGENTS.md](AGENTS.md) for task
completion and ad hoc accounting.

With `sql-wallet` merged into `btcsuite/btcwallet` `master` on 2026-12-08 and
the `lnd` port merged into `lightningnetwork/lnd` `master` on 2026-12-10, Phases
1, 2A, 2B, and 3 are closed (`0 open`), all remaining open tasks are
consolidated in Phase 4, and every open numbered task is active in
[ACTIVE.md](ACTIVE.md). Historical phase numbers on `Done` and `Superseded`
entries remain unchanged. Placement changes no task scope, dependency, claim, or
PR.

Task 487's compile proof was accepted on 2026-11-02 at pinned lnd revision
`568016a2bc51d3d43ba3e584522282fc7ded40db`. This task-specific completion
decision does not claim that its Wallet PoC dependencies or lnd PR #77 have
merged. Task 470 carried the adapter work through upstream prep PRs
[lnd #11652][lnd11652], [#11653][lnd11653], [#11654][lnd11654],
[#11657][lnd11657], [#11658][lnd11658], and [#11667][lnd11667] (lnd milestone
v0.22.0) and completed on 2026-12-04. The lnd port merged into lnd `master` on
2026-12-10 through [lnd #11717][lnd11717], [#11718][lnd11718], and
[#11719][lnd11719], which carry the work of [yyforyongyu/lnd #82][lnd82]
(closed as done on 2026-12-11).

## Phase 1 — final SQL schema and lnd compilation · 0 open

Completed prior to merging `sql-wallet` into `master`: accepted SQL account,
import, and lease schema changes, fresh creation and unchanged reopen across
SQLite and PostgreSQL using the existing migration loader, and `lnd` compilation
against the maintained Wallet.

| Task | Status | Component | Type | Outcome | Open dependencies |
| --- | --- | --- | --- | --- | --- |

## Phase 2A — bugs and gaps · 0 open

Completed pre-merge correctness and contract fixes across Manager fan-out,
storage transaction isolation, authoring, signing, and synchronization.

| Task | Status | Component | Type | Outcome | Open dependencies |
| --- | --- | --- | --- | --- | --- |

## Phase 2B — verification · 0 open

Completed pre-merge integration tests, multi-Wallet scenarios, compatibility
suites, startup sync benchmarks, and core read benchmarks. Remaining write,
signing, and lease-listing SQL benchmarks now live in Phase 4.

| Task | Status | Component | Type | Outcome | Open dependencies |
| --- | --- | --- | --- | --- | --- |

## Phase 3 — legacy-to-native SQL migration · 0 open

Consolidated into Phase 4 after the `sql-wallet` and `lnd` merges so all
remaining post-merge delivery sits in the final phase.

| Task | Status | Component | Type | Outcome | Open dependencies |
| --- | --- | --- | --- | --- | --- |

## Phase 4 — post-merge hardening, benchmarks, and migration · 26 open

All remaining open tasks on `master`: post-merge hardening fixes, features, and
design contracts; remaining SQL write, signing, and lease-listing benchmarks
under the [scoped execution exception](AGENTS.md#scope-rules) reusing
[PR #1448][pr1448] fixtures in `wallet/bench`; and legacy bbolt/SQL-to-native
SQL migration gated by atomic genesis and contextual `Manager.Create`. Task
types, scopes, dependencies, and evidence requirements are unchanged.

| Task | Status | Component | Type | Outcome | Open dependencies |
| --- | --- | --- | --- | --- | --- |
| [Task 335][t335] | open | Bbolt migration source snapshot | Migration | Validate an immutable bbolt wallet source | — |
| [Task 358][t358] | open | Manager.Create | Gap fix | Make Manager creation cancellable | — |
| [Task 373][t373] | open | Legacy migration wallet, account, and secret extraction | Migration | Extract legacy wallet, account, and secret state | 335 |
| [Task 374][t374] | open | Legacy migration transaction and sync extraction | Migration | Extract legacy transaction and sync state | 473 |
| [Task 375][t375] | open | SQLite migration importer | Migration | Import one legacy snapshot into SQLite | 374 |
| [Task 376][t376] | open | Manager.Create legacy conversion mode | Migration | Convert a legacy wallet through Manager.Create | 358, 375 |
| [Task 398][t398] | open | Controller and Syncer recovery account selection | Gap fix | Validate semantic account recovery targets synchronously | — |
| [Task 426][t426] | open | SQL TxStore output amount validation | Bug fix | Validate SQL tx output amounts on ingestion | — |
| [Task 473][t473] | open | Legacy migration address and script extraction | Migration | Extract legacy address and script state | 373 |
| [Task 476][t476] | open | Legacy migration source adapter | Migration | Read legacy SQL walletdb sources | 374 |
| [Task 477][t477] | open | PostgreSQL migration importer | Migration | Import a legacy snapshot into PostgreSQL | 374 |
| [Task 485][t485] | open | Manager.Create legacy conversion selection | Migration | Convert legacy SQL wallets through Manager | 376, 476, 477 |
| [Task 493][t493] | open | TxReader public fee contract | Feature | Distinguish unknown transaction fees from known zero fees | — |
| [Task 494][t494] | open | PsbtManager existing-signature validation | Bug fix | Decode P2WSH multisig counts up to 20 in PSBT auth | — |
| [Task 495][t495] | open | Wallet transaction history retention and GC policy | Design | Design safe GC for retained failed transactions | — |
| [Task 496][t496] | open | Wallet ChainNotifier and ChainReader contract | Design | Design wallet ChainNotifier and ChainReader contract | — |
| [Task 497][t497] | open | wallet TxPublisher benchmarks | Benchmark | Measure Broadcast performance | — |
| [Task 498][t498] | open | wallet AddressManager benchmarks | Benchmark | Measure NewAddress and AllocateNextKey performance | — |
| [Task 499][t499] | open | wallet UtxoManager benchmarks | Benchmark | Measure LeaseOutput and ReleaseOutput performance | — |
| [Task 500][t500] | open | wallet TxCreator and PsbtManager benchmarks | Benchmark | Measure CreateTransaction and FundPsbt performance | — |
| [Task 501][t501] | open | wallet Signer and PsbtManager benchmarks | Benchmark | Measure Signer and SignPsbt performance | — |
| [Task 502][t502] | open | wallet TxWriter benchmarks | Benchmark | Measure LabelTx and DeleteUnconfirmedTx performance | — |
| [Task 503][t503] | open | wallet AddressManager benchmarks | Benchmark | Measure ScriptForOutput performance | — |
| [Task 504][t504] | open | wallet AccountManager benchmarks | Benchmark | Measure NewAccount and ImportAccount performance | — |
| [Task 505][t505] | open | AccountManager imported-account removal | Feature | Remove imported watch-only accounts | — |
| [Task 506][t506] | open | wallet UtxoManager benchmarks | Benchmark | Measure ListLeasedOutputs performance | — |

## Conditional route state

Modern kvdb remains supported for the current release (N) and the next (N+1).
Task 353 is deferred to no earlier than N+2 and still requires verified
migration, consumer cutover, and explicit approval. Migration does not imply
retirement. Keep current kvdb behavior and shared three-backend verification;
do not remove pending kvdb clauses in anticipation of future retirement.

## Maintaining the roadmap

Follow [AGENTS.md](AGENTS.md#completing-a-task) when completing a task. Preserve
its phase, track, or category in Done and list each task exactly once. Older
Done and Superseded placements remain historical; do not rephase them here.

## Deferred · 2

These tasks remain valid but are outside this release roadmap. They are not
done or superseded; reactivation preserves the original task number.

| Task | Type | Outcome | Reactivation gate |
| --- | --- | --- | --- |
| [Task 352][t352] | Bug fix | Contain uncertain kvdb passphrase rotation | Explicit approval for a future-cycle kvdb passphrase-containment effort |
| [Task 353][t353] | Migration | Retire kvdb from the modern wallet API | No earlier than N+2; verified migration, consumer cutover, and explicit retirement approval |

## Superseded · 27

Former phases record the historical map at supersession, not the current
delivery grouping. These tasks have no current delivery phase.

| Task | Former phase | Component | Type | Outcome | Replacement |
| --- | ---: | --- | --- | --- | --- |
| [Task 336][t336] | 5 | Controller and Wallet passphrase test suite | Test | Remove redundant Wallet passphrase tests | Required test updates stay with their production changes in Tasks 382–385 |
| [Task 349][t349] | 3 | TxStore internal invalidation workflow | Gap fix | Implement idempotent transaction invalidation | Existing SQL Store behavior; [Task 412][t412] owns maintained public exposure |
| [Task 364][t364] | 1 | SQL live-watch persistence | Gap fix | Persist ordered SQL live-watch obligations | Accepted fail-stop/startup-reconstruction decision eliminates delivery persistence; [Task 402][t402] retains live registration |
| [Task 381][t381] | 3 | RecoveryState public contract and internal Syncer adapter | Refactor | Hide recovery adapter identity | Accepted decision to retain the current shape until a concrete public need exists |
| [Task 422][t422] | 1 | Manager.Load | Gap fix | Make Manager loading cancellable | [Tasks 331][t331] and [459][t459] |
| [Task 368][t368] | 1 | Maintained Wallet lifecycle public API cutover | Bug fix | Make Wallet lifecycle Manager-internal | [Task 331][t331] |
| [Task 394][t394] | 1 | AddressStore ownership resolution and transaction ingestion | Gap fix | Exclude key-only locators from wallet ownership | Accepted `NoChainSync` ownership decision; [Task 395][t395] owns separate allocation only |
| [Task 351][t351] | 4 | SQL UTXO and lease schema | Bug fix | Bind SQL UTXOs to wallet tenancy | Accepted decision to preserve existing tenancy triggers and scoped writers; no new tenancy representation |
| [Task 361][t361] | 2A | modern kvdb public derivation adapter | Gap fix | Support kvdb imported-XPub derivation | Existing Tasks 337/441 behavior and shared itest eliminate duplicate kvdb work; no new completion credit |
| [Task 362][t362] | 2A | Controller and LegacyWalletVault | Bug fix | Return a definitive kvdb passphrase result | Accepted decision to remove the separate backend delivery layer; shared result handling stays in [Task 338][t338] and kvdb containment in [Task 352][t352] |
| [Task 409][t409] | 4 | SQL TxStore input-graph representation | Refactor | Simplify transaction input graph reads | Existing raw graph reads satisfy current consumers; accepted decision eliminates another representation |
| [Task 413][t413] | 4 | Wallet-owned SQL UTXO spend assignment | Bug fix | Validate exact UTXO spending inputs | Existing exact-outpoint checks and replay regression eliminate duplicate identity work; concurrent ordering stays in [Task 410][t410] |
| [Task 414][t414] | 4 | SQL UTXO amount integrity backstop | Refactor | Bound persisted SQL UTXO amounts | Accepted decision eliminates an optional SQL amount backstop; raw-output admission stays in [Task 426][t426] |
| [Task 416][t416] | 2B | wallet benchmark infrastructure | Benchmark | Provide minimal three-backend benchmark setup | Combined into [Task 471][t471]; shared setup is exercised by the first real measurement |
| [Task 418][t418] | 2B | wallet UtxoManager benchmarks | Benchmark | Measure ListUnspent performance | Combined into [Task 471][t471]; shared setup is exercised by the first real measurement |
| [Task 348][t348] | 2A | PsbtManager and AddressManager | Bug fix | Watch PSBT change before returning funding | [Task 474][t474] consolidates the missing authored-change watch calls |
| [Task 363][t363] | 2A | recovery horizon derivation | Bug fix | Bound aggregate recovery derivation work | Accepted decision retains caller-selected lookahead without a fixed aggregate cap; no replacement |
| [Task 366][t366] | 2A | Manager and SQL Store genesis result | Bug fix | Reconcile ambiguous SQL genesis commits | Accepted decision uses atomic genesis and conservative commit errors, not automatic readback; Tasks 329/358 retain their outcomes |
| [Task 371][t371] | 2A | SQL Store canonical chain state | Bug fix | Serialize canonical chain-frontier mutation | Accepted decision uses existing Wallet checkpoints, not a persisted Manager frontier; Tasks 370/372/423 retain coordination |
| [Task 408][t408] | 2A | TxCreator and AddressManager | Bug fix | Watch direct transaction change before return | [Task 474][t474] consolidates the missing authored-change watch calls |
| [Task 386][t386] | 4 | Wallet-facing Vault and runtimeCache secret interfaces | Refactor | Remove raw Wallet secret seams | Accepted decision eliminates standalone cleanup; Tasks 382–385 remove their newly unused seams |
| [Task 486][t486] | 1 | SQLite and PostgreSQL schema initialization | Migration | Consolidate initial SQL schema before master merge | Accepted decision preserves separate SQL files and the existing loader; schema changes stay with Tasks 391, 478, 480, and 481; fresh creation and unchanged reopen remain pre-merge checks |
| [Task 338][t338] | 2A | Controller | Bug fix | Latch accepted passphrase results | Accepted caller-cancelable observation replaces unconditional waiting; [Task 488][t488] owns input buffers and [Task 489][t489] owns shutdown context; [PR #1421][pr1421] closed unmerged |
| [Task 424][t424] | 2A | ADR 0006 transaction and UTXO integrity contract | Design | Define transaction and UTXO integrity ownership | Accepted decision eliminates the standalone ADR; ordering evidence and correction stay in [Task 410][t410], with isolation policy in [Task 454][t454]; PR #1343 closed unmerged |
| [Task 397][t397] | 4 | ADR 0004 targeted-recovery contract | Design | Define semantic-account recovery targets | Accepted decision eliminates the standalone Design gate after PR #1603, ADR 0005, and ADR 0019; [Task 398][t398] owns synchronous admission and folds in the brief ADR 0004 update |
| [Task 411][t411] | 4 | Wallet-owned SQL transaction ingestion | Bug fix | Refuse stored unconfirmed children of terminal parents at SQL activation | Accepted decision eliminates the startup scan because PR #1512 and [Task 410][t410] merged before `v0.19.0` shipped native SQL; no pre-#1512 production SQL wallets exist |
| [Task 457][t457] | 4 | Manager Start and process-local database ownership | Feature | Enforce one process-local Manager per database | Accepted decision drops the optional process-local guard (does not cover cross-process access and depends on incomplete path/DSN normalization); no replacement |

## Done · 123

**383 completed: 123 numbered tasks and 260 ad hoc PRs.** Each closing PR counts
once. Ad hoc entries have no task file or retrospective phase; they record
additional delivered work, not progress against a numbered phase gate.

Task 487 is the explicit compile-proof exception: accepted build evidence,
not a merged PR, closes that milestone. Its archived task records the pins,
passing compile checks and remaining runtime/merge limitations.

### Numbered tasks

| Task | Phase | Component | Type | Outcome | Closing PR |
| --- | ---: | --- | --- | --- | --- |
| [Task 329][t329] | 4 | Manager SQL genesis and SQL Store | Bug fix | Commit SQL wallet genesis atomically | [#1605][pr1605] |
| [Task 330][t330] | 2A | Manager | Bug fix | Reject duplicate wallet creation | [#1415][pr1415] |
| [Task 331][t331] | 1 | Manager lifecycle, public API cutover, and Store ownership | Bug fix | Make Manager the sole lifecycle authority | [#1328][pr1328] |
| [Task 332][t332] | 1 | Manager, AccountManager, and AddressManager | Gap fix | Define watch-only and script-import policy | [#1320][pr1320] |
| [Task 333][t333] | 1 | Manager and integration-test harness | Gap fix | Add PostgreSQL Manager and harness support | [#1303][pr1303] |
| [Task 334][t334] | 1 | SQL wallet architecture documentation | Design | Define aggregate Manager and shared-chain ownership | [#1323][pr1323] |
| [Task 337][t337] | 1 | Wallet and Signer public derivation | Bug fix | Restore SQL imported-XPub public derivation | [#1324][pr1324] |
| [Task 339][t339] | 1 | TxReader | Gap fix | Define public transaction visibility and status | [#1330][pr1330] |
| [Task 340][t340] | 1 | Manager and SQL Store | Bug fix | Bind SQL databases to schema and network identity | [#1345][pr1345] |
| [Task 341][t341] | 1 | wallet-owned account identity types | Gap fix | Define semantic account identity | [#1313][pr1313] |
| [Task 342][t342] | 1 | wallet configuration | Bug fix | Accept bounded recovery windows | [#1335][pr1335] |
| [Task 343][t343] | 1 | AccountManager root-derived creation and SQL AccountStore | Gap fix | Create next-or-exact root-derived accounts | [#1369][pr1369] |
| [Task 344][t344] | 1 | AddressManager receiving batches and SQL AddressStore | Gap fix | Allocate receiving-address batches atomically | [#1379][pr1379] |
| [Task 345][t345] | 1 | SQL account schema and AccountStore persistence | Gap fix | Persist SQL account NoChainSync state | [#1365][pr1365] |
| [Task 346][t346] | 2 | PsbtManager packet validation and transformation | Bug fix | Preserve PSBT metadata during funding | [#1359][pr1359] |
| [Task 347][t347] | 2A | PsbtManager existing-signature validation | Bug fix | Authorize existing PSBT signatures | [#1400][pr1400] |
| [Task 350][t350] | 4 | PostgreSQL Store | Refactor | Use native pgx for PostgreSQL storage | [#1321][pr1321] |
| [Task 354][t354] | 4 | ADR 0010 secret-use contract | Design | Define Vault secret-operation ownership | [#1486][pr1486] |
| [Task 355][t355] | 2 | TxCreator and the `txsizes` module | Bug fix | Correct transaction size accounting | [#1338][pr1338] |
| [Task 356][t356] | 2A | TxCreator, PsbtManager, and Wallet-owned address storage | Bug fix | Defer change-script allocation until viable | [#1453][pr1453] |
| [Task 357][t357] | 2 | `txauthor` and TxCreator | Bug fix | Validate transaction output and fee arithmetic | [#1348][pr1348] |
| [Task 359][t359] | 1 | Manager and SQL Store design | Design | Revalidate database identity design | [#1319][pr1319] |
| [Task 360][t360] | 1 | ADR 0013 and the modern kvdb adapter contract | Design | Document kvdb adapter identity | [#1308][pr1308] |
| [Task 365][t365] | 2A | Manager creation preflight | Bug fix | Validate wallet genesis key identities | [#1423][pr1423] |
| [Task 367][t367] | 2A | Manager and WalletVault genesis preparation | Bug fix | Bound SQL genesis secret lifetime | [#1414][pr1414] |
| [Task 369][t369] | 2B | Controller | Test | Reject repeated Wallet unlocks without resetting timeout | [#1460][pr1460] |
| [Task 370][t370] | 2A | Manager chain-event fanout and Wallet processors | Refactor | Fan out ordered Manager chain events | [#1449][pr1449] |
| [Task 372][t372] | 2A | Manager chain dispatcher and SQL Store rollback | Bug fix | Coordinate multi-Wallet rollback | [#1435][pr1435] |
| [Task 377][t377] | 1 | AccountManager public result contract | Gap fix | Make AccountManager results wallet-owned | [#1329][pr1329] |
| [Task 378][t378] | 1 | AccountManager public error boundary | Bug fix | Translate AccountManager backend errors | [#1358][pr1358] |
| [Task 379][t379] | 1 | Manager Load public error boundary | Bug fix | Translate Manager load not-found errors | [#1331][pr1331] |
| [Task 380][t380] | 1 | AddressManager GetAddressInfo error boundary | Bug fix | Translate address lookup errors | [#1332][pr1332] |
| [Task 382][t382] | 4 | AccountManager and account-derivation Vault operation | Refactor | Move account derivation into the Vault | [#1560][pr1560] |
| [Task 383][t383] | 4 | AddressManager ScriptForOutput and script Vault operation | Refactor | Resolve output scripts through the Vault | [#1488][pr1488] |
| [Task 384][t384] | 4 | Signer and primitive key-use Vault operations | Refactor | Route safe signing through the Vault | [#1509][pr1509] (related [#1508][pr1508]) |
| [Task 385][t385] | 4 | UnsafeSigner raw private-key boundary | Refactor | Isolate UnsafeSigner key extraction | [#1558][pr1558] |
| [Task 387][t387] | 1 | ADR 0012 and ADR 0013 account-creation contract | Design | Define account identity and chain-sync policy | [#1342][pr1342] |
| [Task 388][t388] | 1 | AccountStore account-creation admission | Bug fix | Reject colliding runtime account XPub identities | [#1394][pr1394] |
| [Task 389][t389] | 2A | AccountManager SQL account-creation results | Bug fix | Report uncertain account commits truthfully | [#1422][pr1422] |
| [Task 390][t390] | 1 | AccountManager custom scope and SQL key-scope/account mutation | Gap fix | Create root-derived accounts in custom scopes | [#1371][pr1371] |
| [Task 391][t391] | 1 | AccountManager and SQL account, address, and UTXO identity shape | Gap fix | Create exact path-bound XPub accounts | [#1408][pr1408] |
| [Task 392][t392] | 1 | AccountManager and SQL AccountStore create inputs | Gap fix | Carry NoChainSync through account creation | [#1366][pr1366] |
| [Task 393][t393] | 1 | AddressManager receiving APIs and AddressStore account lookup | Gap fix | Guard receiving APIs for NoChainSync accounts | [#1367][pr1367] |
| [Task 395][t395] | 1 | AddressManager key allocation and SQL branch-counter mutation | Gap fix | Add AllocateNextKey for durable key allocation | [#1386][pr1386] |
| [Task 396][t396] | 1 | AddressManager count-one semantics | Bug fix | Make NewAddress return the oldest unused address | [#1399][pr1399] |
| [Task 399][t399] | 1 | Syncer recovery initialization and account-scoped Store reads | Bug fix | Isolate persisted targets in zero-lookahead recovery | [#1372][pr1372] |
| [Task 400][t400] | 1 | ADR 0004 and ADR 0005 synchronization contract | Design | Separate live watches from historical recovery | [#1322][pr1322] |
| [Task 401][t401] | 1 | chain interface and Neutrino/btcd/bitcoind adapters | Gap fix | Add an idempotent live-tip-only chain watch | [#1344][pr1344] |
| [Task 402][t402] | 1 | Wallet synchronization and live-watch readiness | Gap fix | Establish live watches from persisted Wallet data | [#1380][pr1380] |
| [Task 403][t403] | 1 | AddressManager SQL raw-import mutation | Bug fix | Register raw imports before public success | [#1410][pr1410] |
| [Task 404][t404] | 2 | TxCreator and PsbtManager input-source adapters | Bug fix | Validate Wallet transaction input amounts | [#1357][pr1357] |
| [Task 405][t405] | 2A | PsbtManager and UTXO Store funding admission | Gap fix | Reserve PSBT funding inputs atomically | [#1431][pr1431] |
| [Task 406][t406] | 2A | PsbtManager private failure cleanup and UTXO Store | Gap fix | Clean up failed PSBT funding leases | [#1462][pr1462] |
| [Task 407][t407] | 2A | PsbtManager FinalizePsbt | Bug fix | Authorize PSBT auto-finalization | [#1513][pr1513] |
| [Task 410][t410] | 2A | Wallet-owned SQL transaction mutation ordering | Bug fix | Coordinate transaction graph mutations | [#1442][pr1442] |
| [Task 412][t412] | 1 | TxWriter transaction invalidation | Gap fix | Expose transaction invalidation on TxWriter | [#1388][pr1388] |
| [Task 415][t415] | 1 | UtxoManager integration tests | Test | Cover public UTXO contracts end to end | [#1307][pr1307] |
| [Task 417][t417] | 2B | Manager lifecycle and Syncer benchmarks | Benchmark | Measure start-to-synced performance | [#1455][pr1455] |
| [Task 419][t419] | 2B | wallet AddressManager benchmarks | Benchmark | Measure address-read performance | [#1433][pr1433] |
| [Task 420][t420] | 2B | wallet TxReader benchmarks | Benchmark | Measure transaction-read performance | [#1433][pr1433] |
| [Task 421][t421] | 2 | WalletVault and SQL wallet-secret persistence | Bug fix | Reconcile SQL passphrase commits | [#1341][pr1341] |
| [Task 423][t423] | 2A | SQL Manager chain source and dispatcher wiring | Refactor | Cut over Manager chain notification ownership | [#1520][pr1520] |
| [Task 425][t425] | 2 | Wallet transaction-authoring wrapper boundary | Refactor | Isolate shared transaction authoring from wrapper watch and lease effects | [#1327][pr1327] |
| [Task 427][t427] | 1 | Controller credential integration tests | Test | Cover remaining Controller credential contracts | [#1349][pr1349] |
| [Task 428][t428] | 2B | Controller Resync and Rescan integration tests | Test | Cover Controller resync and rescan contracts | [#1463][pr1463] |
| [Task 429][t429] | 1 | AccountManager mutation integration tests | Test | Cover public account mutation contracts | [#1326][pr1326] |
| [Task 430][t430] | 1 | AccountManager query integration tests | Test | Cover public account query contracts | [#1389][pr1389] |
| [Task 431][t431] | 1 | AddressManager allocation and lookup integration tests | Test | Cover address allocation and lookup contracts | [#1407][pr1407] |
| [Task 432][t432] | 2B | AddressManager import and script integration tests | Test | Cover address import and script contracts | [#1501][pr1501] |
| [Task 433][t433] | 1 | Wallet sync-state publication and integration-test harness | Test | Enforce the wallet sync test boundary | [#1314][pr1314] |
| [Task 434][t434] | 1 | TxCreator integration tests | Test | Cover transaction creation contracts | [#1316][pr1316] |
| [Task 435][t435] | 1 | TxPublisher integration tests | Test | Cover transaction publication contracts | [#1334][pr1334] |
| [Task 436][t436] | 1 | TxReader integration tests | Test | Cover transaction read contracts | [#1346][pr1346] |
| [Task 437][t437] | 1 | TxWriter integration tests | Test | Cover transaction label contracts | [#1347][pr1347] |
| [Task 438][t438] | 2B | PsbtManager packet integration tests | Test | Cover PSBT decoration and combination contracts | [#1480][pr1480] |
| [Task 439][t439] | 2B | PsbtManager funding integration tests | Test | Cover PSBT funding contracts | [#1472][pr1472] |
| [Task 440][t440] | 2B | PsbtManager signing integration tests | Test | Cover PSBT signing and finalization contracts | [#1481][pr1481] |
| [Task 441][t441] | 1 | Signer derivation integration tests | Test | Cover public derivation and ECDH contracts | [#1374][pr1374] |
| [Task 442][t442] | 1 | Signer signature integration tests | Test | Cover public signing contracts | [#1384][pr1384] |
| [Task 443][t443] | 1 | UnsafeSigner integration tests | Test | Cover UnsafeSigner extraction contracts | [#1383][pr1383] |
| [Task 444][t444] | 2B | public wallet receive scenario | Test | Cover new-account receipt and reload | [#1457][pr1457] |
| [Task 445][t445] | 2B | public account signing scenario | Test | Cover new-account signing identity | [#1471][pr1471] |
| [Task 446][t446] | 2B | public transaction spend scenario | Test | Cover authored-spend publication and reload | [#1444][pr1444] |
| [Task 447][t447] | 2B | public PSBT workflow scenario | Test | Cover the complete PSBT workflow | [#1524][pr1524] |
| [Task 448][t448] | 2B | public Wallet reorganization scenario | Test | Cover synchronization and rollback | [#1458][pr1458] |
| [Task 449][t449] | 2B | multi-Wallet SQL integration scenario | Test | Cover multi-Wallet SQL isolation | [#1564][pr1564] |
| [Task 450][t450] | 2B | bitcoind compatibility integration scenario | Test | Compare public wallet state with bitcoind | [#1470][pr1470] |
| [Task 451][t451] | 2B | integration-test CI matrix and chain daemon provisioning | Test | Run itests across supported chain releases | [#1500][pr1500] |
| [Task 452][t452] | 1 | Syncer positive-lookahead account admission and enumeration | Gap fix | Exclude NoChainSync accounts from recovery | [#1368][pr1368] |
| [Task 453][t453] | 1 | Manager Wallet cache publication | Bug fix | Serialize Manager Wallet publication | [#1336][pr1336] |
| [Task 454][t454] | 2A | PostgreSQL Store transaction runtime | Bug fix | Make PostgreSQL transaction isolation explicit | [#1447][pr1447] |
| [Task 455][t455] | 1 | Wallet Controller synchronization information | Bug fix | Report exact wallet synchronization status | [#1363][pr1363] |
| [Task 456][t456] | 1 | ManagerConfig and managed Wallet construction | Refactor | Centralize managed Wallet runtime configuration | [#1353][pr1353] |
| [Task 458][t458] | 1 | Wallet lifecycle state and maintained public Wallet components | Bug fix | Drain Wallet calls during terminal stop | [#1354][pr1354] |
| [Task 459][t459] | 1 | Manager startup Wallet discovery and assembly | Gap fix | Assemble durable Wallets for Manager startup | [#1356][pr1356] |
| [Task 460][t460] | 4 | AccountManager sequential creation and SQL AccountStore cursor | Bug fix | Make sequential account allocation invalid-child safe | [#1579][pr1579] |
| [Task 461][t461] | 1 | AddressManager batch integration tests | Test | Cover public address batch contracts | [#1393][pr1393] |
| [Task 462][t462] | 2B | AccountManager mutation-error integration tests | Test | Complete missing account mutation error evidence | [#1466][pr1466] |
| [Task 463][t463] | 2B | UtxoManager path-bound account integration tests | Test | Verify path-bound UTXO account identity | [#1459][pr1459] |
| [Task 464][t464] | 2B | AccountManager NoChainSync query integration tests | Test | Verify true-value lists and path-bound account queries | [#1445][pr1445] |
| [Task 465][t465] | 1 | AddressManager AllocateNextKey integration tests | Test | Verify durable key allocation results | [#1392][pr1392] |
| [Task 466][t466] | 2B | AddressManager final count-one integration tests | Test | Verify final oldest-unused allocation | [#1446][pr1446] |
| [Task 467][t467] | 1 | wallet public durable-mutation error identity | Gap fix | Define the indeterminate commit identity | [#1355][pr1355] |
| [Task 468][t468] | 1 | AccountManager NoChainSync creation admission | Gap fix | Activate NoChainSync account creation | [#1369][pr1369] |
| [Task 469][t469] | 2A | PsbtManager and Signer effective-key signing | Bug fix | Sign PSBT inputs with effective keys | [#1437][pr1437] |
| [Task 470][t470] | 2A | lnd Wallet integration | Gap fix | Complete lnd Wallet runtime parity | [#1568][pr1568] |
| [Task 471][t471] | 2B | wallet UtxoManager benchmarks | Benchmark | Measure SQL ListUnspent with kvdb baselines | [#1433][pr1433] |
| [Task 472][t472] | 2B | multi-Wallet SQL rescan integration scenario | Test | Isolate historical rescans from live Wallets | [#1566][pr1566] |
| [Task 475][t475] | 1 | Wallet transaction notifications | Gap fix | Deliver wallet transaction subscriptions | [#1426][pr1426] |
| [Task 478][t478] | 1 | UtxoManager lease policy and stores | Gap fix | Retain spend-confirmation leases | [#1413][pr1413] |
| [Task 479][t479] | 1 | AccountManager custody and Wallet results | Gap fix | Mix imported XPub and signing accounts | [#1411][pr1411] |
| [Task 480][t480] | 1 | AddressManager raw imports and SQL address ownership | Gap fix | Own raw imports in one signing wallet | [#1412][pr1412] |
| [Task 481][t481] | 1 | AccountManager and SQL account address schema | Bug fix | Preserve imported account address schema | [#1409][pr1409] |
| [Task 474][t474] | 2A | PsbtManager and TxCreator change registration | Bug fix | Watch authored change before returning | [#1419][pr1419] |
| [Task 482][t482] | 2A | PsbtManager imported-input decoration | Gap fix | Fund imported inputs without known origin | [#1461][pr1461] |
| [Task 483][t483] | 2A | Wallet scan ingestion and TxStore batch | Bug fix | Preserve labels on chain replay | [#1417][pr1417] |
| [Task 484][t484] | 2A | TxCreator coin eligibility | Bug fix | Align authoring confirmation height | [#1416][pr1416] |
| [Task 487][t487] | 1 | lnd Wallet dependency and adapter build | Gap fix | Prove lnd compiles with the maintained Wallet APIs | Compile proof accepted 2026-11-02; [lnd #77][lnd77] remains open under Task 470 |
| [Task 488][t488] | 2A | Controller.ChangePassphrase request ownership | Bug fix | Own passphrase request buffers through completion | [#1429][pr1429] |
| [Task 489][t489] | 2A | Controller.ChangePassphrase accepted-operation context | Bug fix | Drain accepted passphrase rotation during shutdown | [#1430][pr1430] |
| [Task 490][t490] | 2B | wallet UtxoManager benchmarks | Benchmark | Measure GetUtxo performance | [#1433][pr1433] |
| [Task 491][t491] | 2B | wallet AccountManager benchmarks | Benchmark | Measure GetAccount performance including balances | [#1433][pr1433] |
| [Task 492][t492] | 2B | wallet AccountManager benchmarks | Benchmark | Measure ListAccounts performance including balances | [#1433][pr1433] |

### Ad hoc PRs

One PR per row, sorted by PR number. Author is recorded for attribution, not
eligibility. Historical task notes remain evidence, not extra counted rows.

Backfilled on 2026-09-12 from all 153 GitHub PRs marked merged with base
`sql-wallet`, without a date or author filter, and continued on `master` after
`sql-wallet` merged on 2026-12-08. The other 40 backfilled PRs are already
counted in the numbered table above. This includes work predating the current
numbered roadmap; old archived task references add no separate completion.

| PR | Outcome | Author | Merged (UTC) |
| --- | --- | --- | --- |
| [#1065](https://github.com/btcsuite/btcwallet/pull/1065) | multi: add sqlc support | GustavoStingelin | 2025-10-30 |
| [#1101](https://github.com/btcsuite/btcwallet/pull/1101) | Add the SQL blocks schema | moawnallah | 2025-11-11 |
| [#1111](https://github.com/btcsuite/btcwallet/pull/1111) | wallet: introduce db layer interfaces | yyforyongyu | 2025-11-24 |
| [#1115](https://github.com/btcsuite/btcwallet/pull/1115) | wallet+Makefile: move sql db to wallet/internal | GustavoStingelin | 2025-11-12 |
| [#1121](https://github.com/btcsuite/btcwallet/pull/1121) | wallet: integrate `sqlfluff` metadev helpers | moawnallah | 2025-12-15 |
| [#1125](https://github.com/btcsuite/btcwallet/pull/1125) | wallet: implement WalletStore interface across PG and SQLite | GustavoStingelin | 2025-12-11 |
| [#1131](https://github.com/btcsuite/btcwallet/pull/1131) | wallet: refactor WalletStore interface and add common errors | GustavoStingelin | 2025-11-28 |
| [#1132](https://github.com/btcsuite/btcwallet/pull/1132) | wallet: add store db constructors and safe-casting | GustavoStingelin | 2025-11-28 |
| [#1134](https://github.com/btcsuite/btcwallet/pull/1134) | Implement the SQL blocks store | moawnallah | 2025-12-22 |
| [#1136](https://github.com/btcsuite/btcwallet/pull/1136) | wallet: add sqldb itest | GustavoStingelin | 2025-12-10 |
| [#1138](https://github.com/btcsuite/btcwallet/pull/1138) | wallet: Implement address type store support | GustavoStingelin | 2025-12-17 |
| [#1139](https://github.com/btcsuite/btcwallet/pull/1139) | wallet: rename wallet sync table birthday to birthday_timestamp | GustavoStingelin | 2025-12-16 |
| [#1141](https://github.com/btcsuite/btcwallet/pull/1141) | wallet: fix pg itest "too many clients" | GustavoStingelin | 2025-12-17 |
| [#1142](https://github.com/btcsuite/btcwallet/pull/1142) | wallet: add key scope SQL migrations and queries | GustavoStingelin | 2025-12-22 |
| [#1143](https://github.com/btcsuite/btcwallet/pull/1143) | wallet: add P2A and P2PK address types | GustavoStingelin | 2025-12-18 |
| [#1147](https://github.com/btcsuite/btcwallet/pull/1147) | wallet: add AccountStore implementation | GustavoStingelin | 2026-01-20 |
| [#1158](https://github.com/btcsuite/btcwallet/pull/1158) | multi: add coveralls for database integration tests | GustavoStingelin | 2026-01-22 |
| [#1162](https://github.com/btcsuite/btcwallet/pull/1162) | wallet: implement AddressStore | GustavoStingelin | 2026-02-11 |
| [#1165](https://github.com/btcsuite/btcwallet/pull/1165) | Add design docs for transaction table schema | yyforyongyu | 2026-02-12 |
| [#1166](https://github.com/btcsuite/btcwallet/pull/1166) | docs: add keyvault ADR | GustavoStingelin | 2026-03-06 |
| [#1168](https://github.com/btcsuite/btcwallet/pull/1168) | kvdb: start implementing `Store` interface | yyforyongyu | 2026-02-24 |
| [#1169](https://github.com/btcsuite/btcwallet/pull/1169) | multi: move tools config files back to root | GustavoStingelin | 2026-02-09 |
| [#1170](https://github.com/btcsuite/btcwallet/pull/1170) | docs+README: add Single-Passphrase Encryption Model ADR | GustavoStingelin | 2026-03-03 |
| [#1171](https://github.com/btcsuite/btcwallet/pull/1171) | docs: add XChaCha20-Poly1305 Encryption ADR | GustavoStingelin | 2026-03-02 |
| [#1172](https://github.com/btcsuite/btcwallet/pull/1172) | itest: implement `lnd` style itest framework | yyforyongyu | 2026-02-12 |
| [#1173](https://github.com/btcsuite/btcwallet/pull/1173) | Finish itest framework | yyforyongyu | 2026-02-13 |
| [#1174](https://github.com/btcsuite/btcwallet/pull/1174) | chain: fix flaky `TestPrunedBlockDispatcherQuerySameBlock` | yyforyongyu | 2026-03-30 |
| [#1182](https://github.com/btcsuite/btcwallet/pull/1182) | wallet: add real db constructors out of itest | GustavoStingelin | 2026-03-05 |
| [#1185](https://github.com/btcsuite/btcwallet/pull/1185) | wallet: introduce SQL schema and queries for txs and UTXOs | yyforyongyu | 2026-03-23 |
| [#1186](https://github.com/btcsuite/btcwallet/pull/1186) | wallet: add SQL tx stores | yyforyongyu | 2026-04-07 |
| [#1187](https://github.com/btcsuite/btcwallet/pull/1187) | wallet: add SQL tx replacement and invalidation flows | yyforyongyu | 2026-04-08 |
| [#1188](https://github.com/btcsuite/btcwallet/pull/1188) | Finalize wallet manager's `WalletID` | yyforyongyu | 2026-03-12 |
| [#1189](https://github.com/btcsuite/btcwallet/pull/1189) | wallet: implement store pagination | GustavoStingelin | 2026-04-08 |
| [#1190](https://github.com/btcsuite/btcwallet/pull/1190) | Fix `make tidy-module` | yyforyongyu | 2026-03-16 |
| [#1192](https://github.com/btcsuite/btcwallet/pull/1192) | wallet: fix pg itest connection exhaustion under parallelism | GustavoStingelin | 2026-03-27 |
| [#1193](https://github.com/btcsuite/btcwallet/pull/1193) | wallet: add SQL UTXO store | yyforyongyu | 2026-04-07 |
| [#1195](https://github.com/btcsuite/btcwallet/pull/1195) | bwtest: wait for miner p2p readiness | yyforyongyu | 2026-03-27 |
| [#1196](https://github.com/btcsuite/btcwallet/pull/1196) | wallet: add tx and utxo store coverage | yyforyongyu | 2026-04-10 |
| [#1197](https://github.com/btcsuite/btcwallet/pull/1197) | Update `TxStore` interface and add missing queries | yyforyongyu | 2026-03-31 |
| [#1198](https://github.com/btcsuite/btcwallet/pull/1198) | Clarify integration-test names | GustavoStingelin | 2026-03-30 |
| [#1199](https://github.com/btcsuite/btcwallet/pull/1199) | wallet: simplify postgres itest headroom and add repo guide | yyforyongyu | 2026-03-30 |
| [#1200](https://github.com/btcsuite/btcwallet/pull/1200) | wallet+db: handle SQL backend errors | yyforyongyu | 2026-04-15 |
| [#1201](https://github.com/btcsuite/btcwallet/pull/1201) | wallet: migrate LabelTx to db.Store | yyforyongyu | 2026-04-30 |
| [#1202](https://github.com/btcsuite/btcwallet/pull/1202) | wallet: migrate tx reader to db.Store | yyforyongyu | 2026-05-11 |
| [#1204](https://github.com/btcsuite/btcwallet/pull/1204) | Prep address manager for store migration | yyforyongyu | 2026-04-23 |
| [#1206](https://github.com/btcsuite/btcwallet/pull/1206) | wallet: improve concurrent itests | GustavoStingelin | 2026-04-07 |
| [#1208](https://github.com/btcsuite/btcwallet/pull/1208) | wallet: simplify pagination api | yyforyongyu | 2026-04-14 |
| [#1209](https://github.com/btcsuite/btcwallet/pull/1209) | db: split backend packages and SQL assets | yyforyongyu | 2026-04-13 |
| [#1210](https://github.com/btcsuite/btcwallet/pull/1210) | wallet: fix missing drop statements | GustavoStingelin | 2026-04-14 |
| [#1211](https://github.com/btcsuite/btcwallet/pull/1211) | wallet: move legacy helpers to deprecated | yyforyongyu | 2026-04-28 |
| [#1212](https://github.com/btcsuite/btcwallet/pull/1212) | db: apply runtime read/write helpers | yyforyongyu | 2026-04-21 |
| [#1214](https://github.com/btcsuite/btcwallet/pull/1214) | wallet: migrate address manager to db.Store | yyforyongyu | 2026-05-28 |
| [#1216](https://github.com/btcsuite/btcwallet/pull/1216) | wallet: cleanup import aliases | GustavoStingelin | 2026-04-15 |
| [#1217](https://github.com/btcsuite/btcwallet/pull/1217) | bwtest: pin bitcoind to v1 transport | yyforyongyu | 2026-04-16 |
| [#1219](https://github.com/btcsuite/btcwallet/pull/1219) | wallet: make address scripts unique per wallet | GustavoStingelin | 2026-04-21 |
| [#1220](https://github.com/btcsuite/btcwallet/pull/1220) | wallet: guard nil derived address callbacks | GustavoStingelin | 2026-04-22 |
| [#1221](https://github.com/btcsuite/btcwallet/pull/1221) | wallet: disambiguates watch-only | GustavoStingelin | 2026-05-14 |
| [#1222](https://github.com/btcsuite/btcwallet/pull/1222) | wallet: enforce watch-only invariants in sql | GustavoStingelin | 2026-05-15 |
| [#1223](https://github.com/btcsuite/btcwallet/pull/1223) | db: add SQL tx detail reads | yyforyongyu | 2026-05-11 |
| [#1224](https://github.com/btcsuite/btcwallet/pull/1224) | wallet: store public key in plaintext | GustavoStingelin | 2026-05-15 |
| [#1225](https://github.com/btcsuite/btcwallet/pull/1225) | wallet: replace advisory lock with persisted account counter | GustavoStingelin | 2026-05-15 |
| [#1227](https://github.com/btcsuite/btcwallet/pull/1227) | build: lint tagged itest variants | yyforyongyu | 2026-05-11 |
| [#1228](https://github.com/btcsuite/btcwallet/pull/1228) | db: prepare kvdb store routing | yyforyongyu | 2026-05-14 |
| [#1229](https://github.com/btcsuite/btcwallet/pull/1229) | wallet: migrate wallet metadata to db.Store | yyforyongyu | 2026-06-02 |
| [#1230](https://github.com/btcsuite/btcwallet/pull/1230) | Route TxCreator and TxPublisher through Store | yyforyongyu | 2026-06-10 |
| [#1231](https://github.com/btcsuite/btcwallet/pull/1231) | Prepare AccountManager Store routing | yyforyongyu | 2026-05-18 |
| [#1232](https://github.com/btcsuite/btcwallet/pull/1232) | db: populate AccountInfo balance with SkipBalance opt-out | yyforyongyu | 2026-05-20 |
| [#1233](https://github.com/btcsuite/btcwallet/pull/1233) | multi: use testify mock for derived account ops tests and docs | GustavoStingelin | 2026-05-18 |
| [#1237](https://github.com/btcsuite/btcwallet/pull/1237) | Prepare AddressManager Store routing | yyforyongyu | 2026-05-27 |
| [#1238](https://github.com/btcsuite/btcwallet/pull/1238) | wallet: migrate UTXO store + lease ops to db.Store | yyforyongyu | 2026-06-10 |
| [#1239](https://github.com/btcsuite/btcwallet/pull/1239) | wallet: route account manager through Store + finish kvdb writes | yyforyongyu | 2026-05-25 |
| [#1240](https://github.com/btcsuite/btcwallet/pull/1240) | Prepare AccountStore identity, cache, and filters | yyforyongyu | 2026-05-22 |
| [#1242](https://github.com/btcsuite/btcwallet/pull/1242) | wallet: add wallet secrets read | GustavoStingelin | 2026-05-27 |
| [#1243](https://github.com/btcsuite/btcwallet/pull/1243) | wallet: migrate address-store read path + signer derivation | yyforyongyu | 2026-05-28 |
| [#1245](https://github.com/btcsuite/btcwallet/pull/1245) | wallet: consolidate testify mocks into bwtest/mock | yyforyongyu | 2026-05-28 |
| [#1246](https://github.com/btcsuite/btcwallet/pull/1246) | wallet: enforce wallet-level watch-only invariant (ADR 0012) | yyforyongyu | 2026-06-10 |
| [#1247](https://github.com/btcsuite/btcwallet/pull/1247) | Enrich UtxoInfo and scoped UTXO filtering | yyforyongyu | 2026-06-10 |
| [#1248](https://github.com/btcsuite/btcwallet/pull/1248) | wallet: route tx publisher + tx-store writes through Store | yyforyongyu | 2026-06-15 |
| [#1252](https://github.com/btcsuite/btcwallet/pull/1252) | wallet+AGENTS.md: add agent guidance for wallet subsystems | GustavoStingelin | 2026-06-15 |
| [#1253](https://github.com/btcsuite/btcwallet/pull/1253) | wallet: add account ops workflow | GustavoStingelin | 2026-06-08 |
| [#1256](https://github.com/btcsuite/btcwallet/pull/1256) | db: implement the ApplyScanBatch scan engine | yyforyongyu | 2026-07-09 |
| [#1257](https://github.com/btcsuite/btcwallet/pull/1257) | db: cover ApplyScanBatch conformance and RollbackToBlock atomicity | yyforyongyu | 2026-07-10 |
| [#1258](https://github.com/btcsuite/btcwallet/pull/1258) | Route startup, sync-tip, and rewind through Store | yyforyongyu | 2026-07-12 |
| [#1260](https://github.com/btcsuite/btcwallet/pull/1260) | wallet: split account methods in multiple files | GustavoStingelin | 2026-06-04 |
| [#1261](https://github.com/btcsuite/btcwallet/pull/1261) | wallet: readd create max account number itest | GustavoStingelin | 2026-06-05 |
| [#1262](https://github.com/btcsuite/btcwallet/pull/1262) | db: add synced-block, watched-output, and tx-batch Store methods | yyforyongyu | 2026-07-02 |
| [#1263](https://github.com/btcsuite/btcwallet/pull/1263) | Add scan-batch scaffolding and rollback support | yyforyongyu | 2026-07-02 |
| [#1265](https://github.com/btcsuite/btcwallet/pull/1265) | multi: add keyvault lifecycle boundary | GustavoStingelin | 2026-06-16 |
| [#1267](https://github.com/btcsuite/btcwallet/pull/1267) | wallet+db: fix SQL-wallet review issues | yyforyongyu | 2026-06-18 |
| [#1268](https://github.com/btcsuite/btcwallet/pull/1268) | wallet+db: normalize account address identity | yyforyongyu | 2026-07-02 |
| [#1269](https://github.com/btcsuite/btcwallet/pull/1269) | Add scan-horizon scaffolding and rollback eviction | yyforyongyu | 2026-07-06 |
| [#1270](https://github.com/btcsuite/btcwallet/pull/1270) | Route chain-scan writes and reads through Store | yyforyongyu | 2026-07-12 |
| [#1271](https://github.com/btcsuite/btcwallet/pull/1271) | Resolve rescan identity and require Store in Syncer | yyforyongyu | 2026-07-12 |
| [#1272](https://github.com/btcsuite/btcwallet/pull/1272) | Route account secrets through Store and Vault | yyforyongyu | 2026-08-04 |
| [#1273](https://github.com/btcsuite/btcwallet/pull/1273) | wallet: impl keyvault lifecycle | GustavoStingelin | 2026-07-06 |
| [#1277](https://github.com/btcsuite/btcwallet/pull/1277) | db: align SQL address store with the db-ops interface style | Abdulkbk | 2026-07-07 |
| [#1291](https://github.com/btcsuite/btcwallet/pull/1291) | Finalize SQL Implementation | yyforyongyu | 2026-08-04 |
| [#1292](https://github.com/btcsuite/btcwallet/pull/1292) | Start SQL Integration Tests | yyforyongyu | 2026-08-05 |
| [#1300](https://github.com/btcsuite/btcwallet/pull/1300) | wallet+itest+bwtest: add Manager and Controller itests | GustavoStingelin | 2026-08-06 |
| [#1304](https://github.com/btcsuite/btcwallet/pull/1304) | multi: match nested CI base branches | yyforyongyu | 2026-08-06 |
| [#1306](https://github.com/btcsuite/btcwallet/pull/1306) | Make WatchOnly authoritative during creation | GustavoStingelin | 2026-08-12 |
| [#1309](https://github.com/btcsuite/btcwallet/pull/1309) | itest: fix case filtering | yyforyongyu | 2026-08-11 |
| [#1310](https://github.com/btcsuite/btcwallet/pull/1310) | wallet: silence local goconst lint errors | GustavoStingelin | 2026-08-11 |
| [#1315](https://github.com/btcsuite/btcwallet/pull/1315) | chain: synchronize bitcoind event tests | yyforyongyu | 2026-08-13 |
| [#1325](https://github.com/btcsuite/btcwallet/pull/1325) | itest: document integration test standards | yyforyongyu | 2026-08-19 |
| [#1333](https://github.com/btcsuite/btcwallet/pull/1333) | docs: add ADR authoring template | yyforyongyu | 2026-08-20 |
| [#1361](https://github.com/btcsuite/btcwallet/pull/1361) | wallet: publish a transaction label limit | Abdulkbk | 2026-09-07 |
| [#1362](https://github.com/btcsuite/btcwallet/pull/1362) | wallet+kvdb: clear a transaction label with an empty one | Abdulkbk | 2026-09-09 |
| [#1364](https://github.com/btcsuite/btcwallet/pull/1364) | Reject empty SQL watch-only passphrases | GustavoStingelin | 2026-09-05 |
| [#1373](https://github.com/btcsuite/btcwallet/pull/1373) | wallet: route component requests through admission | yyforyongyu | 2026-09-10 |
| [#1375](https://github.com/btcsuite/btcwallet/pull/1375) | wallet+db: simplify account error boundary | yyforyongyu | 2026-09-12 |
| [#1376](https://github.com/btcsuite/btcwallet/pull/1376) | wallet: reject nil Signer arguments before admission | Abdulkbk | 2026-09-12 |
| [#1377](https://github.com/btcsuite/btcwallet/pull/1377) | bwtest: stop neutrino before closing database | yyforyongyu | 2026-09-11 |
| [#1385](https://github.com/btcsuite/btcwallet/pull/1385) | wallet: classify initial account input errors | yyforyongyu | 2026-09-18 |
| [#1387](https://github.com/btcsuite/btcwallet/pull/1387) | wallet: fix sync readiness and isolate targeted rescan failures | GustavoStingelin | 2026-09-18 |
| [#1395](https://github.com/btcsuite/btcwallet/pull/1395) | wallet: harden psbt funding admission | Abdulkbk | 2026-09-24 |
| [#1396](https://github.com/btcsuite/btcwallet/pull/1396) | multi: delete unmined tx branches instead of retaining them | Abdulkbk | 2026-09-24 |
| [#1397](https://github.com/btcsuite/btcwallet/pull/1397) | wallet: validate psbt funding packets against the canonical encoding | Abdulkbk | 2026-10-22 |
| [#1398](https://github.com/btcsuite/btcwallet/pull/1398) | wallet: reconcile psbt caller metadata against the spend | Abdulkbk | 2026-11-02 |
| [#1402](https://github.com/btcsuite/btcwallet/pull/1402) | wallet+db: make oldest-unused address atomic sql native | GustavoStingelin | 2026-10-15 |
| [#1420](https://github.com/btcsuite/btcwallet/pull/1420) | ci: speed up the lint job | GustavoStingelin | 2026-10-18 |
| [#1424](https://github.com/btcsuite/btcwallet/pull/1424) | multi: fix reorg ancestry and miner isolation | yyforyongyu | 2026-10-20 |
| [#1425](https://github.com/btcsuite/btcwallet/pull/1425) | wallet: make authored change flow explicit | GustavoStingelin | 2026-10-21 |
| [#1427](https://github.com/btcsuite/btcwallet/pull/1427) | wtxmgr: restore confirmation-controlled output leases | Abdulkbk | 2026-10-21 |
| [#1428](https://github.com/btcsuite/btcwallet/pull/1428) | db: support SQL output leases without expiry | Abdulkbk | 2026-10-26 |
| [#1436](https://github.com/btcsuite/btcwallet/pull/1436) | wallet: recover KVDB history ahead of sync tip | yyforyongyu | 2026-11-05 |
| [#1438](https://github.com/btcsuite/btcwallet/pull/1438) | db: lease a complete UTXO set atomically | GustavoStingelin | 2026-10-22 |
| [#1448](https://github.com/btcsuite/btcwallet/pull/1448) | bench: add shared wallet benchmark framework | yyforyongyu | 2026-11-03 |
| [#1451](https://github.com/btcsuite/btcwallet/pull/1451) | wallet: retain txs after failed rebroadcast | yyforyongyu | 2026-11-05 |
| [#1454](https://github.com/btcsuite/btcwallet/pull/1454) | kvdb: support exact root-derived accounts | yyforyongyu | 2026-11-05 |
| [#1456](https://github.com/btcsuite/btcwallet/pull/1456) | multi: fix short kvdb leases and report invalid lease parameters | Abdulkbk | 2026-11-26 |
| [#1465](https://github.com/btcsuite/btcwallet/pull/1465) | wallet: fix publication retry history | yyforyongyu | 2026-11-24 |
| [#1469](https://github.com/btcsuite/btcwallet/pull/1469) | kvdb: complete native backend compatibility | yyforyongyu | 2026-11-30 |
| [#1474](https://github.com/btcsuite/btcwallet/pull/1474) | wallet: fix 32-bit transaction indices | yyforyongyu | 2026-11-06 |
| [#1475](https://github.com/btcsuite/btcwallet/pull/1475) | db: preserve labels on unmined replay | yyforyongyu | 2026-11-07 |
| [#1476](https://github.com/btcsuite/btcwallet/pull/1476) | wallet+db: align automatic credit policy | yyforyongyu | 2026-11-12 |
| [#1477](https://github.com/btcsuite/btcwallet/pull/1477) | kvdb: recover credits on confirmed replay | yyforyongyu | 2026-11-16 |
| [#1478](https://github.com/btcsuite/btcwallet/pull/1478) | pg: cover concurrent same-hash admission | yyforyongyu | 2026-11-06 |
| [#1479](https://github.com/btcsuite/btcwallet/pull/1479) | wallet: fix PSBT origins and script imports | yyforyongyu | 2026-11-13 |
| [#1482](https://github.com/btcsuite/btcwallet/pull/1482) | wallet: honor per-wallet recovery lookahead | yyforyongyu | 2026-11-06 |
| [#1483](https://github.com/btcsuite/btcwallet/pull/1483) | kvdb: preserve birthday on wallet rewind | yyforyongyu | 2026-11-27 |
| [#1484](https://github.com/btcsuite/btcwallet/pull/1484) | wallet: exclude native SQLite from JS builds | yyforyongyu | 2026-11-08 |
| [#1485](https://github.com/btcsuite/btcwallet/pull/1485) | wallet: hash the compressed point in ECDH | GustavoStingelin | 2026-11-09 |
| [#1487](https://github.com/btcsuite/btcwallet/pull/1487) | keyvault: split raw decryption into UnsafeVault | GustavoStingelin | 2026-11-07 |
| [#1491](https://github.com/btcsuite/btcwallet/pull/1491) | itest: drop per-case registration comments | GustavoStingelin | 2026-11-09 |
| [#1495](https://github.com/btcsuite/btcwallet/pull/1495) | wallet: retain mixed block transaction payloads | yyforyongyu | 2026-11-12 |
| [#1496](https://github.com/btcsuite/btcwallet/pull/1496) | wallet: serialize Manager ownership in its loop | yyforyongyu | 2026-11-17 |
| [#1497](https://github.com/btcsuite/btcwallet/pull/1497) | wallet: fix Store history recovery | yyforyongyu | 2026-11-12 |
| [#1498](https://github.com/btcsuite/btcwallet/pull/1498) | itest: fix receiving-key ECDH oracle | yyforyongyu | 2026-11-11 |
| [#1502](https://github.com/btcsuite/btcwallet/pull/1502) | docs: align competing transaction model | yyforyongyu | 2026-11-18 |
| [#1503](https://github.com/btcsuite/btcwallet/pull/1503) | waddrmgr: clear partially decoded taproot scripts | GustavoStingelin | 2026-11-13 |
| [#1504](https://github.com/btcsuite/btcwallet/pull/1504) | wallet: remove unused Manager.String | yyforyongyu | 2026-11-13 |
| [#1505](https://github.com/btcsuite/btcwallet/pull/1505) | bwtest: clarify Manager cleanup ownership | yyforyongyu | 2026-11-13 |
| [#1506](https://github.com/btcsuite/btcwallet/pull/1506) | wallet: isolate Wallet creation preparation | yyforyongyu | 2026-11-13 |
| [#1507](https://github.com/btcsuite/btcwallet/pull/1507) | db: index transaction input history | yyforyongyu | 2026-11-18 |
| [#1510](https://github.com/btcsuite/btcwallet/pull/1510) | wallet: sign PSBT inputs in the key vault | GustavoStingelin | 2026-11-29 |
| [#1512](https://github.com/btcsuite/btcwallet/pull/1512) | db: validate and reconcile transaction inputs | yyforyongyu | 2026-11-19 |
| [#1514](https://github.com/btcsuite/btcwallet/pull/1514) | kvdb: derive conflict metadata and safe sums | yyforyongyu | 2026-11-23 |
| [#1516](https://github.com/btcsuite/btcwallet/pull/1516) | wallet+db: cut over retained input spending | yyforyongyu | 2026-11-23 |
| [#1517](https://github.com/btcsuite/btcwallet/pull/1517) | chain: preserve Neutrino scan birthday | yyforyongyu | 2026-11-17 |
| [#1519](https://github.com/btcsuite/btcwallet/pull/1519) | docs: define Manager routing ownership | yyforyongyu | 2026-11-18 |
| [#1522](https://github.com/btcsuite/btcwallet/pull/1522) | wallet: compute ECDH inside the vault | GustavoStingelin | 2026-11-24 |
| [#1525](https://github.com/btcsuite/btcwallet/pull/1525) | itest: cover PSBT finalization | Abdulkbk | 2026-11-25 |
| [#1526](https://github.com/btcsuite/btcwallet/pull/1526) | wallet+db: add a coherent watch-set read | yyforyongyu | 2026-11-24 |
| [#1527](https://github.com/btcsuite/btcwallet/pull/1527) | wallet,db: move block history to wallet_blocks and Wallet-scoped disconnects | yyforyongyu | 2026-11-28 |
| [#1528](https://github.com/btcsuite/btcwallet/pull/1528) | sql: prepare Wallet-owned block history | yyforyongyu | 2026-11-26 |
| [#1531](https://github.com/btcsuite/btcwallet/pull/1531) | ci: add opt-in SQL benchmark reporting | yyforyongyu | 2026-12-09 |
| [#1532](https://github.com/btcsuite/btcwallet/pull/1532) | wallet: accept a KVDB opener | yyforyongyu | 2026-11-25 |
| [#1533](https://github.com/btcsuite/btcwallet/pull/1533) | wallet+db: prepare Wallet-local rollback | yyforyongyu | 2026-11-27 |
| [#1534](https://github.com/btcsuite/btcwallet/pull/1534) | chain: give consumers independent event streams | yyforyongyu | 2026-11-26 |
| [#1536](https://github.com/btcsuite/btcwallet/pull/1536) | chain: scope transaction watches to a subscription | yyforyongyu | 2026-11-26 |
| [#1538](https://github.com/btcsuite/btcwallet/pull/1538) | wallet: derive public keys in the key vault | GustavoStingelin | 2026-11-27 |
| [#1539](https://github.com/btcsuite/btcwallet/pull/1539) | chain: replay btcd stream watches on reconnect | yyforyongyu | 2026-12-15 |
| [#1541](https://github.com/btcsuite/btcwallet/pull/1541) | chain: prepare scoped-only event clients | yyforyongyu | 2026-11-30 |
| [#1542](https://github.com/btcsuite/btcwallet/pull/1542) | multi: fix Go 1.27.3 golangci-lint failures on sql-wallet | yyforyongyu | 2026-11-27 |
| [#1543](https://github.com/btcsuite/btcwallet/pull/1543) | wallet: switch Wallets to per-Wallet SubscribeChainEvents | yyforyongyu | 2026-11-30 |
| [#1546](https://github.com/btcsuite/btcwallet/pull/1546) | chain: stop ZMQ handlers cleanly on shutdown | yyforyongyu | 2026-12-01 |
| [#1547](https://github.com/btcsuite/btcwallet/pull/1547) | chain: match P2PK and multisig outputs to P2PKH watches | yyforyongyu | 2026-12-01 |
| [#1548](https://github.com/btcsuite/btcwallet/pull/1548) | wallet: verify parent hash on live next blocks | yyforyongyu | 2026-12-01 |
| [#1551](https://github.com/btcsuite/btcwallet/pull/1551) | wallet: cover watches during catch-up | yyforyongyu | 2026-12-02 |
| [#1553](https://github.com/btcsuite/btcwallet/pull/1553) | wallet: stop individual Wallet via Manager on fatal subscription loss | yyforyongyu | 2026-12-03 |
| [#1554](https://github.com/btcsuite/btcwallet/pull/1554) | wallet: remove pendingDisconnect from syncer | yyforyongyu | 2026-12-02 |
| [#1555](https://github.com/btcsuite/btcwallet/pull/1555) | wallet: defer block tx notifications until synced | yyforyongyu | 2026-12-01 |
| [#1556](https://github.com/btcsuite/btcwallet/pull/1556) | wallet: detect invalid async account rescan tails | yyforyongyu | 2026-12-02 |
| [#1557](https://github.com/btcsuite/btcwallet/pull/1557) | wallet: reconcile account rescan tail reorgs | yyforyongyu | 2026-12-02 |
| [#1559](https://github.com/btcsuite/btcwallet/pull/1559) | chain: pin start block in Neutrino NotifyReceived | yyforyongyu | 2026-12-01 |
| [#1561](https://github.com/btcsuite/btcwallet/pull/1561) | chain: isolate concurrent batch RPCs in btcd and bitcoind | yyforyongyu | 2026-12-01 |
| [#1562](https://github.com/btcsuite/btcwallet/pull/1562) | wallet: keep syncer in persistent live mode | yyforyongyu | 2026-12-02 |
| [#1563](https://github.com/btcsuite/btcwallet/pull/1563) | sql: bound pg spent-lease cleanup to spender | yyforyongyu | 2026-12-02 |
| [#1565](https://github.com/btcsuite/btcwallet/pull/1565) | wallet: drop redundant account rescan completion check | yyforyongyu | 2026-12-02 |
| [#1567](https://github.com/btcsuite/btcwallet/pull/1567) | wallet: address, account, genesis, and Resync parity fixes | yyforyongyu | 2026-12-03 |
| [#1569](https://github.com/btcsuite/btcwallet/pull/1569) | wallet: speed up SQL ListAddresses | GustavoStingelin | 2026-12-04 |
| [#1570](https://github.com/btcsuite/btcwallet/pull/1570) | pg: disable JIT on wallet connections | GustavoStingelin | 2026-12-03 |
| [#1571](https://github.com/btcsuite/btcwallet/pull/1571) | sqlite: prepare generated statements at startup | GustavoStingelin | 2026-12-03 |
| [#1572](https://github.com/btcsuite/btcwallet/pull/1572) | chain: bound full-block RPC batches | yyforyongyu | 2026-12-03 |
| [#1573](https://github.com/btcsuite/btcwallet/pull/1573) | docs: document startup sync benchmarks | yyforyongyu | 2026-12-07 |
| [#1574](https://github.com/btcsuite/btcwallet/pull/1574) | db/kvdb: unify exact-script owner ranking and read-locked custody | yyforyongyu | 2026-12-03 |
| [#1575](https://github.com/btcsuite/btcwallet/pull/1575) | wallet: stop worker before KVDB rollback test | yyforyongyu | 2026-12-04 |
| [#1576](https://github.com/btcsuite/btcwallet/pull/1576) | wallet,wallet/db: tune ListUnspent and GetUtxo on PostgreSQL and SQLite | yyforyongyu | 2026-12-04 |
| [#1577](https://github.com/btcsuite/btcwallet/pull/1577) | wallet: complete lnd integration follow-ups | yyforyongyu | 2026-12-06 |
| [#1578](https://github.com/btcsuite/btcwallet/pull/1578) | sql: evaluate account balance eligibility once per read | GustavoStingelin | 2026-12-05 |
| [#1580](https://github.com/btcsuite/btcwallet/pull/1580) | wallet: list and query addresses for lnd | yyforyongyu | 2026-12-06 |
| [#1581](https://github.com/btcsuite/btcwallet/pull/1581) | wallet: compare scoped address listings | yyforyongyu | 2026-12-05 |
| [#1582](https://github.com/btcsuite/btcwallet/pull/1582) | wallet: cache SQL UTXO reads | yyforyongyu | 2026-12-07 |
| [#1583](https://github.com/btcsuite/btcwallet/pull/1583) | wallet: speed up SQL ListTxns | Abdulkbk | 2026-12-07 |
| [#1584](https://github.com/btcsuite/btcwallet/pull/1584) | wallet: reuse decoded address keys | yyforyongyu | 2026-12-07 |
| [#1585](https://github.com/btcsuite/btcwallet/pull/1585) | wallet: support recent lnd integration updates | yyforyongyu | 2026-12-06 |
| [#1586](https://github.com/btcsuite/btcwallet/pull/1586) | wallet: speed up SQL startup sync | GustavoStingelin | 2026-12-07 |
| [#1587](https://github.com/btcsuite/btcwallet/pull/1587) | bwtest: share startup benchmark chain fixtures | yyforyongyu | 2026-12-07 |
| [#1588](https://github.com/btcsuite/btcwallet/pull/1588) | wallet: add Controller.WaitForSync | yyforyongyu | 2026-12-07 |
| [#1589](https://github.com/btcsuite/btcwallet/pull/1589) | ci: remove unused Claude workflow | yyforyongyu | 2026-12-07 |
| [#1590](https://github.com/btcsuite/btcwallet/pull/1590) | db: test SQLite ingest query plans and confirmation order | Abdulkbk | 2026-12-10 |
| [#1591](https://github.com/btcsuite/btcwallet/pull/1591) | kvdb,wallet: support KVDB bulk addresses and AccountSelector in GetAccount | yyforyongyu | 2026-12-08 |
| [#1592](https://github.com/btcsuite/btcwallet/pull/1592) | wallet: further speed up SQL startup sync | GustavoStingelin | 2026-12-08 |
| [#1593](https://github.com/btcsuite/btcwallet/pull/1593) | wallet: speed up SQL GetTx | Abdulkbk | 2026-12-08 |
| [#1594](https://github.com/btcsuite/btcwallet/pull/1594) | ci: speed up check-commits job | yyforyongyu | 2026-12-08 |
| [#1596](https://github.com/btcsuite/btcwallet/pull/1596) | wallet: read KVDB recovery addresses from the watch snapshot | GustavoStingelin | 2026-12-08 |
| [#1597](https://github.com/btcsuite/btcwallet/pull/1597) | db: keep coinbase spends on manual rewind | GustavoStingelin | 2026-12-09 |
| [#1598](https://github.com/btcsuite/btcwallet/pull/1598) | sqlite: serialize in-process write transactions | yyforyongyu | 2026-12-08 |
| [#1599](https://github.com/btcsuite/btcwallet/pull/1599) | wallet: drop unconfirmed coinbase observations | GustavoStingelin | 2026-12-08 |
| [#1600](https://github.com/btcsuite/btcwallet/pull/1600) | kvdb: read account names from the snapshot | GustavoStingelin | 2026-12-08 |
| [#1601](https://github.com/btcsuite/btcwallet/pull/1601) | wallet+db: add NewBatchAccounts and expose Wallet.Info.Name | yyforyongyu | 2026-12-08 |
| [#1602](https://github.com/btcsuite/btcwallet/pull/1602) | wallet: speed up SQL ListTxns owned-edge lookups | Abdulkbk | 2026-12-09 |
| [#1603](https://github.com/btcsuite/btcwallet/pull/1603) | wallet: derived-only account numbers, imported HD origins, and ChildPath removal | yyforyongyu | 2026-12-09 |
| [#1604](https://github.com/btcsuite/btcwallet/pull/1604) | db: serve SQL account reads from memory | GustavoStingelin | 2026-12-09 |
| [#1606](https://github.com/btcsuite/btcwallet/pull/1606) | docs: update master wallet documentation | yyforyongyu | 2026-12-09 |
| [#1608](https://github.com/btcsuite/btcwallet/pull/1608) | release: prepare v0.19.0 release notes, CI Go version, and version bump | yyforyongyu | 2026-12-10 |
| [#1610](https://github.com/btcsuite/btcwallet/pull/1610) | wallet+db: batch initial imported account creation | yyforyongyu | 2026-12-09 |
| [#1611](https://github.com/btcsuite/btcwallet/pull/1611) | ci+wallet+bwtest: speed up PR CI across tests, harnesses, and workflows | yyforyongyu | 2026-12-10 |
| [#1612](https://github.com/btcsuite/btcwallet/pull/1612) | bench+ci: fail fast on missing fixtures and refresh v1 pin | yyforyongyu | 2026-12-10 |
| [#1613](https://github.com/btcsuite/btcwallet/pull/1613) | docs: refresh startup sync results on master | GustavoStingelin | 2026-12-09 |
| [#1614](https://github.com/btcsuite/btcwallet/pull/1614) | txauthor: bump wallet/txsizes to v1.4.0 | yyforyongyu | 2026-12-09 |
| [#1615](https://github.com/btcsuite/btcwallet/pull/1615) | build: use tagged wtxmgr, txsizes, and txauthor modules | yyforyongyu | 2026-12-09 |
| [#1616](https://github.com/btcsuite/btcwallet/pull/1616) | docs: refresh read benchmark results on master | GustavoStingelin | 2026-12-10 |
| [#1618](https://github.com/btcsuite/btcwallet/pull/1618) | wallet+db: tune GetTx and maintained KVDB UTXO reads | yyforyongyu | 2026-12-10 |
| [#1621](https://github.com/btcsuite/btcwallet/pull/1621) | multi: watch held outpoints for spends on neutrino | Roasbeef | 2026-12-11 |
| [#1622](https://github.com/btcsuite/btcwallet/pull/1622) | build: bump neutrino to master | Roasbeef | 2026-12-11 |
| [#1624](https://github.com/btcsuite/btcwallet/pull/1624) | chain: fetch pruned blocks from peers during wallet catch-up | Roasbeef | 2026-12-11 |
| [#1626](https://github.com/btcsuite/btcwallet/pull/1626) | kvdb: reject unmined spends of confirmed-spent wallet outputs | Roasbeef | 2026-12-11 |
| [#1629](https://github.com/btcsuite/btcwallet/pull/1629) | wallet: retry sync after a block event buffer overflow instead of stopping | Roasbeef | 2026-12-11 |
| [#1630](https://github.com/btcsuite/btcwallet/pull/1630) | kvdb: read legacy zero imported fingerprints as known | Roasbeef | 2026-12-11 |
| [#1631](https://github.com/btcsuite/btcwallet/pull/1631) | wallet: fail unmined txs whose inputs the backend reports spent | Roasbeef | 2026-12-12 |
| [#1632](https://github.com/btcsuite/btcwallet/pull/1632) | multi: watch inputs of unmined transactions for confirmed competitors | Roasbeef | 2026-12-12 |
| [#1634](https://github.com/btcsuite/btcwallet/pull/1634) | kvdb: report the root fingerprint for seed-derived child addresses | Roasbeef | 2026-12-11 |
| [#1638](https://github.com/btcsuite/btcwallet/pull/1638) | wallet: watch authored change on kvdb wallets | Roasbeef | 2026-12-11 |
| [#1640](https://github.com/btcsuite/btcwallet/pull/1640) | kvdb: gate output leases with a point lookup | Roasbeef | 2026-12-12 |
| [#1641](https://github.com/btcsuite/btcwallet/pull/1641) | multi: speed up kvdb CreateTransaction and FundPsbt for explicit coin lists | Roasbeef | 2026-12-12 |
| [#1642](https://github.com/btcsuite/btcwallet/pull/1642) | wallet+itest: emit PSBT master fingerprints in BIP 32 byte order | GustavoStingelin | 2026-12-14 |
| [#1655](https://github.com/btcsuite/btcwallet/pull/1655) | db: delete unanchored foreign txns (D1) and walk watch eligibility once (stacked on #1632) | Roasbeef | 2026-12-12 |
| [#1656](https://github.com/btcsuite/btcwallet/pull/1656) | multi: catch competitors of foreign P2TR inputs during filter catch-up | Roasbeef | 2026-12-15 |
| [#1658](https://github.com/btcsuite/btcwallet/pull/1658) | wallet: restart sync on chain state change without backoff | Roasbeef | 2026-12-12 |
| [#1659](https://github.com/btcsuite/btcwallet/pull/1659) | multi: close the kvdb ListTxns gap to v0.18.1 | Roasbeef | 2026-12-12 |
| [#1660](https://github.com/btcsuite/btcwallet/pull/1660) | wallet: bound the blocks held in memory during catch-up | Roasbeef | 2026-12-12 |
| [#1661](https://github.com/btcsuite/btcwallet/pull/1661) | multi: follow-up fixes for PRs #1659 and #1660 | yyforyongyu | 2026-12-14 |
| [#1662](https://github.com/btcsuite/btcwallet/pull/1662) | multi: address #1655 post-merge anchor and watch cleanup | yyforyongyu | 2026-12-14 |
| [#1663](https://github.com/btcsuite/btcwallet/pull/1663) | multi: return errors for nil and unset wallet inputs | Abdulkbk | 2026-12-15 |
| [#1664](https://github.com/btcsuite/btcwallet/pull/1664) | wallet: admit tx creation during live syncing | Roasbeef | 2026-12-15 |
| [#1667](https://github.com/btcsuite/btcwallet/pull/1667) | ci+docs: pin schema-v10 benchmark fixtures | yyforyongyu | 2026-12-16 |
| [#1668](https://github.com/btcsuite/btcwallet/pull/1668) | release: prepare v0.19.1 release notes and version bump | yyforyongyu | 2026-12-16 |
| [#1673](https://github.com/btcsuite/btcwallet/pull/1673) | waddrmgr: memoize watch addresses so catch-up converges on large KVDB wallets | Roasbeef | 2026-12-19 |

[t329]: archive/tasks/329-atomic-wallet-account-creation.md
[t330]: archive/tasks/330-duplicate-wallet-create.md
[t331]: archive/tasks/331-manager-wallet-lifecycle.md
[t332]: archive/tasks/332-watch-only-script-policy.md
[t333]: archive/tasks/333-postgres-manager-harness.md
[t334]: archive/tasks/334-shared-chain-state.md
[t335]: tasks/335-kvdb-to-sql-migration.md
[t336]: archive/tasks/336-test-cleanup.md
[t337]: archive/tasks/337-imported-xpub-derivation.md
[t338]: archive/tasks/338-passphrase-result.md
[t339]: archive/tasks/339-transaction-visibility.md
[t340]: archive/tasks/340-durable-database-identity.md
[t341]: archive/tasks/341-public-role-contract.md
[t342]: archive/tasks/342-recovery-window-validation.md
[t343]: archive/tasks/343-exact-account-creation.md
[t344]: archive/tasks/344-bulk-address-allocation.md
[t345]: archive/tasks/345-durable-watch-registration.md
[t346]: archive/tasks/346-psbt-funding-metadata.md
[t347]: archive/tasks/347-psbt-signing-authorization.md
[t348]: archive/tasks/348-watched-change-delivery.md
[t349]: archive/tasks/349-transaction-invalidation.md
[t350]: archive/tasks/350-native-pgx-postgres.md
[t351]: archive/tasks/351-sql-utxo-integrity.md
[t352]: archive/tasks/352-kvdb-combined-passphrase-rotation.md
[t353]: archive/tasks/353-retire-modern-kvdb-backend.md
[t354]: archive/tasks/354-vault-owned-secret-resolution.md
[t355]: archive/tasks/355-transaction-size-accounting.md
[t356]: archive/tasks/356-defer-change-script-allocation.md
[t357]: archive/tasks/357-transaction-amount-validation.md
[t358]: tasks/358-contextual-manager-operations.md
[t359]: archive/tasks/359-revalidate-database-identity-design.md
[t360]: archive/tasks/360-document-kvdb-adapter-identity.md
[t361]: archive/tasks/361-kvdb-imported-xpub-derivation.md
[t362]: archive/tasks/362-kvdb-definitive-passphrase-result.md
[t363]: archive/tasks/363-recovery-scan-work-bound.md
[t364]: archive/tasks/364-durable-watch-registration.md
[t365]: archive/tasks/365-validate-wallet-genesis-keys.md
[t366]: archive/tasks/366-reconcile-sql-genesis-commit.md
[t367]: archive/tasks/367-bound-sql-genesis-secrets.md
[t368]: archive/tasks/368-wallet-startup-shutdown.md
[t369]: archive/tasks/369-repeated-wallet-unlock.md
[t370]: archive/tasks/370-chain-source-delivery.md
[t371]: archive/tasks/371-canonical-chain-frontier.md
[t372]: archive/tasks/372-multi-wallet-rollback.md
[t373]: tasks/373-extract-legacy-account-address-state.md
[t374]: tasks/374-extract-legacy-transaction-sync-state.md
[t375]: tasks/375-import-legacy-snapshot-sqlite.md
[t376]: tasks/376-orchestrate-legacy-conversion.md
[t377]: archive/tasks/377-account-manager-wallet-dto.md
[t378]: archive/tasks/378-account-manager-error-boundary.md
[t379]: archive/tasks/379-manager-load-error-boundary.md
[t380]: archive/tasks/380-address-lookup-error-boundary.md
[t381]: archive/tasks/381-recovery-adapter-identity.md
[t382]: archive/tasks/382-vault-account-derivation.md
[t383]: archive/tasks/383-vault-output-script-resolution.md
[t384]: archive/tasks/384-vault-safe-signing.md
[t385]: archive/tasks/385-unsafe-signer-key-extraction.md
[t386]: archive/tasks/386-remove-raw-wallet-secret-seams.md
[t387]: archive/tasks/387-account-creation-identity-adr.md
[t388]: archive/tasks/388-runtime-account-xpub-collisions.md
[t389]: archive/tasks/389-runtime-account-commit-reconciliation.md
[t390]: archive/tasks/390-custom-scope-account-creation.md
[t391]: archive/tasks/391-path-bound-watch-only-xpub-accounts.md
[t392]: archive/tasks/392-discovery-mode-account-creation.md
[t393]: archive/tasks/393-key-only-receiving-rejection.md
[t394]: archive/tasks/394-key-only-transaction-ownership.md
[t395]: archive/tasks/395-key-only-locator-allocation.md
[t396]: archive/tasks/396-oldest-unused-address.md
[t397]: archive/tasks/397-semantic-recovery-targets-adr.md
[t398]: tasks/398-semantic-account-recovery-targets.md
[t399]: archive/tasks/399-zero-lookahead-persisted-targets.md
[t400]: archive/tasks/400-live-watch-semantics-adr.md
[t401]: archive/tasks/401-live-tip-chain-watch.md
[t402]: archive/tasks/402-replay-live-watch-obligations.md
[t403]: archive/tasks/403-raw-import-watch-obligations.md
[t404]: archive/tasks/404-transaction-input-amounts.md
[t405]: archive/tasks/405-psbt-funding-lease-admission.md
[t406]: archive/tasks/406-psbt-funding-lease-release.md
[t407]: archive/tasks/407-psbt-finalization-authorization.md
[t408]: archive/tasks/408-direct-transaction-change-watch.md
[t409]: archive/tasks/409-transaction-input-graph.md
[t410]: archive/tasks/410-transaction-graph-admission.md
[t411]: archive/tasks/411-terminal-parent-rejection.md
[t412]: archive/tasks/412-transaction-invalidation.md
[t413]: archive/tasks/413-utxo-spend-identity.md
[t414]: archive/tasks/414-utxo-amount-bounds.md
[t415]: archive/tasks/415-utxo-public-integration-tests.md
[t416]: archive/tasks/416-database-benchmark-fixtures.md
[t417]: archive/tasks/417-start-to-synced-benchmark.md
[t418]: archive/tasks/418-list-unspent-benchmark.md
[t419]: archive/tasks/419-address-read-benchmark.md
[t420]: archive/tasks/420-transaction-read-benchmark.md
[t421]: archive/tasks/421-sql-passphrase-commit-reconciliation.md
[t422]: archive/tasks/422-manager-load-cancellation.md
[t423]: archive/tasks/423-manager-chain-source-cutover.md
[t424]: archive/tasks/424-transaction-utxo-integrity-adr.md
[t425]: archive/tasks/425-separate-transaction-authoring-wrappers.md
[t426]: tasks/426-sql-transaction-output-aggregates.md
[t427]: archive/tasks/427-controller-lifecycle-credential-itests.md
[t428]: archive/tasks/428-controller-sync-info-itests.md
[t429]: archive/tasks/429-account-mutation-itests.md
[t430]: archive/tasks/430-account-query-itests.md
[t431]: archive/tasks/431-address-allocation-lookup-itests.md
[t432]: archive/tasks/432-address-import-script-itests.md
[t433]: archive/tasks/433-wallet-sync-test-boundary.md
[t434]: archive/tasks/434-transaction-creation-itests.md
[t435]: archive/tasks/435-transaction-publication-itests.md
[t436]: archive/tasks/436-transaction-read-itests.md
[t437]: archive/tasks/437-transaction-label-itests.md
[t438]: archive/tasks/438-psbt-decoration-combination-itests.md
[t439]: archive/tasks/439-psbt-funding-itests.md
[t440]: archive/tasks/440-psbt-signing-finalization-itests.md
[t441]: archive/tasks/441-signer-derivation-ecdh-itests.md
[t442]: archive/tasks/442-signer-signing-itests.md
[t443]: archive/tasks/443-unsafe-signer-itests.md
[t444]: archive/tasks/444-wallet-receive-reload-scenario.md
[t445]: archive/tasks/445-account-signing-scenario.md
[t446]: archive/tasks/446-transaction-spend-publish-scenario.md
[t447]: archive/tasks/447-psbt-workflow-scenario.md
[t448]: archive/tasks/448-sync-rollback-scenario.md
[t449]: archive/tasks/449-multi-wallet-sql-isolation-scenario.md
[t450]: archive/tasks/450-bitcoind-compatibility-scenario.md
[t451]: archive/tasks/451-chain-version-itest-matrix.md
[t452]: archive/tasks/452-key-only-recovery-derivation.md
[t453]: archive/tasks/453-serialize-manager-wallet-publication.md
[t454]: archive/tasks/454-postgres-transaction-isolation.md
[t455]: archive/tasks/455-exact-wallet-sync-status.md
[t456]: archive/tasks/456-manager-runtime-configuration.md
[t457]: archive/tasks/457-process-local-manager-lease.md
[t458]: archive/tasks/458-manager-operation-admission.md
[t459]: archive/tasks/459-manager-startup-wallet-assembly.md
[t460]: archive/tasks/460-sequential-account-invalid-children.md
[t461]: archive/tasks/461-address-batch-itests.md
[t462]: archive/tasks/462-account-mutation-error-itests.md
[t463]: archive/tasks/463-path-bound-utxo-identity-itests.md
[t464]: archive/tasks/464-no-chain-sync-account-query-itests.md
[t465]: archive/tasks/465-new-address-result-itests.md
[t466]: archive/tasks/466-oldest-unused-address-itests.md
[t467]: archive/tasks/467-indeterminate-commit-identity.md
[t468]: archive/tasks/468-activate-no-chain-sync-account-creation.md
[t469]: archive/tasks/469-sign-psbt-with-effective-keys.md
[t470]: archive/tasks/470-lnd-wallet-port.md
[t471]: archive/tasks/471-three-backend-list-unspent-benchmark.md
[t472]: archive/tasks/472-multi-wallet-rescan-isolation-scenario.md
[t473]: tasks/473-extract-legacy-address-script-state.md
[t474]: archive/tasks/474-authored-change-watch.md
[t475]: archive/tasks/475-wallet-transaction-subscription.md
[t476]: tasks/476-read-legacy-sql-walletdb-source.md
[t477]: tasks/477-import-legacy-snapshot-postgres.md
[t478]: archive/tasks/478-retain-spend-confirmation-leases.md
[t479]: archive/tasks/479-mix-imported-xpub-accounts.md
[t480]: archive/tasks/480-own-raw-imports-in-one-wallet.md
[t481]: archive/tasks/481-persist-imported-account-address-schema.md
[t482]: archive/tasks/482-fund-imported-inputs-without-origin.md
[t483]: archive/tasks/483-preserve-labels-on-chain-replay.md
[t484]: archive/tasks/484-align-authoring-confirmation-height.md
[t485]: tasks/485-convert-legacy-sql-wallets-through-manager.md
[t486]: archive/tasks/486-freeze-native-sql-schema.md
[t487]: archive/tasks/487-compile-lnd-with-managed-wallet.md
[t488]: archive/tasks/488-passphrase-request-ownership.md
[t489]: archive/tasks/489-passphrase-shutdown-context.md
[t490]: archive/tasks/490-get-utxo-benchmark.md
[t491]: archive/tasks/491-get-account-benchmark.md
[t492]: archive/tasks/492-list-accounts-benchmark.md
[t493]: tasks/493-distinguish-unknown-transaction-fees.md
[t494]: tasks/494-psbt-auth-decode-multisig-up-to-20.md
[t495]: tasks/495-design-retained-failed-tx-gc.md
[t496]: tasks/496-design-wallet-chain-notifier-reader.md
[t497]: tasks/497-broadcast-benchmark.md
[t498]: tasks/498-address-allocation-benchmark.md
[t499]: tasks/499-utxo-lease-benchmark.md
[t500]: tasks/500-tx-authoring-psbt-funding-benchmark.md
[t501]: tasks/501-vault-signer-psbt-signing-benchmark.md
[t502]: tasks/502-tx-writer-benchmark.md
[t503]: tasks/503-script-for-output-benchmark.md
[t504]: tasks/504-account-creation-import-benchmark.md
[t505]: tasks/505-remove-imported-watch-only-accounts.md
[t506]: tasks/506-list-leased-outputs-benchmark.md

[lnd77]: https://github.com/yyforyongyu/lnd/pull/77
[lnd82]: https://github.com/yyforyongyu/lnd/pull/82
[lnd11652]: https://github.com/lightningnetwork/lnd/pull/11652
[lnd11653]: https://github.com/lightningnetwork/lnd/pull/11653
[lnd11654]: https://github.com/lightningnetwork/lnd/pull/11654
[lnd11657]: https://github.com/lightningnetwork/lnd/pull/11657
[lnd11658]: https://github.com/lightningnetwork/lnd/pull/11658
[lnd11667]: https://github.com/lightningnetwork/lnd/pull/11667
[lnd11717]: https://github.com/lightningnetwork/lnd/pull/11717
[lnd11718]: https://github.com/lightningnetwork/lnd/pull/11718
[lnd11719]: https://github.com/lightningnetwork/lnd/pull/11719

[pr1303]: https://github.com/btcsuite/btcwallet/pull/1303
[pr1307]: https://github.com/btcsuite/btcwallet/pull/1307
[pr1308]: https://github.com/btcsuite/btcwallet/pull/1308
[pr1313]: https://github.com/btcsuite/btcwallet/pull/1313
[pr1314]: https://github.com/btcsuite/btcwallet/pull/1314
[pr1316]: https://github.com/btcsuite/btcwallet/pull/1316
[pr1319]: https://github.com/btcsuite/btcwallet/pull/1319
[pr1320]: https://github.com/btcsuite/btcwallet/pull/1320
[pr1321]: https://github.com/btcsuite/btcwallet/pull/1321
[pr1322]: https://github.com/btcsuite/btcwallet/pull/1322
[pr1323]: https://github.com/btcsuite/btcwallet/pull/1323
[pr1324]: https://github.com/btcsuite/btcwallet/pull/1324
[pr1326]: https://github.com/btcsuite/btcwallet/pull/1326
[pr1327]: https://github.com/btcsuite/btcwallet/pull/1327
[pr1328]: https://github.com/btcsuite/btcwallet/pull/1328
[pr1329]: https://github.com/btcsuite/btcwallet/pull/1329
[pr1330]: https://github.com/btcsuite/btcwallet/pull/1330
[pr1331]: https://github.com/btcsuite/btcwallet/pull/1331
[pr1332]: https://github.com/btcsuite/btcwallet/pull/1332
[pr1334]: https://github.com/btcsuite/btcwallet/pull/1334
[pr1335]: https://github.com/btcsuite/btcwallet/pull/1335
[pr1336]: https://github.com/btcsuite/btcwallet/pull/1336
[pr1338]: https://github.com/btcsuite/btcwallet/pull/1338
[pr1341]: https://github.com/btcsuite/btcwallet/pull/1341
[pr1342]: https://github.com/btcsuite/btcwallet/pull/1342
[pr1344]: https://github.com/btcsuite/btcwallet/pull/1344
[pr1345]: https://github.com/btcsuite/btcwallet/pull/1345
[pr1346]: https://github.com/btcsuite/btcwallet/pull/1346
[pr1347]: https://github.com/btcsuite/btcwallet/pull/1347
[pr1348]: https://github.com/btcsuite/btcwallet/pull/1348
[pr1349]: https://github.com/btcsuite/btcwallet/pull/1349
[pr1353]: https://github.com/btcsuite/btcwallet/pull/1353
[pr1354]: https://github.com/btcsuite/btcwallet/pull/1354
[pr1355]: https://github.com/btcsuite/btcwallet/pull/1355
[pr1356]: https://github.com/btcsuite/btcwallet/pull/1356
[pr1357]: https://github.com/btcsuite/btcwallet/pull/1357
[pr1358]: https://github.com/btcsuite/btcwallet/pull/1358
[pr1359]: https://github.com/btcsuite/btcwallet/pull/1359
[pr1363]: https://github.com/btcsuite/btcwallet/pull/1363
[pr1365]: https://github.com/btcsuite/btcwallet/pull/1365
[pr1366]: https://github.com/btcsuite/btcwallet/pull/1366
[pr1367]: https://github.com/btcsuite/btcwallet/pull/1367
[pr1368]: https://github.com/btcsuite/btcwallet/pull/1368
[pr1369]: https://github.com/btcsuite/btcwallet/pull/1369
[pr1371]: https://github.com/btcsuite/btcwallet/pull/1371
[pr1372]: https://github.com/btcsuite/btcwallet/pull/1372
[pr1374]: https://github.com/btcsuite/btcwallet/pull/1374
[pr1379]: https://github.com/btcsuite/btcwallet/pull/1379
[pr1380]: https://github.com/btcsuite/btcwallet/pull/1380
[pr1383]: https://github.com/btcsuite/btcwallet/pull/1383
[pr1384]: https://github.com/btcsuite/btcwallet/pull/1384
[pr1386]: https://github.com/btcsuite/btcwallet/pull/1386
[pr1388]: https://github.com/btcsuite/btcwallet/pull/1388
[pr1389]: https://github.com/btcsuite/btcwallet/pull/1389
[pr1392]: https://github.com/btcsuite/btcwallet/pull/1392
[pr1393]: https://github.com/btcsuite/btcwallet/pull/1393
[pr1394]: https://github.com/btcsuite/btcwallet/pull/1394
[pr1399]: https://github.com/btcsuite/btcwallet/pull/1399
[pr1400]: https://github.com/btcsuite/btcwallet/pull/1400
[pr1407]: https://github.com/btcsuite/btcwallet/pull/1407
[pr1408]: https://github.com/btcsuite/btcwallet/pull/1408
[pr1409]: https://github.com/btcsuite/btcwallet/pull/1409
[pr1410]: https://github.com/btcsuite/btcwallet/pull/1410
[pr1411]: https://github.com/btcsuite/btcwallet/pull/1411
[pr1412]: https://github.com/btcsuite/btcwallet/pull/1412
[pr1413]: https://github.com/btcsuite/btcwallet/pull/1413
[pr1414]: https://github.com/btcsuite/btcwallet/pull/1414
[pr1415]: https://github.com/btcsuite/btcwallet/pull/1415
[pr1416]: https://github.com/btcsuite/btcwallet/pull/1416
[pr1417]: https://github.com/btcsuite/btcwallet/pull/1417
[pr1419]: https://github.com/btcsuite/btcwallet/pull/1419
[pr1421]: https://github.com/btcsuite/btcwallet/pull/1421
[pr1422]: https://github.com/btcsuite/btcwallet/pull/1422
[pr1423]: https://github.com/btcsuite/btcwallet/pull/1423
[pr1426]: https://github.com/btcsuite/btcwallet/pull/1426
[pr1429]: https://github.com/btcsuite/btcwallet/pull/1429
[pr1430]: https://github.com/btcsuite/btcwallet/pull/1430
[pr1431]: https://github.com/btcsuite/btcwallet/pull/1431
[pr1433]: https://github.com/btcsuite/btcwallet/pull/1433
[pr1435]: https://github.com/btcsuite/btcwallet/pull/1435
[pr1437]: https://github.com/btcsuite/btcwallet/pull/1437
[pr1442]: https://github.com/btcsuite/btcwallet/pull/1442
[pr1444]: https://github.com/btcsuite/btcwallet/pull/1444
[pr1445]: https://github.com/btcsuite/btcwallet/pull/1445
[pr1446]: https://github.com/btcsuite/btcwallet/pull/1446
[pr1447]: https://github.com/btcsuite/btcwallet/pull/1447
[pr1448]: https://github.com/btcsuite/btcwallet/pull/1448
[pr1449]: https://github.com/btcsuite/btcwallet/pull/1449
[pr1453]: https://github.com/btcsuite/btcwallet/pull/1453
[pr1457]: https://github.com/btcsuite/btcwallet/pull/1457
[pr1458]: https://github.com/btcsuite/btcwallet/pull/1458
[pr1459]: https://github.com/btcsuite/btcwallet/pull/1459
[pr1460]: https://github.com/btcsuite/btcwallet/pull/1460
[pr1461]: https://github.com/btcsuite/btcwallet/pull/1461
[pr1462]: https://github.com/btcsuite/btcwallet/pull/1462
[pr1463]: https://github.com/btcsuite/btcwallet/pull/1463
[pr1466]: https://github.com/btcsuite/btcwallet/pull/1466
[pr1470]: https://github.com/btcsuite/btcwallet/pull/1470
[pr1471]: https://github.com/btcsuite/btcwallet/pull/1471
[pr1472]: https://github.com/btcsuite/btcwallet/pull/1472
[pr1480]: https://github.com/btcsuite/btcwallet/pull/1480
[pr1481]: https://github.com/btcsuite/btcwallet/pull/1481
[pr1486]: https://github.com/btcsuite/btcwallet/pull/1486
[pr1488]: https://github.com/btcsuite/btcwallet/pull/1488
[pr1500]: https://github.com/btcsuite/btcwallet/pull/1500
[pr1501]: https://github.com/btcsuite/btcwallet/pull/1501
[pr1508]: https://github.com/btcsuite/btcwallet/pull/1508
[pr1509]: https://github.com/btcsuite/btcwallet/pull/1509
[pr1513]: https://github.com/btcsuite/btcwallet/pull/1513
[pr1520]: https://github.com/btcsuite/btcwallet/pull/1520
[pr1524]: https://github.com/btcsuite/btcwallet/pull/1524
[pr1558]: https://github.com/btcsuite/btcwallet/pull/1558
[pr1560]: https://github.com/btcsuite/btcwallet/pull/1560
[pr1564]: https://github.com/btcsuite/btcwallet/pull/1564
[pr1566]: https://github.com/btcsuite/btcwallet/pull/1566
[pr1568]: https://github.com/btcsuite/btcwallet/pull/1568
[pr1455]: https://github.com/btcsuite/btcwallet/pull/1455
[pr1579]: https://github.com/btcsuite/btcwallet/pull/1579
[pr1605]: https://github.com/btcsuite/btcwallet/pull/1605
