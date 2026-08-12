# Addendum 037 — Cart Modal: Confirm Viewport (Not Drawer) Centering

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-12

## Ask

Reference screenshot again — modal should extend outside the drawer's own left edge (drawer is a
right-anchored 82%-width panel), not sit centered strictly within the drawer's bounds.

## Investigation

Verified `#cartModal`'s `.modal-backdrop { position: fixed; inset: 0; ...align-items:center;
justify-content:center; }` — this is the same technique `CustomModal.jsx` uses. `position: fixed`
always anchors to the full browser viewport regardless of DOM nesting (confirmed no ancestor has a
`transform`/`filter`/`contain` that would create a containing block and scope it to `.drawer`
instead — `#cartModal` is also a DOM sibling of `.drawer`, not a descendant, so this was never a
risk). This has been true across every width iteration this session — only the modal's *width*
changed; the centering axis never did.

The visual effect the user is describing (modal spilling past the drawer's own left edge) is an
inherent consequence of viewport-centering a wide modal inside a right-anchored, less-than-full-
width drawer — not something that needs separate positioning logic. What changed the *appearance*
of "is it overflowing or not" across recent addenda was purely the width shrinking (addendum-036's
`90%/1600px` produces a much smaller overflow past the drawer edge than addendum-034's `98.5%`
did).

## Fix

Bumped `.modal-card.cart-wide` from `width:90%; max-width:1600px` to `width:94%; max-width:1680px`
so the overflow past the drawer's left edge reads unambiguously again, without returning to the
edge-to-edge look addendum-036 corrected.

## Outcome

Verified: page serves 200 locally. Flagged for the user to confirm visually — this session cannot
render a live browser screenshot, so further width tuning should be against a fresh screenshot of
the current build rather than iterating blind.
Not yet accepted as a version (R6) — pending human review.
