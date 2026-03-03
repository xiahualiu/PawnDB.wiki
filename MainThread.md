## Main Thread

The main thread listens on the server UDP socket and manages transaction lifecycles. It owns key, stack-allocated resources and is responsible for creating and reclaiming worker threads.

### Data structures

- **Database**: created on the main thread stack. When a worker is spawned it is given access; the main thread does not directly modify database contents.
- **Job / Return channels**: created by the main thread and handed to the worker on creation. Workers receive job requests via the job channel and report completion via the return channel.
- **Worker lookup table**: a linear hash table keyed by transaction id. Each entry stores the worker record (thread handle, channel handles, state, etc.) used for create/read/edit/delete operations.

### Thread lifecycle (design decisions)

- Predictable memory footprint: data is preferred on the stack and a builtin buffer table handles dynamic allocations. The remaining dynamic element is thread stacks allocated by the OS.
- Conservative thread creation: threads are created only when needed to keep overall memory small. This trades small per-transaction startup cost for predictable memory usage.
- Threads are reclaimed by the main thread (via `wait()` and periodic collection) once transactions finish or workers exit.

#### Creation

- On a new transaction the main thread searches the lookup table for an available (garbage-collected) slot. If none are available, the main thread returns `MAX_TRANSACTIONS_REACHED` to the client.
- If a slot is available, the main thread allocates channels/resources and spawns the worker. The worker—not the main thread—sends the client reply. Subsequent client requests for the same transaction are routed to the worker via the job channel.

#### Deletion and collection

- Deletion is lazy: abort or finish requests are forwarded to the worker which handles cleanup and reports the exit status on its return channel.
- The main thread periodically (every few seconds) scans and reclaims dead workers by reading return channels and calling `wait()` as needed.

### Edge case: transaction bursts

- Because worker status and slot reclamation are performed periodically, many short-lived transactions (millisecond scale) can overload the system. PawnDB is not optimized for extremely bursty short-lived workloads and performs best when transactions have moderate duration or when load is throttled.

### Summary of decisions

- Use stack-allocated database and buffer table for predictable memory.
- Use a linear hash table keyed by transaction id for worker lookup.
- Create threads only when needed; reclaim them lazily via return channels and `wait()`.
- Main thread routes requests; workers reply to clients.
