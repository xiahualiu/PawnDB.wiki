## Main Thread 

PawnDB main thread creates and listens on the server UDP socket.

When the main thread received a start transaction message from a client, it first cleans up all dead transactions, then check if the worker thread table is full.

If the worker thread table is full, the main thread will return busy error code back to the requester.

If the worker thread table has a free slot, the main thread will initialize the worker table entry with a new transaction ID, create the worker context, and then start the worker thread.
