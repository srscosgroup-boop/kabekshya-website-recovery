# KABEKSHYA — K/001 First Move

An independent, static, Vercel-deployable frontend reconstruction based on the original site's captured HTML, compiled React bundle, CSS/font responses, product API snapshots and captured images.

## Run locally

Requires Python 3 (or any static HTTP server). From this folder run:

```bash
python -m http.server 8080
```

Then open `http://localhost:8080`. Use an HTTP server rather than opening `index.html` directly, because the storefront loads its product catalogue from `/data/products.json`.

## Deploy to Vercel

1. Push the contents of this folder to the GitHub repository root.
2. In Vercel, import the repository.
3. Set **Framework Preset** to **Other**.
4. Leave **Build Command** blank.
5. Set **Output Directory** to `.` (a single dot).
6. Deploy.

`vercel.json` rewrites application routes to `index.html` while keeping the site static. There is no build step or npm install required.

## Included functionality

- Responsive home, shop, K/000, K/001 and K/002 collection pages, product detail pages and support/policy pages.
- Local catalogue containing all 17 records from the captured `/api/products` response.
- Original captured K/001 product imagery and two captured campaign images.
- Category filters, sorting, product search, size selection and local-storage shopping bag.
- Cart drawer and checkout preview.
- Contact/newsletter form demonstrations and mobile navigation.

## Important limitations — read before accepting real orders

This is a **frontend reconstruction**, not a recovered original source repository. The original backend, database, authentication service, payment gateway, order processing, admin service and WebSocket implementation were not present in the HAR capture. Account, contact, newsletter and checkout experiences are therefore preview-only; they do not send data or take payments. Connect a real backend/payment provider before using this for live commerce.

The captured catalogue contains product descriptions and authenticity fields. This reconstruction reproduces the captured catalogue text; it does not independently verify the authenticity or licensing of any products.

## Evidence

The `recovery-evidence/` directory retains the captured original HTML, compiled frontend bundle, CSS/font responses and API JSON snapshots for continued reverse engineering. These files are evidence, not runtime dependencies.
