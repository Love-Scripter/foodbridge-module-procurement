# Addendum 027 — CreateOrderDrawer Fixes, Part 1

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-12

## Ask

First pass on Screen 04 (CreateOrderDrawer), going part by part per the user's plan:
1. "Select a Supplier First" message placement
2. Drawer width
3. Select Supplier / Search Products bar mismatch
4. Footer comment bar missing when no supplier is selected

## Fix

1. **Empty-state placement**: `.co-empty-state` was `text-align:center; padding:80px 20px`, which
   only fakes centering and drifts near the top of a tall drawer. Source wraps it in
   `h-full flex items-center justify-center` — true centering within the remaining body height.
   Made `.co-main` a flex column and `.co-empty-state` a `flex:1` flex-centered block so it's
   always dead-center in the available space, regardless of drawer height.
2. **Drawer width**: read `MainDrawer.jsx` directly — the `large` prop CreateOrderDrawer is opened
   with is destructured but never used in the width formula. The actual formula is
   `width = mobile ? "100%" : widthProp || (XXlarge ? "85%" : "82%")`. CreateOrderDrawer passes
   neither `XXlarge` nor `width`, so its real width is a flat **82%**, no max-width cap. Ours was
   `90%; max-width:1400px`. Fixed to `82%`.
3. **Select Supplier vs. Search Products mismatch**: the two fields sit side-by-side in the same
   row and are meant to look like a matched pair (source: both `h-[42px]`, `text-sm`,
   `rounded-lg`, `border-gray-300`). Ours had them at different heights/font-sizes — supplier
   trigger was 40px/13px, search input was 42px/14px. Bumped the supplier trigger to 42px/14px to
   match. Also fixed the row's column ratio: `.co-fields` was `1fr 1.6fr` (search given more
   room); source's actual grid for this admin/source-only case (`adminFlow=false`, `isSourceMode
   =true`) is `grid-cols-2` — even 1fr/1fr. Fixed.
4. **Footer comment bar**: was `style="display:none"` and only ever set to `display:flex` once a
   supplier is selected — so with no supplier chosen, it wasn't just inactive, it wasn't there at
   all. Source always renders the comment input; it only gets `disabled` (with
   `disabled:opacity-50 disabled:cursor-not-allowed`) when nothing's selected yet. Removed the
   `display:none` toggle, added `disabled` as the default HTML state, and changed
   `refreshEmptyState()` to toggle the `disabled` property instead of hiding the whole element.
   Added the matching `:disabled { opacity:.5; cursor:not-allowed }` CSS.

## Outcome

Verified: HTML tag balance, inline `<script>` parses, page serves 200 locally.
Not yet accepted as a version (R6) — pending human review. More CreateOrderDrawer fixes to follow
in later addenda per the user's part-by-part plan.
