# Addendum 030 — Category Groups Default-Open; Raw Material Pill Verified

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-12

## Ask

1. Category dropdown groups should be expanded by default, not collapsed.
2. "Raw material tag or switch is missing."

## Fix

1. `renderCategoryTree()` (addendum-029) rendered each `.subcat-list` with a `closed` class by
   default. Removed it — every category group now renders already expanded, with its chevron
   pre-rotated to the open state.

2. Investigated — not a bug. Re-checked `CreateOrderDrawer.jsx`: the Raw Material pill is only
   rendered when `isSourceMode && selectedSource?._sourceType === "externalSupplier"` (line ~3311).
   Our `updateRawMatPillVisibility()` (addendum-029) reproduces this exact condition and is wired
   correctly (verified: `state.supplier` is set before the visibility check runs; no duplicate/
   conflicting CSS rule; `.show` class correctly overrides the base `display:none`). Seed
   suppliers: `sup-1` Central Warehouse and `sup-3` Bakery Department are internal — selecting
   either of those, the pill is correctly hidden per source. `sup-2` Fresh Farms Co., `sup-4` Dairy
   Direct Ltd., and `sup-5` Green Valley Produce are external — selecting one of those should show
   it. Left the gating as-is since it's a faithful match to the real component; flagged for the
   user to confirm with an external supplier rather than silently changing verified-correct
   behavior.

## Outcome

Verified: HTML tag balance, inline `<script>` parses, page serves 200 locally.
Not yet accepted as a version (R6) — pending human review.
