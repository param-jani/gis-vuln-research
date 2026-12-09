# GIS Security Research — Findings Index

Organized by project. Each finding is labeled with its current status. Read the status before publishing or citing anything — full technical detail only exists for the ✅ Done findings; everything else is deliberately kept light until it's fixed.

## Status legend

| Label | Meaning |
|---|---|
| ✅ Done | Fixed upstream and credited to us — full write-up published |
| ⏳ Ongoing | Reported by us, not yet fixed/credited — status-only note, no exploit detail |
| ⚪ Beaten-to-it | Real bug, but fixed independently before (or without) our report — no credit possible |
| 🔁 Duplicate | Confirmed by us, but someone else reported it first — fix queued upstream, not yet public |

## PostGIS

| Finding | Status | Link |
|---|---|---|
| FlatGeobuf SQLi (unescaped identifiers) | ✅ Done — credited as "MPGODMATCH" | [postgis/flatgeobuf-sqli/article.md](postgis/flatgeobuf-sqli/article.md) |
| Topology SQLi | ⚪ Beaten-to-it | [postgis/topology-sqli.md](postgis/topology-sqli.md) |
| Find_Extent() SQLi | ⚪ Beaten-to-it | [postgis/find-extent-sqli.md](postgis/find-extent-sqli.md) |
| MARC21 NULL-deref DoS | ⚪ Beaten-to-it | [postgis/marc21-null-deref.md](postgis/marc21-null-deref.md) |

## GDAL

| Finding | Status | Link |
|---|---|---|
| MiraMon RAT crash (#15598) | ✅ Done — credited in PR #15607 + source comment | [gdal/miramon-crash/article.md](gdal/miramon-crash/article.md) |
| JP2Grok mutex/ThreadPool crash | ⏳ Ongoing | [gdal/jp2grok-crash/article.md](gdal/jp2grok-crash/article.md) |

## MapServer

| Finding | Status | Link |
|---|---|---|
| PostGIS `PropertyName` SQLi | 🔁 Duplicate (GHSA-rmjj-g3j8-p473) | [mapserver/postgis-propertyname-sqli/article.md](mapserver/postgis-propertyname-sqli/article.md) |
| `PropertyIsLike` ReDoS | ⏳ Ongoing | [mapserver/propertyislike-redos/article.md](mapserver/propertyislike-redos/article.md) |

## Totals

- **2 done and credited** (CVE-eligible right now — these two folders are ready to cite as the "public reference" MITRE's CVE request form requires)
- **2 ongoing** (no public detail until fixed)
- **3 beaten-to-it** (no credit possible, documented for the record)
- **1 formal duplicate** (confirmed independently, crediting outcome still pending)
