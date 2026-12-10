# GIS Security Research — Findings Index

Organized by project. Each finding is labeled with its current status tag. Read the tag before publishing or citing anything — full technical detail only exists for [Credit] findings; everything else is deliberately kept light until it's fixed.

## Tag legend

| Tag | Meaning |
|---|---|
| **[Credit]** | Fixed upstream and credited to us — full write-up published |
| **[Ongoing]** | Reported by us, not yet fixed/credited — status-only note, no exploit detail |
| **[No Credit]** | Real bug, but fixed independently before (or without) our report — no credit possible |
| **[Duplicate]** | Confirmed by us, but someone else reported it first — fix queued upstream, not yet public |

## PostGIS

| Finding | Tag | Link |
|---|---|---|
| FlatGeobuf SQLi (unescaped identifiers) | **[Credit]** — "MPGODMATCH" | [postgis/flatgeobuf-sqli/article.md](postgis/flatgeobuf-sqli/article.md) |
| Topology SQLi | **[No Credit]** | [postgis/topology-sqli.md](postgis/topology-sqli.md) |
| Find_Extent() SQLi | **[No Credit]** | [postgis/find-extent-sqli.md](postgis/find-extent-sqli.md) |
| MARC21 NULL-deref DoS | **[No Credit]** | [postgis/marc21-null-deref.md](postgis/marc21-null-deref.md) |

## GDAL

| Finding | Tag | Link |
|---|---|---|
| MiraMon RAT crash (#15598) | **[Credit]** — PR #15607 + source comment | [gdal/miramon-crash/article.md](gdal/miramon-crash/article.md) |
| JP2Grok mutex/ThreadPool crash (#15613) | **[Credit]** — PR #15627, "Closes #15613" | [gdal/jp2grok-crash/article.md](gdal/jp2grok-crash/article.md) |

## MapServer

| Finding | Tag | Link |
|---|---|---|
| PostGIS `PropertyName` SQLi | **[Duplicate]** — GHSA-rmjj-g3j8-p473, fix in 8.6.7 (2026-12-11), credit confirmed | [mapserver/postgis-propertyname-sqli/article.md](mapserver/postgis-propertyname-sqli/article.md) |
| `PropertyIsLike` ReDoS | **[Ongoing]** | [mapserver/propertyislike-redos/article.md](mapserver/propertyislike-redos/article.md) |
| MSSQL2008 driver `PropertyName` SQLi (3 occurrences) | **[Ongoing]** — same advisory as above (GHSA-rmjj-g3j8-p473), fix in 8.6.7 (2026-12-11), credit confirmed | [mapserver/mssql2008-propertyname-sqli/article.md](mapserver/mssql2008-propertyname-sqli/article.md) |
| FEATUREID/RESOURCEID value injection (common expression builder) | **[Ongoing]** | [mapserver/featureid-injection/article.md](mapserver/featureid-injection/article.md) |
| FEATUREID/RESOURCEID constraint silently bypassed (no feature-id metadata) | **[Ongoing]** | [mapserver/featureid-silent-bypass/article.md](mapserver/featureid-silent-bypass/article.md) |

## Totals

- **3 [Credit]** — CVE-eligible right now, ready to cite as the "public reference" MITRE's CVE request form requires
- **4 [Ongoing]** — no public detail until fixed (2 of these pending the MapServer 8.6.7 release on 2026-12-11, with reporter credit already confirmed for the MSSQL2008/PostGIS duplicate pair; the two FEATUREID findings are newly reported, distinct bugs in the same source area — not duplicates of each other or anything else tracked here)
- **3 [No Credit]** — documented for the record, no credit possible
- **1 [Duplicate]** — credit confirmed, fix scheduled for 8.6.7 (2026-12-11)
