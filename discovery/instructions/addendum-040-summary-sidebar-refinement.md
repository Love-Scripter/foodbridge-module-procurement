# Addendum 040 — Summary Sidebar: Unified Card + Sizing Refinements

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-12

## Ask

Second pass on the cart review's summary/right side, re-diffed against
`OrderSummaryFinancials.jsx` / `CustomerInfo.jsx` for anything addendum-034 approximated rather
than matched exactly.

## Fix

- **Structural fix**: source wraps the header, supplier info, financials, comment card, *and* the
  Place Order button in **one continuous** `bg-white rounded-xl border shadow-md lg:sticky`
  card — sections are separated by internal `border-t` dividers, not independent floating boxes.
  Ours had the comment row and the Place Order button as separate elements below the summary card
  with their own margins, giving three visually distinct blocks instead of one. Merged them into
  a single `.cart-summary-card`, with the comment section and confirm button each in their own
  `border-top` sub-section — and made the whole card `position: sticky; top: 0` since source is
  `lg:sticky lg:top-0`.
- **Shadow**: was `shadow-sm`-equivalent; source is `shadow-md`. Fixed.
- **Supplier row padding**: was `16px 20px`; source is `px-6 py-4` (24px/16px) at the `lg`
  breakpoint. Fixed. Avatar initial font-size 15px→14px (`text-sm`); meta icon 11px→12px
  (`lg:w-3 h-3`).
- **Subtotal/Tax**: label and value were 13px; source's `labelSize`/`valueSize` resolve to
  `lg:text-sm` = 14px. Fixed both. Row gap 8px→10px (`lg:gap-y-2.5`).
- **Grand Total**: label 15px→16px (`lg:text-base`), value 17px→18px (`lg:text-lg`) — source's
  `totalLabelSize`/`totalValueSize` tokens.
- **"Add Comment" row**: padding 10px/12px→12px uniform (`lg:p-3`), icon 15px→16px
  (`lg:w-4 h-4`), label 13.5px→14px (`lg:text-sm`), trailing text 11.5px→12px (`lg:text-xs`).
- **Place Order button**: font-size 15px→16px (`text-base`), now sits in its own bordered-top
  section matching source's button wrapper instead of floating with a top margin.

## Outcome

Verified: HTML tag balance, inline `<script>` parses, all `getElementById` targets resolve, page
serves 200 locally.
Not yet accepted as a version (R6) — pending human review.
