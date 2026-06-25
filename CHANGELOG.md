# CHANGELOG

All notable changes to TollwayConc will be documented here.
Format loosely follows keepachangelog.com — loosely, okay, don't @ me.

<!-- last updated by @rahulv on 2026-06-25 — TW-1183 finally closed god bless -->

---

## [2.7.4] - 2026-06-25

### Fixed
- Toll calculation rounding error on multi-axle vehicles (was off by ₹0.50 per segment, discovered by @prakashm during the Nagpur pilot — see TW-1183)
- Concession rate table not refreshing when user switches lane group mid-session (#TW-1179)
- `applyVehicleDiscount()` was silently returning 0 for vehicle class 4B — ek bhi test nahi tha is par, sorry team
- Edge case where ETC transponder ID with leading zeros got truncated in the DB write path (TW-1177, reported by Devika on June 18)
- Session token expiry not propagating correctly to the audit log — this was broken since 2.7.1 and nobody noticed??

### Added
- New concession tier: `GOVT_EXEMPT_HEAVY` — handles state transport buses flagged in the ministry feed
- Hindi locale strings for toll receipt PDF footer (partial — still missing 3 strings, tracked in TW-1190, will finish in .5)
- `validatePlateFormat()` now accepts new high-security plate regex (BH-series + old MH both work now, finally)
- Rate override warning banner when admin manually sets toll below floor — Fatima asked for this in the March review and I kept forgetting

### Changed
- Bumped minimum booth firmware version check to `v3.2.1` — anything below throws a hard warning now instead of just logging
- Cleaned up the `/api/v2/concession/apply` response envelope — was sending duplicate `status` field (redundant tha, hata diya)
- Internal: migrated `TollSessionStore` to use `java.time.Instant` instead of `Date` everywhere. Should have done this in 2.6. I know.

### Known Issues / Notes
- TW-1191 — plaza sync intermittently fails at ~03:00 IST, related to the NTP drift issue on older kiosks. Dmitri is looking at it
- `GOVT_EXEMPT_HEAVY` concession tier not yet tested against the Rajasthan state feed format (different column ordering — dekhna padega)

---

## [2.7.3] - 2026-05-30

### Fixed
- Crash on null vehicle class when RFID read returns partial packet (TW-1161)
- Concession % was being applied twice on return-journey passes — yeh bug teen hafte se tha, embarrassing

### Added
- Basic retry logic on plaza heartbeat endpoint (3 attempts, backoff 200ms)

---

## [2.7.2] - 2026-04-11

### Fixed
- Boot sequence race condition on Plaza Controller init (#TW-1144 — wasn't us, was the firmware, but we workaround'd it)
- Receipt timestamp wrong timezone (was UTC, needed IST — classic)

### Changed
- Log verbosity reduced in production config, was flooding Datadog

---

## [2.7.1] - 2026-03-03

### Added
- Bulk concession import from CSV (finally — CR-2291 open since November)
- Partial Hindi UI support (work in progress, don't ship to Rajasthan yet)

### Fixed
- Several null pointer issues in `VehicleClassResolver` that only appeared under high load
- TW-1102 — fee waiver flag not persisting across plaza handoff

---

## [2.7.0] - 2026-01-20

Initial release of the 2.7.x concession engine rewrite.
Breaking changes from 2.6.x — see migration guide in `/docs/migration_2.7.md`
(yes I need to actually write that doc, TODO)

---

<!-- yahan se neeche mat dekho, 2.6.x sab mess hai -->

## [2.6.9] - 2025-11-14
...legacy entries omitted for sanity...