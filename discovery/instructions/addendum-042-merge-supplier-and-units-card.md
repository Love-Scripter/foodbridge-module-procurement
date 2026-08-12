# Addendum 042 — Merge Supplier Card into Units/Financials Card; Wider Padding

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-12

## Ask

Screenshot of the actual current render (cache issue from the prior turn was resolved) showed
two specific problems against the reference:
1. The "Total Units" row needs more horizontal breathing room from the card's left/right edges.
2. The header+supplier card had visible **bottom rounding** it shouldn't have — it should connect
   directly into the Total Units section, not sit as its own separate rounded box.

## Fix

Addendum-041 split the sidebar into 4 separate floating cards based on a misread of gaps in an
earlier screenshot. This corrects that: merged the header+supplier `.cart-card` and the
Total-Units+financials `.cart-card` into **one** card — removed the closing/reopening `</div>
<div class="cart-card">` seam between the supplier row and the Total Units row, and added a
`border-top` on `.cart-units-card` so the two sections are still visually divided, just without a
gap or independent rounded corners. "Add Comment" and "Place Order" remain separate elements
below, unaffected.

Also widened `.cart-units-card`, `.cart-line-grid`, and `.cart-grand-row` horizontal padding from
20px to 24px (units row also got a gap bump, 12px→16px, between its icon block and the value) so
the content sits with clearer margin from the card edges, per the first point.

## Outcome

Verified: HTML tag balance, inline `<script>` parses, all `getElementById` targets resolve, page
serves 200 locally.
Not yet accepted as a version (R6) — pending human review.
