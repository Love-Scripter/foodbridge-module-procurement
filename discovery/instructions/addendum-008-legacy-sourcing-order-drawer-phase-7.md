# Addendum 008 — Sourcing Order Pixel Replica, Phase 7 (legacy SourcingOrderDrawer)

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-11

## Ask

Final phase of the pixel-replica effort started in
[addendum-002](./addendum-002-sourcing-order-pixel-replica-phase-1.md). Continuation per
human's "go ahead, continue with the phases."

## Scope (Phase 7 of 7 — last phase)

Source: `SourcingOrderDrawer.jsx` (474 lines), the legacy "edit order" flow
(`drawerType === "editsourcingorder"`), opened from Screen 02's row "Edit order" action. Uses
seeded order PO-1040 (pending, Bakery Department, 1 item) as the edit target since a pending
order is the realistic case for editing before it's placed.

Reproduce as `screens/screen-08.html`:

- Header (`bg-gray-100` band): `FileSpreadsheet` icon, "Edit Order {order_number}" title,
  product-count subtitle.
- "Add Products" button opens a Product Selection modal (catalogue checkbox list → "Add
  Selected").
- Body (scrollable): the order's current item list — product / art no / editable qty / remove
  — or an empty state (`FiPackage` + "No products added yet.") if all items are removed.
- Fixed bottom action bar: Cancel (outline red) / "Place / Update Purchase Order" (shows a brief
  spinner then a success banner, matching the loading-spinner pattern from Phases 3-6).

This is the last of the 7 phases from [addendum-002](./addendum-002-sourcing-order-pixel-replica-phase-1.md)'s
breakdown table. Once this is built, all 8 screens (Screen 01 placeholder + Screens 02-08)
exist and are cross-linked from `index.html`'s transition map.

## Outcome

Built `screens/screen-08.html` (using seeded order PO-1040), wired into `index.html` (screen
list + 1 return transition-map row — the outbound "Edit order" row already existed from
Phase 1).

Reproduced: header (`bg-gray-100` band, `FileSpreadsheet` icon, "Edit Order {order_number}" +
live product-count subtitle), "Add Products" button opening a Product Selection modal
(catalogue checkbox list filtered to exclude items already on the order, "Add Selected"), the
scrollable item list (product/art-no/brand, editable qty, remove button) with a live-updating
empty state when all items are removed, and the fixed footer (outline-red Cancel /
green "Update Purchase Order" with a submit spinner → success banner → back to Screen 02).

No notable simplifications beyond the general pattern already documented in Phases 1-6 (hand-
drawn icons, no real backend). **This was the last of the 7 phases** — all 8 screens (Screen 01
placeholder + Screens 02-08) now exist, wired into `index.html`'s screen list and transition
map, each with its own addendum (002-008) documenting scope and outcome.

Not yet accepted as a version (R6) for any of the 7 phases — the whole set (Screens 02-08)
is pending human review before an R6 snapshot into `versions/v1/`.
