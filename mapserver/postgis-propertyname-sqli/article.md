# [Duplicate] MapServer — PostGIS `PropertyName` SQLi

**Status: 🔁 Duplicate — confirmed by us, but already reported by someone else; fix scheduled for MapServer 8.6.7 (2026-12-11), reporter credit confirmed.**

Any OGC Filter `PropertyName` in a WFS `GetFeature` request is added, completely unescaped, to the SQL `SELECT` list MapServer builds for a PostGIS-backed layer (`msPostGISBuildSQLItems()`, `src/mapogcfiltercommon.cpp`). Confirmed live against a local PostgreSQL + PostGIS instance — the injected text landed verbatim in the server's query log.

Submitted via GitHub Security Advisory. Maintainer response: "Duplicate of GHSA-rmjj-g3j8-p473. A fix is ready and awaiting release." Follow-up update (2026-12-10): maintainer confirmed "A fix will be in MapServer 8.6.7, due on 11 December. I'll add you as a credited reporter on that advisory." — the asked-for independent-duplicate credit was granted. The MSSQL2008-driver finding below was also folded into this same advisory by the maintainer as the same underlying issue.

Also flagged, unconfirmed (no Oracle instance available to test): the same unescaped-concatenation pattern exists in the Oracle Spatial driver (`src/maporaclespatial.c`, ~lines 1206-1210 and 2275-2277).
