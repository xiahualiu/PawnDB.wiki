## Application Developer Notes

Here are notes that application developers should review before using PawnDB for their system.

### Operation Coalition

PawnDB does not support combining operations (e.g., deleting a record created in the same transaction). Such actions are treated as separate operations and not automatically merged in the rollback table.

Avoid “undoing” an operation in the same transaction, like deleting a newly created record or updating a newly updated record. Write operations (Update, Delete, Insert) should be final and not reversed.

While PawnDB does not forbid undoing an operation, these counter-effect actions are inefficient and should be avoided if possible.

### Rollback Cost

PawnDB is designed to be optimistic: committing a transaction is inexpensive, but aborting can be costly due to rollback steps. Use abort carefully and only when necessary.

### Table Size

For optimal performance, ensure that record tables are sufficiently large to prevent transactions from waiting during record insertion.

Waiting for a full table can significantly reduce system throughput.
