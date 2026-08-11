# Addendum 006 — Sourcing Order Pixel Replica, Phase 5 (UpdatePaymentDrawer)

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-11

## Ask

Continuation of the pixel-replica effort ([addendum-002](./addendum-002-sourcing-order-pixel-replica-phase-1.md)
→ [005](./addendum-005-update-audit-drawer-phase-4.md)). Proceeding per human's "go ahead,
continue with the phases."

## Scope (Phase 5 of 7)

Source: `UpdatePaymentDrawer.jsx` (743 lines), props `order, isSourcingOrder, onClose,
onSuccess` — records a supplier payment against an external-supplier purchase order. Opened
from Screen 02's payment-related row action (`paymentDrawer` state, always-mounted `MainDrawer`
separate from the `drawerType` switchboard).

Reproduce as `screens/screen-06.html` using seeded order PO-1039 (Dairy Direct Ltd., external
supplier, total ₹65,200) with a partial prior payment of ₹20,000 already recorded:

- Header: emerald `FiCreditCard` icon box; title switches "Record Supplier Payment" (initial)
  → "Payment Confirmed" (after submit), matching the documented 3-title set (the third,
  "Record Offline Payment", is a method-dependent header variant — approximated as shown when
  "Cash" is the selected payment method, since the exact trigger condition wasn't captured in
  the source pass).
- Order Details summary card: PO #, Order Total, Amount Paid So Far, Remaining (`InfoRow`
  label/value pairs).
- Form: Amount Paid (₹-prefixed input, capped at Remaining), Payment Method select
  (Cash / Bank Transfer / UPI / Cheque / Card), Reference/Transaction ID (required for non-Cash
  methods, inline error otherwise).
- Confirmed state: read-only receipt card (checkmark icon, amount/method/reference/date),
  matching the non-sourcing "confirmed" state described in the source summary.

## Outcome

Built `screens/screen-06.html`, wired into `index.html` (screen list + 2 transition-map rows),
and added an `amountPaid: 20000` field to seeded order PO-1039 to model a partial prior payment.

Reproduced: header (emerald `FiCreditCard` icon, title swaps live between "Record Supplier
Payment" and "Record Offline Payment" based on the selected payment method, then "Payment
Confirmed" + badge after submit), confirmed banner, Order Details summary card (PO#/Total/Paid
So Far/Remaining via `InfoRow`-style rows), the form (₹-prefixed Amount Paid capped at
Remaining, Payment Method select, Reference/Transaction ID with inline required-field error for
non-Cash methods), and the post-submit read-only receipt (checkmark icon, amount, method,
reference, date).

Documented simplification: the exact condition that shows "Record Offline Payment" vs "Record
Supplier Payment" in the source wasn't captured in the exploration pass (only that a 3rd title
exists) — approximated here as triggered by selecting "Cash" as the payment method, since that's
the most plausible real-world trigger for an "offline" framing. Flag if the actual source
condition differs.

Not yet accepted as a version (R6) — pending human review alongside Screens 02–05.
