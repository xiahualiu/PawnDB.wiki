# Table (Abstract Base Class)

`Table` is an abstract base class that defines the uniform interface every data table in PawnDB must implement. Workers interact with tables exclusively through this interface, making them **table-type-agnostic** — a worker can operate on any table without knowing its concrete tuple type.

## Static Allocation

All storage is embedded directly in the concrete table object. No dynamic memory at runtime, memory footprint of each table must be fully known at compile time.

## Thread Safe

Only lock operations (acquire, release, promote, yield) are protected by a mutex. CRUD operations and commit/rollback do not need a mutex — the lock table already guarantees that concurrent workers cannot touch the same record at the same time, as long as they follow Strict 2-PL.

## Type-Less Data Interface

All data passed across the abstract interface is **type-erased**. The base class moves raw bytes through buffers; concrete subclasses handle serialization and deserialization internally.

## Lock Table

Each table maintains a **lock table** — an internal data structure that tracks which transaction holds which lock on which record. It is the authoritative source for lock ownership, consulted by every operation to validate access rights, and serves as the commit/rollback record for all lock operations.

### Responsibilities

- **Grant** — records a new lock assignment when a lock operation succeeds; the entry persists until the transaction terminates, acting as the deferred unlock instruction
- **Revoke** — removes the entry on yield, commit, or rollback, releasing the lock
- **Upgrade** — transitions `mode` from Shared to Exclusive on promote; the updated mode carries forward to commit/rollback
- **Query** — answers "does transaction X hold a lock on record Y?" for CRUD validation
- **Contention** — when a lock request cannot be satisfied (record held by another txn), the lock table informs whether the caller should block or fail

### Relationship to Commit/Rollback

No separate lock hashtable is needed. The lock table entry itself is the commit/rollback record for lock operations:

- **Commit**: the worker replays each `OpHandle` forward; the table matches `(txn_id, record_key)` in the lock table and revokes the entry, releasing the lock
- **Rollback**: the worker replays each `OpHandle` in reverse; the table matches `(txn_id, record_key)` and revokes the entry — symmetric with commit for Strict 2-PL
- **Yield**: the entry is revoked immediately rather than at commit/rollback, since the lock is released early

## Lock Operations (abstract interface)

Lock operations follow Strict 2-PL. They update the lock table directly; the lock table entry itself serves as the record that will drive lock release on commit or rollback.

| Operation | Type | Description |
| :--- | :--- | :--- |
| `wait_shared` | Blocking | Blocks until **any** record is available for shared access; returns the granted `record_key` |
| `wait_exclusive` | Blocking | Blocks until **any** record is available for exclusive access |
| `lock_shared` | Non-blocking | Acquires a shared lock on `key`; fails with `Unavailable` if an exclusive lock is held by another txn |
| `lock_exclusive` | Non-blocking | Acquires an exclusive lock on `key`; fails with `Unavailable` if any lock is held by another txn |
| `yield` | Non-blocking | Releases a shared lock immediately (Growing phase only) |
| `promote` | Non-blocking | Upgrades a shared lock to exclusive (Growing phase only) |

### Error Codes

| Error | Condition |
| :--- | :--- |
| `Timeout` | Blocking wait exceeded deadline |
| `Unavailable` | Non-blocking request conflicts with another transaction |
| `NotFound` | Record does not exist |
| `NotLocked` | `yield`/`promote` called on a record not held by `txn` |

## CRUD Operation APIs

| Operation | Returns | Required Lock | Description |
| :--- | :--- | :--- | :--- |
| `insert` | `OpHandle` | Auto-acquired Exclusive | Creates a new record invisible until commit; lock dropped on commit; rollback entry undoes the insert |
| `update` | `OpHandle` | Exclusive (must already hold) | Overwrites the record; original tuple saved as rollback data |
| `remove` | `OpHandle` | Exclusive (must already hold) | Lazy deletion (sets deleted flag, data stays in place); original tuple preserved for rollback |
| `read` | `std::size_t` | Shared or Exclusive | Serializes the record into caller buffer; generates no rollback entry |

## Pending Transaction State

The table tracks uncommitted data changes through a single **rollback data hashtable**. Lock state is tracked separately by the **lock table** (see above), which serves as the canonical record for lock release on commit and rollback — no separate lock hashtable is needed.

PawnDB is **optimistic** — all CRUD operations apply changes directly to the main table immediately, with only rollback data stored on the side. There is no commit-side data work: committing simply clears the rollback entry and releases the lock.

### Rollback Data Hashtable

Keyed by `(txn_id, record_key)`. Each entry holds an **undo** action plus the **original data** needed to revert. On rollback, the worker replays in reverse (LIFO); the table restores the original tuple state.

### Shadow Table Approach

The standard table implementation uses a **shadow table** — a secondary array the same size as the main table, serving as the backing store for the rollback hashtable. This is the primary approach for implementing the required table functions.

#### Structure

The shadow table mirrors the main table's slot count exactly, giving every record slot its own rollback column:

```
Main Table (N):      Rollback Shadow (N):   Lock Table (N):
┌──────────┐        ┌──────────┬──────┐   ┌──────────┬──────┐
│ data[0]  │        │ rdata[0] │ ...  │   │ lock[0]  │ ...  │
│ data[1]  │        │ rdata[1] │      │   │ lock[1]  │      │
│  ...     │        │ ...      │      │   │ ...      │      │
│data[N-1] │        │rdata[N-1]│      │   │lock[N-1] │      │
└──────────┘        └──────────┴──────┘   └──────────┴──────┘
```

#### How Operations Use the Shadow Table

**Insert on slot [i]:**
- Main table `[i]` gets the new tuple, marked invisible to other txns
- Lock table ← `{txn, record_key=i, Exclusive}` (auto-acquired; dropped on commit)
- Rollback shadow `rdata[i]` ← `{txn, DeleteTuple}`

**Update on slot [i]:**
- Rollback shadow `rdata[i]` ← `{txn, RestoreTuple, .saved_tuple = copy of main[i]}`
- Main table `[i]` is overwritten with the new data
- Lock table — no change (X lock already held)

**Delete on slot [i]:**
- Main table `[i]` has its deleted flag set; data stays in place
- Rollback shadow `rdata[i]` ← `{txn, ReInsert, .saved_tuple = copy of main[i]}`
- Lock table — no change (X lock already held)

#### Merge on Commit or Rollback

| Direction | Action |
| :--- | :--- |
| Commit | Unlock only (modify-in-place) |
| Rollback | Copy rollback data → main table, then unlock |

The worker drives the order: forward for commit, reverse (LIFO) for rollback.

#### Why Mirror the Main Table

- **O(1) lookup** — the shadow slot for a given record is at the same index; no hash computation needed
- **Fixed memory** — `N` shadow entries, no dynamic growth
- **Simple lifecycle** — scan-and-clear on commit/rollback is straightforward and predictable

#### Limitation

Since the rollback shadow has one slot per record, a transaction can mutate a given record **at most once** — updating the same record twice, or inserting then updating it, would need a second rollback slot that doesn't exist.

The default fix is to simply reject the second operation (self-trampling is abnormal and indicates a bug in the transaction).

If multiple mutations per record are needed, widen the rollback table by adding more shadow columns per slot.

## Summary

- **Static allocation** — all storage embedded in the concrete table object; no dynamic memory at runtime
- **Type-erased data** — raw byte buffers cross the abstract interface; workers are table-type-agnostic
- **Optimistic / modify-in-place** — CRUD operations mutate the main table directly; rollback shadow stores undo data
- **Shadow table** — O(1) rollback lookup by mirroring the main table's slot layout; one rollback slot per record
- **Strict 2-PL** — all access is lock-mediated via the lock table; only lock operations require a mutex
- **One mutation per record per txn** — default reject on second touch; widen the shadow table if multi-mutation is needed
