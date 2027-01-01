# ZafarIQ — Bulk B2B Domain & Email Enrichment Workflows for n8n

Enrich a list of B2B company domains inside **n8n** in seconds (**$2.90 per 1,000 live domains**, from **$2.00/1K** on Business plan — dead/unreachable domains cost **$0**) using the [ZafarIQ Apify Actor](https://apify.com/muzammilhussain5/b2b-domain-lead-enricher).

> 🎥 **Live Walkthrough:** [Watch ZafarIQ + n8n Automated Outreach Demo](https://youtu.be/9IdFdMhvbIQ)  
> 🌐 **Live on n8n.io:** [Template #23955 — Enrich and Score B2B Domains](https://n8n.io/workflows/23955-enrich-and-score-b2b-domains-for-crm-outreach-with-apify-zafariq/)

All workflows include built-in **n8n sticky notes**, use the official **`startUrls`** input schema key, and use **Header Auth credentials** (zero hardcoded API keys — works on both **n8n Cloud** and **Self-Hosted**).

---

## Included Templates (3 Ready-to-Import Workflows)

| Workflow File | Best For | What It Does |
|---|---|---|
| [`zafariq-b2b-enrichment-n8n.json`](./zafariq-b2b-enrichment-n8n.json) | RevOps, Outbound & General B2B | Enriches domains, filters `leadScore >= 70`, formats CRM & cold email rows |
| [`templates/shopify-lead-qualifier-n8n.json`](./templates/shopify-lead-qualifier-n8n.json) | E-commerce, Klaviyo & Paid Ads Agencies | Filters live **Shopify** stores (`leadScore >= 60`) and tags outreach angles (`No Klaviyo`, `Missing TikTok Pixel`, `Weak DMARC`, `Full Stack`) |
| [`templates/cold-email-dmarc-audit-n8n.json`](./templates/cold-email-dmarc-audit-n8n.json) | Cold Email Agencies & MSPs | Skips dead domains, then routes `Missing` / `Monitor Only (none)` DMARC prospects to a tailored deliverability pitch vs standard outreach |

---

## 3-Minute Setup Guide

1. **Get an Apify API Token:** Sign up or log in to [Apify](https://apify.com/muzammilhussain5/b2b-domain-lead-enricher) and copy your **Personal API Token** from **Settings → API & Integrations**.
   - *Free Trial Note:* Free Apify accounts can run pre-filled demo domains freely and test up to **25 custom domains lifetime**. Paid Apify plans unlock up to **1,000 domains per run** (`$2.90/1K`, from `$2.00/1K` on Business).
2. **Import Any Workflow into n8n:** Download your chosen JSON file from this repo → open your n8n canvas → click **Menu (⋮) → Import from File**.
3. **Add Your Header Auth Credential:**
   - In n8n, create a new **Header Auth** credential:
     - **Name:** `Authorization`
     - **Value:** `Bearer YOUR_APIFY_API_TOKEN`
   - Select your credential inside the **ZafarIQ HTTP Request** node.
4. **Run the Pipeline:** Replace the sample domains with your own list (or swap in Google Sheets / Webhook) and click **Test workflow**.

## Connect to Your Stack

- **Google Sheets Input/Output:** Replace the input `Set` node with **Google Sheets (Get Rows)** and connect **Google Sheets (Append or Update Row)** at the end.
- **Cold Email Automation:** Connect **Instantly**, **Smartlead**, or **Lemlist** directly to the formatted output rows and map `{{ $json.coldEmailHook }}` as your custom icebreaker variable.
