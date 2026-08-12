# Addendum 029 — CreateOrderDrawer Fixes, Part 3: Category Sidebar + Product Table

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-12

## Ask

Third part of the CreateOrderDrawer pass: match the category sidebar and the product table
against `CreateOrderDrawer.jsx`.

## Fix

### Category sidebar — behavior change, not just styling
Source has **no checkboxes and no category-level filtering** — categories are expand/collapse
only (`onClick={() => toggleCategory(cat)}` on the whole row); only *subcategories* are
selectable, and selection is exclusive (single active subcategory), not multi-select. Our previous
build had checkboxes on both category and subcategory rows implying multi-select, which the source
never does. Rewrote:
- Removed all checkboxes from `renderCategoryTree()`.
- Category row click now only toggles its `subcat-list` open/closed — no filtering.
- Subcategory row click sets `state.activeSubcategory` exclusively and re-renders.
- `visibleProducts()` no longer has a category-only filter branch (dropped, since that state never
  existed in source).
- Active-state styling changed to match source's actual (slightly unusual) combo: `bg-blue-50` +
  `text-green-700` + `border-l-4 border-green-500` — not the emerald-50/700 we had.
- Row font-size 13/12.5px → 14px (`text-sm`) throughout; padding `7-8px` → `10px 16px`
  (`px-4 py-2.5`).
- Sidebar container: added the missing card chrome (`shadow-sm`, `rounded-lg`=8px vs. our 10px),
  a proper `bg-gray-50` header bar (was just inline spacing, no distinct bar), and a
  "No categories available" empty state (previously nonexistent).
- **Raw Material pill**: was unconditionally visible. Source only shows it
  `isSourceMode && selectedSource?._sourceType === "externalSupplier"` — added
  `updateRawMatPillVisibility()`, called from `selectSupplier()`, gating it to external suppliers.
  Active-state colors were also backwards (ours highlighted with a pale amber tint; source's active
  state is a solid filled `bg-amber-500` pill) — fixed.
- **Sidebar/products width ratio**: was a fixed `220px 1fr`; source is a 4-column grid with the
  sidebar at `col-span-1` / products at `col-span-3` — a proportional 1:3 split, not a fixed
  pixel sidebar. Fixed to `1fr 3fr` so it scales with the (now 82%-wide) drawer.

### Breadcrumb
Was a static "Showing **All Products**" (or category name) string. Source renders a real
clickable breadcrumb: "All Products" (button, hover green) → optional category name → optional
subcategory name (bold) → optional `Search: "..."` segment, each joined by "/". Rebuilt as
`updateBreadcrumb()`, wired to both category-tree selection and the product search input (which
previously never touched the breadcrumb at all).

### Product table
- **Header**: background was plain white; source is `bg-gray-50`. Font 11px→12px (`text-xs`),
  weight 700→600 (`font-semibold`), padding `10px 12px`→`12px 16px` (`py-3 px-4`). Brand/Price/
  Quantity headers are `text-center` in source — ours were all left-aligned; added `.center`.
- **Table/cell base**: font-size 13.5px→14px (`text-sm`); cell padding `12px`→`16px` (`py-4 px-4`).
- **Product image**: was a 38px gray box with a small icon; source is a `w-14 h-14`=56px bordered
  white box. Bumped to 56px with a border (no real product photos exist in the seed, so it stays
  an icon placeholder, just correctly sized).
- **Policy badge**: was inline next to the product name; source renders it on its own line below
  the Art No (`mt-2`), with a border the badge previously lacked. Moved it to its own line, added
  the border, adjusted padding/size.
- **Brand cell**: was left-aligned with no fallback; source is centered with a `|| "-"` fallback
  for missing brand. Fixed both.
- **Price cell**: value was `font-weight:600 gray-900`; source is `font-medium(500) text-gray-800`.
  Edit-price icon was 12px/gray-400/no-hover-bg; source is 16px/gray-500 with a
  `hover:bg-green-50` rounded hit target. Inline-edit input border was emerald 1px; source is
  amber 2px. All fixed. Cell alignment changed to centered (source wraps it in
  `flex items-center justify-center`).
- **Quantity stepper**: was a tiny 28px-tall/28px-wide-button stepper; source is a
  `h-10 w-[9.75rem]` (40px tall, 156px wide) control with 40px-wide buttons and a 76px input at
  `text-sm`(14px). Resized to match.
- **Total cell**: was `font-weight:700 gray-900`, left-aligned, with a separate grayed-out "zero"
  style. Source is `font-semibold(600) text-green-600` — a colored total, not a neutral one — with
  no special zero-state (just shows "-" in the same green). Fixed and centered.

### Known gaps (not addressed — noted for future addenda if needed)
- Source's per-row **"Not supplied by this supplier"** tag and disabled-quantity state (for
  products in an internal supplier's general catalogue that aren't actually stocked by the
  selected supplier) has no equivalent concept in our seed data model and was left out.
- Source's per-product **unit selector** is an interactive dropdown (multiple ordering units with
  per-unit pricing); ours remains a single-option `<select>` since the seed's products are
  single-unit. Not rebuilt as a dropdown.

## Outcome

Verified: HTML tag balance, inline `<script>` parses, all `getElementById` targets resolve, page
serves 200 locally.
Not yet accepted as a version (R6) — pending human review.
