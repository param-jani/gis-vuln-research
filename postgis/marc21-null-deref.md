# [No Credit] PostGIS — MARC21 NULL-deref DoS (`ST_GeomFromMARC21`)

**Status: ⚪ Beaten-to-it — real bug, fixed independently, never reported by us.**

`ST_GeomFromMARC21()` called `xmlGetProp(subfield, "code")` and passed the result straight to `strcmp()` with no NULL check — any `<subfield>` element omitting the optional `code` attribute caused a backend `SIGSEGV`, taking down the whole PostgreSQL cluster (not just the one connection). Live-reproduced across multiple versions.

This one was never actually submitted — before writing it up, we checked PostGIS's current upstream history and found it was already silently fixed: commit `ebe770577f99cb59441a7f4847ed9981fe63086c`, "Guard against missing code attribute in ST_GeomFromMARC21" (Aleksander Alekseev / Tiger Data, authored 2026-11-05, merged 2026-11-29) — no NEWS entry, no public credit, part of the same internal hardening sweep that beat us to the Topology and Find_Extent bugs above.
