# Addendum 038 — Modals Scoped to the Drawer, Not the Viewport

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-12

## Ask

Screenshot of the current build showed the cart modal clearly extending past the drawer's own
left edge. "It is still out of the parent drawer" — this modal should be contained within the
drawer's bounds, not centered on the full browser viewport.

## Root Cause — Addendum 037 Misdiagnosed This

Addendum 037 concluded the viewport-centering was *correct* and only tuned width. That was wrong.
Re-reading the original ask: the correct behavior is the modal staying **within** the drawer, not
spilling past it. The `#addItemModal` / `#addSupplierModal` / `#policyModal` / `#cartModal`
markup was a DOM **sibling** of `.drawer` (rendered after its closing `</div>`), and
`.modal-backdrop` used `position: fixed; inset: 0` — which anchors to the browser viewport
regardless of DOM position, explaining why no amount of width tuning fixed it: the anchor point
itself was wrong, not the size.

## Fix

1. Moved all four modal blocks (`addItemModal`, `addSupplierModal`, `policyModal`, `cartModal`)
   to be DOM **children of `.drawer`**, inserted just before its closing `</div>`.
2. Changed `.modal-backdrop` from `position: fixed` to `position: absolute`. Since `.drawer` has
   `position: fixed`, it's now the containing block for these dialogs — `inset: 0` on the modal
   backdrop covers exactly the drawer's own rectangle instead of the full viewport, so every
   modal (not just the cart review) is now correctly contained within the drawer.

`.cart-wide`'s `width: 94%; max-width: 1680px` from addendum-037 was left as-is: with the modal
now scoped to the drawer's own (already narrower, ~82%-of-viewport) box, 94% of the drawer's width
produces a reasonably-filled dialog with sensible margins, and the 1680px cap is now inert on
typical screens (harmless safety ceiling for very large monitors).

## Outcome

Verified: HTML tag balance, inline `<script>` parses, all `getElementById` targets resolve, page
serves 200 locally.
Not yet accepted as a version (R6) — pending human review.
