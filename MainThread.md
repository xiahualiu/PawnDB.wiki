# Main Thread

The main thread listens on the server UDP socket and manages transaction lifecycles. It owns stack-allocated resources and is responsible for creating and reclaiming worker threads. It does not directly modify database contents.

## Owned Resources

- **Database** — stack-allocated on the main thread; workers are given access but only the main thread owns the lifecycle.
- **Job channels** — created per worker for main→worker routing. See [Job Channel](JobChannel.md).
- **Return channels** — created per worker for worker→main terminated signal. See [Return Channel](RetChannel.md).
- **Worker lookup table** — linear hash table keyed by transaction ID, storing each worker's thread handle, channel handles, and state.

## Lifecycle

### Creation

On a new transaction, the main thread searches the lookup table for a free slot. If none is available, it returns `MAX_TRANSACTIONS_REACHED`. Otherwise, it allocates channels and spawns the worker. The worker sends the client reply directly; subsequent requests for the same transaction are routed via the job channel.

### Reclamation

Reclamation is lazy — the main thread periodically scans return channels for terminated signals and calls `wait()` on dead workers to free their slots.

## Design Decisions

- **Predictable memory** — stack-allocated database and buffer table; only OS thread stacks are dynamic.
- **Conservative thread creation** — threads are spawned only when a transaction starts, trading a small startup cost for predictable memory.
- **Not optimized for transaction bursts** — many millisecond-scale transactions can overload the system before periodic reclamation catches up. Best for moderate-duration or throttled workloads.
