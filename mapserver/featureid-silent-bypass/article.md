# [Ongoing] MapServer — WFS FEATUREID/RESOURCEID Constraint Silently Ignored When Feature-ID Metadata Is Not Configured

**Status: ⏳ Ongoing — reported, not yet fixed/credited.**

**CWE-284 (Improper Access Control) / CWE-20 (Improper Input Validation)**

## Summary

A WFS `GetFeature` request that specifies a `FEATUREID`/`RESOURCEID` should restrict results to the matching feature(s) — including returning nothing when the requested id doesn't exist. On any layer where the mapfile does not configure `gml_featureid`/`ows_featureid` metadata (a common, unremarkable configuration), MapServer silently drops the constraint entirely instead of enforcing it or raising an error, returning the layer's normal feature set as if no `FEATUREID` had been supplied at all.

Confirmed live against an unmodified, existing MapServer test fixture with no feature-id metadata configured: requesting a deliberately nonexistent `FEATUREID` returned real, unrelated features instead of an empty result.

Different bug from the sibling finding above (value injection) — this one is a fail-open missing-enforcement issue, not an injection, and triggers under the opposite configuration condition.

## Why it's not a full write-up yet

Reported, not yet fixed. A full write-up — reproduction steps and suggested fix — replaces this once a patch is merged.
