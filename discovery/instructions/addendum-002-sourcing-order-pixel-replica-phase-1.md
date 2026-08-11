# Addendum 002 — Sourcing Order Pixel Replica, Phase 1 (Main Page)

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-11

## Ask

Human asked to reproduce an existing production module — `SourcingOrder.jsx` and its
submodules (`CreateOrderDrawer`, Purchase Demand Forecast, and others) from the sibling
`storefront-frontend` repo (`/home/brownbeard/Work/foodbridge/storefront-frontend/src/pages/SourcingOrder.jsx`)
as a **pixel-by-pixel** HTML discovery prototype for this module — not a redesign, an exact
visual copy, to seed discovery role-play and eventually the SSOTs.

Source module inventory (read in full before this addendum):

| Component | Lines | Role |
| --- | --- | --- |
| `SourcingOrder.jsx` | 1,112 | Main page: forecast banner, sticky filter toolbar, table/card list, pagination, drawer switchboard, mobile footer |
| `PurchaseForecastBanner.jsx` | 343 | "Purchase demand forecast" banner (mobile + desktop variants) |
| `PurchaseForecastDrawer.jsx` + `PurchaseForecastTable.jsx` | 62 + 632 | Forecast detail drawer opened from the banner |
| `PurchaseForecastSeeder.jsx` | 234 | Logic-only, no visible UI |
| `CreateOrderDrawer.jsx` | 4,832 | "Create Purchase Order" drawer — supplier gate, category sidebar, product table, cart, barcode scan, mobile panel |
| `MainDrawer.jsx` | 187 | Shared slide-over chrome used by every drawer |
| `SourcingTable.jsx` / `SourcingOrderCardList.jsx` | 576 / 482 | Desktop table body / mobile card list |
| `UpdateAuditDrawer.jsx` | 1,695 | Status/inventory update workflow drawer |
| `UpdatePaymentDrawer.jsx` | 743 | Supplier payment recording drawer |
| `RawMaterialReportDrawer.jsx` | 937 | Raw material requirement calculator |
| `SourcingOrderDrawer.jsx` | 474 | Legacy edit-order drawer |
| Small shared bits (`SelectOrderByStatus`, `NotFound`, `CustomPagination`, `RowActionsMenu`, `DisplayImage`, `TableLoading`, `AnimatedContent`) | ~600 combined | Reused across the above |

~12,000+ lines of source across 14 components. Confirmed with human: cover everything, but
split into phases — one addendum + one screen per phase, per R4. `CreateOrderDrawer`
(phase 3) is to be built with full visual states, JS-toggled (not just the primary
happy-path state).

## Phase breakdown (this addendum covers Phase 1 only; later phases get their own addenda)

| Phase | Screen | Covers |
| --- | --- | --- |
| **1 (this addendum)** | `screens/screen-02.html` | Main SourcingOrder page: forecast banner (closed/collapsed strip), sticky filter/toolbar, desktop table + mobile card list, pagination, mobile sticky footer |
| 2 | `screens/screen-03.html` | Purchase Forecast detail drawer (banner → "View Forecast Details") |
| 3 | `screens/screen-04.html` | CreateOrderDrawer — full visual states, JS-toggled |
| 4 | `screens/screen-05.html` | UpdateAuditDrawer |
| 5 | `screens/screen-06.html` | UpdatePaymentDrawer |
| 6 | `screens/screen-07.html` | RawMaterialReportDrawer |
| 7 | `screens/screen-08.html` | Legacy SourcingOrderDrawer (edit) |

## Phase 1 scope

Reproduce `SourcingOrder.jsx`'s page shell pixel-by-pixel as a standalone HTML file, sourced
directly from the read-through of the file (colors, spacing, breakpoints, copy, icons, all
carried over as closely as static HTML/CSS/vanilla JS allows — Tailwind utility values are
hand-translated into equivalent plain CSS since this repo has no Tailwind/build step, per R5):

- Sticky filter/toolbar: search input, mobile filters toggle, status select, date-range field
  w/ quick-range dropdown, "Raw Material Calculator" button, "Create Purchase Order" button.
- Purchase Forecast banner: desktop + mobile variants, populated state (a few items needing
  reorder) — "View Forecast Details" button is wired as a placeholder transition to Phase 2's
  screen (not yet built).
- Main content: desktop table (`SourcingTable` columns) with 5-6 sample orders mixing
  internal/external/department suppliers and mixed statuses (pending, inprogress, shipping,
  delivered, not accepted); mobile card list equivalent; toggled via a manual
  "view as mobile/desktop" affordance isn't in scope — real responsive breakpoints
  (`md:768px`) are replicated via CSS media queries so resizing the browser window switches
  layouts, matching the source.
- Pagination footer.
- Mobile sticky footer (Raw Material + Create buttons).
- "Create Purchase Order" button is wired as a placeholder transition to Phase 3's screen
  (not yet built).
- Out of scope for Phase 1: any drawer content itself (Create/Forecast/Audit/Payment/RawMaterial/legacy edit),
  document modals (`PODocumentModal`, `PurchaseOrderDocumentModal` — not read in the source
  pass either, flagged for a later phase if needed).

## Outcome

Built `screens/screen-02.html`, wired into `index.html` (screen list + 4 transition-map rows for
the drawer hand-offs), and extended `seed-data/seed.json` with `setupData`, `sellers` (5, mixing
internal/department/external), `purchaseOrders` (6, mixing all 6 statuses), and
`forecastRecommendations` (3 items).

Reproduced: sticky filter/toolbar (search, mobile filters toggle w/ badge, status select,
date-range field, "Raw Material Calculator" + "Create Purchase Order" buttons), forecast banner
(mobile collapsible + desktop variant, both populated), desktop table (6 columns incl. expandable
row, status pill, supplier chip by type, actions/documents dropdown) and its mobile card-list
equivalent via real `@media (min-width: 768px)` breakpoints (matches source's Tailwind `md`),
pagination, mobile sticky footer, and all 4 page states (loading/populated/empty-filtered/
empty-no-results) behind a dev-only role-play switcher.

Documented simplifications (flag if closer fidelity is wanted later):

| Area | What source has | What was built | Why |
| --- | --- | --- | --- |
| Date picker | `react-datepicker` w/ custom popper overrides | Hand-built single-month calendar dropdown, same documented colors (selected/in-range `#10b981`, keyboard `#d1fae5`/`#065f46`, header `#f9fafb`) | No React/date-picker library available in a build-step-free static file; colors and layout intent preserved |
| Row expand panel | `OrderFulfillmentMetadata` component (not read in the source pass — flagged, not opened) | Itemized product table (name/art no/brand/qty) | Reasonable approximation of "what's inside this order"; revisit if `OrderFulfillmentMetadata`'s actual layout matters |
| Row actions menu | Dynamic per-order document list (PO Doc/GRN/named OTHER docs, portal-rendered) | Static 3-item dropdown (PO Document / Add-Manage Invoices / Edit order) | Full per-document dynamic list needs `PODocumentModal`/`PurchaseOrderDocumentModal`, not read this pass |
| Icons | `lucide-react` + `react-icons/fi` (Feather) | Hand-drawn inline SVGs matching each icon's outline shape | No icon library available offline; shapes matched by eye from the icon names |
| "Create Purchase Order" / "View Forecast Details" / "Raw Material Calculator" / row "Edit" | Open a slide-over drawer in place | Navigate to `screen-04.html` / `screen-03.html` / `screen-07.html` / `screen-08.html` | Those screens don't exist yet (later phases); linked out per the discovery convention of standalone, linked screens |

Not yet built (later phases, per the breakdown above): Purchase Forecast detail drawer, CreateOrderDrawer,
UpdateAuditDrawer, UpdatePaymentDrawer, RawMaterialReportDrawer, legacy SourcingOrderDrawer, and the
`PODocumentModal`/`PurchaseOrderDocumentModal` document modals.

Not yet accepted as a version (R6) — pending human review of `screen-02.html` against the source.
