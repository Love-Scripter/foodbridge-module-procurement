# Instructions — Foodbridge Module Procurement (discovery)

> **Single point of collaboration for the Discovery phase.** Any coding agent
> iterating on the HTML prototypes reads this first, logs every instruction it is
> given as an addendum, and continues from where the last iteration left off.
> This is the append-only record of the *build → measure → learn* loop.

## Scope

Discovery is **HTML only** — no frameworks, no real data layer (SPEC §3.1). Each
instruction here shapes a prototype iteration or the problem framing. When the
human marks an iteration as a version ("this is the one"), that acceptance is
logged as an addendum and snapshotted under `versions/`.

## Context / file definitions

| Ref | Path | What it is |
| --- | ---- | ---------- |
| Prototype | `../index.html` | Current/latest discovery prototype |
| Versions | `../versions/` | Accepted snapshots, one folder per accepted iteration |
| Seed data | `../seed-data/seed.json` | Fake but representative data driving the prototype |
| Design principles | `../design-principles.md` | UX intent, tone, constraints learned during discovery |
| Inputs | `inputs/` | Human-provided discovery source material — briefs, research, personas, walkthroughs, screenshots (§12.5) |

## Working rules

Standing rules are in **[Addendum 001 — Working Rules](./addendum-001-working-rules.md)**.

## Addenda

- [Addendum 001 — Working Rules](./addendum-001-working-rules.md) — standing rules for how we work in discovery (addendum-first, table summaries, iteration-as-version, gradual context build-up)
- [Addendum 002 — Sourcing Order Pixel Replica, Phase 1 (Main Page)](./addendum-002-sourcing-order-pixel-replica-phase-1.md) — pixel-by-pixel HTML replica of `SourcingOrder.jsx` and its submodules, split into 7 phases; this addendum covers Phase 1 (main page shell)
- [Addendum 003 — Purchase Forecast Drawer (Phase 2)](./addendum-003-purchase-forecast-drawer-phase-2.md) — Phase 2 of the pixel-replica: the forecast detail drawer opened from Screen 02's banner
- [Addendum 004 — CreateOrderDrawer (Phase 3)](./addendum-004-create-order-drawer-phase-3.md) — Phase 3 of the pixel-replica: the largest source file (4,832 lines), full visual states JS-toggled
- [Addendum 005 — UpdateAuditDrawer (Phase 4)](./addendum-005-update-audit-drawer-phase-4.md) — Phase 4 of the pixel-replica: status/inventory update workflow drawer with breadcrumb + product verification table
- [Addendum 006 — UpdatePaymentDrawer (Phase 5)](./addendum-006-update-payment-drawer-phase-5.md) — Phase 5 of the pixel-replica: supplier payment recording drawer
- [Addendum 007 — RawMaterialReportDrawer (Phase 6)](./addendum-007-raw-material-report-drawer-phase-6.md) — Phase 6 of the pixel-replica: raw material requirement calculator, By Products / By Orders modes
- [Addendum 008 — legacy SourcingOrderDrawer (Phase 7)](./addendum-008-legacy-sourcing-order-drawer-phase-7.md) — Phase 7 (final) of the pixel-replica: legacy edit-order flow
- [Addendum 009 — App Shell and Sourcing-Only CreateOrderDrawer](./addendum-009-app-shell-and-sourcing-only-drawer.md) — added the sidebar+header app shell to all 7 screens; reworked Screen 04 to remove the customer-order-only "Select Customer" flow, keeping sourcing/procurement only
- [Addendum 010 — Desktop-Only Cleanup and CreateOrderDrawer Pixel Match](./addendum-010-desktop-only-cleanup-and-createorderdrawer-pixel-match.md) — stripped all mobile-only UI and the dev role-play panel from every screen, fixed Screen 02's whitespace, and rebuilt Screen 04 to match the human-provided real screenshot (also fixed: Screen 04 had never actually gotten the addendum-009 shell)
- [Addendum 011 — Detailed Pixel Corrections, Batch 2](./addendum-011-detailed-pixel-corrections-batch-2.md) — 11 itemized corrections across Screens 02/03/04 from 10 real screenshots: PO row expand tabs, plain status dropdown, forecast scroll bug, forecast row quick-add flow, conditional supplier gate, Register Supplier form, Cart Review rebuild
- [Addendum 012 — Remove Raw Material Calculator + More Corrections](./addendum-012-remove-raw-material-btn-and-more-corrections.md) — removed the Raw Material Calculator toolbar button (was mistakenly kept in addendum-011), inline supplier chip, fixed a bfcache toast-persistence bug, enlarged Cart Review, added Deleted Items restore, forecast "Add" button text, equal-width expand tabs
- [Addendum 013 — Toolbar Search Width Fix](./addendum-013-toolbar-search-width-fix.md) — found and removed the `max-width:460px` cap that was silently capping the search box and leaving dead space before the Create Purchase Order button on wide viewports
- [Addendum 014 — Success Toast Timing Fix](./addendum-014-success-toast-timing-fix.md) — success toasts on Screens 04/05/08 now explicitly hide at 2s and use `location.replace()` so the back button can't restore the page mid-toast
- [Addendum 015 — Success Banner: Actual Root Cause Found](./addendum-015-success-banner-css-bug-found.md) — found the real bug: `.success-banner`'s base CSS rule had a duplicate `display: flex` after `display: none` in the same selector, so it was visible unconditionally regardless of the `.show` class or any JS — addendum-014's JS fix was correct but couldn't have mattered
- [Addendum 016 — Purchase Forecast Banner Pixel Match](./addendum-016-forecast-banner-pixel-match.md) — rebuilt the desktop banner to match the reference: bold amber stat numbers with label-above layout, "N items running low" subtitle, split name/qty columns for the top-items list
- [Addendum 017 — Supplier Management Module](./addendum-017-supplier-management-module.md) — new Screen 09 (`Supplier.jsx`): supplier list page + Add/Edit Supplier drawer (label-left form layout), wired from the sidebar on every screen; also updated Screen 04's supplier-creation modal to match the same authoritative field set
- [Addendum 018 — Sidebar Nav Link Robustness](./addendum-018-sidebar-nav-link-robustness.md) — added explicit JS-driven navigation on top of sidebar `<a href>` links as a defensive fix for the "Supplier Management doesn't redirect" report
- [Addendum 019 — Supplier Mgmt: Import UI, Toolbar, Drawer Width](./addendum-019-supplier-mgmt-import-export-drawer-fixes.md) — Import is now a dropdown popover (not a modal), removed the card wrapper around search+filter, widened the Add/Edit drawer and made its footer buttons equal width
- [Addendum 020 — Supplier Table Pixel Match](./addendum-020-supplier-table-pixel-match.md) — removed the extra outer card wrapper around the supplier table, whitened the table header background (was gray), bumped font sizes throughout; fixed an empty-state visibility bug the restructure would've introduced
