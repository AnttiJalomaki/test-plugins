# Memory and containers

## Allocators and page size

### Debug allocator initialization

Batch: `0.14.0-update-2`.

Initialize the renamed allocator with `var gpa: std.heap.DebugAllocator(.{}) = .init;`, then use `gpa.allocator()` and call `gpa.deinit()` when finished. The multithreaded release allocator, `std.heap.smp_allocator`, is a process-wide singleton.

### Allocator vtable alignment and relocation

Batch: `0.14.0-update-2`.

Custom allocator vtables now take `std.mem.Alignment` in place of `u8` and must provide `remap`. A successful `remap` returns the resized allocation's possibly relocated pointer, while `null` leaves allocation, copying, and freeing to the caller. Keep `resize` for in-place changes.

### Runtime page size and comptime alignment

Batch: `0.14.0-update-2`.

Replace `std.mem.page_size` with `std.heap.pageSize()` when calculations need the actual page size. Use `std.heap.page_size_min` for comptime pointer alignment, such as that of an `mmap` result, and `std.heap.page_size_max` when a comptime upper bound is needed.

## Lists and queues

### Intrusive linked lists

Batch: `0.15.1`.

Replace `std.DoublyLinkedList(T).Node` with an embedded `std.DoublyLinkedList.Node` and recover the containing type with `const item: *Item = @fieldParentPtr("node", node);`.

### Fixed-capacity lists

Batch: `0.15.1`.

Replace `std.BoundedArray` with `std.ArrayList(T).initBuffer` and the `Bounded` methods. They report capacity exhaustion without allocating, and the backing storage must outlive the list's use.

```zig
var storage: [8]i32 = undefined;
var list = std.ArrayList(i32).initBuffer(&storage);
try list.appendSliceBounded(&.{ 1, 2 });
```

### `PriorityQueue` length and capacity

Batch: `0.13.0-update-2`.

Use `queue.items.len` for the number of live entries and `queue.cap` for capacity. Iterating `queue.items` now visits only initialized entries.

## Maps and optional removal

### Array hash map allocator migration

Batch: `0.14.0-update-2`.

Use `std.ArrayHashMapUnmanaged` in place of the deprecated managed `std.ArrayHashMap` and pass the allocator to methods that need it. Replace `popOrNull` with `pop` on containers that used the old name for optional removal.

### Runtime data and prefix lookup in `StaticStringMap`

Batch: `0.13.0-update-2`.

Initialize a map from runtime entries with `init` and release it with `deinit(allocator)`. Use `getLongestPrefix` for the value of the longest matching key or `getLongestPrefixIndex` for its index in the `keys()` and `values()` slices.
