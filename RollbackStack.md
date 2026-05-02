# Rollback Stack

The rollback stack is a fixed-size LIFO stack on the worker's stack that holds **handles on the rollback entries** stored in the table. The actual rollback data (undo actions and saved tuples) lives in the table's rollback data hashtable ([shadow table](Table.md#shadow-table-approach)); the worker only holds opaque `OpHandle` references that tell the table which rollback entry to unwind.

## Relationship to Table

The table owns the rollback data. Each CRUD operation that mutates state (`insert`, `update`, `remove`) writes an undo record into the table's shadow/rollback storage and returns an `OpHandle`. The worker pushes the handle onto the rollback stack. When rollback is needed, the worker replays the handles in reverse (LIFO); the table uses each handle to locate and apply the corresponding undo action, restoring the original tuple state.

See [Table](Table.md) for the rollback data hashtable and shadow table design.

## Relationship to Worker Thread

The rollback stack is part of the worker's runtime state alongside the commit queue. See [Worker Thread](WorkerThread.md) for the overall model. The stack is a simple fixed array on the thread stack, bounded by `PAWNDB_MAX_ROLLBACK_ITEMS` (see `include/pawndb/params.h`).

## Purpose

- Hold handles that reference undo entries in the table's rollback shadow
- Enable the worker to drive rollback without owning the rollback data itself
- Enforce LIFO unwind order when a transaction aborts

## Lifecycle

1. **Push** — a mutating CRUD operation (`insert`, `update`, `remove`) returns an `OpHandle`; the worker pushes it onto the rollback stack.
2. **Hold** — handles remain stacked on the worker until the transaction terminates.
3. **Commit** — the worker replays each handle forward; the table clears the corresponding rollback entry (modify-in-place means no data work is needed).
4. **Rollback** — the worker replays each handle in reverse (LIFO); the table applies the undo action (restore original tuple, re-insert deleted record, or delete inserted record).

## Structure

A rollback stack entry is an `OpHandle` — an opaque reference that the table uses to locate the corresponding rollback shadow entry. It carries no undo data itself; the table resolves it to `(txn_id, record_key)` internally and applies the stored undo action.
