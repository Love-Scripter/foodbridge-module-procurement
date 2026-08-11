# Addendum 009 — App Shell (Sidebar + Header) and Sourcing-Only CreateOrderDrawer

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-11

## Ask

Human shared a screenshot of the real `storefront-frontend` "Purchase Orders" page and gave
two corrections:

1. The screens are missing the app shell — the left sidebar (store branding + nav groups) and
   top header (hamburger, page title, profile) that wrap every page in the real app. Wants an
   exact copy of that shell, not just the `SourcingOrder.jsx` page content in isolation.
2. `CreateOrderDrawer.jsx` (Phase 3 / Screen 04) is a shared component also used for a different
   "customer side order" flow (an admin placing a proxy order for a customer), discriminated by
   an `adminFlow` prop/parameter. Screen 04 as built included a "Select Customer" field, which
   belongs to that other flow — human wants only the sourcing/procurement path, matching how
   `SourcingOrder.jsx` actually renders `<CreateOrderDrawer adminFlow={false} ...>`.

Two research passes preceded this work (not re-summarized here, see their findings applied
below): one mapped `storefront-frontend`'s `Layout.jsx` / `Header.jsx` / `Sidebar*.jsx` /
`sidebar.js` / `sidebarIcons.js` in full; the other did a line-by-line pass through
`CreateOrderDrawer.jsx` (4,832 lines) plus `BulkOrderContext.jsx` and every call site to confirm
`adminFlow={false}` ⇔ sourcing/procurement, `adminFlow` default `true` ⇔ customer/proxy order,
and itemized exactly which JSX blocks belong to which.

## Part 1 — App shell (sidebar + header)

Key finding from research: the sidebar's nav content is **backend-driven** (built from
`localStorage.getItem("globalSetting").storefrontMenus` at runtime, via `buildSidebarItems()` in
`src/utils/sidebar.js`) — there is no static file in the frontend repo listing "Production →
Batch Management, ..." etc., and icons are resolved from a string name in that backend data
(`src/config/sidebarIcons.js`, falling back to `LayoutDashboard`). So the exact icon-per-item
mapping cannot be read from source; icons below are picked by eye from the screenshot and
documented as approximated. Everything else (spacing, colors, active-state classes, expand/
collapse behavior, header structure) came from reading `Layout.jsx`, `Header.jsx`,
`DesktopSidebar.jsx`, `SidebarContent.jsx`, `SidebarSubMenu.jsx`, `StoreSelector.jsx` in full —
see the research notes for exact Tailwind classes; translated to plain CSS below.

Added to **all 7 screens** (`screen-02.html` through `screen-08.html`), since every one of them
represents a moment inside the same "Purchase Orders" page in the real app (drawers open on top
of it, not as separate routes):

- Sidebar (`w-64`/256px, white, `border-r border-gray-200`): brand row ("QA store" + bag icon,
  `h-14` to align with the header), then nav groups **Production, Inventory, Stock Audit
  Settlement, Procurement, Finance** (all start expanded — confirmed via `SidebarSubMenu.jsx`'s
  `useState(true)`), then standalone leaf **Workforce Management**, then a bottom `border-t`
  zone with **Route Delivery** (`MapPinned` icon, confirmed in source) and **Store QR Code**
  (`QrCode` icon, confirmed in source, colored green). **Procurement** is highlighted active
  (`bg-green-50 text-green-700`) with its child **Purchase Orders** highlighted darker
  (`bg-green-100 text-green-700`), matching the source's `isChildActive` parent-highlight rule.
- Header (`h-14`, white, `border-b`): hamburger toggle, page title "Purchase Orders" (confirmed
  this comes from the same sidebar-menu label via `pageTitleFromSidebarMenu`, not a generic
  breadcrumb transform), and a right-aligned profile block (gradient avatar circle with a
  generic person glyph — confirmed the source shows an icon fallback, not initials text — green
  online-status dot, "Mahesh" / "Admin" stacked, chevron) that opens a dropdown (My Network with
  a purple "Preview" badge, Edit Profile, divider, red Log Out) — all confirmed from
  `Header.jsx`.

**Scope decision — Screens 03/05-08 (drawer screens):** these show the sidebar + header at full
fidelity, but the page content behind the header (which is mostly obscured by the drawer's own
82-90%-width panel anyway, leaving only a sliver + the sidebar visible) is a lightweight static
placeholder (a muted toolbar bar + a few blank rows), not a full re-render of the Sourcing
Orders table. Screen 02 (the page itself, per the human's screenshot) keeps its full real
content. Flag if full table fidelity behind every drawer is wanted later — it would mean
factoring Screen 02's render functions into something reusable across files, which the
discovery convention (standalone, disposable HTML files) doesn't currently have a mechanism for
without introducing a build step.

Not implemented (out of scope this pass, flagged): the mobile off-canvas sidebar only toggles
via a basic CSS transform + backdrop (no swipe gestures); the store-switcher dropdown
(`StoreSelector`'s multi-location picker) since seed data models a single store; the header's
optional back-chevron and tutorial-video pill (neither applies to this route).

## Part 2 — CreateOrderDrawer: sourcing-only (Screen 04 rework)

Confirmed via the deep-dive: `isSourceMode = !adminFlow && Array.isArray(sourceList)` is the
real flag, and every sourcing entry point (`SourcingOrder.jsx`, `Orders.jsx`'s "sourcingorder"
case, `PlaceOrderPage.jsx`, `CreatePurchaseOrderHandler.jsx`) passes `adminFlow={false}`. The
customer/proxy-order flow (`Orders.jsx`'s "createorder" case, `MonthlyBasketTemplate.jsx`,
`CreateProxyOrderHandler.jsx`) leaves `adminFlow` at its default `true`.

**Removed from `screen-04.html`** (customer-order-only, confirmed gated on `adminFlow` in
source):
- The entire "Select Customer" field (dropdown, search, "+ Add New Customer") — source lines
  2719-2779, confirmed `{adminFlow && (...)}`.
- The Quick Add Customer modal and its wiring (only existed to serve the field above).
- The `co-fields` top-bar grid collapsed from 3 columns (Customer / Supplier / Products) to 2
  (Supplier / Products).
- The empty-state gate now requires only `state.supplier` (was `state.supplier && state.customer`),
  matching source's sourcing-only empty states ("No Suppliers Available" / "Select a Supplier
  First" — implemented as a single supplier-focused message, since seed data always has sellers).

**Kept / already correct** per the "Keep" list from the research (no change needed — these were
already sourcing-appropriate in the original Screen 04 build): supplier gate overlay, "Select
Supplier" dropdown, Raw Material toggle (mobile chips + desktop switch), "Add New Item" 2-choice
step, "Round Off" footer stat, "Inventory Price" table column, footer CTA validation tied to
supplier only (not customer).

**Added** (a real sourcing-only detail confirmed by the research that the original build missed):
decimal quantity support (`step="0.01"` on qty inputs) — source allows fractional purchase-order
quantities, unlike whole-number sales-order quantities.

**Deliberately not implemented** (documented gaps, flagged for a future pass if wanted):
- The "not supplied by this supplier" tag for internal-supplier catalogue merges (source lines
  ~3746-3990) — would need a seed-data model of "buyer's own inventory vs. internal supplier's
  inventory" that doesn't exist yet.
- `OrderCartModal`'s own separate `adminFlow` branching (shipping/payment/offers-tab logic) —
  out of scope since Screen 04's cart review was already built as a simplified summary, not a
  full replica of that child component.

## Outcome

Applied Part 1 (shell) to all 7 screens and Part 2 (sourcing-only rework) to `screen-04.html`.
Verified: every screen's HTML tags balance, every screen's inline JS parses (`node -e new
Function(...)`), `seed.json` is valid JSON, and all 9 files (`index.html` + 7 screens + seed
data) serve 200 over a local static server. Removed the now-unused `customers` array from
`seed-data/seed.json` (was only consumed by the field just removed; grepped the whole `screens/`
directory to confirm nothing else references it).

Flagged to the human separately (not fixed this pass — wasn't part of this specific ask, and is
a substantial additional visual-fidelity pass): the screenshot also shows several toolbar/banner/
table styling differences from the Phase 1 build (search field width, "All Status"/"Filter by
date range" wording and layout, always-visible outline "Raw Material Calculator" button, plural
"Create Purchase Orders" button label, forecast banner's exact two-line copy and stat layout,
bordered/plain status dropdowns instead of colored pills, long numeric PO numbers with time-of-
day timestamps, "Invoice Upload Pending" badge styling). Worth a dedicated addendum if the human
wants Screen 02 brought to the same exact-copy standard as the shell.

Not yet accepted as a version (R6) — pending human review.
