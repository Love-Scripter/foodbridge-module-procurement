# Addendum 032 — Product Row Unit Switcher/Dropdown

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-12

## Ask

Match the ordering-unit switcher/dropdown in the product table's Quantity cell against
`CreateOrderDrawer.jsx`.

## Fix

Source's unit control (only rendered as a real dropdown when a product has more than one ordering
unit — `unitOptions.length > 1`, otherwise it's a plain label) was previously a static `<select>`
with a single hardcoded option, since the seed's products only ever had one `unit` string each.
Rebuilt to match the source both visually and functionally:

- **Trigger**: unit name + chevron, `font-medium text-gray-700`, `hover:text-blue-600`, chevron
  rotates 180° when open. Single-unit products still render a plain (non-interactive) label,
  matching source exactly.
- **Dropdown panel**: 176px wide, `rounded-lg` border, `shadow-lg`, centered under the trigger; an
  "Order in" header row; each unit row shows the unit name (left) and its price (right), with the
  active unit highlighted `bg-blue-50 text-blue-600` plus a checkmark — all matching source.
  Opens **upward** for the last row in the list (source's `isLastRow` special case), so it isn't
  clipped by the table container's `overflow:hidden` on scroll.
- Added a document-level click-outside handler to close the panel (consistent with the existing
  pattern used for the supplier dropdown).

**Seed data**: gave three representative products a `units` array (`prod-101` Basmati Rice:
Bag/Pallet, `prod-104` Orange Juice: Case/Pallet, `prod-107` Cheddar Cheese: Block/Carton) so the
interactive dropdown has something real to demonstrate — every other product keeps its original
single `unit` string and renders the plain-label variant, same as source would for a single-unit
product.

**Wiring the price through**: switching units now actually changes the row's price and line total
— added a `basePrice(p)` helper (returns the selected unit's price for multi-unit products, falls
back to `p.price` otherwise) and routed every place that previously read `p.price` directly
(`lineTotal()`, the manual price-edit starting value, the cart review modal's price/subtotal
calculations, and the deleted-item snapshot) through it, so a unit switch is reflected everywhere
consistently. Also added `unitLabel(p)` so the cart review modal shows the currently-selected unit
rather than always the product's default.

## Outcome

Verified: HTML tag balance, inline `<script>` parses, all `getElementById` targets resolve,
`seed.json` valid, page serves 200 locally.
Not yet accepted as a version (R6) — pending human review.
