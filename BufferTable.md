# Buffer Table

The buffer table is a global, fixed-size table for allocations that cannot use stack memory. It avoids per-allocation heap usage and exposes a RAII-style `BufferRef` handle to manage lifetimes without C++ smart pointers.

## Circular Buffer Array

The table is a fixed-size circular array of entries. Each entry holds a `buffer_` and a `ref_count_`. The table maintains `next_` (next probe index) and `size_` (current used entries).

## Allocation and BufferRef

Allocation is performed by `trait_request()` (exposed as `request()` by `BufferManagerTrait`). It scans for a free slot, sets `ref_count_ = 1`, advances `next_`, increments `size_`, and returns a `BufferRef` or `BufferError::Full`.

`BufferRef` is a lightweight handle (pointer to table + index). Copies and assignments call `retain_ref_()` to increment the reference count; destruction and releases call `release_ref_()` to decrement it. `trait_buffer()` returns the underlying `buffer_t&`.

## Inheriting BufferRef

`BufferRef` serves as a base class that can be inherited to add parsing functionality or extra features when needed. Common examples:

- **`job_buf`** — extends `BufferRef` with job-specific parsing and field access.
- **`ret_buf`** — extends `BufferRef` with response serialization helpers.

This keeps the base handle lightweight while letting each buffer type carry its own domain logic.

## Thread Safety

The implementation uses a `std::mutex` inside `BufferTable`; public trait methods use `std::lock_guard<std::mutex>` to protect `buffers_`, `size_`, and `next_`.
