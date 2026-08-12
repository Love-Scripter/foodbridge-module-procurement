# Addendum 036 — Cart Modal Width: Corrected Against Reference Screenshot

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-12

## Ask

Side-by-side screenshots (target vs. our build) showed the modal now stretching nearly edge-to-
edge, with only a thin sliver of backdrop visible — a large, obvious size mismatch against the
target, which has generous dark margins on both sides.

## Fix

Addendum-034 set the width to `98.5%` with no cap, taken literally from `CustomModal.jsx`'s
`size="other"` variant. That's evidently not what's actually rendering in the user's reference —
whatever the deployed/live app is doing here, the real visual target sits well short of
full-bleed. Went by the screenshot instead of the source literal: changed
`.modal-card.cart-wide` from `width:98.5%; max-width:none` to `width:90%; max-width:1600px`,
which reproduces the visible margins in the target. Kept `min-height:65vh` — that part matched
(it explains the empty space below a short cart in both the target and our screenshots, since the
modal doesn't shrink-to-fit a single row).

## Outcome

Verified: page serves 200 locally.
Not yet accepted as a version (R6) — pending human review. Flagging for the user: if this still
doesn't match, the exact target max-width would help lock this down precisely rather than
iterating by eye again.
