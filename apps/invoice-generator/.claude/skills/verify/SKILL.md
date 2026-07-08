---
name: verify
description: Verify the QuickInvoice app (apps/invoice-generator) by driving it in headless Chromium and observing the live preview, persistence, and print view.
---

# Verifying QuickInvoice

The app is a single static file: `apps/invoice-generator/index.html`. No build
step. Its surface is the browser.

## Handle

Serve the file over HTTP (localStorage is unreliable on `file://`) and drive it
with `playwright-core` against the pre-installed Chromium at
`/opt/pw-browsers/chromium` (do NOT run `playwright install`):

```js
const { chromium } = require('playwright-core');
const browser = await chromium.launch({ executablePath: '/opt/pw-browsers/chromium' });
```

`npm i playwright-core` in a scratch dir is enough; a 5-line `http.createServer`
that returns index.html works as the server.

## Flows worth driving

- Fill number/from/to, two line items (qty × rate), tax %, discount % → check
  `#p-subtotal`, `#p-discount`, `#p-tax`, `#p-total` math exactly.
- Switch `#f-currency` → symbol changes everywhere.
- Delete a line item; delete the ONLY line item (a blank row must remain).
- `page.reload()` → state must persist (localStorage).
- "New invoice" (`#btn-new`) fires a `confirm()` — hook `page.once('dialog', d => d.accept())`
  first. Expect number bump (INV-0042 → INV-0043) and from/currency carried over.
- `page.emulateMedia({ media: 'print' })` + screenshot → editor/header hidden,
  invoice only. This is the PDF output.

## Gotchas

- Zero-value tax/discount rows are hidden via the `hidden` attribute; the
  `[hidden] { display:none !important }` rule is load-bearing because `.trow`
  is `display:flex` (regression happened once already).
- Watch `page.on('pageerror')` and console errors — the page must be silent.
