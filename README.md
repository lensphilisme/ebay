# CJ to eBay Automation Console

I sell online, and the slow part was never finding products. It was moving them: search a supplier, check freight, work out a price that does not lose money, then rebuild the same listing by hand for eBay, Facebook, and TikTok, each with its own template. I built this console to do that moving for me.

It takes CJ Dropshipping products, turns them into eBay listing drafts, prices them with shipping and fees included, and then watches how the listings perform so I know what to fix instead of guessing.

## Why there is a server

The browser should never see eBay client secrets, refresh tokens, or CJ credentials. Those stay in a local `.env` on the TypeScript server. The app only gets safe status flags and automation actions. That rule shaped the whole design.

## What it does

- Searches CJ products and checks freight and warehouses through their API
- Connects to eBay with OAuth and builds listing drafts from supplier data
- Pricing that keeps me above break-even after shipping and fees
- An optimizer that reads real signals — views, clicks, CTR, sales, CJ stock and cost changes, competitor prices — and recommends a specific fix. Low views means rewrite the title. Views with no clicks means the first image is the problem. No sales after 30 days means refresh the whole listing.
- Exports in the formats the marketplaces accept. The `csv/` folder holds the real bulk-upload templates from eBay, Facebook Marketplace, and TikTok Seller Center, plus exports I generated from them.

## Stack

TypeScript, Expo and React Native for the client, a TypeScript server for the marketplace APIs. After a web export, the same server serves the front end and the API from one URL.

## Running it

Copy `.env.example` to `.env` and fill in your own eBay and CJ credentials. Never commit that file.

```bash
npm install
npm run api     # API/server
npm run web     # development UI
npm run phone   # Expo Go on your phone
```

Production-style, one URL:

```bash
npm run build:web
npm run start
# then open http://localhost:8787
```

## API routes

- `GET /api/health`, `GET /api/settings/status`, `GET /api/integrations/health`
- `GET /api/ebay/oauth/start`, `POST /api/ebay/market-research`
- `GET /api/cj/categories`, `GET /api/cj/warehouses`, `POST /api/cj/search`, `POST /api/cj/freight`
- `POST /api/drafts/build`, `POST /api/optimizer/recommend`
- `GET /api/rules`, `GET /api/logs`

## Status

I built this for my own selling in June 2026 and used it against live CJ and eBay data. It is a working tool, not a polished product for other sellers. The code landed in a few large commits because I built it locally first. If I pick it back up, splitting the main screen into smaller components is first on my list.
