# [Ongoing] MapServer — Unauthenticated SQL Injection via OGC Filter PropertyName (MSSQL2008 driver)

**Status: ⏳ Ongoing — reported, fix scheduled for MapServer 8.6.7 (2026-12-11), reporter credit confirmed.**

Update (2026-12-10): maintainer identified this as the same underlying issue as GHSA-rmjj-g3j8-p473 (the duplicate PostGIS `PropertyName` SQLi finding below). Fix landing in MapServer 8.6.7, due 2026-12-11. Confirmed: "I'll add you as a credited reporter on that advisory."

**CWE-89 (SQL Injection)**

## Summary

Any OGC Filter `PropertyName` supplied in a WFS `GetFeature` request against an MSSQL2008-backed layer is spliced into generated T-SQL in three separate places with no effective escaping: two different result-column projection builders (`prepare_database()` and `msMSSQL2008LayerGetShape()`, `src/mapmssql2008.c`) concatenate the raw attribute name directly with zero escaping at all, and the WHERE-clause filter translator (`process_node()` / `msMSSQL2008LayerTranslateFilter`) routes it through `msMSSQL2008LayerEscapePropertyName()`, which wraps the value in `[...]` but never doubles embedded `]` characters — the one escape SQL Server's bracket-quoted identifiers require.

## Three occurrences, same root cause

1. **SELECT-list projection — no escaping at all.** `prepare_database()`, `src/mapmssql2008.c` (~line 1548-1557) — `layer->items[t]` concatenated raw between `[` and `]` with no doubling of embedded `]`.
2. **WHERE-clause filter translation — escape function broken by construction.** `msMSSQL2008LayerEscapePropertyName()` (~line 3193-3210) wraps in `[...]` but never doubles `]`. Called from `process_node()` (~line 3394-3399) with the attacker-controlled filter attribute name.
3. **Single-shape fetch projection — no escaping, not even bracket-wrapped.** `msMSSQL2008LayerGetShape()` (~line 2642) interpolates `layer->items[t]` with plain `%s`, no identifier delimiter of any kind. Source-confirmed only — not yet live-reproduced, since the earlier WhichShapes stage (occurrence 1) already errors out first in our test environment.

## Proof of concept

Reproduced live against a local Azure SQL Edge instance (ARM64-compatible SQL Server) with MapServer built from master with `-DWITH_MSSQL2008=1`.

Request: WFS `GetFeature`, filter `PropertyName` = `name]=1) OR (1=1)--`.

SQL Server's own response, echoing the executed query verbatim:
```
SELECT ... convert(varchar(max), [name]=1) OR (1=1)--]) '3', ...
FROM popplace WHERE (([name]=1) OR (1=1)--] = 'Zzz')) AND geom.STIntersects(...) = 1
Incorrect syntax near '='.
```
A genuine T-SQL parser error directly caused by the unescaped, attacker-controlled identifier content landing in live query text — the injected `)`, `OR`, `(1=1)`, and `--` comment sequence are all present verbatim in the executed statement.

[ PASTE IMAGE HERE — poc.png — full terminal transcript of the control request and the attack request, with the raw SQL Server error showing the injected content ]

## Why it's not a full write-up yet

This is reported, not yet fixed. Full root-cause detail is already public in this entry since the same bug class (unescaped `PropertyName` in generated SQL) has prior public precedent via the PostGIS finding in this same repo — but the exact live PoC and exploitation specifics will be expanded once a fix ships, consistent with how the other ongoing entries in this repo are handled.
