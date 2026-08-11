# Addendum 014 — Success Toast: Show-Only-On-Create, Auto-Hide at 2s

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-11

## Ask

Human reported the "Purchase order created" toast on Screen 04 was still always visible despite
addendum-012's bfcache guard, and asked explicitly: it should only appear when an order is
actually created, and hide itself after 2 seconds.

## What changed

Re-audited every success-toast flow (Screens 04, 05, 08 all have one; Screen 06 uses a different
inline-receipt pattern, unaffected). All three had the same structure: add `.show` on
confirm-click, `setTimeout(() => location.href = 'screen-02.html', ~1200-1400ms)` — hiding the
toast was implicit (page navigates away), never explicit.

Changed all three to:
- Explicitly `classList.remove('show')` inside the timeout callback, so hiding the toast is no
  longer just an implicit side effect of navigation — it's real, on its own.
- Timeout bumped to the requested 2000ms.
- `window.location.href` → `window.location.replace(...)`. This is the actual fix for the
  "always shown" symptom: `.replace()` swaps the current history entry instead of pushing a new
  one, so the browser's back button can never land back on the exact "toast visible" DOM state
  that a plain `.href` navigation would leave in history for bfcache to restore. Screen 04's
  `init()`/`pageshow` guards from addendum-012 are kept as defense-in-depth, and the same guards
  were added to Screens 05 and 08 (they didn't have them yet).

## Outcome

Verified: HTML balance and JS parse pass on all three files; all serve 200 from the local
server. Not yet accepted as a version (R6) — pending human confirmation this actually resolves
it, since the exact browser-level cause couldn't be directly observed in this environment (no
browser available here — fixes are based on code audit + the most likely explanation).
