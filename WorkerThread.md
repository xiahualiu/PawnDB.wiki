# PawnDB Worker Thread (Concept)

> This page is concept planning only. It does not map 1:1 to current code yet.

## Purpose

Worker threads process transaction jobs and keep transaction state isolated per worker.

## Lifecycle (planned)

1. Main thread creates a worker for a transaction.
2. Main thread routes client jobs to that worker.
3. Worker executes commands and returns status/results.
4. Main thread reclaims worker resources on timeout/close.

## Worker Model (planned)

Each worker is modeled as a finite state machine (double dispatch).

### 1) Worker Context (immutable)

Set once at creation by the main thread:

- Server socket descriptor/handle reference
- Job channel handle (main → worker)
- Return channel handle (worker → main)
- Transaction ID

### 2) Worker Runtime (mutable, worker-owned)

Maintained only by the worker during execution:

- Transaction phase (growing/shrinking/commit/abort)
- Lock tracking for acquired locks (see [Lock Table](LockTable.md); fixed size)
- Rollback stack (Fixed size, LIFO undo actions) – see [Rollback Stack](RollBackStack.md) for details
- Commit-time queue (Fixed size, FIFO execute actions) – see [Commit Queue](CommitQueue.md) for details
