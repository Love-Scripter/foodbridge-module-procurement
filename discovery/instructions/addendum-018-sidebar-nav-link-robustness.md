# Addendum 018 — Sidebar Nav Link Robustness

> Linked from [instructions.md](./instructions.md)
> Status: Active
> Created: 2026-08-11

## Ask

Human reported clicking "Supplier Management" in the sidebar didn't redirect to Screen 09.

## Investigation

Checked the actual HTTP response from the running server (not just the source file) — the
`href="screen-09.html"` on every screen's sidebar link is correct and current, and no click
handler in any file calls `preventDefault()` near it. A plain `<a href>` click should navigate
normally in any standard browser. Root cause couldn't be reproduced or confirmed directly (no
browser available in this environment) — most likely either a stale preview/cache predating the
addendum-017 fix, or the page is being viewed inside a preview pane that handles anchor-click
navigation differently than a plain browser tab.

## Fix

Added a defensive, explicit JS navigation layer on top of the existing `href` attributes: every
`.nav-sub-link`/`.nav-leaf-link` with a real `href` (i.e. not the `#` placeholders) now also gets
a click listener that calls `window.location.href` directly, on all 8 screens. This guarantees
navigation fires via script regardless of how the surrounding context handles native anchor
clicks, without changing behavior for the placeholder links (Batch Management, Semifinished
Products, etc.), which remain inert.

## Outcome

Verified: HTML balance and JS parse pass on all 8 files. Not yet accepted as a version (R6) —
pending human confirmation this actually resolves it in their viewing environment.
