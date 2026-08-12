# Addendum 025 — Remove "Edit Order" from Documents Dropdown

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-12

## Ask

Remove the "Edit order (Phase 7)" entry from the PO table's Documents dropdown on Screen 02 — it
isn't part of `SourcingTable.jsx`'s `RowActionsMenu` (which only ever holds document actions),
it was carried over from an earlier iteration.

## Fix

- Removed the `.edit-link` button (and its dead `data-goto` attribute — nothing referenced it in
  JS) from the actions dropdown markup in `screen-02.html`.
- Removed the now-dead transition-map row in `index.html` ("Row action → Edit order" → Screen 08),
  since that was Screen 08's only entry point from Screen 02.

## Outcome

Verified: HTML tag balance, inline `<script>` parses, both pages serve 200 locally.
Not yet accepted as a version (R6) — pending human review.
