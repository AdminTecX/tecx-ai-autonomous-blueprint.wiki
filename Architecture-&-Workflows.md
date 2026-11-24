# System Architecture & Automated Workflows

## 1. End-to-End Customer & Revenue Loop

```text
[Traffic: Google SEO / Dev.to / Peerlist / MCP Directories / llms.txt]
                                  │
                                  ▼
         [TecX AI Storefront (tecx-ai-storefront.vercel.app)]
                 │                                │
     (India: UPI / INR Cards)         (Global: USD Cards / Wallets)
                 │                                │
                 ▼                                ▼
     [Razorpay Payment Page]            [Polar.sh Checkout Link]
                 │                                │
                 ▼                                ▼
[Auto-Redirect: /download.html?pack=...]  [Auto-Invite to TecX-AI-Org Repo]
                 │                                │
                 └───────────────┬────────────────┘
                                 ▼
              [Automated Payouts to Bank Account]
```

## 2. CI/CD Automation (`deploy-and-package.yml`)
Every push to the `main` branch triggers two automated GitHub Actions jobs:
1. **`verify-and-package`**: Installs Node.js 20 dependencies, verifies modules, zips the `mcp-servers/` folder into `dist/tecx-ai-mcp-bundle-latest.zip`, and publishes a versioned GitHub Release.
2. **`deploy-storefront`**: Uses `VERCEL_TOKEN`, `VERCEL_ORG_ID`, and `VERCEL_PROJECT_ID` repository secrets to push `storefront/` straight to Vercel production.

## 3. Product Modules (`mcp-servers/`)
* **`commerce-whatsapp-mcp.js` (`pack=commerce`)**: Connects AI assistants to e-commerce order APIs and Meta WhatsApp Cloud API.
* **`supervisor-guard-mcp.js` (`pack=supervisor`)**: Enforces daily USD token spending caps and holds high-risk actions for human approval.
* **`gst-sheets-mcp.js` (`pack=gst`)**: Validates 15-digit Indian GSTIN numbers, calculates GST tax breakdowns, and appends rows to Google Sheets via `google-sheets-webhook.gs`.
