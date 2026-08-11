# Addendum 005 — Sourcing Order Pixel Replica, Phase 4 (UpdateAuditDrawer)

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-11

## Ask

Continuation of the pixel-replica effort ([addendum-002](./addendum-002-sourcing-order-pixel-replica-phase-1.md)
→ [004](./addendum-004-create-order-drawer-phase-3.md)). Proceeding through the phases per
human's "go ahead, continue with the phases."

## Scope (Phase 4 of 7)

Source: `UpdateAuditDrawer.jsx` (1,695 lines) — opened from Screen 02's row status changes
(`drawerType === "updateInventory"`), props `nodeType="PURCHASE_ORDER"`, `nodeData`, `newStatus`,
`showPrices`, `setupData`. This file's exploration pass captured header/breadcrumb/product-table
structure in detail but did not read `DispatchQuantitySelectionModal` or `SourceAllocationModal`
in full — those two are approximated this phase and flagged in the outcome.

Reproduce as `screens/screen-05.html`:

- Header: title = target status (e.g. "Shipping"), subtitle "Purchase Order #{order_number} •
  Updating to: {status}".
- Workflow breadcrumb: filled green circles w/ check for completed stages, outline for pending,
  current stage highlighted; collapses to first/…/last-2 when there are more than 4 stages
  (built with 5 stages — Pending → Confirmed → Shipping → Partial Delivered → Delivered — to
  exercise the collapse).
- Product Verification: desktop table (Product / Expected / Input / Status / Unit Price / Total
  Value) and mobile compact card-row equivalent; input qty compared live against expected qty to
  set a per-row Verified/Mismatch badge.
- Action buttons opening: Dispatch Quantity Selection modal (per-item partial-dispatch qty) and
  Source Allocation modal (pick a source location per item) — both approximated (not read in
  full in the source pass).
- Discard Changes confirmation when closing with unsaved input.
- Footer: Cancel / Confirm & Update Status (disabled until every row is verified or explicitly
  overridden).

Seed data: reuse `purchaseOrders`/`sellers`; add `verifiedQty`-capable fields are handled purely
client-side (no seed schema change needed beyond what Phase 1 already has).

## Outcome

Built `screens/screen-05.html` (using seeded order PO-1039, "inprogress" → "Shipping"), wired
into `index.html` (screen list + 2 transition-map rows), and added `warehouseLocations` (4) to
`seed-data/seed.json` for the Source Allocation modal.

Reproduced: header (target-status title + "PO #{order} • Updating to: {status}" subtitle),
5-stage breadcrumb with done/current/pending circle states and first/…/last-2 collapse (kept
the current stage always visible in the collapsed set), toolbar actions opening Dispatch
Quantity Selection and Source Allocation modals, Product Verification as both a desktop table
(Product / Expected / Input / Status / Unit Price / Total Value) and a mobile compact card list,
live per-row status (Pending/Verified/Short/Excess) computed from Input vs Expected, a reviewed-
count footer gating "Confirm & Update Status" until every row has input, and a Discard Changes
confirm when closing with unsaved input.

Documented simplifications:

| Area | What source has | What was built | Why |
| --- | --- | --- | --- |
| `DispatchQuantitySelectionModal` | Not read in full in the source pass | Per-item qty form that writes straight into the Input column | Reasonable approximation of "select what's being dispatched"; revisit if the real modal's fields differ |
| `SourceAllocationModal` | Not read in full in the source pass | Per-item location `<select>` from a small seeded warehouse list | Same reasoning |
| Breadcrumb collapse algorithm | Summarized as "first/…/last-2 when >4 stages" | First stage + current stage's neighborhood + last 2 stages, ellipsis for the gap | Exact source algorithm wasn't captured verbatim in exploration |
| Unit Price / Total Value column | Presumably per-item pricing from order data | Approximated as the order total divided evenly across units (no per-item price field exists in seed `item_list`) | Seed data (Phase 1) didn't capture per-item unit price, only order-level `total`/`tax` |

Not yet accepted as a version (R6) — pending human review alongside Screens 02–04.
