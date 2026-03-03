# Lock Table

The **Lock Table** is a fixed‑size structure used by a worker thread to
keep track of locks that have been acquired by a transaction. It is
allocated as part of the worker runtime and lives for the duration of the
transaction.

Locks are represented by a small value containing the following fields:

* **table id** – identifies which table the lock is protecting.
* **row id** – identifies the specific row within the table.
* **lock type** – either **shared** or **exclusive**.  Shared locks allow
  multiple readers, exclusive locks grant write access and block others.

## Hashing

The lock table behaves like a simple hash set.  Each lock is hashed
using the tuple `(table id, row id)` to produce an index into the fixed
array.  Collisions are resolved by linear probing (or another simple
open‑addressing scheme) so that lookups and insertions are constant time
in the typical case.

## Fixed size

To avoid dynamic allocations during transaction processing, the table has
a compile‑time fixed capacity.  The worker context reserves enough
entries to handle the worst–case number of locks a transaction might
acquire.  When the table is full, additional lock requests fail and the
transaction must abort.

## Release semantics

Locks are held until the transaction completes.  At commit or abort the
worker iterates the entire lock table, releasing each non‑empty entry by
calling the appropriate lock manager API.  After the iteration, the
entries are zeroed out so the table can be reused for the next
transaction.

> See [Worker Thread](WorkerThread.md) for how the lock table is part of
the worker runtime.
