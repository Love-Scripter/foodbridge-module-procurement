# Addendum 041 — Summary Sidebar: Separate Floating Cards + Looser Spacing

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-12

## Ask

Fresh reference screenshot showed the summary sidebar as clearly separate floating white cards
with visible gaps between them (rounded corners visible at both top *and* bottom of the
header+supplier block, then a gap before the Total Units/financials block, another gap before
"Add Comment," another before "Place Order") — not the single continuous card addendum-040 built.
Also: line spacing inside the financials card was too tight.

## Fix

This reverses addendum-040's "merge into one continuous card" call — that was based on a literal
JSX reading (`OrderCartModal.jsx` does wrap everything in one outer div) but the actual rendered
result, per this screenshot, reads as visually separate cards. Went with the screenshot:

- `.cart-right` is now the panel background (`bg-gray-50`, rounded) with `gap: 16px` between four
  flex children:
  1. `.cart-card` — header ("Sales Orders Summary") + supplier row
  2. `.cart-card` — Total Units + Subtotal/Tax + Grand Total (this one does match
     `OrderSummaryFinancials.jsx`'s own self-contained `frameClass` — a real nested card in
     source, so this part was accurate)
  3. `.sidebar-card-row` — Add Comment (unchanged, already its own bordered card)
  4. `.btn-place-order` — standalone button
- Removed the supplier row's gray-tinted background (it's plain white in the reference, only the
  header bar above it is tinted) and its border-bottom (no longer needed now that it's the last
  element in its own card).
- Loosened internal spacing throughout the financials card to match the reference's visible
  breathing room: `.cart-units-card` padding 12px 16px → 18px 20px; `.cart-line-grid` row-gap
  10px→14px, padding 12px 16px→16px 20px; `.cart-grand-row` padding 12px 16px→18px 20px. Grand
  Total value bumped 18px→20px (reference shows it noticeably larger/more prominent than the
  Subtotal/Tax values). Divider style changed from dashed to a plain 1px solid `gray-100` line
  (closer to what a rendered dashed-at-1px border tends to look like at this scale, and matches
  the reference more closely than a visibly dashed line).
- Supplier name 14px→15px, "Sales Orders Summary" header 14px→15px — reference shows both a touch
  larger than the rest of the card's body text.

## Outcome

Verified: HTML tag balance, inline `<script>` parses, all `getElementById` targets resolve, page
serves 200 locally.
Not yet accepted as a version (R6) — pending human review.
