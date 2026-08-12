# Addendum 034 — Order Cart: Modal Size + Summary Sidebar

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-12

## Ask

Match the Order Cart (cart review) modal's overall size and its summary section against
`OrderCartModal.jsx` / `CustomModal.jsx` / `cart/OrderSummaryFinancials.jsx` / `cart/CustomerInfo.jsx`.

## Fix

### Modal size
Read `CustomModal.jsx`: OrderCartModal uses `size="other"`, which resolves to
`w-[98.5%]` with `md:min-h-[65vh] md:max-h-[88vh]` — a near-fullscreen modal with **no px width
cap**. Ours was `max-width:1200px; width:96vw` — capped well below 98.5% on large screens. Fixed
to `width:98.5%; min-height:65vh; max-height:88vh`, with the inner grid now `flex:1; min-height:0`
so it fills that space instead of the modal sizing to fixed content dimensions.

Also fixed the column ratio: ours was `1.6fr 1fr` (left ~62%, right ~38%); source's summary
sidebar is `30%` (`lg`) / `33.333%` (`xl`, ≥1280px) of the row, i.e. roughly a 2:1 split. Changed
to `grid-template-columns: 2fr 1fr`. Padding was `36px 40px` (much more generous than source's
`px-4/6 py-2/4` ~16-24px); tightened to `24px`.

### Summary sidebar
- **Header**: was flat `bg-gray-50`; source is a gradient (`from-gray-50 to-gray-100`). Font
  14.5px→14px. Fixed.
- **Supplier row**: added the missing `bg-gray-50` tint source applies to this specific row
  (separate from the header). Phone text 11.5px→12px. Added an **email row** — source's
  `CustomerInfo` shows email when present and our `sup-*` seed suppliers already have one; it was
  silently dropped before.
- **Total Units block**: icon box was a 42px `border-radius:10px` amber... actually blue-100
  pill-ish box; source is 40px, `rounded-lg`(8px, not pill), `bg-blue-50 text-blue-600`. The label
  was a single small gray line ("Total Units<br>Total quantity of items" merged) — source splits
  it into a bold 14px heading + a separate 12px gray subtitle. The value side was just a bare
  number; source right-aligns a bold number **plus a "units" caption underneath** — added that.
- **Subtotal/Tax rows**: were a flat `justify-content:space-between` row with no label/value
  distinction (same weight/color for both). Source uses a 2-column grid where labels are regular
  gray-500 and values are `font-semibold` gray-900. Rebuilt as `.cart-line-grid`.
- **Grand Total row**: border was solid; source uses `border-t border-dashed`. The value shared
  the label's gray-900 color; source's value is bold **green-600**, distinct from the (also bold)
  gray-900 label. Fixed both.
- **Comment**: was a permanently-open plain `<input>` pinned at the bottom. Source instead shows a
  collapsed, bordered `SidebarCard` row ("Add Comment" / "Comment Added" with a truncated preview)
  that expands into a textarea + "Done" button when clicked — a genuinely different interaction,
  not just styling. Rebuilt to match that pattern. This also fixed a latent bug: the old comment
  `<input>` was never actually wired to any state — nothing captured what was typed into it. Added
  `state.comment` and wired the new editor's Done button to save it.
- **Place Order button**: height was implicit via padding (~45px); source is a fixed `h-12`=48px.
  Border-radius 9px→8px, added the `shadow-md` source has.

## Outcome

Verified: HTML tag balance, inline `<script>` parses, all `getElementById` targets resolve, page
serves 200 locally.
Not yet accepted as a version (R6) — pending human review. The left-hand Cart Items table itself
was left untouched this round (out of scope for "size + summary section"); a future addendum can
cover it if asked.
