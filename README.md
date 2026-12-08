# Medium Article Series — GIS Security Research

Status tracker and publishing order for this write-up series. Read this before publishing anything.

## Status table

| # | Finding | Fix status | Credit | CVE-eligible now? | Full article? |
|---|---|---|---|---|---|
| 1 | PostGIS — FlatGeobuf SQLi | Fixed (`bd08920`) | Yes — "MPGODMATCH" | **Yes** | `01-postgis-flatgeobuf-sqli/` |
| 2 | GDAL — MiraMon RAT crash | Fixed (PR #15607) | Yes — named in source | **Yes** | `02-gdal-miramon-crash/` |
| 3 | PostGIS — Topology SQLi | Fixed independently before report | No | No | mentioned in passing only, no standalone article |
| 4 | PostGIS — Find_Extent SQLi | Fixed independently before report | No | No | mentioned in passing only, no standalone article |
| 5 | PostGIS — MARC21 NULL-deref DoS | Fixed independently (commit `ebe770577`), never reported by us | No | No | mentioned in passing only, no standalone article |
| 6 | GDAL — JP2Grok mutex/ThreadPool crash | **Unfixed, ongoing** | Pending | No | teaser only — `03-ongoing-teasers/` |
| 7 | MapServer — PostGIS `PropertyName` SQLi | **Unfixed, marked duplicate, fix queued** | Unresolved, asked | No | not mentioned publicly at all yet |
| 8 | MapServer — Oracle Spatial sibling pattern | Unconfirmed (code-only) | N/A | No | not published anywhere |
| 9 | MapServer — `PropertyIsLike` ReDoS | **Unfixed, ongoing** | Pending | No | teaser only — `03-ongoing-teasers/` |

## The one rule that matters here

**Full, exploit-level detail only gets published once a fix has actually shipped.** Rows 1 and 2 are the only ones cleared for that today. Everything still unfixed (rows 6, 7, 9) gets at most a vague "found it, reported it" mention — no root cause, no reproduction steps, no PoC — until a patch is public. Row 7 isn't mentioned at all yet because it's not even been publicly acknowledged as a separate issue.

This isn't about being cautious for its own sake: a full writeup for an unpatched bug in server software that's deployed right now is a live attack guide for anyone who reads it before the fix lands.

## Reading order

1. `01-postgis-flatgeobuf-sqli/article.md` — full write-up, ready to publish
2. `02-gdal-miramon-crash/article.md` — full write-up, ready to publish
3. `03-ongoing-teasers/article.md` — status-only, publish any time, update/replace once each underlying issue is fixed

## For CVE requests

Articles 1 and 2 are both ready to serve as the "public reference" MITRE's CVE request form requires, right now — each cites a real, merged fix commit/PR plus the maintainers' own credit commit.
