# [Credit] GDAL JP2Grok Driver: A Mutex Destroyed One Line Too Early — Crashing Every Multi-Tile JPEG2000 Read

*How C++'s destruction-order rules turned a brand-new GDAL driver into a reliable crash for the most common pixel-access pattern in the ecosystem — found, reproduced under a debugger, and fixed within days.*

## Background: a new driver, an old C++ trap

GDAL recently added support for JP2Grok, a JPEG2000 codec. Like most of GDAL's raster drivers, when it needs to decode multiple tiles it spins up a small thread pool to parallelize the work. That's completely ordinary — except that thread pools and mutexes have a well-known failure mode in C++ that's easy to introduce by accident: declaration order.

C++ destroys local variables in the *reverse* of the order they were declared. If a thread pool's destructor is the thing that waits for every worker thread to actually finish, and a mutex those workers lock is declared *after* the pool, then the mutex gets torn down *before* the pool's destructor finishes waiting — meaning a worker can still be mid-task, about to lock that mutex, after its memory is already gone.

## The bug

In `JP2GRKDatasetBase::CopyTiles()` (`frmts/grok/grkdatasetbase.h`), the multi-tile code path looked like this:

```
ThreadPool pool(numThreads);     // line 2490
std::mutex codecMutex;           // line 2491
...
pool.enqueue([&, tileno] {
    ...
    std::lock_guard<std::mutex> lock(codecMutex);   // line 2507, captured by reference
    ...
});
```

`pool` is declared first, `codecMutex` second. When `CopyTiles()` returns, destruction runs in reverse: `codecMutex` is destroyed *first*, and only then does `pool`'s destructor run — which is exactly the destructor that blocks on `worker.join()` until every enqueued task completes. A worker thread that's still running at that point can reach `std::lock_guard<std::mutex> lock(codecMutex);` after `codecMutex`'s storage no longer exists. `pthread_mutex_lock()` on a destroyed mutex returns `EINVAL`, libc++ wraps that as an uncaught `std::system_error`, and the whole process aborts.

## Confirming it wasn't a guess

The standard held throughout this whole line of research is: don't report what you can't reproduce. Built GDAL master against the real Grok library and ran the crash under `lldb` — and that mattered, because the first hypothesis (that the exception came from inside `std::thread::join()`) was wrong. The backtrace showed the exception originating exactly at `codecMutex.lock()` inside the worker lambda, not in `join()`. Catching that before writing anything up avoided shipping an inaccurate root-cause description.

```
$ gdalinfo -checksum autotest/gdrivers/data/jpeg2000/tile_size_16.jp2
...
Band 1 Block=16x16 Type=Byte, ColorInterp=Gray
libc++abi: terminating due to uncaught exception of type std::__1::system_error: mutex lock failed: Invalid argument
```

Exit code 134 (`SIGABRT`). 100% reproducible, independent of `GDAL_NUM_THREADS`. Plain `gdalinfo` with no `-checksum` (no pixel I/O at all) doesn't trigger it — confirming the crash is specifically tied to reading pixel data in strips without first calling `AdviseRead()`.

## Why this mattered more than a typical edge-case crash

That access pattern — read pixel data in strips, no prior `AdviseRead()` call — isn't exotic. It's the *default* behavior of `gdalinfo -checksum`, of tile-serving backends (WMS/WMTS/XYZ), of QGIS's on-screen rendering, and of any application that just calls `RasterIO()`/`ReadBlock()` per block without pre-declaring its access window. No crafted file was needed — the crash reproduced against GDAL's own existing, unmodified JPEG2000 test fixture. Any production service reading JP2Grok-backed imagery through the ordinary, default access path was one multi-tile read away from a process abort.

## The fix

Filed as GitHub issue #15613 with the full reproduction, backtrace, and root-cause pointer attached as a log. The fix itself is a one-line reorder:

```
-        ThreadPool pool(numThreads);
+        // Keep codecMutex alive until the pool joins its workers.
         std::mutex codecMutex;
+        ThreadPool pool(numThreads);
```

Declaring `codecMutex` before `pool` means destruction now runs in the correct order: `pool`'s destructor (which joins every worker) runs *before* `codecMutex` is torn down — exactly the invariant the code always assumed held, just declared in the wrong order to actually guarantee it.

Merged in PR #15627, "JP2Grok: declare mutex before its thread pool (fixes #15613)," closing the issue directly. The maintainer who fixed it also requested a backport to the 3.13 stable branch, confirming the same bug exists there too.

## Honest about the limits of what was verified

Before calling this "just a crash," the natural follow-up was checked: could this be worse than a clean abort? The mutex in question only guards a call into Grok's own tile-image accessor, not a write into GDAL's output pixel buffer, and every reproduction produced the same clean, immediate `SIGABRT` with the same `EINVAL` signature — no sign of heap corruption or a wild write. That said, this wasn't run under AddressSanitizer or ThreadSanitizer, so a secondary memory-safety issue hiding behind the abort can't be ruled out with full confidence. Reported as the denial-of-service crash it's clearly proven to be, not inflated into a claim that wasn't verified.

## Takeaway

This bug didn't survive because nobody understood C++ destruction order — it survived because two one-line variable declarations were in the "obviously fine" order that happens to be exactly backwards for the invariant the code actually needed. The fix is trivial once spotted; finding it required actually running the crash under a debugger and reading the backtrace carefully enough to catch a wrong first guess (thread join vs. mutex lock) before it became a wrong conclusion in the report.
