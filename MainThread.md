## Main Thread 

PawnDB main thread creates and listens on the server UDP socket.

### Start A New Transaction

When the main thread receives a start transaction message from a client, it first cleans up all dead transactions, then checks if the worker thread table is full.

If the worker thread table is full, the main thread will return busy error code back to the requester.

If the worker thread table has a free slot, the main thread will initialize the worker table entry with a new transaction ID, create the worker context, and then start the worker thread.

### Other Operations

For other operations, main thread will route the request packet to the correct transaction worker.

#### Abort A Transaction

If the operation is ABORT, main thread will also set the running flag of the worker thread to false.

If the worker exits, it will send its own transaction ID back to the main thread. The exited worker thread will be joined once a new transaction is requested.
