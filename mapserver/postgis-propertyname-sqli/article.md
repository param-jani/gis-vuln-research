# [Duplicate] MapServer — PostGIS `PropertyName` SQLi

**Status: 🔁 Duplicate — confirmed by us, but already reported by someone else; fix queued, not yet public.**

Any OGC Filter `PropertyName` in a WFS `GetFeature` request is added, completely unescaped, to the SQL `SELECT` list MapServer builds for a PostGIS-backed layer (`msPostGISBuildSQLItems()`, `src/mapogcfiltercommon.cpp`). Confirmed live against a local PostgreSQL + PostGIS instance — the injected text landed verbatim in the server's query log.

Submitted via GitHub Security Advisory. Maintainer response: "Duplicate of GHSA-rmjj-g3j8-p473. A fix is ready and awaiting release." That advisory isn't public yet (no CVE assigned as of this writing) — someone else found and reported the same bug first. Asked the maintainers whether an independent-duplicate credit is possible; no resolution yet.

Also flagged, unconfirmed (no Oracle instance available to test): the same unescaped-concatenation pattern exists in the Oracle Spatial driver (`src/maporaclespatial.c`, ~lines 1206-1210 and 2275-2277).
