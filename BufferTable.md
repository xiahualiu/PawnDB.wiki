## PawnDB Buffer Table Overview

PawnDB provides a small, global fixed-size buffer table for allocations that cannot use stack memory. The table avoids per-allocation heap usage and exposes a RAII-style `BufferRef` handle to manage lifetimes without relying on C++ smart pointers.

### Circular buffer array

The table is a fixed-size circular array of entries. Each entry holds a `buffer_` and a `ref_count_`. The table maintains `next_` (next probe index) and `size_` (current used entries).

### Allocation and BufferRef

Allocation is performed by `trait_request()` (exposed as `request()` by `BufferManagerTrait`). It scans for a free slot, sets `ref_count_ = 1`, advances `next_`, increments `size_`, and returns a `BufferRef` or `BufferError::Full`. `BufferRef` is a lightweight handle (pointer to table + index); copies and assignments call `retain_ref_()` to increment the reference count and destruction/releases call `release_ref_()` to decrement it. `trait_buffer()` returns the underlying `buffer_t&`.

### Thread safety

The implementation uses a `std::mutex` inside `BufferTable`; public trait methods use `std::lock_guard<std::mutex>` to protect `buffers_`, `size_`, and `next_`.
