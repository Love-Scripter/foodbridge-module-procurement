# Addendum 021 — PO Table Amount Column: Remove Tax Tag, Match Font Weight/Size

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-12

## Ask

Two corrections to Screen 02's Amount column, targeting ≥95% match with `SourcingOrder.jsx` /
`SourcingTable.jsx`:
1. Remove the "incl. tax" line shown under the amount value.
2. Check the target's actual font-size/boldness for the amount value and match it.

## Fix

- Removed the `.amount-tax` div (`incl. tax ${currency(order.tax)}`) from the PO row render, and
  the now-unused `.amount-tax` CSS rule.
- Checked `SourcingTable.jsx`'s Order Amount cell: `text-sm font-semibold text-slate-900` (14px /
  600). Our `.amount-value` had no explicit `font-size` (inherited the table's 13px base) — added
  `font-size: 14px` so it now matches the target exactly; `font-weight: 600` already matched.

## Outcome

Verified: HTML tag balance, inline `<script>` parses, page serves 200 locally.
Not yet accepted as a version (R6) — pending human review.
