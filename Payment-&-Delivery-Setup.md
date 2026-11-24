# Dual Payment & Automated Fulfillment Setup

TecX AI runs a dual-currency checkout model so buyers in India and worldwide pay through their preferred method with zero manual fulfillment.

## 1. India Checkout & Delivery (Razorpay Payment Pages)
1. Create three **Payment Pages** in Razorpay (`₹2,499`, `₹3,999`, and `₹1,999`).
2. Under **Page Settings → Action after successful payment**, select **Redirect to your website** and enter:
   * Commerce MCP: `https://vercel.app`
   * Supervisor Guard MCP: `https://vercel.app`
   * GST Sheets MCP: `https://vercel.app`
3. Upload the 3 product `.zip` archives to Google Drive (*Anyone with the link can view*) and paste their URLs into `.env` (`DRIVE_ZIP_*`).

## 2. Global Checkout & Delivery (Polar.sh)
1. Create the matching USD products (`$29`, `$49`, `$24`) in Polar.sh.
2. Attach the **GitHub Repository Access** benefit pointing to `TecX-AI-Org/pro-mcp-connectors` with role **`Read`**.
3. Copy each `https://polar.sh...` checkout link into `.env` (`POLAR_LINK_*`).

## 3. Syncing All Links Automatically
Whenever any link or contact detail changes, update `.env` and run:
```bash
npm run sync
```
`scripts/sync-env.js` automatically updates `storefront/index.html`, `storefront/download.html`, `storefront/llms.txt`, and `storefront/policies.html`.
