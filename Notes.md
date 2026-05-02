# Notes

## Optimistic Transaction Model

PawnDB is **optimistic** — all CRUD operations modify the main table in place immediately. This makes commit and rollback asymmetric:

- **Commit is cheap** — the data is already in place; only the rollback entry is cleared and locks are released.
- **Rollback is expensive** — every undo action must be replayed in reverse (LIFO), restoring original tuples from the shadow table.

Design transactions to minimize aborts. Prefer smaller, focused transactions that are likely to succeed.

## One Mutation Per Record Per Transaction

A transaction can modify a given record **at most once**. Inserting then updating the same record, or updating it twice, is rejected.

This is a consequence of the [shadow table](Table.md#shadow-table-approach) design: there is one rollback slot per record. A second mutation would need a second slot that doesn't exist. If multiple mutations per record are needed, widen the shadow table with more columns per slot.
