# Rollback Stack

The rollback stack collects undo operations for a worker while processing a transaction. It is a fixed‑size LIFO structure allocated on the worker thread’s stack and sized by `PAWNDB_MAX_ROLLBACK_ITEMS` (see `include/pawndb/params.h`). The stack is unwound if the transaction aborts, ensuring all speculative changes are reversed in exact opposite order.

## Relationship to Worker Thread

The rollback stack is one component of the worker’s runtime state along with lock tracking and the commit queue. For an overview of how these pieces fit together, see [Worker Thread](WorkerThread.md).

## Purpose

- Allow failed jobs to cleanly undo their modifications
- Support optimistic concurrency by letting workers speculatively modify tables
- Provide a deterministic reverse operation for each type of change

## Semantics

Because PawnDB is optimistic, most rollback entries are simple:

- **Insert** rollback removes the corresponding insert entry (no data was present before).
- **Delete** rollback reinserts the deleted value or, more commonly, flips a tombstone bit on the target row.

Updates are handled as a delete followed by an insert, so their rollbacks combine the above behaviors.

- **Update** entries are actually more involved. When a worker applies an update it:
  1. Modifies the target row value in place.
  2. Appends an auxiliary row containing the *old* value with its tombstone bit set to **dead**.  This extra entry lives in the same table solely to make rollback easy.

  During a rollback the corresponding stack entry directs the engine to remove the newly written value and to flip the tombstone on the old row back to **not dead**. Because the updated value already resides in the table no additional action is required on commit; from the rollback stack’s perspective the commit is a no‑op.

## Lifecycle

1. **Creation** – as a job executes, the worker pushes a rollback entry onto the stack before modifying data.
2. **Storage** – entries accumulate on the stack until the transaction completes or aborts.
3. **Application** – on rollback, the stack is popped and each entry applied in reverse order.
4. **Cleanup** – after application, the stack pointer resets; entries are implicitly discarded.

## Structure

Typical fields include:

- **transaction/worker ID** – links back to the originating job.
- **operation type** – insert, delete, update
- **original data** – for deletes and updates, the pre‑existing row value.  In the case of an update the entry also implicitly describes the auxiliary "dead" row that was written alongside the in‑place change.
- **tombstone info** – update entries need to record that a companion row was marked dead so that rollback can clear the tombstone.

Add code references or further details as needed.
