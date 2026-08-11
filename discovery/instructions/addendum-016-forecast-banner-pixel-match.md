# Addendum 016 — Purchase Forecast Banner Pixel Match

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-11

## Ask

Human sent a reference screenshot of the desktop Purchase Forecast banner showing the real
version is far more colorful/bold, and the numbers are laid out differently than the build.

## What was wrong

- Subtitle said "Based on last 30 days demand" (gray) instead of "{N} items running low" in
  bold amber, and was missing a third line ("Order now to keep shelves full").
- "Items to Order" / "Suggested Order Qty" blocks had the **number first, label below** — target
  has **label above, number below**, and the number needs to be bold amber (~19px/800), not
  gray-900.
- "Suggested Order Qty" showed a bare number ("175") — target shows the unit appended
  ("175 units").
- The "top items" list mixed name + qty into one merged row per item. Target splits this into
  two parallel columns: item names (with severity dot) under a "Top Items Low on Stock" label on
  the left, and their quantities under a separate "Qty to restock" label on the right, row-aligned.
- Icon boxes for the two stat blocks were bare icons with no colored background; target has them
  in a small rounded-square orange chip, matching the main icon circle's family.

## Fix

Rebuilt the whole desktop banner: renamed `.section`/`.headline`/`.headline-sub`/`.icon-lg` to
purpose-named classes (`.fc-icon-block`, `.fc-stat-block`, `.fc-stat-label`/`.fc-stat-value`,
`.fc-stat-icon`, `.fc-items-col`/`.fc-qty-col`), swapped label/number order, colored the numbers
amber-600 and bold (800), added the "{N} items running low" + "Order now to keep shelves full"
copy, added the "! " badge dot on the icon circle, and split the item list into the two
side-by-side columns (`forecastNamesDesktop` / `forecastQtysDesktop`) rendered from the same
`forecastRows()` data, row-matched by array index. Removed the now-dead `.forecast-item-row`
CSS rule.

## Outcome

Verified: HTML balance, all `getElementById` targets resolve, JS parses, page serves 200.
Not yet accepted as a version (R6) — pending human review.
