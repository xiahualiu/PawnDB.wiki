# Return Channel

The return channel is a thread-safe, fixed-size FIFO queue that provides **uni-directional communication from a worker thread back to the main thread**. It is the reverse counterpart to the [Job Channel](JobChannel.md). Created by the main thread and handed to the worker on creation. See [Main Thread](MainThread.md) and [Worker Thread](WorkerThread.md).

## Direction

```
Main Thread  ──job_channel──▶  Worker
Main Thread  ◀─ret_channel──  Worker
```

The job channel pushes work down; the return channel reports results back up.

## What Goes Through the Return Channel

The return channel is narrow by design. It carries only:

- **Terminated signal** — the worker notifies the main thread that the transaction has finished (committed or aborted) and the worker is exiting.

It does **not** carry client response data (the worker sends replies directly) or telemetry. Its sole purpose is for the main thread to know when a worker slot can be reclaimed.

## Structure

A fixed-size circular buffer of `ret` entries, bounded by `MAX_ITEM_PER_CHANNEL`. Protected by a `std::mutex` and a `std::condition_variable`. See `include/pawndb/types/ret_channel.h`.

## Lifecycle

1. The main thread creates the return channel and passes a reference to the worker.
2. The worker sends status updates via `send()` as it processes jobs.
3. When the transaction terminates, the worker sends a final terminated signal.
4. The main thread drains the return channel via `recv()` (blocking) or `get()` (non-blocking) during periodic collection.
5. Once the terminated signal is received, the main thread reclaims the worker's slot.
