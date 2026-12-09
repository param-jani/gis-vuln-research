# [Ongoing] GDAL — JP2Grok driver: process abort from destroying a mutex before its ThreadPool workers join

**Status: ⏳ Ongoing — reported, not yet fixed/credited.**

**CWE-416 (Use After Free) / CWE-667 (Improper Locking)**

## Summary

A worker thread pool and the mutex it depends on are declared in the wrong order inside one function. Because C++ destroys local variables in reverse declaration order, the mutex is torn down before the thread pool's destructor finishes waiting on its worker threads — letting a worker thread lock an already-destroyed mutex. `pthread_mutex_lock()` returns `EINVAL`, libc++ throws an uncaught `std::system_error`, and the whole process aborts.

Reproduced live, under a debugger, against GDAL's own existing test fixture (no specially crafted file needed) — 100% repeatable, and the lldb backtrace traces cleanly to the exact `lock_guard` construction that triggers it.

## Why it's not a full write-up yet

Publishing a working reproduction for an unpatched crash in server software that's deployed right now isn't a flex — it's handing an attack to anyone who reads it before the fix lands. This entry exists to establish "found and reported on this date," nothing more.

A full write-up — root cause, exact lines, fix, and reproduction steps — replaces this once a patch is merged.
