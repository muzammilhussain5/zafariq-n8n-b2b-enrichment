# ZafarIQ — B2B Domain & Email Enrichment Workflow for n8n

Enrich a list of B2B company domains inside **n8n** in around 4 seconds (approx. **$5.00 per 1,000 domains**, no $299/mo subscription required) using the **[ZafarIQ Apify Actor](https://apify.com/muzammilhussain5/b2b-domain-lead-enricher)**.
## What This Workflow Does

1. **Reads Company Domains:** Starts with a domain array (easily swap with Google Sheets, HubSpot, Airtable, or a Webhook).
2. **Enriches via ZafarIQ API:** Calls `muzammilhussain5/b2b-domain-lead-enricher` synchronously and returns clean JSON records.
3. **Filters High-Intent Leads:** Automatically routes prospects with `leadScore >= 70` to your outreach or CRM pipeline.
4. **Formats Outreach Data:** Outputs clean fields ready for Google Sheets, Instantly, Smartlead, or HubSpot:
   - `leadScore` & `leadScoreReasons`
   - `primaryEmail` & DNS-verified `emailProvider` (Google Workspace, Microsoft 365, etc.)
   - `techStackSummary` & `adPixelsSummary` (Google Ads, Meta Pixel, LinkedIn Insight Tag)
   - `seoAiScore` (`/llms.txt` & `JSON-LD` readiness) & `dmarcStatus`
   - `opportunityTags` & personalized `coldEmailHook`

---

## 3-Minute Setup Guide

1. **Get a Free Apify API Token:**  
   Sign up or log in to [Apify](https://apify.com/muzammilhussain5/b2b-domain-lead-enricher) ($5/month free credits included — enough for ~1,000 domains) and copy your **Personal API Token** from *Settings → Integrations*.
2. **Import the Workflow into n8n:**  
   Download `zafariq-b2b-enrichment-n8n.json` from this repo → open your n8n canvas → click **Menu (⋮) → Import from File**.
3. **Paste Your API Token & Run:**  
   Open the **ZafarIQ — Enrich Domains (Apify)** node, replace `YOUR_APIFY_API_TOKEN` in the `Authorization` header with your token, and click **Test workflow**.

---

## Connect to Your Stack

- **Google Sheets Input/Output:** Replace `Input B2B Domains` with a **Google Sheets (Get Rows)** node and connect **Google Sheets (Append or Update Row)** after `Format CRM & Cold Outreach Row`.
- **Cold Email Automation:** Connect **Instantly**, **Smartlead**, or **Lemlist** directly to the `true` branch of the `IF` node and map `{{ $json.coldEmailHook }}` as your custom icebreaker variable.
