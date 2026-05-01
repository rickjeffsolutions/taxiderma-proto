# Changelog

All notable changes to TaxiDerma Protocol are noted here. I try to keep this up to date but no promises.

---

## [2.4.1] - 2026-04-22

- Hotfix for the CITES Appendix II auto-classifier that was intermittently flagging Appendix III specimens as restricted (#1337) — this only affected users with multi-jurisdiction shipments queued during the 2.4.0 migration window, but it was bad enough that I pushed this immediately
- Fixed the formaldehyde inventory threshold alerts not firing correctly when stock units were set to liters instead of gallons
- Minor fixes

---

## [2.4.0] - 2026-03-05

- Overhauled the permit document generation pipeline — audit packets now bundle the HS code, species common/scientific name cross-reference, and country-of-origin declaration into a single exportable PDF instead of three separate files (#892)
- Added support for the updated USFWS Form 3-200 series; previous form templates were still valid but I kept getting emails about this
- Improved species classification mismatch detection to catch discrepancies between the declared genus and the specimen's morphological category before the shipment record is finalized — this is the thing that would have saved you the lion mount, basically
- Performance improvements

---

## [2.3.2] - 2025-11-18

- Patched a rounding error in the chemical inventory module that was causing formaldehyde SDS quantity logs to drift over time on large catalogs (#441); stockrooms with 200+ entries were most affected
- The border-crossing pre-check flag now correctly distinguishes between live specimen permits and preserved specimen permits — these share a workflow step and apparently I introduced the confusion sometime around 2.2.0
- Minor fixes

---

## [2.3.0] - 2025-09-02

- Initial release of the Shipment Timeline view, which lets you see where a permit application is sitting across CITES Management Authority review, broker confirmation, and customs clearance in one place instead of checking three tabs
- Rewrote the species lookup index — search is noticeably faster on larger local databases and the Latin name fuzzy matching is much less embarrassing than it was
- Added a configurable alert threshold for CITES re-export certificate expiry windows; default is 30 days but some brokers apparently need 45 and I kept hearing about it (#512)