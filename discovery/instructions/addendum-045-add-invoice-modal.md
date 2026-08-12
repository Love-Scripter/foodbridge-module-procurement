# Addendum 045 — Add/Manage Invoice Modal

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-12

## Ask

Build the "Add Invoice" modal reachable from the PO table's Documents dropdown on Screen 02
(addendum-026 wired the dropdown item's label/highlight logic but never gave it an actual modal to
open).

## Fix

Built against `components/modal/PurchaseOrderDocumentModal.jsx` in `mode="invoice"` — a
three-screen modal (List / Add / View), matching its real screen logic:

- **List**: existing invoices for the order as rows (icon, remarks-or-"Supplier Invoice" label,
  date, amount, edit button), each opening the View screen on click; a dashed "+ Add Invoice"
  trigger below.
- **Add**: Amount field (currency-prefixed, numeric-only), an Attachments picker (dropzone when
  empty, "Add another file" strip once ≥1 file, up to 3, each shown as a removable file chip),
  and an optional Remarks field. Save is disabled until amount > 0 and at least one file is
  attached — matches source's `canSubmit` exactly.
- **View**: editable Amount/Remarks, an attachment list with per-row Remove (disabled once only
  one attachment remains, same as source's "at least one attachment required" rule), and an "Add
  Attachment" trigger. Save only requires amount > 0.
- **Header**: emerald icon box on the List screen; swaps to a back-arrow on Add/View (source's
  `showBackArrow` logic), with the title text switching between "Invoices" / "Add Invoice" /
  "Invoice" and an order-number subtitle.
- **Back-button behavior**: mirrors `handleBack` exactly — from View always returns to List; from
  Add, returns to List only if invoices already exist, otherwise closes the whole modal outright
  (an empty first-time Add session has nothing to go "back" to).
- **Initial screen on open**: List if the order already has invoices, straight to Add if it
  doesn't — matches source's mount-time `useEffect`.
- Wired the dropdown's "Add Invoice"/"Manage Invoices" item (previously inert) to actually open
  this modal for that row's order, and made its label/highlight recompute after the modal closes
  so adding an invoice immediately flips the label and clears the "needs attention" highlight.

**Discovery-scope simplifications** (no real backend, per SPEC §3.1 — disposable HTML/JS, no API
calls): invoices are kept in an in-memory `invoiceStore` keyed by order ID and reset on page
reload — nothing persists. Attached files are tracked by name/size only (no real upload, no
preview/view/replace-in-place, since there's nothing to actually store or serve). Source's
post-save "record a payment now?" step (a distinct `recordPayment` screen tied to a real payment
ledger API) was left out — out of scope for "the add invoice modal" and not meaningfully
demonstrable without a real backend.

## Outcome

Verified: HTML tag balance, inline `<script>` parses, all `getElementById` targets resolve, page
serves 200 locally.
Not yet accepted as a version (R6) — pending human review.
