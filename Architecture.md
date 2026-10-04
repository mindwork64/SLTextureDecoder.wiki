# Architecture

The project is one static core library plus three front ends that all call it:
the CLI, the batch engine and the Qt 6 GUI. The GUI uses the batch engine, the
CLI walks the records itself, and both share the core.

```text
texture.entries ──► TextureEntries ──┐
                                     ├─► TextureCacheReader ─► Jpeg2000Decoder ─► ComponentConverter ─► PngWriter
texture.cache   ──────────┐          │       (per record)        (OpenJPEG)             (RGBA8)         (libpng)
<uuid>.texture  ──────────┴─► TextureAssembler ─► codestream
```

## Modules

| Path | Namespace | Responsibility |
| --- | --- | --- |
| `src/utils/` | `sltcd` | `UUID`, `Error` hierarchy + `ErrorCode` (= exit codes), `Logger`, `FileUtils` (whole file / ranged reads, atomic writes through `<name>.part`), `Interrupt` (the flag a console Ctrl+C sets), `Constants.h` (format config *and* the sanity limits) |
| `src/cache/CacheLayout.*` | `sltcd::cache` | where `texture.entries`, `texture.cache` and the `0..f` shards live, offset arithmetic (`index * 600`) |
| `src/cache/TextureEntries.*` | `sltcd::cache` | parses the 44 byte header and the 28 byte records, `isComplete()` / `isPartial()` / `hasBody()` / `indexOf(uuid)` |
| `src/cache/TextureAssembler.*` | `sltcd::cache` | reads the 600 byte block and the body file, concatenates them, validates the sizes |
| `src/cache/TextureCacheReader.*` | `sltcd::cache` | `open(directory)`, `decodableIndices(completeOnly)`, `decode(index)` |
| `src/jpeg2000/Jpeg2000Decoder.*` | `sltcd::jpeg2000` | OpenJPEG wrapper, strict for complete records and lenient for truncated ones, collects diagnostics |
| `src/jpeg2000/ComponentConverter.*` | `sltcd::jpeg2000` | 1/2/3/4/5 component planes -> RGBA8, rejects subsampled components, warns when it drops a plane |
| `src/png/PngWriter.*` | `sltcd::png` | libpng writer (8 bit RGBA, requires the four sizes to agree); writes `<name>.part` and renames it, so a killed run leaves no truncated PNG |
| `src/cli/` | `sltcd::cli` | option parser (`--cache-dir`, `--limit`, `--complete-only`, ...), help text, sequential `run()` - this is what `SLTextureDecoder.exe` uses |
| `src/batch/BatchConverter.*` | `sltcd::batch` | parallel `run()` with a worker pool, `BatchOptions` / `BatchResult` / `BatchSummary` and progress callbacks |
| `gui/` | `sltcd::gui` | `MainWindow` (Qt Widgets) and `BatchWorker` (the object on the worker `QThread`); `gui/main.cpp` also implements the headless `--batch` mode |
| `tests/` | - | 14 gtest files, 99 tests, run through ctest |

## The decoding path of one record

1. `TextureCacheReader::decode(index)` takes the record (16 byte UUID, two sizes,
   timestamp).
2. `TextureAssembler::assemble()` reads `texture.cache[index * 600 .. +600]` and
   appends the whole `<shard>/<uuid>.texture` body; it rejects a header block
   shorter than 600 bytes (`CacheTooSmall`) and a body whose size differs from
   `mBodySize` (`SizeMismatch`), and flags the result complete/partial.
3. `Jpeg2000Decoder::tryDecode(codestream, {.strict = complete})` runs OpenJPEG.
   Complete records are decoded strictly - any complaint is a real defect.
   Truncated records are retried in lenient mode, which returns the detail that
   survived in the cache together with the diagnostics text.
4. `jpeg2000::toRgba(image, &warning)` turns the component planes into RGBA8.
5. `png::writeRgba(target, rgba, w, h)` writes `<uuid>.png` or
   `<uuid>.partial.png`.

A record that fails anywhere along this path is logged, counted and skipped - it
never aborts a run. Since stage 11 that also covers unexpected
`std::exception`s (`std::bad_alloc` on a hostile record, `std::filesystem_error`)
and the sizes are checked before the matching buffer is allocated: a record that
announces a body beyond `kMaxBodySize` is refused before the file is read, and a
codestream that announces an impossible geometry is refused after
`opj_read_header()` - before OpenJPEG allocates one buffer per component.

## Threading model

`batch::run()`:

* opens the cache once and shares the reader read-only across the workers
  (`texture.entries` is loaded into memory, `texture.cache` and the body files
  are read by offset on demand);
* builds the index list up front (`onlyIndex`, or `decodableIndices(completeOnly)`
  plus `limit`), so `--index` is range checked **before** any thread starts;
* creates the output directory up front and fails fast with `WriteError` instead
  of reporting the same error once per texture (a `--dry-run` and an already
  interrupted run create nothing);
* hands out records through a `std::atomic<std::size_t>` cursor; the calling
  thread is one of the workers, so `--jobs 1` really is a single threaded run;
* keeps the counters and the log lines under one `std::mutex` (log lines stay
  whole) and invokes the progress/result callbacks outside the critical section;
* polls the `isCancelled` callback and `interrupt::requested()` between records
  and stops cleanly, which is how both the Cancel button and a console Ctrl+C
  end a run: after the record in progress, never inside it.

The pool size is `min(max(jobs or hardware_concurrency, 1), 32, selection size)`.
OpenJPEG is used per call (own codec/stream objects, no shared state) and the
viewer's codestreams are single tile, so one texture is decoded on one thread -
the parallelism is *between* textures. Measured numbers are on
**[Performance](Performance)**.

`gui::BatchWorker` is a `QObject` moved to a `QThread`; it calls `batch::run()`
with callbacks and emits `logMessage`, `textureWritten`, `progressChanged`,
`finished` and `failedToStart`, which Qt delivers to the window thread through
queued connections. `BatchWorker::cancel()` is safe to call from the GUI thread.
Closing the window cancels and waits up to 15 s, so no half written PNG is left
behind.

## Error handling

* `ErrorCode` doubles as the process exit code: `Ok, Usage, CacheNotFound,
  EntryNotFound, CacheTooSmall, SizeMismatch, DecodeError, WriteError, IoError,
  InvalidFormat, Interrupted` (table on **[Usage](Usage)**).
* Per texture failures are caught inside the loop; the process exit code stays 0
  as long as nothing failed and becomes 6 (`DecodeError`) if at least one record
  did. An interrupted run reports 10 instead, so a script can tell "finished" from
  "stopped early".
* Only run level problems (unusable cache directory, unusable output directory)
  travel up as an exception and stop the whole run.

## Tests

```sh
ctest --test-dir build --output-on-failure     # 99 tests
```

The suite is offline and needs no viewer cache: `tests/data/` holds a frozen
slice of the reference cache (three 600 byte header blocks, three body files, an
`entries` image, the real 44 byte header) and `TestCacheFixture.h` builds a
temporary cache around it, including negative cases (truncated `entries`,
oversized counts, missing bodies). `reference_394.rgba` pins the exact pixel
output of one record, so a decoder change cannot slip through unnoticed.

