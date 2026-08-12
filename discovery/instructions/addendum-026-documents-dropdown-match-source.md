# Addendum 026 — Documents Dropdown: Match `RowActionsMenu`/`SourcingTable.jsx` Item Set

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-12

## Ask

Match the PO table's "Documents" dropdown contents/styling with the target's real
`documentActions` build-up in `SourcingTable.jsx` (rendered via `RowActionsMenu`).

## Fix

The dropdown was a static 2-item list ("PO Document" + "Add / Manage Invoices", both uncolored,
using a check-circle icon for the invoice item). The source builds this list conditionally per
row:

1. **PO Document** — always present (blue, `FiFileText` icon).
2. **Goods Received Receipt** — only once the order is delivered (emerald, `FiCheckCircle` icon).
3. **Add Invoice / Manage Invoices** — always present if there's a supplier
   (purple, `FiFileText` icon); highlighted (`bg-purple-50 font-semibold`) when the order is a
   delivered external order with no invoice on file yet.
4. **Add Document** — always present (gray, `FiPlus` icon) — was entirely missing from ours.

Added a `documentActionsFor(order, seller)` JS helper that reproduces this conditional list using
what our seed data actually has (`order.status === 'delivered'` as the delivered proxy, since we
have no audit-trail data to compute `isPurchaseOrderDelivered` for real; `isExternal(seller)` for
the supplier-type check). Added `.doc-blue` / `.doc-emerald` / `.doc-purple` / `.needs-attention`
classes (plus a missing `--blue-50` palette var) so each item's color/hover matches the source's
`colorClass` per action. Swapped the invoice item's icon from check-circle to file-text (source
uses `FiFileText` for it, not `FiCheckCircle` — that icon belongs to Goods Received Receipt) and
added the missing plus-icon SVG for "Add Document".

Label also corrected: was the invented "Add / Manage Invoices"; source is "Add Invoice" (or
"Manage Invoices" once documents exist, but our seed never has any, so it's always "Add Invoice").

## Outcome

Verified: HTML tag balance, inline `<script>` parses, page serves 200 locally.
Not yet accepted as a version (R6) — pending human review.
