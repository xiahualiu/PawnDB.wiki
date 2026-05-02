# Worker Thread

A worker thread processes a single transaction. Its lifetime is identical to the transaction it works on — created when the transaction begins, destroyed when it commits or aborts.

## Execution Model

The worker carries out operations by calling the abstract [Table](Table.md) interface. It is **table-type-agnostic** — it operates on any table through the type-erased base class without knowing the concrete tuple type. All serialization and deserialization is handled internally by the table implementation.

The worker also validates every operation against the current transaction phase. For example, lock acquisition is only allowed in the growing phase; lock release only in the shrinking phase; CRUD operations are rejected during commit or abort. This ensures the transaction stays in a valid state and follows Strict 2-PL protocol.

## Worker Runtime (mutable, worker-owned)

Maintained on the worker's stack during execution:

- **Transaction phase** — growing, shrinking, commit, or abort.
- **Commit queue** — fixed-size FIFO queue of `OpHandle` references to lock table entries. The worker replays handles at commit to release locks; the actual lock state lives in each table's lock table. See [Commit Queue](CommitQueue.md).
- **Rollback stack** — fixed-size LIFO stack of `OpHandle` references to rollback shadow entries. The worker replays handles in reverse at rollback; the actual undo data lives in each table's shadow table. See [Rollback Stack](RollbackStack.md).

The worker owns neither the lock table nor the rollback data — it only holds opaque handles that instruct the table what to do at transaction boundaries.

## Worker Context (immutable)

Set once at creation by the main thread:

- Transaction ID
- Job channel handle (main → worker)
- Return channel handle (worker → main)
