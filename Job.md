# Job

A **job** is a unit of work sent from the main thread to a worker thread via the [Job Channel](JobChannel.md). It owns a `job_buf` (a [BufferRef](BufferTable.md#inheriting-bufferref) subclass with protocol parsing) and a `client_conn` descriptor for the originating client. See `include/pawndb/types/job.h`.

Copy operations correctly handle buffer reference counting, so jobs can be safely passed through the channel queue.

## Lifecycle

1. **Creation** — the main thread constructs the job from an incoming client request, moving a `buf_ref` into the internal `job_buf`.
2. **Scheduling** — the job is sent through the target worker's job channel via `send()`.
3. **Execution** — the worker receives the job via `recv()` or `get()`, parses the request through `job_buf`, and processes it against the database.
4. **Completion** — the job is discarded once finished, regardless of success or failure.
