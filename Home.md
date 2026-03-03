# PawnDB Wiki

Welcome to the comprehensive documentation for PawnDB!

## What is PawnDB?

PawnDB is a portable, lightweight, high-performance RAM-based database designed
for embedded systems and resource-constrained environments. It emphasizes
predictable performance, low resource usage, and compile-time validation.

## Design Philosophy

PawnDB favors **predictable performance over maximum throughput**. It is built
around a small, modular core that can be tailored to the needs of a particular
application.

#### Tailored Operation Sets
Only include the operations your application actually needs, avoiding
unnecessary complexity.

#### Compile-Time Validation
Errors are caught early during compilation, ensuring reliability and
enabling zero dead code in the final binary.

#### Static In-Memory Storage
Use pre-allocated buffers to eliminate runtime allocation overhead and prevent
memory fragmentation.

#### Modular Mixin Architecture
A mixin-based design allows components to be added or removed, producing
customizable builds optimized for specific requirements.

### Concurrency Control: Strict 2-Phase Locking

PawnDB uses **Strict 2-Phase Locking (2-PL)** instead of MVCC to achieve
deterministic behavior.

##### Predictability
Strict 2-PL guarantees cascadeless schedules, provides stable and bounded
response times, and ensures deterministic operation—critical for real-time and
safety‑critical systems.

##### Simplicity & Efficiency
The protocol is easier to implement, verify, and test. It also avoids the
memory and CPU overhead of version maintenance.

##### Real-Time Guarantees
With consistent response times and bounded worst-case execution, the scheme is
well-suited for certified and safety-critical applications.

## Key Features

### **Strict 2-Phase Locking Transactions**

Strong consistency with predictable concurrency control.

### **Static In-Memory Data Storage**

Pre-allocated structures eliminate fragmentation and dynamic allocation.

### **Internal Buffer Management**

Efficient memory usage without external dependencies.

### **Portable Modern C++17 Code**

Compiles on any device supporting C++17 and UDP sockets.

### **Modular Mixin Design Pattern**

Flexible architecture allows easy addition or removal of components.

## Target Applications

PawnDB excels in environments where traditional databases are too resource
intensive or unpredictable.

#### Embedded Real-Time Control Systems
Automation, robotics, IoT, and similar domains.

#### Safety-Critical Applications
Automotive, aerospace, medical devices and other certified systems.

#### Resource-Constrained Devices
Microcontrollers, edge nodes, and platforms with very limited RAM.

#### Predictable-Response Systems
Monitoring platforms, control loops, and time-sensitive processing tasks.

## PawnDB vs SQLite

The fundamental difference between PawnDB and SQLite lies in their storage
approach and design philosophy. While SQLite is a general-purpose,
file-based database, PawnDB is an **in-memory** database optimized for embedded
and real-time applications.

### In-Memory Architecture

#### Memory Efficiency

Minimal footprint (only a few KB of RAM).
Static memory allocation avoids `malloc`/`new` and ensures zero
fragmentation.

#### Performance Characteristics

Predictable, disk-free performance with consistent response times and
deterministic behaviour suitable for real-time systems.

#### Hardware Benefits

Reduced flash wear, lower power consumption, and simplified hardware
requirements.

### Customizable Operations

PawnDB provides a targeted API instead of full SQL:

#### Tailored Operation Sets
Customized APIs that fit only the operations required by the application.

#### Compile-Time Validation
Errors are checked during build, ensuring correctness before deployment.

#### No Dead Code
A modular architecture prevents unused functionality from being included.

#### Low Overhead
Unneeded components are simply omitted, keeping the runtime lean.

The choice of strict 2-PL over MVCC reflects PawnDB's focus on predictable
performance rather than maximum throughput, making it suitable for embedded,
real-time, and safety-critical environments.
