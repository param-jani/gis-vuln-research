# [No Credit] PostGIS — Find_Extent() SQLi

**Status: ⚪ Beaten-to-it — real bug, fixed independently before our report, no credit possible.**

Unescaped-identifier SQL injection in `Find_Extent()`. Reported, then on checking the actual fix-commit timeline against our own email timestamp, the fix (`fix/sec-066-20261127` / GT-888, credited to Aleksander Alekseev and Darafei Praliaskouski) had already merged 2–3 days before our report was sent. A polite withdrawal was sent to security@postgis.net rather than pursue a false credit claim.
