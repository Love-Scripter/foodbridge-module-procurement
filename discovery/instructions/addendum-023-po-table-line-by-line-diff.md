# Addendum 023 — PO Table: Line-by-Line Diff Against `SourcingTable.jsx`

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-12

## Ask

"Now the same this kind of thing to table also" — following the forecast banner's line-by-line
diff (addendum-022), do the same treatment for the PO table rows/header, against
`components/SourcingOrders/SourcingTable.jsx`.

## Fix

Added `--slate-400` and `--slate-700` to the palette (source leans on the `slate-*` scale
specifically for this table; those two shades were missing). Fixes:

1. **Cell padding**: header `py-3.5 px-6`(14/24px) and body `py-4 px-6`(16/24px) — ours was
   10/14px and 12/14px, noticeably cramped. Fixed both.
2. **Base table font-size**: 13px → 14px (`text-sm`), matching PO number/supplier/items/date text
   which are all `text-sm` in source. Header label size 11px → 12px (`text-xs`).
3. **Items cell** had no color/size at all (inherited black from browser default) — added
   `color: var(--slate-700)`.
4. **Expand chevron**: 14px icon, gray-400, no hover → 16px icon, slate-600, with the source's
   `hover:bg-slate-200` rounded-square hover state.
5. **PO number**: added explicit 14px + `letter-spacing: -0.01em` (`tracking-tight`), color to
   `slate-900` (was `gray-900`, close but not exact).
6. **Copy button**: icon 12px→14px, hover state was emerald (arbitrary); source only changes
   color to slate-600 on hover with a slate-100 bg — fixed both the icon size and the hover style.
7. **Date subline**: source shows a clock icon + date + " · " + **time** with no label prefix; ours
   showed only "Created {date}" with no icon/time. Rebuilt to match, added a `timeShort()` helper.
   Also fixed size 11.5px→12px and color to `slate-500`.
8. **Invoice-pending pill**: source is a small amber dot + purple-700 text, `font-medium`(500),
   12px; ours had no dot, was 10.5px/700-weight. Added the dot, fixed size/weight.
9. **Supplier name**: was `font-weight: 600`; source is `font-medium`(500). Fixed.
10. **Supplier chip**: padding `1px 8px` → `2px 8px` (`py-0.5`), size 10.5px→10px.
11. **Supplier phone**: 11.5px/gray-500 → 12px/slate-500.
12. **Status select**: font-size 12.5px→14px (`text-sm`); disabled-state colors moved from
    `gray-*` to `slate-*` to match `border-slate-200 bg-slate-50 text-slate-400`.
13. **Documents button** (`RowActionsMenu` trigger): border-radius 6px→8px (`rounded-lg`), border
    color to slate-200, font-size 12px→14px, weight 600→500 (`font-medium`), color added
    (slate-700), added a hover state (source has `hover:bg-slate-50`, ours had none). Icon sizes:
    trigger icon 12px→14px, chevron 10px→12px.
14. **Documents dropdown panel**: border-radius 8px→6px (`rounded-md`), border color to
    `gray-100`, shadow changed to match `shadow-lg`, width 190px→220px (source's fixed
    `menuWidth`), item padding 8/12px→10/12px (`py-2.5`), item font-size 12.5px→14px, item icon
    size 12px→15px.

## Outcome

Verified: HTML tag balance, inline `<script>` parses (dynamic `getElementById(x.dataset.y)` calls
are not literal ID references and are unaffected), page serves 200 locally.
Not yet accepted as a version (R6) — pending human review.
