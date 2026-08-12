# Addendum 035 — Cart Modal: Fix Broken Width (max-width Cascade Bug)

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-12

## Ask

Screenshot showed the Order Cart modal rendering broken after addendum-034 — tiny, cramped,
numbers clipped off ("₹6904.7", "₹345.2"), text wrapping badly, a horizontal scrollbar on the
product table, "Sales Orders Summary" wrapping across three lines.

## Root Cause

`.modal-card` (the base rule every modal shares) sets `max-width: 420px`. Addendum-034's
`.modal-card.cart-wide` rule set `width: 98.5%` but never overrode `max-width` — CSS cascades
per-property, not per-rule, so the base `max-width: 420px` kept applying on top of the new width.
The modal was still hard-capped at 420px while its internal grid (`2fr 1fr` columns, a full
product table, a summary sidebar) tried to lay out for a near-fullscreen container, producing
exactly the squeezed/overflowing mess in the screenshot. Same class of bug as the duplicate-
`display` cascade bug found earlier this session (addendum-015) — a later, more specific rule not
fully overriding an earlier one's properties.

## Fix

Added `max-width: none` to `.modal-card.cart-wide`.

## Outcome

Verified: HTML tag balance, page serves 200 locally.
Not yet accepted as a version (R6) — pending human review.
