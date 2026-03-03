# PawnDB Wiki

Welcome to the comprehensive documentation for PawnDB!

## What is PawnDB?

PawnDB is a portable, lightweight, high-performance RAM-based database designed
for embedded systems and resource-constrained environments. It emphasizes
predictable performance, low resource usage, and compile-time validation.

## Design Philosophy

PawnDB favors **predictable performance over maximum throughput**. It is built
around a small, modular core that can be tailored to the needs of a particular
application. Key design choices include:

* Tailored operation sets, only including what your app needs.
* Compile-time validation and zero dead code.
* Static in-memory data storage with pre-allocated buffers.
* Modular mixin design for customizable builds.

### Concurrency Control: Strict 2-Phase Locking

PawnDB uses **Strict 2-Phase Locking (2-PL)** instead of MVCC to achieve
deterministic behavior:

* **Predictability**
  * Guaranteed cascadeless schedules.
  * Stable and bounded response times.
  * Deterministic operation essential for real-time and safety-critical systems.
* **Simplicity & Efficiency**
  * Easier to implement, verify, and test.
  * No version maintenance overhead, reducing memory and CPU usage.
* **Real-Time Guarantees**
  * Consistent response times.
  * Bounded worst-case execution.
  * Better suited for certified or safety-critical applications.

## Key Features

* **Strict 2-Phase Locking Transactions**
  Strong consistency with predictable concurrency control.

* **Static In-Memory Data Storage**
  Pre-allocated structures eliminate fragmentation and dynamic allocation.

* **Internal Buffer Management**
  Efficient memory usage without external dependencies.

* **Portable Modern C++17 Code**
  Compiles on any device supporting C++17 and UDP sockets.

* **Modular Mixin Design Pattern**
  Flexible architecture allows easy addition or removal of components.

## Target Applications

PawnDB excels in environments where traditional databases are too resource
intensive or unpredictable. Primary use cases include:

* Embedded real-time control systems (automation, robotics, IoT).
* Safety-critical applications (automotive, aerospace, medical devices).
* Resource-constrained devices (microcontrollers, edge nodes).
* Systems requiring predictable response times (monitoring, control loops).

## PawnDB vs SQLite

The fundamental difference between PawnDB and SQLite lies in their storage
approach and design philosophy. While SQLite is a general-purpose,
file-based database, PawnDB is an **in-memory** database optimized for embedded
and real-time applications.

### In-Memory Architecture

* **Memory Efficiency**
  * Minimal footprint (only a few KB of RAM).
  * Static memory allocation avoids `malloc`/`new`.
  * Zero memory fragmentation.

* **Performance Characteristics**
  * Predictable, disk-free performance.
  * Consistent response times.
  * Deterministic behaviour ideal for real-time systems.

* **Hardware Benefits**
  * Reduced flash wear.
  * Lower power consumption.
  * Simplified hardware requirements.

### Customizable Operations

PawnDB provides a targeted API instead of full SQL:

* Operation sets tailored to your application’s needs.
* Compile-time operation validation.
* No dead code due to modular design.
* Minimal overhead by omitting unnecessary components.

The choice of strict 2-PL over MVCC reflects PawnDB's focus on predictable
performance rather than maximum throughput, making it suitable for embedded,
real-time, and safety-critical environments.
