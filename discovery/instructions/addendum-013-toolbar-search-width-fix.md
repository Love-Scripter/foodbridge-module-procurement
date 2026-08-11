# Addendum 013 — Toolbar Search Width Fix

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-11

## Ask

Human flagged (again) that Screen 02's toolbar still had a large dead gap between "Select date
range" and "Create Purchase Order" on a wide viewport, despite the search-box width change in
addendum-011.

## Root cause

`.search-box` was `flex: 1` (correct, should grow to fill the row) but also had
`max-width: 460px` capping that growth. On any viewport wider than
`460 + 176 (status) + 272 (date) + ~180 (button) + gaps ≈ 1120px`, the search box hit its cap and
the remaining space had nowhere to go — it just sat as a gap before the button, since nothing
else in the row was set to consume it.

## Fix

Removed the `max-width: 460px` cap from `.search-box` (kept `min-width: 260px`) so it actually
absorbs all remaining row space as intended. Also added `margin-left: auto; flex-shrink: 0;` to
`.btn-create` as a second, independent guarantee that it stays pinned to the right edge
regardless of how the rest of the row lays out.

## Outcome

Verified: HTML balance and JS parse both pass on `screen-02.html`; served 200 from the local
server. Not yet accepted as a version (R6) — pending human review.
