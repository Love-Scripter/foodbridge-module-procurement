# Addendum 011 — Detailed Pixel Corrections, Batch 2

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-11

## Ask

Human supplied 10 real `storefront-frontend` screenshots (PO row expand as tabs, PO documents
list, plain status dropdown, toolbar, Purchase Forecast category dropdown, supplier-select
modal, the non-forecast Create-Purchase-Order empty state, Register Supplier form, Create Order
Drawer full view, and the Order Cart / Sales Orders Summary review screen) with itemized
corrections against Screens 02, 03, and 04.

| # | Screen | Correction |
| - | ------ | ---------- |
| 1 | 02 | Row expand becomes a **Details / Items tabbed panel** (warning banner, PO#/Status pill/supplier box/notes vs. a plain item list), not a single itemized table |
| 2 | 02 | Status dropdown in the table is **plain/bordered, no color fill** (color only appears in the Details tab's status pill) |
| 3 | 02 | Toolbar search field wider; Create Purchase Order confirmed at far right; **ambiguous** — instruction says "remove the raw material calculator" but the reference image still shows that button, so it was kept and this is flagged for confirmation rather than guessed away |
| 4 | 03 | Opening the category filter dropdown causes an unwanted **horizontal scrollbar** on the drawer |
| 5 | 03 | Row "+" Add button doesn't match the target's style |
| 6 | 03 | Clicking a row's "+" Add button should **immediately open CreateOrderDrawer** with just that item's recommended qty prefilled — not just toggle bulk checkbox selection |
| 7 | 04 | The forced "Select a Supplier" **modal gate** currently always shows on open; it should only show when arriving from the Forecast flow (`fromForecast`) — a normal "Create Purchase Order" open should show the inline dropdown + a "Select a Supplier First" empty state instead |
| 8 | 04 | "Create New Supplier" modal is far simpler than the real **"Register Supplier"** form (GST/Tax Information, Supplier Details, Address, Opening Balance sections) |
| 9 | 04 | Overall font sizes are smaller than the target |
| 10 | 04 | Footer comment field should sit **in the same row** as the stats + CTA button, not stacked above (this was also causing the CTA to overflow/get cut off at narrower widths) |
| 11 | 04 | Cart Review modal is far simpler than the real **two-column Order Cart** (Cart Items/Deleted Items tabs + product table w/ delete action on the left; Sales Orders Summary — supplier, Total Units card, Subtotal/Tax/Grand Total, comment, Place Order — on the right) |

## Outcome

All 11 items implemented and verified (HTML tag balance, `getElementById` targets resolve, JS
parses, `seed.json` valid, all screens serve 200).

**Screen 02:**
- Row expand rebuilt as Details/Items tabs. Details: amber "PO shared outside system" warning
  (external suppliers only — not department/internal), PO#/Status-pill/Order-Date 2-col grid,
  bordered supplier box, "Notes/Comments — No notes added." Items: bordered per-item rows. Added
  a matching "Invoice Upload Pending" link under the date for external-supplier rows in the main
  table too (source of the badge referenced in the screenshot).
- Status dropdown is now plain-bordered (no fill color), disabled/grayed for terminal statuses
  (delivered, not accepted). Color survives only as the new `.status-pill-badge` in the Details tab.
- Search box widened to `flex:1` (`min-width:260px; max-width:460px`) — Create Purchase Order
  now sits flush right as a side effect of the search field absorbing the row's slack space.

**Screen 03:**
- `.drawer-body` given `overflow-x: hidden` — the category dropdown no longer triggers a
  horizontal scrollbar (root cause: `overflow-y:auto` computes the paired x-axis to `auto` too
  per spec, and the absolutely-positioned dropdown was registering as scrollable content of that
  axis).
- Row "+" Add button restyled (32px, shadow) and **behavior changed**: it no longer toggles bulk
  checkbox-style selection — clicking it navigates straight to
  `screen-04.html?fromForecast=1&onlyItem=<articleNumber>`, prefilling just that item's qty.
  Checkbox + footer "Add to Purchase (N)" still handle bulk multi-item selection separately.

**Screen 04:**
- Supplier gate is `closed` by default now; only opens when `?fromForecast=1` is present and no
  supplier is set yet (mirrors source's `forceSupplierSelection`/`gateActive`). A normal "Create
  Purchase Order" open shows the inline dropdown + a new empty state (icon circle, bold "Select
  a Supplier First" heading, description line) instead.
- `preseedFromForecast()` now honors an `onlyItem` query param to seed just one product.
- "Create New Supplier" rebuilt as "Register Supplier": Tax Information (Regular/Exempt GST
  toggle, GST Number + non-functional Verify button), Supplier Details (Name*/Phone* required,
  Email/Code, Type), Address (Street, State, Pin Code), Opening Balance — section captions with
  divider rules matching the reference. Only name/phone/type actually feed the created seller
  record (matching what the rest of the app already consumes); the other fields are visual-only.
- General font-size increase (body 13.5→14.5px, product name 13.5→14.5px, search input, category
  rows, field labels, breadcrumb, etc.) to match the reference's less-dense feel.
- Footer rebuilt as a single flex row (comment field + 3 stat blocks + CTA), fixing both the
  visual mismatch and the CTA-button overflow/cutoff seen in the human's screenshot.
- Cart Review modal fully rebuilt as a two-column "Order Cart": left = Cart Items/Deleted Items
  pill tabs + product table (image/name/art-no, price+unit+tax meta, qty stepper, total, trash
  delete-to-"Deleted Items" action); right = Sales Orders Summary card (supplier avatar/name/
  phone, Total Units stat card, Subtotal/Tax/Grand Total — split from the tax-inclusive price
  using each product's `taxPercent`), comment input, full-width "Place Order" button. Deleting a
  cart-modal row zeroes its qty in the main product table too (kept in sync both ways).

Not yet accepted as a version (R6) — pending human review.
