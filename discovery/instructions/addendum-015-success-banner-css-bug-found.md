# Addendum 015 — Success Banner: Actual Root Cause Found (CSS, Not JS)

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-11

## Ask

Human reported the toast was still always showing after addendum-014's fix. That fix targeted
the JS (bfcache/history behavior) — reasonable, but wrong layer. Re-audited from scratch instead
of patching further around the same theory.

## Actual root cause

The `.success-banner` base CSS rule on Screens 04, 05, and 08 had **two conflicting `display`
declarations in the same selector**:

```css
.success-banner { display: none; ...; display: flex; align-items: center; gap: 8px; }
.success-banner.show { display: flex; }
```

`display: flex` was accidentally included when the layout properties (`align-items`, `gap`) were
added — meant for how the banner looks *once* shown, but landed in the base rule instead of only
the `.show` variant. In CSS, when the same property appears twice in one rule, the later
declaration wins outright — so `.success-banner` computed to `display: flex` unconditionally, on
every page load, regardless of the `.show` class or any JS state at all. Every fix through
addendum-014 was correct as far as it went (the JS genuinely does gate `.show` correctly, and the
`location.replace()` change is a real improvement) — none of it could have mattered, because the
banner was visible from parse time, before any JS ran.

## Fix

Removed the duplicate `display: flex;` from the base `.success-banner` rule on all three files
(Screens 04, 05, 08), keeping only `display: none` there; `align-items`/`gap` stay (harmless
while hidden, apply once `.show` flips it to `flex`).

## Outcome

Verified: HTML balance, JS parse, and 200 responses on all three files. This is a straightforward
CSS cascade bug with a clear, verifiable fix (grepped the base rule on all three files to confirm
exactly one `display` declaration remains) — high confidence this was the actual cause, not a
guess. Not yet accepted as a version (R6) — pending human confirmation.
