# [Ongoing] MapServer — FEATUREID/RESOURCEID Value Injection in the Common (Non-SQL) Expression Builder

**Status: ⏳ Ongoing — reported, not yet fixed/credited.**

**CWE-74 / CWE-943 (Improper Neutralization leading to query/filter-logic injection)**

## Summary

For WFS layers backed by a non-SQL connection type (shapefile, OGR, and other drivers using MapServer's own native "common expression" filter translator), the `FEATUREID`/`RESOURCEID` value from an incoming WFS `GetFeature` request is concatenated into a quoted comparison in MapServer's internal expression language with no escaping. The layer's configured feature-id *attribute name* is correctly escaped — only the attacker-controlled *value* is not.

Confirmed live: a crafted `FEATUREID` value breaks out of the quoted comparison and turns the filter into an always-true match, returning real features that have nothing to do with the requested id.

This is a different bug, in a different code branch, from the sibling finding below (silent constraint bypass) — this one fires when feature-id metadata *is* configured; that one fires when it *isn't*.

## Why it's not a full write-up yet

Reported, not yet fixed. A full write-up — exact payload, root cause, and reproduction steps — replaces this once a patch is merged.
