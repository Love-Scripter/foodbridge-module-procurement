# Addendum 028 — CreateOrderDrawer Fixes, Part 2: Supplier Dropdown + Footer

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-12

## Ask

Second part of the CreateOrderDrawer pass: match the Select Supplier dropdown panel and the
footer (comment/stats/Create Purchase Order button) against `CreateOrderDrawer.jsx`.

## Fix

### Supplier dropdown panel
- **List items**: were showing name + phone number, no supplier-type chip. Source shows name +
  chip, no phone (`flex-1 font-medium truncate` name + chip). Rebuilt to match; added a
  `.selected` state (source highlights the currently-selected supplier with `bg-green-50`) and a
  "No suppliers found" empty message for both the initial-empty-seed case and the live-search
  zero-results case (source shows this exact copy).
- **Search box**: had no icon at all; source has a `Search` icon inset left (`pl-8`). Added it,
  fixed size 12.5px→14px (`text-sm`) and border color to the lighter `gray-200` (source uses
  `border-gray-200` here, not `gray-300`).
- **Scroll region**: the whole menu (`max-height:260px`) scrolled as one block, including the
  pinned search bar and "Create New Supplier" footer. Source only scrolls the options list itself
  (`max-h-48`=192px) while search/footer stay pinned. Split the scroll region onto a new
  `.dd-options` wrapper.
- **"Create New Supplier" row**: was a flat, unpadded div reading "+ Create New Supplier" in
  emerald at 12.5px/600-weight. Source wraps it in a padded bordered-top container with a
  rounded-md hover button, green-700/500-weight/14px. Rebuilt to match, including switching
  emerald→green (source's actual `text-green-700`/`hover:bg-green-50`).
- **Trigger button**: placeholder text was "Choose a supplier…"; source says
  "Select a supplier...". Chevron icon was 13px; source's is `w-4 h-4`=16px. Fixed both, and
  added `truncate font-medium` styling to the selected-supplier name so it matches source's
  `flex items-center gap-2 min-w-0` + `truncate font-medium` structure.

### Footer
- **Comment input**: icon was 14px; source's `FiMessageCircle` is `w-5 h-5`=20px. Font-size
  13px→14px (`text-sm`), height/padding adjusted so the 20px icon sits correctly inset.
- **Stat labels/values**: labels were 11.5px; source is `text-xs`=12px. Values were 17px/700-weight;
  source is `text-xl`=20px/`font-bold`(700, unchanged) — bumped the size.
- **Footer width**: source wraps the whole footer row in `max-w-7xl mx-auto` (1280px, centered) —
  on a wide drawer the content doesn't stretch edge-to-edge. Ours had no such cap. Added it, and
  grouped the stat blocks + CTA into a `.stats-cluster` (source's `flex items-center gap-6`
  right-hand group) so the comment input is the only flex-growing element, matching source's
  layout (`flex-1` comment + fixed-width cluster after it).
  - Container padding was `14px 24px`; source is a uniform `p-5`=20px. Fixed to `20px`.
- **Create Purchase Order button**: padding `12px 22px`→`12px 32px` (`px-8 py-3`), border-radius
  9px→8px (`rounded-lg`), font-size 13.5px→14px, weight 700→600 (`font-semibold`), added the
  `shadow-md` the source button has. Icon was a checkmark path — source uses the `Package` (open
  box) icon, same one already used elsewhere in this file; swapped it in. Disabled state was
  setting text to gray-500; source keeps the text white on the disabled gray-300 background —
  fixed.
- **Validation tooltip**: was a solid dark rose-600 fill with white text, small triangle, generic
  "Select a supplier first" copy. Source's tooltip is a soft alert box — `rose-50` background,
  `rose-200` border, `rose-700` text, 256px wide, with the exact copy "Please select a supplier
  first, then proceed to create purchase order." Rebuilt colors/copy/sizing to match (added
  `--rose-200`/`--rose-700` to the palette, which were missing).

## Outcome

Verified: HTML tag balance, inline `<script>` parses, all `getElementById` targets resolve, page
serves 200 locally.
Not yet accepted as a version (R6) — pending human review. More CreateOrderDrawer parts to follow.
