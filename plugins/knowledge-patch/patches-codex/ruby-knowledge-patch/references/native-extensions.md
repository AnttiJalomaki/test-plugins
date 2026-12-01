# Native Extensions and Platform Builds

## API removals and descriptor handling

### Removed compatibility APIs

Since 3.4.0.

`Refinement#refined_class`, `DidYouMean::SPELL_CHECKERS[]=`, and `DidYouMean::SPELL_CHECKERS.merge!` are removed. Native extensions also lose `rb_gc_force_recycle`, `rb_newobj`, `rb_newobj_of`, and the corresponding macros `RB_NEWOBJ`, `RB_NEWOBJ_OF`, `NEWOBJ`, and `NEWOBJ_OF`.

### Native extension IO and GVL

Since 4.0.0.

`rb_thread_fd_close` is deprecated and does nothing. Wrap a descriptor exposed to Ruby in an IO with `RUBY_IO_MODE_EXTERNAL` and close it with `rb_io_close(io)` to interrupt and wait for pending operations on that IO. `rb_thread_call_with_gvl` now accepts callers with or without the GVL already held.

### Native Set and path APIs

Since 4.0.0.

Native extensions can use `rb_set_new`, `rb_set_new_capa`, `rb_set_foreach`, `rb_set_lookup`, `rb_set_add`, `rb_set_clear`, `rb_set_delete`, and `rb_set_size`. The deprecated `rb_path_check` is removed.

## Windows builds

### Windows compiler requirement

Since 4.0.0.

Building with MSVC requires version 14.0 or later, shipped with Visual Studio 2015 or later.
