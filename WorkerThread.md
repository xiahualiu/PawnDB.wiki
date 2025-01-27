## Worker Thread

PawnDB’s worker threads handle transaction processing. 

Each worker is given a `WorkerContext` (built by the main thread), which contains information like the server socket file descriptor, communication channels, and a unique transaction ID. 

Once started, the worker encapsulates this `WorkerContext` along with a `WorkerRuntime`. 

The `WorkerRuntime` holds the lock table (where the thread tracks and manages acquired locks) and a commit table (a stack to manage committed operations).

This design ensures each transaction runs within its own worker, isolated from other transactions, while providing lock management and controlled commit/rollback behavior.