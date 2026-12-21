---
name: odin-commerce-lead-app-intel
description: Verify hidden company websites & zero-website Google Maps leads, audit paid-ad Shopify/D2C landing pages for sold-out variants & missing pixels, scrape competitor Shopify price drops, and monitor Google Play + iOS App Store release crash spikes via Apify MCP.
---

# ODIN Commerce, Lead & App Crash Intelligence Skill

Use these 5 zero-browser `256MB` Apify tools via `https://mcp.apify.com` or REST API (`https://api.apify.com/v2/acts/<actor>/run-sync-get-dataset-items`):

1. **`yashveerrshuklaa~true-zero-website-verifier`** — Pass `{ "leads": [{ "name": "...", "city": "...", "country": "...", "email": "...", "phone": "..." }], "enrichTechAndContacts": true }`.
2. **`yashveerrshuklaa~ad-destination-stock-pixel-auditor`** — Pass `{ "urls": ["https://brand.com/products/shoe"], "inspectShopifyProductJson": true }`.
3. **`yashveerrshuklaa~shopify-competitor-catalog-stock-price-scraper`** — Pass `{ "stores": ["https://competitor.com"], "onlyOnSale": true }`.
4. **`yashveerrshuklaa~google-play-reviews-crash-radar`** — Pass `{ "apps": ["com.whatsapp"], "countries": ["us", "in"], "maxReviewsPerApp": 100 }`.
5. **`yashveerrshuklaa~apple-app-store-reviews-crash-radar`** — Pass `{ "apps": ["310633997"], "countries": ["us", "gb"], "maxReviewsPerApp": 100 }`.
