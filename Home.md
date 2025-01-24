Welcome to the PawnDB wiki!

## What is PawnDB?

PawnDB is a portable & lightweight RAM-based database.

### Key Features

* **Strict 2-Phase Locking Transactions**  
  - Ensures strong consistency and predictable concurrency.
* **Static In-Memory Data Storage**  
  - Pre-allocated structures minimize overhead and improve performance.
* **Internal Buffer Management**  
  - Manages memory usage efficiently while reducing fragmentation.
* **Portable Modern C++17 Code**  
  - Compiles on any device that supports C++17 and UDP socket.
* **Modular Mixin Design Pattern**  
  - Allows easy component addition or removal for customizable builds.

### Target Applications

PawnDB targets embedded systems, including Automotive, Aerospace and Medical applications. It can also be used for general applications as well.

Target applications:

* Embedded real-time control systems.
* Safety-critical applications.
* Resource-constrained devices.
* Applications requiring predictable response time.

### PawnDB versus SQLite?

The biggest difference between PawnDB and SQLite is that PawnDB is a pure **in-memory** database, while SQLite relies on file-based storage on disk. This design choice eliminates disk I/O overhead and provides more consistent performance.

#### In Memory

PawnDB is designed for devices with limited disk I/O capabilities, offering several key advantages:

* **Minimal Footprint**: Occupies only several KB of system RAM, ideal for resource-constrained environments.
* **Static Memory**: Uses pre-allocated buffer pools, avoiding runtime `malloc` or `new`.
* **Predictable Performance**: No unpredictable disk I/O delays.
* **Long-Term Reliability**: Reduced wear on flash storage due to decreased write cycles.

#### Customizable Operations

Unlike traditional databases with full SQL support, PawnDB provides:

* Tailored operation sets specific to your application’s needs.
* Compile-time operation validation, catching errors early in development.
* Zero dead code, thanks to modular design.
* Minimal overhead by omitting unnecessary components.

### Strict 2-PL Schedule

PawnDB implements Strict 2-Phase Locking over MVCC for:

* **Predictability**: Guaranteed cascadeless schedules. Response time in MVCC schedule is unstable due to cascading rollbacks.
* **Simplicity**: Easier implementation and verification.
* **Memory Efficiency**: No version maintenance overhead.
* **Real-time Guarantees**: Consistent response times.
* **Safety**: Better suited for critical systems.

The choice of 2-PL over MVCC reflects PawnDB's focus on predictable performance rather than maximum throughput.
