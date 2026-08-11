# Addendum 019 — Supplier Management: Import UI, Toolbar Container, Drawer Width

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-11

## Ask

Three corrections to Screen 09 from a fresh reference screenshot:
1. Import should be a small dropdown popover under the button ("Select Your Suppliers File"
   dashed upload button + "Download Sample File" link), not a centered modal.
2. The search+filter row shouldn't sit inside a bordered/shadowed white card — it sits directly
   on the page background in the reference.
3. Add/Edit Supplier drawer should be wider, and its Cancel/Submit footer buttons should be
   equal width (was a fixed 160px Cancel next to a flex:1 Submit).

## Fix

1. Replaced the `#importModal` centered modal with an `.import-dropdown` positioned absolutely
   under the Import button (`.import-wrap` wrapper, toggle-on-click, closes on outside click).
   Contains a dashed-border green "Select Your Suppliers File" button (opens a hidden file
   input) and a "Download Sample File" row that generates and downloads a real sample CSV.
2. `.sm-toolbar-row2` lost its `background`/`border`/`box-shadow`/`padding` — now a bare flex
   row; the search input and type-select keep their own individual borders/backgrounds.
3. `.sd-drawer` width 88%/1100px → 94%/1400px. `.sd-cancel` changed from `flex: 0 0 160px` to
   `flex: 1`, matching `.sd-submit`'s existing `flex: 1` — now an even 50/50 split.

## Outcome

Verified: HTML balance, all `getElementById` targets resolve, JS parses, page serves 200.
Not yet accepted as a version (R6) — pending human review.
