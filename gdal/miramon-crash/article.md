# [Credit] One Negative Number in a Side File Takes Down GDAL — A Crash in the MiraMon Raster Driver

*How an unchecked category index in a companion DBF file turns "open this image" into an uncaught C++ exception, and how it got fixed and credited within 48 hours.*

## Background: the side-file problem

GDAL is the library almost every piece of open-source GIS software uses to read and write raster and vector data — QGIS, PostGIS's raster support, GeoServer, MapServer, all of it sits on top of GDAL for file I/O. It supports an enormous number of formats, and a lot of those formats aren't a single file — they're a main file plus one or more companion files that carry metadata the main format doesn't have room for.

MiraMon is one of those. A MiraMon raster image (`.img`) comes with a `.rel` file describing it, which can in turn reference a `.dbf` file holding a Raster Attribute Table (RAT) — essentially a lookup table mapping each pixel category value to a human-readable label, like "1 = forest, 2 = water, 3 = urban."

Building that lookup table means reading a number out of the DBF file and trusting it.

## The bug

`MMRRasterBand::CreateRATFromDBF()` in `frmts/miramon/miramon_rasterband.cpp` reads each category's index field like this:

```
int nCatField;
sscanf(osCatField, "%d", &nCatField);           // no range check
m_poDefaultRAT->SetRowCount(nCatField + 1);
m_poDefaultRAT->SetValue(nCatField, 0, osCatField.c_str());
```

`sscanf` only tells you whether a number was parsed — not whether it's a sane one. Nothing here checks that `nCatField` is non-negative or below some reasonable ceiling before it's handed to `SetRowCount()`.

Follow that call into `gcore/gdal_rat.cpp`:

```
GDALDefaultRasterAttributeTable::SetRowCount(int nNewCount) {
    ...
    oField.anValues.resize(nNewCount);   // nNewCount implicitly -> huge size_t
}
```

A large negative `nCatField` becomes an enormous unsigned value the instant it's passed to `std::vector::resize()`. That throws `std::length_error` — and nothing in the call chain between here and the top-level `gdalinfo` catches it. An uncaught C++ exception in a C library's call path doesn't produce a clean error message. It takes down the whole process.

## Reproducing it — using GDAL's own test data

No hand-built malicious file was needed for this one. GDAL ships its own MiraMon regression-test fixture (`autotest/gdrivers/data/miramon/rat_or_ct/uinteger_imageI.rel`, linked to a companion `RAT.dbf`). The reproduction:

**Step 1 — confirm the baseline.** The unmodified fixture opens cleanly and prints its attribute table normally.

**Step 2 — patch `RAT.dbf` directly.** Widen the `VALUE` field from 1 byte to 11, and set the first record's value to `-999999999`. This is the kind of change that happens accidentally all the time — a corrupted file, a buggy upstream tool, a truncated transfer.

**Step 3 — open the same `.rel` file again.**

[ PASTE IMAGE HERE — crash_terminal.png — terminal transcript: baseline gdalinfo run prints the raster attribute table cleanly; after patching one DBF field to an out-of-range value, the next run ends in "Unexpected exception: vector" and exit code 255 ]

Diffing the two runs byte-for-byte shows the only difference is where the `<GDALRasterAttributeTable>` section would normally print — it's replaced by the crash. Nothing else about the file or the request changed. One out-of-range integer in a side file, and the entire GDAL-based application exits non-zero instead of reporting "invalid attribute table."

## Why this matters in practice

This isn't a contrived edge case. Any application that opens an untrusted or merely unreliable MiraMon raster — a shared file, a web service that runs `gdalinfo`/`GDALOpen` against user uploads, an automated pipeline ingesting third-party data — can be crashed by a single malformed value in a file most people never look at directly, because it's "just metadata." A crash is a crash whether it's malicious or accidental, and in a server context, a crash is a denial of service.

## The fix — same day

This one moved fast. The issue was filed publicly (GDAL treats all security-adjacent bugs through its normal public issue tracker — there's no private channel, by design, per their `SECURITY.md`), and a fix landed the same day in PR #15607, "MiraMonRaster: validates a category before using it (fixes #15598)":

```
if (1 != sscanf(osCatField, "%d", &nCatField) ||
    nCatField < 0 ||
    nCatField >= 65536)  // Issue: param-jani 15598
{
    CPLError(CE_Failure, CPLE_AppDefined,
             "Invalid attribute table: \"%s\"", osDBFName.c_str());
    eErr = CE_Failure;
    break;
}
```

The category value is now range-checked before it's ever used to size anything — out-of-range input now produces a clean, catchable `CPLError`, not a process-ending exception. A second, duplicate unchecked re-parse further down in the same function was removed entirely while they were in there.

[ PASTE IMAGE HERE — fix_and_credit.png — GitHub PR #15607 diff: the sscanf call now range-checks nCatField before use, with an inline comment attributing the fix to the reported issue ]

The PR description reads: "Fixes issue 15598 found by param-jani where a category value was not validated before accepting it as valid." The reporter's GitHub handle is now a permanent `// Issue: param-jani 15598` comment sitting directly in GDAL's source tree — not a changelog line that'll scroll out of view in a year, part of the code itself.

## Severity, honestly

This is reported and treated as exactly what it is: a crash, not memory corruption. Before calling it "just a DoS," the natural follow-up question was checked directly in the code: does `SetRowCount()` ever leave the RAT's internal row count out of sync with what's actually allocated, in a way that could turn this into a worse, exploitable memory-safety bug? Tracing through `SetRowCount()` shows the row count is only updated after every field's `resize()` call succeeds — so a mid-loop exception can't leave a mismatch between the advertised size and the real allocation. That rules out the classic resize/index-mismatch pattern that would escalate a crash into something scarier. It's reported as a crash because that's what it provably is, not inflated into more.

No CVSS was claimed for this one — GDAL doesn't run a CVE program itself, and a denial-of-service via file parsing, with no path to memory corruption, sits at the low-to-moderate end regardless of whether a CVE number ever gets attached to it.

## Takeaway

The interesting part of this bug isn't the missing bounds check by itself — missing bounds checks are everywhere. It's where it was: not in the main raster file people think about validating, but in a side file that exists purely to hold human-readable labels. "This is just metadata" is exactly the reasoning that lets a one-line validation gap survive in a mature, widely-used library. The fix is one line. Finding it meant reading the companion-file parsing path as carefully as the primary format parser — because to the C++ runtime, there's no such thing as "just metadata."
