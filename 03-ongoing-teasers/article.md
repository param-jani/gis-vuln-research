# Two More Bugs in the Pipeline — GDAL and MapServer

*Short status updates on two findings that are real, reproduced, and currently working their way through responsible disclosure. Full technical write-ups go up once fixes ship — not before.*

Why so vague? Because both of these are **not yet fixed in a public release**. Publishing a working reproduction for an unpatched crash or DoS in widely deployed GIS server software, before the maintainers have shipped a fix, isn't a flex — it's handing an attack to anyone who reads it while real deployments are still exposed. These two entries exist to establish "found and reported on this date," nothing more. Full articles, with code and reproduction steps, will replace these once each issue has a shipped fix.

## GDAL — JP2Grok driver: a process abort from destroying a mutex before its worker threads finish

**Status: reported, fix in progress.**

Found while auditing GDAL's JPEG2000 drivers for thread-safety issues. A worker thread pool and a mutex it depends on are declared in the wrong order inside one function, which — because of how C++ tears down local variables — can let a background thread try to use the mutex after it's already been destroyed.

Reproduced live, under a debugger, against GDAL's own existing test data (no specially crafted file needed) — the crash is 100% repeatable and traces cleanly to the exact line where it happens.

Classification: **CWE-416 (Use After Free) / CWE-667 (Improper Locking)**.

A full write-up — including the exact root cause, the fix, and the reproduction steps — goes up once a patch is merged.

## MapServer — Catastrophic regex backtracking (ReDoS) via `PropertyIsLike` filters

**Status: reported, fix in progress.**

Found while reviewing how MapServer's WFS filter engine handles the `PropertyIsLike` wildcard-matching filter for non-database-backed layers. The wildcard pattern a client supplies gets converted into a real regular expression and handed to the system's regex engine with no limit on how complex that pattern is allowed to be.

Confirmed live: a handful of extra characters in an otherwise completely ordinary, unauthenticated request measurably multiplies the server's response time with each additional character — the textbook signature of exponential-time regex backtracking. No authentication, no special configuration, just a request shaped slightly differently than normal.

Classification: **CWE-1333 (Inefficient Regular Expression Complexity)**, leading to **CWE-400 (Uncontrolled Resource Consumption)**.

A full write-up — including the timing data, root cause, and reproduction steps — goes up once a patch is merged.

---

*Both findings were reproduced against locally built, self-hosted instances with disposable test data — no production system or third party was touched. Follow-up articles will link back here once published.*
