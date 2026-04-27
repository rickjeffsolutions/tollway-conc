# CHANGELOG

All notable changes to TollwayConc are documented here. I try to keep this up to date but sometimes things slip through.

---

## [2.4.1] - 2026-04-09

- Hotfix for the revenue-share milestone calculator producing wrong proration figures when a concession contract spans a fiscal year boundary — was off by one period, caught by a user who noticed their Q1 numbers didn't match (#1337)
- Fixed a crash in the regulatory filing calendar when a jurisdiction has no configured filing windows (edge case I forgot to handle, embarrassingly)
- Minor fixes

---

## [2.4.0] - 2026-03-14

- Added arbitration timeline gantt view with configurable early-warning thresholds — you can now set alerts at 30/60/90 days before a procedural deadline instead of just the hard cutoff (#892)
- Overhauled the PDF obligation extraction pipeline to handle contracts with non-standard clause numbering schemes; previously anything that didn't follow a dotted-decimal hierarchy would silently drop clauses, which is kind of the whole point of the app (#441)
- Maintenance KPI dashboard now supports multi-operator comparisons side by side — useful when you're managing a portfolio of concessions and want to spot which operator is consistently lagging on pavement condition scores
- Performance improvements

---

## [2.3.2] - 2026-01-28

- Patched an issue where penalty escalation clauses with tiered rate tables were being parsed as flat rates — the multiplier logic was just wrong, have no idea how long this was in production (#901)
- Alert notification digests now respect the user's configured timezone instead of always firing in UTC, which was causing people to miss morning briefings (#874)
- Minor fixes

---

## [2.2.0] - 2025-08-05

- First pass at automatic clause severity scoring — the extractor now tries to flag high-risk obligations (penalty exposure > configurable threshold, hard deadlines with no cure period) so they surface at the top of the dashboard instead of being buried
- Regulatory filing calendar got a proper iCal export; you can now subscribe to your filing deadlines directly from whatever calendar app you use rather than relying on in-app alerts alone
- Rewrote the contract ingestion queue to handle large PDFs without timing out — anything over ~200 pages was basically broken before, which is a problem because some of these concession agreements are absolute monsters
- Performance improvements