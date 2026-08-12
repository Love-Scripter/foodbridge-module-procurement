# Addendum 022 — Purchase Forecast Banner: Line-by-Line Diff Against `PurchaseForecastBanner.jsx`

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-12

## Ask

"Match the purchase forecast banner with storefront-frontend" — no specific symptom given, so this
addendum is a full line-by-line diff of the desktop banner against
`components/purchase/PurchaseForecastBanner.jsx` rather than a single itemized fix.

## Fix

Found and fixed 8 real mismatches (addendum-016 got the general shape right but not these
details):

1. **Stat icons were swapped.** "Items to Order" was rendering the Package (box) icon and
   "Suggested Order Qty" was rendering the ShoppingBag icon — backwards vs. the source
   (`FiShoppingBag` on Items to Order, `FiPackage` on Suggested Order Qty).
2. **Icon circle too small.** Source is `w-14 h-14` (56px) with a 24px icon; ours was 44px/18px.
3. **Subtitle was fully bold+amber.** Source only colors/bolds the number
   (`<span className="font-semibold text-orange-600">`); "items running low" itself is regular
   weight, gray-600. Split into `.fc-count` (bold amber) + plain-weight gray text.
4. **"Order now to keep shelves full" hint** was 11px/gray-500; source is `text-xs`(12px)/gray-400.
5. **Divider** was a flat black-8%-opacity line; source is solid `border-orange-100`.
6. **Stat label/value styling**: labels were 700-weight/gray-500/10.5px; source is
   `font-semibold`(600)/gray-400/`text-[11px]`. Values were 800-weight/19px; source is
   `font-bold`(700)/`text-xl`(20px).
7. **"Qty to restock" column header** was sharing `.fc-col-label` (uppercase, 700-weight,
   letter-spacing) with "Top Items Low on Stock" — source gives it distinct, lighter styling
   (`text-[10px] font-medium`, no uppercase/tracking). Split into a new `.fc-qty-label` class.
8. **Item name/qty row text**: names were 13px/gray-800, source is `text-sm`(14px)/slate-700 →
   mapped to the existing `--slate-600` var. Qty was 13px/700-weight, source is
   `text-sm`(14px)/`font-semibold`(600).
9. **"View Forecast Details" button**: was 13px/600-weight; source is `text-sm`(14px)/
   `font-medium`(500).
10. **Outer banner padding**: was `18px 28px`; source is `py-5 sm:px-8` → `20px 32px`.

## Outcome

Verified: HTML tag balance, inline `<script>` parses, page serves 200 locally.
Not yet accepted as a version (R6) — pending human review.
