# Addendum 012 — Remove Raw Material Calculator + More Pixel Corrections

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-11

## Ask

Human corrected a misread from addendum-011: the "remove the raw material calculator" instruction
was literal and had been given multiple times already — it was not ambiguous, and the reference
screenshot's toolbar genuinely doesn't have that button. Along with that, 7 more corrections from
fresh screenshots:

| # | Screen | Correction |
| - | ------ | ---------- |
| 1 | 02 | Remove the "Raw Material Calculator" toolbar button entirely (not ambiguous — confirmed) |
| 2 | 02 | Supplier type chip sits **after the name on the same line**, not below it |
| 3 | 04 | The "Purchase order created" toast was showing on every open of the drawer, not just after actually creating an order |
| 4 | 04 | Cart Review modal is too small vs. the reference — needs to be visibly larger/roomier |
| 5 | 04 | No way to restore a deleted item from the "Deleted Items" tab |
| 6 | 03 | Forecast row action button should say "Add" (text), not a plus icon |
| 7 | 02 | Details/Items row-expand tabs should be equal-width, not left-packed with dead space on the right |

## Fixes applied

1. Removed `.btn-raw-material` and its markup from Screen 02's toolbar entirely, plus the CSS
   rule. Updated Screen 02's and Screen 07's header comments and `index.html`'s transition map to
   reflect that Screen 07 (RawMaterialReportDrawer) is now standalone-only — no longer linked
   from anywhere, per the reference screenshot. Left Screen 07 itself intact since deleting a
   whole built phase wasn't asked for, just its launch point.
2. Wrapped supplier name + chip in a single `.supplier-name-row` flex container (was two stacked
   block-level siblings before) in Screen 02's table.
3. Root-caused: `.success-banner`'s `.show` class is only ever added inside the "Confirm &
   Create"/"Place Order" click handler, so a *forward* navigation is never the cause — but a
   **bfcache back/forward restore** repaints the exact DOM state the page had at the moment it
   redirected away (banner still visible, `.show` still applied), and that restore path skips
   the normal `fetch().then(init)` chain entirely, so the existing state never got a chance to
   reset. Fixed both ends: `init()` now unconditionally clears `.show` on a fresh load, and a
   `pageshow` listener (which fires on bfcache restores specifically, checked via
   `event.persisted`) clears it again for the restore case `init()` can't reach.
4. Enlarged the Cart Review modal: `max-width` 1040→1200px (`width: 96vw`), grid padding/gap
   24px→36px/40px and 32px, added a `min-height: 480px` floor, bumped font sizes and row padding
   throughout (table cells, product image 40→52px, avatar 34→40px, unit-total card icon
   36→42px), larger "Place Order" button.
5. Added a "Restore" button (icon + label) to each Deleted Items row — moves the item's qty back
   into `state.qty` (using its snapshotted qty/price) and removes it from
   `state.deletedFromCart`, re-rendering both the cart modal and the underlying product table.
6. Forecast row button text changed from a bare "+" icon to the word "Add" (rectangular pill
   button, same green, `height:32px`).
7. `.expand-tabs` changed from `gap:24px` (content-sized buttons, dead space after) to
   `display:flex` with each `.expand-tab { flex:1; justify-content:center }` — tabs now split
   the full row width evenly.

## Outcome

Verified after each file: HTML tag balance, all `getElementById` targets resolve, inline JS
parses, `index.html`'s transition-map no longer references the removed button, and Screens
02/03/04 all serve 200 over the local server.

Not yet accepted as a version (R6) — pending human review.
