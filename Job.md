# Job

A **Job** is a unit of work handled by PawnDB worker threads. It bundles request parameters, execution state, and results.

## Lifecycle

1. **Creation** – constructed by the main thread from an incoming request.
2. **Scheduling** – enqueued or sent over a job channel for workers.
3. **Execution** – a worker uses double‑dispatch to process the request; it may add commit entries and rollback items.
4. **Completion** – the job is removed once finished, regardless of success.

## Data structure

Typical fields:

- **worker ID / transaction ID**: parsed from the request and set by the main thread.
- **BufferRef**: points to the buffer holding the raw request message for the worker to parse.

Add code references or further details as needed.