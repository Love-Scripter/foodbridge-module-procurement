# Addendum 017 — Supplier Management Module (New Screen)

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-11

## Ask

Human introduced a new module to replicate: `Supplier.jsx` in `storefront-frontend` — the
"Supplier Management" page reachable from the sidebar (already present as a nav item, currently
a dead `href="#"` link across all screens). Provided two reference screenshots: the list page,
and the Add Supplier drawer.

## Scope

New `screens/screen-09.html` — a full page (same sidebar+header shell as every other screen)
plus an in-page Add/Edit Supplier drawer (drawer lives in the same file since it's only ever
opened from this page, unlike CreateOrderDrawer which has multiple entry points across screens).

**List page:**
- Toolbar row 1: "Export" / "Import" outline buttons (left), "+ Add Supplier" green button (right).
- Toolbar row 2: search (by name or mobile number) + "All Types" filter dropdown.
- Table: Supplier Name / Mobile Number / Email / Source Type (colored chip) / Warehouse Address /
  Actions (edit pencil, delete trash). Empty optional fields render as "–".
- Pagination footer, same style as Screen 02.

**Add/Edit Supplier drawer** (right slide-over, `MainDrawer` chrome): label-left form layout
(distinct from every other form built so far, which are label-above) —
- Source Type* — two large radio cards: "External Supplier" (Purchase goods from another
  business) / "Internal Source" (Receive goods from your own warehouse, production unit, or branch).
- Supplier Name*, Mobile Number*, Email, Supplier Code — plain inputs.
- GST Registration — two mutually-exclusive checkboxes ("Registered" / "Exempt / Composition").
- GSTIN + "Fetch Details" button (enabled once GSTIN looks complete; button itself is
  decorative — no real GST API to call).
- Opening Balance — description text + "I owe this supplier" / "I've already paid this supplier
  in advance" radios. The screenshot is cropped below this point (an amount field almost
  certainly follows) — approximated as an amount input that appears once either radio is picked,
  flagged as inferred rather than confirmed.
- Supplier Address, State (select).
- Footer: outline-red "Cancel" / green "Add Supplier" (or "Save Changes" when editing).

**Chip color note:** this page's "External Supplier" chip is purple — a different color from
the amber "External" chip used in the Purchase Orders table (Screen 02) and CreateOrderDrawer's
supplier chip (Screen 04). Both are replicated as shown even though they visually disagree,
since each comes from its own reference screenshot. "Internal Source" chip color wasn't shown in
the reference (both sample rows are External) — approximated as blue, matching the "Internal"
chip convention already established elsewhere. Department-type sellers (e.g. "Bakery Department"
in seed data) are displayed as "Internal Source" here, since this page's model only exposes two
top-level source types (no separate Department chip like the PO screens have).

**Also touched:** Screen 04's existing supplier-creation modal (built in addendum-011 as an
approximation, no reference available then) gets its field set replaced to match this new
authoritative reference — same fields/order/labels, but kept as a centered modal (not converted
to a nested right-drawer) since it's already nested inside the CreateOrderDrawer's own full-page
drawer and stacking two right-side drawers has no reference to confirm.

**Wiring:** "Supplier Management" sidebar link (`href="#"` on every screen) now points to
`screen-09.html`. Added to `index.html`'s screen list and transition map.

## Outcome

Built `screens/screen-09.html` (new): full sidebar+header shell, toolbar (Export/Import left,
Add Supplier right), search+type-filter row, table (Supplier Name/Mobile/Email/Source Type
chip/Warehouse Address/Actions), pagination, and the in-page Add/Edit Supplier drawer with the
exact field set from the reference (Source Type radio cards, Supplier Name*/Mobile*/Email/Code,
GST Registration checkboxes, GSTIN+Fetch Details, Opening Balance direction radios + inferred
amount field, Address, State). Delete goes through a confirm modal; Export produces a real CSV
download of the visible rows; Import opens a file-picker modal (decorative, no parsing).

Extended `seed-data/seed.json`'s `sellers` with `email`/`supplierCode`/`gstRegistered`/`gstin`/
`address`/`state` (mostly blank, matching the reference's mostly-empty optional columns).

Updated Screen 04's supplier-creation modal (built as an approximation in addendum-011, before
any reference existed) to the same authoritative field set/order/wording — replaced the
Tax-Information-with-dividers layout and the Regular/Exempt GST-type pills with the correct
Source Type radio cards + GST Registration checkboxes + Opening-Balance-with-direction fields.
Kept it as a centered modal (not a nested right-drawer) since it's already inside
CreateOrderDrawer's own full-page drawer.

Wired the "Supplier Management" sidebar link (previously dead `href="#"`) to `screen-09.html` on
all 8 other screens, plus `index.html`'s screen list and transition map.

Verified: HTML balance, `getElementById` targets resolve, JS parses, `seed.json` valid, and all
9 screens + `index.html` serve 200 over the local server.

Not yet accepted as a version (R6) — pending human review.
