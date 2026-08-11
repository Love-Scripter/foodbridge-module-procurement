# Addendum 010 — Desktop-Only Cleanup and CreateOrderDrawer Pixel Match

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-11

## Ask

Human reviewed the rendered Screen 02 (annotated screenshot) and gave corrections, plus shared
a real screenshot of `storefront-frontend`'s CreateOrderDrawer for comparison against Screen 04:

1. Remove the excess white space around Screen 02's content (page was centered at
   `max-width:1280px`, leaving large empty gutters — the real app fills the width next to the
   sidebar).
2. Remove the dev-only "role-play state" switcher box entirely, everywhere it exists.
3. Remove every mobile-specific element/layout from every screen — desktop only, no responsive
   dual-layout. Named specifically: the mobile forecast banner, the mobile sticky footer
   (Create/Raw Material buttons), the mobile "Filters" toggle button, mobile card lists,
   mobile category chips.
4. Remove the "← wiring hub" link from Screen 02.
5. In `CreateOrderDrawer` (Screen 04), match the real screenshot exactly: the Raw Material
   toggle is a small pill button next to a "CATEGORIES" header, not a switch; quantity uses a
   unit+availability line above a −/+ stepper, not a bare number input; remove the "Inventory
   Price" column; "Add New Item" sits top-right of the Search Products field, not below it;
   overall font sizes/footer stat layout (Round Off, Sales/Order Total) don't match.

## Findings before fixing

Grepped all 7 screens for `.devpanel`, `linkback`/wiring-hub, and mobile-only markers. Found:
`.devpanel` only in Screens 02 and 03; wiring-hub link only in Screen 02; Screen 02's own
`mobile-only`/`desktop-only` utility classes (10 uses); Screen 03's `.fc-cards` mobile list;
Screen 05's `.mobile-cards` list; Screens 04/06/07/08 had no page-content mobile duplication
beyond the sidebar's mobile-hide behavior (shared shell CSS/JS from addendum-009).

**Also found while reworking Screen 04: it never actually got the addendum-009 sidebar+header
shell.** The mechanical script that applied the shell to "all 7 screens" only listed
`screen-03/05/06/07/08` — Screen 04 was missed. Corrected in this pass.

## Fixes applied

**Global (all 7 screens):** sidebar's `@media (max-width:1023px)` hide/transform + the
`.sidebar-mobile-backdrop` element/CSS/JS removed — sidebar is now permanently visible, no
hamburger-toggle behavior (hamburger button kept as a visual, non-functional element matching
the real header).

**Screen 02:** removed `.devpanel` and the wiring-hub link entirely; removed the mobile forecast
banner, mobile "Filters" toggle + filter badge + mobile clear-filters button (status/date filters
are always inline now, matching the reference), mobile order-card list + its duplicate
pagination, mobile loading skeleton cards, and the mobile sticky footer + spacer. `.page` lost
its `max-width:1280px; margin:0 auto` centering — now fills `.main-col` with `padding:24px 32px`.
Toolbar simplified to a single always-visible flex row (no sticky/static mode switch). Since the
manual state switcher is gone, added a real `updateVisibilityState()` that switches between
populated/empty-filtered/empty-no-results automatically based on the actual filtered result
count — the dev panel had never been wired to real filtering (empty states were only reachable
by hand before), so this is a correctness fix, not just a removal.

**Screen 03:** removed `.devpanel`, `.fc-cards` (mobile card list) and its render block, and the
now-dead `stepQty`/step-button wiring that only mobile cards used.

**Screen 05:** removed `.mobile-cards` (item-card-row list) and its render block.

**Screen 04:** added the missing sidebar+header shell (see above), then reworked to match the
reference screenshot:
- Header subtitle copy updated to "Add products from your inventory. Select an internal
  supplier to also see their catalog."; title font-size increased to 19px/700 weight.
- Removed the separate supplier-chip-row banner — the "Select Supplier" dropdown trigger itself
  now shows the name + type chip inline once selected (added `.supplier-chip` styling, matching
  Screen 02's supplier chip pattern, which Screen 04 hadn't had before).
- Top bar collapsed to 2 fields (Supplier / Search Products); removed the barcode-scan button
  and its modal entirely (not visible in the reference; the earlier research confirmed the real
  component supports it, but it's not shown in this particular screenshot, so dropped for
  fidelity to what was actually shown); "Add New Item" moved to sit top-right of the "Search
  Products" label row via a new `.field-label-row` flex wrapper.
- Category sidebar rebuilt: "CATEGORIES" caption + a small amber "Raw Material" pill button
  (replacing the old on/off switch) in a header row; "All Products" as a distinct highlighted
  row (green left-border accent); category rows now show a checkbox + label + independent
  expand/collapse chevron (checkbox reflects/sets the single-category filter selection, chevron
  only toggles the subcategory list's visibility — both wired, wasn't a true multi-select filter
  since the source's exact checkbox semantics weren't captured in the original exploration
  pass); subcategory rows also got checkboxes.
- Product table: dropped the "Inventory Price" column (5 columns now: Product / Brand / Price /
  Quantity / Total) — **this reverses part of the "keep" guidance from addendum-004's research**,
  which had confirmed Inventory Price as a real `isSourceMode` feature; the human's direct
  screenshot review takes precedence here (most likely gated behind a setup flag this reference
  store doesn't have on). Price cell gained a tax-percent subtext line (`taxPercent` field added
  to every seed `productCatalogue` entry). Quantity cell restructured to a unit+availability meta
  line (or amber "Out of stock" — `prod-105` seeded with `stock: 0` to exercise this) above a
  −/input/+ stepper, replacing the old bare number input + separate stock-line.
- Removed `mobile-product-list`/`.mp-card` entirely (was the mobile card equivalent of the table).
- Footer: label now sits above the value in each stat block (was value-then-label); "Order
  Total" renamed to "Sales Orders Total"; comment placeholder copy updated to match the
  reference ("E.g. Handle with care, Deliver before 5 PM..."); "Create Purchase Order" button
  now has a real `:disabled` gray state, tied to `totalItems === 0` via `updateFooter()`.

Seed data: added `taxPercent` to all 11 `productCatalogue` entries; set `prod-105` (Cola)
`stock: 0` to demonstrate the out-of-stock state.

## Outcome

Verified after each file: HTML tag balance, `getElementById` targets all resolve, inline JS
parses (`node -e new Function(...)`), `seed.json` valid, and all 7 screens + `index.html` +
`seed.json` serve 200 over the local static server.

Not yet accepted as a version (R6) — pending human review of the corrected Screens 02–08 against
the real app.
