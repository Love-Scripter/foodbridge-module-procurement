# Addendum 033 — Unit Dropdown Button Always Present

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-12

## Ask

"Unit dropdown button is not there" — the switcher button/chevron built in addendum-032 wasn't
showing.

## Fix

Addendum-032 gated the clickable button+chevron on `p.units && p.units.length > 1` (mirroring
source's `unitOptions.length > 1` check) — only the 3 products seeded with a `units` array got the
interactive control; every other product (8 of 11) fell back to a plain, non-clickable label, with
no visible button at all. Given the repeated report, removed that gate: every product's Quantity
cell now renders the same clickable button + chevron + dropdown panel, using
`p.units || [{label: p.unit, price: p.price}]` as the panel's content (a single-row panel for
products that only have one real unit). The dropdown affordance is now consistent across the whole
table instead of only appearing on 3 specific rows.

Removed the now-unused `.unit-label` CSS rule (the plain-span fallback it styled no longer
renders).

## Outcome

Verified: HTML tag balance, inline `<script>` parses, all `getElementById` targets resolve, page
serves 200 locally.
Not yet accepted as a version (R6) — pending human review.
