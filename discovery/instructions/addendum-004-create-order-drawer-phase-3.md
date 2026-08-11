# Addendum 004 — Sourcing Order Pixel Replica, Phase 3 (CreateOrderDrawer)

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-11

## Ask

Continuation of [addendum-002](./addendum-002-sourcing-order-pixel-replica-phase-1.md) /
[addendum-003](./addendum-003-purchase-forecast-drawer-phase-2.md). Human confirmed earlier
(before Phase 1 started) that `CreateOrderDrawer` should be built with "full visual states,
JS-toggled" fidelity, not just the primary happy-path state.

## Scope (Phase 3 of 7 — the largest single source file, 4,832 lines)

Source: `CreateOrderDrawer.jsx`, opened from Screen 02's "Create Purchase Order" button and
Screen 03's "Add to Purchase" button. Reproduced as `screens/screen-04.html`, same `MainDrawer`
chrome as Phase 2 (backdrop + right slide-over panel + red close button), full width (this
drawer doesn't use the 82% width — source's `large` prop isn't passed here, it's the natural
full-drawer size).

States/sections built, all JS-toggled from a single markup pass (not separate screens — these
are true in-page states of one component, matching the source):

| # | Section | Notes |
| - | ------- | ----- |
| 1 | Supplier gate overlay | "Select a Supplier" modal — search + list w/ type chip + phone; blocks the rest until a supplier is picked (`forceSupplierSelection` path, since this drawer can be entered from the Forecast drawer) |
| 2 | Header | "Create Purchase Order" + `ShoppingCart` icon |
| 3 | Top bar | Select Customer, Select Supplier (dropdown, searchable), Search Products (w/ barcode-scan button + "Add New Item" link); mobile catalogue-type chips (Finished Goods / Raw Material) + subcategory pills |
| 4 | Category sidebar (desktop) | "All Products" + category/subcategory tree, Raw Material toggle pill — filters the product table |
| 5 | Product table | image/name/art-no/policy badge, brand, price (view↔edit toggle), inventory price, qty input w/ unit + stock line, line total |
| 6 | Mobile product panel | Card-per-product equivalent of the table (approximating `MobileOrderProductPanel`, not read in the source pass) |
| 7 | Footer | Total Items / Round Off / Order Total, comment field (desktop), "Create Purchase Order" CTA w/ rose validation tooltip when no supplier selected |
| 8 | Add New Item modal | 2-choice screen (Finished Product / Raw Material) → simple add-item form |
| 9 | Add Supplier modal | Name / phone / type form |
| 10 | Quick Add Customer modal | Name / phone form |
| 11 | Barcode Scanner modal | Viewfinder chrome only — no real camera access in a static file |
| 12 | Policy Details modal | Warranty (blue) / Guarantee (emerald) themed info panel |
| 13 | Cart review modal | Line-item summary before final submit |

Seed data added: `productCatalogue` (10 products across 2 catalogue types × 2 categories ×
2 subcategories each) and `customers` (3). Suppliers reuse the `sellers` array from Phase 1.

Out of scope this phase (flagged, not read in the source pass): `DiscardChangesModal` veto
logic, `AILoader` animated states, `ThermalPrintModal`, ODT/PDF generation — these are backend-
adjacent or highly component-specific and don't change the visual layout being replicated.

## Outcome

Built `screens/screen-04.html` (the largest screen file in this effort), wired into
`index.html` (screen list + 2 transition-map rows), and extended `seed-data/seed.json` with
`customers` (3) and `productCatalogue` (11 products across `finishedGoods`/`rawMaterial` ×
2 categories × 2 subcategories each, with brand/price/inventoryPrice/stock/unit/policy fields).

Reproduced all 13 sections from the scope table: supplier gate (search + list + Cancel/Create
New Supplier, blocks the rest until picked), header, top bar (Select Customer / Select Supplier
searchable dropdowns each with an inline "add new" row, Search Products with barcode-scan
button and Add New Item link, mobile catalogue-type chips), category sidebar (raw-material
toggle switch + category/subcategory tree, drives a breadcrumb + filters the table), desktop
product table (image/name/art-no/policy badge → opens Policy Details modal, brand, price
view↔edit toggle, inventory price, qty input + unit + stock line, live line total), mobile
product-card equivalent, footer (Total Items / Round Off / Order Total computed live, comment
field shown once customer+supplier are both selected, CTA with rose validation tooltip when no
supplier), and all 6 secondary modals (Add New Item 2-choice→form, Add Supplier, Quick Add
Customer, Barcode Scanner, Policy Details, Cart Review→Confirm & Create→success banner).

State is fully interactive: selecting supplier/customer reveals the product grid, category/
subcategory clicks and the raw-material toggle filter the table, quantity edits recompute line
totals and footer stats live, price edits use the same view/edit/confirm/cancel pattern as the
source, and newly-created suppliers/customers/catalogue items (via the modals) are pushed into
the in-memory seed data and immediately selectable — matching the source's optimistic-update feel
without a real backend. Arriving via `screen-04.html?fromForecast=1` (Phase 2's "Add to
Purchase" link) pre-fills quantities for the forecasted items, mirroring
`handleUseForecastRecommendations`.

Documented simplifications:

| Area | What source has | What was built | Why |
| --- | --- | --- | --- |
| `MobileOrderProductPanel.jsx` | Dedicated ~30KB component, not read in the source pass | Card list approximating the desktop table's columns | Component wasn't opened during exploration; revisit if its actual layout differs meaningfully |
| Barcode scanner | Real camera + barcode decode (`BarcodeScannerModal`) | Chrome-accurate viewfinder with an animated scan line, no camera access | Static HTML file, no camera API wired |
| Unit dropdown | Real per-product alternate ordering units | Single-option select showing the seed unit | No alternate-unit data captured in the source pass |
| `DiscardChangesModal` veto | Warns before losing unsaved cart state on close | Close/backdrop navigates straight back | Flagged out of scope in the addendum's ask; no unsaved-state model needed for a disposable prototype |
| `ThermalPrintModal`, `AILoader`, PDF/ODT generation | Present in source | Not built | Backend-adjacent / doesn't change the visual layout being replicated |
| Cart review | Full `OrderCartModal` (large separate component, not read in full) | Simplified line-item list + total + Confirm & Create | Full component wasn't opened during exploration |

Not yet accepted as a version (R6) — pending human review alongside Screens 02–03.
