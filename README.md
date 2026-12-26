# SavepointScopeReceipt

[配布ZIPをダウンロード](./SavepointScopeReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**A released inner savepoint is not a committed transaction.**

An offline SQLite transaction-history migration reviewer. Detect shadowed savepoint names, retained rollback targets, mistaken releases and premature commits by comparing both the writer's visible table and a separate reader's committed table. Find the minimum permitted changes to shared transaction call-group commands/names while restoring selected old observations and protecting other candidate observations. Verify actual SQLite behavior on synthetic databases and optionally export the closed committed repaired database.

## Why

Suppose an outer and inner savepoint use the same name s. A ROLLBACK TO s reaches the most recent matching savepoint, not the outer one; RELEASE s then removes only that inner mark and descendants. The writer may see updated rows even though the observer cannot. Closing the writer drops uncommitted changes.

Example 01 compares an outer/inner distinct-name old history with a duplicate-name candidate. It restores the outer rollback and outer release using one authorized inner-name change instead of changing the three other commands. Example 02 locks names and blocks. Example 03 catches a premature COMMIT where the old inner RELEASE should leave changes uncommitted. Example 04 verifies that ROLLBACK TO retains the matching mark and can be repeated. Example 07 closes/reopens the writer to demonstrate final committed state. Example 12 requires a closed ending even when no intermediate observation is selected.

    python savepoint_scope.py examples/01-duplicate-shadow/contract.json
    python savepoint_scope.py examples/01-duplicate-shadow/contract.json --native-check
    python savepoint_scope.py examples/01-duplicate-shadow/contract.json --export-db my-repair.sqlite
    python savepoint_scope.py examples/01-duplicate-shadow/repaired-contract.json --native-check

The optional export creates a new SQLite file from the actual synthetic writer after it has closed and rolled back any still-active transaction. It does not update an existing database. For a generated ready file you can inspect:

    import sqlite3
    from pathlib import Path
    c = sqlite3.connect(Path("my-repair.sqlite").resolve().as_uri()+"?mode=ro", uri=True)
    print(c.execute("SELECT id,value FROM ledger ORDER BY id").fetchall())
    print(c.execute("PRAGMA integrity_check").fetchone())
    c.close()

Examples include the actual repaired synthetic database, receipt and committed-rows.json. Empty committed state is a legitimate outcome in some examples.

## Existing behavior and difference

[SQLite SAVEPOINT documentation](https://www.sqlite.org/lang_savepoint.html) defines nested savepoints, duplicate names, newest matching mark, ROLLBACK TO retention, RELEASE merging and outer release commit. [SQLite transaction documentation](https://www.sqlite.org/lang_transaction.html) describes explicit transactions, autocommit, isolation, rollback on connection close and transaction visibility. The tool uses those existing primitives and actual two-connection behavior. It adds a shared control migration contract, observer-visible durability evidence, exact bounded minimum authorized controls, and a generated final committed database.

[ConflictSlate](https://github.com/Masanori-Spec/conflict-slate) reviews SQLite UPSERT conflicting unique indexes, update targets and conflict resolution. SavepointScopeReceipt concerns transaction boundaries, nested savepoint addressing and visible/committed tables for a fixed simple key-value schema. It does not change uniqueness constraints or conflict-resolution clauses. This is a scoped functional comparison, not a claim of world-first novelty, patentability, performance or market demand.

## Requirements

Python 3.10+ standard library (sqlite3 for native verification/export). Tested Linux Python 3.12.16 / SQLite 3.55.0 and Python 3.13.5 / SQLite 3.46.1. It creates separate temporary synthetic files and connections with isolation_level=None, the default rollback journal on a fresh database, no concurrent outstanding reader cursor, and explicit BEGIN/SAVEPOINT/RELEASE/ROLLBACK/COMMIT. No network, credentials, install or paid dependencies. Not a stress test of locking, WAL or concurrent writers.

## Contract

Copy an example contract.json. Exact fields initial, old, candidate, allow, end_policy, events.

- initial: up to 16 unique {"id":"item","value":3} rows; values integer -1,000,000..1,000,000. A fixed table ledger(id TEXT PRIMARY KEY, value INTEGER NOT NULL), WITHOUT ROWID. Same initial table for old/candidate.
- old and candidate: map shared call-group IDs to actions {"op":"savepoint","name":"s"} etc. Allowed operations begin/commit/rollback (name:null), savepoint/release/rollback_to (nonempty name). ASCII name comparisons modeled case-insensitively as observed in both tested SQLite versions. Every used group has one action. Each occurrence of a group uses that exact action.
- allow: map group to up to eight distinct allowed additional action objects. Candidate always permitted; switching command costs 1 and changing its name (including null ↔ name) costs 1 independently. Names/commands must be explicitly listed. No implicit authorization to replace RELEASE with COMMIT.
- end_policy: observations or closed. closed additionally demands no active transaction after the last declared event. It does not itself demand any unobserved local changes are committed.
- events: 1–64, up to 8 distinct control groups; operation IDs unique. All identifiers 1–48 ASCII letters/digits/dash/underscore. Each event contains id, kind, group, key, value, observe, policy.

Event examples:
- {"id":"begin","kind":"control","group":"outer","key":null,"value":null,"observe":"full","policy":"ignore"}
- {"id":"set","kind":"put","group":null,"key":"item","value":4,"observe":"visible","policy":"restore_old"}
- delete: key as above, value null. read: key/value/group null, no mutation. reopen: key/value/group null, close writer and open new connection to the same synthetic DB, rolling back anything still active.
- observe: visible = writer's entire ID/value pairs, committed = separate reader's entire pairs, active = SQLite transaction bool, status = ok / no_savepoint / already_transaction / no_transaction, full = all four. policy restore_old, protect_candidate, or ignore. Ignore executes the step without a required observation. At least one required observation or closed end policy is necessary.

Put is a fixed upsert into the simple synthetic schema, delete removes only that key, read selects current table, reopen closes only the writer. No other SQL statements, arbitrary identifiers/literals, trigger/constraint or production file edits. Values in real native operations are passed via SQLite parameters; bounded savepoint names are quoted. All allowed transaction-command alternatives are explicit. Correctness is scoped to these histories, not a safe general migration of every database operation.

## Receipt and minimum proof

events shows old/candidate/repaired status, visible and committed pairs, active flag, and modeled stack (lowercased savepoint names, null explicit BEGIN marker). The stack is model evidence, not a directly introspected native SQLite property; observers must use the four allowed observations. In error cases the model keeps/resets data according to SQLite's documented transaction command outcomes; actual SQLite verifies error classes and both connections' rows.

The DP state is committed table, writer-visible table, stack of rollback checkpoints (including transaction marker), and chosen action for each control group still needed later. At first group use enumerate explicitly allowed choices, charge command/name differences exactly once. At last use drop only the group-setting field; saved checkpoints and names remain in the stack. Reject a transition violating a required observation. Equal state has identical possible future behavior under these fixed operations, so retaining the cheapest prefix preserves a minimum. After the last step apply closed-end constraint if requested. Ties use deterministic lexical path order. A zero-cost candidate is trivially minimal. The algorithm does not change or replay extra writes.

search reports incoming/outgoing/rejected state counts, first observation mismatch per step, peak frontier and transitions. Blocked means no permitted state satisfies observations or each remaining solution is still active at the closed-end check. Fixed caps of 8,192 frontier states and 500,000 transitions return indeterminate (no repair or infeasibility claim) on overrun. Stress fixture hits the frontier cap. Dense independent transaction blocks collapse because released checkpoints and expired controls do not affect the future.

repair.controls, total cost, command/name change list and committed_after_close describe ready output. Copy proposed controls into candidate of a fresh contract and rerun. Exit 0 already_matches/repairable, 2 blocked, 3 indeterminate, 1 invalid/native unavailable. --native-check actually executes every event separately on a writer and reads the table independently from a second connection after each event. It closes and reopens the DB at the end to verify what persisted. --export-db writes only a newly named SQLite file for a ready result, reopens it read-only and integrity-checks it. SQLite file binary headers may differ across library versions; committed values and integrity are compared independent of file encoding.

Out of scope: existing SQLite files, connection pools, pending SQL cursors, WAL/locking behavior under real concurrent transactions, crashes/power failure, triggers/deferred foreign-key errors, constraint rollback algorithms, arbitrary SQL, transaction options beyond the declared commands, multiple tables, or unobserved output guarantees. Closing and reopening verifies ordinary persistence in the test, not crash durability under every filesystem/storage configuration.

## Verification

    python -B tests/oracle.py --pure
    python -B tests/oracle.py
    python -B tests/fixtures.py
    python -B tests/guards.py

Fixture generation refuses an existing repair.sqlite; use a fresh copy with no examples directory for regeneration. Independent simulator stores an undo log and marks rather than snapshot copies. It exhaustively enumerates small group controls with cost pruning, checks nine dense known-cost cases and one stress cap. Actual two-connection SQLite validates all event observations. Additional branch probes replay a prefix and issue RELEASE/ROLLBACK TO for observed or absent names, comparing actual effects to independent undo-log expectations; these test inferred stack behavior rather than assume direct stack introspection.

Reference: 210 contracts / 2,100 events, 2,565 exhaustive configurations / 1,542 independent evaluations, 21,285 DP transitions. Actual 577 profiles / 5,731 events / 4,743 writer row occurrences / 3,585 observer row occurrences / 1,349 expected transaction errors, plus 904 independent native branch probes. 69 repairs, 88 unchanged, 52 blocked, one indeterminate. CLI 36 examples, 30 ready contract rechecks and read-only generated DB reopens, 35 invalid input guards plus one existing-export refusal. Reports in verification/. Only synthetic data and stated SQLite versions tested; real workloads and other engines unverified. MIT applies to authored code; sqlite3 library is external and not bundled.
