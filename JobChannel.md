# Job Channel

The job channel is a thread-safe, fixed-size FIFO queue that provides **uni-directional communication from the main thread to a worker thread**. It is created by the main thread and handed to the worker on creation. See [Main Thread](MainThread.md) and [Worker Thread](WorkerThread.md).

## Structure

A fixed-size circular buffer of `job` entries, bounded by `MAX_ITEM_PER_CHANNEL`. Protected by a `std::mutex` and a `std::condition_variable` for blocking receive. See `include/pawndb/types/job_channel.h`.

## Normal Lifecycle

1. The main thread receives a client request and validates it.
2. The main thread looks up the target worker by transaction ID and sends the job into that worker's job channel via `send()`.
3. The worker receives the job via `recv()` (blocking) or `get()` (non-blocking) and processes it.

## Kill Signal via Drain

The main thread can drain the job channel to terminate a worker under abnormal conditions (e.g., the client has timed out):

1. The main thread calls `clear()` to flush all pending jobs from the channel.
2. The main thread sends a **kill job** through the channel.
3. The worker receives the kill job and terminates the transaction, releasing all held resources.

This allows the main thread to forcibly reclaim a worker without waiting for the client to issue an abort.
