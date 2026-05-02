# PawnDB Wiki

PawnDB is a portable, lightweight, in-memory database for embedded systems and resource-constrained environments. It prioritizes predictable performance over maximum throughput.

## Design Philosophy

Only the operations your application needs are compiled in — no dead code. Errors are caught at build time via compile-time validation. All storage is pre-allocated and static, eliminating `malloc`/`new`, fragmentation, and runtime allocation overhead.

### Concurrency Control: Strict 2-Phase Locking

PawnDB uses **Strict 2-PL** instead of MVCC. It guarantees cascadeless schedules, bounded response times, and deterministic behavior — critical for real-time and safety-critical systems. The protocol is simpler to implement, verify, and test, and avoids the memory and CPU overhead of version maintenance.

## Key Features

Strict 2-PL transactions provide strong consistency with predictable concurrency. All data lives in static in-memory storage with no dynamic allocation or fragmentation. The codebase is portable C++20, compilable on any platform with C++20 and UDP sockets. Workers are table-type-agnostic, operating through a type-erased abstract interface while concrete table implementations handle serialization internally.

## Target Applications

PawnDB is suited for embedded real-time control systems (automation, robotics, IoT), safety-critical applications (automotive, aerospace, medical devices), resource-constrained devices (microcontrollers, edge nodes with limited RAM), and predictable-response systems (monitoring, control loops, time-sensitive processing).

## PawnDB vs SQLite

SQLite is a general-purpose, file-based database. PawnDB is an in-memory database with a footprint measured in KB, using static allocation to avoid fragmentation and flash wear. Performance is predictable and disk-free with deterministic response times. Instead of full SQL, PawnDB exposes a targeted API — only the operations you need are compiled in, leaving no dead code.
