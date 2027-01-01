# ZafarIQ — Bulk B2B Domain & Email Enrichment Workflow for n8n

Enrich a list of B2B company domains inside **n8n** in seconds (**$2.90 per 1,000 live domains**, from **$2.00/1K** on Business plan — no $299/mo subscription required) using the [ZafarIQ Apify Actor](https://apify.com/muzammilhussain5/b2b-domain-lead-enricher).

> 🎥 **Live Walkthrough:** [Watch ZafarIQ + n8n Automated Outreach Demo](https://youtu.be/9IdFdMhvbIQ)

The workflow file includes built-in **n8n sticky notes**, uses **`startUrls`** matching the official Actor schema, and uses **Header Auth credentials** (no hardcoded API keys — works on both **n8n Cloud** and **Self-Hosted**).

## What This Workflow Does

1. **Reads Company Domains (`Input B2B Domains`):** Starts with 4 sample domains (easily swap with Google Sheets, HubSpot, Airtable, or a Webhook).
2. **Enriches via ZafarIQ API (`Enrich Domains via ZafarIQ`):** Calls `muzammilhussain5/b2b-domain-lead-enricher` synchronously and returns clean JSON records.
3. **Filters High-Intent Leads (`Filter High-Intent Leads (Score >= 70)`):** Routes qualified prospects to your outreach or CRM pipeline while skipping dead/low-score domains.
4. **Formats Outreach Data (`Format CRM & Cold Outreach Row`):** Outputs clean, CRM-ready fields for Google Sheets, Instantly, Smartlead, Clay, or HubSpot:
   - `domain` & `leadScore`
   - `primaryEmail` & DNS-verified `emailProvider` (Google Workspace, Microsoft 365, etc.)
   - `techStackSummary` & `adPixelsSummary` (Google Ads, Meta Pixel, LinkedIn Insight Tag, TikTok Pixel, GA4, GTM)
   - `dmarcStatus` (`reject`, `quarantine`, `none`, or `Missing`) & `seoAiScore` (`JSON-LD` & `/llms.txt` readiness)
   - `opportunityTags` & signal-based `coldEmailHook`

## 3-Minute Setup Guide

1. **Get an Apify API Token:** Sign up or log in to [Apify](https://apify.com/muzammilhussain5/b2b-domain-lead-enricher) and copy your **Personal API Token** from **Settings → API & Integrations**.
   - *Free Trial Note:* Free Apify accounts can run pre-filled demo domains freely and test up to **25 custom domains lifetime**. Paid Apify plans unlock up to **1,000 domains per run** (`$2.90/1K`, from `$2.00/1K` on Business).
2. **Import the Workflow into n8n:** Download `zafariq-b2b-enrichment-n8n.json` from this repo → open your n8n canvas → click **Menu (⋮) → Import from File**.
3. **Add Your Header Auth Credential:**
   - In n8n, create a new **Header Auth** credential:
     - **Name:** `Authorization`
     - **Value:** `Bearer YOUR_APIFY_API_TOKEN`
   - Open the **Enrich Domains via ZafarIQ** node and select your new credential.
4. **Run the Pipeline:** Replace the sample domains in **Input B2B Domains** with your own list and click **Test workflow**.

## Connect to Your Stack

- **Google Sheets Input/Output:** Replace `Input B2B Domains` with a **Google Sheets (Get Rows)** node and connect **Google Sheets (Append or Update Row)** after `Format CRM & Cold Outreach Row`.
- **Cold Email Automation:** Connect **Instantly**, **Smartlead**, or **Lemlist** directly to the `true` branch of the IF node and map `{{ $json.coldEmailHook }}` as your custom icebreaker variable.
