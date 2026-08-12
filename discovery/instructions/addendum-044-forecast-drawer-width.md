# Addendum 044 — Purchase Forecast Drawer Width Matches Source

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-12

## Ask

Match Screen 03 (Purchase Forecast Drawer)'s width against source.

## Fix

Checked `PurchaseForecastBanner.jsx`'s `<MainDrawer large={true} isOpen={...} onClose={...}>` —
same pattern already confirmed for CreateOrderDrawer (addendum-027): `large` is passed but
`MainDrawer.jsx`'s width formula never references it (`widthProp || (XXlarge ? "85%" : "82%")`),
and neither `XXlarge` nor `width` is passed here either, so the real width is a flat **82%**, no
max-width cap.

Screen 03's `.drawer` already had the correct `82%` at the `min-width: 576px` breakpoint, but also
carried a `max-width: 1180px` cap that doesn't exist in the source. Removed it — matches
CreateOrderDrawer's drawer now having the same un-capped `82%` treatment.

## Outcome

Verified: HTML tag balance, page serves 200 locally.
Not yet accepted as a version (R6) — pending human review.
