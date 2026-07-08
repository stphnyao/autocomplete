# QuickInvoice — Free Invoice Generator

A polished, zero-dependency invoice generator for freelancers and small
businesses. Single HTML file, no build step, no backend, no sign-up — all data
stays in the user's browser (`localStorage`).

## Run it

Open `index.html` in any browser, or serve the folder statically:

```sh
npx serve apps/invoice-generator
```

It can be deployed as-is to GitHub Pages, Netlify, Vercel, or Cloudflare Pages.

## Features

- Live invoice preview while you type
- Line items with quantity × rate, tax %, and discount %
- Multi-currency (USD, EUR, GBP, CAD, AUD, JPY, INR)
- "Download PDF" via the browser's print-to-PDF (print styles hide the editor)
- Auto-saves to `localStorage`; "New invoice" carries over your details and
  auto-increments the invoice number
- "Mark as paid" badge

## Monetization roadmap

The free tool is the acquisition funnel. Realistic paths to revenue:

1. **Pro tier (one-time or subscription)** — logo upload, custom accent
   colors/templates, saved clients, invoice history across devices (requires a
   small backend + auth), recurring invoices.
2. **Payments** — "Pay this invoice" button via Stripe Payment Links; take a
   convenience fee or upsell Pro.
3. **SEO content** — free tool pages rank well ("free invoice generator",
   "invoice template for designers"); monetize the traffic with the Pro tier.

No revenue claims implied — this is a starting point, not a guarantee.
