<h1 align="center">
    <img width="99" alt="Rust logo" src="https://raw.githubusercontent.com/jamesgober/rust-collection/72baabd71f00e14aa9184efcb16fa3deddda3a0a/assets/rust-logo.svg">
    <br>
    <b>page-db</b>
    <br>
    <sub><sup>PAGING SUBSTRATE FOR STORAGE ENGINES</sup></sub>
</h1>

<div align="center">
    <a href="https://crates.io/crates/page-db"><img alt="Crates.io" src="https://img.shields.io/crates/v/page-db"></a>
    <a href="https://crates.io/crates/page-db" alt="Download page-db"><img alt="Crates.io Downloads" src="https://img.shields.io/crates/d/page-db?color=%230099ff"></a>
    <a href="https://docs.rs/page-db" title="page-db Documentation"><img alt="docs.rs" src="https://img.shields.io/docsrs/page-db"></a>
    <a href="https://github.com/jamesgober/page-db/actions"><img alt="GitHub CI" src="https://github.com/jamesgober/page-db/actions/workflows/ci.yml/badge.svg"></a>
    <a href="https://github.com/rust-lang/rfcs/blob/master/text/2495-min-rust-version.md" title="MSRV"><img alt="MSRV" src="https://img.shields.io/badge/MSRV-1.85%2B-blue"></a>
</div>

<br>

<div align="left">
    <p>
        <strong>page-db</strong> is the <b>paging substrate</b> that sits beneath B-tree and heap storage engines. It owns the unglamorous, get-it-exactly-right layer every database needs: <b>fixed-size pages</b> on disk, each with a header carrying a <b>CRC32C</b> integrity check and an <b>LSN slot</b> for write-ahead-log coordination, read and written through <b>cross-platform Direct I/O</b> that bypasses the OS page cache.
    </p>
    <p>
        Above the file sits a <b>buffer pool</b> with clock eviction and <b>pinning</b>: hot pages stay resident, in-flight pages are pinned against eviction, and a dirty page is written before its frame is reused. With a <b>log watermark</b> installed, the pool never writes a page whose LSN the write-ahead log has not made durable. The engine above asks for a page by id and gets a pinned, checksummed frame back.
    </p>
    <br>
    <hr>
    <p>
        <strong>MSRV is 1.85+</strong> (Rust 2024 edition). Fixed-size pages. CRC32C + LSN headers. Cross-platform Direct I/O.
    </p>
    <blockquote>
        <strong>Status: stable (<code>v1.1.0</code>).</strong> The page format, the durable Direct I/O file, the buffer pool with pinning and dirty tracking, and the page-id allocator are complete, fuzzed, loom-checked, and stress-tested. The public API is stable until 2.0 (1.x adds to it, never breaks it), and the <a href="./docs/ON_DISK_FORMAT.md">on-disk format</a> is frozen for the 1.x line: a file written by any 1.x release reads back on any other.
    </blockquote>
</div>

<hr>
<br>

<h2>What it does</h2>

- **Fixed-size pages** &mdash; configurable page size (4 KiB&ndash;1 MiB); a versioned 32-byte header with magic, CRC32C, page id, and an LSN slot
- **CRC32C integrity** &mdash; every page is checksummed; a torn, corrupt, or misdirected page is detected on read and returned as a typed error, never silently trusted
- **Cross-platform Direct I/O** &mdash; O_DIRECT (Linux), F_NOCACHE (macOS), FILE_FLAG_NO_BUFFERING (Windows), into buffers aligned to the page size; on a filesystem that rejects it, open with `direct_io(false)` for buffered I/O
- **Durable on demand** &mdash; `write_page` places bytes, `sync` makes them durable (fdatasync / FlushFileBuffers / macOS F_FULLFSYNC)
- **Buffer pool** &mdash; a bounded frame cache over the file with clock (second-chance) eviction
- **Pinning &amp; dirty tracking** &mdash; a pinned page is never evicted; a dirty page is always flushed before its frame is reused; a write that overlaps a flush is never lost; verified by property tests and `loom` model checks
- **Write-ahead rule** &mdash; an optional `LogWatermark` keeps any page whose LSN is beyond the log's durable point from reaching disk, forcing the log first when it can
- **Page-id allocator** &mdash; an on-disk free-list that hands out unused ids and reclaims freed ones; `allocate` and `free` are pure in-memory operations, a double free is refused, and the superblock is kept in two checksummed copies so one torn write cannot make the file unopenable

<br>
<hr>
<br>

## Installation

```toml
[dependencies]
page-db = "1.1"
```

<br>

## Usage

```rust
use page_db::{PageFile, PageId, Lsn, DEFAULT_PAGE_SIZE};

fn main() -> Result<(), page_db::PageError> {
    // A 4 KiB-page file, Direct I/O, created if absent.
    let file = PageFile::open("data.pages", DEFAULT_PAGE_SIZE)?;

    // Fill a page, tag it with a log sequence number, write it to slot 0.
    let mut page = file.allocate_page();
    page.set_lsn(Lsn::new(1));
    page.payload_mut()[..5].copy_from_slice(b"hello");
    file.write_page(PageId::new(0), &mut page)?;
    file.sync()?;

    // Read it back — the header and checksum are verified on the way out.
    let got = file.read_page(PageId::new(0))?;
    assert_eq!(&got.payload()[..5], b"hello");
    assert_eq!(got.lsn(), Lsn::new(1));
    Ok(())
}
```

On a filesystem that rejects `O_DIRECT` (some overlay and network mounts), open
with `PageFileOptions::new().direct_io(false)` — same API, same durability via
`sync`, only the page cache differs.

Through the buffer pool, hot pages stay resident and a fetch returns a pinned frame:

```rust
use page_db::{BufferPool, PageId, Lsn, DEFAULT_PAGE_SIZE};

fn main() -> Result<(), page_db::PageError> {
    // 256 frames cached over a 4 KiB-page file.
    let pool = BufferPool::open("data.pages", DEFAULT_PAGE_SIZE, 256)?;

    // Create page 0; writing through the guard marks the frame dirty.
    {
        let guard = pool.new_page(PageId::new(0))?;
        guard.write().set_lsn(Lsn::new(1));
    }
    pool.checkpoint()?;   // flush dirty frames, then make the file durable

    // Fetch it — a cache hit, served without touching the disk.
    let guard = pool.fetch(PageId::new(0))?;
    assert_eq!(guard.read().lsn(), Lsn::new(1));
    Ok(())
}
```

<br>

To put a whole engine layer together, the allocator picks ids and the pool
caches the pages at them, both over one shared file. Discard a page from the
pool before freeing it, so a stale frame cannot overwrite the free-list link the
allocator writes into it:

```rust
use std::sync::Arc;
use page_db::{BufferPool, PageAllocator, PageFile, DEFAULT_PAGE_SIZE};

fn main() -> Result<(), page_db::PageError> {
    let store = Arc::new(PageFile::open("data.pages", DEFAULT_PAGE_SIZE)?);
    let alloc = PageAllocator::new(Arc::clone(&store))?;
    let pool = BufferPool::new(Arc::clone(&store), 128);

    let id = alloc.allocate()?;          // allocator chooses the id
    {
        let guard = pool.new_page(id)?;  // pool caches the page there
        guard.write().payload_mut()[0] = 0x7;
    }
    pool.flush_all()?;
    alloc.sync()?;                       // persist allocator state + page data

    pool.discard(id)?;                   // done with the page: drop its frame
    alloc.free(id)?;                     // then return the id
    alloc.sync()?;
    Ok(())
}
```

<br>

## API Overview

For the complete reference with examples, see [`docs/API.md`](./docs/API.md).

- [`BufferPool`](./docs/API.md#bufferpool) &mdash; the bounded page cache with pinning and dirty tracking
- [`PageGuard`](./docs/API.md#pageguard-pageref-pagemut) &mdash; an RAII pin on a cached page; `read` / `write` borrows
- [`PageAllocator`](./docs/API.md#pageallocator) &mdash; the page-id allocator with an on-disk free-list
- [`PageFile`](./docs/API.md#pagefile) / [`PageFileOptions`](./docs/API.md#pagefileoptions) &mdash; the durable page store and its open options
- [`Page`](./docs/API.md#page) &mdash; a fixed-size page: header accessors, payload, checksummed framing
- [`PageId`](./docs/API.md#pageid) / [`Lsn`](./docs/API.md#lsn) / [`PageSize`](./docs/API.md#pagesize) &mdash; the value types
- [`PageStore`](./docs/API.md#pagestore) &mdash; the storage seam the pool and allocator sit on
- [`PageError`](./docs/API.md#pageerror--pageresult) &mdash; typed integrity and I/O failures
- [`crc32c`](./docs/API.md#checksum--crc32c) &mdash; the CRC32C checksum, exposed directly

See also the [On-Disk Format](./docs/ON_DISK_FORMAT.md) (the bytes page-db writes, frozen for 1.x) and the [Benchmarks](./docs/BENCHMARKS.md).

<br>
<hr>
<br>

## Where It Fits

`page-db` is the lowest layer of the storage-engine stack. It is built on by:

- [`index-db`](https://github.com/jamesgober/index-db) &mdash; B+tree nodes are pages allocated and cached here
- [`lock-db`](https://github.com/jamesgober/lock-db) &mdash; the concurrency-control sibling over the same paged store
- [`wal-db`](https://github.com/jamesgober/wal-db) &mdash; the LSN slot in each page header coordinates with the write-ahead log
- heap / B-tree engines &mdash; any storage engine that needs durable, cached, fixed-size pages

It depends on no sibling crates &mdash; only `define-err` (error types; it has no dependencies of its own) and, on Unix, `libc` (for `O_DIRECT` and the macOS durability syscalls) &mdash; so it builds and tests standalone today.

<br>

## Cross-Platform Support

Linux (x86_64, aarch64), macOS (x86_64, Apple Silicon), and Windows (x86_64) are first-class and verified by the CI matrix.

<br>

## Contributing

See [`CONTRIBUTING.md`](./CONTRIBUTING.md) and [`dev/DIRECTIVES.md`](./dev/DIRECTIVES.md). Before a PR: `cargo fmt --all`, `cargo clippy --all-targets --all-features -- -D warnings`, and `cargo test --all-features` must be clean.

<br>

<div id="license">
    <h2>License</h2>
    <p>Licensed under either of</p>
    <ul>
        <li><b>Apache License, Version 2.0</b> &mdash; <a href="./LICENSE-APACHE">LICENSE-APACHE</a></li>
        <li><b>MIT License</b> &mdash; <a href="./LICENSE-MIT">LICENSE-MIT</a></li>
    </ul>
    <p>at your option.</p>
</div>

<div align="center">
  <h2></h2>
  <sup>COPYRIGHT <small>&copy;</small> 2026 <strong>JAMES GOBER.</strong></sup>
</div>
