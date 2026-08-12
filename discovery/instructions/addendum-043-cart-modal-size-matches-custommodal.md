# Addendum 043 — Cart Modal Width/Height Matches `CustomModal.jsx` Literally

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-12

## Ask

Match the cart modal's width/height directly against
`/home/brownbeard/Work/foodbridge/storefront-frontend/src/components/order/OrderCartModal.jsx`
(which renders via `<CustomModal size="other" hideCloseButton>`).

## Fix

Read `CustomModal.jsx`'s `size="other"` variant exactly:
- `sizeClasses.other = "w-[98.5%] md:min-h-[65vh]"` — 98.5% width, no max-width cap, min-height
  65vh at desktop.
- `heightClass` for `"other"` = `"h-full max-h-[100vh] md:h-auto md:max-h-[88vh]"` — at desktop,
  height is `auto` (sizes to content) capped at `max-height: 88vh`.

Changed `.modal-card.cart-wide` from `width:94%; max-width:1680px` to `width:98.5%;
max-width:none`, keeping `min-height:65vh; max-height:88vh` (already correct).

Earlier addenda (035–038) had chased this same 98.5% value and backed off it because it looked too
wide — that confusion is resolved now: the modal was, at the time, still `position:fixed` and
centered on the **full browser viewport** rather than the drawer, so 98.5% of the viewport really
was too wide relative to the drawer. Addendum-038 fixed the actual bug (scoped the modal to
`.drawer` via `position:absolute`, with `.drawer` as the containing block). With that fix in
place, 98.5% now correctly resolves against the *drawer's* own box — which is what
`CustomModal.jsx` produces in the real app too, since the drawer content and the modal both render
within the same fixed-position browser viewport there. This addendum just restores the literal
source value now that the actual containing-block bug is gone.

## Outcome

Verified: HTML tag balance, page serves 200 locally.
Not yet accepted as a version (R6) — pending human review.
