---
title: "How to Enrich 1,000 B2B Domains for Tech Stack, DMARC & Ad Pixels for $2.90 (n8n + API Tutorial)"
published: true
tags: n8n, automation, api, leadgeneration
canonical_url: https://apify.com/muzammilhussain5/b2b-domain-lead-enricher
---

Most outbound and RevOps teams pay **$150–$400/month** stacking separate subscriptions just to answer four questions about a prospect domain before sending an email:

1. **What tech stack & hidden DNS SaaS are they using?** (Shopify, Webflow, HubSpot, Salesforce, Klaviyo, Stripe, Intercom)
2. **Are they actively spending on paid ads?** (Google Ads, Meta Pixel, LinkedIn Insight Tag, TikTok Pixel, GA4, GTM)
3. **What email provider & DMARC policy do they run?** (Google Workspace, Microsoft 365, Proofpoint — `reject`, `quarantine`, `none`, or `Missing`)
4. **Is there a public business email + a real signal-based opening line?**

In this guide, I'll show you how to run that entire pipeline via **HTTP API, n8n, Postman, or MCP** using **[ZafarIQ](https://apify.com/muzammilhussain5/b2b-domain-lead-enricher)** for **$2.90 per 1,000 live domains** (from **$2.00/1K** on Apify Business) — with **$0 charged for dead, parked, or HTTP 403 domains**.

---

## Why DMARC + Ad Pixels Beat `/llms.txt` Scare Tactics

Before building cold outreach hooks, look at what 2026 web studies actually showed:

- **DMARC enforcement gap:** Across active B2B domains with MX records, **65%–75%** publish a DMARC record, yet **more than half stop at `p=none` (monitor-only)** instead of enforcing `quarantine` or `reject`. Broad web scans show **83%–90%** missing DMARC completely.
- **`/llms.txt` reality check:** SE Ranking (~300K domains) found only **10.13%** publish `/llms.txt` with no direct correlation to LLM citations, and Ahrefs log analysis found **97%** received zero requests from AI retrieval bots.

That's why ZafarIQ leads with **real operational signals** (ad spend, DNS SaaS stack, DMARC enforcement, JSON-LD schema, hiring signals) while still returning `/llms.txt` as an optional bonus readiness field.

---

## Option 1: Bulk Enrich via cURL / HTTP API

Grab your Apify Personal API Token (**Apify Console → Settings → API & Integrations**) and call:

```bash
curl -X POST "https://api.apify.com/v2/acts/muzammilhussain5~b2b-domain-lead-enricher/run-sync-get-dataset-items" \
  -H "Authorization: Bearer YOUR_APIFY_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "startUrls": ["ahrefs.com", "webflow.com", "posthog.com", "hubspot.com"]
  }'
```

*(Free Apify accounts can test pre-filled demo domains freely and enrich up to **25 custom domains lifetime**; paid plans unlock up to **1,000 domains per run**.)*

### Example Output Item

```json
{
  "domain": "ahrefs.com",
  "leadScore": 85,
  "primaryEmail": "support@ahrefs.com",
  "emailProvider": "Google Workspace",
  "techStackSummary": "Cloudflare, Stripe, SendGrid, Mailchimp, Intercom, Zoom, Meta Business",
  "adPixelsSummary": "Google Ads, Meta Pixel, LinkedIn Insight Tag, X / Twitter Pixel, Reddit Pixel",
  "seoAiScore": 80,
  "dmarcStatus": "Enforced (quarantine)",
  "opportunityTags": "Actively Hiring, Active Paid/Analytics Tracking, Missing /llms.txt",
  "coldEmailHook": "Saw Ahrefs is actively hiring right now—while scaling up, we spotted a few quick outbound & SEO wins on ahrefs.com."
}
```

---

## Option 2: Real-Time Single-Domain Lookup (Standby Mode)

For CRM webhooks, Clay enrichments, or AI agents that need a single domain enriched in real time:

```bash
curl "https://muzammilhussain5--b2b-domain-lead-enricher.apify.actor/enrich?domain=apify.com" \
  -H "Authorization: Bearer YOUR_APIFY_API_TOKEN"
```

---

## Option 3: Ready-to-Import n8n Workflows (Free)

All 3 workflows use **Header Auth credentials** (zero hardcoded API keys) and work on both **n8n Cloud** and **Self-Hosted**:

- **Live on n8n.io:** [Enrich and Score B2B Domains (#23955)](https://n8n.io/workflows/23955-enrich-and-score-b2b-domains-for-crm-outreach-with-apify-zafariq/)
- **Shopify Store Lead Qualifier (Ads, Klaviyo & DMARC):** [Download JSON on GitHub](https://github.com/muzammilhussain5/zafariq-n8n-b2b-enrichment/blob/main/templates/shopify-lead-qualifier-n8n.json)
- **Cold Email DMARC & MX Deliverability Router:** [Download JSON on GitHub](https://github.com/muzammilhussain5/zafariq-n8n-b2b-enrichment/blob/main/templates/cold-email-dmarc-audit-n8n.json)

🎥 **2-Minute Live Demo:** [Watch ZafarIQ + n8n in Action](https://youtu.be/9IdFdMhvbIQ)

---

## Option 4: Connect to Claude, Cursor, or Any MCP Client

Use the ready-made `mcp.json` from the repo:

```json
{
  "mcpServers": {
    "apify-zafariq": {
      "type": "http",
      "url": "https://mcp.apify.com/?actors=muzammilhussain5/b2b-domain-lead-enricher",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

---

## Resources

- **Apify Actor:** https://apify.com/muzammilhussain5/b2b-domain-lead-enricher
- **GitHub (n8n Templates, Postman Collection & MCP Config):** https://github.com/muzammilhussain5/zafariq-n8n-b2b-enrichment
- **Live n8n Template (#23955):** https://n8n.io/workflows/23955-enrich-and-score-b2b-domains-for-crm-outreach-with-apify-zafariq/
