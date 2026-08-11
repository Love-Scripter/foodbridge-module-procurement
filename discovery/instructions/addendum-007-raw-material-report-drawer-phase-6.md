# Addendum 007 — Sourcing Order Pixel Replica, Phase 6 (RawMaterialReportDrawer)

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-11

## Ask

Continuation of the pixel-replica effort ([addendum-002](./addendum-002-sourcing-order-pixel-replica-phase-1.md)
→ [006](./addendum-006-update-payment-drawer-phase-5.md)). Proceeding per human's "go ahead,
continue with the phases."

## Scope (Phase 6 of 7)

Source: `RawMaterialReportDrawer.jsx` (937 lines), opened from Screen 02's "Raw Material
Calculator" button (`drawerType === "rawMaterialReport"`). `RawMaterialReportView` (the actual
report table renderer) wasn't read in depth during the source exploration pass — its layout is
approximated this phase from the general pattern established by `PurchaseForecastTable` in
Phase 2, and flagged in the outcome.

Reproduce as `screens/screen-07.html`:

- Header: blue `FlaskConical` icon box; title toggles "Raw Material Requirement Calculator"
  (before generating) → "Raw Material Requirement Report" (after).
- Mode tabs: "By Products" (`Package` icon) / "By Orders" (`ShoppingCart` icon), each with an
  emerald count badge, active tab has `border-b-2 border-emerald-500`.
- "By Products" tab: multi-select of finished-goods products.
- "By Orders" tab: search input (w/ clear) + catalogue multi-select filter, list of purchase
  orders to select from.
- "Generate Report" action → loading overlay (spinner) → report table (raw material / required
  qty / current stock / shortfall), computed from a synthetic bill-of-materials added to seed
  data (no real BOM existed in the source pass's captured data).

Seed data added: `billOfMaterials` — maps a handful of finished-goods `productCatalogue` items
to `rawMaterial` `productCatalogue` items with a qty-per-unit multiplier, so the calculator has
something real to aggregate.

## Outcome

Built `screens/screen-07.html`, wired into `index.html` (screen list + 1 new transition-map
row — the "Raw Material Calculator" outbound row already existed from Phase 1), and added
`billOfMaterials` to `seed-data/seed.json` (5 finished-goods products mapped to their raw
material components with qty-per-unit).

Reproduced: header (blue `FlaskConical` icon, title toggles Calculator → Report), "By Products"
/ "By Orders" tabs with live emerald count badges and underline active state, By Products
checkbox+qty selection list, By Orders search + catalogue multi-select filter + checkbox list,
"Generate Report" → loading spinner overlay (700ms) → report table (Raw Material / Required Qty
/ Current Stock / Shortfall) computed by walking the BOM for selected products or for products
found inside selected orders' `item_list` (matched by `articleNumber`), and a "Back to
selection" control that returns to the tabs.

Documented simplification: `RawMaterialReportView` wasn't read in depth during the source
exploration pass (only referenced by name) — its table layout here follows the same visual
pattern as `PurchaseForecastTable` (Phase 2) rather than a verified 1:1 copy. Flag for a closer
pass if the real report view differs materially (e.g. grouping, per-order breakdown).

Not yet accepted as a version (R6) — pending human review alongside Screens 02–06.
