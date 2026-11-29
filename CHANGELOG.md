# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Changed

- `PageError` is declared with `define-err` instead of `thiserror`: no proc
  macro and no build dependency. Its variants, fields, `Display` and `Debug`
  text, `source()`, and `From<std::io::Error>` are unchanged, and
  `cargo semver-checks` against 1.1.0 finds nothing to bump. `PageError` also
  implements `define_err::ErrorInfo`, with the defaults: no code, severity
  `ERROR`, category `Unknown`.

## [1.1.0] - 2026-11-12

Fixes from an independent review of 1.0.0: a lost write in the buffer pool, a
deadlock between a checkpoint and latch coupling, the write-ahead rule on
eviction, and two ways the allocator could make a file unopenable. No breaking
API change, no MSRV change, and the on-disk format stays 1.x: files move freely
between 1.0 and 1.1 (see [`docs/ON_DISK_FORMAT.md`](docs/ON_DISK_FORMAT.md)).

### Fixed

- **A write that overlapped a flush could be lost.** `PageGuard::write` set the
  dirty bit before taking the page lock, so a write that waited behind a flush
  ended up on a frame the flush had just marked clean, and eviction dropped it.
  The dirty bit (and a frame's resident id) now change only under the page lock.
  Covered by a deterministic interleaving test and a new loom model.
- **`checkpoint`, `flush_all`, `flush`, and `new_page` could deadlock against
  latch coupling.** They waited on a page lock while holding the pool mutex, so
  a thread holding a page's write borrow and fetching another page hung against
  a checkpoint. Flushes now pick their pages under the mutex and release it
  before locking any page; `new_page` resets a resident page after releasing it.
  Covered by regression tests and a loom model that reports a deadlock.
- **`PageAllocator::free` accepted a double free**, handed the same id to two
  owners, and after the next sync the file could not be opened again. A second
  free of an id now returns `InvalidPageId` and leaves the free-list unchanged.
- **One torn superblock page made the allocator unopenable**, and `sync` wrote
  the free-list links and the superblock with no ordering between them. Page 0
  now also holds two checksummed superblock records with a generation number,
  in bytes 1.0 leaves zero; `sync` syncs the links, then writes copy B, syncs,
  writes copy A and the 1.0 fields, and syncs. Opening picks the newest copy
  whose free-list chain checks out. If none does, it opens with the newest
  high-water mark and an empty free-list (pages leak, never hand out twice)
  instead of failing.
- **A page id whose byte offset overflows** panicked in debug builds and wrapped
  onto a low page in release builds. `PageFile` now returns `InvalidPageId`, and
  the allocator rejects a high-water mark beyond the addressable range on open
  and stops allocating at it.
- **A failed sync was not sticky**, so a retried checkpoint wrote nothing and
  reported success. After a failed sync, every later sync on the same
  `PageFile` or `BufferPool` returns an error; reopen and recover from the log.
- **A new page file's directory entry was never flushed.** On Unix the first
  successful `PageFile::sync` of a file the handle created now flushes the
  parent directory.
- **A pool flush could overwrite a free-list link** when a freed page still had a
  dirty frame. `BufferPool::discard` drops the frame; the allocator detects an
  overwritten link through the chain checksum instead of failing to open.

### Added

- `LogWatermark` and `BufferPool::with_log_watermark`: the pool never writes a
  page whose LSN is beyond the log's durable point. Eviction passes over such
  pages and forces the log only when nothing else can be evicted; flushes force
  the log first or leave the page dirty. Any `Fn() -> Lsn` closure is a
  watermark. Without one, the pool behaves as in 1.0.
- `BufferPool::discard`: drop a page from the pool without writing it.
- `PageAllocator::from_state`: rebuild an allocator from a high-water mark and a
  free-list held elsewhere, such as a write-ahead log.
- `PageAllocator::free_list_dropped`: whether opening had to start with an empty
  free-list.
- `PageError::PagePinned`, returned by `discard` for a pinned page.

### Changed

- `flush_all` and `checkpoint` write pages in page-id order and no longer hold
  the pool mutex while writing, so fetches proceed during a checkpoint.
- `PageAllocator::sync` writes only the free-list links that changed since the
  last sync instead of every link, and makes three syncs instead of one
  (links, copy B, copy A), two when no link changed.
- Docs: the README described the pool as LRU (it is clock), the checksum as
  CRC32 (it is CRC32C), and Direct I/O as having an automatic buffered fallback
  (it is the `direct_io(false)` option). Dropping a pool discards dirty frames;
  that is now documented.

## [1.0.0] - 2026-06-06

**The first stable release.** The public API is frozen until 2.0 and the on-disk
format is frozen for the 1.x line — a file written by any 1.x release reads back
identically on any other. There are no API or on-disk changes since 0.5.0; 1.0.0
is the commitment to a surface built, measured, and hardened across the 0.x
series.

### Added

- [`docs/ON_DISK_FORMAT.md`](docs/ON_DISK_FORMAT.md) — the normative specification
  of the page header, the allocator superblock, and the free-list chain, frozen
  for 1.x.
- [`docs/BENCHMARKS.md`](docs/BENCHMARKS.md) — the hot-path numbers and the method
  behind them.
- A concurrency stress test: eight threads drive the allocator and the buffer pool
  over one shared file with the pool far smaller than the working set, then the
  data is verified cold after a reopen.
- An I/O fault-injection test: injected read and write failures propagate as
  `PageError::Io` through the pool and the allocator, never a panic or a swallowed
  error.

### Stability

- **API frozen until 2.0.** Every public item is stable. `PageError` is
  `#[non_exhaustive]` and `PageFileOptions` is a builder, so the surface can grow
  additively within 1.x without a breaking change.
- **On-disk format frozen for 1.x.** The page header and the allocator superblock
  will not change in a backward-incompatible way within 1.x. See
  [`docs/ON_DISK_FORMAT.md`](docs/ON_DISK_FORMAT.md).
- `cargo audit` and `cargo deny check` are clean.

## [0.5.0] - 2026-06-05

Hardening and the **formal API freeze**. Fuzzing the parse and recovery paths
surfaced — and this release fixes — a denial-of-service on a corrupt allocator
superblock; the public API is now frozen for 1.0. No API changes.

### Security

- **Hardened the free-list chain walk against a corrupt superblock.** Opening an
  allocator now rejects a free-list that cycles, points outside the allocated id
  range, or disagrees with its recorded count, with `InvalidSuperblock` —
  previously a crafted superblock with a cycle and a large free count could drive
  an unbounded walk. The walk is bounded by the recorded count, validates every
  link is a real allocated id, and detects cycles, so its time and memory are
  bounded by the pages that actually exist.

### Added

- A `fuzz/` harness (standalone cargo-fuzz crate) with two targets: `page_parse`
  feeds arbitrary bytes to `Page::from_bytes` and `crc32c`; `allocator_open`
  feeds an adversarial superblock and free-list to `PageAllocator::new`. Both run
  clean (millions of executions, no panic, hang, or over-allocation).
- Alignment edge-case tests: `PageSize` accepts exactly the powers of two in
  range and rejects the boundaries; every accepted size round-trips in memory and
  through the file at a page-aligned offset.

### Notes

- **API freeze.** The public API is frozen for 1.0; no further additions before
  1.0, only bug fixes and the on-disk-format freeze. `cargo audit` and
  `cargo deny check` are clean.
- The on-disk format remains unstable across 0.x and is frozen for 1.x before
  1.0.

## [0.4.0] - 2026-06-05

The page allocator and the **feature freeze**. An id-space allocator over the
file completes the v0.x surface; with it in place the public API is frozen for
1.0. Additive — the page, file, and pool APIs are unchanged.

### Added

- `PageAllocator<S = PageFile>` &mdash; allocates and reclaims page ids over a
  `PageStore`: `open` / `new`, `allocate`, `free`, `high_water`, `free_count`,
  and `sync`. `allocate` and `free` are pure in-memory operations; the free-list
  and a high-water mark persist to a superblock at page 0 on `sync`. Reserves
  page 0; the ids it returns start at 1.
- `PageStore for Arc<S>` &mdash; so a `PageAllocator` and a `BufferPool` can share
  one file: wrap a `PageFile` in an `Arc` and hand a clone to each.
- `PageFile::read_into` is now part of the `PageStore` trait surface used by both
  the pool and the allocator.
- `PageError::InvalidPageId` (freeing the superblock or an unallocated id) and
  `PageError::InvalidSuperblock` (page 0 is not a valid allocator superblock).

### Testing

- Property test: through any sequence of allocates and frees, no id is ever
  handed out twice while live, and the free count tracks the model exactly.
- Allocator state (high-water mark and free-list) round-trips across a reopen.
- `loom` model check: concurrent allocations never collide.
- An end-to-end test drives the allocator and the buffer pool over one shared
  file and confirms both the ids and the page data survive a reopen.
- Direct I/O round-trip verified across page sizes 4 KiB through 64 KiB.

### Notes

- **Feature freeze.** The public API is frozen for 1.0. Remaining 0.x work is
  hardening: torn-page / corruption fuzzing and alignment edge cases, then the
  API freeze is made formal at 0.5.0.
- The on-disk format remains unstable across 0.x and is frozen for 1.x before
  1.0.

## [0.3.0] - 2026-06-05

The buffer pool: a bounded in-memory cache of pages over the file, with pinning
and dirty tracking, so hot pages stay resident and the engine above asks for a
page by id and gets back a pinned frame. Purely additive — the v0.2.0 page and
file API is unchanged.

### Added

- `BufferPool<S = PageFile>` &mdash; a bounded frame cache over a `PageStore`,
  with `new`, `open` (convenience over a `PageFile`), `fetch`, `new_page`,
  `flush`, `flush_all`, `checkpoint`, `sync`, and the introspection helpers
  `capacity`, `resident_len`, `is_resident`. Clock (second-chance) eviction;
  every method takes `&self`, so the pool is shared across threads.
- `PageGuard` &mdash; an RAII pin on a cached page (`read`, `write`, `id`,
  `is_dirty`); the page stays resident while a guard is alive, and a write marks
  it dirty. `PageRef` / `PageMut` are the read/write borrows, dereferencing to
  `Page`.
- `PageStore` &mdash; the storage seam the pool sits on (`page_size`,
  `allocate_page`, `read_into`, `write_page`, `sync`), implemented by `PageFile`.
- `PageFile::read_into` &mdash; the zero-allocation read that lets the pool
  recycle a frame buffer on a cache miss.
- `PageError::BufferPoolExhausted` &mdash; returned when every frame is pinned,
  rather than evicting a pinned page.

### Testing

- Property test: through any sequence of fetches and dirtying writes against a
  pool smaller than the working set, every page always reads back its last
  written value &mdash; nothing is lost to eviction.
- `loom` model checks for the two concurrency invariants: a pinned page is never
  evicted, and an evicted dirty page is always flushed first.
- Criterion benchmarks for the cache hit path and the miss/eviction path.

### Notes

- For v0.3.0 the pool serializes its bookkeeping and miss-path I/O under a single
  mutex; sharding to remove the single-lock bottleneck is a later, measured
  change behind the same API.

## [0.2.0] - 2026-06-05

The first working release: the page format and the durable file underneath it.
A fixed-size page with a checksummed, LSN-bearing header, and a `PageFile` that
reads and writes pages through cross-platform Direct I/O.

### Added

- `Page` &mdash; a fixed-size page over a Direct-I/O-aligned buffer, with a
  32-byte header (magic, version, page id, LSN, CRC32C). `set_lsn`, `payload` /
  `payload_mut`, `to_checksummed_bytes`, and `from_bytes` (load-and-verify).
- `PageFile` &mdash; an array of pages addressed by `PageId`, with `open`,
  `read_page` (verifies header, checksum, and slot id), `write_page` (stamps id
  and checksum), `allocate_page`, `page_count`, and `sync`. Positioned I/O on
  `&self`, so the handle is shared across threads.
- `PageFileOptions` &mdash; builder for page size, Direct I/O on/off, and
  create-if-absent.
- Cross-platform Direct I/O: `O_DIRECT` (Linux), `F_NOCACHE` (macOS),
  `FILE_FLAG_NO_BUFFERING | FILE_FLAG_WRITE_THROUGH` (Windows), with a buffered
  mode for filesystems that reject it. Durable `sync` via `fdatasync`,
  `FlushFileBuffers`, and macOS `F_FULLFSYNC`.
- `PageId`, `Lsn`, and the validated `PageSize`, plus the `MIN_PAGE_SIZE`,
  `MAX_PAGE_SIZE`, `PAGE_HEADER_SIZE`, and `DEFAULT_PAGE_SIZE` constants.
- `checksum` module: a software slice-by-eight CRC32C (`crc32c` one-shot and the
  streaming `Crc32c`), with const-generated tables.
- `PageError` / `PageResult` &mdash; typed I/O and integrity failures
  (`ChecksumMismatch`, `MisdirectedPage`, `BadMagic`, `UnsupportedVersion`,
  `ShortRead`, `InvalidPageSize`).
- Property tests for the round-trip, single-byte-corruption-always-caught, and
  no-cross-talk invariants; a real Direct I/O integration test; criterion
  benchmarks for the checksum and the read / write / sync paths.

### Changed

- **Breaking (relative to the 0.1 scaffold).** The crate is now `std`-only; the
  `no_std` posture and the `std` feature flag are removed, because a file-backed
  Direct-I/O store is inherently `std`. The default feature set is now empty. The
  0.1 scaffold shipped no functional code, so this breaks no real consumer.
- The page checksum is CRC32C (Castagnoli), not IEEE CRC32 &mdash; the variant
  hardware accelerates and the one the sibling `wal-db` uses.

### Notes

- The on-disk format is unstable across 0.x and frozen for 1.x before 1.0.

## [0.1.0] - 2026-06-05

Initial scaffold and repository bootstrap. No domain logic yet &mdash; this release establishes the structure, tooling, and quality gates the implementation will be built on.

### Added

- `Cargo.toml` with crate metadata, Rust 2024 edition, MSRV 1.85, dual `Apache-2.0 OR MIT` license.
- `README.md`, `docs/API.md`, `CONTRIBUTING.md`, and a documentation skeleton.
- `dev/DIRECTIVES.md` and `dev/ROADMAP.md` (committed engineering standards + plan).
- `REPS.md` compliance baseline; `deny.toml`, `clippy.toml`, `rustfmt.toml`.
- `.github/workflows/ci.yml` (Node 24 actions; fmt, clippy, test, doc, audit, deny) and `.github/FUNDING.yml`.

<!-- LINKS -->
[Unreleased]: https://github.com/jamesgober/page-db/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/jamesgober/page-db/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/jamesgober/page-db/compare/v0.5.0...v1.0.0
[0.5.0]: https://github.com/jamesgober/page-db/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/jamesgober/page-db/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/jamesgober/page-db/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/jamesgober/page-db/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/jamesgober/page-db/releases/tag/v0.1.0
