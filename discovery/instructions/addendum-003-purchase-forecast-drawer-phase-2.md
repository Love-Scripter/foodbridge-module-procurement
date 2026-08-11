# Addendum 003 — Sourcing Order Pixel Replica, Phase 2 (Purchase Forecast Drawer)

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-11

## Ask

Continuation of the pixel-replica effort started in
[addendum-002](./addendum-002-sourcing-order-pixel-replica-phase-1.md). Human confirmed
"go ahead, continue with the phases" — proceeding through the remaining 6 phases without
further check-ins, each still logged as its own addendum per R4.

## Scope (Phase 2 of 7)

Source: `PurchaseForecastDrawer.jsx` (62 lines, chrome) + `PurchaseForecastTable.jsx`
(632 lines, the actual widget) — opened from Screen 02's "View Forecast Details" button.

Reproduce as `screens/screen-03.html`, presented as an opened `MainDrawer` (right-aligned
82%-wide panel over a dimmed backdrop, matching the source's slide-over chrome, since
discovery screens are standalone-openable and drawers aren't separate routes in the real app):

- `MainDrawer` chrome: dimmed backdrop, right panel, red circular close button (`FiX`) top-right.
- Header: emerald icon box (`FiTrendingUp`) + "Purchase Forecast" title, `bg-slate-50` bottom-border.
- Search bar (`FiSearch`) + category multi-select filter.
- "Needs Restocking (N)" amber pill badge.
- Desktop table (checkbox / Product+sku+category chip / Demand(30d) / Current Stock / Gap /
  editable Recommended Qty / row Add button) — grid columns per the documented
  `24px minmax(0,2.4fr) minmax(0,1.2fr) minmax(0,1.2fr) minmax(0,0.9fr) minmax(0,1.3fr) 80px`.
- Mobile cards (checkbox, product row, 3-col stat grid, qty stepper, Add button).
- Sticky footer bar: "N selected · X units · opens a new purchase order" + "Add to Purchase (N)".
- Loading (3 skeletons) / Error (`FiPackage` + Refresh) / Empty ("All products are
  sufficiently stocked.") states, dev-role-play-switchable like Phase 1.
- "Add to Purchase (N)" links forward to `screen-04.html` (Phase 3, built next in this same
  session) — mirrors the real `handleUseForecastRecommendations` → opens CreateOrderDrawer flow.
- Close button returns to `screen-02.html`.

## Outcome

Built `screens/screen-03.html`, wired into `index.html` (screen list + 2 transition-map rows),
and extended `seed-data/seed.json`'s `forecastRecommendations` from 3 to 6 rows (added `sku`
and `supplier` fields, spread across 5 categories) so search/category-filter had something
real to exercise.

Reproduced: `MainDrawer` chrome (dimmed backdrop, right slide-over panel at 82% width ≥576px /
100% below, red circular close button), header (emerald icon box + title + subtitle), search +
category-checkbox filter bar, "Needs Restocking (N)" badge, desktop grid-column table (checkbox /
product+sku+category chip / demand / current stock / gap / editable qty / per-row add button),
mobile card equivalent (checkbox, stat grid, qty stepper, add button), sticky footer
("N selected · X units · opens a new purchase order" + disabled-until-selected "Add to Purchase
(N)" button), and all 4 states (loading/error/empty/populated) behind the same dev-role-play
switcher pattern as Phase 1.

Documented simplifications:

| Area | What source has | What was built | Why |
| --- | --- | --- | --- |
| Category filter | `react-select` multi-select | Checkbox dropdown menu | No react-select available offline; same filtering behavior |
| Product image | `DisplayImage` (loads real URL, fallback + skeleton + lightbox) | Static placeholder icon box | No real product images/URLs to load in a static prototype |
| Drawer close-guard | rc-drawer w/ Escape key + browser-back history guard, `DiscardChangesModal` veto if a qty was edited | Plain close button + backdrop click, no veto | No unsaved-changes concept needed for a read-then-forward flow; flag if edits should warn before losing them |

Selecting rows and clicking "Add to Purchase (N)" links to `screen-04.html?fromForecast=1` —
mirrors the real `handleUseForecastRecommendations` → opens CreateOrderDrawer flow. Screen 04
doesn't exist yet; built next (Phase 3, same session).

Not yet accepted as a version (R6) — pending human review alongside Screen 02.
