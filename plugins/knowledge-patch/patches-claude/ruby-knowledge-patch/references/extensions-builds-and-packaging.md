# Extensions, Builds, and Packaging

## Declaring and loading gem dependencies

### Standard library packaging (3.4.0)

`abbrev`, `base64`, `bigdecimal`, `csv`, `drb`, `getoptlong`, `mutex_m`, `nkf`, `observer`, `resolv-replace`, `rinda`, and `syslog` move from default gems to bundled gems. Declare the gems your application uses in its Gemfile when running under Bundler.

### Standard library gem dependencies (4.0.0)

`ostruct`, `pstore`, `benchmark`, `logger`, `rdoc`, `win32ole`, `irb`, `reline`, `readline`, and `fiddle` move from default gems to bundled gems. Add the ones your application uses to its Gemfile under Bundler. `win32-registry` is now a default gem.

### CGI and SortedSet loading (4.0.0)

Ruby drops the default `cgi` gem and ships `cgi/escape` for the escaping and unescaping helpers. To use `SortedSet`, install the `sorted_set` gem and explicitly `require "sorted_set"`. The old `set/sorted_set.rb` path and autoload are removed.

### Windows SSPI library (3.4.0)

`win32/sspi.rb` moved out of the Ruby repository to the `net-http-sspi` project.

### Default `strscan` activation (2026-11-ruby-release-notes)

`require "strscan"` activates the gem again, allowing a newer installed version to be selected and avoiding a second load.

## Signing artifacts and recording checksums

### Gem attestations and lockfile checksums (3.4.0)

`gem push` accepts `--attestation` to store a build artifact signature with Sigstore. `bundle config set lockfile_checksums true` adds checksums to new lockfiles, and `bundle lock --add-checksums` adds them to an existing lockfile.

## Updating packaged gems for security fixes

### Ruby 3.2 bundled `zlib` update (ruby-ruby-news-current)

Ruby 3.2.11 includes an updated `zlib` gem that addresses CVE-2026-27820.

### Default `json` gem security update (2026-11-ruby-release-notes)

Ruby 4.0.10 updates the default `json` gem from 2.18.0 to 2.18.3, which fixes CVE-2026-33210.

## Migrating extension and compatibility APIs

### Removed compatibility APIs (3.4.0)

`Refinement#refined_class`, `DidYouMean::SPELL_CHECKERS[]=`, and `DidYouMean::SPELL_CHECKERS.merge!` are removed. Native extensions also lose `rb_gc_force_recycle`, `rb_newobj`, `rb_newobj_of`, and the corresponding macros `RB_NEWOBJ`, `RB_NEWOBJ_OF`, `NEWOBJ`, and `NEWOBJ_OF`.

### Native extension IO and GVL (4.0.0)

`rb_thread_fd_close` is deprecated and does nothing. Wrap a descriptor exposed to Ruby in an IO with `RUBY_IO_MODE_EXTERNAL` and close it with `rb_io_close(io)` to interrupt and wait for pending operations on that IO. `rb_thread_call_with_gvl` now accepts callers with or without the GVL already held.

### Native Set and path APIs (4.0.0)

Native extensions can use `rb_set_new`, `rb_set_new_capa`, `rb_set_foreach`, `rb_set_lookup`, `rb_set_add`, `rb_set_clear`, `rb_set_delete`, and `rb_set_size`. The deprecated `rb_path_check` is removed.

## Building and consuming release artifacts

### Windows compiler requirement (4.0.0)

Building with MSVC requires version 14.0 or later, shipped with Visual Studio 2015 or later.

### Release tarball compatibility (2026-11-ruby-release-notes)

Ruby 4.0.10 fixes a POSIX compatibility issue in the release tarballs, affecting installation and packaging tools that read them.
