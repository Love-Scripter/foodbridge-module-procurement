# Addendum 024 — PO Table: Date/Invoice-Pending Line Alignment Fix

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-12

## Ask

Screenshot showed the date/time line and "Invoice Upload Pending" line under the PO number
misaligned — not lining up under the "PO-1042" text above them.

## Fix

Addendum 023 added `padding-left: 34px` to `.po-date-line`/`.invoice-pending-link`, copying the
source's `pl-10` — but that value only makes sense in the source's DOM, where those lines are
siblings of the whole first row (button + number). In our markup they're already nested inside
the same wrapper `<div>` as `.po-number-line`, which itself sits flush after the expand button via
flexbox — so the extra padding was pushing them out of alignment instead of into it. Removed the
`padding-left` from both rules; they now inherit the wrapper's left edge and line up under the PO
number automatically.

Also fixed a related bug the screenshot didn't call out but the same lines have: `.invoice-pending
-link .dot` had no `border-radius`, so it should render as a square. Added `border-radius: 999px`
and `flex-shrink: 0`.

## Outcome

Verified: page serves 200 locally.
Not yet accepted as a version (R6) — pending human review.
