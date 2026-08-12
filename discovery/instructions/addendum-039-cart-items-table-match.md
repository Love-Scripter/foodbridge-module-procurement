# Addendum 039 — Cart Items Table: Match `CartItemDesktop.jsx`

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-12

## Ask

Match the Cart Items table styling against source's `CartItemDesktop.jsx` / `PriceEditor.jsx` /
`QuantityStepper.jsx`.

## Fix

- **Scroll region**: source wraps the table in its own `rounded-lg border max-h-[500px]
  overflow-x/y-auto` box with a `sticky top-0` header, while the tabs above stay pinned. Ours had
  the whole left column (tabs + table) scrolling together as one block. Added `.cart-table-wrap`
  as the table's own scroll/border container; `.cart-left` no longer scrolls itself.
- **Column widths**: source is a 12-col grid — Product 4/12, Price 2/12, Quantity 3/12, Total
  2/12, Action 1/12 (33.3/16.7/25/16.7/8.3%). Added matching `.col-*` width classes; Quantity and
  Action headers are center-aligned in source, ours were left-aligned throughout.
- **Header**: background was transparent with just a bottom border; source is `bg-gray-50`.
  Font 11.5px/700 → 12px/600 (`text-xs font-semibold`), padding `12px`→`12px 20px` (`px-5 py-3`).
- **Row hover**: source highlights `bg-gray-50` on hover; ours had none. Added.
- **Product cell**: image was 52px gray box; source is 56px, white background, bordered
  (`border-gray-200`). Name 14.5px→14px. **Brand line was missing entirely** — source shows
  brand between name and Art No (`text-xs gray-500`, `"-"` fallback); added it. Art No color
  fixed to gray-400 (was gray-500).
- **Price cell**: value was 600-weight unstyled color; source is `font-bold` (700) `text-gray-900`.
  Unit and tax were one merged 11px line (`{unit}<br>{tax}% incl. tax`); source renders them as two
  separate stacked lines (`block` each) — split them apart. (No edit button: source's own
  `canEdit = adminFlow && isAllowOrderPriceOverride` evaluates false for this sourcing flow since
  `adminFlow` is false, so the real component wouldn't show one here either — nothing to add.)
- **Quantity cell**: source shows the ordering unit as its own centered line *above* the stepper
  (independent of the price cell's own unit line — source genuinely repeats it in both places) —
  ours only had the unit down in the price cell. Added the label above the stepper. Stepper itself
  was tiny (28px buttons/28px input/12.5px font); source is `w-10 h-9` (40×36px) buttons and a
  36px/14px-font input. Resized.
- **Total cell**: was 700-weight with no explicit size (inherited 14px); source is
  `text-base font-bold` = 16px/700. Bumped.
- **Action cell**: trash icon was 15px, rose-500, no hit-target chrome; source is 20px (`w-5 h-5`),
  `text-red-600`, with `p-2 hover:bg-red-50 rounded-lg`. Fixed size/color, added the padded
  hover-background button, and centered the column (was left-aligned).

Applied the same product-cell/total-cell/column-alignment treatment to the Deleted Items table for
consistency, since it shares the same `.cart-table` styling (source's `DeletedItemsTab` wasn't
separately diffed — out of scope for this specific ask, which was the Cart Items table).

## Outcome

Verified: HTML tag balance, inline `<script>` parses, all `getElementById` targets resolve, page
serves 200 locally.
Not yet accepted as a version (R6) — pending human review.
