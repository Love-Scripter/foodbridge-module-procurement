# Addendum 020 — Supplier Table Pixel Match

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-11

## Ask

Reference screenshot comparison of the supplier table showed three differences: font size too
small, an extra outer card wrapper the target doesn't have, and a gray table-header background
where the target's header matches the container's own (white) background.

## Fix

- Removed the outer `.card`/`.card-body` wrapper entirely — `.table-container` (table + the
  "Showing N–M" pagination footer, now folded inside the same box with a `border-top` divider)
  is the only bordered box now, matching the reference's single unified container.
- `.suppliers-table thead tr` background changed from `var(--slate-50)` (gray) to `#fff`,
  differentiated only by a `1px` bottom border — matches the target's borderless-looking header.
- Bumped font sizes: table `13.5px → 15px`, header labels `11px → 12px`, search input/type
  select `13.5px → 14.5px` (height `40px → 42px`), source chip `11px → 12px`.
- Fixed a bug this reshuffle would otherwise have introduced: `renderTable()` used to hide the
  whole `.table-container` when there were zero rows (so the "no suppliers match" empty state,
  now nested inside that same container, would have been hidden along with it). Changed to hide
  just the `<table>` element instead, keeping the container visible so the empty state renders
  inside it correctly.

## Outcome

Verified: HTML balance, all `getElementById` targets resolve, JS parses, page serves 200.
Not yet accepted as a version (R6) — pending human review.
