# Commit Queue

The commit queue is a fixed-size FIFO queue on the worker's stack that holds **handles on the locks to release** after a transaction commits. The actual lock state lives in the lock table on each [Table](Table.md) object; the worker's queue only stores opaque references (`OpHandle`) that tell the table which lock entries to revoke.

## Relationship to Table

The table owns the lock table and is the authoritative source for lock ownership. At commit time, the worker replays each handle from the queue in FIFO order; the table matches `(txn_id, record_key)` in its lock table and revokes the corresponding entry, releasing the lock. See [Table](Table.md) for the lock table design.

## Relationship to Worker Thread

The commit queue is part of the worker's runtime state alongside the rollback stack. See [Worker Thread](WorkerThread.md) for the overall model. The queue is a simple fixed array on the thread stack, bounded by `PAWNDB_MAX_COMMIT_ITEMS` (see `include/pawndb/params.h`).

## Purpose

- Hold handles that reference lock table entries to be released at commit
- Enable the worker to drive lock release without owning the lock state itself
- Ensure locks are released in the correct FIFO order when a transaction commits

## Lifecycle

1. **Enqueue** — after a successful lock operation (`lock_shared`, `lock_exclusive`, `promote`), the table returns an `OpHandle`; the worker appends it to the commit queue.
2. **Hold** — handles remain queued on the worker's stack until the transaction terminates.
3. **Commit drain** — the worker replays each handle forward; the table revokes the matching lock entry. Locks are released in acquisition order (FIFO).
4. **Rollback drain** — the worker replays each handle in reverse (LIFO); symmetric with commit for Strict 2-PL.
5. **Yield** — a yielded lock is revoked immediately and its handle is **not** enqueued in the commit queue, since it is already released.

## Structure

A commit queue entry is an `OpHandle` — an opaque reference that the table uses to locate the corresponding lock table entry. It carries no lock data itself; the table resolves it to `(txn_id, record_key)` internally.
