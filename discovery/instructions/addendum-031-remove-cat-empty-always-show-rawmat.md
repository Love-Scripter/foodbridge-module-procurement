# Addendum 031 — Remove "No Categories Available", Raw Material Pill Always Visible

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-12

## Ask

1. Remove "No categories available" from the bottom of the category section.
2. The Raw Material switch is still reported missing — user confirms it sits at the top of the
   category section in their target reference, for the supplier they're viewing.

## Fix

1. Removed the `#catEmptyState` block entirely (HTML, its `cat-empty`/`cat-empty .txt` CSS, and
   the JS that toggled it) — the category section no longer has this empty-state fallback.
2. Un-gated the Raw Material pill. Addendum-029/030 conditioned it on
   `selectedSource?._sourceType === "externalSupplier"`, sourced directly from
   `CreateOrderDrawer.jsx`. Given this is now reported missing for a second time against a live
   reference screenshot, removed the conditional entirely — `.btn-rawmat-pill` is `display:
   inline-flex` unconditionally again, and the now-dead `updateRawMatPillVisibility()` helper (and
   its call in `selectSupplier()`) was removed. The pill now always shows at the top of the
   category section regardless of which supplier is selected, matching what the user sees in the
   target.

## Outcome

Verified: HTML tag balance, inline `<script>` parses, all `getElementById` targets resolve, page
serves 200 locally.
Not yet accepted as a version (R6) — pending human review.
