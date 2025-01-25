## Operations

PawnDB provides a set of operations that can be select from.

For any table in PawnDB, you can choose to implement an operation or not.

## Start Transaction

Start a new transaction.

## Lock & Read Operations

Because PawnDB is based on 2-PL, read operations must come after lock operations.

### Blocking Read Operations

These operations blocks until the expected record is available, or fails after maximum allowed wait time.

#### Wait ANY Record with Shared Lock

Acquire a **shared** lock on **any** record.

You can choose to get key only, or get both key and tuple data.

#### Wait ANY Record with Exclusive Lock

Acquire an **exclusive** lock on **any** record.

You can choose to get key only, or get both key and tuple data.

#### Wait Record with Shared Lock with Specific Key

Acquire a **shared** lock on a record with a specific key.

#### Wait Record with Exclusive Lock with Specific Key

Acquire an **exclusive** lock on a record with a specific key.

#### Wait ALL Records with Shared Lock

Acquire **shared** locks for all records on a table.

You can choose to get key only, or get both key and tuple data.

#### Wait ALL Records with Exclusive Lock

Acquire **exclusive** locks for all records on a table.

You can choose to get key only, or get both key and tuple data.

### Non-Blocking Read Operations

These operations do not block. If the expected record is not available, the database returns an error code instead of waiting.

#### Get Record with Shared Lock with Specific Key

Acquire a **shared** lock on a record with a specific key.

You can choose to get key only, or get both key and tuple data.

#### Get Record with Exclusive Lock with Specific Key

Acquire an **exclusive** lock on a record with a specific key.

You can choose to get key only, or get both key and tuple data.

#### Get ALL Records with Shared Lock

Acquire **shared** locks for all records on a table, any record that cannot be locked will be ignored.

You can choose to get key only, or get both key and tuple data.

#### Get ALL Records with Exclusive Lock

Acquire **exclusive** locks for all records on a table, any record that cannot be locked will be ignored.

You can choose to get key only, or get both key and tuple data.

#### Read Tuple with Key

This operation does not lock, so it does not block.

This operation returns the tuple data with given key value. It returns error if the tuple with given key does not exist.

This operation can be used to achieve delayed data read. You can read the record key value and acquire the lock first, and then read the tuple data later when you actually need.

## Lock Operations

#### Yield a Shared Lock

This operation implicitly move the transaction from Growing phase to Shrinking phase. (If the transaction is already at the Shrinking phase then it will stay at Shrinking phase instead.)

Remove the shared lock from an acquired shared record.

PawnDB is strict 2-PL so it does not allow a transaction to yield an exclusive lock. Any exclusive locked item can only be released after the transaction aborts or commits. 

#### Promote a Shared Lock

This operation promotes a shared lock to exclusive. It can only be used in the Growing phase.

This operation should be used with care since it does not guarantee the promotion can be done.

If two transactions call this simultaneously, it will form a deadlock. Please make sure only 1 transaction uses this operation at any time on a given table.

## Record Creation Operation

These operations can be used to create a record, notice due to 2-PL nature of PawnDB, the created record is not immediately visible to the other transactions, but only after a transaction is committed.

The database needs to enforce proper check of the serialized data once it is received.

#### Create a Record with Given Key

Create a record with given key value. PawnDB does not allow duplicated key values, so this operation will fail if the given key already exists on the table.

#### Create a Record with Generated Key

Create a record with auto generated key, PawnDB is responsible for generating the key, this is usually done by reading and incrementing a counter variable.

## Update Operations

PawnDB only allows a transaction to update a record that has been acquired with **exclusive** lock.

#### Update a Record with Given Key

Update a record with given key.

## Deletion Operations

PawnDB only allows a transaction to delete a record that has been acquired with **exclusive** lock.

#### Delete a Record with Given Key

Delete a record with given key.

## Additional Operations

Some additional operations are defined in PawnDB to increase the communicate efficiency.

#### Wait ANY Record and Delete

This equals to get any record with exclusive lock and delete the record immediately.

This is a `pop()` function-like operation, but the returned record is random if there are multiple available records.

#### Wait Oldest Record and Delete

Wait the oldest record on the table with exclusive lock and delete the record immediately.

This is a `pop()` function-like operation. It can be used to achieve queue data structure.

#### Wait Newest Record and Delete

Wait the oldest record on the table with exclusive lock and delete the record immediately.

This is a `pop()` function-like operation. It can be used to achieve stack data structure.


## Customize Lock & Read Operations

PawnDB requires any transaction always lock before read, either with **shared** lock or **exclusive** lock.

But there is a dilemma situation where the client wants to first read all records on a table then decide which record it will lock next.

For example, the client wants to read all record keys on the table, and then lock the record that is based on the calculation result of the record keys.

This creates a conflict where the transaction has to read befor it can lock.

To solve this, PawnDB allows you to customize the lock & read operation, so that it will be done on the PawnDB side.

For example, you can have a customized lock & read operation defined to read the median value of all keys on a table.

This type of operation is usually very rare, as the default operation set should satisfy most of the application needs.
