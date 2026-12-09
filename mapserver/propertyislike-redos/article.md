# [Ongoing] MapServer — Catastrophic regex backtracking (ReDoS) via `PropertyIsLike` filters

**Status: ⏳ Ongoing — reported, not yet fixed/credited.**

**CWE-1333 (Inefficient Regular Expression Complexity) → CWE-400 (Uncontrolled Resource Consumption)**

## Summary

MapServer's WFS filter engine converts an OGC `PropertyIsLike` wildcard pattern into a real regular expression and hands it to the system's `regcomp()`/`regexec()` with no limit on pattern complexity. A pattern with many repeated wildcards followed by a non-matching suffix is the textbook catastrophic-backtracking shape.

Confirmed live: timing a single, ordinary, unauthenticated WFS `GetFeature` request while varying only the number of wildcard characters in the filter literal shows response time roughly doubling per additional wildcard character — from under a second to over 15 seconds (test timeout) in about 20 characters of attacker-controlled input.

## Why it's not a full write-up yet

Publishing a working reproduction for an unpatched DoS in server software that's deployed right now isn't a flex — it's handing an attack to anyone who reads it before the fix lands. This entry exists to establish "found and reported on this date," nothing more.

A full write-up — timing data, root cause, and reproduction steps — replaces this once a patch is merged.
