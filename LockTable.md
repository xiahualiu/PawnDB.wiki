# Lock Table

Each [Table](Table.md) owns a **lock table** — an internal, fixed-size data structure that tracks which transaction holds which lock on which record. It is the authoritative source for lock ownership and lives with the table object, not on the worker.

The worker does **not** store any lock information directly. It only holds opaque `OpHandle` references, which it replays during commit or rollback to instruct the table to revoke the corresponding lock entries.

## Structure

A lock table entry contains:

- **`txn_id`** — the owning transaction.
- **`record_key`** — the specific record within the table.
- **`mode`** — **Shared** or **Exclusive**. Shared allows multiple readers; exclusive grants write access and blocks others.

The lock table is a simple hash set keyed by `(txn_id, record_key)`. Collisions are resolved by open addressing (linear probing), giving constant-time lookup in the typical case.

## Fixed Size

The lock table has a compile-time fixed capacity — one entry per record slot. No dynamic allocation occurs during transaction processing. When the table is full, additional lock requests fail and the transaction must abort.

## Mutex Scope

Only lock operations (`acquire`, `release`, `promote`, `yield`) are protected by a mutex. CRUD operations and commit/rollback do not need one — the lock table itself already guarantees that concurrent workers cannot touch the same record at the same time under Strict 2-PL.

## Relationship to Commit/Rollback

The lock table entry itself serves as the commit/rollback record — no separate lock hashtable is needed:

- **Commit** — the worker replays each `OpHandle` forward; the table matches `(txn_id, record_key)` and revokes the entry.
- **Rollback** — the worker replays each `OpHandle` in reverse (LIFO); symmetric with commit.
- **Yield** — the entry is revoked immediately; no handle is enqueued.

See [Commit Queue](CommitQueue.md) and [Rollback Stack](RollbackStack.md) for how the worker drives these operations.
