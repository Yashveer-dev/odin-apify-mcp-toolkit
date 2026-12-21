# ODIN Commerce, Lead & App Crash Intelligence — MCP Hub, Agent Skill & n8n Workflows

Zero-browser, sub-second data & intelligence tools built on **Apify Streamable HTTP MCP** for **Claude Code**, **Cursor**, **VS Code**, **OpenCode**, **Clay**, and **n8n**.

Every tool runs on `256MB` zero-browser infrastructure with `required: []` zero-config defaults and typed output schemas.

---

## 5 Live Tools Included

| Tool ID | Purpose | Live Storefront |
| :--- | :--- | :--- |
| `yashveerrshuklaa/true-zero-website-verifier` | 2-Gate DNS + HTTP Hidden-Domain Finder, Zero-Website Lead Verifier & CMS/Ad-Pixel/Booking/WhatsApp Enricher | [Run on Apify](https://apify.com/yashveerrshuklaa/true-zero-website-verifier) |
| `yashveerrshuklaa/ad-destination-stock-pixel-auditor` | Paid-Ad Landing Page, Sold-Out Shopify Variant % & Missing Conversion Pixel Waste Auditor (`0-100` waste score) | [Run on Apify](https://apify.com/yashveerrshuklaa/ad-destination-stock-pixel-auditor) |
| `yashveerrshuklaa/shopify-competitor-catalog-stock-price-scraper` | Full Shopify Store & Collection Product, Compare-At Discount % & SKU Stock Depletion Feed | [Run on Apify](https://apify.com/yashveerrshuklaa/shopify-competitor-catalog-stock-price-scraper) |
| `yashveerrshuklaa/google-play-reviews-crash-radar` | Google Play Store Reviews across 150+ Countries + `appVersion` Crash Regression Detector & `stopAtReviewId` Daily Diffs | [Run on Apify](https://apify.com/yashveerrshuklaa/google-play-reviews-crash-radar) |
| `yashveerrshuklaa/apple-app-store-reviews-crash-radar` | Apple App Store (iOS) Reviews across 150+ Countries + `appVersion` Crash Regression Detector & `stopAtReviewId` Daily Diffs | [Run on Apify](https://apify.com/yashveerrshuklaa/apple-app-store-reviews-crash-radar) |

---

## 1-Click MCP Setup (Cursor / Claude Desktop / Claude Code / VS Code / OpenCode)

Add to your `mcp.json` or `claude_desktop_config.json` (replace `<YOUR_APIFY_TOKEN>` with your free $5/mo Apify API token from `console.apify.com/settings/integrations`):

```json
{
  "mcpServers": {
    "odin-commerce-lead-intel": {
      "url": "https://mcp.apify.com/?tools=yashveerrshuklaa/true-zero-website-verifier,yashveerrshuklaa/ad-destination-stock-pixel-auditor,yashveerrshuklaa/shopify-competitor-catalog-stock-price-scraper,yashveerrshuklaa/google-play-reviews-crash-radar,yashveerrshuklaa/apple-app-store-reviews-crash-radar",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_TOKEN>"
      }
    }
  }
}
```

### Claude Code CLI One-Liner:
```bash
claude mcp add --transport http odin-intel "https://mcp.apify.com/?tools=yashveerrshuklaa/true-zero-website-verifier,yashveerrshuklaa/ad-destination-stock-pixel-auditor,yashveerrshuklaa/shopify-competitor-catalog-stock-price-scraper,yashveerrshuklaa/google-play-reviews-crash-radar,yashveerrshuklaa/apple-app-store-reviews-crash-radar" --header "Authorization: Bearer $APIFY_TOKEN"
```

---

## Ready-to-Import `n8n` Scheduled Workflows (`n8n-workflows/`)

1. **`01-daily-mobile-release-crash-radar.n8n.json`** — Runs every morning at `07:30`, pulls new Android (Google Play) + iOS (App Store) reviews using `stopAtReviewId`, filters for `hasCrashOrBugSignal === true`, and posts an engineering alert to Slack.
2. **`02-paid-ad-soldout-stock-waste-guard.n8n.json`** — Audits all active Meta/Google ad destination URLs every 2 hours and alerts media buyers when `adWasteRiskScore >= 45` (sold-out sizes or missing Meta/Google pixels).
3. **`03-google-maps-true-zero-website-enricher.n8n.json`** — Takes raw Google Maps / Outscraper leads and separates genuine zero-website businesses from hidden-domain owners while enriching CMS, pixels, and WhatsApp links.

---

## License

MIT · Crafted by [Yashveer Shukla / ODIN Systems](https://studio.odinsystems.in) (`desk@odinsystems.in`).
