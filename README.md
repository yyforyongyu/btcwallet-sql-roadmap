# btcwallet SQL wallet roadmap

This private repository coordinates the remaining work on btcwallet's
maintained SQL-backed `wallet/` library.

## How to use this repository

For numbered work:

1. Read [AGENTS.md](AGENTS.md) for the workflow and task rules.
2. Read [QUEUE.md](QUEUE.md) for the delivery phases and open
   dependencies.
3. Check [ACTIVE.md](ACTIVE.md) for active tasks, claims, and conflicts.
4. Select one active task or a coherent dependency stack.
5. Claim it and any dependent tasks you plan to stack in
   [ACTIVE.md](ACTIVE.md) before implementation.
6. Implement one task per branch and PR in its owning repository, stacking
   dependent PRs when that advances the chain.
7. After merge, archive the task and refresh the state map directly on `main`.

Claiming a task does not claim its dependencies. A task may be claimed before
its dependencies finish, and its PR may be stacked on an open prerequisite.
Hard dependencies still control bottom-up merge order and completion.

Unplanned PRs need no retrospective task file. After a PR merges into
`btcsuite/btcwallet`'s `master` branch (alongside historical PRs merged into
`sql-wallet` prior to its 2026-12-08 merge), count it under QUEUE's `Done`
section as one ad hoc task unless it is already a numbered task's implementation
PR. See [ad hoc PR accounting](AGENTS.md#ad-hoc-pr-accounting) for deduplication
and counts. Ad hoc completion does not reduce the numbered backlog.

## Sources of truth

| Information | Source |
| --- | --- |
| Numbered-task type, scope, and complete dependency graph | Individual file under [tasks/](tasks/) |
| Ad hoc scope and completion evidence | Merged PR linked from [QUEUE.md](QUEUE.md#done) |
| Delivery phases, open dependencies, completed PRs, supersession, and deferral | [QUEUE.md](QUEUE.md) |
| Active tasks, claims, and in-progress PRs | [ACTIVE.md](ACTIVE.md) |
| Task catalog and next number | [tasks/README.md](tasks/README.md) |
| Task shape | [TASK_TEMPLATE.md](TASK_TEMPLATE.md) |
| Agent workflow | [AGENTS.md](AGENTS.md) |
| Historical work | [archive/](archive/) |
| Derived machine-readable graph | [DEPENDENCY_GRAPH.json](DEPENDENCY_GRAPH.json) |

`DEPENDENCY_GRAPH.json` is an inspection snapshot, not a source of truth. It
records its source commit and includes direct edges, transitive closures,
dependency components, and scheduling-impact counts.

Do not duplicate task types, dependencies, or the complete backlog in this
file. Each numbered task owns its type, scope, and dependency contract. QUEUE
groups the work into delivery phases, and `ACTIVE.md` separately owns live
execution state.

## Delivery milestones

Phases 1, 2A, and pre-merge 2B verification completed prior to merging
`sql-wallet` into `btcsuite/btcwallet` `master` on 2026-12-08 and preparing
`v0.19.0` ([#1608](https://github.com/btcsuite/btcwallet/pull/1608)).
[Task 487](archive/tasks/487-compile-lnd-with-managed-wallet.md) completed its
compile-proof milestone by explicit acceptance on 2026-11-02, and
[Task 470](archive/tasks/470-lnd-wallet-port.md) completed `lnd` runtime parity
before the `lnd` port merged into `lightningnetwork/lnd` `master` on 2026-12-10
through [lnd #11717](https://github.com/lightningnetwork/lnd/pull/11717),
[#11718](https://github.com/lightningnetwork/lnd/pull/11718), and
[#11719](https://github.com/lightningnetwork/lnd/pull/11719).

All remaining open tasks—benchmarks, legacy-to-native SQL migration, bug and
gap fixes, features, and design contracts—are consolidated in Phase 4, and
every open numbered task appears in `ACTIVE.md` under `Active Tasks` (grouped
into `Bug and Gap Fixes`, `Migration`, and `Benchmarks`).
Relevant fixes and passing behavioral evidence continue to gate enabling each
affected runtime path. Modern kvdb stays supported for the current and next
release; Task 353's retirement is deferred. [QUEUE.md](QUEUE.md) owns placement
and gates.

## Scope

The maintained public APIs under `wallet/` are the target. A Bug fix must name
the maintained public component, a reachable trigger, and the wrong public
result. Normal production corrections stay in `package wallet` and directly
owned `wallet/internal` implementations. Existing legacy and external types
may be consumed unchanged, but their packages do not become part of the task.

Do not expand an ordinary Wallet fix into `waddrmgr`, `wtxmgr`, `walletdb`, the
`wallet/txauthor`, `wallet/txrules`, or `wallet/txsizes` modules, CLI, RPC,
Loader, lnd, daemon production, or deprecated Wallet methods and tests. Tasks
357 and 401 are narrow historical exceptions, not precedent. If the required
behavior cannot stay Wallet-owned, revise the task or obtain explicit approval
before implementation. [Tasks 470](archive/tasks/470-lnd-wallet-port.md) and
[487](archive/tasks/487-compile-lnd-with-managed-wallet.md) own the lnd runtime and
compile cutovers as explicit exceptions.

An integration-test task owns the tested public contract. Test and CI files may
live elsewhere, but any production correction remains Wallet-owned. Fix bugs
revealed by required cases in the same task and implementation PR, keep the
regression coverage, and leave unrelated production changes out.
Production fixes include focused tests and update existing affected itests;
they do not wait for separate coverage tasks. Later tests exercise implemented
behavior. Reuse available fixtures without imposing test-file ordering.
Keep benchmark tasks measurement-only and record defects they expose as
separate implementation tasks.
Run shared public contracts on kvdb, SQLite, and PostgreSQL. If a backend
cannot represent a scenario, document that structural exclusion in its task.
The selected benchmarks follow the
[scoped execution exception](AGENTS.md#scope-rules); shared public
integration-test requirements remain unchanged.

## Creating or changing a numbered task

Start from [TASK_TEMPLATE.md](TASK_TEMPLATE.md), use the next number in the
[task catalog](tasks/README.md), and follow [AGENTS.md](AGENTS.md)'s signed
direct-to-`main` roadmap update workflow.

Earlier plans are preserved under [archive/](archive/) as evidence, not current
instruction.
