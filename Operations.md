## Operations

PawnDB offers several operations. 

Any table can choose to implement these or not.

## Start Transaction

Start a new transaction.

## Lock & Read Operations

Because PawnDB uses 2-PL, read operations must follow lock operations. 

After any lock & read operation is done:

* Rollback entries are generated as unlocking operations for the requested tuple(s).
* Commit entries are generated also as unlocking operations for the requested tuple(s).

### Blocking Read Operations

These block until the record is available or fail after a timeout.

#### Wait ANY Record with Shared Lock

Acquire a **shared** lock on any record, optionally returning key only or key + data.

#### Wait ANY Record with Exclusive Lock

Acquire an **exclusive** lock on any record, optionally returning key only or key + data.

#### Wait Record with Shared Lock with Specific Key

Acquire a **shared** lock on a specific key.

#### Wait Record with Exclusive Lock with Specific Key

Acquire a **exclusive** lock on a specific key.

#### Wait ALL Records with Shared Lock

Acquire **shared** locks on all records, optionally returning key only or key + data.

#### Wait ALL Records with Exclusive Lock

Acquire **exclusive** locks on all records, optionally returning key only or key + data.

### Non-Blocking Read Operations

These do not block. If the record is unavailable, the database returns an error instead of waiting.

#### Get Record with Shared Lock with Specific Key

Acquire a **shared** lock on a record with a specific key, returning either key or key + data.

#### Get Record with Exclusive Lock with Specific Key

Acquire an **exclusive** lock on a record with a specific key, returning either key or key + data.

#### Get ALL Records with Shared Lock

Acquire **shared** locks on all records in a table; any record locked elsewhere is ignored. You can return key only or key + data.

#### Get ALL Records with Exclusive Lock

Acquire **exclusive** locks on all records in a table; any record locked elsewhere is ignored. You can return key only or key + data.

#### Read Tuple with Key

This operation bypasses locking and fails if the record does not exist. It’s useful when you only need data after a lock has been acquired elsewhere.

## Lock Operations

#### Yield a Shared Lock

This operation transitions a transaction from the **Growing** to the **Shrinking** phase, removing a shared lock from an acquired record.
 
PawnDB’s strict 2-PL forbids yielding exclusive locks; such locks are only released upon commit or abort.

After a shared lock is yielded successfully:

* The corresponding unlocking operation from the rollback table is removed.
* The corresponding unlocking operation from the commit table is removed.

#### Promote a Shared Lock

This operation promotes a shared lock to exclusive. It can only be used in the Growing phase.

This operation should be used with care since it does not guarantee the promotion can be done.

If two transactions call this simultaneously, it will form a deadlock. Please make sure only 1 transaction uses this operation at any time on a given table.

After a shared lock is yield successfully:

* The corresponding shared unlocking operation from the rollback table is changed to exclusive unlocking.
* The corresponding shared unlocking operation from the commit table is changed to exclusive unlocking.

## Insert Operation

These operations create records that are not visible to other transactions until the creating transaction commits.

After an insert is done successfully, the new tuple is held by an exclusive lock automatically:

* A deletion rollback is generated in the rollback table.
* A unlock commit is created.

#### Insert a Record with Given Key

Create a record with a given key. 

PawnDB rejects duplicate keys, so this fails if the key already exists.

#### Insert a Record with No Key

Create a record without specifying the key.

PawnDB is responsible to generate the key for the inserted record.

## Update Operations

You can only update a record if it’s acquired with an **exclusive** lock.

After the update is done to the tuple on the table.

* A rollback entry is generated with the original data.
* No commit entry is created.

#### Update a Record with Given Key

Update the record with the given key.

## Deletion Operations

You can only delete a record if it’s acquired with an **exclusive** lock.

Delete operation generates rollback data.

#### Delete a Record with Given Key

Removes the record with the given key from the table. This operation is lazy in most case, which means the data will simply be labeled as dead, making both commit or rollback easier.

After the deletion is done sucessfully,

* A rollback record with the original data is created.
* No commit record is created.

## Additional Operations

PawnDB includes additional operations to improve communication efficiency.

#### Wait ANY Record and Delete

Acquire an **exclusive** lock on any record and delete it immediately. This `pop()`-like operation returns a random record if multiple are available.

#### Wait Oldest Record and Delete

Acquire an **exclusive** lock on the oldest record in the table and delete it immediately.

This `pop()`-like operation can be used to implement a queue data structure.

Supported tuple type must have the `TickStamped` trait.

#### Wait Newest Record and Delete

Acquire an **exclusive** lock on the newest record in the table and delete it immediately.

This `pop()`-like operation can be used to implement a stack data structure.

Supported tuple type must have the `TickStamped` trait.

## Customize Lock & Read Operations

PawnDB requires every transaction to acquire a lock before reading, either with a **shared** or **exclusive** lock. 

However, a dilemma arises when a client needs to read before lock. For example, a client might want to read all record keys and then lock a record based on a calculation of those keys. This creates a conflict where the transaction must read before it can lock.

To address this, PawnDB allows customization of lock & read operations, enabling these processes to be handled on the PawnDB side. For instance, a customized operation can be defined to read the median value of all keys in a table.

These custom operations are rare, as the default operation set typically satisfies most application needs.

